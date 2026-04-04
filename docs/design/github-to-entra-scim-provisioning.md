# Design Document: GitHub-to-Entra SCIM Provisioning Application

## Status

**Draft** — April 2026

## Overview

This document describes the design of an open-source, self-hosted application that synchronizes identity lifecycle events from a GitHub Organization **or** Enterprise to a Microsoft Entra ID tenant using the new [SCIM 2.0 Provisioning APIs](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/microsoft-entra-expands-scim-support-with-new-scim-2-0-apis-for-identity-lifecyc/4507465).

The application acts as an intermediary: it receives webhooks from GitHub (via a GitHub App or a standalone enterprise webhook), translates those events into SCIM operations, and pushes them to a configured Microsoft Entra tenant. The Entra tenant is assumed to be managed entirely by this application (empty besides the consenting admin).

### Deployment Model

Each deployment of this application connects **exactly one** GitHub target (a single organization _or_ a single enterprise) to **exactly one** Entra tenant. Operators run the app in their own infrastructure. There is no multi-tenant SaaS model — the app stores credentials for its single GitHub target and single Entra tenant.

### Operating Modes

The app supports two mutually exclusive modes, selected at deployment time via configuration:

| Mode | GitHub Target | Webhook Source | Team Scope |
|---|---|---|---|
| **Org mode** | A single GitHub Organization | GitHub App webhook delivery | Org-level teams only |
| **Enterprise mode** | A single GitHub Enterprise | Standalone webhook endpoint (enterprise webhook) | Enterprise teams _and_ org-level teams |

> **Why two modes?** GitHub Apps do not currently support enterprise-level webhooks. To receive enterprise events (e.g., enterprise team changes, enterprise member additions), the app must be configured as a standalone webhook target on the enterprise. In enterprise mode, the GitHub App is still installed (for REST API access) but webhooks arrive via the enterprise webhook URL, not the App.

### Goals

- Provision GitHub members as Entra users via SCIM.
- Deprovision Entra users when they are removed from GitHub.
- Create Entra security groups that mirror GitHub teams (org teams in org mode; org + enterprise teams in enterprise mode); keep membership in sync.
- Configure provisioned Entra users with credentials that federate sign-in through GitHub.
- Provide a setup flow where an Entra admin consents to the app and connects it to the configured GitHub target.

### Non-Goals (v1)

- Reverse-sync (Entra → GitHub).
- Provisioning of GitHub repository permissions into Entra.
- Connecting multiple GitHub targets or multiple Entra tenants in a single deployment.

---

## Architecture

### Org Mode

```
┌──────────────┐  webhooks   ┌──────────────────────┐  SCIM 2.0    ┌─────────────────┐
│  GitHub Org  │────────────▶│  Provisioning App    │─────────────▶│  Microsoft      │
│  (source of  │  (via App)  │  (self-hosted)       │              │  Entra ID       │
│   truth)     │◀────────────│                      │              │  (target)       │
│              │  REST API   │  - Webhook receiver  │              │                 │
└──────────────┘  (read)     │  - SCIM client       │              └─────────────────┘
                             │  - Setup UI          │
                             │  - Auth federation   │
                             └──────────────────────┘
```

### Enterprise Mode

```
┌──────────────────┐  enterprise   ┌──────────────────────┐  SCIM 2.0   ┌─────────────┐
│  GitHub          │  webhook      │  Provisioning App    │────────────▶│  Microsoft  │
│  Enterprise      │──────────────▶│  (self-hosted)       │             │  Entra ID   │
│  (source of      │               │                      │             │  (target)   │
│   truth)         │◀──────────────│  - Webhook receiver  │             │             │
│                  │  REST API     │  - SCIM client       │             └─────────────┘
│  ┌────────────┐  │  (via App)    │  - Setup UI          │
│  │ Org(s)     │  │               │  - Auth federation   │
│  └────────────┘  │               └──────────────────────┘
└──────────────────┘
```

> In enterprise mode, webhooks arrive as standard GitHub enterprise webhook POSTs (not via the GitHub App). The GitHub App is still installed on the enterprise for REST API access to members, orgs, and teams.

### Component Summary

