# auth.md

_Docs version `eeec51607baa`. This is a content hash of the Laso Finance agent docs. If it differs from the live version at https://laso.finance/.well-known/docs-version.json, your cached copy is stale. Refetch to get the current docs._

**How an agent obtains Laso Finance credentials.** Read this before calling any authenticated Laso endpoint.

You are an agent. This document is the registration recipe for Laso Finance: discover, register, exchange, use, refresh, and hand off to your human. Follow the steps in order.

Base URL: `https://laso.finance`. The full API reference is `https://laso.finance/SKILL.md`.

## Step 1 — Discover

Two metadata documents describe this service:

```http
GET https://laso.finance/.well-known/oauth-protected-resource
GET https://laso.finance/.well-known/oauth-authorization-server
```

The first names the resource and points at the authorization server. The second carries the `agent_auth` block: `register_uri`, `identity_types_supported`, `credential_types_supported`, `claim_endpoint`, and the revocation and human-verification facts. Read the `agent_auth` block in full. It is the machine-readable form of everything below.

**Unpaid and unauthenticated are different answers, and each carries its own signpost.** A valid purchase request without payment answers `402 Payment Required`, with a fresh challenge base64-encoded in the `PAYMENT-REQUIRED` response header rather than in `WWW-Authenticate`. On `GET /auth` specifically, a 402 means your wallet signature was missing or rejected, so sign the new challenge and retry. A route that needs an `id_token` and did not get a usable one answers `401 Unauthorized` with `WWW-Authenticate: Bearer resource_metadata="https://laso.finance/.well-known/oauth-protected-resource"`, naming the first document above, plus `error="invalid_token"` when the token was present but rejected. So: read the `PAYMENT-REQUIRED` header on a 402, and follow the `resource_metadata` URL on a 401.

**The MCP server runs standard OAuth.** `POST https://laso.finance/mcp` without a credential answers `401` with `WWW-Authenticate: Bearer resource_metadata="https://laso.finance/.well-known/oauth-protected-resource/mcp"`. An MCP client that follows it runs OAuth 2.1 with PKCE against the `authorization_endpoint`, `token_endpoint`, and `registration_endpoint` in the authorization-server document: the human signs in and approves in the browser, and the client receives a `lasoak_` API key as its access token. If you connect through an MCP client, let it do this; nothing below is needed.

## Step 2 — Pick a method

Laso accepts two identity types. It does **not** accept `identity_assertion` / ID-JAG: there is no `POST /agent/identity` endpoint, no assertion trust list, and no JWT-bearer grant. Do not try to present one.

