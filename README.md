# Tax Toolkit UK: Handover Document

> **For Claude Code sessions:** read this document fully before touching any file. All conventions, decisions and pending tasks are recorded here. Do not deviate from established patterns without updating this file, and add a dated entry to the change log (section 11) for every change you make.

---

## 1. Project overview

Tax Toolkit UK is a free UK tax calculator site. 14 tools across 4 categories, each on its own page with editorial content, monetised through Google AdSense. Second site in the portfolio.

Categories: Income Tax & Self Assessment (5), Business & Freelance (4), Salary Sacrifice & Benefits (3), Property & Capital (2).

**Tech stack:** self-contained static HTML files. No framework, no build step. Shared styles in `styles.css`, shared tax logic and UI behaviour in `utils.js`.

**Repository:** `https://github.com/jwfalc-coder/tax-toolkit-uk` (public)

**Live URL:** https://taxtoolkit.uk

---

## 2. Current status (17 December 2026)

- 20 HTML files: 14 tool pages, homepage, about, privacy, contact, 404 and `_template.html`. 18 URLs in `sitemap.xml`.
- Hosting: Cloudflare Pages, project `tax-toolkit-uk`, linked to this repo. Every push to `main` deploys to live automatically. Domain registered at Fasthosts (renews 17 April 2027).
- URLs are extensionless everywhere (see section 6).
- Tax year text is 2026/27 throughout; homepage says "Updated for 2026/27".
- Google Analytics 4 (G-NDJM8GSFTM), loaded only after the visitor accepts the site's own cookie banner (localStorage key `tt-cookie`). The privacy page has a "Change my cookie choice" button.
- AdSense script (ca-pub-5601434022793924) on every page. No manual ad units; ads rely on Auto ads.
- `ads.txt` live and correct: `google.com, pub-5601434022793924, DIRECT, f08c47fec0942fa0`
- Formspree contact form live (mjgjwgwg), with named fields, an optional reply email and a honeypot. `hello@taxtoolkit.uk` is shown as a fallback address.
- `robots.txt` allows all, disallows `/404` and lists the sitemap.
- `_redirects` sends `/_template` and `/README.md` to `/` with 301s.
- Favicon in place (section 10).

### AdSense
- Application submitted April 2026. The account showed "wasn't approved" from 22 April 2026 with no reason given.
- All four sites were fixed on 17 December 2026 (see the change log) and the account is being resubmitted for review from 17 December 2026. Record the outcome here when it arrives.
- Google's consent message (AdSense Privacy & messaging) must be switched on for UK visitors before personalised ads are served. The custom banner gates GA only.

### Analytics note
GA4 shows very little data because it loads only after Accept, and the site had 4 search clicks in three months. This is expected, not a tag fault.

### Search Console
- Property: taxtoolkit.uk. Sitemap: https://taxtoolkit.uk/sitemap.xml
- After the 17 December 2026 URL fix, resubmit the sitemap and press "Validate fix" on the "Page with redirect" report.

---

## 3. Design system (do not modify without good reason)

Light editorial look: warm off-white and forest green. Deliberately different from the other sites.

```css
--bg-base:        #f5f4f0   /* warm off-white */
--bg-surface:     #ffffff
--accent:         #1e5c3a   /* forest green */
--accent-hover:   #174d30
--text-primary:   #1a2332
--text-secondary: #2e3d4f
--text-muted:     #64748b
```

Light only, no dark mode (intentional).

**Typography:** DM Serif Display (headings), Inter (body), JetBrains Mono (numbers). Loaded through non-blocking `media="print"` link tags with preconnect; no `@import` in styles.css.

**Prohibited:** gradient text, gradient logos, emoji icons, em dashes (including " -- " used as a dash).

---

## 4. SEO status

- Canonical tags, `og:url` and JSON-LD URLs on every page, extensionless. The 404 page has no canonical.
- OG tags and trimmed meta descriptions on all pages.
- FAQPage, BreadcrumbList and WebApplication schema on all 14 tool pages. WebSite schema on the homepage with its `url` filled in (no SearchAction, as the site has no search).
- `sitemap.xml`: 18 extensionless URLs, lastmod 2026-12-17. `llms.txt` up to date.

---

## 5. Tax year rates (2026/27)

Shared figures live in `utils.js`: `TAX_YEAR`, `TAX_BANDS_ENGLAND`, `TAX_BANDS_SCOTLAND`, personal allowance and taper, NI thresholds (primary £12,570, UEL £50,270, secondary £5,000), dividend allowance and rates, CGT exempt amount. Page-specific figures (student loan plans, marriage allowance, IHT, VAT, pension allowances) sit in each page's inline script, editorial text and FAQ schema.

