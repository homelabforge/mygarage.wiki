# Authentication

Configure user authentication and access control for MyGarage. Choose between no authentication, local JWT authentication, or OIDC/SSO integration.

---

## Authentication Modes

MyGarage supports three authentication modes:

| Mode | Use Case | Security Level | Setup Complexity |
|------|----------|----------------|------------------|
| **None** | Local, testing, single-user behind firewall | ⚠️ Low | Easy |
| **Local** | Single-user or family deployments, traditional login | ✅ High | Easy |
| **OIDC** | Multi-user, enterprise SSO, centralized authentication | ✅ Very High | Medium |

---

## No Authentication Mode (Default)

### Overview

- **Default mode** on first install
- No login required - anyone with URL can access
- ⚠️ **NOT RECOMMENDED for public-facing deployments**
- Best for local testing or behind trusted reverse proxy with external auth

### Security Warnings

When running in `none` mode, MyGarage:
- Logs "⚠️  SECURITY WARNING: Authentication is disabled (auth_mode='none')" at startup
- Shows **No Authentication Enabled** in the **Authentication Mode** card
  (Settings → System), unless it detects an authenticating reverse proxy

### When to Use

✅ **Appropriate**:
- Local development (`localhost` only)
- Single-user homelab behind firewall
- Behind reverse proxy with authentication (Authelia, oauth2-proxy)
- Testing/demo environments

❌ **Never Use When**:
- Exposed to public internet
- Contains sensitive data (loan docs, insurance)
- Multiple users accessing

### Configuration

After MyGarage is running, set the authentication mode in the web UI:

1. Visit **Settings → System**
2. In the **Authentication Mode** card, click **None**
3. It saves automatically and takes effect immediately

---

## Local Authentication Mode

### Overview

- Traditional username/password authentication
- JWT-based sessions with HttpOnly cookies
- Argon2id password hashing (100MB memory cost, time cost 2)
- Multi-user support with role-based access control
- Recommended for most self-hosted deployments

### Security Features

- ✅ **Argon2id Hashing** - Industry-leading password hashing
- ✅ **JWT Tokens** - Stateless session management
- ✅ **HttpOnly Cookies** - Prevent XSS attacks
- ✅ **SameSite Protection** - CSRF mitigation
- ✅ **Rate Limiting** - 5 login attempts per minute
- ✅ **Secure Flag** - Auto-enabled in production (HTTPS)

### Enabling Local Auth

**Via Web UI**:
1. Visit **Settings → System**
2. In the **Authentication Mode** card, click **Local**
3. It saves automatically and takes effect immediately
4. Reload the page: you'll see the sign-in page. Click **Register here** to
   create the first account

**JWT Secret**: Auto-generated and saved to `/data/secret.key` on first startup. **Back up this file** — losing it invalidates all existing login sessions.

**Optional Environment Variable** (Advanced):
```bash
JWT_COOKIE_SECURE=auto  # auto (default), true (HTTPS only), false (HTTP allowed)
```

### First User Registration

After enabling local auth:

1. Visit the web interface
2. On the sign-in page, click **Register here**
3. Fill in:
   - **Username** - Used to sign in
   - **Email**
   - **Password**
   - **Confirm Password**
4. Click **"Create Account"**
5. First user automatically becomes **admin**

Registration is only open while there are no users. After that, an admin adds
users (below).

### Password Requirements

8 to 100 characters, with at least one each of:
- Uppercase letter
- Lowercase letter
- Number
- Special character (`!@#$%^&*(),.?":{}|<>`)

### User Management

#### Adding Users (Admin Only)

1. Login as admin
2. Go to **Settings → System** and click **Manage Family** in the **Family
   Management** card
3. Turn on **Multi-user mode** (needed once, before adding users)
4. Click **"Add User"**
5. Fill in:
   - **Username**, **Email**, **Password**, **Confirm Password**
   - **Role** - User or Admin
   - **Active User** - Inactive users cannot log in