| Component | Role |
|---|---|
| **GitHub App** | Installed on the target org (org mode) or enterprise (enterprise mode). Provides REST API access to read members and teams. In org mode, also delivers webhooks. |
| **Enterprise Webhook** | _(Enterprise mode only.)_ A webhook URL configured on the GitHub Enterprise to deliver enterprise-level events (member changes, enterprise team changes) directly to the app. |
| **Provisioning App** | Self-hosted by the operator. Receives webhooks, maps GitHub identities to SCIM resources, and calls the Entra SCIM API. Also hosts the admin consent + linking flow and the authentication federation endpoint. |
| **Microsoft Entra ID** | Target directory. Exposes SCIM 2.0 endpoints under `https://graph.microsoft.com/rp/scim` for user and group management. |

---

## GitHub Configuration

### GitHub App Registration

A GitHub App is registered for the operator's use. It is installed on a **single** org (org mode) or a **single** enterprise (enterprise mode).

| Setting | Value |
|---|---|
| **Webhook URL** | `https://<app-host>/api/github/webhooks` |
| **Webhook secret** | A shared secret for HMAC-SHA256 signature verification |
| **Callback URL** | `https://<app-host>/api/github/callback` (for installation setup flow) |
| **Webhooks active** | ✅ in org mode; may be disabled in enterprise mode (see below) |

### GitHub App Permissions

| Scope | Level | Used In | Purpose |
|---|---|---|---|
| **Organization → Members** | Read | Both modes | Read org member list; receive `organization` and `membership` webhook events (org mode) |
| **Organization → Administration** | Read | Both modes | Receive org-level events such as `organization` renames |
| **Enterprise → Members** | Read | Enterprise mode | Read enterprise member list via REST API |
| **Enterprise → Teams** | Read | Enterprise mode | Read enterprise teams and membership via REST API |

> **Note:** Write access is _not_ required in either mode. The app is read-only on the GitHub side.

### Webhook Event Subscriptions — Org Mode

In org mode, webhooks are delivered by the GitHub App:

| Event | Trigger | App Action |
|---|---|---|
| `organization` | Member added (`member_added`), removed (`member_removed`), invited (`member_invited`) | Provision / deprovision Entra user |
| `membership` | User added to or removed from a team | Add / remove user from corresponding Entra group |
| `team` | Team created, deleted, edited | Create / delete / update corresponding Entra group |

### Webhook Delivery — Enterprise Mode (Standalone Webhook)

GitHub Apps do not currently support enterprise-level webhooks. In enterprise mode, the operator configures a **standalone enterprise webhook** pointing at the app:

| Enterprise Webhook Setting | Value |
|---|---|
| **Payload URL** | `https://<app-host>/api/github/webhooks` (same endpoint) |
| **Content type** | `application/json` |
| **Secret** | The same HMAC secret used for App webhooks |
| **Events** | `members`, `membership`, `team`, `enterprise_team` (select only needed events) |

The app distinguishes enterprise webhooks from App webhooks by inspecting the payload structure (enterprise webhooks include an `enterprise` key at the top level).

**Enterprise webhook events of interest:**

| Event | Trigger | App Action |
|---|---|---|
| `membership` | Enterprise member added or removed | Provision / deprovision Entra user |
| `team` | Org-level team created, deleted, edited | Create / delete / update corresponding Entra group |
| `enterprise_team` | Enterprise team created, deleted, edited, or membership changed | Create / delete / update corresponding Entra group; add / remove members |

> In enterprise mode, the app syncs **both** enterprise-level teams and org-level teams from all orgs within the enterprise that the GitHub App installation covers.

### Authentication (GitHub side)

The app authenticates to the GitHub REST API using a **GitHub App installation access token**:

1. App generates a JWT signed with its private key.
2. App exchanges the JWT for a short-lived installation access token scoped to the org or enterprise installation (`POST /app/installations/{installation_id}/access_tokens`).
3. Installation tokens are cached and refreshed before expiry (1-hour lifetime).

---

## Microsoft Entra App Registration

### Registration

Because the app is self-hosted and targets a single Entra tenant, the Entra app registration can be either **single-tenant** (registered directly in the target tenant) or **multi-tenant** (registered in a separate "home" tenant). For simplicity, we recommend registering the app directly in the target Entra tenant:

| Setting | Value |
|---|---|
| **Supported account types** | Accounts in this organizational directory only (Single tenant) — or Multi-tenant if preferred |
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
4. The app stores the tenant ID in its `config` table, completing the GitHub ↔ Entra link.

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

The setup flow connects the single GitHub target to the single Entra tenant. The administrator performs this once per deployment.

