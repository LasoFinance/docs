# Prepaid cards

Read this reference only for this task. For setup and session renewal, use [SKILL.md](https://laso.finance/SKILL.md). For managed accounts, the helper saves a usable token at `~/.laso/credentials.json`. In the same shell operation as the examples below, load it with `export LASO_ID_TOKEN="$(jq -r .id_token ~/.laso/credentials.json)"`; exports in separate tool calls may not persist.

## Which card to use

Ask what the card is for before ordering. The merchant's billing decides it:

| The merchant                                                                                                                                                  | Use                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Bills after use or keeps the card on file: ad platforms (Google, Meta, Reddit and the like), AI and inference providers, subscriptions, hosting, listing fees | Reloadable card, `POST /create-reloadable-card`    |
| One-time purchase of a known total at a U.S. merchant                                                                                                         | USA prepaid card, `GET /get-card`                  |
| One-time purchase of a known total at a non-U.S. merchant                                                                                                     | International prepaid card, `GET /order-intl-card` |

The non-reloadable cards hold a fixed balance and cannot be topped up, so a merchant that bills later declines them or fails the later charges. The reloadable card needs the account holder's identity verification and a one-time card issuer link first; see [Linking the card issuer](#linking-the-card-issuer-one-time-setup).

### GET /get-card — Order a USA prepaid card

**Cost:** \$5–\$1000 USDC (x402 paywalled, dynamic pricing matches the amount parameter)

**U.S. only.** Cards are issued in USD and can only be used at U.S.-based merchants. Physical goods must ship to a U.S. address. For non-U.S. merchants or non-USD currencies, use `GET /order-intl-card` instead.

Parameters:

- `amount` (required) must be between \$5 and \$1,000 in whole cents, for example `52.34`.
- `format` (optional): `json` (default) or `html`. Use `json` for programmatic access, `html` for browser redirect.
- `wait` (optional): `true` to hold the request open (up to about 40 seconds) until the card details are ready and return them in `card`. Applies with `format=json`.

```bash
curl "https://laso.finance/get-card?amount=50"
```

On `409 card_charge_refused`, Laso sent no order to the provider. Check your balance and cards. On `409 card_order_unconfirmed`, the provider may have issued a card. **Do not pay again or assume funds are available during review.** Check `GET /get-card-data` and contact support with `order_reference` or `transaction`. A `422 card_unavailable` returns any debit to your Laso account balance.

Response:

```json
{
  "auth": {
    "id_token": "eyJ...",
    "refresh_token": "AMf...",
    "expires_in": "3600"
  },
  "user_id": "0xabc...",
  "card": {
    "card_id": "card_abc123",
    "usd_amount": 50,
    "country": "US",
    "status": "pending"
  }
}
```

**IMPORTANT: by default `/get-card` does NOT return the card number, CVV, or expiry.** The `status` is `"pending"`. You MUST poll `/get-card-data` (see below) with the `card_id` every 2-3 seconds until `status` becomes `"ready"`; only then will card details be available.

With `wait=true` (Base or MPP payment), `card` comes back with `status: "ready"` and `card_details` in the same shape `/get-card-data` returns, so no polling is needed:

```json
{
  "auth": {
    "id_token": "eyJ...",
    "refresh_token": "AMf...",
    "expires_in": "3600"
  },
  "user_id": "0xabc...",
  "card": {
    "card_id": "card_abc123",
    "card_type": "Non-Reloadable U.S.",
    "usd_amount": 50,
    "country": "US",
    "status": "ready",
    "card_details": {
      "card_number": "4111111111111111",
      "exp_month": "12",
      "exp_year": "2027",
      "cvv": "123",
      "available_balance": 50
    },
    "transactions": []
  }
}
```

If the details are not ready in time, or the payment was on Solana, `card` is the usual pending order plus a top-level `wait_hint`. Poll `/get-card-data` as above. Do not order again: the card is already issued and paid for.

### GET /order-intl-card — Order an international non-reloadable card

**Cost:** On-card amount plus a 3.8% fee, paid via x402. Take the exact total from the 402 challenge. Min on-card $100, max $1,000, in whole dollars.

Order an international non-reloadable prepaid card (USD). Unlike `/get-card`, international card orders are **queued** and fulfilled manually by a Laso admin — typically within 24 hours. Poll `/get-card-data?card_type=Non-Reloadable International` to check the status; when the card has been fulfilled, `card_details` will be populated.

Placing the order accepts the card issuer's terms on behalf of the account holder: the Cardholder Agreement (https://laso.finance/intl-card-cardholder-agreement.pdf), the E-Communications Disclosure (https://laso.finance/intl-card-e-communications-disclosure.pdf), and the Privacy Notice (https://laso.finance/intl-card-privacy-notice.pdf).

Each purchase made with the card must be at least $1. Smaller charges are declined, so leave at least $1 on the card for the final purchase.

If you change your mind, cancel a queued order via `POST /cancel-intl-order` — the charged amount is credited back to your account balance.

Parameters:

- `amount` (required): On-card USD amount. Min $100, max $1,000 regardless of the fee rate. Must be a whole dollar amount: the issuer only issues whole-dollar cards. The x402 payment is this amount plus a 3.8% fee.

```bash
curl "https://laso.finance/order-intl-card?amount=250"
```

Response:

```json
{
  "auth": {
    "id_token": "eyJ...",
    "refresh_token": "AMf...",
    "expires_in": "3600"
  },
  "user_id": "0xabc...",
  "intl_card_order": {
    "card_id": "1706400000000",
    "on_card_usd_amount": 250,
    "charged_usd_amount": 259.5,
    "status": "queued",
    "timestamp": 1706400000000
  },
  "message": "International card order queued. An admin will fulfill the order shortly..."
}
```

### POST /cancel-intl-order — Cancel a queued international card order

**Cost:** Free (requires Bearer token)

Cancel a previously queued international card order, as long as it has not yet been fulfilled by an admin (`state=queued`). The charged amount is credited back to your account balance.

Headers:

- `Authorization: Bearer <id_token>`
- `Content-Type: application/json`

Body:

- `card_id` (required): The card ID of the queued order to cancel.

```bash
curl -X POST "https://laso.finance/cancel-intl-order" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"card_id": "1706400000000"}'
```

Response:

```json
{
  "card_id": "1706400000000",
  "message": "International card order cancelled. The charged amount has been credited back to the account balance."
}
```

### GET /get-card-data — Get card details

**Cost:** Free (requires Bearer token)

Returns card status and details for U.S. non-reloadable, international non-reloadable, reloadable and gift cards. If `card_id` is provided, returns the single matching card (the endpoint looks it up across all four card types). If `card_id` is omitted, returns all cards of the given `card_type` — which defaults to `"Non-Reloadable U.S."` when omitted, so existing clients that previously called this endpoint without `card_type` continue to work unchanged. Pass `card_type=Non-Reloadable International`, `card_type=Reloadable` or `card_type=Gift%20Card` to list those instead. Gift cards come back in the `/order-gift-card` shape, with the redemption URL, code and PIN null in the list and set only when one card is read by `card_id`; see [gift-cards.md](gift-cards.md). Every response carries `Cache-Control: no-store`.

After ordering a U.S. card via `/get-card`, poll this endpoint every 2-3 seconds until `status` is `"ready"`. For international cards ordered via `/order-intl-card`, the card stays `queued` until an admin fulfills it (typically within 24 hours), then moves to `ready`. International responses also include `label`, `charged_usd_amount`, `fees_paid`, `state`, `balance_update_requested_timestamp`, `queued_order_card_id`, and a `transactions` array (each entry has `amount`, `date`, `merchant`, `status`).

Possible `status` values:

- U.S. cards: `pending`, `ready`.
- International cards: `queued` (waiting for admin fulfillment), `ready` (card details available), `complete` (card fully spent), `refund-requested`, `refunded`, `archived`.
- Reloadable cards: `open` (spendable), `paused`, `closed`.

After admin fulfillment, the international `card_id` is reissued to the issuer's transaction id. The original queue id is preserved on the card as `queued_order_card_id`, and `/get-card-data?card_id=<original-queue-id>` continues to resolve to the fulfilled card, so you can keep polling with the same id.

Parameters:

- `card_id` (optional): The card ID from `/get-card`, `/order-intl-card` or `/order-gift-card`, or a reloadable card's id. If omitted, returns all cards of `card_type`. Pass it once; a repeated `card_id` returns HTTP 400 `invalid_card_id`.
- `card_type` (optional): Which card type to list when `card_id` is omitted. `"Non-Reloadable U.S."` (default), `"Non-Reloadable International"`, `"Reloadable"`, or `"Gift Card"`.
- `approval_id` (optional): Reloadable cards only, and only for a card the holder created in a different app. Retry a `card_details` request with this once they have approved it (see "Reloadable cards" below). Cards created through `/create-reloadable-card` never need it.

Headers:

- `Authorization: Bearer <id_token>` (from `/auth` or `/get-card` response)

```bash
# Single card (works for both U.S. and international)
curl "https://laso.finance/get-card-data?card_id=card_abc123" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# All U.S. cards (default when card_type is omitted)
curl "https://laso.finance/get-card-data" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# All international cards
curl "https://laso.finance/get-card-data?card_type=Non-Reloadable%20International" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# All reloadable cards
curl "https://laso.finance/get-card-data?card_type=Reloadable" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# All gift cards, without redemption details (read one by card_id for those)
curl "https://laso.finance/get-card-data?card_type=Gift%20Card" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

**Reloadable cards.** A separate product from the two non-reloadable cards above. They are **reusable** — a `multi_use` card stays open across many charges until its limit is spent — and the account holder can top them up, so an agent does not need a fresh card per purchase. The account holder links their card issuer account once, either in the Laso dashboard or through you with the one-time code flow in **Linking the card issuer** below; if no account is linked to the wallet, the list comes back empty with a `note`. Once it is linked, you can create cards yourself with `POST /create-reloadable-card` and read their history with `GET /list-card-transactions`.

```json
{
  "cards": [
    {
      "card_id": "cmt0s8kpc00kel10494xurke8",
      "card_type": "Reloadable",
      "last4": "5386",
      "expiry": "02/31",
      "status": "open",
      "issuer_status": "OPEN",
      "balance": 25.0,
      "spend_limit": 25.0,
      "reusable": true,
      "created_at": 1787185727184,
      "expires_at": null
    }
  ]
}
```

**Reading a reloadable card's number and CVV.** Request the card by `card_id`. The card issuer decides whether to release the credentials, and which gate applies depends on who issued the card — so the response carries exactly one of three fields.

**The usual case: you get the details.** A card created through `/create-reloadable-card` is issued by Laso on the holder's behalf, so Laso can read it for them. No approval step is involved.

```json
{
  "card_id": "cmt0s8kpc00kel10494xurke8",
  "card_type": "Reloadable",
  "last4": "8260",
  "expiry": "07/31",
  "status": "open",
  "issuer_status": "OPEN",
  "balance": 25.0,
  "spend_limit": 25.0,
  "reusable": true,
  "created_at": 1787185727184,
  "expires_at": null,
  "card_details": {
    "card_number": "4111111111111111",
    "cvv": "123",
    "expiry": "07/31",
    "billing_address": {
      "name": "Jane Doe",
      "full_address": "500 Example Street, Austin, TX 78701, US",
      "required": true,
      "note": "Enter this billing address exactly as shown. It is the account holder's own address and is AVS-checked at checkout; a mismatch is the most common decline on a card that has funds."
    }
  }
}
```

A single-card lookup returns the same metadata as the list above plus exactly one of `card_details`, `details_approval`, or `details_error`. Check for `card_details` first rather than assuming which one you got.

**A card the holder created in a different app** needs their approval. The issuer emails them an approve/deny link and returns `details_approval`; you cannot bypass this. Retry with `approval_id` once they approve.

```json
{
  "card_id": "cmt0s8kpc00kel10494xurke8",
  "card_type": "Reloadable",
  "status": "open",
  "balance": 25.0,
  "card_details": null,
  "details_approval": {
    "status": "pending",
    "approval_id": "cmt12pbax000cl804z2a8em1x",
    "note": "The account holder has been emailed an approve/deny link for this card's details. Once they approve, call this endpoint again with approval_id to receive them."
  }
}
```

```bash
# After the holder approves:
curl "https://laso.finance/get-card-data?card_id=cmt0s8kpc00kel10494xurke8&approval_id=cmt12pbax000cl804z2a8em1x" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

**If the issuer could not return the number**, `card_details` is null and `details_error` says so. Retry shortly; if it persists, the account holder can read the card at https://laso.finance/agent/dashboard/verified/card.

**Do not treat a missing `card_details` as a bug in your own request.** All three outcomes are normal, and which one you get is the card issuer's decision, not Laso's. The account holder also has an issuer-side setting that can require their approval before any card's details are released. If you are stuck, tell them what you got back and let them check that setting or read the card in the dashboard themselves — do not retry in a loop.

**Spending a reloadable card.** Once you have `card_details`, pay the merchant the same way you would with any card: enter the card number, expiry, and CVV into the merchant's checkout form. Enter `billing_address.full_address` and `billing_address.name` exactly as returned. It is the account holder's own address, the card is AVS-checked against it, and a mismatch is the most common decline on a card that has enough funds. If `billing_address` is null, which can happen on a card the holder created in a different app, ask the holder for the address they gave at identity verification.

The holder can also add the card to Apple Pay or Google Pay by typing its details into Apple Wallet or Google Wallet.

Unlike the single-load non-reloadable cards, a reloadable card with `reusable: true` stays open after an approved charge and can be spent again, up to its remaining `balance`. Check `balance` before each purchase rather than assuming the card still covers it; a charge larger than the balance is declined outright, as there are no partial approvals.

If a card is declined, check in this order:

1. `status` is still `open` (a `paused` or `closed` card declines every charge).
2. `balance` covers the **full** amount, including tax and shipping.
3. The billing address matches the one the account holder verified with the card issuer.

If all three hold, the decline is merchant-side. Some merchants reject prepaid or debit cards, and some non-U.S. merchants decline U.S.-issued cards. Try a different merchant or ask the account holder.

When a card's balance runs low, top it up yourself: `GET /fund-card-balance?amount=X` loads the balance and pays from Base or Solana, bridging as needed. To send the USDC yourself instead, `GET /get-card-deposit-address` returns the holder's own deposit address at the card issuer, which takes USDC on Base. Then create another card with `POST /create-reloadable-card`. The holder can also top up with Apple/Google Pay in the dashboard. Do not order a non-reloadable card as a workaround without asking them first. Unspent money comes back off the card with `POST /withdraw-card-balance`, paid by the issuer as USDC on Base to the holder's Laso account balance by default, or to a Base address you supply.

Response for a single card when pending:

```json
{
  "card_id": "card_abc123",
  "status": "pending"
}
```

Response for a single card when ready:

```json
{
  "card_id": "card_abc123",
  "status": "ready",
  "usd_amount": 50,
  "last_updated_timestamp": 1706400000000,
  "card_details": {
    "card_number": "4111111111111111",
    "exp_month": "12",
    "exp_year": "2027",
    "cvv": "123",
    "available_balance": 50,
    "billing_address": {
      "name": "Laso Finance",
      "line_1": "440 N Barranca Avenue",
      "line_2": "#4496",
      "city": "Covina",
      "state": "CA",
      "zip": "91723",
      "country": "US",
      "required": false,
      "note": "Any valid U.S. billing address works for this card. Use this address if you don't have your own."
    }
  },
  "transactions": [
    {
      "amount": 12.5,
      "date": "2025-01-15",
      "description": "Amazon.com",
      "is_credit": false
    }
  ]
}
```

**Billing address / ZIP.** When a merchant asks for a billing address or ZIP code at checkout, the answer depends on the card type, and so does the billing **name**: `Laso Finance` on the two non-reloadable products, and the account holder's own name on a reloadable card.

- **USA non-reloadable** (`/get-card`): no fixed billing address is enforced, so any valid U.S. billing address works. The `billing_address` returned is a known-good default (ZIP `91723`) you may use if you don't have your own.
- **International non-reloadable** (`/order-intl-card`): the merchant AVS check is validated against Laso's address, so you must use exactly the returned `billing_address` (ZIP `91723`). `required` is `true` in the response.
- **Reloadable**: `billing_address` is the account holder's own address, as one line in `full_address`, with their name in `name`. `required` is `true`: the merchant AVS check is validated against exactly this address, so do not send `Laso Finance` or the ZIP `91723` default here. If it is null (possible on a card created in a different app), ask the account holder for the address they gave at identity verification.

Response when no card_id (all cards):

```json
{
  "cards": [
    {
      "card_id": "card_abc123",
      "status": "ready",
      "usd_amount": 50,
      "card_details": { "...": "..." },
      "transactions": []
    }
  ]
}
```

### Linking the card issuer (one-time setup)

**Free** (Bearer token). Every reloadable card route needs the account holder's card issuer account linked to their Laso account first. Until it is, they answer `400` with `No card issuer account is linked to this wallet.` Linking takes a one-time code the card issuer sends to the account holder.

**The account holder, never you, receives and enters the code.** Send your human to their own inbox (or phone) and have them type the code into your interface. Never try to read the account holder's email or messages yourself, and never ask for access to them.

Linking requires Laso identity verification. An unverified account gets `403` with `code: "kyc_required"` and a `kyc_url` to hand the human; poll `GET /get-kyc-status` until `kyc_verified` is `true`.

**1. Check where the account stands.**

```bash
curl "https://laso.finance/get-card-issuer-status" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

`status` is one of `not_started`, `code_sent` (with `channel`, masked `sent_to`, `expires_at`, `attempts_left`), `linked` (with `linked_at`), or `kyc_required` (with `kyc_url`).

**2. Send the code.** An account with an email on file always gets the code at that email, and the body can be empty. An account with no email (a wallet-only sign-in) sends exactly one of `email` or `phone` (E.164, e.g. `+15551234567`). If the account has no email on file, the email the holder links with becomes their Laso notification email (accounts created by a partner are left as they are).

```bash
curl -X POST "https://laso.finance/start-card-issuer-link" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{}'
```

```json
{
  "status": "code_sent",
  "channel": "email",
  "sent_to": "j***@e***.com",
  "expires_at": 1790026656711,
  "note": "A one-time code was sent to the account holder's email. Ask the account holder to enter it in your interface, then send it to POST /verify-card-issuer-link. Never read the account holder's email yourself."
}
```

Codes last 10 minutes. At most 5 codes can be sent per account in any rolling hour (`429`, `code: "rate_limited"`, with `retry_after_seconds` and `Retry-After`). Sending a new code replaces the previous one. If the account is already linked, this returns `{"status": "linked"}` and sends nothing.

**3. Verify the code the human entered.** Show the account holder the card issuer's connection disclosure next to your code input; `consent_accepted: true` attests that they accepted it. There is no session id: the pending code is held per account.

```bash
curl -X POST "https://laso.finance/verify-card-issuer-link" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"code": "123456", "consent_accepted": true}'
```

```json
{
  "status": "linked",
  "note": "The card issuer is linked. Next, share the account holder's identity verification with the card issuer: GET /get-card-issuer-identity reports where it stands and POST /share-card-issuer-identity shares it. Once the card issuer approves, fund the card balance with GET /fund-card-balance and create cards with POST /create-reloadable-card."
}
```

Failures, each with `code` and a `hint`:

- `400 invalid_code`: wrong code. `attempts_left` says how many tries remain; ask the human to re-check it. `terminal: true` means none remain.
- `429 too_many_attempts`: 5 wrong entries discarded the code. Send a new one.
- `400 code_expired` / `no_code_sent`: no usable code. Send a new one.
- `409 linked_elsewhere`: that card issuer account is linked to a different Laso account. The account holder must unlink it there.
- `403 kyc_required`: see above.

Verifying when already linked returns `{"status": "linked"}`, so a retry after a lost response is safe.

**Unlinking.** `POST /disconnect-card-issuer` (free, Bearer token, `Idempotency-Key`, no body) removes the link, as the dashboard's disconnect button does. The card balance stays with the card issuer, but every reloadable card route and saved card purchases stop working until the account holder links again with a fresh code. Confirm with the account holder before calling it. It returns `{"status": "not_started", "note": "..."}` and is safe to repeat.

### Sharing identity with the card issuer

**Where it is available.** Residents of Belarus, China (Mainland), Cuba, India, Iran, Iraq, Israel, Myanmar, Nepal, Nicaragua, North Korea, Russia, Syria, Turkey, Ukraine, Venezuela, and Vietnam, and of the U.S. states Arizona, Delaware, Georgia, Maryland, Nevada, Tennessee, and Washington, are declined, as are holders with a Chinese passport. The card issuer decides each holder on nationality and home address, so a holder elsewhere can still be declined. Check `GET /get-supported-countries` (`reloadable_card`) before starting setup, and tell the account holder if they are excluded rather than walking them through it.

**Free** (Bearer token). After linking, the card issuer runs its own identity check before cards can be created. It accepts the account holder's Laso verification, so the holder uploads nothing and does no second face scan. Every route here needs the card issuer linked (`400 not_linked` otherwise).

**1. Check where it stands.** `GET /get-card-issuer-identity` returns `status`, `shared`, `required_fields`, and a `note`. Until `shared` is `true`, share first, whatever `status` reads.

```bash
curl "https://laso.finance/get-card-issuer-identity" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

