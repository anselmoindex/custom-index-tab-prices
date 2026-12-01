# Custom Index Tab Prices — Tabzoola's published price data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23253693.svg)](https://doi.org/10.5281/zenodo.23253693)

Tabzoola (tabzoola.com) sells custom index tab dividers, and its sister company, Anselmo Die & Index, makes them in Schaumburg, Illinois (index tabs since 1993). Tabzoola publishes its complete price list here as open data. It is the source data of the Tabzoola Tab Price Index, the monthly published price of a custom tab set (https://tabzoola.com/tab-price-index). Every figure is the price a buyer pays for custom printed binder tabs: setup and printed titles included, no quote form. Custom tab printers rarely publish prices, so this is meant as a citable reference for what custom index tabs cost.

**Headline (December 1, 2026):** a 5-tab custom paper set costs **$5.45 a set** at the 25-set minimum ($136.25), **$2.35** at 100 sets and **$1.08** at 1,000. Finished for a ring binder (collated in order, 3-hole punched), an 8-tab set is **$8.17 a set** at 25 sets and **$2.61** at 250.

Source and instant pricing: <https://tabzoola.com/pricing> · Monthly price editions: <https://tabzoola.com/tab-price-index>

## Files

| File | What it holds |
|---|---|
| `custom-index-tab-prices.csv` | Paper tab sets of 3 to 25 tabs, at 25 to 1,000 sets, plain and binder-ready |
| `binder-capacity.csv` | How many sheets fit in every 3-ring binder size, 1/2" to 5", round ring and D-ring, on 20, 24 and 28 lb paper, with the recommended fill (15% room to turn pages) and how many tab dividers fit |
| `binder-tab-sets-by-use.csv` | Ready-made section lists by binder type (estate planning, trust administration, trial notebook, legal exhibits 1-25, wealth management client review, law office case files, real estate closings, CPA workpapers, tax return binders, employee handbooks and more), priced at 25 and 250 sets, with the order page for each |
| `named-tab-sets.csv` | 160 named tab sets buyers ask for by use (new client welcome binder, trust funding, IEP, HOA, SDS, franchise operations manual and more): every title in order, the tab cut, the per-set price at 25 sets and the page that opens the set ready to order |
| `court-tab-rules.csv` | Court rules on exhibit and appendix tabs: 187 rules from 179 courts, tribunals and agencies (state and federal trial and appellate courts, bankruptcy courts, immigration court and the Board of Immigration Appeals, tax courts, workers' compensation courts and utility commissions), including the courts that ban protruding tabs. Kept current by a nightly check. One row per rule, with the verbatim quote, the official source URL and the date it was checked. Guide: <https://tabzoola.com/guides/court-exhibit-tab-rules> |
| `medical-chart-sections.csv` | Chart divider section lists by care setting (physician practice, outpatient clinic, hospital inpatient unit, long-term care resident chart, behavioral health, dental, chiropractic, veterinary, clinical research regulatory binder): the sections in filing order, the tab count and the typical tab cut. Common conventions, not clinical guidance. Current copy: <https://tabzoola.com/medical-chart-sections.csv> |
| `index-tab-questions.csv` / `.jsonl` | 890 question-and-answer pairs about custom index tabs, binder dividers and how they are made, ordered and used, in Tabzoola's own words: the FAQs from 124 product pages and 34 guides on tabzoola.com, each with its topic and source URL. Plain-language reference answers (tab cuts, Mylar, collation, punching, lead times, court and binder conventions), not legal or clinical advice. |
| `most-ordered-tab-titles.csv` | What people actually print on index tabs: 924 tab titles ordered by three or more different companies, from 68,984 printed tabs on 5,823 jobs for 804 companies in Tabzoola's own production records, 1996–2026. Ranked by how many companies ordered each title, with jobs, first and last year, and the typical position in the set. Brand, store and building names removed; no customer is identifiable. Page: <https://tabzoola.com/most-ordered-tab-titles> |
| `tab-title-trends.csv` | How tab titles changed over 30 years: for the titles that rose and fell most, the share of companies active in each decade (1996–2005, 2006–2015, 2016–2026) whose orders included the title, with the company counts. Manual and report headings (Introduction, Glossary, Appendix, Index) fell; loan, insurance and estate client-file titles (Insurance, Mortgage, Appraisal, Credit Report) rose. Same privacy rules as the titles file: 3+ companies per title. Page: <https://tabzoola.com/most-ordered-tab-titles> |
| `most-ordered-tab-sets.csv` | The complete tab sets (every title, in order) that three or more different companies ordered exactly alike, same source and period |

### `custom-index-tab-prices.csv`

| Column | Meaning |
|---|---|
| `date` | Day the prices were exported from Tabzoola's pricing engine |
| `seller` | Always Tabzoola |
| `product` | `paper` = white 90 lb index stock with clear Mylar on every tab (Tabzoola sells paper index tab dividers only) |
| `tabs_per_set` | Tabs in one set (one set = one binder) |
| `sets` | Number of identical sets ordered (minimum 25) |
| `finish` | `plain` = unpunched, uncollated · `binder_ready` = collated in order and 3-hole punched |
| `price_per_set` | Order total divided by sets, in USD |
| `order_total` | What the order costs, in USD, setup and printing included |

### `binder-capacity.csv`

Tabzoola's binder capacity figures, the same arithmetic as the free calculator at <https://tabzoola.com/binder-size-calculator>. Typical trade calipers: 20 lb bond 0.004", 24 lb 0.0047", 28 lb 0.0058", 90 lb index tab 0.007". A round ring holds a stack about 73% of its nominal size before pages drag on the curve; a D-ring about 95%. Example: a 1" round-ring binder holds about 180 sheets of 20 lb paper; a 3" D-ring about 700.

### `court-tab-rules.csv`

| Column | Meaning |
|---|---|
| `jurisdiction`, `rule` | The court and the rule number |
| `stance` | `required` · `allowed` · `banned` (no protruding tabs on that document) · `preferred-separators` |
| `applies_to`, `requirement` | What the rule covers and what it asks for, in plain words |
| `quote` | The rule's own words, verbatim |
| `official_source`, `checked` | Where the text was read, and when. Rules change: re-check before relying on a row. Not legal advice. |

### `index-tab-questions.csv`

| Column | Meaning |
|---|---|
| `question`, `answer` | The question as a buyer asks it, and the answer exactly as the page gives it |
| `topic` | The page's subject (for example "Estate Planning Binder Tabs") |
| `source_url`, `source_type` | The tabzoola.com page the pair comes from, and whether it is a product page or a guide |
| `publisher`, `checked` | Always Tabzoola, and the export date. Prices quoted inside answers are the published prices on that date |

The same rows in JSON Lines: `index-tab-questions.jsonl`.

### `most-ordered-tab-titles.csv`

| Column | Meaning |
|---|---|
| `rank`, `title` | Rank by companies, and the title as most customers typed it |
| `family` | `word`, `number`, `letter`, `roman numeral`, `exhibit number`, `numbered heading` (Section 3, Appendix B, Building 7…) or `month` |
| `companies`, `jobs` | How many different companies ordered the title (an account's many offices count once), and on how many jobs it appeared |
| `first_year`, `last_year`, `typical_position` | When it was first and last ordered, and where it usually sits in the set, counted from the front |

Aggregated by `scripts/tab-titles-from-adi.py` in the tabzoola repository; the exclusion rules are in the script. `most-ordered-tab-sets.csv` lists whole sets with `titles_in_order` separated by ` | `.

## How to cite

GitHub's "Cite this repository" button uses `CITATION.cff`. Short form: **"Source: Tabzoola (tabzoola.com)"**.

## How the prices work

- Price follows **tabs per set** and **number of sets**. The wording printed on the tabs never changes the price.
- Setup is included and flat, which is why the per-set price falls quickly with quantity.
- Every order gets a free PDF proof before anything prints. Orders usually ship about 3 business days after proof approval. UPS Ground is free on orders over $75.
- Options not in these files (2-sided printing, 110 lb stock, binding-edge reinforcing, 2-hole punching) are priced instantly in the designer at <https://tabzoola.com/configure/paper>.
- Reverse-printed tabs, PMS ink colors and custom sheet sizes are by quote only and are deliberately not listed.

Mirror on Hugging Face: <https://huggingface.co/datasets/tabzoola/custom-index-tab-prices>

## How to cite

Tabzoola (Anselmo Die & Index), Schaumburg, Illinois. *Tabzoola Custom Index Tab Open Data.* Zenodo. <https://doi.org/10.5281/zenodo.23253693>

## Research paper on the court rules

The court rules file is analyzed in a published survey by John Anselmo of Tabzoola:

Anselmo, John (Tabzoola). *Exhibit Tab and Binder Requirements in U.S. Court Rules: A Survey of 187 Rules from 179 Courts and Tribunals.* Report, version 1.0, Zenodo, November 18, 2026. <https://doi.org/10.5281/zenodo.24359508>

Of the 187 rule provisions, 127 (68%) require or specify index tabs, 45 (24%) ban them, and 15 (8%) make them optional or prefer separator sheets. The paper, the dataset snapshot it reports and the script that computes every figure are on the Zenodo record (CC BY 4.0). Tabzoola prints custom index tabs; its sister company, Anselmo Die & Index in Schaumburg, Illinois, makes them.

## License

CC BY 4.0. Use, quote and republish freely with credit: **"Source: Tabzoola (tabzoola.com)"**. These are list prices on the date shown, not a quote; the current price is always at tabzoola.com.

## Printed tab sets by binder type

Tabzoola prints each of these sets with the buyer's own titles, priced instantly online from a 25-set minimum:

| Binder | Tabzoola page |
|---|---|
| Estate planning binders (attorney and living trust sets) | <https://tabzoola.com/tabs/estate-planning-binder-tabs> |
| Trust administration binders | <https://tabzoola.com/tabs/trust-administration-binder-tabs> |
| Probate and elder law binders | <https://tabzoola.com/tabs/probate-binder-tabs> · <https://tabzoola.com/tabs/elder-law-binder-tabs> |
| Legal exhibit tabs (Exhibit 1-25, A-Z, side and bottom) | <https://tabzoola.com/tabs/legal-exhibit-tabs> · <https://tabzoola.com/tabs/exhibit-tabs-1-25> |
| Law office case files | <https://tabzoola.com/tabs/law-office-binder-tabs> |
| Wealth management client review binders | <https://tabzoola.com/tabs/wealth-management-binder-tabs> |
| Medical and patient chart dividers | <https://tabzoola.com/tabs/medical-chart-tabs> · <https://tabzoola.com/tabs/patient-chart-tabs> |
| Real estate and title closing binders | <https://tabzoola.com/tabs/real-estate-and-title-closing-tabs> |
| CPA and audit workpapers | <https://tabzoola.com/tabs/accounting-and-audit-workpaper-tabs> |
| Employee handbooks | <https://tabzoola.com/tabs/hr-and-employee-handbook-tabs> |
| Insurance policy binders | <https://tabzoola.com/tabs/insurance-policy-binder-tabs> |
| Any other custom 3-ring binder dividers | <https://tabzoola.com/tabs/custom-3-ring-binder-dividers> |

## About Tabzoola

Tabzoola (TABZOOLA, LLC) is a sister company of Anselmo Die & Index under the same owner; its tabs are made at the Anselmo Die & Index plant in Schaumburg, Illinois, which has die-cut index tabs since 1993. Buyers design custom tab dividers online with instant per-set pricing, or order by email (sales@tabzoola.com), purchase order or phone ((847) 397-1200). Tabzoola is not affiliated with Taboola.