### Org Mode Setup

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
     │                       │  7. Store config     │
     │                       │                      │
     │                       │  8. Trigger initial  │
     │                       │     full sync        │
     │                       │─────────────────────▶│
     │                       │                      │
     │  9. Setup complete                           │
     │◀──────────────────────│                      │
```

### Enterprise Mode Setup

Enterprise mode setup adds an extra step: the admin must also configure the standalone enterprise webhook on GitHub, since GitHub Apps cannot deliver enterprise webhooks.

1. Admin installs the GitHub App on the enterprise (for REST API access).
2. Admin navigates to the app setup page, selects enterprise mode, and connects the Entra tenant (admin consent flow — same as above).
3. App displays the webhook URL and secret for the admin to configure on the enterprise.
4. Admin goes to **GitHub Enterprise Settings → Webhooks → Add webhook** and enters the URL, secret, and selects the relevant events.
5. App receives a `ping` event from the enterprise webhook and confirms connectivity.
6. App triggers the initial full sync.

After setup is complete, the app performs an **initial full sync** (see below).

---

## Webhook Processing

### Webhook Verification

All incoming GitHub webhooks — whether from the GitHub App (org mode) or the enterprise webhook (enterprise mode) — are verified using HMAC-SHA256:
- Compute `HMAC-SHA256(webhook_secret, raw_body)`.
- Compare with the `X-Hub-Signature-256` header.
- Reject requests that do not match.

Both webhook sources share the same endpoint (`/api/github/webhooks`) and the same HMAC secret. The app detects the source by checking for an `enterprise` key in the payload (present on enterprise webhooks, absent on org-level App webhooks).

### Event Handling — Org Mode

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

### Event Handling — Enterprise Mode (additional events)

In enterprise mode, the app handles all of the org-level events above (they arrive via the enterprise webhook rather than the App webhook), **plus** these enterprise-specific events:

#### `membership` — enterprise member added/removed

Enterprise-level `membership` events fire when a user is added to or removed from the enterprise itself (as opposed to a specific org).

1. **Added:** Provision the user in Entra using the same flow as `organization.member_added`.
2. **Removed:** Deprovision the user (soft-delete) using the same flow as `organization.member_removed`. Also remove the user from all Entra groups.

#### `enterprise_team` — created / deleted / edited

Enterprise teams span the entire enterprise (not scoped to a single org). They are synced to Entra groups the same way org-level teams are:

1. **Created:** `POST /Groups` with `externalId` set to the enterprise team ID, `displayName` prefixed with a configurable marker (default: `[Enterprise]`, set via `ENTERPRISE_TEAM_PREFIX` env var) to distinguish from org teams.
2. **Deleted:** `DELETE /Groups/{entra-group-id}`.
3. **Edited:** `PATCH /Groups/{entra-group-id}` with updated attributes.

#### `enterprise_team` — member added/removed

1. Look up both the Entra User ID and Entra Group ID.
2. Add or remove the member using the same SCIM `PATCH /Groups` operations described for org-level `membership` events.

> **Note:** In enterprise mode, a user may belong to both an org and the enterprise. The app should only create one Entra user per GitHub user (keyed by `user.id`), regardless of how many orgs or enterprise memberships they have.

### Idempotency and Error Handling

- All operations should be **idempotent**. Before creating a user, check if one already exists with a matching `externalId` (GitHub User ID) using `GET /Users?filter=externalId eq "{github-user-id}"`.
- Use exponential backoff with jitter for retryable errors (429, 5xx).
- Failed webhook deliveries should be queued for retry. GitHub retries webhook delivery automatically, but the app should also maintain an internal dead-letter queue for operations that fail after SCIM API calls.
- Log all operations with correlation IDs (GitHub delivery ID) for audit and debugging.

---

## Initial Full Sync

When setup is complete, the app performs a full sync to seed the Entra tenant.

### Org Mode

1. **List all org members** via `GET /orgs/{org}/members` (paginated).
2. **Create each member** as an Entra user via SCIM `POST /Users`.
3. **List all teams** via `GET /orgs/{org}/teams` (paginated).
4. **Create each team** as an Entra group via SCIM `POST /Groups`.
5. **For each team, list members** via `GET /orgs/{org}/teams/{team_slug}/members` (paginated).
6. **Add members to each group** via SCIM `PATCH /Groups/{id}`.

### Enterprise Mode

1. **List all enterprise members** via the enterprise members REST API (paginated).
2. **Create each member** as an Entra user via SCIM `POST /Users`.
3. **List all enterprise teams** and create corresponding Entra groups.
4. **For each enterprise team, list members** and add them to the corresponding Entra group.
5. **List all orgs** in the enterprise, then for each org:
   a. **List all org-level teams** and create Entra groups.
   b. **For each team, list members** and add them to the corresponding group.

> Users are de-duplicated by `user.id` — if a user belongs to multiple orgs within the enterprise, only one Entra user is created.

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

The application needs a persistent store for configuration, mappings, and operational state. Because the app targets a single GitHub source and a single Entra tenant, the data model is simpler than a multi-tenant SaaS app.

### Tables

#### `config`

A single-row table holding the deployment configuration. Uses `CHECK (id = 1)` to enforce the single-row constraint.

| Column | Type | Description |
|---|---|---|
| `id` | INTEGER | Primary key (always 1) |
| `mode` | TEXT | `"org"` or `"enterprise"` |
| `github_installation_id` | BIGINT | GitHub App installation ID |
| `github_target` | TEXT | GitHub Org login (org mode) or Enterprise slug (enterprise mode) |
| `entra_tenant_id` | UUID | Microsoft Entra tenant ID |
| `entra_verified_domain` | TEXT | Domain used for UPN construction |
| `setup_complete` | BOOLEAN | Whether setup has finished |
| `created_at` | TIMESTAMP | |
| `last_sync_at` | TIMESTAMP | Last successful full sync |

#### `user_mappings`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `github_user_id` | BIGINT | GitHub user numeric ID (unique) |
| `github_login` | TEXT | GitHub username |
| `entra_user_id` | UUID | Entra/SCIM user ID |
| `provisioned_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

