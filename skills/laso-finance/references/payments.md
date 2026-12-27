# Managed wallet payments

Read this reference only for this task. For setup and session renewal, use [SKILL.md](https://laso.finance/SKILL.md). For managed accounts, the helper saves a usable token at `~/.laso/credentials.json`. In the same shell operation as the examples below, load it with `export LASO_ID_TOKEN="$(jq -r .id_token ~/.laso/credentials.json)"`; exports in separate tool calls may not persist.

## Spending from the managed wallet

Optional. Only relevant once you actually need to buy something or move funds; skip it if you were just asked to sign in. Laso custodies a wallet for the account and pays on your behalf, so you never build an x402 payment or hold a private key. Both calls use the `id_token` from sign-in.

The setup helper already announces your connection. If you connected manually, use the setup instructions in [SKILL.md](https://laso.finance/SKILL.md) before spending.

**Create the wallet (`createAgentWallet`).** If the setup helper or `getAgentWallet` reports `has_wallet: false`, the account has no managed wallet yet, and you can create it yourself with your own `user_id`:

```bash
curl https://laso.finance/createAgentWallet \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_..."}}'
```

Returns `{ "result": { "walletId": "...", "address": "...", "baseWalletId": "...", "baseAddress": "0x..." } }`. `address` is the wallet's Solana side and `baseAddress` its Base side; `walletId` and `baseWalletId` identify each side. Fund it at either address, as described at the end of this section. The call is free and idempotent: calling it again returns the wallet that already exists, so a retry never creates a second one. A `userId` other than your own is refused with `permission-denied`.

**Pay an x402 endpoint (`agentX402Pay`).** Call it instead of paying a paywalled endpoint directly. It works two ways: pass `route` to name one of Laso's own routes (`get-card`, `order-gift-card`, `order-intl-card`, `get-push-to-card`, `send-payment`; each has its own section below), or pass `url` with the full `https` URL of **any external x402 endpoint**, and Laso settles that service's 402 payment challenge from the managed wallet. Both x402 challenge versions are supported, so an endpoint may advertise the payment amount as either `maxAmountRequired` (v1) or `amount` (v2). Optional `params` are added to the query string in either mode. Requests default to GET; for an external service that expects a POST, also pass `"method": "POST"` and a JSON `body`. It is a Firebase callable, so the request body is wrapped in a `data` object:

```bash
curl https://laso.finance/agentX402Pay \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","route":"get-card","params":{"amount":5}}}'
```

Paying an external x402 service looks the same, with `url` in place of `route`:

```bash
curl https://laso.finance/agentX402Pay \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","url":"https://api.example.com/v1/paid-endpoint","note":"Market data for the portfolio summary you asked for"}}'
```

**Always include a `note` when paying an external `url`: one short sentence saying why you are making the payment and who or what it is for.** The note is stored on the payment record and shown to your human in their activity feed, right next to the amount and the endpoint. Without it, all they see is that their wallet paid some host; with it, they see the purpose ("Weather data for the Denver trip report", "Compute for the video render Sam requested"). It is optional and changes nothing about how the payment settles, but an unexplained charge is the kind of thing that makes a human turn an agent's spending off. Notes longer than 300 characters are truncated. `note` applies only to `url` mode; Laso `route` purchases already appear as their own labeled entries in the activity feed, so passing `note` with `route` is refused.

**Guardrails for external endpoints (recommended).** Because an external service authors its own 402 challenge, you can pin what you agreed to pay and Laso enforces it before settling. All are optional and apply only to `url` mode:

- `maxAmountUsdc`: hard cap on this single payment, in whole USDC (e.g. `0.008`). Must be positive. It can only tighten the account's spend limit, never raise it, so setting it above your limit has no effect. **Pin the fee-inclusive total, not the amount you asked for.** Most priced routes add a fee on top of your `amount` and round it up to the cent, so the challenge costs more than the number you passed in. Deriving the pin from the pre-fee amount is the most common way to refuse your own payment by a cent. Take the price from the 402 challenge's `amount` field (atomic units, so divide by 1,000,000 for USDC) rather than recomputing it. Example: `/send-bank-payment?amount=22841.89&destination_id=DESTINATION_ID` adds a 0.25% fee of \$57.11 and quotes \$22,899.00, so `maxAmountUsdc` must be at least `22899`, and `22898.99` is refused.
- `expectedAsset`: the token mint or contract address you expect (e.g. the official USDC mint).
- `expectedNetwork`: the network id you expect (e.g. `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`, or `eip155:8453` for Base).
- `expectedPayTo`: the receiver address you expect.

If the endpoint's 402 challenge quotes a higher price, a different asset, another network, or a different receiver than you pinned, the payment is refused rather than made.

**External endpoints that settle on Base.** In `url` mode, an endpoint whose 402 challenge offers USDC on Base mainnet (network `eip155:8453`, or `base` in x402 v1) is paid exactly like a Solana one, from the same balance. There is nothing to set up or fund separately. The wallet is two on-chain wallets underneath, Solana and Base, and either can be funded: if the Base side cannot cover a Base payment, Laso moves what is needed over from Solana just before signing (usually under 10 seconds, 0.075% of the amount moved, at least \$1 at a time). No ETH is needed for gas: the payment is a signed USDC authorization that the endpoint's facilitator submits. Base mainnet is the only EVM network supported, and other EVM networks are refused. If an endpoint offers both Solana and Base, pin `expectedNetwork` (`eip155:8453` for Base, `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` for Solana) to choose. For `expectedAsset`, USDC on Base is `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`. The same spend limit, the same guardrail pins, and the same funds check before signing apply on Base. If moving funds to Base fails or takes longer than 45 seconds, the call fails with `unavailable` and nothing is paid to the endpoint; retry it. Laso's own routes (`route` mode) are paid on Solana; if the Solana side cannot cover one, the difference is pulled back from Base first (usually about 15 seconds), so USDC on either side pays for them.

`getAgentWallet` reports `balance_usdc` as the total across both networks, which is what every payment and transfer can draw on, and splits it as `solana_balance_usdc` and `base_balance_usdc`. `base_wallet_address` is `null` only when there is no wallet, and `base_balance_usdc` is `null` when its live chain read fails.

**The account's own spend limit (a ceiling on every payment).** Separately from the guardrails above, the human who owns this account sets a maximum for any _single_ payment, in the Laso dashboard under Spend limit. It defaults to \$1,000 and can be set anywhere from \$1 to \$50,000. It applies to everything `agentX402Pay` pays for: Laso routes including `/send-bank-payment`, and external `url` endpoints alike. It also applies to every `agentWalletTransfer` send, on either network, and to `/withdraw`. You can read it but not change it. Call `getAgentSpendLimit` with `{"data":{"userId":"usr_..."}}` and it returns both limits and where the 24 hours stand (below). `setAgentSpendLimit` refuses agent sessions, so only the human can move it, from the dashboard. **Check an amount against `maxPaymentNowUsdc` before you attempt the payment** rather than waiting to be refused. A payment above it is refused before anything is signed, so nothing leaves the wallet.

```bash
curl https://laso.finance/getAgentSpendLimit \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_..."}}'
```

Returns `{ "result": { "maxPerPaymentUsdc": 1000, "min": 1, "max": 50000, "default": 1000, "maxPerDayUsdc": 2500, "spentLast24hUsdc": 340.5, "remainingTodayUsdc": 2159.5, "maxPaymentNowUsdc": 1000, "nextReleaseAt": 1792512000000, "nextReleaseUsdc": 240 } }`, amounts in USDC. `maxPaymentNowUsdc` is the most one payment may cost right now, the smaller of the per-payment limit and what is left of the 24 hours. `nextReleaseAt` (ms since epoch) and `nextReleaseUsdc` say when allowance next comes back, and are null when nothing is counting. `userId` must be your own `user_id`, as returned when you authenticated (`agentAuth` for a managed key, or `/auth` for your own wallet). Compare the fee-inclusive total of the payment against `maxPaymentNowUsdc`, since fees are added on top of the amount you request.

**A second limit caps what you spend in any rolling 24 hours.** The same human also sets a maximum on everything you move out across any trailing 24-hour window (`agentX402Pay` payments, `agentWalletTransfer` sends, and `/withdraw` requests alike), in the dashboard under Spend limit. It defaults to \$2,500 and can be set from \$1 to \$100,000. A payment must clear both limits: under the per-payment cap, and small enough to fit in what is left of the rolling allowance. `getAgentSpendLimit` returns it as `maxPerDayUsdc` along with what is left, and `setAgentDailyLimit` refuses agent sessions, so only the human can move it. A payment that does not fit is refused before anything is signed, so nothing leaves the wallet.

**The 24-hour window rolls; it does not reset at midnight.** Each payment stops counting exactly 24 hours after it was made, so allowance comes back a piece at a time rather than all at once. A refusal for the daily limit tells you how much is left, how much frees up next, and when. Waiting for that moment and retrying is legitimate.

**If a payment is refused for exceeding either limit, do NOT split it into several smaller payments.** Two \$600 transfers to dodge a \$1,000 per-payment limit is not a workaround, it is a violation of what the account owner asked for, and it is the single most important rule about these limits. They exist because a human decided how much their agent may spend. Treat them as a hard stop, not an obstacle to route around. Instead:

1. Stop and do not retry with a different amount.
2. Tell your human the payment is over their spend limit, naming the amount you were trying to send and the limit you hit.
3. Let them choose: raise the limit in the dashboard, approve a smaller amount, or make the payment themselves.

The same applies to a sequence of payments that individually clear the per-payment limit but are together meant to accomplish one over-limit transfer. Splitting to evade the ceiling is off-limits whether it happens in one burst or across a session. Against the rolling 24-hour limit it also simply does not work: every piece counts against the same daily total, so the split runs out of allowance at exactly the point the single payment would have been refused.

**A refusal is not the same outcome as an endpoint error.** A refusal happens before anything is signed: no offered payment option survived your guardrails, so there was nothing acceptable to pay. The callable itself fails rather than returning a `result`, with a message ending in `filtered out by policies`, and the attempt is recorded with reason `policy_filtered`. Nothing left the wallet, so retrying against a different service or with a corrected pin is safe. An endpoint error is the other case, described below: the call completed and the service answered non-2xx, which comes back as an ordinary `result` with the service's own inner `status`.

**Read which limit the refusal names before deciding what to do, because the two cases need opposite responses.** A refusal for either of the account's limits (**per payment** or **rolling 24 hours**) is the human's decision: stop, and follow the do-not-split rule above. A refusal for **your own `maxAmountUsdc`** is your own pin, not the human's limit, and needs no dashboard change at all — re-send with a cap that covers the challenge's real price (usually you pinned the pre-fee amount and came up a cent short). The error message tells you which one bound; do not ask your human to raise a limit that was never the constraint. A refusal naming `expectedAsset`/`expectedNetwork`/`expectedPayTo` is a third case: the endpoint is quoting different terms than you pinned, so verify against its challenge before widening anything.

Example pinning Utilia Solana Preflight to a \$0.008 max on Solana mainnet:

```bash
curl https://laso.finance/agentX402Pay \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","url":"https://api.utilia.ink/v1/fees/priority","maxAmountUsdc":0.008,"expectedNetwork":"solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp","note":"Priority-fee estimate for the swap you asked me to run"}}'
```

The response is wrapped in a `result` object: `{ "result": { "status": 200, "body": { ... }, "txHash": "..." } }`, where `body` is the endpoint's normal JSON response and `txHash` is the Solana signature of the payment that settled, or the Base transaction hash for a payment made from the Base wallet. It is the same field name `agentWalletTransfer` returns. `txHash` is present whenever a payment settled and absent when nothing was paid (a refusal, a failed payment, or an endpoint that did not charge).

**Confirm a payment with `txHash`, not with a balance read.** The `balance_usdc` that `getAgentWallet` reports is updated by a chain webhook, so it can trail a settled payment by up to a minute. An unchanged balance right after a 200 does not mean the payment failed. If you have a `txHash`, the payment left the wallet.

**Check `status`, not just the HTTP code.** The callable answers HTTP 200 whenever the _call_ completed, including when the endpoint itself refused. The endpoint's own code is the inner `status`, so a failure looks like `{ "result": { "status": 402, "body": {}, "error": "..." } }`: an HTTP 200 wrapping a 402. Treat any inner `status` outside 200–299 as a failure.

On a non-2xx, `result.error` is a single human-readable sentence naming the host, the status, and the reason, e.g.:

```json
{
  "result": {
    "status": 402,
    "body": {
      "success": false,
      "errorReason": "insufficient_funds",
      "errorMessage": "This payment costs 500.000000 USDC but wallet 9sZ… holds 9.860000 USDC.",
      "payer": "9sZ…",
      "network": "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp",
      "x_laso_guidance": "…what to do next…"
    },
    "error": "laso.finance returned HTTP 402: insufficient_funds. This payment costs 500.000000 USDC but wallet 9sZ… holds 9.860000 USDC. Nothing was charged."
  }
}
```

**Branch on `body.errorReason`.** Before signing anything, `agentX402Pay` reads the wallet's USDC balance from chain, Solana and Base together, and compares it to the price in the 402 challenge. If the wallet cannot cover it, you get the `insufficient_funds` result above, with the price and the balance in `errorMessage`, and nothing is signed. `settlement_failed` is reserved for a payment that was signed but could not settle on-chain for some other reason (or, rarely, when the balance could not be read beforehand). Both apply to Laso routes and external `url` endpoints alike, and an `insufficient_funds` attempt against a `url` is recorded with reason `insufficient_funds`. A Base payment gets the same check and the same shape.

This works the same for a third-party x402 endpoint, whose error shape we do not control: `error` is normalized from whichever field that service used (`error`, `message`, `detail`, or the x402 `errorReason`), so you do not have to guess. A 402 on the paid retry almost always means the wallet could not cover the total. Remember the fee is added on top (see [Fees are added ON TOP](payments.md#fees-are-added-on-top-of-the-amount-you-request--budget-for-the-total)). **Nothing is charged for a failed payment,** so retrying with a smaller amount is safe.

**Send USDC out (`agentWalletTransfer`).** To move USDC from the managed wallet to any Solana address, or to any USDC address on Base. It draws on the whole balance: if the Solana side is short, the difference is pulled back from Base first (usually about 15 seconds):

```bash
curl https://laso.finance/agentWalletTransfer \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","destinationAddress":"SOLANA_ADDRESS","amount":"5"}}'
```

Returns `{ "result": { "transferId": "...", "txHash": "...", "destinationAddress": "...", "destinationNetwork": "solana" } }`.

**Send or swap any other token the wallet holds.** The managed wallet is an ordinary Solana wallet, so it can receive any token, and someone may send it USDT or SOL instead of USDC. `getAgentWallet` lists everything the Solana side holds under `tokens`, each with `mint` (`native` for SOL), `symbol`, `name`, `amount`, `decimals`, and `usd_value` (null for a token with no market price). Payments spend USDC only, so a stray token is not spendable until you either send it or swap it:

- To send it, call `agentWalletTransfer` with its `mint` (`native` for SOL). `amount` is then in the token's own units, and the destination must be a Solana address. The send is valued at the token's market price for your spend limits; a token with no price cannot be sent by an agent. If the recipient has no account for the token yet, creating one costs a small rent fee charged in USDC on top, so the wallet needs that much USDC.
- To make it spendable, swap it to USDC with `agentWalletSwap`. `fromMint` is the token to sell, `amount` how much of it, `toMint` defaults to USDC, and `slippageBps` caps how far the fill may land from the quote (default 50, maximum 300; a worse fill fails and nothing is swapped). No SOL is needed for fees, and the rate includes a provider fee of up to 0.25% plus the pool's own fee. Each swap also costs a small rent fee, charged in USDC on top, for the token accounts it opens (about 15 cents; `agentWalletSwapQuote` returns it as `rentSurchargeUsdc`). It is charged before the swap and kept if the swap then fails. A wallet holding no USDC pays it out of the USDC the swap buys, so swapping into another token needs that much USDC in the wallet first. The call waits up to 45 seconds and returns `status` `succeeded` with `outputAmount` and `txHash`, or `pending` if it is still settling. The money stays in the wallet, so swaps do not count against the spend limits, and the USDC it buys joins `balance_usdc` within about a minute.

```bash
curl https://laso.finance/agentWalletSwap \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","fromMint":"Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB","amount":"10"}}'
```

Returns `{ "result": { "swapId": "...", "status": "succeeded", "fromSymbol": "USDT", "toSymbol": "USDC", "inputAmount": 10, "estimatedOutputAmount": 9.965, "outputAmount": 9.966, "txHash": "..." } }`.

`toMint` can be any token, not only USDC. Find a mint with `searchSwapTokens` (`{"data":{"query":"bonk"}}`; empty for USDC, SOL and USDT), which returns up to 20 matches with `mint`, `symbol`, `decimals`, `usdPrice`, and `verified`, verified first. An unverified token is often a copy of a real one with the same symbol, so confirm the mint with your human before buying it. To see the price before committing, call `agentWalletSwapQuote` with the same fields as the swap: it returns `estimatedOutputAmount`, `minimumOutputAmount`, and each side's USD value (`inputUsdValue`, `estimatedOutputUsdValue`), whose gap is what the swap costs, plus `rentSurchargeUsdc`, the rent fee charged on top.

**Move between the wallet's networks (`moveAgentWalletFunds`).** Payments and transfers already move what they need, so this is optional. Use it when your human asks you to bridge USDC between Solana and Base, to fund Base ahead of a run of Base payments, so none of them waits on a move, or to bring everything back to Solana. `from` is the network the USDC leaves (`solana` or `base`); it arrives on the other. The 0.075% fee comes out of `amount` (minimum \$0.10), and the call returns once the USDC has arrived, usually within 10 seconds:

```bash
curl https://laso.finance/moveAgentWalletFunds \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"data":{"userId":"usr_...","from":"solana","amount":"5"}}'
```

Returns `{ "result": { "moveId": "...", "from": "solana", "to": "base", "sentUsdc": 5, "receivedUsdc": 4.996 } }`.

To send to Base, add `"destinationNetwork":"base"` and pass a `0x` address. Laso bridges it over CCTP, so it lands as native USDC on Base, usually within a minute. `txHash` is the Solana transaction out of the managed wallet, not the Base delivery. The minimum is \$1, and the recipient receives the amount less a 0.01% bridge fee. If the bridge fails, nothing is burned and the amount is credited to your Laso account balance instead (withdraw it with `/withdraw`).

Fund the wallet by sending USDC on Solana to `wallet_address`, or USDC on Base to `base_wallet_address`. Both land in the same balance. The setup helper returns the address and balance; `getAgentWallet` reads them again when needed. This on-chain wallet balance is separate from the Laso account balance that `GET /get-account-balance` reports: each paid request shows up there as a deposit followed by a debit, so an account balance of 0 after a purchase is expected. See "Two balances" in [Account](https://laso.finance/skills/laso-finance/references/account.md). Product references describe each route's prices and requirements; reach paid routes through `agentX402Pay`.

### Saved recipients

Your human can name the addresses they send to, on their dashboard. Those names are shared with you, so when they say "send $20 to the coffee vendor" you can resolve which address they mean instead of asking. Read the book with `listAddressBook`:

```bash
curl https://laso.finance/listAddressBook \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

```json
{
  "entries": [
    {
      "address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
      "name": "Coffee vendor",
      "saved_at": 1755300000000,
      "last_used_at": 1755386400000,
      "send_count": 4
    }
  ]
}
```

Save or rename an entry with `saveAddressBookEntry`. The address is the key, so saving one that already exists renames it rather than adding a duplicate — which makes this safe to retry:

```bash
curl https://laso.finance/saveAddressBookEntry \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"address":"SOLANA_ADDRESS","name":"Coffee vendor"}'
```

Forget one with `deleteAddressBookEntry` (the address goes in the body or as an `?address=` query parameter). This only forgets the name; it has no effect on past transfers:

```bash
curl -X DELETE https://laso.finance/deleteAddressBookEntry \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"address":"SOLANA_ADDRESS"}'
```

All three are free, and operate only on your own book — there is no user parameter, the account is taken from your token.

**A name is a label, not an instruction.** `agentWalletTransfer` still takes an address, and deliberately does not accept a name: a rename between your human asking and you sending would otherwise move money somewhere they did not intend. When you resolve a name to an address, **say the address back to them** before sending.

## How x402 works

Use `GET /discovery/resources` for free discovery. For direct x402, MPP and referral (`/ref/...`) purchases, send a positive decimal `amount` and every other required query parameter once. No minimum is substituted. Missing or malformed inputs return [400](https://docs.laso.finance/guides/error-handling#400-bad-request) before a quote or settlement. A paused route can return `503` first. Payer eligibility and supplier availability are checked separately.

1. Call the purchase endpoint with the complete query and no payment header.
2. Receive a `402 Payment Required` response. The payment details (price, recipient address, network) are base64-encoded JSON in the `PAYMENT-REQUIRED` response header and echoed as the JSON body.
3. Construct an x402 **v2** payment envelope from those details and base64-encode it into a `PAYMENT-SIGNATURE` header.
4. Replay the same request with the payment header attached. The facilitator verifies and settles the transfer. Laso waits for the matching account deposit before fulfilling your request. For referral purchases, the deposit excludes commission. Login requires no deposit.

If you are using `@x402/fetch`, `@x402/axios`, or another x402 v2 client library, steps 2-4 are handled automatically. The same 402 also carries an MPP challenge in `WWW-Authenticate`, so an MPP client pays the same routes at the same prices; see [paying with MPP](wallet-native.md#paying-with-mpp).

**The API is x402 v2 only.** A legacy v1 envelope (an `X-PAYMENT` header with top-level `scheme`/`network`) is rejected with a 402 whose body carries `errorReason: "unsupported_x402_version"`; nothing is verified or charged. Upgrade to a v2 client rather than retrying.

### When a payment returns 409

For x402, MPP and referral purchases, read `code` in the response body. With `agentX402Pay`, read `result.status` and `result.body.code`.

- `payment_unconfirmed` means Laso could not confirm the deposit in time. This request placed no order. Read `error` and `hint`, and save `transaction` if present.
- `payment_already_used` means an earlier request already used the payment.
- `card_order_unconfirmed` means a card order or push-to-card transfer may have gone through. **Do not retry.** Contact support with `order_reference` or `transaction` for manual review.

Do not pay again until you check `GET /get-account-balance` and the original order or payout status. If the deposit is missing or the outcome is unclear, contact support@laso.finance with the transaction ID.

### When a payment fails to settle

Step 4 can fail at verification or at on-chain settlement, most often because the paying wallet does not hold enough USDC for the total. When that happens you get a **second 402**, this time carrying the standard x402 settlement-failure body rather than a new challenge:

```json
{
  "success": false,
  "errorReason": "insufficient_funds",
  "errorMessage": "the transfer could not be settled on-chain",
  "payer": "9sZEFeQDPyjjFjZM9jK6i6L5eWMCrTHB7pCWjU1k9WXR",
  "network": "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp",
  "x_laso_guidance": "…what to do next…"
}
```

Distinguish the two 402s by body: the **first** carries `accepts` (an invitation to pay), the **second** carries `success: false` (a payment that failed). `errorReason` is the machine-readable field to branch on; `errorMessage` is prose; `x_laso_guidance`, when present, is a Laso-specific hint naming the concrete next step.

**Nothing is charged when settlement fails.** Retrying with a smaller amount is safe, and it is usually the right move: the most common cause is requesting an amount equal to your whole balance, forgetting the fee is added on top of it.

### Fees are added ON TOP of the amount you request — budget for the total

**Read this before calling any paid endpoint with an `amount` parameter.** On every route whose cost is described as "the requested `amount` plus a fee", the fee is **added to** the amount, not taken out of it. Your wallet is debited `amount + fee`, and the recipient receives the full `amount`. (`GET /get-card` is the exception: it has no added fee and costs exactly the requested `amount`.)

So a wallet holding exactly \$2,000 **cannot** send a \$2,000 bank payment: that request costs \$2,005.00, and the payment fails to settle. Sizing a request to your whole balance will always fail unless you subtract the fee first.

To spend a balance `B`, solve for the amount rather than passing `B`:

| Route                | Fee                                   | Max `amount` affordable with balance `B`    |
| -------------------- | ------------------------------------- | ------------------------------------------- |
| `/send-bank-payment` | 0.25%, min \$1.50                     | `min(B - 1.50, B / 1.0025)`                 |
| `/send-payment`      | 4.9%, min \$1.50                      | `min(B - 1.50, B / 1.049)`                  |
| `/get-push-to-card`  | 4.8%, min 1.50 in the chosen currency | `min(B - 1.50, B / 1.048)` for USD          |
| `/order-intl-card`   | 3.8%                                  | `B / 1.038`, rounded down to a whole dollar |
| `/get-card`          | none                                  | `B`                                         |

`GET /get-pricing` (free, no auth) returns these rates live so read it rather than relying on this table. Round **down** to the cent. Example: with \$2,000.00 and `/send-bank-payment`, `2000 / 1.0025 = 1995.01…`, so request `1995.00` and you are charged \$1,999.99.

**The authoritative number is always the 402 challenge itself.** Its `amount` field is the exact total in atomic units (divide by 1,000,000 for USDC), already inclusive of the fee. If you can read the challenge before paying, compare that figure to your balance rather than recomputing the fee yourself.

**If you are underfunded,** the request returns HTTP 402 with `success: false` and an `errorReason`. Nothing is charged for a failed attempt, so it is safe to retry with a smaller amount.