Key 2026/27 figures:
- Personal allowance £12,570, tapered above £100,000. Bands are applied to taxable income.
- Scottish bands: starter to £16,537, basic to £29,526, intermediate to £43,662.
- Dividend allowance £500; rates 10.75%, 35.75%, 39.35%.
- Employer NI 15% above £5,000. LEL £6,708. NLW £12.71.
- CGT 18% and 24%, £3,000 exempt amount. BADR 18%.
- Student loans: Plan 1 £26,900, Plan 2 £29,385, Plan 4 £33,795, Plan 5 £25,000.
- Marriage allowance transfer £1,260.
- IHT nil-rate band £325,000 and residence band £175,000, frozen to April 2031. APR/BPR 100% relief on the first £2.5m, 50% above.
- VAT registration £90,000, deregistration £88,000.
- Pension annual allowance £60,000, taper from £260,000 adjusted income.
- EV benefit in kind 4%. SSP £123.25 a week from day one.

---

## 6. URLs and deployment

Cloudflare Pages serves every page without `.html` and redirects `/page.html` to `/page`. Every link, canonical, `og:url`, schema URL, sitemap entry and `llms.txt` entry uses the extensionless, root-relative address (`/cgt-calculator`, homepage `/`). Files on disk keep `.html`. CSS and JS use root-relative paths so the 404 page works on nested paths.

`_template.html` is the starting point for new pages; copy it, then set the canonical, links and schema. It is redirected away from public view. Do not add a `/* /404.html 404` catch-all; Cloudflare serves `404.html` on its own.

Cloudflare Pages build command `exit 0`, output directory root `/`.

```
Branch -> commit -> pull request -> Josh reviews and merges -> Cloudflare deploys main
```

Never push straight to `main`.

---

## 7. How to update

### Each April (new tax year)
Update `utils.js` first, then each page's inline figures, editorial text and FAQ schema:
- Income tax bands (England and Scotland), personal allowance, NI thresholds and rates
- Dividend allowance and rates; CGT exempt amount and rates; BADR
- Corporation tax rates and marginal relief
- Student loan plan thresholds
- VAT registration and deregistration thresholds
- Pension annual allowance and taper
- Employment Allowance, LEL, NLW, SSP
- Marriage Allowance transfer (and add the new year to its backdating table)
- IHT bands and reliefs
- `TAX_YEAR`, all year labels, homepage "Updated for" text and stat, tax year dates, "Last updated" lines, footer year

Grep for last year's numbers as well as the year label; old figures often sit beside a new year string.

### Checks before every commit
```bash
grep -rn $'\u2014' --include='*.html' --include='*.js' --include='*.css' --include='*.md' --include='*.txt' .   # no em dashes
grep -rn ' -- ' --include='*.html' .                  # no double hyphen dashes in copy
grep -rn 'href="[^"#]*\.html' --include='*.html' .    # no .html links
node --check utils.js                                 # shared JS parses
```
Also check no "lorem ipsum", "TODO" or "YOURDOMAIN", and test changed calculators in a browser at desktop and 375px width.

---

## 8. Rate sources

| Data | Source |
|------|--------|
| Employer rates and thresholds | https://www.gov.uk/guidance/rates-and-thresholds-for-employers-2026-to-2027 |
| Budget rates and allowances | https://www.gov.uk/government/publications/budget-2025-overview-of-tax-legislation-and-rates-ootlar/annex-a-rates-and-allowances |
| Income tax | https://www.gov.uk/income-tax-rates |
| Dividends | https://www.gov.uk/tax-on-dividends |
| Scottish income tax | https://www.gov.scot/publications/scottish-income-tax-rates-and-bands/pages/2026-to-2027/ |
| APR/BPR £2.5m | https://www.gov.uk/government/news/inheritance-tax-reliefs-threshold-to-rise-to-25m-for-farmers-and-businesses |
| Student loans | https://www.gov.uk/repaying-your-student-loan |
| CGT | https://www.gov.uk/capital-gains-tax/rates |
| VAT registration | https://www.gov.uk/vat-registration/when-to-register |

---

## 9. File writing conventions

Use Python `open()`/`write()` for HTML edits, not shell heredocs.

---

## 10. Favicon