#### `group_mappings`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `github_team_id` | BIGINT | GitHub team numeric ID (unique) |
| `github_team_slug` | TEXT | GitHub team slug |
| `team_scope` | TEXT | `"org"` or `"enterprise"` — distinguishes org teams from enterprise teams. `CHECK (team_scope IN ('org', 'enterprise'))` |
| `entra_group_id` | UUID | Entra/SCIM group ID |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

#### `sync_log`

| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `event_type` | TEXT | e.g., "organization.member_added", "enterprise_team.created" |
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

- The webhook endpoint should enforce rate limiting.
- The SCIM client should respect Entra's rate limits (429 responses) with backoff.
- The OIDC endpoints should enforce rate limiting on authorization requests.

### Audit Logging

- All provisioning operations are logged in `sync_log` with GitHub delivery IDs for traceability.
- Authentication events (sign-ins through the OIDC IdP) are logged separately.
- Logs should not contain secrets, tokens, or PII beyond what is necessary for debugging.

---

## Configuration (Environment Variables)

The app is configured via environment variables at deployment time:

| Variable | Required | Description |
|---|---|---|
| `APP_MODE` | Yes | `"org"` or `"enterprise"` |
| `GITHUB_APP_ID` | Yes | GitHub App ID |
| `GITHUB_APP_PRIVATE_KEY` | Yes | PEM-encoded private key (or path to key file) |
| `GITHUB_WEBHOOK_SECRET` | Yes | HMAC secret shared with GitHub (App webhook and/or enterprise webhook) |
| `GITHUB_TARGET` | Yes | Org login (org mode) or enterprise slug (enterprise mode) |
| `ENTRA_TENANT_ID` | Yes | Microsoft Entra tenant ID |
| `ENTRA_CLIENT_ID` | Yes | Entra app registration client ID |
| `ENTRA_CLIENT_SECRET` | Yes | Entra app client secret (or cert path) |
| `ENTRA_VERIFIED_DOMAIN` | Yes | Verified domain for UPN construction |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `APP_HOST` | Yes | Public base URL of the app (e.g., `https://scim-app.example.com`) |
| `ENTERPRISE_TEAM_PREFIX` | No | Display name prefix for enterprise team groups (default: `[Enterprise]`). Enterprise mode only. |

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

6. **Enterprise team naming collisions:** Enterprise teams and org teams may share names. The app prefixes enterprise team group display names (e.g., `[Enterprise] team-name`), but the operator may want to configure this prefix. Document the default and make it configurable.

7. **Domain verification:** The Entra tenant must have a verified domain for UPN construction. The setup flow should validate this before completing the link.

8. **Enterprise webhook event coverage:** Enterprise webhooks are less mature than org-level App webhooks. The app should be tested against the actual events delivered by GitHub enterprise webhooks and fall back to periodic reconciliation for any gaps.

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
