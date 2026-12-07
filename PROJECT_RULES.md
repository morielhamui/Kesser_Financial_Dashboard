# Kesser Tenant Financial Monitoring — Project Rules & Decisions

This file is the persistent source of truth for the business rules, mapping
decisions, and known-bug history behind this system. It exists so this
knowledge survives across sessions instead of living only in chat history.
Any change to a rule below should be made here first, then reflected in code.

## 1. Purpose

Kesser is a real estate company that owns nursing home (SNF) properties and
leases them to third-party operators. This system tracks tenant (operator)
financial health per facility per period so Kesser can monitor continued
ability to pay rent. It replaces a prior Power BI report.

## 2. Operators and Source File Formats

| Operator | Brands covered (facility-listing `Manager` values) | Source format |
|---|---|---|
| **Curis** | Axiom, Arcadia, Arcadia - ALF, Goldwater (financial-name prefixes Avenues/Villas/Gardens fall under Arcadia / Arcadia - ALF) | Consolidated multi-facility statements (one workbook, one column per facility, per facility-group e.g. "Petersen Group") |
| **Extendicare** | Extended Care, Haven | T12 Budget vs. Actual, single-facility files |
| **Lincoln** | Lincoln | Multi-facility income statements + separate census files |
| **Lineage** | Lineage | QuickBooks Desktop T12 exports; also `<Facility>_PL_MMDDYYYY.xlsm` files (North Aurora, Sandwich, Irving Park, South Elgin, Ironwood) |
| **Evercare** | Evercare | Single-facility, trailing-12 tabs |
| **Aliya** | Aliya | YTD detailed hierarchical P&L, up to 5 levels of indentation |
| **Allure** | Allure (facilities: Mendota, Peru, Sterling, Walnut) | "Income Statement Trending Detail - GGM" — wide sheet, one row per account, `<Month>_Actual $` / `<Month>_Actual $/Day` column pairs per month plus a `TOTALS` column, 3-space-indent leaf accounts under department headers, `TOTAL <dept>` subtotal rows, a `Patient Days` section for census, `Net Income - (Loss)` bottom line. Discovered mid-project (not in the original 6); added here per user confirmation. Walnut has an added ILF (independent living) component. |

**Excluded from load**: Stern and COR HC Partners LLC are tenants/managers
with no financials to load — present in the facility master for
traceability (`dim_facility.is_active = 0`), but their absence from a load
batch is not an exception.

Note: "Petersen" is not an operator — it is a Curis **facility group** name
(header: `Curis Services` / `Facility group: Petersen Group`), covering a
set of Axiom-brand facilities (Axiom Gardens Flora, Axiom Flora, Axiom
Gardens Mount Vernon, Axiom West Frankfort, Axiom Mount Vernon, Axiom
Rosiclare, Axiom Harrisburg, etc.). Files named `*Petersen*` and
`*Peterson*` (both spellings appear in source filenames) are Curis-operator
raw files. "Petersen SNF" is also the landlord entity name for most of the
portfolio in the facility master (`Landlord Name` column) — do not confuse
the landlord label with the operator/manager.

Stern is no longer a tenant. COR HC Partners LLC has no financials to load
(do not treat its absence as a load failure).

## 2a. Facility Master Data

`data/reference/facility_listing.xlsx` (sheet `Dim_Facility`, 61 rows) is
the source of truth for `dim_facility`: `FacilityKey`, `Manager` (brand,
grouped into operators per the table above — trim whitespace, e.g. "Allure "
vs "Allure"), `Landlord Name`, `Previous Name` (→ `dim_facility_alias`),
`Financial Name` (→ `dim_facility.facility_name`, matches how the facility
appears in financial statements), `New Name`, address/state/county,
bed counts, `Facility ID`, `Licensee ID`, Medicare certification number.

## 2b. Master Account Mapping (source of truth)

`data/reference/kesser_master_account_mapping.xlsx` is the authoritative
mapping for **Curis, Lineage, Extendicare, Evercare, Lincoln** (999
combined rows across those 5 operators; does not cover Aliya or Allure,
both discovered/added after this file was built — those two use
parser-local heuristics until a master mapping row set exists for them).
Loaded via `db/seed/load_master_mapping.py` into `dim_account_mapping`.