Forest green (#1e5c3a) rounded square with white "TT": `favicon.svg`, `favicon.ico` (16, 32 and 48px) and `favicon.png` (180px, also the Apple touch icon). Linked from every page and `_template.html`; keep the links when adding pages.

---

## 11. Change log

### 17 December 2026: about page description and cookie banner (PR #5)
Why: a policy check found the About page meta description (and its `og:description` and schema) still said "no ads, no data collected", although AdSense runs on every page.
- About page description now reads "Free UK tax calculators built on HMRC's official 2026/27 rates. No sign-up, and the figures you enter never leave your browser."
- Cookie banner wording: it said cookies were only for Google Analytics, although AdSense is on every page. It now says Accept covers Google Analytics, that ads come from Google AdSense and use advertising cookies, and that personalised ads are only shown if the visitor agrees to them (Google will not serve them to UK visitors without consent; its consent message still needs switching on in AdSense Privacy & messaging). All pages and the template.
- About page: new "Who runs this site" section saying the site is run by an independent UK publisher (Josh's chosen wording). The About page's privacy paragraph now also mentions AdSense cookies.
- Checked locally at 1280px and 375px.

### 17 December 2026: favicon and phone layout (PR #3)
Why: the visual check found no favicon (`/favicon.ico` returned 404, so tabs showed a blank globe) and a cramped dividend rates table on phones.
- Added the "TT" favicon set (section 10) to all pages and the template.
- Dividend tax calculator: the rates table's middle column is plain text with shorter wording ("Up to £50,270"), so it no longer wraps into three cramped lines at 375px. Figures unchanged.
- Checked locally at 1280px and 375px: icon returns 200, no sideways scroll.

### 17 December 2026: AdSense readiness (PR #1 with review fix from PR #2)
Why: the AdSense application had sat at "not approved" since April with no reason given. An inventory found URL faults, stale 2025 text, wrong calculator figures and a broken contact form.

**URLs and indexing**
- Sitemap, canonicals, `og:url`, JSON-LD and internal links now use extensionless URLs, so Search Console should stop reporting 18 pages as "Page with redirect". lastmod 2026-12-17.
- `robots.txt`: the Sitemap line was commented out; now active.
- `_redirects`: removed the Netlify 404 rule (Cloudflare does not support it). Added 301s from `/_template` (a placeholder "TOOL NAME" page carrying the AdSense script) and `/README.md` (these notes), both previously public.
- 404 page: canonical removed, root-relative asset paths. Homepage WebSite schema: `url` filled in and the SearchAction removed.

**Calculator errors fixed** (sources in section 8)
- Dividend tax used the 2025/26 rates (8.75% and 33.75%) while the text said 10.75% and 35.75%, ignored unused personal allowance and fixed the higher band width. Now one shared function with correct rates.
- Income tax over £100,000: the bands moved with the tapered allowance, understating tax by up to £2,514. Bands now apply to taxable income as HMRC defines them.
- Scottish bands were 2024/25 figures; now 2026/27.
- Student loan Plan 4 threshold was £31,395; now £33,795, with the monthly table corrected.
- Marriage allowance transfer £1,260 (was £1,257); backdating table includes 2025/26.
- Salary vs dividends third scenario uses the £5,000 secondary threshold (was £9,100).
- Employer Cost page SSP: £123.25 a week from day one (said £116.75).

**Text corrections:** LEL £6,708, NLW £12.71, EV benefit in kind 4%, BADR 18% (said 14%), IHT nil-rate band freeze to April 2031, APR/BPR £2.5m allowance with 50% relief above, tax year dates 6 April 2026 to 5 April 2027.

**Checked and unchanged:** personal allowance and UK bands, employee, employer and Class 4 NI, Employment Allowance, apprenticeship levy, auto-enrolment thresholds, CGT rates and exemption, IHT bands, VAT thresholds, pension allowances, corporation tax and marginal relief.

**Content and pages**
- Homepage "Updated April 2025" now "Updated for 2026/27", stat "25/26" now "26/27", five "MVP" badges removed, template footer 2026.
- Contact form fields had no `name` attributes, so Formspree received empty submissions. Fields now named, optional reply email and honeypot added, errors shown inline instead of `alert()`.
- Privacy policy claimed no tracking or advertising cookies and no email collection. Rewritten to cover GA4 (after consent), AdSense and Formspree, with a "Change my cookie choice" button. About page matches.
- Cookie banner and contact focus ring now use the forest green accent instead of indigo.
- No page scrolls sideways at 390px; rates tables on the student loan and salary sacrifice pages scroll inside their box.

**Testing:** all 18 pages in headless Chromium at phone size with no JS errors or sideways scroll; dividend, £110,000 income and marriage allowance examples matched hand calculations. Live check after merge: every sitemap URL returns 200 with no `.html` addresses.

### 17 December 2026: README brought up to date
This document rewritten to match the live site (design tokens and fonts corrected to forest green and DM Serif Display), with this change log and the "How to update" section.

### April 2026: launch
14 tools live on Cloudflare Pages, GA4 behind a cookie banner, AdSense script and ads.txt added, SEO schema, rates updated for 2026/27.

---

## 12. Still open

- **Josh:** resubmit the sitemap in Search Console and run "Validate fix" on "Page with redirect".
- **Josh:** record the AdSense review outcome; switch on Google's UK consent message in AdSense Privacy & messaging.
- **Josh:** confirm `hello@taxtoolkit.uk` receives mail. Domains are at Fasthosts with no hosting, so a forwarder may not exist.
- Search Console reported 1 not-found URL between April and October. Not yet identified.
- Optional: move GA to Google Consent Mode v2 (as ClearCost does) so declined visits still send cookieless pings.
- Fasthosts account: the payment card has expired, and the domain renews 17 April 2027. Josh is aware.