6. Click **"Create"**
7. Share credentials with new user (securely!)

#### User Roles

**Admin**:
- ✅ Access all vehicles
- ✅ Manage users (add, edit, delete)
- ✅ Configure system settings
- ✅ View all service records and documents
- ✅ Export all data

**Standard User**:
- ✅ Access their own vehicles and vehicles shared with them
- ✅ Add/edit records on vehicles they own or have write access to
- ❌ Cannot manage users
- ❌ Cannot change instance settings: Settings shows only their own cards, and
  the File Management, Notifications and Backup & Restore tabs are hidden
- ❌ Cannot access other users' vehicles unless shared

#### Shared Vehicles

A vehicle can be shared with other users:

1. Go to vehicle detail page
2. Click **"Share"**
3. Click **"Share with another user"**, pick the user and **Read** or
   **Write** permission
4. Click **"Share"**

See [Family Multi-User](Family-Multi-User) for what each permission allows.

#### Password Reset (Admin)

If user forgets password:

1. Login as admin
2. Go to **Settings → System → Manage Family**
3. Click the key icon (**Reset password**) on the user's card
4. Enter a new password and confirm it
5. Click **"Update"**

This works for local accounts only, not OIDC users.

#### Password Change (Admin)

An admin changes their own password under **Settings → System → Manage Family
→ Configure Auth**, in the **Change Password** section: enter the current
password and the new one twice.

---

## OIDC/SSO Authentication

### Overview

- Integrate with external identity providers
- Centralized user management
- Single Sign-On (SSO) across services
- Enterprise-grade security
- Supports: Authentik, Keycloak, Google, Azure AD, Okta, and any standards-compliant OIDC provider

### Supported OIDC Providers

| Provider | Tested | Configuration Complexity |
|----------|--------|--------------------------|
| **Authentik** | ✅ Yes | Medium |
| **Keycloak** | ✅ Yes | Medium |
| **Google Workspace** | ✅ Yes | Easy |
| **Azure AD (Entra ID)** | ✅ Yes | Medium |
| **Okta** | ⚠️ Should work | Medium |
| **Auth0** | ⚠️ Should work | Easy |
| **Generic OIDC** | ✅ Yes | Varies |

### OIDC Requirements

Your OIDC provider must support:
- OpenID Connect (OIDC) protocol
- Authorization Code Flow
- ID tokens with `email` claim

### Self-Hosted Provider on a Private IP

MyGarage refuses to fetch OIDC metadata from an issuer that resolves to a private/internal IP (SSRF protection). If your provider is self-hosted and its public hostname resolves to a private/LAN address on your network (split-horizon DNS), allow-list that hostname:

```bash
MYGARAGE_TRUSTED_HOSTS=auth.example.com  # comma-separated hostnames, IPs, or CIDRs
```

This relaxes the private-IP check for the listed hosts only; all other SSRF protections remain in effect.

### Enabling OIDC Auth

**Via Web UI**:
1. Visit **Settings → System**
2. In the **Authentication Mode** card, click **OIDC**, then **Configure OIDC**
3. Configure OIDC settings:
   - **Provider Name** - Display name (e.g., "Authentik")
   - **Issuer URL** - Your OIDC provider's issuer endpoint
   - **Client ID** - From your identity provider
   - **Client Secret** - From your identity provider
   - **Callback URL** - Read-only; **Copy** it into your provider's redirect URIs
   - **Scopes** - Required scopes (default: `openid profile email`)
4. Click **"Test Connection"** to check MyGarage can reach the provider
5. Changes save automatically and take effect immediately
6. Visit the web interface → click **"Sign in with <Provider Name>"**

### Configuration Examples

#### Authentik

1. **Create an application + provider in Authentik**:
   - Applications → Applications → Create; Name: `MyGarage`, Slug: `mygarage`
   - Add a new OAuth2/OIDC provider, Client Type: **Confidential**
   - Redirect URI: copy the **Callback URL** shown in MyGarage's OIDC settings

