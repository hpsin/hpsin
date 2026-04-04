# Design Document: GitHub-to-Entra SCIM Provisioning Application

## Status

**Draft** — April 2026

## Overview

This document describes the design of an application that synchronizes identity lifecycle events from a GitHub Organization to a Microsoft Entra ID tenant using the new [SCIM 2.0 Provisioning APIs](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/microsoft-entra-expands-scim-support-with-new-scim-2-0-apis-for-identity-lifecyc/4507465).

The application acts as an intermediary: it receives webhooks from a GitHub App installed on a GitHub Organization, translates those events into SCIM operations, and pushes them to a linked Microsoft Entra tenant. The Entra tenant is assumed to be managed entirely by this application (empty besides the consenting admin).

### Goals

- Provision GitHub Org members as Entra users via SCIM.
- Deprovision Entra users when they are removed from the GitHub Org.
- Create Entra security groups that mirror GitHub teams; keep membership in sync.
- Configure provisioned Entra users with credentials that federate sign-in through GitHub.
- Provide a setup flow where an Entra admin consents to the app and links it to a GitHub App installation.

### Non-Goals (v1)

- Reverse-sync (Entra → GitHub).
- Provisioning of GitHub repository permissions into Entra.
- Support for multiple GitHub Orgs linked to a single Entra tenant.

---

## Architecture

```
┌──────────────┐  webhooks   ┌──────────────────────┐  SCIM 2.0    ┌─────────────────┐
│  GitHub Org  │────────────▶│  Provisioning App    │─────────────▶│  Microsoft      │
│  (source of  │             │  (this application)  │              │  Entra ID       │
│   truth)     │◀────────────│                      │              │  (target)       │
│              │  REST API   │  - Webhook receiver  │              │                 │
└──────────────┘  (read)     │  - SCIM client       │              └─────────────────┘
                             │  - Linking / setup   │
                             │  - Auth federation   │
                             │    endpoint          │
                             └──────────────────────┘
```

### Component Summary

| Component | Role |
|---|---|
| **GitHub App** | Installed on the GitHub Org. Delivers webhooks for membership and team events. Provides REST API access to read org members and teams for initial sync. |
| **Provisioning App** | Receives webhooks, maps GitHub identities to SCIM resources, and calls the Entra SCIM API. Also hosts the admin consent + linking flow and the authentication federation endpoint. |
| **Microsoft Entra ID** | Target directory. Exposes SCIM 2.0 endpoints under `https://graph.microsoft.com/rp/scim` for user and group management. |

---

## GitHub App Configuration

### Registration

A GitHub App is registered (either publicly listed or within the org) with the following configuration:

| Setting | Value |
|---|---|
| **Webhook URL** | `https://<app-host>/api/github/webhooks` |
| **Webhook secret** | A shared secret for HMAC-SHA256 signature verification |
| **Callback URL** | `https://<app-host>/api/github/callback` (for installation setup flow) |

### Permissions

| Scope | Level | Purpose |
|---|---|---|
| **Organization → Members** | Read | Read org member list; receive `organization` and `membership` webhook events |
| **Organization → Administration** | Read | Receive org-level events such as `organization` renames |

> **Note:** Write access to Members is _not_ required because the application is read-only on the GitHub side; it only _reads_ the source of truth and _writes_ to Entra.

### Webhook Event Subscriptions

| Event | Trigger | App Action |
|---|---|---|
| `organization` | Member added (`member_added`), removed (`member_removed`), invited (`member_invited`) | Provision / deprovision Entra user |
| `membership` | User added to or removed from a team | Add / remove user from corresponding Entra group |
| `team` | Team created, deleted, edited | Create / delete / update corresponding Entra group |

### Authentication (GitHub side)

The app authenticates to the GitHub REST API using a **GitHub App installation access token**:

1. App generates a JWT signed with its private key.
2. App exchanges the JWT for a short-lived installation access token scoped to the Org installation (`POST /app/installations/{installation_id}/access_tokens`).
3. Installation tokens are cached and refreshed before expiry (1-hour lifetime).

---

## Microsoft Entra App Registration

### Registration

A **multi-tenant** application is registered in a "home" Entra tenant controlled by the app operator:

| Setting | Value |
|---|---|
| **Supported account types** | Accounts in any organizational directory (Multi-tenant) |
| **Redirect URI** | `https://<app-host>/api/entra/callback` |
| **Application ID URI** | `api://<client-id>` |

### API Permissions (Application type — not delegated)

| Permission | Type | Purpose |
|---|---|---|
| `User.ReadWrite.All` | Application | Create, update, delete users via SCIM |
| `Group.ReadWrite.All` | Application | Create, update, delete groups and manage membership via SCIM |
| `Application.ReadWrite.All` | Application | (Conditional) Required if the app programmatically configures federation or app roles |

> These are **application permissions** (app-only context). The SCIM Provisioning API only accepts app-only tokens — delegated (user-context) tokens are not supported.

### Admin Consent

Because the app uses high-privilege application permissions, the Entra tenant admin **must grant admin consent** before the app can operate. The consent flow is:

1. App directs the Entra admin to:
   ```
   https://login.microsoftonline.com/{tenant-id}/adminconsent
     ?client_id={app-client-id}
     &redirect_uri=https://<app-host>/api/entra/callback
     &state={opaque-state-linking-to-github-installation}
   ```
2. Admin signs in, reviews permissions, and grants consent.
3. Entra redirects to the app's callback with `admin_consent=True` and the `tenant` ID.
4. The app stores the mapping: **GitHub Org Installation ID ↔ Entra Tenant ID**.

### Token Acquisition

The app uses the **OAuth 2.0 Client Credentials Grant** to obtain tokens for SCIM API calls:

```
POST https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id={app-client-id}
&client_secret={app-client-secret}
&scope=https://graph.microsoft.com/.default
&grant_type=client_credentials
```

Tokens are cached and refreshed proactively before expiry.

### SCIM API Enablement (Tenant Prerequisite)

The target Entra tenant must have:

1. **Entra ID P1 license** (or equivalent).
2. **SCIM Provisioning API enabled** via the Entra admin center → ID Governance → Dashboard → "SCIM Provisioning API".
3. A linked **Azure subscription** for billing (SCIM API calls are metered).

These are one-time setup steps performed by the Entra tenant admin. The app's setup guide should walk the admin through these prerequisites before initiating the consent flow.

---

## Setup / Linking Flow

The setup flow connects a GitHub Org installation to an Entra tenant. The administrator performs this once.

```
┌─────────┐         ┌─────────────┐         ┌─────────┐
│  Admin   │         │   App       │         │  Entra  │
│ (Browser)│         │   Server    │         │  ID     │
└────┬─────┘         └──────┬──────┘         └────┬────┘
     │  1. Install GitHub App on Org               │
     │──────────────────────▶│                      │
     │                       │                      │
     │  2. Redirect to setup page                   │
     │◀──────────────────────│                      │
     │                       │                      │
     │  3. Click "Connect Entra Tenant"             │
     │──────────────────────▶│                      │
     │                       │                      │
     │  4. Redirect to Entra /adminconsent          │
     │◀──────────────────────│                      │
     │                       │                      │
     │  5. Admin signs in & grants consent          │
     │──────────────────────────────────────────────▶│
     │                       │                      │
     │  6. Redirect back with tenant ID             │
     │──────────────────────▶│                      │
     │                       │                      │
     │                       │  7. Store mapping:   │
     │                       │     installation ↔   │
     │                       │     tenant           │
     │                       │                      │
     │                       │  8. Trigger initial  │
     │                       │     full sync        │
     │                       │─────────────────────▶│
     │                       │                      │
     │  9. Setup complete                           │
     │◀──────────────────────│                      │
```

After linking, the app performs an **initial full sync** (see below).

---

## Webhook Processing

### Webhook Verification

All incoming GitHub webhooks are verified using HMAC-SHA256:
- Compute `HMAC-SHA256(webhook_secret, raw_body)`.
- Compare with the `X-Hub-Signature-256` header.
- Reject requests that do not match.

### Event Handling

#### `organization` — member_added

