# Node.js / TypeScript SDK (`js-xauthconnect`)

TypeScript-first OIDC / OAuth 2.0 client built on [`openid-client`](https://github.com/panva/openid-client) v6 for Node.js `>= 20` (native ESM).

- **Repository:** [newlandpe/js-xauthconnect](https://github.com/newlandpe/js-xauthconnect)

## Installation

```bash
npm install js-xauthconnect openid-client
```

## Initialization

### OIDC Discovery (Recommended)

```typescript
import { XAuthConnect } from 'js-xauthconnect';

const xauth = new XAuthConnect({
    issuer: 'https://auth.example.com',
    clientId: 'your-client-id',
    clientSecret: 'your-client-secret',
    redirectUri: 'https://your-app.example.com/callback',
    scope: ['openid', 'profile', 'economy:balance'],
    // allowInsecureRequests: true, // Local HTTP development ONLY
});

await xauth.initialize();
```

### Manual Metadata (Offline / Internal Discovery)

```typescript
const xauth = new XAuthConnect({
    issuer: 'https://auth.example.com',
    clientId: 'your-client-id',
    clientSecret: 'your-client-secret',
    redirectUri: 'https://your-app.example.com/callback',
    serverMetadata: {
        issuer: 'https://auth.example.com',
        authorization_endpoint: 'https://auth.example.com/authorize',
        token_endpoint: 'https://auth.example.com/token',
        userinfo_endpoint: 'https://auth.example.com/user',
        introspection_endpoint: 'https://auth.example.com/introspect',
        revocation_endpoint: 'https://auth.example.com/revoke',
        jwks_uri: 'https://auth.example.com/jwks',
    },
});

await xauth.initialize();
```

## Express Flow Example

```typescript
import express from 'express';
import session from 'express-session';
import { XAuthConnect } from 'js-xauthconnect';

const app = express();
app.use(session({ secret: process.env.SESSION_SECRET!, resave: false, saveUninitialized: false }));

const xauth = new XAuthConnect({
    issuer: 'https://auth.example.com',
    clientId: process.env.XAUTH_CLIENT_ID!,
    clientSecret: process.env.XAUTH_CLIENT_SECRET!,
    redirectUri: 'https://your-app.example.com/callback',
    scope: ['openid', 'profile', 'economy:balance'],
});

await xauth.initialize();

app.get('/login', async (req, res) => {
    const auth = await xauth.createAuthorizationUrl();
    (req.session as any).oauth = {
        state: auth.state,
        codeVerifier: auth.codeVerifier,
        nonce: auth.nonce,
    };
    res.redirect(auth.url);
});

app.get('/callback', async (req, res) => {
    const oauth = (req.session as any).oauth;
    if (!oauth) return res.status(400).send('Missing OAuth session state.');
    delete (req.session as any).oauth;

    const tokens = await xauth.handleCallback(req.originalUrl, {
        codeVerifier: oauth.codeVerifier,
        expectedState: oauth.state,
        expectedNonce: oauth.nonce,
    });

    const user = await xauth.getUserInfo(tokens);
    res.json({
        id: user.getId(),
        nickname: user.getNickname(),
        balance: user.getScope('economy:balance'),
    });
});
```

## API Summary

### `XAuthConnect`

- `initialize()` — runs discovery / applies `serverMetadata` (**required before other calls**).
- `getConfiguration()` — returns the underlying `openid-client` `Configuration`.
- `createAuthorizationUrl(options?)` — returns `{ url, state, codeVerifier, nonce? }`.
- `handleCallback(callbackUrl, options)` — validates `state`, PKCE `code_verifier`, `nonce`, and RS256 `id_token` via JWKS.
- `getUserInfo(tokensOrAccessToken, expectedSubject?)` — fetches UserInfo and returns `XAuthConnectUser`.
- `refreshToken(refreshToken, parameters?)` — rotates tokens (store the newly returned `refresh_token` immediately).
- `introspectToken(token, tokenTypeHint?)` / `revokeToken(token, tokenTypeHint?)` — calls `/introspect` and `/revoke`.

### `XAuthConnectUser`

- `getId()` — `sub` claim.
- `getNickname()` — fallback order: `preferred_username` → `name` → `nickname` → `sub`.
- `getScope(scope)` — custom scope value (e.g. `economy:balance`).
- `toJSON()` — shallow copy of all UserInfo claims.