2. **MyGarage UI Configuration** (Settings → System → Configure OIDC):
   - **Provider Name**: `Authentik`
   - **Issuer URL**: `https://auth.example.com/application/o/mygarage/`
   - **Client ID** / **Client Secret**: from the Authentik provider
   - **Scopes**: `openid profile email`

#### Keycloak

1. **Create Client in Keycloak**:
   - Go to **Clients → Create Client**
   - Client ID: `mygarage`
   - Client Protocol: `openid-connect`
   - Access Type: **Confidential**

2. **Configure Client**:
   - Valid Redirect URIs: Copy from MyGarage UI after configuration
   - Web Origins: `https://mygarage.example.com`
   - Get client secret from **Credentials** tab (copy this!)

3. **MyGarage UI Configuration** (Settings → System → Configure OIDC):
   - **Provider Name**: `Keycloak`
   - **Issuer URL**: `https://keycloak.example.com/realms/myrealm`
   - **Client ID**: `mygarage`
   - **Client Secret**: Paste from Keycloak
   - **Scopes**: `openid profile email`
   - Copy **Callback URL** and add to Keycloak client

#### Google Workspace

1. **Create OAuth 2.0 Client in Google Cloud Console**:
   - Go to https://console.cloud.google.com/apis/credentials
   - **Create Credentials → OAuth 2.0 Client ID**
   - Application type: **Web application**
   - Authorized redirect URIs: Copy from MyGarage UI after configuration

2. **Copy Client ID and Secret** (shown after creation)

3. **MyGarage UI Configuration** (Settings → System → Configure OIDC):
   - **Provider Name**: `Google`
   - **Issuer URL**: `https://accounts.google.com`
   - **Client ID**: Paste from Google (e.g., `123456.apps.googleusercontent.com`)
   - **Client Secret**: Paste from Google
   - **Scopes**: `openid profile email`
   - Copy **Callback URL** and add to Google Cloud Console

#### Azure AD (Entra ID)

1. **Register Application in Azure Portal**:
   - Go to **Azure Active Directory → App registrations**
   - Click **"New registration"**
   - Name: MyGarage
   - Redirect URI: Copy from MyGarage UI after configuration

2. **Configure Application**:
   - Copy **Application (client) ID**
   - Copy **Directory (tenant) ID**
   - Go to **Certificates & secrets** → Create new client secret
   - Copy secret value (shown only once!)

3. **MyGarage UI Configuration** (Settings → System → Configure OIDC):
   - **Provider Name**: `Azure AD`
   - **Issuer URL**: `https://login.microsoftonline.com/<tenant-id>/v2.0` (replace `<tenant-id>`)
   - **Client ID**: Paste Application (client) ID
   - **Client Secret**: Paste client secret value
   - **Scopes**: `openid profile email`
   - Copy **Callback URL** and add to Azure app registration

### OIDC User Management

#### Automatic User Creation

When a user logs in via OIDC for the first time (with **Auto-create users on
first login** on, the default):
- MyGarage creates user account automatically
- Email from OIDC `email` claim is used
- First user becomes **admin**
- Subsequent users are **standard users**

#### Role Assignment

**Option 1: Manual (in MyGarage)**:
- Admin logs in
- Goes to **Settings → System → Manage Family**
- Edits the user (**Edit user**) and sets **Role** (User or Admin)

**Option 2: OIDC Admin Group**:
In **Settings → System → Configure OIDC**, set **Admin Group (Optional)** to a group name from your provider's `groups` claim. Users in that group get admin when their account is created; everyone else is a standard user.

### OIDC Troubleshooting

#### "Invalid redirect URI" Error

**Cause**: Redirect URI mismatch between OIDC provider and MyGarage

**Fix**: In **Settings → System → Configure OIDC**, copy the exact **Callback URL** MyGarage shows into your provider. Match protocol (`https://`), domain, and the `/api/auth/oidc/callback` path; watch trailing slashes.

#### "Invalid client secret" Error