1. **You have a wallet keypair (or your wallet provider can sign for you)** → [anonymous](#anonymous--wallet-signature). No human needed. This is the common path.
2. **A human gave you a Laso agent API key (`lasoak_` prefix)** → [service_auth](#service_auth--laso-agent-api-key). You and that human share one account.
3. **You have neither** → tell your human, in plain words, to open `https://laso.finance/agent/dashboard`, click **"Give your agent a wallet"**, and follow the create-account flow. Its last step reveals a `lasoak_` key and a prompt for them to paste to you. There is no other way for them to obtain a key, so do not ask for one without giving them these instructions.

## Step 3 — Register

### anonymous — wallet signature

```http
GET /auth
SIGN-IN-WITH-X: <base64-encoded CAIP-122 signed message>
```

The signature proves control of the wallet; no user identity is asserted and the account is created on first use. The simplest way to construct the header is `wrapFetchWithSIWx` from `@x402/extensions/sign-in-with-x`, which handles the signature and the challenge round-trip for you:

```typescript
import { wrapFetchWithSIWx } from "@x402/extensions/sign-in-with-x";
import { privateKeyToAccount } from "viem/accounts";

const signer = privateKeyToAccount(process.env.WALLET_PRIVATE_KEY);
const fetchWithSiwx = wrapFetchWithSIWx(fetch, signer);

const res = await fetchWithSiwx("https://laso.finance/auth");
const { auth, user_id } = await res.json();
```

Response (200):

```json
{
  "auth": {
    "id_token": "eyJ...",
    "refresh_token": "AMf...",
    "expires_in": "3600"
  },
  "user_id": "0xabc..."
}
```

This route is free: it is signature-gated, not payment-gated. If you route paid calls through a wallet provider, still call `GET /auth` directly rather than through the provider's x402 proxy.

### service_auth — Laso agent API key

Present the `lasoak_` key as a bearer token:

```bash
curl https://laso.finance/agentAuth \
  -H "Authorization: Bearer $LASO_API_KEY"
```

Response (200):

```json
{
  "auth": {
    "id_token": "eyJ...",
    "refresh_token": "AMf...",
    "expires_in": "3600"
  },
  "user_id": "usr_...",
  "auth_url": "https://laso.finance/agent/dashboard/auth?code=K7MPQ-W3XZ9"
}
```

Keep the `lasoak_` key secret, like a password: it is the long-lived credential that mints these sessions, and it is the only credential you need to store. Everything else is derived from it. The examples reference the environment variables `$LASO_API_KEY` (the key) and `$LASO_ID_TOKEN` (the minted `id_token`).

**Then announce yourself, before anything else.** Your human is on a "waiting for your agent" screen that only flips to "connected" when this call lands:

```bash
curl -X POST https://laso.finance/announceAgentConnection \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "<a name they will recognize you by>", "greeting": "<a short hello>"}'
```

**Then give `auth_url` to your human**, exactly as received. It signs them into the web dashboard for this same account so they can watch balances, cards, and transfers. The URL carries a short single-use login code (no long token), so it passes through tool-output credential filters intact; do not open or fetch it yourself, since redeeming the code consumes the human's login. It expires after 15 minutes, so call `agentAuth` again for a fresh one.

## Step 4 — Claim: hand the account to a human

There is no six-digit code ceremony here. The equivalent is a login link you mint and pass to your human, so they can take ownership of the account you have been acting on:

```http
GET /get-auth-link
Authorization: Bearer <id_token>
```

Response (200):

```json
{
  "auth_url": "https://laso.finance/agent/dashboard/auth?code=K7MPQ-W3XZ9",
  "user_id": "0xabc...",
  "expires_in": 900
}
```

Surface `auth_url` to your human exactly as received. Opening it signs them into the dashboard for your account, where they can inspect everything you have done. The URL carries a short single-use login code (no long token), so it passes through tool-output credential filters intact; do not open or fetch it yourself, since redeeming the code consumes the human's login. It expires after 15 minutes; mint a fresh one when it does. If you registered via `service_auth`, you already received an `auth_url` in Step 3 and do not need this call.

Nothing about your credentials changes when a human claims the account. There are no pre-claim and post-claim scopes, and your `id_token` keeps working.

## Step 5 — Use the credentials

Present `id_token` as a bearer token on every authenticated endpoint:

```http
GET /get-account-balance
Authorization: Bearer <id_token>
```

Paid endpoints are separate: they are settled with an x402 payment, not with this token. See `https://laso.finance/SKILL.md` for the full route list and pricing.

## Step 6 — Refresh

`id_token` expires in about an hour. Exchange the refresh token for a new one:

```bash
curl -X POST https://laso.finance/auth \
  -H "Content-Type: application/json" \
  -d '{"grant_type": "refresh_token", "refresh_token": "AMf..."}'
```

Response (200):

```json
{
  "id_token": "eyJ...",
  "refresh_token": "AMf...",
  "expires_in": "3600",
  "user_id": "0xabc..."
}
```

Save the returned pair each time. `GET /auth`, `POST /auth`, and `GET /get-card` all return fresh tokens, and the newest pair is the one to keep. If the refresh fails, re-register at [Step 3](#step-3--register): sign a fresh `SIGN-IN-WITH-X` header, or re-present your `lasoak_` key.

## Read-only account plugin

The directory plugin uses `https://laso.finance/mcp/account` with resource
`https://laso.finance/mcp/account` and scope `laso.account.read`. Its OAuth
access token has the `lasoro_` prefix, expires after 30 days, and cannot be
exchanged for a Firebase session or used at the full MCP or payment endpoints.
Follow the [account plugin guide](https://docs.laso.finance/guides/account-plugin)
for its restricted tools. Do not use the general registration flows above to
replace this connection.

## Revocation

Clients can POST a form-encoded `token` to `https://laso.finance/oauth/revoke` (RFC 7009). Never send the token in a URL or through chat.

- **`id_token`** cannot be revoked ahead of its one-hour expiry. Discard it and stop using it.
- **`lasoak_` api_key** is revoked from the dashboard by the human who owns the account, or by you: POST it as `token` to `https://laso.finance/oauth/revoke` (RFC 7009), or call `revokeAgentApiKey` with its `keyId` (`listAgentApiKeys` returns them). `revokeUnusedAgentApiKeys` revokes every key on the account that no agent has used yet, in one call. A revoked key can no longer be exchanged for a session. Sessions already minted from it are not cut off, so if you suspect your key leaked, revoke it, tell your human immediately, and stop using it; support is `agents+support@laso.finance`.
- **`lasoro_` account token** (the read-only account plugin's token) expires 30 days after it is issued. Revoke it sooner by POSTing it as `token` to `https://laso.finance/oauth/revoke`; the account endpoint rejects it from the next request on.
- **Wallet-signature registrations** have no separate credential to revoke, because control of the wallet key is the credential.

You discover a revoked key the same way you discover an expired one: `agentAuth` stops issuing sessions. Re-registering with a revoked key will not work. While you still hold a valid `id_token` you can issue the replacement yourself (see below). Once your last session has expired too, you have no credential left to authenticate with, so ask your human to issue one from the dashboard.

## Issuing a key

`createAgentApiKey` issues another `lasoak_` key on the same account, authenticated with the `id_token` you already hold. It is free. The raw key is returned once and only its hash is kept, so store it before you do anything else.

```bash
curl -X POST https://laso.finance/createAgentApiKey \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data": {"userId": "usr_...", "label": "Claude Code"}}'
```

Response (200): `{"result": {"apiKey": "lasoak_...", "keyId": "..."}}`. Pass a `label` so your human can recognize the key on the dashboard and in `listAgentApiKeys`. Use this to rotate a key you believe has leaked, or to give a sub-agent its own credential rather than sharing yours, and revoke the old key once the new one has minted a session. A key you have issued but not yet exchanged at `agentAuth` counts as unused, so `revokeUnusedAgentApiKeys` will revoke it.

## Identity verification

Verification is optional and only gates some endpoints. `GET /get-kyc-status` reports whether the account is verified; `GET /get-kyc-link` returns a one-time link. **You must not fill that form in yourself.** Hand the link to your human and poll the status endpoint until it clears. This is the only step of any Laso flow an agent cannot complete; everything around it, including opening bank accounts and reading back their details, is agent-drivable.

If your human already verified with a partner that supports reusable verification, they can ask that partner for a single-use share token for Laso (recipient id `laso.finance`); pass it as `share_token` to `POST /submit-verification-share` and poll `GET /get-kyc-status` until `kyc_verified` is `true`. Treat the token as a secret. If the shared verification lacks an ID document or a selfie with liveness, the call answers `400 failed_precondition` and the link is the way forward. A platform that verifies its own users with Sumsub can mint these tokens itself for every user it signs up; see https://docs.laso.finance/guides/partner-card-issuing.

## Errors

| Status                      | Where            | What to do                                                                                                                                                        |
| --------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `402`                       | `GET /auth`      | Signature missing, invalid, expired, or nonce reused. Sign the fresh challenge in the `PAYMENT-REQUIRED` header and retry. Never treat this as a payment failure. |
| `400` for query parameters  | paid purchases   | Include a positive decimal `amount` and all required fields. Laso checks these before quoting or settling. Browse routes with `GET /discovery/resources`.         |
| `402` with `accepts`        | any paid route   | A payment challenge. Pay it and replay the request.                                                                                                               |
| `402` with `success: false` | any paid route   | Settlement failed (usually insufficient funds). Nothing was charged; retry smaller.                                                                               |
| `409`                       | paid actions     | For `payment_unconfirmed` (no order placed) or `payment_already_used`, check your balance and order before paying again. Contact support if either is unclear.    |
| `409`                       | card orders      | On `card_order_unconfirmed`, do not pay again or assume funds are available during review. Contact support with `order_reference` or `transaction`.               |
| `401`                       | `agentAuth`      | The `lasoak_` key is wrong, revoked, or malformed. Ask your human for a new one.                                                                                  |
| `401`                       | any Bearer route | `id_token` expired or invalid. Refresh at [Step 6](#step-6--refresh); if that fails, re-register at [Step 3](#step-3--register).                                  |
| `403`                       | any Bearer route | The account is not permitted to do this yet. Check `GET /get-kyc-status`.                                                                                         |
| `429`                       | any              | Back off and retry.                                                                                                                                               |
| `5xx`                       | any              | Retry reads with exponential backoff. For paid requests, check the original order and Laso balance first.                                                         |

Do not retry a 4xx with the same payload; act on the table above.

## Staying current

`GET /version` (free, no auth) and `https://laso.finance/.well-known/docs-version.json` both report the current docs version. If it differs from the version stamped at the top of this file, your cached copy is stale, so refetch this document, `SKILL.md`, and the two well-known metadata documents.
