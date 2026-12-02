# Live Google Search Console & Google Business Profile Report (2026-12-02 10:00 AM IST)

> Extracted live from `search.google.com/search-console` and `business.google.com` (`teamdigitalerp@gmail.com`).

## 1. Google Search Console (`digitalerp.shop` — Last 3 Months)
- **Total Clicks:** `1.22K` | **Total Impressions:** `2.35K`
- **Average CTR:** `52%` | **Average Position:** `6.5`
- **Last 24 Hours:** `3` clicks | `5` impressions | `60%` CTR | `1.6` avg position

### Top 5 Queries
| Query | Clicks | Impressions |
| :--- | :---: | :---: |
| `myzini` | 712 | 877 |
| `my zini` | 480 | 589 |
| `zini` | 1 | 78 |
| `play zini login` | 0 | 297 |
| `play zini app` | 0 | 113 |

### Page Indexing Bottleneck (Last Update: `11/23/26`)
- **Indexed:** `2` pages
- **Not Indexed:** `13` pages:
  - Duplicate without user-selected canonical: `5`
  - Page with redirect (`digitalerp.shop` → `307` → `www.digitalerp.shop`): `3`
  - Alternate page with proper canonical tag: `2`
  - Server error (`5xx`): `1`
  - Not found (`404`): `1`
  - Crawled - currently not indexed: `1`

**Immediate Action Items:**
1. Fix the `307` redirect from `digitalerp.shop` to `www.digitalerp.shop` in Cloudflare/DNS so `https://digitalerp.shop/` returns `200 OK` directly (matching `CNAME`, `sitemap.xml`, and canonicals).
2. Resubmit `https://digitalerp.shop/sitemap.xml` in GSC so all 43+ pages, blogs, and `/tools/` get indexed!

---

## 2. Google Business Profile (`my zini` — Verified)
- **Profile Views (Jul–Dec 2026):** `312` (Search Mobile 37%, Maps Mobile 23%, Search Desktop 23%, Maps Desktop 18%)
- **Total Interactions:** `228` | **Website Clicks:** `1` | **Calls:** `0`
- **Rating:** `5.0 ★` (`2` reviews)
  - `MD FAIZAN Raja` (5★, 14 weeks ago): *"Most trusted erp software provider"* — **Unreplied**
  - `Md Jasir` (5★, 46 weeks ago): *"Best school management software"* — Replied
- **Pending Actions:**
  - Reply to `MD FAIZAN Raja`'s 5★ review.
  - Complete remaining Business Profile fields ("Complete info") & publish weekly GBP updates using `reports/gbp_seo_optimization.md`.