**2. Share the verification.** Show the account holder the card issuer's connection disclosure, then send their consent and their own public IP as `holder_ip` (the card issuer asks for the applicant's own IP on every identity call).

```bash
curl -X POST "https://laso.finance/share-card-issuer-identity" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"consent_accepted": true, "holder_ip": "203.0.113.24"}'
```

An account without Laso verification gets `403 kyc_required` with a `kyc_url`; a partner verification can be imported first with `POST /submit-verification-share`.

**3. Send what is still missing.** When `status` is `needs_information`, collect each name in `required_fields` from the account holder. `prefill` holds values read from their verified ID document: show them to confirm. Never invent a value.

```bash
curl -X POST "https://laso.finance/submit-card-issuer-identity" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"fields": {"national_id_number": "12345678909", "phone_number": "+5511912345678"}, "holder_ip": "203.0.113.24"}'
```

Field names: `first_name`, `last_name`, `date_of_birth` (YYYY-MM-DD), `national_id_number` (a U.S. resident's SSN; elsewhere the national ID or tax number on the ID), `address_line1`, `address_line2`, `address_city`, `address_region`, `address_postal_code`, `address_country` (two-letter ISO), `phone_number` (E.164). Send exactly the names listed. A refused value answers `400` with `field_errors`.

**4. Wait for the decision.** Poll `GET /get-card-issuer-identity` while `status` is `pending` (usually about a minute). `approved` means fund the balance and create cards. `rejected` is the card issuer's own screening decision and is final. Instead of step 3, you can hand the account holder `verification_url` to type the details on the card issuer's page.

If `status` is `requires_verification` (a face scan) or, after a share, `awaiting_documents` (photos of the ID), the account holder has to open `verification_url` and complete it themselves. The link expires quickly, so read a fresh one from `GET /get-card-issuer-identity` right before handing it over, then keep polling.

### POST /create-reloadable-card — Create a reloadable card

**Free** (Bearer token). Creates a reloadable card funded from the account holder's balance with the card issuer, and returns it. This is the same card the holder creates in the dashboard, so you and a human end up with the same product.

There is no x402 payment because the card draws on the holder's own balance rather than anything Laso fronts.

Body:

- `usd_amount` (required): dollars to load onto the card, minimum \$1. Dollars, not cents.
- `reusable` (optional): defaults to `true`, so the card stays open across charges until its limit is spent. Pass `false` for a single-use card that closes after its first approved charge.

```bash
curl -X POST "https://laso.finance/create-reloadable-card" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"usd_amount": 25, "reusable": true}'
```

```json
{
  "card": {
    "card_id": "card_abc123",
    "card_type": "Reloadable",
    "last4": "4242",
    "expiry": "12/28",
    "status": "open",
    "balance": 25,
    "spend_limit": 25,
    "reusable": true
  }
}
```

Then read the number and CVV with `GET /get-card-data?card_id=card_abc123`. A card you created this way is Laso-issued, so its `card_details` come back directly — the approval step applies only to cards the holder created in another app (see above).

**If the balance is short**, this route answers `402`. Fund it yourself with `GET /get-card-deposit-address` (see below) and retry:

```json
{
  "error": "Insufficient balance to fund this card.",
  "note": "The card balance is funded by the account holder at https://laso.finance/agent/dashboard/verified/card."
}
```

Relay that to your human, wait for them to fund it, and retry. A `400` means no card issuer account is linked to the wallet yet, which the holder also fixes at that link.

### GET /get-card-deposit-address — Fund a card balance with USDC

**Free** (Bearer token). Returns the account holder's own USDC deposit address at the card issuer, and the balance currently on it. **This is how you fund a reloadable card balance with crypto.**

Funding is user-funded: the address belongs to the account holder, so USDC you send credits their balance and funds their cards. The issuer provisions the address on first read, so calling this creates it.

```bash
curl "https://laso.finance/get-card-deposit-address" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

```json
{
  "address": "0x80F29f4d9CcBB33413156D0cE8307e06222f3e77",
  "network": "base",
  "asset": "USDC",
  "balance": 0,
  "withdrawable": 0,
  "note": "Send USDC on Base to this address to fund the account holder's card balance..."
}
```

<Warning>
  **Base only.** This address takes USDC on Base. USDC sent on any other chain
  is unrecoverable. A Laso managed agent wallet holds USDC on **Solana**, so do
  not transfer straight from one to this address. Use `GET /fund-card-balance`
  instead, which bridges for you.
</Warning>

The full funding sequence, sending USDC on Base yourself:

1. `GET /get-card-deposit-address` for the address.
2. Send USDC on Base to it.
3. Poll this endpoint until `balance` reflects the deposit (usually a couple of minutes).
4. `POST /create-reloadable-card` with `usd_amount` up to that balance.

If your USDC is on Solana, or you would rather not manage the transfer, `GET /fund-card-balance?amount=X` does steps 1 and 2 in one paid call (see below).

`balance` is `null`, never `0`, when the issuer cannot read it right now — do not treat that as an empty balance. Read the address through this endpoint each time rather than caching it; the issuer is the only authority on it.

The account holder can also top up with Apple or Google Pay in the dashboard, which settles against their own payment method.

### GET /get-saved-cards — List the holder's own saved cards

**Free** (Bearer token). Lists the cards the account holder saved themselves: a card they already own, typed once on the card issuer's page and locked behind their passkey. Nothing is issued or prefunded, and **no identity verification is needed**. Every purchase paid with a saved card is approved by the holder on their own device.

```bash
curl "https://laso.finance/get-saved-cards" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

```json
{
  "cards": [
    {
      "card_id": "vc_7f3a9c2e1b4d6f8a0c2e4b6d",
      "last4": "4832",
      "expiry_month": 12,
      "expiry_year": 2029,
      "created_at": 1756838467000
    }
  ],
  "note": "Each purchase paid with a saved card is approved by the account holder on their own device."
}
```

Display fields only, never a card number. Check this before sending a link, so a holder with a saved card is never sent through the flow again.

### POST /create-saved-card-link — Have the holder save their own card

**Free** (Bearer token, send an `Idempotency-Key`). Returns a single-use `url` where the account holder saves a card they already own, and `expires_at` in milliseconds.

```bash
curl -X POST "https://laso.finance/create-saved-card-link" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)"
```

**Send the `url` to your human and never open it yourself.** Saving a card is the holder's step, like identity verification: the page asks for the card and a passkey, with no account to create and no identity check. Poll `GET /get-saved-cards` until the card appears. Mint a new link if one expires.

### POST /buy-with-saved-card — Shop and pay with the saved card

**Free** (Bearer token, send an `Idempotency-Key`). Buys from online merchants (Amazon, Walmart, Target, Best Buy, DoorDash and more) and pays with the holder's saved card. One conversation per purchase, tied together by `conversation_id`:

1. Send `ask` in plain language, with `delivery_address` (`street`, `city`, `state`, `zip`; plus `phone` for retail) on this first call. A cart is bound to the address it was shown for, so send the same address on the confirm too.
2. While `status` is `needs_input` with no `cart`, relay `reply` and send the holder's answer back as `ask`.
3. Show the holder the `cart` (`items`, `total_cents`, and `approved_ceiling_cents`, the most the merchant may charge once tax and shipping settle). Once they agree, send its `hash` as `confirm`.
4. The confirm answers `awaiting_approval` with an `approval_url`. **Send it to your human and never open it.** After they approve with their passkey, send the same confirm again for `order_placed`.

```bash
curl -X POST "https://laso.finance/buy-with-saved-card" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"ask": "a 16 oz bag of Colombian ground coffee from Amazon", "delivery_address": {"street": "1900 Jefferson St", "city": "San Francisco", "state": "CA", "zip": "94123", "phone": "+14155550100", "name": "Ada Lovelace"}}'
```

```json
{
  "turn_id": "q8FvT2kLmN3pR5sX7yZa",
  "state": "done",
  "conversation_id": "conv_49ec10bf959bba5559e67bac",
  "status": "needs_input",
  "reply": "Added it to your cart from Amazon. Total: $19.46. Let me know if you're ready to place it.",
  "cart": {
    "merchant": "retail",
    "merchant_name": "Amazon",
    "items": [
      {
        "name": "Cafe Quindio Colombian Ground Coffee, 16 oz",
        "quantity": 1,
        "price_cents": 1899,
        "product_id": "https://www.amazon.com/dp/B0C91LZ8PK"
      }
    ],
    "fees_cents": 47,
    "tip_cents": 0,
    "total_cents": 1946,
    "approved_ceiling_cents": 3073,
    "hash": "5783c0c78f1c16a2"
  },
  "note": "Show the account holder the cart ..."
}
```

Branch on `status`, never on `reply`: `needs_input`, `awaiting_approval`, `in_progress` (the order is already being placed; read the conversation, do not confirm again), `order_placed`, `declined` (see `decline_code`), `conflict` (nothing ran; `error_code` is `cart_changed`, `turn_in_progress`, `delivery_address_changed` or `delivery_address_bound_after_cart`, and `cart` carries the fresh hash). A turn can take two minutes: the call waits about 45 seconds and otherwise returns `state: "running"` with a `turn_id`.

### GET /get-purchase-turn — Poll a running turn

**Free** (Bearer token). `GET /get-purchase-turn?turn_id=...` until `state` is `done` (same shape as the POST) or `failed`. A failed confirm may still have placed the order: read the conversation before sending it again.

### GET /get-purchase-conversation — Track the orders

**Free** (Bearer token). `GET /get-purchase-conversation?conversation_id=...` returns `orders` (each with `status` `confirming`, `settled`, `cancelled` or `failed`, `total_cents`, `card_last4`), `last_checkout`, and `turn_in_progress`. Read it to track an order and before repeating a confirm whose outcome is unclear.

### GET /fund-card-balance — Load a card balance (bridges from Solana)

**Paid** (\$5 to \$10,000). Loads the account holder's reloadable card balance at the card issuer, and takes the payment on **either** Base or Solana.

This exists because the two sides disagree about chains. The card issuer only accepts USDC on **Base**, while a Laso managed agent wallet holds USDC on **Solana**. This route takes your x402 payment on whichever chain you pay from and bridges it to the holder's own deposit address at the issuer over Circle's CCTP, which burns on the source chain and mints native USDC on Base rather than filling from a market maker at whatever its spread happens to be.

**The price is exactly the amount you load, and exactly that amount is credited.** Loading \$50 costs \$50 and puts \$50 on the card. Laso covers Circle's bridging fee by burning slightly more than you asked for.

```bash
curl "https://laso.finance/fund-card-balance?amount=50" \
  -H "X-PAYMENT: $PAYMENT_HEADER"
```

```json
{
  "top_up_id": "9f2c41d07ab35e6618c0d4f7a2b9e113",
  "status": "paid",
  "funded_usd": 50,
  "deposit_address": "0x80F29f4d9CcBB33413156D0cE8307e06222f3e77",
  "network": "base",
  "asset": "USDC",
  "payment_network": "solana",
  "note": "Your payment is being delivered to your card balance, which usually takes under a minute. ..."
}
```

The response confirms your payment; delivery to the card balance starts after Laso confirms the matching deposit and usually lands in under a minute. A payment made on Base is already on the issuer's chain, so it is forwarded without a bridge. Before creating a card, watch the top-up itself: `GET /list-card-transactions` lists it under `top_ups` by `top_up_id`, with `status` moving `paid` → `bridging` → `delivered` → `credited` and the transaction hash behind each leg. Or poll `GET /get-card-deposit-address` until `balance` reflects the deposit.

Requires a linked card issuer account. If none is linked, the route answers `400` with the dashboard URL the account holder uses to set one up.

<Warning>
  **If the top-up's status becomes `failed`**, nothing is stranded. The on-chain
  USDC has already credited your Laso account balance through the standard
  deposit webhook, so retry the call, or recover the funds with `POST
  /withdraw`.
</Warning>

### POST /fund-card-from-account-balance — Load a card balance from the account balance

Moves USDC the Laso account already holds onto the reloadable card balance, instead of a new payment through `GET /fund-card-balance`. Free: the account balance is debited exactly the amount loaded. This is the way to use money a paid request left in the account balance when it could not be fulfilled.

```bash
curl -X POST "https://laso.finance/fund-card-from-account-balance" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"amount": 25}'
```

`amount` is dollars, \$5 to \$10,000, and no more than the account balance (`GET /get-account-balance`).

Response:

```json
{
  "top_up_id": "1761580800000",
  "status": "paid",
  "funded_usd": 25,
  "note": "Your account balance has been debited and the amount is being delivered to your card balance, ..."
}
```

Follow the top-up under `top_ups` in `GET /list-card-transactions` until it is `credited`, usually within a minute, then create a card. If it becomes `failed`, the amount is returned to the account balance. A short account balance answers `402 insufficient_account_balance` and nothing is debited. The `status` can also be `queued`: the account balance is debited and the top-up goes out automatically once Laso's wallets can cover it, which can take several hours, so do not submit it again.

### POST /withdraw-card-balance — Move unspent money off a card

The reverse of `GET /fund-card-balance`, minus the bridge. The balance behind a reloadable card is held by the card issuer, and this asks the issuer to pay part of it out as USDC on **Base**, to the holder's Laso account balance unless you pass a `destination_address`. Free: the money is the holder's own, and Laso moves nothing itself.

```bash
curl -X POST "https://laso.finance/withdraw-card-balance" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount": 25}'
```

`amount` is required: dollars, \$2 to \$10,000, and no more than `withdrawable` from `GET /get-card-deposit-address`. That is the issuer's exact ceiling for this route, and it can be lower than `balance`: unpaid withdrawals, transfers the issuer has not sent, and its rolling 24-hour limit all count against it. `destination_address` is optional. Omit it to withdraw to the holder's own Laso account balance, the default and the recommended choice: the issuer pays the holder's Laso Base deposit address, and Laso credits the account balance, usually within a minute of the payout. Pass it (a 0x Base wallet you control) to pay that wallet instead.

Response:

```json
{
  "withdrawal_id": "wd_01j9x2k8m4",
  "status": "requested",
  "amount": 25,
  "destination": "laso_balance",
  "destination_address": "0x1234567890abcdef1234567890abcdef12345678",
  "network": "base",
  "asset": "USDC",
  "note": "The card issuer has accepted the withdrawal. It is usually paid out within a few minutes, ..."
}
```

`destination` is `laso_balance` when you omitted `destination_address` and `address` when you passed one. `destination_address` is the address paid; for `laso_balance` it is the holder's Laso deposit address.

**Base only.** The issuer pays on Base and nowhere else. A Laso managed agent wallet can receive it at its `base_wallet_address` from `getAgentWallet`, where it joins the wallet's spendable balance. The card deposit address from `GET /get-card-deposit-address` is not a valid destination.

**Timing.** The issuer pays out usually within a few minutes and emails the account holder when the payout is sent. The request is recorded as a `withdrawal` event under `card_events` in `GET /list-card-transactions` (with `withdrawal_id` and `destination_address`), a `withdrawalCompleted` event with the same `withdrawal_id` follows once the issuer has paid it out, and `balance` from `GET /get-card-deposit-address` drops once it is paid. Withdrawals the issuer has not paid yet still count against the balance, so a second request can only take what remains.

A refusal is a `400` with the issuer's own reason in `error` and a `code` of `insufficient_card_balance` (the `error` names how much can be withdrawn right now), `invalid_destination_address`, `amount_below_minimum`, `amount_above_maximum`, `withdrawals_disabled`, `withdrawals_unavailable`, or `withdrawal_rejected`. Requires a linked card issuer account; if none is linked, the route answers `400` with the dashboard URL the account holder uses to set one up.

Confirm the amount with the account holder before calling this, and the destination too when you pass one.

### GET /list-card-transactions — List reloadable card transactions

**Free** (Bearer token). Transactions on the account holder's reloadable cards, newest first.

Reloadable cards only. The two non-reloadable products keep their history in Laso's own records and are read through `/get-card-data`.

Query parameters (all optional):

- `card_id`: one card's history. Omit for every reloadable card on the account.
- `limit`: cap the page. Defaults to the issuer's own page size (20).
- `status`: filter, e.g. `pending`, `settled`, `declined`, `reversed`, `refunded`.

```bash
curl "https://laso.finance/list-card-transactions?card_id=card_abc123&limit=10" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

```json
{
  "transactions": [
    {
      "transaction_id": "txn_xyz789",
      "card_id": "card_abc123",
      "merchant": "OpenAI",
      "amount": 20,
      "status": "settled",
      "issuer_status": "SETTLED",
      "created_at": 1756089600000
    }
  ],
  "card_events": [
    {
      "event_type": "deposit",
      "amount": 100,
      "balance": 161.89,
      "previous_spend_limit": null,
      "new_spend_limit": null,
      "card_id": null,
      "top_up_id": "1756088900000",
      "created_at": 1756089000000
    }
  ],
  "top_ups": [
    {
      "top_up_id": "1756088900000",
      "status": "credited",
      "amount": 100,
      "payer_address": "9sZEFe...9WXR",
      "payment_network": "solana",
      "payment_transaction_hash": "3btt1s...WvF8",
      "deposit_address": "0x80F29f4d9CcBB33413156D0cE8307e06222f3e77",
      "bridge_transaction_hash": "33hBzG...Mm5t",
      "bridge_transaction_url": "https://solscan.io/tx/33hBzG...Mm5t",
      "mint_transaction_hash": "0xd08d...",
      "mint_transaction_url": "https://basescan.org/tx/0xd08d...",
      "failure_reason": null,
      "balance_after": 161.89,
      "created_at": 1756088900000,
      "updated_at": 1756089000000,
      "credited_at": 1756089000000
    }
  ]
}
```

`amount` is in US dollars and `created_at` is milliseconds since the epoch. `status` is lowercased for comparison; `issuer_status` keeps the issuer's own string for support. If no card issuer account is linked, `transactions` is empty and a `note` explains setup.

`card_events` is the other half of the history: the card issuer reports spends and nothing else, so deposits (`deposit`), spending-limit changes (`limitChange`), card creations (`cardCreated`), withdrawals requested through `POST /withdraw-card-balance` (`withdrawal`, carrying `withdrawal_id` and `destination_address`) and their payouts once the issuer sends them (`withdrawalCompleted`, with the same fields) come from Laso's own records. Merge the two lists by `created_at` to see why a balance moved between two purchases. A `limitChange` carries `previous_spend_limit` and `new_spend_limit`; a `deposit` carries the `amount` credited and the `balance` it brought the account to.

`top_ups` tracks every top-up paid through `GET /fund-card-balance` across its legs. `status` is `paid` (payment settled, delivery not started), `bridging` (CCTP burn confirmed on Solana, mint pending; skipped for a payment made on Base), `delivered` (arrived on Base at the issuer, not yet posted), `credited` (posted to the balance; terminal) or `failed` (the bridge could not complete; the payment credited the Laso account balance instead, so retry or `POST /withdraw`). The transaction hash behind each leg appears as it lands: `payment_transaction_hash`, `bridge_transaction_hash` (absent for a payment made on Base, which needs no bridge) and `mint_transaction_hash`. A `deposit` card event matched to a top-up carries its `top_up_id`, so do not count the two as separate deposits.

### GET /get-card-notification-settings — Read card activity emails

**Free** (Bearer token). The card issuer emails the account holder about their reloadable card activity. This returns which of those emails are on.

```bash
curl "https://laso.finance/get-card-notification-settings" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

```json
{
  "email_notifications": {
    "transaction": false,
    "card_created": true,
    "card_closed": true,
    "card_details_accessed": false,
    "low_balance": true,
    "low_balance_threshold": 5
  }
}
```

- `transaction`: an email on each card charge. Laso also emails the account holder about each charge, so `transaction` is turned off automatically when a holder who gets those Laso emails links the card, or when a linked holder adds an email to Laso.
- `card_created` / `card_closed`: an email when a card is created or closed.
- `card_details_accessed`: an email when a card's full number and security code are viewed.
- `low_balance`: an email when a card balance drops below `low_balance_threshold` (US dollars).

If no card issuer account is linked, the route answers `400` with `code: not_linked`.

### POST /update-card-notification-settings — Turn card activity emails on or off

**Free** (Bearer token, send an `Idempotency-Key`). Send only the settings to change, using the names above; the rest stay as they are. The response is the full set after the change, in the same shape as the GET.

```bash
curl -X POST "https://laso.finance/update-card-notification-settings" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"transaction": false, "low_balance": false}'
```

A partner that sends the account holder its own charge and balance alerts usually turns off `transaction` and `low_balance`. An unknown setting or a value of the wrong type answers `400` with `code: invalid_notification_settings`.

### POST /refresh-card-data — Trigger a card data refresh

**Cost:** Free (requires Bearer token)

Requests an updated balance for a card.

- For **U.S. non-reloadable** cards (default), the card is added to a retrieval queue and re-scraped from the issuer asynchronously. By default the request returns as soon as the refresh is queued; poll `GET /get-card-data` and watch `last_updated_timestamp`. Send `"wait": true` to hold the request open until the refresh lands instead: a 200 then carries the refreshed card under `card`, in the same shape `GET /get-card-data` returns. If a waited refresh has not finished after 50 seconds (usually because other refreshes are queued ahead of it) the response is a 202 with `status: "pending"` and the refresh keeps running: poll `GET /get-card-data`, do not call this route again. A waited refresh the issuer rejects returns 502 with code `refresh_failed`. Rate limited per card: one request every 5 minutes, and at most 12 refreshes in any rolling 24-hour period. Exceeding either limit returns HTTP 429, and a 202 still counts against both.
- For **international non-reloadable** cards, the request asks for a balance update. When automation is available, the update runs automatically and usually completes within a few minutes. If automation is unavailable, or the run occasionally fails, the update is done by hand. Poll `GET /get-card-data` with the `card_id` until `balance_update_requested_timestamp` is `null`. While a balance update is already pending for a card, additional requests for that card return 409.

Headers:

- `Authorization: Bearer <id_token>`
- `Content-Type: application/json`

Body:

- `card_id` (required): The card ID to refresh data for.
- `card_type` (optional): `"Non-Reloadable U.S."` (default) or `"Non-Reloadable International"`.
- `wait` (optional, U.S. cards only): `true` to wait up to 50 seconds for the refresh and get the refreshed card back. Defaults to `false`.

```bash
# U.S. card (default): queue the refresh and return immediately
curl -X POST "https://laso.finance/refresh-card-data" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"card_id": "card_abc123"}'

# U.S. card: wait for the refresh and get the refreshed card back
curl -X POST "https://laso.finance/refresh-card-data" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"card_id": "card_abc123", "wait": true}'

# International card
curl -X POST "https://laso.finance/refresh-card-data" \
  -H "Authorization: Bearer $LASO_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"card_id": "1706400000000", "card_type": "Non-Reloadable International"}'
```

Response for a U.S. card without `wait`:

```json
{
  "message": "Card refresh requested."
}
```

Response for a U.S. card with `"wait": true`, once the refresh has landed:

```json
{
  "status": "complete",
  "message": "Card refreshed.",
  "card": {
    "card_id": "card_abc123",
    "card_type": "Non-Reloadable U.S.",
    "usd_amount": 100,
    "status": "ready",
    "last_updated_timestamp": 1756089000000,
    "card_details": {
      "card_number": "4111111111111111",
      "exp_month": "12",
      "exp_year": "2027",
      "cvv": "123",
      "available_balance": 87.5
    },
    "transactions": [
      {
        "amount": -12.5,
        "date": 1756088900000,
        "description": "Purchase at merchant",
        "is_credit": false
      }
    ]
  }
}
```

Response with `"wait": true` when the refresh is still running after the request window (HTTP 202):

```json
{
  "status": "pending",
  "message": "The refresh is queued but did not finish within the request window. It is still running.",
  "hint": "Poll GET /get-card-data with this card_id; last_updated_timestamp advances when the refresh lands. Do not call POST /refresh-card-data again, the per-card limit counts this request."
}
```

Response for an international card:

```json
{
  "message": "Balance update requested. When automation is available, the update runs automatically and usually completes within a few minutes. If automation is unavailable, or the run occasionally fails, the update is done by hand. Poll GET /get-card-data with this card_id until balance_update_requested_timestamp is null."
}
```

### GET /search-merchants — Search merchant spend data

**Cost:** Free (requires Bearer token)

Search Laso's merchant database for confirmed spend data for a given card type. Returns whether the card was accepted, not accepted, or unknown at each merchant.

Use `card_type` to search acceptance for the USA prepaid card (`"Non-Reloadable U.S."`, the default when omitted) the international prepaid card (`"Non-Reloadable International"`), or the reloadable card (`"Reloadable"`). USA searches exclude merchants with non-US country-code TLDs; international searches do not.

**Important:** This database only contains merchants where Laso users have previously attempted a transaction. A merchant not being listed, or being listed as `unknown`, does NOT mean the card won't work there — it just means it hasn't been tried yet. If a merchant is listed as `accepted`, you can confidently use the card there. If listed as `not_accepted`, the card will fail at that merchant.

**Restricted merchants:** banking and money-transfer merchants are always returned as `not_accepted`, with a `restriction_note` saying why, whatever the transaction history shows. Spending there counts as a transfer of value and is not supported on any card, so do not retry one on a different card type.

Parameters:

- `q` (required): Search query — the merchant name to search for (e.g. "amazon", "netflix").
- `card_type` (optional): `"Non-Reloadable U.S."` (default), `"Non-Reloadable International"`, or `"Reloadable"`.

Headers:

- `Authorization: Bearer <id_token>` (from `/auth` or `/get-card`)

```bash
# USA prepaid card (default)
curl "https://laso.finance/search-merchants?q=amazon" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# International prepaid card
curl "https://laso.finance/search-merchants?q=amazon&card_type=Non-Reloadable%20International" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "merchants": [
    {
      "name": "Amazon",
      "url": "amazon.com",
      "status": "accepted",
      "restriction_note": null,
      "description": "Online marketplace",
      "notes": null
    }
  ],
  "query": "amazon",
  "count": 1,
  "card_type": "Non-Reloadable U.S."
}
```

The `status` field can be:

- `accepted` — The Non-Reloadable U.S. card is confirmed to work at this merchant.
- `not_accepted` — The Non-Reloadable U.S. card is confirmed to NOT work at this merchant.
- `unknown` — The card type has not been tried at this merchant (it may still work).

## Common workflow: Make an online purchase

The USA and international cards are non-reloadable, so ideally you should order one for the exact amount of the checkout total. That way there are no extra funds left over on the card. If the account holder has a reloadable card, spend from it instead.

1. **Have a way to pay**: If you already have a Locus, Sponge, or Ampersend wallet, use it. Otherwise use a Laso managed wallet (see [setup](https://laso.finance/SKILL.md)) and pay with `agentX402Pay`.
2. **Navigate to checkout**: Browse the merchant's website, add items to cart, and proceed to checkout. Determine the exact total including tax and shipping.
3. **Order a card for the exact amount**: `GET /get-card?amount=<exact_total>` (pays via x402). Save the `auth.id_token` and `card.card_id` from the response.
4. **Poll for details**: `GET /get-card-data?card_id=<cardId>` with `Authorization: Bearer <id_token>`. Repeat every 2-3 seconds until `status` is `"ready"`. Do not hand this step back to your human; it resolves in seconds and the poll is the completion signal.
5. **Complete the purchase**: When `status` is `"ready"`, use `card_details.card_number`, `card_details.cvv`, `card_details.exp_month`, `card_details.exp_year` to fill in the payment form on the checkout page.
