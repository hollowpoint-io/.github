# Hollow Point — Open-Source MedusaJS v2 Plugins & AI Tooling

[Hollow Point](https://hollowpoint.io) is a UK ecommerce engineering consultancy and [Official Medusa Expert](https://medusajs.com/experts/hollowpoint-io). We build owned Medusa.js v2 commerce stacks, run senior Shopify & Medusa operations, and install private AI agents connected to live business data.

## Open-Source MedusaJS v2 Plugins (`@hollowpoint` on npm · MIT)

Eleven single-purpose MIT plugins extracted from real Shopify-to-Medusa builds — smoke-tested together on Medusa.js `2.19.0` and PostgreSQL 16. Four (`Navigation`, `Media Library`, `GDPR`, `Automatic Collections`) were featured in Medusa's [December 2026 Integrations Roundup](https://medusajs.com/blog/integrations-dec-26). Browse live Admin screenshots and architecture notes at **[hollowpoint.io/medusa-plugins](https://hollowpoint.io/medusa-plugins)** and our **[12 Best MedusaJS v2 Plugins guide](https://hollowpoint.io/blog/best-medusajs-v2-plugins)**.

| Plugin | Version | Capability | Install |
|---|---:|---|---|
| [Analytics & Reports](https://github.com/hollowpoint-io/medusa-plugin-analytics) | `0.3.0` | First-party events, funnel, SKU margin & 15×11 merchant reports | `npm i @hollowpoint/medusa-plugin-analytics` |
| [Staff Permissions (RBAC)](https://github.com/hollowpoint-io/medusa-plugin-staff-permissions) | `0.2.0` | Server-enforced View/Manage Admin roles, audit log & CI route checker | `npm i @hollowpoint/medusa-plugin-staff-permissions` |
| [URL Redirects & 404s](https://github.com/hollowpoint-io/medusa-plugin-redirects) | `0.2.0` | Bulk 301/302 CSV import, chain/loop stats, 404 triage & edge feed | `npm i @hollowpoint/medusa-plugin-redirects` |
| [Navigation Menus](https://github.com/hollowpoint-io/medusa-plugin-navigation) | `0.4.0` | Header/Footer/Legal drag-and-drop trees, draft/publish, history & badges | `npm i @hollowpoint/medusa-plugin-navigation` |
| [Media Library](https://github.com/hollowpoint-io/medusa-plugin-media-library) | `0.2.0` | Browsable asset index with alt text & registry-only safe deletes | `npm i @hollowpoint/medusa-plugin-media-library` |
| [Product Families](https://github.com/hollowpoint-io/medusa-plugin-product-families) | `0.2.0` | Shopify Combined Listings parity — sibling products & swatch API | `npm i @hollowpoint/medusa-plugin-product-families` |
| [Automatic Collections](https://github.com/hollowpoint-io/medusa-plugin-automatic-collections) | `0.2.0` | Smart category rules with preview-hash apply & 15-min reconcile | `npm i @hollowpoint/medusa-plugin-automatic-collections` |
| [Product Relations](https://github.com/hollowpoint-io/medusa-plugin-relations) | `0.2.0` | Related, cross-sell, complementary & discontinued-successor feeds | `npm i @hollowpoint/medusa-plugin-relations` |
| [Product Reviews](https://github.com/hollowpoint-io/medusa-plugin-product-reviews) | `0.1.0` | Native moderated reviews, batch rating aggregates & history import | `npm i @hollowpoint/medusa-plugin-product-reviews` |
| [GDPR Export & Erasure](https://github.com/hollowpoint-io/medusa-plugin-gdpr) | `0.2.0` | Art. 15 SAR exports & Art. 17 preview/apply pseudonymisation | `npm i @hollowpoint/medusa-plugin-gdpr` |
| [Klaviyo Sync](https://github.com/hollowpoint-io/medusa-plugin-klaviyo) | `0.2.0` | Consent-first checkout/order events, honeypot subscribe & rate limit | `npm i @hollowpoint/medusa-plugin-klaviyo` |

> **Install from npm (`@hollowpoint/*`), not raw GitHub URLs** — Medusa loads the compiled `.medusa/server` payload shipped in the npm tarball. When using Admin UI plugins with npm 10+, add `admin.vite.resolve.dedupe` for `["react", "react-dom", "react-router", "react-router-dom", "@tanstack/react-query", "@tanstack/query-core"]` in `medusa-config.ts`.

## Open-Source AI Workspace

- **[RunbookOS](https://github.com/hollowpoint-io/runbookos)** — open-source AI agent workspace for Claude Code and Codex.

## Work With Us

- Website: [hollowpoint.io](https://hollowpoint.io)
- MedusaJS Development & Migrations: [hollowpoint.io/medusa-development](https://hollowpoint.io/medusa-development)
- Official Medusa Expert Profile: [medusajs.com/experts/hollowpoint-io](https://medusajs.com/experts/hollowpoint-io)
- Contact: `hi@hollowpoint.io`