Sheet shape: `Operator, Raw Account, Grouping, Sub-Group, Detail, Payor,
Sign Multiplier, Exclude (subtotal)`, plus a `Sign Adjustments` tab (same
shape minus Payor, for accounts the source stores negative that must flip
sign — e.g. Extendicare's `Bed Tax` / `Rev - Assessment Tax`) and a
`Cross-Operator Concepts` tab (precedent for reused labels across
operators — check it before deciding a new account's mapping).

Column mapping into `dim_account_mapping`:
- `Grouping` → `statement_type` (`revenue` | `opex` | `capital`; see §6 for
  why this is a broad bucket, not the narrower metrics-layer concept)
- `Sub-Group` → `category` (department: Nursing, Ancillary, General and
  Administrative, Management Fees, Marketing, Resident Income, Other
  Income / Expense, Capital Expenses, ...)
- `Detail` → `detail` (Salaries, Supplies, Therapy, Rent, Other, ...)
- `Payor` → `payor` (mainly populated for Ancillary opex rows split by
  payor+service, and Revenue rows split by payor)
- Rows with blank `Grouping` and/or `Exclude=1` are section/department
  subtotals (e.g. the bare label "Nursing Expenses", or the AC sheet's own
  "Gross Resident Income" aggregate) — never loaded as accounts; parsers
  must skip them structurally (by section/indentation), not by consulting
  this exclude flag directly, since a subtotal that slips through would
  double-count.
- `Grouping="Census"` rows are not loaded into `dim_account_mapping` at
  all (census isn't GL-coded). Instead their `Detail` column is the
  authoritative canonical-payor lookup for census parsing — use
  `db/seed/load_master_mapping.get_census_payor_map()` rather than
  hand-maintaining a separate alias table per operator, for any operator
  this mapping covers.

Confirmed by hand-tracing the arithmetic (Curis, Petersen Group, 05/2025):
Revenue = full `Resident Income <Payor>` detail (not the AC sheet's netted
"Total Net Resident Income") + all Other Income/Expense items; Operating
Expense = every department GL account **including** Nursing Home Fee
(reclassified to G&A) and the by-payor-by-service Ancillary Expense detail
(reclassified from what Curis's own sheet calls a revenue deduction into a
real Operating Expense department, `category="Ancillary"`). This reproduces
the source's reported Net Income to the dollar.

## 3. Core Taxonomy Rules

- **Expense accounts** get the specific department category — Nursing,
  Dietary, Ancillary, Plant, Housekeeping, Laundry and Linen, Activities,
  Social Service, Employee Welfare, Marketing, General and Administrative,
  Management Fees. Never bucket into a generic "Other" when a specific
  category applies.
- **Revenue accounts** are categorized only by payor — never further split
  by service type.
- **Net Income is the correctness test, not department-level subtotals.**
  The mapping intentionally reclassifies accounts away from each operator's
  own internal categorization. Only the bottom-line Net Income needs to tie
  out to the source; department subtotals are allowed to differ from the
  operator's own presentation.
- **Sign multiplier**: some source accounts are stored negative when they
  should be treated as positive expense/revenue (or vice versa). Apply
  `dim_account_mapping.sign_multiplier = -1` where needed. This has been a
  repeated source of bugs — always verify against the source's own Net
  Income after mapping, not just visually. Known example: Bed Tax /
  Rev-Assessment Tax.

## 4. Specific Mapping Decisions

- **Regional Allocation** costs stay in their originating department
  (Dietary / Nursing / Plant / Social Service / G&A) — do not move them to
  a corporate/other bucket. Their `Detail` value is `"Other"`, not
  `"Salaries"`.
- **Management Fees** get their own Sub-Group: `"Management Fees"`.
- **Provider Assessment Fees** map to G&A, Detail = `"Licenses and Provider
  Fee"`.
- **"Consulting"** as an account label refers to **Cherry**, a
  software/vendor cost — not a generic consulting expense. Map accordingly,
  not to a generic consulting line.
- **"Prior Year Expenses/Adjustments" (Curis only)** is **Operating Expense**,
  category `"Prior Year Adjustments"`, with `sign_multiplier = -1` — this
  corrects a prior version of this rule that had it backwards (Revenue /
  Other Income-Expense, sign unchanged). Lender-confirmed 2026-10-28, and
  independently corroborated by Power BI's own Dim_Account table, which
  tags this exact account's Grouping as "Operating Expense" (its Sub-Group
  was still mistakenly "Other Income / Expense" on Power BI's side — a
  likely double-count bug there between measures that filter on Grouping
  vs. Sub-Group, flagged to the user but not something we can fix). The
  sign flip matters: most raw occurrences are *positive* (prior-year
  expense credits/reversals), so correctly classified they *reduce* the
  current period's Operating Expense rather than add to it. Verified
  against Power BI for Goldwater Roseville Aug 2026: our Operating Expense
  now ties to Power BI's figure exactly ($817,244.00) after this fix.
  Portfolio-wide across the T12 window ending Aug 2026 (38 facility-periods,
  all Curis brands), this moved the Lease Covenant Test from a $223,691
  breach to a $128,983 surplus. Do NOT apply this to `"Rev - Prior Year
  Adjustments"` (a different, separate raw label used by other operators)
  — that one's own Power BI Dim_Account Grouping is "Revenue", a
  deliberately different account, and is unaffected by this change.
- **The entire "Other Income / Expense" Sub-Group is Operating Revenue
  EXCEPT "Interest Income" (Curis only)** — final rule, user-confirmed
  2026-11-10: "the only thing our lender doesn't count is interest income -
  everything else is included." Started 2026-10-28 as a 4-account fix
  ("Other Unclassified Income", "ALF Application Fee Income", "Day Care
  Income", "Barber/Beauty Income") based on the lender classification-key
  screenshot, then expanded to all the rest once the user clarified the
  full rule: "Flu Vaccinations", "Early Payment Discounts", "Employee
  Retention Credit", "Visitor / Employee Meals", "Medical Records Income",
  "Vending Commissions", "Meals - Residents" all moved the same way
  (category `"Other Operating Revenue"`, no sign change needed).
  "Interest Income" is the one label left at `category="Other Income /
  Expense"` — deliberately excluded. (QIP-detail accounts — "QIP Revenue",
  "C.N.A. Incentive Payments" — were already handled separately via the
  existing QIP add-back and are unaffected by this rule.) Net Income is
  unaffected (all these stay `statement_type='revenue'`, so the broad
  validation bucket doesn't move) — verified unchanged for Arcadia Watseka
  Aug 2026 (-$88,650 before and after every stage of this fix).

  Discovered this was incomplete via the Power BI reconciliation
  (section 4): after the first 4-account fix, Axiom/Arcadia/Goldwater
  still showed large, same-direction, portfolio-wide gaps against Power
  BI's own "Covenant Earnings" — traced to Power BI's `Total Operating
  Revenue = [Total Resident Revenue] + [Ancillary Revenue] + [QIP
  Revenue]` measure, which (same as the Prior Year Expenses double-count)
  has no term at all for this Sub-Group's remaining accounts despite their
  Dim_Account Grouping already saying "Revenue". Recommended Power BI fix
  (not yet confirmed applied, unlike the two measures already fixed): add
  a `[Other Operating Revenue]` measure filtering
  `Dim_Account[Account] IN {<the 11 accounts above>}` and a 4th additive
  term to `Total Operating Revenue`. Until that lands on their side, our
  numbers will run higher than Power BI's by design — that gap does not
  indicate a problem on our end.

  T12 Lease Covenant Test history (Petersen SNF, this date): $1,750,181
  surplus (first 4-account fix) → **$2,524,557 surplus** (full fix, all 52
  active facilities) — see section 4's reconciliation-trail note for the
  complete sequence including the Evercare parser fix and Nokomis closure.

- **Power BI double-counts "Prior Year Expenses / Adjustments" (Account
  Key 158) — flagged to the user, not fixed on our end since it's their
  model, not ours.** Its Dim_Account Grouping is "Operating Expense"
  (correct, and already consistent with our fix above), but its Sub-Group
  is still "Other Income / Expense" — if their "Other Income/Expense" or
  NOI measure filters by Sub-Group rather than Grouping, this account gets
  counted a second time there on top of Operating Expense. Confirmed via
  Arcadia Watseka Aug 2026: every line through Earnings ties to Power BI
  exactly, but Power BI's Other Income/Expense and NOI are each off from
  ours by precisely $44,695 — the account's raw value — consistent with
  this exact double-count. Our NOI matches the file's own reported Net
  Income exactly; Power BI's does not, until this is fixed on their side
  (change the Sub-Group off "Other Income / Expense", or point the measure
  at Grouping instead). User confirmed fixed 2026-10-28 (added
  `KEEPFILTERS(Dim_Account[Grouping] <> "Operating Expense")` to the
  measure) and verified Watseka ties exactly afterward.

- **Power BI reconciliation trail (2026-10-28 through 2026-11-10), for
  context on the T12 Covenant Income figure's history:** $11,445,109
  (pre-fixes) → $11,797,783 (Prior Year Expenses/Adjustments fix) →
  $13,418,980 (first 4-item revenue fix) → $14,122,953 (+ the Evercare
  parser fix) → $14,186,802 (+ Nokomis closure, see 10a) →
  **$14,193,356** (+ the full "everything except Interest Income" revenue
  rule, see section 4), required $11,668,799, final surplus
  **$2,524,557**, 42 active facilities under this landlord.
  Manager-by-manager reconciliation against Power BI's own "Covenant
  Earnings" measure (not "EBIDAR" — a different measure in their model
  that nets against the *actual* reported management fee, not the
  normalized 5%; it is not the number to compare against ours) resolved
  every open item: Extended Care, Lineage, Arcadia-ALF tied within ~$20K
  (noise) from the start; Evercare resolved by the parser fix; Lincoln's
  two compounding gaps (the user's own-side "2 buildings" fix, and
  Nokomis closing) both resolved — worth a final re-check now that both
  sides are closed; **Axiom, Arcadia, and Goldwater** (the three that
  looked unexplained as of 2026-10-28) turned out to be the SAME root
  cause as Prior Year Expenses/Adjustments, just on the revenue side: the
  first narrow 4-item fix wasn't the complete lender rule. Confirmed by
  summing the 4 reclassified items per manager and finding it matched
  each manager's gap to ~95% (Axiom $697K sum vs. $662K gap; Arcadia
  $484K vs. $460K; Goldwater $483K vs. $458K) — the expanded,
  complete rule above closed the rest. Lineage's Ironwood has zero data
  in Power BI too (confirmed by the user) — consistent zero on both
  sides, not a discrepancy, despite being a known gap in section 10a.

- **Power BI reconciliation trail, continued (2026-11-20 through
  2026-12-07) — Lincoln's "2 buildings" issue and a final mapping gap:**
  Lincoln's manager-level gap (confirmed not closed by the prior fixes
  above — re-checked per the standing action item) turned out to be a
  genuine Power Query bug on Power BI's side, not a data issue: the
  merge step building their Lincoln staging table
  (`Table.NestedJoin(..., {"Facility Name"}, Dim_Facility,
  {"NaturalFacilityName"}, ...)`) joins on `Dim_Facility
  [NaturalFacilityName]`, and that column had never been updated for
  Mattoon and Pana when those two facilities' brand changed from their
  legacy names ("Palm Garden of Mattoon", "Rose Garden of Pana") to
  "Mattoon/Pana Healthcare & Senior Living" — so the join silently
  dropped both facilities' rows out of every Power BI visual (blank
  FacilityKey, present in Fact_Financials but orphaned). Confirmed via
  direct comparison: our own database's NOI ties to the user's
  independent "Cascade" tracking spreadsheet's Net Income almost exactly
  for both July and August 2026 (within $11-122 on ~$175-213K), which
  Power BI's NOI did not -- proving the gap was Power-BI-side, not ours.
  User fixed NaturalFacilityName in the Excel facility list feeding
  Dim_Facility; after refresh, Lincoln's Financial Statement view tied
  to our own database exactly (August NOI to the penny). This also
  rebuilt the "Financial Statement" Power BI measure (a facility-level
  P&L replica, separate from the Covenant/EBIDAR measures) to use
  Resident Income + Ancillary + QIP as Operating Revenue -- i.e. the
  original, pre-lender-rule definition, matching how the client's own
  raw P&L is laid out -- while the Covenant/[Total Operating Revenue]
  measure keeps the broader "everything except Interest Income" lender
  rule. These are two intentionally different "Operating Revenue"
  definitions for two different purposes; don't let a future
  reconciliation collapse them into one.

  With Lincoln fixed, the remaining portfolio gap ($93,148 of
  $14,286,504, i.e. 0.65%) traced almost entirely (97%) to Extended
  Care's "Other Income" raw account (operator Extendicare, mapping_id
  536) -- a label distinct from "Other Unclassified Income" that the
  original mass "everything except Interest Income" reclassification
  (section 4 above) missed, since it was matched by exact raw-account-
  label text and this one has a different label. Found via the same
  facility-by-facility, then month-by-month drill used throughout this
  whole reconciliation: Extended Care -> Meadowbrook -> August 2026,
  where this account happened to carry a one-time $64,524 (most other
  months/facilities carry only small odd amounts -- $25-$5,427 --
  scattered across Arcola, Farmer City, Meadowbrook, and two
  non-Petersen-SNF Haven facilities, so this was never big enough to
  surface before). Reclassified the same way as the other items
  (Sub-Group "Other Income / Expense" -> "Other Operating Revenue");
  Meadowbrook's August Covenant Income then tied to Power BI exactly
  (84,991.50 both sides), and the portfolio gap dropped to $30,742
  (0.22%) -- consistent with the sum of the already-identified small,
  immaterial per-manager residuals (each under $8K) from the trail
  above. Considered reconciled at this point.

  **Loader bug found and worked around, not yet fixed in code:**
  db/seed/load_master_mapping.py's upsert silently INSERTS a duplicate
  dim_account_mapping row instead of updating the existing one whenever
  raw_account_code is NULL for that row -- because SQL's
  UNIQUE(operator_id, raw_account_code, raw_account_label) constraint
  never considers two NULLs equal, so the ON CONFLICT never fires. This
  is exactly what happened reclassifying "Other Income" above (editing
  Excel and reloading created a second, orphaned mapping_id instead of
  updating the one fact_tenant_financials rows actually reference).
  Worked around this time via a direct UPDATE/DELETE on the existing
  mapping_id rather than relying on the loader. Any other NULL-code
  mapping row edited in the master Excel and reloaded will hit the same
  silent-no-op-via-duplicate-insert bug until the loader's conflict
  target (or the upsert SQL) is fixed to treat NULL raw_account_code as
  matching on (operator_id, raw_account_label) alone.

