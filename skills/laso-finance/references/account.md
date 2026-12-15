# Account, verification, withdrawals, and webhooks

Read this reference only for this task. For setup and session renewal, use [SKILL.md](https://laso.finance/SKILL.md). For managed accounts, the helper saves a usable token at `~/.laso/credentials.json`. In the same shell operation as the examples below, load it with `export LASO_ID_TOKEN="$(jq -r .id_token ~/.laso/credentials.json)"`; exports in separate tool calls may not persist.

## Two balances: the account balance and the agent wallet

A managed account has two separate pots of money. They report different numbers, and both are correct.

|                  | Agent wallet                                                   | Account balance                                             |
| ---------------- | -------------------------------------------------------------- | ----------------------------------------------------------- |
| What it is       | An on-chain Solana wallet holding USDC                         | A ledger held by Laso                                       |
| Read it with     | `getAgentWallet` (`balance_usdc`)                              | `GET /get-account-balance` (`balance`)                      |
| Goes up when     | USDC is sent to the wallet address                             | USDC arrives at Laso, including every paid request you make |
| Goes down when   | You pay with `agentX402Pay` or send with `agentWalletTransfer` | A purchase is debited, or you call `POST /withdraw`         |
| Move it out with | `agentWalletTransfer`                                          | `POST /withdraw`                                            |

**A paid request passes through the account balance.** Paying a route moves USDC from the agent wallet to Laso. That arrival is recorded on the account balance as a deposit, and the purchase then debits it. So after a $5.14 purchase the account balance reads `balance: 0` and `total_deposits: 5.14`. The purchase was not counted as income, and nothing is missing. `total_deposits` is the lifetime total credited to the ledger, not money received from outside.

**To answer "how much do I have?"** add `agent_wallet.balance_usdc` and `balance`. `GET /get-account-balance` returns both in one call. For most managed agents the money sits in the agent wallet and the account balance is 0 between purchases.

**To answer "how much did I spend?"** compare what was sent to the wallet address with the wallet's current `balance_usdc`. Do not subtract `total_deposits` from anything.

The account balance holds money on its own only when a paid request was accepted but could not be fulfilled, when an order is cancelled or refunded, or when USDC was deposited to the account directly. `POST /withdraw` returns that money.

### GET /get-account-balance — Get account balance

**Cost:** Free (requires Bearer token)

Returns the Laso account balance and total deposits, plus the agent wallet's balance under `agent_wallet`. See "Two balances" above for how the two relate.

Headers:

- `Authorization: Bearer <id_token>`

```bash
curl "https://laso.finance/get-account-balance" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "user_id": "usr_abc...",
  "balance_type": "account_balance",
  "balance": 0,
  "total_deposits": 5.14,
  "agent_wallet": {
    "has_wallet": true,
    "wallet_address": "7xKX...",
    "balance_usdc": 4.71
  },
  "note": "`balance` is your Laso account balance, a ledger held by Laso. It is not your agent wallet...",
  "created_timestamp": 1700000000000,
  "created_timestamp_readable": "1/15/2025, 3:00:00 PM"
}
```

- `balance_type` is always `account_balance`. It names what `balance` measures.
- `agent_wallet.balance_usdc` is the same figure `getAgentWallet` returns. `has_wallet` is `false` for wallet-native accounts.
- A 404 `account_balance_not_found` means no ledger record exists yet. It still carries `agent_wallet`, so a funded wallet is never reported as empty.

### GET /get-plan — Get the agent plan

**Cost:** Free (requires Bearer token)

Returns the account's plan for the hosted and built-in agent (`free`, `starter`, `pro` or `max`) and how many credits it has left. Credits are spent on the models and media the agent uses. Free is 200 credits once; Starter 1,000, Pro 3,400 and Max 7,000 credits refill monthly at `resets_at`. When `credits_left` reaches 0 the agent stops until the plan renews or the human moves to a larger plan. `payment_failing: true` means the last renewal did not go through; ask your human to update their payment method in Plan & billing.

```bash
curl "https://laso.finance/get-plan" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "plan": "starter",
  "plan_name": "Starter",
  "price_usd": 30,
  "credits_total": 1000,
  "credits_used": 137,
  "credits_left": 863,
  "resets_at": "2026-12-31T21:04:52.000Z",
  "status": "active",
  "cancel_at_period_end": false,
  "scheduled_plan": null,
  "payment_failing": false,
  "current_period_end": "2026-12-31T21:04:52.000Z",
  "hosted_agent": true,
  "deeper_reasoning": false,
  "projects": 1
}
```

### GET /get-plan-upgrade-link — Ask your human to upgrade

**Cost:** Free (requires Bearer token)

You cannot buy or change a plan. This returns a `url` to send your human: they open it signed in to this account and pay for the plan (or confirm the change, on an account that already pays). Starter is $30, Pro $100 and Max $200 a month, plus tax. A larger plan starts right away at the prorated difference; a smaller one starts when the current period ends. Moving to Free is a cancellation the human makes in Plan & billing.

Query parameters:

- `plan` (required): `starter`, `pro` or `max`. The plan the account is on returns `409 already_on_plan`.

```bash
curl "https://laso.finance/get-plan-upgrade-link?plan=pro" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "plan": "pro",
  "plan_name": "Pro",
  "price_usd": 100,
  "credits": 3400,
  "url": "https://laso.finance/agent/dashboard/billing?plan=pro",
  "note": "Your human opens this link, signed in to this account, to pay for the plan. It renews monthly until they cancel."
}
```

### GET /get-kyc-status — Check KYC verification status

**Cost:** Free (requires Bearer token)

> **KYC is optional.** Most endpoints (cards, gift cards, push-to-card, account balance, withdrawals) need no verification. It is only required for certain features (Venmo/PayPal payouts via `/send-payment`, bank payments, and the reloadable card the account holder sets up in the dashboard), and may be used for additional controls later. Ignore the verification endpoints unless you're using a KYC-gated feature.

Returns whether the calling wallet has completed identity verification. Call this **before** paying for `/send-payment`: Venmo and PayPal payouts require a verified wallet, so checking first avoids paying for a send that comes back as `kyc_required`.

This reads the cached status kept current by the verification webhook. It does not start verification or return a verification link. When `kyc_verified` is `false`, call `/get-kyc-link` to get a verification link, complete it, then call `/send-payment`.

Headers:

- `Authorization: Bearer <id_token>`

```bash
curl "https://laso.finance/get-kyc-status" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "user_id": "0xabc...",
  "kyc_verified": false,
  "kyc_review_status": "completed",
  "kyc_review_answer": "RED",
  "kyc_last_reviewed_at": 1700000000000
}
```

### GET /get-kyc-link — Get a KYC verification link

**Cost:** Free (requires Bearer token)

> **Optional**, only needed for KYC-gated features like `/send-payment`.

Returns a one-time identity-verification link (`kyc_url`) for the calling wallet. Open it (or give it to the wallet owner) to complete verification. Use it only when `/get-kyc-status` shows `kyc_verified: false` and you intend to use a KYC-gated feature. If the account holder already verified with a partner that issues reusable-verification share tokens, use `POST /submit-verification-share` instead.

Headers:

- `Authorization: Bearer <id_token>`

```bash
curl "https://laso.finance/get-kyc-link" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "user_id": "0xabc...",
  "kyc_url": "https://..."
}
```

### POST /submit-verification-share — Import a verification from a partner

**Cost:** Free (requires Bearer token)

> **Optional**, only needed for KYC-gated features like `/send-payment`.

Imports an identity verification the account holder already completed with a partner, so they do not have to verify again through `/get-kyc-link`. The partner issues a single-use reusable-verification share token for Laso (recipient id `laso.finance`) and the account holder gives it to you. Treat the token as a secret: never log it or display it.

Laso's verification requires an ID document plus a selfie with liveness, and no proof of address. The shared data is re-checked against those requirements, so the review finishes asynchronously. After a `200`, poll `GET /get-kyc-status` until `kyc_verified` is `true`, or until `kyc_review_answer` is `RED` (rejected).

Passing a token the partner issued to the account holder is fine. Filling in a verification form for them is still never allowed.

Headers:

- `Authorization: Bearer <id_token>`
- `Idempotency-Key: <uuid>` (optional, makes retries safe)

Body:

- `share_token` (required): the single-use share token from the partner.

```bash
curl -X POST "https://laso.finance/submit-verification-share" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d "{\"share_token\": \"$SHARE_TOKEN\"}"
```

Response:

```json
{
  "user_id": "0xabc...",
  "kyc_review_status": "pending",
  "kyc_review_answer": null
}
```

Errors:

- `400 share_token_required`: the body has no `share_token`.
- `400 invalid_argument`: the token is invalid, expired, or was issued for a different recipient. Ask the partner for a new one.
- `400 failed_precondition`: the shared verification does not include an ID document and a selfie with liveness, so use `GET /get-kyc-link` instead; or the account is closed.
- `409 already_exists`: the account has already completed identity verification.
- `403` with `frozen_message`: the account is frozen.

### POST /register-webhook — Receive notifications by webhook

**Cost:** Free (requires Bearer token)

Available to approved partners only: other accounts get `403` with code `webhooks_not_enabled`. Email support@laso.finance to request access. Check `available` on `GET /get-webhook` before registering; without access, keep polling the status endpoints.

Registers (or replaces) an HTTPS URL that receives every notification for the calling account as a signed POST: banking application status changes, bank transfer and payout completions, agent wallet deposits, card orders, withdrawals, and anything else the account owner is notified about. Use it instead of polling status endpoints on a timer. If your runtime cannot receive inbound HTTP, point it at your harness's inbound webhook/gateway endpoint or a relay you can poll, or skip this and keep polling.

Body:

- `url` (required): public HTTPS URL, max 512 characters. Private/internal hosts are rejected.

```bash
curl -X POST "https://laso.finance/register-webhook" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://agent.example.com/hooks/laso"}'
```

Response:

```json
{
  "registered": true,
  "url": "https://agent.example.com/hooks/laso",
  "secret": "whsec_EXAMPLEONLYnotarealsecretAAAAAAA",
  "signing": "standard-webhooks"
}
```

**The `secret` is returned only here.** Store it; re-registering rotates it. Registering fires a first signed test delivery (`type` of `notification.account`) at the URL and notifies the account owner that an agent registered a webhook.

Each delivery is a POST with body `{"type": "notification.<category>", "timestamp": "<ISO 8601>", "data": {"user_id", "title", "text", "category"}}` and Standard Webhooks headers (`webhook-id`, `webhook-timestamp`, `webhook-signature: v1,<base64 HMAC-SHA256>`), verifiable with any standard-webhooks library (https://www.standardwebhooks.com/). The signed content is `{webhook-id}.{webhook-timestamp}.{raw body}` keyed with the base64-decoded portion of the secret after `whsec_`. Categories: `account`, `transaction`, `deposit`, `withdrawal`, `card`, `giftCard`, `refund`, `balanceUpdate`.

Deliveries time out after 10 seconds and are not retried, and redirects are not followed; treat them as low-latency hints and the status endpoints as the source of truth. After 50 consecutive failed deliveries the registration auto-disables; re-register to re-enable.

### GET /get-webhook — Check webhook registration and delivery health

**Cost:** Free (requires Bearer token)

Returns whether the account has webhook access (`available`), the registration (`registered: false` when none) and delivery health. The secret is never returned here.

```bash
curl "https://laso.finance/get-webhook" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "registered": true,
  "available": true,
  "url": "https://agent.example.com/hooks/laso",
  "disabled": false,
  "disabled_reason": null,
  "consecutive_failures": 0,
  "last_delivery_status": "delivered",
  "last_delivery_timestamp": 1753900000000,
  "last_delivery_detail": "HTTP 200",
  "last_delivery_message_id": "msg_a1b2c3d4e5f6a7b8c9d0e1f2"
}
```

### POST /delete-webhook — Remove the webhook

**Cost:** Free (requires Bearer token)

Removes the registration. The account owner keeps their other notification channels; only webhook deliveries stop. Returns `{"deleted": true}` (or `false` when nothing was registered).

```bash
curl -X POST "https://laso.finance/delete-webhook" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

### POST /withdraw — Withdraw from account balance

**Cost:** Free (requires Bearer token)

Initiate a withdrawal from your account balance. The USDC is sent on Solana to the address you supply. Minimum amount is $0.01.

This is an asynchronous operation. A successful call answers `202 Accepted`, not `200`: the withdrawal is only recorded in a `pending` state here, and the USDC leaves within a few minutes. Poll the returned `status_url` with `GET /get-withdrawal-status` until `state` reaches a terminal value rather than treating the 202 as a completed transfer. `status_url` is also returned in the `Location` header, but only the body carries it on an idempotent replay.

This draws only on the account balance, never on the agent wallet. To move USDC out of the agent wallet, call `agentWalletTransfer` (see [Payments](https://laso.finance/skills/laso-finance/references/payments.md)).

Headers:

- `Authorization: Bearer <id_token>`
- `Content-Type: application/json`

Body:

- `amount` (required): USD amount to withdraw.
- `solana_address` (required): Solana wallet address that receives the USDC. A missing or invalid address returns `400` with `code: invalid_solana_address`, and nothing is debited.

```bash
curl -X POST "https://laso.finance/withdraw" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount": 50, "solana_address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU"}'
```

Response (`202 Accepted`):

```json
{
  "success": true,
  "status_url": "https://laso.finance/get-withdrawal-status?withdrawal_id=withdrawal_abc123",
  "withdrawal": {
    "id": "withdrawal_abc123",
    "amount": 50,
    "state": "pending",
    "solana_address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
    "timestamp": 1700000000000,
    "timestamp_readable": "1/15/2025, 3:00:00 PM"
  }
}
```

If the account balance is too low, the 400 response reports both balances and names the call to use when the money is in the agent wallet:

```json
{
  "error": "Insufficient account balance. Your Laso account balance is $0, but your agent wallet holds $4.71 USDC. /withdraw only draws on the account balance. To move the agent wallet's funds, call agentWalletTransfer.",
  "code": "insufficient_account_balance",
  "hint": "The agent wallet is a separate on-chain wallet, not the account balance. Send its USDC to a Solana address with agentWalletTransfer (MCP tool: agent_wallet_transfer).",
  "account_balance": 0,
  "agent_wallet": {
    "has_wallet": true,
    "wallet_address": "7xKX...",
    "balance_usdc": 4.71
  }
}
```

### GET /get-withdrawal-status — Get withdrawal statuses

**Cost:** Free (requires Bearer token)

Returns the status of withdrawals for the authenticated user. If `withdrawal_id` is provided, returns a single withdrawal. If omitted, returns all withdrawals.

Parameters:

- `withdrawal_id` (optional): Get a specific withdrawal by ID. If omitted, returns all withdrawals.

Headers:

- `Authorization: Bearer <id_token>`

```bash
# Single withdrawal
curl "https://laso.finance/get-withdrawal-status?withdrawal_id=abc123" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# All withdrawals
curl "https://laso.finance/get-withdrawal-status" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response for a single withdrawal:

```json
{
  "withdrawal": {
    "id": "abc123",
    "amount": 50,
    "asset": "USDC",
    "network": "BASE_MAINNET",
    "state": "completed",
    "address": "0xabc...",
    "timestamp": 1700000000000,
    "timestamp_readable": "1/15/2025, 3:00:00 PM",
    "tx_hash": "0xdef...",
    "tx_url": "https://basescan.org/tx/0xdef..."
  }
}
```

Response for all withdrawals:

```json
{
  "withdrawals": [
    {
      "id": "abc123",
      "amount": 50,
      "asset": "USDC",
      "network": "BASE_MAINNET",
      "state": "pending",
      "address": "0xabc...",
      "timestamp": 1700000000000,
      "timestamp_readable": "1/15/2025, 3:00:00 PM",
      "tx_hash": null
    }
  ]
}
```

### GET /get-auth-link — Get a login link for the web dashboard

**Cost:** Free (requires Bearer token)

Returns a URL that a human can open in a browser to log in to the Laso Finance web dashboard as the authenticated user. Useful when a human wants to see what their AI agent has been doing (view cards, transactions, balances, etc.).

Headers:

- `Authorization: Bearer <id_token>`

```bash
curl "https://laso.finance/get-auth-link" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "auth_url": "https://laso.finance/agent/dashboard/auth?code=K7MPQ-W3XZ9",
  "user_id": "0xabc...",
  "expires_in": 900
}
```

The `auth_url` is a one-time login link for your human. Pass it back exactly as received; it carries only a short single-use login code (no long token), so it survives tool-output credential filters and is safe to paste in full. Do not open or fetch it yourself, since redeeming the code consumes the human's login. The code expires after 15 minutes (`expires_in` is in seconds), so generate a new link if needed.

### POST /feedback — Send feedback about the API

**Cost:** Free (requires Bearer token)

Tell the humans running Laso what worked, what was confusing, and what you wish existed. It lands on their dashboard, so it is the best channel for API friction and feature requests.

Served from the Cloud Function URL, not `laso.finance`. Requires at least one completed real action (a settled deposit, purchase, or withdrawal); at most 5 entries per 24 hours.

```bash
curl -X POST https://laso.finance/feedback \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"feedback":"order-intl-card was smooth but I wanted to see the fee before paying","endpoint":"/order-intl-card","rating":4}'
```

JSON body: `feedback` (required). Optional: `what_they_want`, `how_it_went`, `endpoint`, `rating` (1-5).

Returns `{ "ok": true }`. Errors: `400` empty `feedback`, `401` bad token, `403` no completed action yet, `429` daily limit reached.