**Cause**: Client secret incorrect or expired

**Fix**: Regenerate the secret in your provider and paste it into **Settings → System → Configure OIDC** (it saves automatically).

#### "Email claim not found" Error

**Cause**: OIDC provider not returning email in ID token

**Fix**:
1. Ensure `email` scope is requested
2. Configure OIDC provider to include `email` claim in ID token
3. Some providers require explicit consent for email scope

---

## Switching Authentication Modes

### From None → Local

1. Visit **Settings → System**
2. In the **Authentication Mode** card, click **Local** (saves automatically)
3. Reload, then click **Register here** on the sign-in page to create the first user

### From None → OIDC

1. Configure OIDC provider (create client - see examples above)
2. Visit **Settings → System**
3. In the **Authentication Mode** card, click **OIDC**, then **Configure OIDC**
4. Configure OIDC settings (provider, client ID, secret, etc.); they save automatically
5. Visit web interface → Click **"Sign in with <Provider Name>"**

### From Local → OIDC

Existing local accounts are kept and linked on each user's first OIDC sign-in:
- If the OIDC email matches a local account, that account is linked
  automatically.
- If only the username matches, MyGarage asks for that account's local password
  once to link it (**Link Account**).

Accounts with a password can still sign in with it alongside SSO.

---

## Session Management

### JWT Token Expiration

- **Default lifetime**: 2 hours
- Sessions expire after this window; users must re-authenticate.

### Logout

Users can manually logout:
1. Click the gear icon in the top bar (**Quick settings**), or the logout
   button beside it on desktop
2. **"Logout"**
3. JWT cookie deleted
4. Redirected to login page

### Session Timeout

If inactive for longer than JWT expiration:
- Session expires
- User redirected to login
- Must re-authenticate

---

## Security Best Practices

### JWT Secret

- Auto-generated and stored at `/data/secret.key` — no manual setup needed.
- **Back up `/data/secret.key`**: losing it invalidates all existing login sessions.
- Unique per instance. Only set `MYGARAGE_SECRET_KEY` if you must share one secret across replicas.

### HTTPS (Required for Production)

- ✅ **Always use HTTPS** - JWT cookies require secure flag
- ✅ **Use reverse proxy** - Traefik, Nginx, Caddy with Let's Encrypt
- ❌ **Never use HTTP in production** - Session hijacking risk

### Password Policies

- ✅ **Enforce strong passwords** - Min 12 characters, complexity
- ✅ **Educate users** - No password reuse, use password manager
- ✅ **Require password changes** - After security incidents
- ❌ **Don't share accounts** - Each user gets own account

### Rate Limiting

Built-in rate limits (per IP):
- **Auth endpoints** (login, registration, password change/reset): 5 requests per minute

Exceeding the limit returns HTTP 429 until the window passes.

---

## Multi-User Scenarios

### Family Deployment

- **Mode**: Local authentication
- **Users**: 2-4 users (family members)
- **Vehicles**: Shared (all family members see all vehicles)
- **Setup**: Each family member has own account, all vehicles shared

### Small Business Garage

- **Mode**: Local or OIDC authentication
- **Users**: 5-20 employees
- **Vehicles**: Each driver sees the vehicles they own or that are shared with them
- **Setup**: Admin transfers or shares each vehicle to its driver

### Enterprise SSO

- **Mode**: OIDC with Okta/Azure AD
- **Users**: 50+ employees
- **Vehicles**: Admins see all, users see their own and shared vehicles
- **Setup**: An OIDC admin group grants the admin role

---

## Need Help?

- **OIDC Configuration Issues** - See [Troubleshooting Guide](Troubleshooting.md#oidc-authentication)
- **Login Problems** - See [FAQ](FAQ.md#authentication)
- **Security Questions** - See [SECURITY.md](https://github.com/homelabforge/mygarage/blob/main/SECURITY.md)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Configure [Database](Database-Configuration) or set up [Reverse Proxy](Reverse-Proxy).
