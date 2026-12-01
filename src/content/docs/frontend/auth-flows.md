---
title: Auth Flows
description: Authentication implementation in the YAPTIDE frontend.
---

The frontend supports two login methods (**local login** and **SSO login**) and a demo mode that bypasses authentication entirely.

## Mode Selection

| Mode | Activated By | Backend Required |
|---|---|---|
| **Local login** (username/password) | Default (requires `ENABLE_LOCAL_USERS=true` on the backend) | Yes |
| **SSO login** (Keycloak / PLGrid) | `REACT_APP_KEYCLOAK_BASE_URL` (plus `_REALM` and `_CLIENT_ID`) | Yes + Keycloak |
| **Demo** (no auth) | `REACT_APP_TARGET=demo` | No |

### Configuration Cheat Sheet

| Setup | Frontend (`ui/.env`) | Backend | Login screen |
|---|---|---|---|
| Local development | nothing | `ENABLE_LOCAL_USERS=true` | username/password form |
| Production (PLGrid) | `REACT_APP_KEYCLOAK_BASE_URL`, `_REALM`, `_CLIENT_ID` | `KEYCLOAK_BASE_URL`, `KEYCLOAK_REALM`, `CERT_AUTH_URL`; `ENABLE_LOCAL_USERS` unset | "Connect with PLGrid" only |
| Staging / debugging | same as production | same as production, plus `ENABLE_LOCAL_USERS=true` | PLGrid button plus "Log in with username and password" link |
| Local Slurm + Keycloak | `REACT_APP_KEYCLOAK_BASE_URL=http://127.0.0.1:8080`, `_REALM=yaptide`, `_CLIENT_ID=yaptide-app` | `KEYCLOAK_BASE_URL=http://127.0.0.1:8080`, … | "Connect with PLGrid" |
| Demo | `REACT_APP_TARGET=demo` | none | no login |

## Login Screen Selection

`ConfigService.tsx` derives `ssoEnabled` directly from `Boolean(process.env.REACT_APP_KEYCLOAK_BASE_URL)` (no separate on/off flag), while `AuthService.tsx` tracks `localLoginStatus: 'checking' | 'enabled' | 'disabled'` learned from `GET /`.

Screen selection lives in a pure function, `chooseLoginScreen` (`src/WrapperApp/components/Login/chooseLoginScreen.ts`), which maps `{ sso, local }` and the user's selected method to one of four screens (`'sso' | 'local' | 'waitingForServer' | 'noLoginMethod'`):

| SSO in build (`ssoEnabled`) | Backend local accounts (`localLoginStatus`) | Screen | Switch link / back arrow |
|---|---|---|---|
| `true` | `'checking'` | `SsoLoginPanel` (PLGrid button) | no |
| `true` | `'disabled'` | `SsoLoginPanel` (PLGrid button) | no |
| `true` | `'enabled'` | User's choice (SSO by default) | yes (`canChooseLoginMethod`) |
| `false` | `'enabled'` | `LocalLoginPanel` (username/password form) | no |
| `false` | `'checking'` | Loading indicator (`waitingForServer`) | — |
| `false` | `'disabled'` | Configuration help message (`noLoginMethod`) | — |

`LoginPanel.tsx` simply switches on the returned `LoginScreen` and uses `canChooseLoginMethod()` as the single source of truth for showing the `"Log in with username and password"` link and back arrow.

## Local Login

### Login Flow

```typescript
// AuthService.tsx — simplified
const login = async (username: string, password: string) => {
  const response = await ky.post('auth/login', {
    json: { username, password },
    credentials: 'include'  // sends/receives httpOnly cookies
  });

  const { accessExp } = await response.json();

  // Store user info in localStorage for persistence across refreshes
  localStorage.setItem('user', JSON.stringify({ username }));

  // Start auto-refresh timer
  startRefreshTimer(accessExp);
};
```

### Auto-Refresh

The UI auto-refreshes the access token at **1/3 of its lifetime**:

```typescript
const startRefreshTimer = (accessExp: number) => {
  const now = Date.now() / 1000;
  const ttl = accessExp - now;
  const refreshIn = (ttl / 3) * 1000;  // milliseconds

  setTimeout(async () => {
    const response = await ky.get('auth/refresh', {
      credentials: 'include'
    });
    const { accessExp: newExp } = await response.json();
    startRefreshTimer(newExp);
  }, refreshIn);
};
```

This creates a self-sustaining refresh loop. If the refresh fails (e.g., refresh token expired), the user is logged out.

### Logout

```typescript
const logout = async () => {
  await ky.delete('auth/logout', { credentials: 'include' });
  localStorage.removeItem('user');
  // Reset the UI to the login tab
};
```

### Session Persistence

