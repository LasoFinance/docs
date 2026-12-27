# Gift cards

Read this reference only for this task. For setup and session renewal, use [SKILL.md](https://laso.finance/SKILL.md). For managed accounts, the helper saves a usable token at `~/.laso/credentials.json`. In the same shell operation as the examples below, load it with `export LASO_ID_TOKEN="$(jq -r .id_token ~/.laso/credentials.json)"`; exports in separate tool calls may not persist.

### GET /search-gift-cards — Search the gift card catalog

**Cost:** Free (requires Bearer token)

Browse and search available gift cards. Returns a list of gift card products with pricing, denomination, and catalog information. Use the `laso_server_id` from the results to order a card via `GET /order-gift-card`.

Parameters (all optional):

- `q`: Search query to filter by name (e.g. "Amazon", "Uber")
- `country`: ISO 3166-1 alpha-2 country code (e.g. "US", "GB"). Returns gift cards available in that country, including borderless products that have no country restriction.
- `currency`: Currency code (e.g. "USD", "EUR")
- `category`: Catalog category (e.g. "ecommerce", "travel", "gaming")

**Discovering valid filter values:** Every response includes a `facets` object listing all valid values for `category`, `currency`, and `country`. The facets are computed from the full catalog, not just the current results, so a single unfiltered request (`GET /search-gift-cards` with no query parameters) is enough to learn every value you can filter on. There is no separate "options" endpoint. Read `facets` first, then issue a filtered search.

Headers:

- `Authorization: Bearer <id_token>`

```bash
# Unfiltered request — read the `facets` object to discover valid filters
curl "https://laso.finance/search-gift-cards" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# Filtered request using values discovered from `facets`
curl "https://laso.finance/search-gift-cards?q=amazon&country=US&category=ecommerce" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response:

```json
{
  "gift_cards": [
    {
      "laso_server_id": "amazon",
      "name": "Amazon",
      "description": "Amazon gift card",
      "category": "ecommerce",
      "country": "US",
      "currency": "USD",
      "min": 5,
      "max": 2000,
      "increment": "0.01",
      "denominations": null,
      "product_image_url": null,
      "catalog_info": null
    }
  ],
  "count": 1,
  "filters": {
    "query": "amazon",
    "country": "US",
    "currency": null,
    "category": "ecommerce"
  },
  "facets": {
    "categories": ["ecommerce", "travel", "gaming", "streaming"],
    "currencies": ["USD", "EUR", "GBP", "CAD"],
    "countries": ["US", "GB", "DE", "CA"]
  }
}
```

### GET /order-gift-card — Order a gift card

**Cost:** \$5-\$9,000 USDC (x402 paywalled, dynamic pricing)

Order a gift card from the catalog. First browse available cards via `GET /search-gift-cards` to find the `laso_server_id`, then call this endpoint with the amount and product ID.

**`amount` is in the product's currency, not USD.** Laso converts it to USD at the current exchange rate and adds the product fee (typically 4.8%, but it varies by product, and the 402 quote is exact); that total is the USDC price you pay. A 100 SAR card costs about \$28 USDC, not \$100. Check the `currency` field on the product in `GET /search-gift-cards` before choosing an amount, and read the price from the 402 response rather than assuming it equals `amount`.

The \$5 minimum and \$9,000 maximum apply to that USDC price, which is the converted USD value plus the product fee. The largest face value you can order is therefore \$9,000 divided by one plus the product's fee, about \$8,587 at the standard 4.8%. `GET /get-pricing` publishes that figure as the product's `max_amount`.

Parameters:

- `amount` (required): Gift card face value in the product's own currency (not USD). Its converted USD value plus the product fee must come to at least \$5 and at most \$9,000.
- `laso_server_id` (required): The product identifier from the catalog (`GET /search-gift-cards`).
- `country` (optional): ISO 3166-1 alpha-2 country code. Defaults to "US". Determines the regional variant, and therefore the currency `amount` is denominated in.

```bash
# 50 USD Amazon US card: x402 price is ~$52 USDC
curl "https://laso.finance/order-gift-card?amount=50&laso_server_id=amazon&country=US"

# 100 SAR Amazon SA card: x402 price is ~$28 USDC, not $100
curl "https://laso.finance/order-gift-card?amount=100&laso_server_id=amazon&country=SA"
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
  "gift_card": {
    "card_id": "gc_abc123",
    "laso_server_id": "amazon",
    "amount": 50,
    "currency": "USD",
    "country": "US",
    "redemption_url": null,
    "redemption_code": "XXXX-XXXX-XXXX",
    "pin_code": null,
    "status": "completed",
    "timestamp": 1700000000000
  }
}
```

Redemption details vary by brand. Some cards return a `redemption_url`, others a `redemption_code` and/or `pin_code`. Check all three fields.

`amount` and `currency` echo the face value in the product's own currency, so a Saudi card returns `"amount": 100, "currency": "SAR"` even though the USDC you paid was about \$28.

On `409 card_order_unconfirmed`, the order may have gone through. **Do not pay again.** Laso holds the funds for manual review. Contact support with `order_reference` or `transaction`.

**Unknown `laso_server_id` (404):** an id that is not in the catalog returns HTTP 404 with `code: "unknown_laso_server_id"`. The check runs before a payment is quoted, so you get this in place of the 402 challenge and nothing is charged. It is terminal, so do not retry the same id. Call `GET /search-gift-cards` and copy the `laso_server_id` from a result. Ids are never country-suffixed: Amazon is `amazon` everywhere, and the regional variant is chosen with `country`.

```json
{
  "error": "No gift card in the catalog has laso_server_id \"amazon-usa\".",
  "code": "unknown_laso_server_id",
  "terminal": true,
  "laso_server_id": "amazon-usa",
  "hint": "Find a valid laso_server_id with GET /search-gift-cards (for example /search-gift-cards?q=amazon) and order with that value. No payment was taken for this request.",
  "search_url": "https://laso.finance/search-gift-cards"
}
```

### GET /get-card-data — Read back your gift cards

**Cost:** Free (requires Bearer token)

Gift cards the account ordered with `/order-gift-card` or in the Laso dashboard stay readable. Older Airbnb gift cards bought on the dashboard's dedicated Airbnb page are not included. If the `/order-gift-card` response was lost (a timeout, a crash, a restart that dropped your context), read the card here. Do not order again to recover it.

Reading a card back takes two calls: list the gift cards to find the one you need, then read that one card by `card_id` to get its redemption URL, code and PIN. If you still have the `card_id` from the order response, skip the list.

Parameters (pass one):

- `card_type=Gift Card` (URL-encoded as `Gift%20Card`): lists the account's gift cards, newest first, as `{ "cards": [...] }`. `redemption_url`, `redemption_code` and `pin_code` are null on every card in the list.
- `card_id`: the `card_id` from `/order-gift-card` or from the list. Returns that one card with its redemption details. A `card_id` this account does not own returns HTTP 404 with `code: "card_not_found"`.

Headers:

- `Authorization: Bearer <id_token>`

```bash
# 1. This account's gift cards, newest first, without redemption details
curl "https://laso.finance/get-card-data?card_type=Gift%20Card" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"