1. Receive webhook payload containing the `membership.user` object.
2. Fetch full user profile from GitHub REST API if needed: `GET /users/{username}`.
3. Map GitHub user attributes to SCIM User schema (see [Attribute Mapping](#attribute-mapping)).
4. Call Entra SCIM API: `POST https://graph.microsoft.com/rp/scim/Users`.
5. Store mapping: **GitHub User ID ↔ Entra User ID** in application database.
6. Configure user credentials/authentication (see [User Authentication Federation](#user-authentication-federation)).

#### `organization` — member_removed

1. Look up Entra User ID from stored mapping using GitHub User ID.
2. Call Entra SCIM API: `DELETE https://graph.microsoft.com/rp/scim/Users/{entra-user-id}`.
3. Remove mapping from application database.

#### `organization` — member_invited

1. Optionally create the Entra user in a "pending" state, or wait for the invite to be accepted (which triggers `member_added`).
2. Decision: **Wait for acceptance** in v1 to keep the Entra directory clean.

#### `team` — created

1. Map team attributes to SCIM Group schema.
2. Call Entra SCIM API: `POST https://graph.microsoft.com/rp/scim/Groups`.
3. Store mapping: **GitHub Team ID ↔ Entra Group ID**.

#### `team` — deleted

1. Look up Entra Group ID.
2. Call Entra SCIM API: `DELETE https://graph.microsoft.com/rp/scim/Groups/{entra-group-id}`.
3. Remove mapping.

#### `team` — edited

1. Look up Entra Group ID.
2. Call Entra SCIM API: `PATCH https://graph.microsoft.com/rp/scim/Groups/{entra-group-id}` with updated attributes (display name, description).

#### `membership` — added

1. Look up both the Entra User ID and Entra Group ID.
2. Call Entra SCIM API: `PATCH https://graph.microsoft.com/rp/scim/Groups/{entra-group-id}` to add the member:
   ```json
   {
     "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
     "Operations": [{
       "op": "add",
       "path": "members",
       "value": [{ "value": "{entra-user-id}" }]
     }]
   }
   ```

#### `membership` — removed

1. Look up both IDs.
2. Call Entra SCIM API: `PATCH https://graph.microsoft.com/rp/scim/Groups/{entra-group-id}` to remove the member:
   ```json
   {
     "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
     "Operations": [{
       "op": "remove",
       "path": "members[value eq \"{entra-user-id}\"]"
     }]
   }
   ```

### Idempotency and Error Handling

- All operations should be **idempotent**. Before creating a user, check if one already exists with a matching `externalId` (GitHub User ID) using `GET /Users?filter=externalId eq "{github-user-id}"`.
- Use exponential backoff with jitter for retryable errors (429, 5xx).
- Failed webhook deliveries should be queued for retry. GitHub retries webhook delivery automatically, but the app should also maintain an internal dead-letter queue for operations that fail after SCIM API calls.
- Log all operations with correlation IDs (GitHub delivery ID) for audit and debugging.

---

## Initial Full Sync

When a new installation is linked, the app performs a full sync to seed the Entra tenant:

1. **List all org members** via `GET /orgs/{org}/members` (paginated).
2. **Create each member** as an Entra user via SCIM `POST /Users`.
3. **List all teams** via `GET /orgs/{org}/teams` (paginated).
4. **Create each team** as an Entra group via SCIM `POST /Groups`.
5. **For each team, list members** via `GET /orgs/{org}/teams/{team_slug}/members` (paginated).
6. **Add members to each group** via SCIM `PATCH /Groups/{id}`.

The full sync runs as a background job. Progress is tracked in the database. The sync is idempotent — re-running it will skip resources that already exist.

### Periodic Reconciliation

A scheduled job (e.g., daily) runs a reconciliation pass to detect drift:
- Compare GitHub org state against Entra tenant state.
- Create any missing users/groups, remove any orphaned ones.
- Log discrepancies for operational alerting.

---

## Attribute Mapping

### User Attributes

| GitHub Attribute | SCIM Attribute | Entra ID Property | Notes |
|---|---|---|---|
| `user.id` | `externalId` | `onPremisesImmutableId` | Stable numeric identifier (e.g., `"12345678"`). Immutable even if the user renames their login. |
| `user.login` | `userName` | `userPrincipalName` | Formatted as `{login}@{verified-domain}`. See [UPN Sanitization](#upn-sanitization). |
| `user.login` | `displayName` | `displayName` | |
| `user.name` (parsed) | `name.givenName` | `givenName` | Split on space; first token |
| `user.name` (parsed) | `name.familyName` | `surname` | Split on space; last token |
| `user.email` | `emails[type eq "work"].value` | `mail` | May be null if user hasn't set public email |
| `user.avatar_url` | _(not mapped)_ | | Photo sync out of scope for v1 |
| `true` | `active` | `accountEnabled` | Set to `true` on provision, `false` on deprovision (soft delete) |

> **`userPrincipalName` construction:** Since these users only exist in this Entra tenant, the UPN should use a domain verified on the tenant. Format: `{github_login}@{entra-verified-domain}`. The verified domain is captured during setup.

#### UPN Sanitization

GitHub usernames may contain characters that are invalid in Entra UPN local parts (which follow RFC 5321 mailbox syntax). The app must sanitize logins before constructing UPNs:

- **Allowed characters** in Entra UPN local part: letters, digits, `.`, `-`, `_`, `~`, and `!`.
- GitHub allows hyphens (`-`) which are generally valid, but a UPN local part **cannot start or end with a period (`.`)** and **cannot contain consecutive periods (`..`)**.
- If a GitHub login contains characters not permitted in UPN local parts, the app should replace them with a hyphen or underscore and log a warning.
- The sanitized UPN must be stored in `user_mappings` alongside the original GitHub login to ensure the mapping is reversible.
- Collisions (two different logins mapping to the same sanitized UPN) should be detected and flagged during provisioning.

### Group Attributes

| GitHub Attribute | SCIM Attribute | Entra ID Property | Notes |
|---|---|---|---|
| `team.id` | `externalId` | _(external ID)_ | Stable unique identifier |
| `team.name` | `displayName` | `displayName` | |
| `team.description` | _(extension or omitted)_ | `description` | |
| team members | `members` | Group membership | List of Entra user IDs |

---

## User Authentication Federation

Provisioned Entra users should authenticate by being redirected to a server that ultimately signs them in via GitHub. This is accomplished through **domain-level federation** on the Entra tenant.

### Approach: Federated Domain with Custom OIDC Identity Provider

1. **The provisioning app hosts an OIDC-compliant identity provider (IdP)** endpoint, backed by GitHub OAuth:
   - Discovery: `https://<app-host>/.well-known/openid-configuration`
   - Authorization: `https://<app-host>/oauth/authorize`
   - Token: `https://<app-host>/oauth/token`
   - JWKS: `https://<app-host>/oauth/jwks`
   - UserInfo: `https://<app-host>/oauth/userinfo`

2. **The app's OIDC IdP delegates to GitHub OAuth** behind the scenes:
   - When Entra redirects a user to the app's authorization endpoint, the app further redirects to GitHub OAuth (`https://github.com/login/oauth/authorize`).
   - After GitHub authenticates the user, the app receives a GitHub access token, verifies the user's identity, and issues its own OIDC ID token back to Entra.
   - The OIDC `sub` claim is set to the **GitHub numeric User ID** (e.g., `"12345678"`, the same value stored as `externalId` on the Entra user resource) so Entra can correlate the sign-in with the provisioned user. This must be the numeric ID, not the GitHub login string, because logins can change while IDs are immutable.

3. **The Entra tenant is configured with the app as a federated IdP**:
   - In the Entra admin center (or via Graph API), add a custom OIDC identity provider pointing at `https://<app-host>`.
   - The verified domain used for user UPNs is federated to this IdP so that authentication for those users is always redirected.

### Sign-In Flow

```
User visits         Entra          Provisioning App       GitHub
M365 / Entra ──▶  login page  ──▶  /oauth/authorize  ──▶  /login/oauth/authorize
resource                 │                  │                       │
                         │                  │    GitHub OAuth       │
                         │                  │◀── callback ──────────┘
                         │                  │
                         │    OIDC ID token │
                         │◀─────────────────┘
                         │
                    User signed in
                    to Entra
```

### OIDC Token Claims

The app's IdP issues ID tokens with:

| Claim | Value | Notes |
|---|---|---|
| `iss` | `https://<app-host>` | Issuer — the provisioning app |
| `sub` | GitHub numeric User ID (string) | Matches `externalId` on the Entra user. Numeric ID (not login) for stability. |
| `email` | GitHub user's email | |
| `name` | GitHub user's display name | |
| `preferred_username` | GitHub login | |
| `aud` | Entra tenant's client ID for this federation | |

---

## Data Model (Application Database)

The application needs a persistent store for mappings and operational state.

### Tables

#### `installations`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `github_installation_id` | BIGINT | GitHub App installation ID |
| `github_org_login` | TEXT | GitHub Org login (e.g., "contoso") |
| `entra_tenant_id` | UUID | Microsoft Entra tenant ID |
| `entra_verified_domain` | TEXT | Domain used for UPN construction |
| `created_at` | TIMESTAMP | |
| `last_sync_at` | TIMESTAMP | Last successful full sync |

#### `user_mappings`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `installation_id` | UUID | FK → `installations` |
| `github_user_id` | BIGINT | GitHub user numeric ID |
| `github_login` | TEXT | GitHub username |
| `entra_user_id` | UUID | Entra/SCIM user ID |
| `provisioned_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

#### `group_mappings`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `installation_id` | UUID | FK → `installations` |
| `github_team_id` | BIGINT | GitHub team numeric ID |
| `github_team_slug` | TEXT | GitHub team slug |
| `entra_group_id` | UUID | Entra/SCIM group ID |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

#### `sync_log`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `installation_id` | UUID | FK → `installations` |
| `event_type` | TEXT | e.g., "organization.member_added" |
| `github_delivery_id` | TEXT | GitHub webhook delivery ID |
| `status` | TEXT | "pending", "success", "failed" |
| `error_message` | TEXT | Nullable |
| `created_at` | TIMESTAMP | |
| `completed_at` | TIMESTAMP | |

---

## Security Considerations

### Secrets Management

| Secret | Storage | Notes |
|---|---|---|
| GitHub App private key | Secrets manager (e.g., Azure Key Vault, AWS Secrets Manager) | Never stored in source control |
| GitHub App webhook secret | Secrets manager | |
| Entra app client secret/certificate | Secrets manager | Certificate-based credentials preferred for production |
| OIDC signing key | Secrets manager | RSA key pair used to sign ID tokens |
| Database credentials | Secrets manager | |

### Transport Security

- All endpoints served over TLS (HTTPS).
- Webhook verification via HMAC-SHA256 on every incoming request.
- SCIM API calls authenticated with OAuth 2.0 bearer tokens.

### Authorization and Least Privilege

- The GitHub App requests only **read** access to org members — it does not write to GitHub.
- Entra application permissions are scoped to `User.ReadWrite.All` and `Group.ReadWrite.All` — only what is needed for SCIM operations. `Application.ReadWrite.All` should be removed if federation configuration can be done manually.
- The OIDC IdP only issues tokens for users that exist in the application's `user_mappings` table, preventing unauthorized sign-in.

### Rate Limiting and Abuse Prevention

- The webhook endpoint should enforce rate limiting per installation.
- The SCIM client should respect Entra's rate limits (429 responses) with backoff.
- The OIDC endpoints should enforce rate limiting on authorization requests.

### Audit Logging

- All provisioning operations are logged in `sync_log` with GitHub delivery IDs for traceability.
- Authentication events (sign-ins through the OIDC IdP) are logged separately.
- Logs should not contain secrets, tokens, or PII beyond what is necessary for debugging.

---

## API Endpoints (Provisioning App)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/github/webhooks` | Receive and process GitHub webhooks |
| `GET` | `/api/github/callback` | GitHub App installation setup callback |
| `GET` | `/api/entra/callback` | Entra admin consent redirect callback |
| `GET` | `/api/setup` | Admin UI for linking installation to tenant |
| `GET` | `/.well-known/openid-configuration` | OIDC discovery document |
| `GET` | `/oauth/authorize` | OIDC authorization endpoint |
| `POST` | `/oauth/token` | OIDC token endpoint |
| `GET` | `/oauth/jwks` | OIDC JSON Web Key Set |
| `GET` | `/oauth/userinfo` | OIDC UserInfo endpoint |
| `GET` | `/health` | Health check |

---

## Technology Choices (Recommended)

| Concern | Recommendation | Rationale |
|---|---|---|
| **Runtime** | Node.js (TypeScript) or Go | Both have mature GitHub App SDKs (Octokit / go-github) and HTTP server frameworks |
| **GitHub SDK** | `@octokit/app` + `@octokit/webhooks` (Node) or `google/go-github` (Go) | Official / well-maintained libraries for GitHub App auth and webhook handling |
| **SCIM Client** | Custom HTTP client wrapping `fetch`/`axios` (Node) or `net/http` (Go) | No widely-adopted SCIM client library; the API surface is small enough to wrap directly |
| **Database** | PostgreSQL | Relational model fits the mapping tables; widely supported |
| **Hosting** | Azure App Service, AWS ECS/Fargate, or similar | Needs to be internet-accessible for webhooks and OIDC |
| **Secrets** | Azure Key Vault / AWS Secrets Manager | Native integration with hosting platform |
| **Background Jobs** | In-process queue (BullMQ for Node, goroutine pool for Go) or cloud queue (Azure Queue, SQS) | Decouple webhook receipt from SCIM processing for reliability |

---

## Open Questions

1. **Soft delete vs. hard delete on deprovision:** Should removed GitHub org members be _deleted_ from Entra or _disabled_ (`active: false`)? Soft-delete (disable) is safer and allows re-provisioning without data loss. **Recommendation: soft-delete (disable) in v1.**

2. **Handling of GitHub username changes:** GitHub allows users to rename their login. This would affect the UPN. The GitHub `user` event is not available to organization-installed GitHub Apps (it is only available for user-to-server authentication scenarios). Therefore, the **periodic reconciliation job is the only reliable detection method** for username changes. During reconciliation, the app compares stored `github_login` values against current org member logins fetched from the API and issues a SCIM `PATCH` to update the UPN for any mismatches. The app should also check during webhook processing whether the `user.login` in a payload differs from the stored login and trigger an update if so.

3. **Email availability:** GitHub users may not have a public email. Options: use `{login}@{domain}` as the Entra `mail` attribute, or leave it blank. **Recommendation: only set `mail` if GitHub provides an email; always set UPN to `{login}@{domain}`.**

4. **Nested teams:** GitHub supports team hierarchies. Entra security groups don't natively nest in the same way. **Recommendation: flatten in v1; each team is an independent group.**

5. **Billing implications:** The Entra SCIM API is metered. The initial full sync and periodic reconciliation will generate significant API call volume for large orgs. Document expected call volumes and costs.

6. **Multi-org support:** The design supports one GitHub Org ↔ one Entra Tenant mapping. Future versions could support multiple orgs or multiple tenants per installation.

7. **Domain verification:** The Entra tenant must have a verified domain for UPN construction. The setup flow should validate this before completing the link.

---

## Milestones

| Phase | Deliverable |
|---|---|
| **Phase 1** | Design document (this document), architecture review |
| **Phase 2** | GitHub App skeleton: webhook receiver, signature verification, event parsing |
| **Phase 3** | Entra integration: admin consent flow, SCIM client, user provisioning/deprovisioning |
| **Phase 4** | Team/group sync: group CRUD, membership management |
| **Phase 5** | OIDC IdP: GitHub-backed federation endpoint for user sign-in |
| **Phase 6** | Initial full sync, periodic reconciliation |
| **Phase 7** | Production hardening: monitoring, alerting, rate limiting, retry logic |

---

## References

- [Microsoft Entra expands SCIM support (announcement)](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/microsoft-entra-expands-scim-support-with-new-scim-2-0-apis-for-identity-lifecyc/4507465)
- [Microsoft Entra SCIM API Reference](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/entra-id-scim-api-reference)
- [Enable the SCIM Provisioning API in Entra ID](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/enable-scim-api)
- [Entra SCIM API Schema Documentation](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/entra-id-scim-api-schema-documentation)
- [GitHub Webhook Events and Payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)
- [GitHub App Permissions Reference](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)
- [OAuth 2.0 Client Credentials Flow (Entra)](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
- [Entra Admin Consent Endpoint](https://learn.microsoft.com/en-us/entra/identity-platform/v2-admin-consent)
- [Custom OIDC IdP in Entra External ID](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-custom-oidc-federation-customers)
- [SCIM 2.0 RFC 7644 (Protocol)](https://datatracker.ietf.org/doc/html/rfc7644)
- [SCIM 2.0 RFC 7643 (Schema)](https://datatracker.ietf.org/doc/html/rfc7643)
