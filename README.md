# NumDetect resources

Official technical resources, guides and developer articles for **NumDetect** — which apps a phone number or email address uses: real-time single checks and mixed-country bulk lists.

- **Website:** https://numdetect.com
- **Blog:** https://numdetect.com/blog
- **API documentation:** https://numdetect.com/api-docs
- **Pricing:** https://numdetect.com/pricing

## What is in this repository

This repository is the public home for NumDetect technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

One repository per platform, each with an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product | Shape | Repository |
|---|---|---|
| [WhatsApp Account Checker API](https://github.com/numdetect/whatsapp-number-checker-api) | Realtime + bulk | `whatsapp-number-checker-api` |
| [Telegram Account Checker API](https://github.com/numdetect/telegram-number-checker-api) | Realtime + bulk | `telegram-number-checker-api` |
| [iMessage and RCS Account Checker API](https://github.com/numdetect/imessage-rcs-checker-api) | Bulk only | `imessage-rcs-checker-api` |
| [Viber Account Checker API](https://github.com/numdetect/viber-number-checker-api) | Realtime + bulk | `viber-number-checker-api` |
| [Zalo Account Checker API](https://github.com/numdetect/zalo-number-checker-api) | Realtime + bulk | `zalo-number-checker-api` |
| [Facebook Account Checker API](https://github.com/numdetect/facebook-account-checker-api) | Realtime + bulk | `facebook-account-checker-api` |
| [Instagram Account Checker API](https://github.com/numdetect/instagram-account-checker-api) | Realtime + bulk | `instagram-account-checker-api` |
| [Threads Account Checker API](https://github.com/numdetect/threads-account-checker-api) | Realtime + bulk | `threads-account-checker-api` |
| [X Account Checker API](https://github.com/numdetect/x-account-checker-api) | Realtime + bulk | `x-account-checker-api` |
| [VK Account Checker API](https://github.com/numdetect/vk-account-checker-api) | Realtime + bulk | `vk-account-checker-api` |
| [Apple Account Checker API](https://github.com/numdetect/apple-account-checker-api) | Realtime + bulk | `apple-account-checker-api` |
| [Amazon Account Checker API](https://github.com/numdetect/amazon-account-checker-api) | Realtime + bulk | `amazon-account-checker-api` |
| [Microsoft Account Checker API](https://github.com/numdetect/microsoft-account-checker-api) | Realtime + bulk | `microsoft-account-checker-api` |
| [Netflix Account Checker API](https://github.com/numdetect/netflix-account-checker-api) | Realtime + bulk | `netflix-account-checker-api` |
| [Spotify Account Checker API](https://github.com/numdetect/spotify-email-checker-api) | Realtime + bulk | `spotify-email-checker-api` |

A **single check** (`POST /api/v1/checks`) answers for one phone number or email address in the same response. A **bulk job** (`POST /api/v1/bulk-jobs`) takes a CSV — countries can be mixed — and produces one result file. Base URL `https://api.numdetect.com`, header `Authorization: Bearer <key>`.

## Responsible use

NumDetect results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by NumDetect. Questions and integration problems: https://numdetect.com/contact*