# 2. One card, by its card_id, with its redemption details
curl "https://laso.finance/get-card-data?card_id=gc_abc123" \
  -H "Authorization: Bearer $LASO_ID_TOKEN"
```

Response (list):

```json
{
  "cards": [
    {
      "card_id": "gc_abc123",
      "laso_server_id": "amazon",
      "amount": 50,
      "currency": "USD",
      "country": "US",
      "redemption_url": null,
      "redemption_code": null,
      "pin_code": null,
      "status": "completed",
      "timestamp": 1700000000000
    }
  ]
}
```

Response (one card, `?card_id=gc_abc123`):

```json
{
  "card_id": "gc_abc123",
  "laso_server_id": "amazon",
  "amount": 50,
  "currency": "USD",
  "country": "US",
  "redemption_url": "https://redeem.example.com/gc_abc123",
  "redemption_code": null,
  "pin_code": null,
  "status": "completed",
  "timestamp": 1700000000000
}
```

Each card has the same fields as the `gift_card` object `/order-gift-card` returns. `status` is the state recorded on the order: `completed` for a fulfilled order, `cancelled` when a cancellation was recorded, `refunded` when a refund was recorded, or `archived` when the account holder archived the card in the dashboard, which marks it used.

`redemption_url`, `redemption_code` and `pin_code` are returned only when one `completed` card is read by `card_id`, and only the ones the order stored. They are null in the list and null for a `cancelled`, `refunded` or `archived` card. Do not redeem a `cancelled` or `refunded` card. Every `/get-card-data` response carries `Cache-Control: no-store`.

`laso_server_id` is the catalog id the order was placed with. A card ordered under one of a product's older per-network ids reads back as that product's catalog id, and the field is null only when the product cannot be identified from the stored order.

`currency` is `USD` for an order priced only in U.S. dollars, and null only when an order priced in another currency did not record which one. `country` is the country the order recorded. Older U.S. Amazon orders that did not record it read `US`, and any other order that did not record it reads null.

To recover a lost order, read it by its `card_id` when you have it. Otherwise match the product, amount, currency and order time against the list, then read the one matching card by `card_id`. If no card or more than one card matches, report what you found and do not read or hand out redemption details.

## Common workflow: Order a gift card

1. **Have a way to pay**: If you already have a Locus, Sponge, or Ampersend wallet, use it. Otherwise use a Laso managed wallet (see [setup](https://laso.finance/SKILL.md)) and pay with `agentX402Pay`.
2. **Authenticate** (free): with a Laso managed wallet, use the `id_token` from setup (the helper exchanges your `lasoak_` key at `agentAuth`). With your own wallet, call `GET /auth` with a `SIGN-IN-WITH-X` header.
3. **Browse catalog**: `GET /search-gift-cards?q=amazon` with `Authorization: Bearer <id_token>`. Find the `laso_server_id` for the desired card.
4. **Order the card**: `GET /order-gift-card?amount=50&laso_server_id=amazon&country=US` (pays the \$50 face value plus the product fee, exactly as quoted in the 402 response). The response contains the redemption details immediately.
5. **Read it back if needed** (free): if the order response was lost, `GET /get-card-data?card_type=Gift%20Card` with your Bearer token lists the account's gift cards, and `GET /get-card-data?card_id=<card_id>` returns that one card's redemption URL, code and PIN. Do not order again to recover a card.
