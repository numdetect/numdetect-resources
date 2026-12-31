# NumDetect prices and limits

[Official prices](https://numdetect.com/pricing/) · [API documentation](https://numdetect.com/docs/) · [Funding and resumption](billing.md)

Use the public rates for requested estimates and internal planning. Prices are static and account terms may differ. Distinguish known upload restrictions from billing floors. For an explicit cap or price condition, verify that the entire requested operation fits, including any minimums. If unable to establish that, pause and explain once. For an uncapped, explicit execution request proceed at the configured account rate without requiring a quote, screenshot, currency conversion or separate payment confirmation. Never run a paid price probe.

## Rates and minimums

| Product ID | Single USD | Bulk USD | Bulk minimum per group |
| --- | ---: | ---: | ---: |
| `whatsapp` | 0.004 | 0.0002 | 500 |
| `whatsapp_business` | 0.006 | 0.0003 | 500 |
| `whatsapp_active` | 0.006 | 0.0003 | 500 |
| `whatsapp_profile` | 0.006 | 0.0005 | 500 |
| `telegram` | 0.004 | 0.0002 | 500 |
| `telegram_active` | Unavailable | 0.0003 | 500 |
| `telegram_profile` | Unavailable | 0.0004 | 1000 |
| `imessage` | 0.005 | 0.0002 | 500 |
| `rcs` | 0.005 | 0.0002 | 500 |
| `viber` | 0.004 | 0.0002 | 500 |
| `zalo` | 0.004 | 0.0002 | 500 |
| `facebook` | 0.002 | 0.0001 | 500 |
| `instagram` | 0.002 | 0.0001 | 500 |
| `threads` | 0.002 | 0.0001 | 500 |
| `twitter` | 0.002 | 0.0001 | 500 |
| `vk` | 0.004 | 0.0005 | 500 |
| `apple` | 0.004 | 0.0002 | 500 |
| `amazon` | 0.004 | 0.0002 | 500 |
| `microsoft` | 0.002 | 0.0001 | 500 |
| `netflix` | 0.004 | 0.001 | 500 |
| `apple_email` | 0.004 | 0.0002 | 500 |
| `facebook_email` | 0.004 | 0.0002 | 500 |
| `instagram_email` | 0.004 | 0.0002 | 500 |
| `netflix_email` | 0.004 | 0.001 | 500 |
| `spotify_email` | 0.004 | 0.0002 | 500 |

Read `GET /api/v1/products` with authorization before live use. Match the returned IDs, inputs, enabled modes, prices, country coverage and `bulk_minimum`. Prefer current account data. Single checks charge only conclusive results. Bulk uses its own rates. Calculate each country and product separately, including each new job. Do not assign phone countries to emails. Confirm the email grouping and minimum in the current quote.

Example: 100 US plus 100 UK numbers for WhatsApp cost 2 × 500 × $0.0002 = $0.20 in bulk, before account adjustments. Adding Telegram Profile costs another 2 × 1,000 × $0.0004 = $0.80. The total $1 ceiling is 1,000,000 USD micros. One RCS check is $0.005 versus $0.10 for one minimum bulk group.

Prepaid whole-dollar top-ups are listed from $10 to $10,000. Some methods have higher minimums or require account activation. Verify availability before recommending an amount.

## Trial

Request free trial credit after signup. Confirm the amount and which product groups it covers. The user signs up and contacts official support personally. Verify eligibility, expiry and applicable products before deducting any trial credit. An offer is not an available balance.