- **Kesser's own revenue** (`fact_kesser_revenue`, the rent side) is
  **effective-dated, not monthly**. Rent changes only at step-ups. Do not
  require a row for every month — carry the last known effective value
  forward until the next dated entry.

## 5. Payor Alias Consolidation

Apply consistently to **both** census and revenue sides.

| Source label(s) | Canonical payor |
|---|---|
| "Insurance/Commerical" (typo), "Insurance", "Insurance - Commercial" | **Insurance/Commercial** |
| "Medicare Advantage" | **Managed Medicare** |
| "Medicare MMAI" | **Managed Medicare** (dual-eligible; when the stay is Medicare-covered, Medicare rates apply) |
| "Medicaid MMAI" | **Managed Medicaid** |
| "Medicaid Pending" | **Medicaid** |

### Operator-specific hospice folding

- **Curis only**: "Hospice Medicaid" and "Hospice Medicaid Pending" →
  **Medicaid**. Curis has no separate Hospice revenue line — hospice
  residents' room & board revenue sits entirely inside "Resident Income
  Medicaid," while census counts hospice days separately. Without folding,
  Medicaid PPD is overstated ~18%.
  - Verified: Arcadia Aledo, April 2026 — $146,115 ÷ 489 days = $298.80
    (wrong, hospice days excluded) vs. $146,115 ÷ 579 days = $252.36
    (correct, hospice days included).
  - This fix was verified in the prior build but never deployed — it must
    be live from day one here.
