# fujiwatch

A small price watcher for Fujifilm X-mount cameras and lenses in Vietnamese camera shops.

It runs once a day on GitHub Actions. Each run checks a list of shop pages, records prices, and sends an alert (Telegram, WhatsApp and/or email) when:

- a watched product drops in price, reaches a target price, gets its first price (a pre-order or "Liên hệ" listing) or comes back in stock (**new gear**), or
- a new matching listing appears on a shop's used or category page (**used gear**), or
- a watched product is in an upcoming flash sale (bncamera).

A static price-history site, built with Svelte and published on GitHub Pages, shows a chart per product over time.

**Documentation**

- [Usage](docs/usage.md): configuration files, CLI, notifications, GitHub Actions, local development, and step-by-step guides for adding a product, a page or a shop.
- [Architecture](docs/architecture.md): pipeline, repository layout, adapters, matching, state and events, the history site.
- [Shop notes](docs/shops.md): how each shop is read, and its quirks.

---

## Quick start

```bash
go test ./...
go run ./cmd/fujiwatch run --dry-run --no-notify --only vjshop   # fetch and diff one shop, write nothing
go run ./cmd/fujiwatch match "Máy ảnh Fujifilm X-T5 | Chính hãng" # which product does a title match?
```

The real run happens on GitHub Actions; see [Usage: GitHub Actions](docs/usage.md#github-actions).

---

## Goals and scope

**Watched products** (`config/watchlist.yaml`)

| ID | Product | Notes |
|---|---|---|
| `x-t3` | Fujifilm X-T3 body | new + used; must not match any X-T30 |
| `x-t4` | Fujifilm X-T4 body | new + used |
| `x-t5` | Fujifilm X-T5 body | new + used; must not match X-T50 |
| `x-t50` | Fujifilm X-T50 body | new + used |
| `x-t30-ii` | Fujifilm X-T30 II body | new + used; kept apart from X-T30 and X-T30 III |
| `x-t30-iii` | Fujifilm X-T30 III body | new + used; kept apart from X-T30 and X-T30 II |
| `x-t6` | Fujifilm X-T6 body | new + used; launched 2026-12-03 |
| `x-e5` | Fujifilm X-E5 body | new + used |
| `xf10-24-i` | XF10-24mm F4 R OIS (Mark I) | tracked separately from Mark II (different prices) |
| `xf10-24-ii` | XF10-24mm F4 R OIS WR (Mark II) | Mark II is the WR version |
| `xf16-55` | XF16-55mm F2.8 R LM WR (Mark I) | tracked separately from the WR II |
| `xf16-55-ii` | XF16-55mm F2.8 R LM WR II | the 2025 model |
| `xf18-55` | XF18-55mm F2.8-4 R LM OIS | reject Canon / Nikon / Sony 18-55 kit zooms |
| `xf55-200` | XF55-200mm F3.5-4.8 R LM OIS | reject Canon / Nikon / Sony 55-200 zooms |
| `xf70-300` | XF70-300mm F4-5.6 R LM OIS WR | reject other brands' 70-300 zooms (Tamron, Sigma, Canon, Nikon, Sony) |
| `xc50-230-i` | XC50-230mm F4.5-6.7 OIS (Mark I) | tracked separately from Mark II |
| `xc50-230-ii` | XC50-230mm F4.5-6.7 OIS II | a title without "II" counts as Mark I |
| `tamron-16-50` | Tamron 16-50mm F2.8 Di III VXD | **X-mount only**; reject Sony E / Nikon Z / Canon RF variants |
| `tamron-17-70` | Tamron 17-70mm F2.8 Di III-A VC RXD | **X-mount only**; reject Sony E / Nikon Z / Canon RF versions and kits |
| `sigma-10-18` | Sigma 10-18mm F2.8 DC DN Contemporary | X-mount; dual-mount listings ("for Fujifilm/Sony") count |
| `sigma-18-50` | Sigma 18-50mm F2.8 DC DN Contemporary | X-mount; dual-mount listings count |

Body products never match kits (a title with "kit", a focal length, "+ lens" or "+ XF…"), and lens products never match a title that names a camera body, so kit prices stay out of both histories. Adding a product only requires editing `config/watchlist.yaml` (see [Usage: adding a product](docs/usage.md#adding-a-product)).

**Shops** (`config/sources.yaml`)

| Shop | Site | Platform | How it is read |
|---|---|---|---|
| xspace | fujifilm-xspace.vn | Haravan | `/products/<handle>.js` JSON |
| vjshop | vjshop.vn | Next.js | `__NEXT_DATA__` (listings, every page), `api.vjshop.vn` (products) |
| kyma | kyma.vn | Custom (ASP.NET) | CSS selectors on category pages (every page), JSON-LD on product pages |
| zshop | zshop.vn | CS-Cart | CSS selectors (category and product pages, every page) |
| mayanhhoangto | mayanhhoangto.com | WooCommerce | Store API (every page) |
| bncamera | bncamera.com | WooCommerce | Store API (every page) |
| mayanh24h | mayanh24h.com | Custom (AngularJS front, server-rendered lists) | CSS selectors; page 1 of used listings, product pages for new gear (robots.txt) |
| x-camera | x-camera.vn | WooCommerce | Store API (every page) |
| giangduydat | giangduydat.vn | Custom | CSS selectors; product pages list each unit as a schema.org Offer, categories for discovery only |

**Out of scope:** Shopee, Lazada, Tiki, Chợ Tốt (scam risk), Facebook Marketplace and groups.

---

## Milestones

All done; each was committed with spec tests that pass (`go test ./...`).

1. ✅ **Skeleton:** config loading, fetch client, VND price parser, normaliser and matcher with table-driven tests (X-T3 vs X-T30, X-T5 vs X-T50, XF10-24 Mark I vs Mark II, Tamron X vs E-mount).
2. ✅ **First two shops:** fujifilm-xspace (product mode) and vjshop (listing mode, used section), with golden tests from snapshots.
3. ✅ **State, history and diff:** events, `--dry-run` output.
4. ✅ **Notifications:** email digest, then CallMeBot WhatsApp, then Telegram.
5. ✅ **GitHub Actions:** schedule, data commit, secrets.
6. ✅ **Remaining shops:** kyma, then the WooCommerce shops (Store API), then zshop, mayanh24h, giangduydat.
7. ✅ **History site:** Svelte page on GitHub Pages.
8. ✅ **Nice-to-haves:** a per-product target price ("alert below X VND"), a weekly summary.

## Open items

Still to do:

- **Broken sources:** make the daily run fail when a source has been broken for several runs in a row. Now it only shows in the log and the email, and the run stays green (kyma's categories were broken from 2026-12-06 until the adapter was fixed on 2026-12-16).
- **Late runs:** GitHub started the daily run 4 to 23 hours late in December 2026. It was moved from 06:17 to 02:17 on 2026-12-16; if it is still too late by the end of the year, use an external trigger.
- **Target prices:** set `target_vnd` and `target_used_vnd` per product.
- **vjshop, Tamron 16-50mm (X):** add the product page once vjshop lists it.
- **vjshop, XF18-55 (product 4898):** recheck the price. It is out of stock; its listing shows 8.890.000₫, but the product API has only `default: 0`, so the listing price may be stale.

## Decisions

Settled, and how it works now:

- **Repository:** public, so GitHub Pages works on the free plan.
- **Kits:** body products exclude kits ("X-T5 + Lens XF 16-50mm"), so kit prices don't mix into the body's history (`kit_excludes` in `config/watchlist.yaml`).
- **Price drops:** alert on a drop of at least 10% or 2.000.000₫ (`min_drop_pct: 10`, `min_drop_vnd: 2000000`), measured from the last alerted price, so small drops add up. Every price is still recorded in the history.
- **First price:** an offer listed without a price gets an instant `price_published` alert when a price first appears.
- **Flash sales (bncamera):** a watched product in a flash-sale slot in the next 3 days is a `flash_sale` alert, by email and instant alert. The 2-hour price is not recorded as a regular price.
- **Multi-page listings:** every page is read (vjshop, WooCommerce, kyma, zshop, giangduydat), except at mayanh24h, where robots.txt allows page 1 only.

## License

BSD 3-Clause; see [LICENSE](LICENSE).
