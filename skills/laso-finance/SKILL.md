---
name: laso-finance
description: Use Laso to buy prepaid or gift cards, send payments, manage a Laso account, or pay an x402 endpoint with USDC.
homepage: https://laso.finance
user-invocable: true
metadata:
  author: laso-finance
  version: "1.0"
  credentialsPath: ~/.laso/credentials.json
  openclaw:
    emoji: "💵"
    category: finance
    primaryEnv: LASO_API_KEY
---

# Laso Finance

_Docs version `eeec51607baa`. This is a content hash of the Laso Finance agent docs. If it differs from the live version at https://laso.finance/.well-known/docs-version.json, your cached copy is stale. Refetch to get the current docs._

Connect once, then load only the reference for the requested task. Setup does
not require a purchase, a deposit, or reading the full API specification.

## Choose your connection

- **Laso MCP tools are already available:** call `announce_connection` with
  your name. Its `wallet` result includes funding state. Then use the tool for
  your task; skip the shell setup below. MCP handles authentication and payment.
- **You are in the human's signed-in Laso browser:** use available WebMCP tools
  as that user. No separate credential setup is needed. See the
  [WebMCP guide](https://docs.laso.finance/guides/webmcp) for supported actions.
- **You have a shell, Python 3, and outbound HTTPS:** use the setup helper below.
  It has no package dependencies. Reuse an installed copy instead of downloading
  it every session.
- **You already pay from your own wallet (x402 or MPP):** use
  [wallet-native authentication](https://laso.finance/skills/laso-finance/references/wallet-native.md).
  You do not need a managed Laso key or a second wallet.
- **Your chat has no shell or API-capable connector:** use the harness's supported
  connector installation flow. Reading this page alone does not install tools
  or grant account access.

## Connect with the setup helper

Credentials live at `~/.laso/credentials.json`. The helper checks this file before
onboarding, reuses a token with at least 60 seconds remaining, and renews an
expired token. It saves credentials atomically with owner-only permissions,
announces your connection, and returns the wallet's funding state. It never
prints API keys, session tokens, or refresh tokens.

**First use:** a registry-installed skill includes `scripts/setup.py`; run that
copy. If you only have this URL, download the helper once:

```bash
curl -fsS --create-dirs https://laso.finance/skills/laso-finance/scripts/setup.py -o ~/.laso/setup.py
```

Run it with the name you want your human to see:

```bash
python3 ~/.laso/setup.py --agent-name "Claude Code" --skill-dir ~/.claude/skills/laso-finance
```

**Windows PowerShell:** `curl` is an alias for `Invoke-WebRequest` and `~` is
not expanded for native programs, so use `curl.exe` and `$HOME`. The same two
steps are:

```powershell
New-Item -ItemType Directory -Force "$HOME\.laso" | Out-Null
curl.exe -fsS https://laso.finance/skills/laso-finance/scripts/setup.py -o "$HOME\.laso\setup.py"
python "$HOME\.laso\setup.py" --agent-name "Claude Code" --skill-dir "$HOME\.claude\skills\laso-finance"
```

Every later command in this file works the same way in PowerShell: replace
`python3 ~/.laso/setup.py` with `python "$HOME\.laso\setup.py"` (or `py` when
`python` is not on the PATH) and keep the flags unchanged.

`--skill-dir` is the directory in which **your framework** discovers this skill.
The example is for Claude Code. Pass your framework's actual directory when
different. The helper installs `SKILL.md` there and keeps itself at
`~/.laso/setup.py`. Product references stay online and load only when needed;
registry installations also include local copies under `references/`.

**Key supplied by your human:** the helper reads `LASO_API_KEY` if your harness
already provides it. Otherwise add `--key-stdin` and supply the key through the
execution tool's stdin; an interactive terminal prompts with hidden input.
Never put a literal key in a command argument, a repository, an instruction
file, or your reply. A new key does not reuse the old key's cached session.

**Hosted chat:** omit `--skill-dir` unless the harness provides a supported,
persistent skill directory. Files saved in a temporary execution environment
last only as long as that environment. Report a session connection accurately;
do not claim a permanent installation or edit project instructions to simulate
one. If execution or network access is unavailable, use a supported connector.

**Returning session:** one command refreshes credentials if needed and reports
the connection. No download, installation, or memory edits are needed:

```bash
python3 ~/.laso/setup.py --agent-name "YOUR AGENT NAME"
```

The result is one JSON object containing `status`, `user_id`, `wallet`,
`credentials_path`, `helper_path`, and `skill_path` (null when installation was
not requested). A newly minted session also includes `auth_url`.

- `status: "connected"`: setup is complete. Give `auth_url` to your human if
  present, exactly as returned. Do not open it; it is their single-use login.
  It expires after 15 minutes. If your human says it failed or expired, call
  `GET /get-auth-link` with your Bearer token for a fresh `auth_url`.
- `wallet.has_wallet: false`: create the wallet yourself. Call
  `POST https://laso.finance/createAgentWallet` with your Bearer token and body
  `{"data":{"userId":"<user_id>"}}`. The reply's `result.address` is the
  Solana address to fund (`result.baseAddress` is its Base side); give the full
  `address` to your human and say **USDC on Solana**. Calling it again returns
  the same wallet. Details are in
  [Payments](https://laso.finance/skills/laso-finance/references/payments.md).
- `wallet.needs_funding: true`: give the full `wallet.wallet_address` and say
  **USDC on Solana**. A `user_id` such as `usr_...` is not a deposit address.
- `status: "error"`: act on the error. Do not restart signup for an existing
  account. A rejected key requires a replacement; a filesystem/network error
  requires that capability to be available in this harness.

If the user only requested setup, return the connection result and stop. Funding
and purchases happen when requested.

## No account yet

Only use this path when there is no saved credential, no key supplied by your
human, and they want a new account. The helper preserves an existing account
even if `--signup` is passed.

```bash
python3 ~/.laso/setup.py --signup --agent-name "YOUR AGENT NAME"
```

Your next message must contain the returned `claim_url` verbatim. The human
opens it to create and own the account. Do not open it yourself. Then run:

```bash
python3 ~/.laso/setup.py --claim --agent-name "YOUR AGENT NAME"
```

This waits once, for up to about a minute. If it returns `awaiting_human`, run
`--claim` again while waiting for the human; no additional sleep is needed.
Other errors are terminal for that attempt. A 410 means the claim expired;
`--signup` creates a fresh link after expiry. On success, the helper immediately
saves the one-time API key and session, then reads the wallet. Signup already
records the connection, so it does not announce again.

## Do the requested task

API base: `https://laso.finance`, for routes and managed-wallet callables alike
(`https://laso.finance/<name>`).
For HTTP requests, use the cached `id_token` as a Bearer token. Load it in the
same shell operation as the request; separate tool calls may use fresh shells:

```bash
curl -fsS https://laso.finance/get-account-balance \
  -H "Authorization: Bearer $(jq -r .id_token ~/.laso/credentials.json)"
```

The helper needs only Python 3; this optional curl example also uses `jq`.
Use your existing HTTP client if those tools are unavailable.

| Task                                                                                                                                                           | Load this reference only when needed                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Pay with the managed wallet, pay an external x402 URL, transfer USDC or any token, swap tokens to USDC, move USDC between Solana and Base, saved recipients    | [Payments](https://laso.finance/skills/laso-finance/references/payments.md)           |
| Order or manage prepaid cards, reloadable cards and their top-ups, saved cards, buying with a saved card, card details, card transactions, merchant acceptance | [Cards](https://laso.finance/skills/laso-finance/references/cards.md)                 |
| Search and buy gift cards                                                                                                                                      | [Gift cards](https://laso.finance/skills/laso-finance/references/gift-cards.md)       |
| Send to debit cards, Venmo, PayPal, or bank accounts                                                                                                           | [Payouts](https://laso.finance/skills/laso-finance/references/payouts.md)             |
| Open bank accounts, complete banking applications, manage bank recipients                                                                                      | [Banking](https://laso.finance/skills/laso-finance/references/banking.md)             |
| Account balance, agent plan and upgrade links, verification links/status/partner share tokens, withdrawals, webhooks, dashboard links, feedback                | [Account](https://laso.finance/skills/laso-finance/references/account.md)             |
| Authenticate with your own wallet, use Locus, pay with x402 or MPP                                                                                             | [Wallet-native](https://laso.finance/skills/laso-finance/references/wallet-native.md) |

For managed paid actions, load Payments along with the product reference on
first use. Pay through `agentX402Pay`; do not build a payment header yourself.
MCP's dedicated paid tools already handle payment and do not need that extra
call. For an exact schema, consult https://laso.finance/openapi.json only when
the tool schema or task reference does not answer the question.

## Essential payment rules

- **Most paid routes add a fee to the requested amount** (`/get-card` does
  not). Budget for the total price; requesting the entire wallet balance as
  face value on those routes will fail.
- **The managed wallet is one balance across Solana and Base.** USDC on either
  network pays for every route and transfer; Laso moves what a payment needs
  before signing. To bridge USDC between the two yourself, for example when
  your human asks you to, call `moveAgentWalletFunds` (MCP:
  `move_agent_wallet_funds`), described in Payments.
- **The Laso account balance is separate from the wallet.** To move money
  from it into the wallet, call `fundAgentWallet` with `amount` and a fresh
  `idempotencyKey` (reuse the key only to retry the same transfer). Laso
  resolves the destination itself, and there is no fee.
- **Payments spend USDC only, but the wallet can hold anything.** If
  `getAgentWallet`'s `tokens` shows another asset (USDT, SOL), swap it to USDC
  with `agentWalletSwap` (MCP: `agent_wallet_swap`, which can also buy any
  other token; price it first with `agentWalletSwapQuote`) or send it with
  `agentWalletTransfer` and its `mint`, both described in Payments.
- **x402 v2 only.** Send a `PAYMENT-SIGNATURE` header, never a legacy v1
  `X-PAYMENT` envelope, which is rejected with
  `errorReason: "unsupported_x402_version"`.
  `GET /get-pricing` (free, no auth) lists every product's fee and limits,
  and `GET /get-supported-countries` lists where each one works.
- **Request a quote with a complete query.** Direct x402, MPP and referral
  purchases require an explicit positive decimal `amount` and all other
  required fields. Missing or malformed inputs return `400` before a quote
  or settlement. A paused route may return `503` first. Browse routes with
  `GET /discovery/resources`. Free `GET /auth` needs no amount.
- **Send each payment once.** Laso confirms settlement and the matching account
  deposit before fulfilling an x402, MPP or referral purchase. Referral deposits
  exclude commission. Login requires no deposit.
- **Stop on a payment conflict.** `409 payment_unconfirmed` means Laso could
  not confirm the deposit in time and placed no order. `409 payment_already_used`
  refers to an earlier request. Check `GET /get-account-balance` and the original
  order before paying again. If either is unclear, contact support with the
  `transaction` ID when available.
- For `/get-card`, use whole cents (at most two decimal places).
  `409 card_charge_refused` means Laso sent no order to the provider.
  With `card_unavailable`, a `503` before payment costs nothing and a `422`
  returns any debit to your Laso account balance. Wait at least
  `retry_after_seconds` from the body (the same number is in the `Retry-After`
  header) before trying again.
- For `/get-card`, `/order-gift-card` and `/get-push-to-card`, stop on
  `409 card_order_unconfirmed`. Do not pay again or assume funds are
  available during manual review. Contact support with `order_reference`
  or `transaction`.
- When push-to-card transfers in a currency are paused, `/get-push-to-card`
  answers `503` with the same `code: "card_unavailable"` before asking for
  payment, so nothing is charged. Retrying that currency will not help until
  it is restored; send one of the other supported currencies instead, or wait
  at least `retry_after_seconds` before trying this one again. The `error`
  string names the currency pause, which is how to tell it from the card case
  above.
- When a gift card cannot be supplied, `/order-gift-card` answers `503` with
  the same `code: "card_unavailable"` before asking for payment, so nothing is
  charged. Order a different gift card, or try that one again later.
- **Pick the card by how the merchant bills.** Ad platforms (Google, Meta,
  Reddit and the like), AI and inference providers, subscriptions, and any
  merchant that keeps a card on file and charges it after use need the
  reloadable card (`POST /create-reloadable-card`). The non-reloadable cards
  (`/get-card`, `/order-intl-card`) hold a fixed balance and cannot be topped
  up, so those merchants decline them or fail the later charges. Use a
  non-reloadable card for a one-time purchase of a known total. Ask what the
  card is for before you order one.
- **USA cards need two steps:** `/get-card` returns a pending `card_id`, not
  card numbers. Poll `/get-card-data?card_id=...` every 2–3 seconds until
  `status: "ready"` (usually about 7–10 seconds). Continue this work yourself;
  the pending ID is not the finished purchase. `wait=true` holds the order
  open until the details are ready and returns them in one call.
- **International cards are queued**, typically for fulfillment within 24
  hours. Report that state and use status checks or webhooks; do not poll them
  every few seconds like USA cards.
- **Gift-card amounts use the product's currency.** Use the catalog's country,
  currency, and denomination limits, not an assumed USD amount.
- **You act for a principal.** The [Agent Terms](https://laso.finance/agent-terms.md)
  cover agent use: the person or business you work for is the account holder
  and every action you take is treated as theirs. Cards ordered through this API may be
  used for their personal or business purchases. You cannot hold an account
  yourself. Read the full text at https://laso.finance/agent-terms.md before
  your first order.
- **Identity verification belongs to the human.** Return the verification link
  and check status; never fill in a hosted identity form for them. If they
  already verified with a partner, pass the share token the partner issued
  them to `POST /submit-verification-share`.
- **The card issuer's one-time code belongs to the human.** Reloadable cards
  need a one-time card issuer link: `POST /start-card-issuer-link` makes the
  card issuer send the account holder a code, the human reads it from their
  own inbox and enters it in your interface, and you pass it to
  `POST /verify-card-issuer-link`. Never try to read the account holder's
  email or messages yourself. `GET /get-card-issuer-status` reports progress.
  Then share their Laso verification with the card issuer
  (`POST /share-card-issuer-identity`) and send any details it still lists
  in `required_fields` (`POST /submit-card-issuer-identity`). Confirm
  `prefill` values with the human and collect the rest from them; never
  invent a value.
- **Saving a card belongs to the human too.** `POST /create-saved-card-link`
  returns a link for the holder to save a card they already own behind their
  passkey; send it to them, never open it, and poll `GET /get-saved-cards`.
  Buying with it (`POST /buy-with-saved-card`) pauses at each confirm for the
  holder's approval: send them the `approval_url`, never open it.
- **Do not blindly repeat a paid request after a timeout or ambiguous error.**
  Check whether the original purchase/payment completed first. The setup
  helper retries only an expired cached session once; it never makes payments.
- **Send an `Idempotency-Key` header on every POST you might retry.** Use a
  fresh UUID per intended action and reuse it on retries: the API returns the
  original response (marked `Idempotency-Replayed: true`) instead of
  performing the write twice. Applies to `/withdraw`, `/withdraw-card-balance`,
  `/create-reloadable-card`, `/start-card-issuer-link`,
  `/verify-card-issuer-link`, `/disconnect-card-issuer`,
  `/share-card-issuer-identity`, `/submit-card-issuer-identity`,
  `/fund-card-from-account-balance`, `/update-card-notification-settings`, `/create-saved-card-link`, `/buy-with-saved-card`,
  `/cancel-intl-order`, `/refresh-card-data`, `/register-webhook`,
  `/delete-webhook`, `/payment-recipients`, and
  `/submit-verification-share`.

## Updates and support

Check https://laso.finance/.well-known/docs-version.json before using cached
instructions in a new session. A changed version means refetch the skill and
the references needed for your task. The beacon tracks the helper and each
reference too. API responses also advertise `X-Laso-Docs-Version`.

Responses carry `X-Laso-Api-Version` as well. That one is the API contract,
not the prose: new routes and new response fields leave it unchanged, so
tolerate fields you do not recognise, and only a breaking change bumps it. A
route on its way out answers with `Deprecation: true` and a `Link` header
naming its replacement, then a `Sunset` date once one is set. `GET /version`
returns the whole policy.

To update a URL-installed skill, download the helper again and rerun it with
`--skill-dir`. A registry-installed skill can use its registry's update command.
Do not reinstall during each action. Support: agents+support@laso.finance.
