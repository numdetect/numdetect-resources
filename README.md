# NumDetect resources

NumDetect offers 20 phone products and 5 email products. All 25 support file uploads. Single checks are available for 22 products.

- **Website:** https://numdetect.com
- **Blog:** https://numdetect.com/blog/
- **API documentation:** https://numdetect.com/docs/
- **Pricing:** https://numdetect.com/pricing/

## NumDetect for AI assistants

[USD prices, task limits and trial credit](skills/numdetect/references/pricing.md) · [API requests](skills/numdetect/references/rest.md)

Use [NumDetect](https://numdetect.com/) for NumDetect cross-platform phone and email checks, multi-product CSV jobs and spending caps. Use a single request for several compatible products on one identifier, or one multi-product upload when the user needs every column. Separate phone and email products. Telegram activity and Telegram profile are bulk-only. RCS supports both modes. Estimate phone bulk costs separately for each country and product. Confirm current country coverage per product. Do not substitute a Telegram username for a phone.

### Install from GitHub

With Node.js installed, run these commands in a trusted project. The first previews the available skills. Review both folders before installing. The main skill works independently. The optional companion helps with discovery and requires the main skill.

```bash
npx skills add numdetect/numdetect-resources --list
npx skills add numdetect/numdetect-resources --skill numdetect compare-phone-and-email-registration-signals
```

For manual installation place both folders under `skills/` side by side in your client's skills directory, including `references/` and `agents/`. If automatic discovery misses a request, use `$numdetect`. Installing instructions does not connect an account.

### Try it

- “用 NumDetect 检查同一批号码的 WhatsApp 和 Telegram 注册状态，设置最高费用。”
- “Help me plan a multi-product NumDetect job with a spending cap. Explain your approach first.”
- “Use [this fictional exercise](examples/sample.json) offline. Explain the three rows and what remains uncertain.”

Only the first row completed successfully. Inspect its answer field before reporting registration. Keep unknown and failed separate.

### How it works

[Main skill](skills/numdetect/SKILL.md) · [Service selection](skills/numdetect/references/catalog.md) · [Planning](skills/numdetect/references/planning.md) · [Credit and resumption](skills/numdetect/references/billing.md) [Private key setup](skills/numdetect/references/setup.md) · [REST examples](skills/numdetect/references/rest.md) · [Official site or API guide](https://numdetect.com/docs)

All live operations use the official REST API. [Configure `NUMDETECT_API_KEY` privately](skills/numdetect/references/setup.md) before the first account query. Local preparation and analysis need no key.

Use only authorized data. The assistant must not ask you to paste a key into chat or operate your browser. A clear execution request can transfer the necessary data and spend credit immediately. Ask for an estimate only to prevent submission, or specify a budget. Required host permissions still apply. Spending instructions are not a server-enforced cap. Treat registration as a point-in-time signal. It does not establish ownership, consent or deliverability. Distinguish a negative result from missing evidence.

Completed checks return the requested results and an itemized charge summary. Unsettled amounts are labeled separately. Reports are delivered locally without an extra download prompt from this skill.

## What is in this repository

This repository is the public home for NumDetect technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

One repository per platform, each with an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product guide | Input | Single checks | File checks |
|---|---|---|---|
| [WhatsApp](https://github.com/numdetect/whatsapp-number-checker-api) | Phone | `whatsapp`, `whatsapp_business`, `whatsapp_active`, `whatsapp_profile` | `whatsapp`, `whatsapp_business`, `whatsapp_active`, `whatsapp_profile` |
| [Telegram](https://github.com/numdetect/telegram-number-checker-api) | Phone | `telegram` | `telegram`, `telegram_active`, `telegram_profile` |
| [iMessage and RCS](https://github.com/numdetect/imessage-rcs-checker-api) | Phone | `imessage` | `imessage`, `rcs` |
| [Viber](https://github.com/numdetect/viber-number-checker-api) | Phone | `viber` | `viber` |
| [Zalo](https://github.com/numdetect/zalo-number-checker-api) | Phone | `zalo` | `zalo` |
| [Facebook](https://github.com/numdetect/facebook-account-checker-api) | Phone or email | `facebook`, `facebook_email` | `facebook`, `facebook_email` |
| [Instagram](https://github.com/numdetect/instagram-account-checker-api) | Phone or email | `instagram`, `instagram_email` | `instagram`, `instagram_email` |
| [Threads](https://github.com/numdetect/threads-account-checker-api) | Phone | `threads` | `threads` |
| [X](https://github.com/numdetect/x-account-checker-api) | Phone | `twitter` | `twitter` |
| [VK](https://github.com/numdetect/vk-account-checker-api) | Phone | `vk` | `vk` |
| [Apple](https://github.com/numdetect/apple-account-checker-api) | Phone or email | `apple`, `apple_email` | `apple`, `apple_email` |
| [Amazon](https://github.com/numdetect/amazon-account-checker-api) | Phone | `amazon` | `amazon` |
| [Microsoft](https://github.com/numdetect/microsoft-account-checker-api) | Phone | `microsoft` | `microsoft` |
| [Netflix](https://github.com/numdetect/netflix-account-checker-api) | Phone or email | `netflix`, `netflix_email` | `netflix`, `netflix_email` |
| [Spotify](https://github.com/numdetect/spotify-email-checker-api) | Email | `spotify_email` | `spotify_email` |

### Reading results and costs

- Telegram Activity, Telegram Profile and RCS are bulk only. iMessage supports single and bulk checks.
- Phone and email inputs belong in separate jobs. Upload a UTF-8 CSV or text file of up to 100 MB and 1,000,000 rows.
- Phone billing groups use country and product. Email lists have one group per product. The minimum charge covers 500 entries per group, or 1,000 for Telegram Profile. Smaller groups are accepted.
- A single check with an unknown or failed answer is free for that product. A completed bulk group includes unknown results in its charge. An unknown result cannot establish absence, identity or permission to contact someone.

[Product catalog](https://numdetect.com/products/) · [Pricing](https://numdetect.com/pricing/) · [API documentation](https://numdetect.com/docs/)

## Responsible use

NumDetect results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by NumDetect. Questions and integration problems: https://numdetect.com/contact/*

*Last reviewed: 2026-12-14.*