On page load, the UI checks `localStorage` for a saved user and attempts a token refresh:

```typescript
// On app load
const savedUser = localStorage.getItem('user');
if (savedUser) {
  try {
    await refreshToken();
    // Session restored
  } catch {
    localStorage.removeItem('user');
    // Session expired, show login
  }
}
```

## SSO Login (Keycloak)

### Configuration

Setting `REACT_APP_KEYCLOAK_BASE_URL` turns SSO on (`ssoEnabled = true`). Whenever it is set, `REACT_APP_KEYCLOAK_REALM` and `REACT_APP_KEYCLOAK_CLIENT_ID` are also required — `KeycloakAuthService.tsx` has no placeholder defaults and throws an error on incomplete configuration:

```typescript
const keycloak = new Keycloak({
  url: `${process.env.REACT_APP_KEYCLOAK_BASE_URL}/auth/`,
  realm: process.env.REACT_APP_KEYCLOAK_REALM,
  clientId: process.env.REACT_APP_KEYCLOAK_CLIENT_ID
});
```

### Init Options

```typescript
keycloak.init({
  onLoad: 'check-sso',
  pkceMethod: 'S256',
  silentCheckSsoRedirectUri: `${window.location.origin}/silent-check-sso.html`,
  checkLoginIframe: false
});
```

- **`check-sso`** — checks for existing session without forcing login
- **`pkceMethod: 'S256'`** — PKCE with SHA-256 challenge (prevents authorization code interception)
- **`silentCheckSsoRedirectUri`** — invisible iframe for session checks without page reload

### Token Exchange

After Keycloak authentication, the frontend exchanges the Keycloak token with the YAPTIDE backend:

```typescript
const exchangeKeycloakToken = async () => {
  const response = await ky.post('auth/keycloak', {
    headers: {
      Authorization: `Bearer ${keycloak.token}`
    },
    credentials: 'include'
  });

  const { accessExp } = await response.json();
  startRefreshTimer(accessExp);
};
```

The backend validates the Keycloak token, creates/updates the user, and issues local JWT cookies.

### Auto-Refresh

Keycloak tokens are refreshed independently of the YAPTIDE tokens:

```typescript
// Refresh Keycloak token when < 5 minutes remaining
keycloak.onTokenExpired = () => {
  keycloak.updateToken(300).then((refreshed) => {
    if (refreshed) {
      // Re-exchange with backend
      exchangeKeycloakToken();
    }
  });
};
```

### PLGrid Service Check

The UI checks the Keycloak token for PLGrid service claims:

```typescript
const hasYaptideAccess = keycloak.tokenParsed?.PLG_YAPTIDE_ACCESS === true;

if (!hasYaptideAccess) {
  // Show dialog: "You need to enroll in the YAPTIDE PLGrid service"
  showServiceRejectionDialog();
}
```

## Demo Mode

When `REACT_APP_TARGET=demo`:

```typescript
// ConfigService.tsx
const demoMode = process.env.REACT_APP_TARGET === 'demo';

// AuthService.tsx
if (config.demoMode) {
  // Skip all auth logic
  // User is "anonymous"
  // No backend communication
  return;
}
```

In demo mode:
- The login tab is hidden
- No API calls are made
- Only Geant4 Wasm simulations work
- No results are persisted

## Server Reachability

`AuthService.tsx` includes a **reachability poller** that periodically queries `GET /` on the backend. In addition to checking reachability, that endpoint reports `local_users_enabled` (converted to `localUsersEnabled` by `snakeToCamelCase`), which updates `localLoginStatus`:

```typescript
const reachServer = () => {
  if (demoMode) return Promise.resolve(setIsServerReachable(false));

  return kyIntervalRef
    .get('')
    .json<ResponseRoot>()
    .then((r) => {
      // Older backends omit local_users_enabled and accept local accounts.
      setLocalLoginStatus(r.localUsersEnabled === false ? 'disabled' : 'enabled');
      return !!r.message;
    })
    .then((status) => setIsServerReachable(status))
    .catch(() => setIsServerReachable(false));
};
```

A failed request marks the server unreachable without changing `localLoginStatus` (so the local-login link never flashes while waiting for the first response on SSO-only deployments). When the server is unreachable, the UI shows a notification and disables remote simulation submission (Geant4 Wasm continues to work).

## The `authKy` Client

`AuthService` exports an `authKy` HTTP client — a pre-configured `ky` instance with:

```typescript
const authKy = ky.create({
  prefixUrl: config.backendUrl,
  credentials: 'include',
  hooks: {
    afterResponse: [snakeToCamelTransformer]
  }
});
```

All backend API calls in the frontend use `authKy` to ensure cookies are sent and responses are camelCased.