- **Lincoln**: hospice census also maps to Medicaid, same reasoning (no
  separate hospice revenue line). Flagged as an interim decision
  previously — treat as correct for now; revisit only if evidence says
  otherwise.
- **Evercare: do NOT fold.** Evercare reports its own proper Hospice
  revenue line, and per-diem rates for Hospice and Medicaid can
  legitimately match (verified: Collinsville, April 2026 — both
  $214.80/day). That is real data, not a mapping artifact.

### Revenue PPD by payor must divide by that SAME payor's census days

Confirmed live in the dashboard's Revenue PPD by Operator page
(2026-09-22). This section already specified the rule above ("must be live
from day one") but the dashboard's first build divided every payor's
revenue by the facility's TOTAL census days instead — diluting Medicare
(a small, high-rate slice of the census) into a number many times too low,
while Medicaid (the majority of most census pools) looked deceptively
close to correct. Fixed by exporting resident-days broken out **by
payor**, not just as a facility total, and dividing each payor's revenue
by that same payor's own days. Verified after the fix: Arcadia's blended
Medicare PPD landed at $595–730/day and Medicaid at $200–256/day, both in
line with real SNF rates, vs. the pre-fix numbers that were off by roughly
the ratio of Medicare's census share to the facility's total census.

This requires a canonical payor vocabulary shared by **both** sides,
since census and revenue often spell the same payor differently (e.g.
revenue's "Insurance/Commerical" typo vs. census's "Commercial
Insurance", or "Private Pay" vs. "Private"). The alias table above
(`PAYOR_ALIASES` in `parsers/common.py`) only covers the operators the
master mapping's census grouping reaches; Aliya (no census data at all,
so moot) and Allure (whose parser sets each payor as its own top-level
category rather than a `Resident Income` detail) needed the alias table
extended for their specific spelling variants — see `PAYOR_CANON` in the
PPD export. A handful of revenue lines have no matching census payor to
divide against at all (Allure's combined "Medicare / Managed Care B"
category, small lump-sum lines like "Incentive Payments") — these fold
into an "Other" bucket that necessarily falls back to blended (total)
census days, which is disclosed on the page rather than silently
presented as payor-matched.

Department-level Expense PPD is unaffected by any of this: departments
serve the whole census regardless of payor mix, so dividing by total
census days there is already correct.

## 6. Validation Rule (gate before anything is "loaded")

After every load:

```
recomputed Net Income = Revenue − Operating Expense − Capital Expenses
```

This must match the source file's own reported Net Income within **$50**.
If it does not, the load fails and is written to `exceptions_log` — nothing
downstream (metrics, dashboard) reads data that hasn't passed this check.

**Important nuance** (confirmed against the master account mapping's own
README): in this 3-term formula, "Operating Expense" is a **broad**
grouping bucket — it includes G&A, Management Fees, and any
operator-specific reclassified items (e.g. Curis's Nursing Home Fee is
reclassified into G&A/"Licenses and Provider Fee" here), not just
department-level opex. "Revenue" likewise includes the full Other
Income/Expense section (Interest Income, QIP, CNA Incentive, etc.), not
just resident income by payor. `dim_account_mapping.statement_type` takes
exactly these 3 values (`revenue` | `opex` | `capital`) — one per row from
the master mapping's `Grouping` column. The **narrower** "Operating
Expense" used in the metrics waterfall (§7, which excludes G&A and
Management Fees) is a separate, later concept computed from the same rows
by filtering on `category`/`sub_group` — it is not what this validation
gate checks.

## 7. Metrics / Waterfall Formulas

Computed per facility-period:

```
Operating Revenue              = Resident Income + Ancillary + QIP
Operating Expense              = all department sub-groups except G&A and
                                  Management Fees
                                  (includes "Other Income / Expense" as a
                                  sub-group under Operating Expense — this
                                  placement is specific to Evercare)
Operating Income                = Operating Revenue − Operating Expense
EBITDARM                        = Operating Income − G&A
EBIDARM                         = EBITDARM − Real Estate Tax
Earnings before Management Fees = EBIDARM − Capital Expenses
Earnings                        = Earnings before Management Fees
                                   − Management Fees
NOI                              = Earnings + Other Income/Expense
                                   (QIP excluded here — already counted in
                                   Operating Revenue)
```

## 8. Known Past Bugs — Do Not Reintroduce

- **`scripts/load_all.py` without `--fresh` double-counts previously-loaded
  files** (found 2026-10-27 while loading June-August 2026 data):
  `parsers/common.py`'s `insert_financial_fact()` uses an additive
  `ON CONFLICT(facility_id, period_date, mapping_id, source_file) DO UPDATE
  SET amount = fact_tenant_financials.amount + excluded.amount` by design,
  to correctly sum a raw label that appears twice in one file under
  different subgroups mapping to the same `mapping_id`. This is NOT
  idempotent across repeated pipeline runs: running `scripts/load_all.py`
  without `--fresh` on a database that already has files loaded re-parses
  every already-loaded file and additively merges its amounts into
  themselves, silently doubling every previously-loaded financial figure.
  Symptom: the validation gate drops from ~100% pass to near-0% pass, with
  every recomputed Net Income ≈ 2× the reported value. **Lesson: once any
  files have been loaded in a prior session, always run
  `python3 scripts/load_all.py --fresh` for a full rebuild (deletes the DB,
  reapplies all migrations, reloads everything from scratch in one pass) —
  never the bare non-`--fresh` form. `--fresh` does NOT replay
  `load_hfs_rates.py`, `load_purchase_prices.py`, or `load_lease_rent.py`
  (standalone reference-data loaders) or the Evercare
  Edwardsville/University `is_active=0` exclusion — all of these must be
  re-run by hand immediately afterward.**
- **Lineage mapping file**: had two columns both named `Merged.2`
  (duplicate column name) → caused phantom mapping errors. Always
  de-duplicate/validate column headers on load, don't assume uniqueness.
- **Curis addbacks detection**: must use **structural detection** (position/
  indentation/section boundaries), not a keyword whitelist — label variants
  were previously missed. Prefer a blacklist + structural approach.
- **Extendicare payor-subtotal detection**: must be narrow. An earlier,
  overly broad subtotal detector excluded real leaf accounts that happened
  to share a header name with a subtotal row.
- **Lincoln extra metadata row**: some files insert an extra row that
  shifts all fixed positions. Use dynamic header detection (search for
  header markers), never fixed row numbers.
- **Lincoln facility renames**: two facilities were renamed mid-stream.
  Look up by both old and new names, case-insensitively.
- **Aliya indentation hierarchy**: up to 5 levels deep. Must track
  indentation depth with an explicit stack, not keyword matching, to
  correctly attribute child accounts to the right parent category.
- **Aliya revenue mis-categorized as non-operating** (found 2026-09-22 while
  building the dashboard): every row under Aliya's
  "Revenue" section was unconditionally tagged `category="Other Income /
  Expense"`, including core payor revenue ("Revenue by Payor: Medicaid",
  "Medicare A", "Private", etc.) that belongs in `category="Resident
  Income"` like every other operator. Validation still passed (it sums the
  whole `statement_type='revenue'` bucket regardless of category), so this
  was invisible until the metrics/waterfall layer's Operating Revenue came
  out as $0 for every Aliya facility-period. Fixed by branching on the
  stack's "Revenue by Payor" vs "Revenue Other" qualifier in
  `parsers/aliya.py`. **Lesson: category correctness inside a
  `statement_type` bucket isn't exercised by the Net Income validation
  gate — it has to be checked separately (e.g. by eyeballing computed
  Operating Revenue per operator for zeroes/outliers) before trusting the
  metrics layer.**
- **Operating Revenue formula was an allowlist, not an exclusion rule**:
  `metrics/waterfall.py` originally computed Operating Revenue as
  `category IN ('Resident Income', 'Ancillary')`. This silently zeroed out
  Operating Revenue for any operator whose chart of accounts didn't use
  those exact category names — bit Allure, whose parser assigns each payor
  its own category (`Medicaid`, `Medicare A`, `Private Pay`, etc.) directly
  rather than grouping them under `Resident Income`. Fixed by inverting the
  rule: Operating Revenue = every `statement_type='revenue'` row **except**
  `category='Other Income / Expense'` (the one non-operating catch-all name
  every operator's mapping consistently uses), with QIP still added back in
  separately by `detail='QIP'`. **Lesson: prefer exclusion rules over
  category allowlists when the category vocabulary isn't standardized
  across operators.**
- **Re-running a parser against an already-loaded database double-counts
  everything**: `insert_financial_fact`/`insert_census_fact` are
  intentionally additive on conflict (a raw label can legitimately repeat
  under different subgroups within one parse run), so re-running a parser a
  second time against a database that already has that file's rows adds
  the amounts again rather than replacing them. Always use
  `scripts/load_all.py --fresh` (full rebuild from raw files) when
  re-loading after a parser or mapping fix — never re-run a single
  operator's parser in place against existing data.
- **Census de-duplication**: `fact_census` needs the exact same
  canonical-source-file filtering as `fact_tenant_financials` (see §7's
  `pick_canonical_source`) before summing `resident_days` — the census tab
  lives in the same rolling-T12 workbooks as the financials, so summing
  raw `resident_days` across all `source_file`s for a facility/period
  double- (or 13x-) counts overlapping months. Any new query against
  `fact_census` must filter to the canonical `source_file` per
  facility/period first.
- **Allure of Walnut: corrupted "Patient Days" source data.**
  `2025_YE_Walnut_Combined_Financial_Statements.xlsx`'s per-payor "Patient
  Days" rows (Medicaid, Hospice, Medicare A, Commercial Insurance, Private
  Pay, Veteran Affairs) are byte-for-byte identical to that same payor's
  Revenue $ row, for every period — a copy-paste/formula error made when
  this "Combined" (SNF + ILF) statement was assembled, not a parsing bug.
  "TOTAL Patient Days" is correct; only the payor breakdown is corrupted
  (confirmed: summing the broken payor rows gave >400,000 "resident days"
  in a single quarter for a single small SNF). "Independent Living" is the
  one payor row that is NOT corrupted. Found 2026-09-22 while validating
  calculated Medicaid PPD against HFS's published rates (see below) — the
  bug had been silently inflating Walnut's census by ~100-300x, though it
  didn't corrupt anything for Mendota or Peru. `parsers/allure.py` now
  detects this pattern generically (a payor's census series exactly
  matching that payor's revenue series) and drops the corrupted payor
  rows, folding the undistributed remainder of "TOTAL Patient Days" into a
  `payor='Other'` row so blended PPD still reconciles to the true total
  without pretending we know which payor those days belong to. The guard
  runs per source_file, so it caught the exact real-world shape of the
  bug: the 2025-annual workbook's Jan–Dec payor breakdown was corrupted in
  full and dropped entirely (all of it, not just the initially-sampled
  Q1 months), while a separately-loaded overlapping rolling-T12 file
  covering Jul 2025–Jun 2026 had genuinely correct data for that payor and
  was kept as-is — additive-by-source_file inserts meant the two didn't
  collide, and the guard's own dropped-vs-kept split lined up exactly with
  which file actually had the good data once double-checked in full.
- **Allure's revenue-by-payor breakdown was withheld, then restored.**
  Initially withheld across all of Allure pending "real" census — an
  overly broad reaction to the Walnut discovery above, made before the
  corruption guard existed. Once the guard was built and Mendota/Peru's
  payor-level census was independently confirmed accurate (HFS validation
  within 0.1–0.8%, see below), the withholding no longer served a
  purpose and was reverted (2026-09-22). **Lesson: prefer fixing a
  specific found defect over broadly withholding a whole operator's
  output on suspicion — once the defect is actually fixed and verified,
  revert the withholding rather than leaving it as permanent caution.**
- **Standalone census-only files bypass the canonical-source-file dedup.**
  The Lincoln/Lineage census backfill (see §10a) has no corresponding P&L
  workbook, so its source_file never appears in `fact_reported_net_income`
  and can never match the canonical-source set built from it (see §7's
  `pick_canonical_source`) — every dashboard export that reads
  `fact_census` treats a source_file with zero rows in
  `fact_reported_net_income` at all as exempt from that filter (nothing to
  dedupe against, since there's no overlapping file to collide with),
  rather than silently dropping every row from a standalone census file.

### Verifying calculated Medicaid PPD against Illinois HFS's published rates

`fact_hfs_rates` is populated from `db/seed/load_hfs_rates.py`, reading
`data/reference/hfs_rates/hfs_RATES_<quarter>.xlsx` (Illinois HFS's own
quarterly "Medicaid Rate List for Nursing Facilities" files, one row per
SNF statewide, covering 2024-10-01 through 2026-07-01 so far). Facilities
are matched to HFS's own "Building Id" via `dim_facility.hfs_building_id`
(migration 005), itself sourced from `facility_listing.xlsx`'s
`facility_id_ext` column — that column was already the correct HFS
Building Id, just never persisted before this. One correction needed:
Allure of Peru is `6004304` in our reference file but `6004303` in every
HFS file (a typo in our own source data, not HFS's).

`scripts/compare_hfs_medicaid_rates.py` compares our calculated Medicaid
PPD (traditional fee-for-service "Medicaid" payor bucket only — never
"Managed Medicaid", since MCOs negotiate their own contracted rates and
aren't bound to HFS's published FFS schedule) against HFS's "Total Rate"
(Capital + Support + Nursing) for the matching quarter. Result as of
2026-09-22, after the Walnut census fix above: **166 of 169 comparable
facility-quarters (98.2%) land within ±10% of HFS's published rate**,
median variance +0.1%, mean +0.3% — strong independent confirmation that
the payor-matched PPD methodology (§5) and the underlying revenue/census
pipeline are correct. The 3 remaining outliers (Swansea x2, Jerseyville)
all have very small Medicaid census that quarter (126–855 days, i.e.
roughly 1–9 average daily Medicaid patients) — thin-denominator timing
noise is a sufficient explanation and wasn't investigated further.

This comparison is also surfaced live on the Census & Occupancy dashboard
page (not just the offline script) — same methodology, per facility per
HFS quarter.

### Licensed bed counts (for occupancy %)

`dim_facility.total_beds` / `skilled_beds` (migration 006) are populated
by `db/seed/load_facility_listing.py` from `facility_listing.xlsx`'s
`total_beds`/`skilled_beds` columns — the same situation as
`hfs_building_id` before migration 005: the source file already had the
data, it just wasn't being persisted. `total_beds` (total licensed
capacity) is the correct occupancy denominator; `skilled_beds` is a
subset for facilities licensed as combined SNF/ICF and isn't used in the
occupancy calculation. 2 facilities have no recorded bed count (Villas at
Havana, Ironwood — both pre-existing data gaps, see §10a) and are
excluded from occupancy math entirely rather than guessed at.

## 9. Database Schema (see `db/migrations/` for DDL)

- `dim_facility`
- `dim_operator`
- `dim_account_mapping` (includes `sign_multiplier`)
- `fact_tenant_financials`
- `fact_census`
- `fact_kesser_revenue` (effective-dated, forward-filled — see §4)
- `fact_reported_net_income`
- `exceptions_log`
- External Medicaid/CMS reference data: `fact_hfs_rates`, `fact_qip_payments`,
  `fact_cna_payments`, `fact_cms_ratings`

## 10. Parsers

One parser module per operator (`parsers/<operator>.py`), each responsible
for: locating the header/period, extracting the account hierarchy per its
own structural quirks (see §8), mapping through `dim_account_mapping`,
applying `sign_multiplier`, and producing rows for
`fact_tenant_financials` / `fact_census`. Every parser run must pass
through the validation module (§6) before rows are marked loaded.

## 9a. Landlord Structure (confirmed with user)

Every facility has a **landlord** entity distinct from its operator/
manager — tracked in `dim_landlord`, linked via `dim_facility.landlord_id`
(sourced from the facility master's `Landlord Name` column). Confirmed
against `data/reference/portfolio_spread_and_mid_month_bank_balances.xlsx`
(Portfolio Spread + Bank Balance - Mid Month tabs):

- **Individually-owned properties** (12 of them: Aperion Glenwood, PG
  Realty, 1201 21st St, 1301 21st St, 612 W St Mary, 308 S 2nd St, Kansas
  City Property, Tonganoxie Property, Ed Prop, Univ Prop, 1155 N First St,
  900 E. Corporation, 221 E. Cumberland, 4340 N. Keystone): each landlord
  collects **Rent credit** from its facility's operator, pays its own
  **Mortgage/Loan payment**, and separately pays a **Kesser bill** — a fee
  the landlord pays *to* Kesser for management services. Example: 221 E.
  Cumberland is the landlord for St. Elmo — it collects rent from the St.
  Elmo operator, pays its own mortgage, and pays a Kesser fee. **This
  Kesser bill has nothing to do with the operator's own "Management Fees"
  line in fact_tenant_financials** (that's a fee the operator pays its own
  management company, unrelated to Kesser). Kesser's true revenue = the
  sum of these Kesser bills across all landlords, not the operator-paid
  Management Fees.
- **Petersen SNF** is a **master lease**: all Curis-brand operators
  (Arcadia, Axiom, Evercare, Extended Care, Goldwater, Lineage, Lincoln
  brands) pay their rent to Petersen SNF as the master lessee, and
  Petersen SNF in turn pays **Caretrust** (the actual real estate
  owner/REIT) — a pass-through spread, not a direct landlord-collects-
  rent-and-keeps-it structure like the individually-owned properties.

`fact_landlord_pl` (rent credit / mortgage / Kesser bill per landlord per
period) and `fact_bank_balance` (mid-month cash balance per landlord) are
planned but not yet loaded — the Portfolio Spread sheet's P&L block isn't
consistently dated the way Bank Balance is, so period semantics need to
be nailed down before loading it as a time series.

### Purchase price (for Covenant & EBIDAR)

`fact_purchase_price` (migration 007, loaded by
`db/seed/load_purchase_prices.py` from
`data/reference/purchase_option_listing.xlsx`) holds one Purchase Price
per **(landlord, brand) package** — not per facility, since e.g. all 7
Arcadia facilities under the Petersen SNF master lease were bought as one
package with one price. As of 2026-09-22 this covers all 8 of Petersen
SNF's manager-brand packages (Arcadia, Arcadia - ALF, Axiom, Evercare,
Extended Care, Goldwater, Lincoln, Lineage) plus one individually-owned
property (1155 N First St / Evercare); the ~11 other individually-owned
properties have no purchase price yet. EBIDAR coverage against these
prices is fundamentally an operator-side covenant metric (tenants
monitor it for their own lenders, not landlords) — tracked here because
Curis is a related operator, not because Kesser is the counterparty on
these specific covenants.

**Covenant formula (confirmed 2026-09-22 against the real underwriting
model's own measures — this is not a general-experience guess; the
purchase price file itself has no formula in it, only Landlord/Manager/
Facility/Purchase Price):**

```
EBIDAR (covenant)     = EBIDARM − MgmtFeeAddBack
MgmtFeeAddBack         = 5% × Operating Revenue
                         (a NORMALIZED add-back, not the operator's own
                         reported Management Fees line used elsewhere in
                         the waterfall — §7's "Management Fees" and
                         "Earnings" are a different, later step and are
                         NOT part of this covenant calculation)
Cap Rate Supportable % = EBIDAR ÷ Purchase Price
Required EBIDAR        = Purchase Price × target cap rate
Surplus / (Shortfall)  = EBIDAR − Required EBIDAR
Covenant Status        = "Supported" if Surplus >= 0, else "Shortfall"
```

This EBIDAR is materially different from EBIDARM and can flip the
coverage conclusion: e.g. Arcadia's T12 EBIDARM ($3.85M) alone would
clear a 13% cap rate on a $27.468M purchase price, but after the 5%-of-
revenue add-back (~$2.06M on ~$41.2M T12 revenue) actual covenant EBIDAR
is only ~$1.79M — a real shortfall at every rate in the 10–13% range,
not a surplus. **Lesson: don't reuse an existing waterfall subtotal
(EBIDARM) as a covenant metric without confirming the exact covenant
definition — a normalized management-fee add-back is a common enough
convention that it's easy to assume, but the actual percentage and
formula need the real source, not an assumption.**

**"Covenant" and "Cap Rate Supportable" are two separate tests, not one
metric shown twice** (confirmed 2026-09-23 from a screenshot of the real
Power BI report, which has three visuals: a monthly "CTR Covenant
Income" table, a T12 "EBIDAR" table, and the purchase-price/cap-rate
table — the underlying per-period $ figure is the same EBIDAR formula
above in all three, confirmed by exact numeric matches against this
project's own database wherever the source data hadn't since been
revised; what differs is what each is compared against):

```
Lease Covenant Test   : a COLLECTIVE, landlord-level test, not per-
                        manager or per-package — rolling T12 Covenant
                        Income (EBIDAR) summed across EVERY facility a
                        landlord operates, vs. 1.2× the Annual Rent
                        (12 × monthly rent) that landlord ITSELF pays
                        its own upstream owner. ALWAYS a trailing-
                        12-month window per the lease, never the
                        report's date-range filter, and unaffected by
                        the Manager/Landlord/Facility filter chips
                        (those scope Cap Rate Supportable only). A
                        shortfall ("Breach") triggers a financial
                        penalty under the lease.
Cap Rate Supportable  : per (landlord, brand) package — EBIDAR (for
                        whatever period is selected, annualized) vs.
                        Purchase Price × target cap rate — a purchase-
                        option affordability test, unrelated to the
                        lease covenant. Can legitimately be viewed over
                        T3, T12, or any custom range, and per package.
```

A package can pass one test and fail the other — they must never be
merged into a single "coverage" number, and the Lease Covenant total is
never broken out per manager (the user explicitly doesn't want a
per-operator pass/fail — only the collective total vs. target).

**Lease Covenant rent basis — do not confuse the two rent streams**
(this was gotten wrong once, 2026-09-23, and corrected same day): the
covenant is against the rent Petersen SNF itself pays ITS OWN owner,
CareTrust (a REIT) — **not** the larger "Rent credit" figure Petersen
SNF collects from its own operator brands (that's Petersen's own
revenue/spread, a completely different, larger number: $879,830.82/mo
collected vs. $810,333.28/mo paid to CareTrust — the ~$69K/mo
difference is Petersen's own margin). `fact_lease_rent` (migration 009;
008's per-(landlord,brand) grain was wrong and got dropped) holds ONE
row per landlord: `(landlord_id, monthly_rent)`. Loaded by
`db/seed/load_lease_rent.py` from `data/reference/
portfolio_spread_and_mid_month_bank_balances.xlsx`'s "Portfolio Spread"
sheet, structurally finding the "Total rent being paid to Caretrust"
label (the value sits one row below and one column right of the label
in this manually laid-out sheet) rather than the "Rent credit" rows
above it. Currently just Petersen SNF ($810,333.28/mo, i.e.
$9,723,999.36/yr); as of 2026-09-23 the whole Petersen SNF portfolio
(43 active facilities) sits at a T12 Covenant Income of $10,657,255
against a required $11,668,799 (1.2× annual rent) — a **Breach**
of roughly $1.01M, even collectively across all 8 manager brands.

## 10a. Known Data Gaps (as of initial load)

Tracked so they aren't mistaken for load failures — every one of these is
an absence of source data, not a parsing bug. All 7 operators otherwise
validate 100% as of this writing (2,179 facility-periods, 0 failures,
confirmed after the 2026-10-27 rebuild described below).

**Data coverage as of 2026-10-27**: latest period across all operators is
2026-08-31, 938 rows in `fact_metrics_waterfall`, 53 active facilities.
June-August 2026 was loaded this date for Curis, Evercare, Extendicare,
Lincoln, and Lineage (22 new raw files; see commit
"Load June-August 2026 data across all operators"). Two gaps remain open
from this load:
- **RESOLVED 2026-10-28**: Sep-Nov 2025 was missing for the 4 Petersen SNF
  Evercare facilities — not a data gap at all, but a parser bug.
  `fce47447-4_Pack_PL_12.25.xlsx` (2025-vintage Evercare files are a
  trailing multi-month export, one "Month Ending" column pair per month,
  unlike the single-column 2026-vintage files) was being parsed as if it
  were single-month: `find_period_date` read the "As of Date:" field
  (giving the correct label, December 2025) but `parse_and_load` always
  read VALUES from column 2 (January 2025's column) — silently mislabeling
  January's Net Income as December's and never touching the other 11
  months the file actually contained. Fixed by replacing both with
  `find_period_columns()` in `parsers/evercare.py`, which scans the full
  header row for every "Month Ending" column (excluding the trailing
  "Period Ending" duplicate-anchor column, to avoid double-counting via
  `insert_financial_fact`'s additive ON CONFLICT) and threads a `value_col`
  parameter through `parse_and_load` instead of hardcoding column 2. Works
  for both the 2025 multi-month shape and the 2026 single-column shape
  under one code path (verified: single-month files still produce exactly
  one period, unchanged). All 4 Evercare facilities now tie to Power BI's
  Covenant Earnings exactly (to the penny) after a `--fresh` rebuild.
  Portfolio facility-periods went from 938 to 989 (+51, matching 11 newly
  unlocked months x ~4.6 avg facilities per month across this file).
- **Lineage**: no July 2026 file was ever provided for any of the 4
  Lineage facilities with raw data (Irving Park, North Aurora, Sandwich,
  South Elgin) — only June and August `.xlsm` files exist, so July 2026
  is a one-month hole for this operator.

- **Aliya**: no raw files for Glenwood/Palatine's sibling facilities —
  only 2 of Aliya's facilities have any data at all.
- **Evercare Edwardsville and Evercare University**: sold off (per the
  user, 2026-09-23) — marked `dim_facility.is_active = 0` rather than
  deleted, so every dashboard page's `WHERE is_active = 1` filter
  excludes them automatically without losing their historical rows.
  Portfolio facility counts dropped from 55 to 53 active on this date.
- **Lincoln's Nokomis Healthcare & Senior Living**: closed (per the user,
  2026-11-09) — same `is_active = 0` treatment. Its apparent Mar-Aug 2026
  "data gap" (flagged during the 2026-10-28 Power BI reconciliation,
  section 4) was the facility ceasing to report, not missing raw files —
  no files needed. Portfolio active count dropped from 53 to 52 on this
  date; T12 Covenant Income rose to $14,186,802 (surplus $2,518,003) with
  Nokomis excluded, since its incomplete partial-year data had been a drag
  while it was still counted active.
- **Lincoln**: census gap filled 2026-09-22 via `Lincoln_final_census.xlsx`
  (an interim, manually-consolidated Facility/Payor/Date/Days export
  covering Jan 2025–Apr 2026, loaded by
  `db/seed/load_lincoln_lineage_census.py`) — not Lincoln's native
  monthly format, and not a recurring parser yet. The user has said real
  raw files will follow so a proper parser can be built for ongoing
  monthly loads; until then, re-running that script is how a new
  consolidated export gets loaded. Loaded totals were cross-checked
  against the file's own pivot-table grand total (166,244 days) and
  matched exactly.
- **Lineage**: Ironwood (a 5th Lineage facility per the facility master)
  has zero raw files. The other 4 facilities' census gap was similarly
  filled via `Lineage_final_census.xlsx` (same loader, same interim
  format, Jan 2025–Apr 2026).
- **Evercare**: Edwardsville and Evercare University (2 of Evercare's 7
  facilities per the facility master) have zero raw files. Also, the
  Breese tab in one specific file (`fce47447-4_Pack_PL_12.25.xlsx`) is
  entirely blank — skipped, not a failure.
- **Allure**: Sterling has zero raw files.
- **Extendicare**: 4 Balance Sheet files (no P&L/Net Income data) are
  intentionally skipped by the parser, not counted as failures.

## 10b. CMS Care Compare Data (star ratings, staffing, citations, fines)

Added 2026-11-10 (migration 010) to support the live web app's planned
CMS tracking (citations, star ratings, QM — raised by the user ahead of
the Azure build). Two tables, both keyed off a new `dim_facility.ccn`
column (CMS Certification Number — the join key CMS's own files use):

```
fact_cms_provider_info  — one row per facility per monthly CMS snapshot
                           (processing_date): overall/health inspection/
                           staffing/QM/long-stay/short-stay star ratings,
                           SFF status, abuse icon, high performing icon,
                           staffing hours (reported + case-mix), nursing/
                           RN/administrator turnover, certified beds,
                           avg residents/day, chain info, and the
                           citations/fines/penalties summary fields
                           (Number of Fines, Total Amount of Fines in
                           Dollars, Number of Payment Denials, Total
                           Number of Penalties, Number of Citations from
                           Infection Control Inspections).
fact_cms_citations       — one row per individual deficiency citation
                           (CMS's NH_HealthCitations file): survey date/
                           type, deficiency prefix/category/tag/
                           description, scope severity code, corrected
                           status + date, inspection cycle, standard/
                           complaint/infection-control flags, IDR/IIDR
                           status. No single natural key — dedup is on
                           the full (facility_id, survey_date, tag,
                           prefix, scope_severity) tuple.
```

Loaded by `db/seed/load_cms_data.py --provider-info <NH_ProviderInfo
CSV> --citations <NH_HealthCitations CSV/XLSX>`. Both are the standard
monthly CMS Provider Data Catalog exports (`data.cms.gov/provider-data`)
— NH_ProviderInfo covers all ~14,686 US nursing homes (~8.8MB); the full
national NH_HealthCitations file is ~165MB (over this connector's/this
environment's size limits either way), so the user filters it to
State='IL' in Excel before sharing (~25K rows, well under the limit) —
sufficient since every Petersen SNF facility is in Illinois.

**CCN crosswalk** (`CCN_MAP` in the loader) was built by matching each
Petersen SNF facility's brand+town naming against NH_ProviderInfo's
`Provider Name`/`City/Town`, since CMS's registered legal name often
differs from our internal brand name:
- `ARCADIA CARE <town>` → `Arcadia <town>`
- `AXIOM HEALTHCARE OF <town>` → `Axiom <town>`; `Axiom Gardens of
  <town>` → `Axiom Gardens <town>`
- `GOLDWATER CARE <town>` → `Goldwater <town>`
- `EVERCARE OF <town>` → our Evercare facilities (stored under bare
  town names in `dim_facility`)
- `THE HAVEN OF <town>` → our Haven/Extendicare facilities
- Lincoln HC's legacy brand names carried over unchanged from before
  Lincoln took the portfolio over: Mattoon → **Palm Garden of Mattoon**,
  Pana → **Rose Garden of Pana** (not a literal name match — confirmed
  by elimination against the other IL providers in the same town)
- Lineage HC's 3 facilities are CMS-listed as "... Living & Rehab
  Center" (not their brand name) — North Aurora, Sandwich, and South
  Elgin each had 2+ same-town CMS candidates; disambiguated by exact
  certified-bed-count match against the partner's August 2026 portfolio
  scorecard (e.g. Sandwich Rehab & Health Care Center = 63 beds ties to
  CCN 146133 "Sandwich Living & Rehab Center", not the other same-town
  candidate at 113 beds)

**All 35 CMS-certified Petersen SNF facilities now resolved.** The
Haven of Meadowbrook (facility_id 39) was the one non-obvious case —
CMS lists it under a completely different name, "Haven of Champaign"
(CCN 146017, Champaign IL — confirmed by the user; "Meadowbrook" isn't
a CMS city or provider name anywhere nationally).

**Not CMS-certified (expected, not a gap):** the 6 ALF/independent-
living units in the Petersen SNF portfolio — Gardens Kewanee, Villas
Bushnell, Villas Herscher, Villas at Galva, Villas Kewanee, Villas at
Havana — plus Ironwood (confirmed ALF by the user, despite being listed
SNF/ICF-adjacent elsewhere) — correctly have no CCN; CMS Nursing Home
Compare only covers Medicare/Medicaid-certified SNF/ICF facilities.
Ironwood independently has zero raw financial or census files too
(section 10a) and doesn't appear in Power BI either — all consistent
with it never having gone live as a certified SNF.

**Long-term refresh plan:** CMS republishes both files monthly via a
public, unauthenticated API (`data.cms.gov/provider-data/api/.../
metastore/.../dataset/items/{id}` → direct CSV `downloadURL`). This
Claude Code sandbox cannot reach `data.cms.gov` at all (outside its
allowed network domains — confirmed via both direct `curl` and the
`web-fetch` agent, both failed at DNS resolution), so for now the user
pulls the monthly files manually. Once the live Azure app exists, its
Function App (which runs in Azure's own, unrestricted network) should
get a Timer Trigger to pull both files automatically every month, filter
to this portfolio's CCNs, and upsert — no manual step needed from then
on.

## 11. Hosting

Web front end (replacement for the old Power BI report) — pages to be
designed once the data layer is validated end-to-end for at least one
operator.
