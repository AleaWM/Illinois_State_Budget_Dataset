# Illinois State Budget Dataset: data construction and research decisions

This page documents how the project builds separate expenditure and revenue research files. It follows the evidence-based structure used for the Levy Elasticity documentation and describes local files reviewed September 16, 2026.

## How to read the evidence

- **Documented:** a project note or comment explicitly states the decision or rationale.
- **Implemented:** the operation appears in executable source; this does not establish a successful run.
- **Observed:** confirmed by read-only inspection of a saved file.
- **Unresolved:** provenance, behavior, or consistency still needs verification.

Source references use repository-relative filenames and local line numbers. The repository remote is `AleaWM/Illinois_State_Budget_Dataset`, and local HEAD was `7401e517ad524bb64af0a67c702c0344cabb7528`. The working tree includes modified scripts and untracked CSVs, so HEAD is not a complete snapshot. No R pipeline was executed, no fiscal-gap totals were reproduced, and no live website was verified.

## 1. Pipeline and version map

| Stage | Source | Role and version |
|---|---|---|
| Annual imports and harmonization | `code-cleaning.qmd` | FY2025 configuration; combines source files, recodes identifiers, and writes intermediate CSVs. Global chunk evaluation is disabled. |
| Research exports | `all_data_cleaning_and_recoding.qmd` | FY2026 configuration; reads existing intermediates and produces dated expenditure/revenue CSVs. |
| GOMB comparisons | `GOMB_categories.qmd` | FY2025 configuration; a separate comparison page. |
| Historical category workflow | `CategoryRecoding.qmd` | FY2024 configuration; includes older refund and fiscal-gap aggregation logic. |
| Annual process instructions | `Instructions_UpdatingFiles_EachYear.docx` | Explains manual execution and research-team review of newly identified funds. |
| Earlier folder description | `data/README.md` | Describes older combined, recoded, and intermediate files; explicitly marked as needing an update in March 2026. |

```text
Annual Comptroller Excel + previously combined CSVs
  -> code-cleaning.qmd
     -> combined allrevfiles_<year>.csv / allexpfiles_<year>.csv
     -> historical fund recodes and agency recodes
     -> fund/source lookup joins
     -> data/FY<year> Files/rev_temp.csv / exp_temp.csv
  -> all_data_cleaning_and_recoding.qmd
     -> researcher-facing classifications and exclusion annotations
     -> expenditure positive-value filter
     -> budget_data_exp_<date>.csv / budget_data_rev_<date>.csv
```

**Unresolved:** FY2026 source files and intermediates exist locally, but the cleaning script still imports FY2025. The exact execution history producing FY2026 intermediates is not established by the saved source alone.

## 2. Inputs and provenance

| Input | Evidence and role |
|---|---|
| `inputs/ioc_data_received/expenditures/` | Annual expenditure records. The active cleaning import names `Fis_Fut_Exp_2025_Final.xlsx`; an FY2026 workbook is also present. |
| `inputs/ioc_data_received/revenue/` | Annual revenue records. The active import names `Fis_Fut_Rev_2025_Final.xlsx`; an FY2026 workbook is also present. |
| Previous-year `allrevfiles_<year>.csv` and `allexpfiles_<year>.csv` | Starting combined history to which the new year is appended. |
| `inputs/funds_ab_in.xlsx` | Maintained fund crosswalk and inclusion/category metadata. |
| `inputs/ioc_source.xlsx` | Maintained revenue-source classifications and labels. This is the filename used by executable code. |

**Documented:** `code-cleaning.qmd`, lines 16–24, attributes the underlying records to the Illinois Comptroller and describes a FOIA process. The annual instructions call the files “FOIA-ed files from GOMB,” creating an attribution inconsistency that should be resolved before a formal release.

**Documented:** the research-export page says records include observations through August 31 and are requested after the lapse period closes October 31 (`all_data_cleaning_and_recoding.qmd`, lines 54–60). This narrative was not independently verified against each delivery. It should not be treated as proof of the cutoff or finality of every year in the FY2026 output.

The annual instructions and older README use alternate lookup filenames. For the reviewed code, the operative names are `funds_ab_in.xlsx` and `ioc_source.xlsx`.

## 3. Annual import and identifier review

**Implemented:** annual Excel columns are renamed into common fields such as `fy`, `fund`, `agency`, `source`, `receipts`, `appr_org`, `obj_seq_type`, and `expenditure`. Source headers vary by delivery, and the script documents the need to check them each year. It appends current records to prior combined files and writes new combined CSVs. [Cleaning, lines 24–180.]

**Documented:** compare new and historical funds, agencies, organizations, and revenue sources. Determine whether a changed label denotes a renamed entity, a new entity, or a reused number. The Word instructions describe sharing candidate changes with the research team, investigating fund purposes, and deciding fiscal-gap inclusion before updating lookup workbooks. [Cleaning, lines 183–384; annual instructions.]

These decisions require maintained metadata; the pipeline does not automatically infer a fund's historical purpose from its number.

## 4. Fund and agency harmonization

### Reused fund numbers

**Documented rationale:** distinguish different uses of the same Comptroller fund number over time. Historical uses can receive a `9` in place of the initial zero; repeated reuse can require five-digit identifiers. The prose gives `0350`/`9350` and `0367`/`9367`/`10367` as examples.

**Implemented:** year-conditioned recodes appear separately for revenue and expenditures. Revenue rules extend through FY2025 changes, including `0253` → `10253` and `0526` → `10526` for qualifying earlier years. These are ordered rules, not a universal transformation of every fund number. [Cleaning, lines 372–500.]

Preserve codes as text and consult the crosswalk before treating a harmonized code as an original Comptroller identifier. The underlying statutory justification for each individual recode was not independently audited.

### Agency reorganizations

**Implemented:** both streams harmonize agencies using explicit mappings: `438`, `475`, and `505` → `440`; `473` → `588`; `531` and `577` → `532`; `556` and `538` → `406`; `560` → `592`; and `570` → `494` when fund is `0011`. Comments associate these with reorganizations or reassignment of functions. [Cleaning, lines 564–586, 640–655; research export, lines 630–650.]

The mappings establish implemented identifiers. They do not independently prove that all historical agency labels or functional boundaries are perfectly comparable.

## 5. Lookup joins and intermediate files

**Implemented:** expenditure cleaning removes rows missing `fy` or `fund`, removes the original `fund_name`, and left-joins fund metadata by `fund`. Revenue uses an **inner join** by fund, preceded by an `anti_join()` diagnostic. Thus unmatched revenue funds are removed; the diagnostic does not halt execution. Duplicate lookup keys could multiply rows in either stream and should be checked. [Cleaning, lines 519–530, 599–618.]

Revenue source metadata is left-joined by `source`. Later label joins omit explicit keys and therefore depend on shared column names. The `sources_rev` helper filters to missing `fund` before extracting labels; its intended role needs review given the earlier inner join. [Cleaning, lines 617–655.]

Expenditure transfer identification initially uses `org_name == "TRANSFERS"` and agency `799`. Appropriation strings are split into object, sequence, and type for non-transfer rows, while transfer agency/type details are recorded separately. [Cleaning, lines 532–550.]

Intermediate CSVs are written to the selected fiscal-year folder. They precede the additional functional categorization in the research export. [Cleaning, lines 659–665.]

## 6. Expenditure classifications and retained items

| Topic | Documented decision and implemented behavior |
|---|---|
| Refunds | Narrative describes a change from older negative-revenue/exclusion approaches to retaining refund-fund activity for FY25+, partly in response to GOMB observations about excess refund-fund transfers. Active code creates refund-related `item_detail` labels; the `refund` flag is later removed from the export. [Research export, lines 104–132, 755.] |
| Pensions | Object codes and selected pension funds identify pension activity. Benefit payments receive a `drop_reason`; state contributions and unusual pension-fund/object combinations receive detail labels. The older POB recoding block is commented out. [Lines 204–250.] |
| Interfund/statutory transfers and investments | Fiscal-gap exclusions are described, but the removal block is commented out. Active code assigns `drop_reason` values. Its `transfer` flag is reset using agency `799`, a narrower definition than the initial cleaning logic. [Lines 257–289.] |
| Employee healthcare | Group-insurance contributions are annotated rather than zeroed out. Selected fund `0907` records receive the State Employee Healthcare category. [Lines 293–346.] |
| Local transfers | Selected fund/object/type combinations receive local-transfer group codes and detail labels. The stated choice treats municipal revenue transfers as expenditures rather than negative revenue. [Lines 351–394.] |
| Excluded funds | The `in_ff == 1` filter is commented out; a `drop_fund` annotation is created instead. [Lines 399–404.] |
| Debt | Objects `8841`/`8811` receive a debt escrow/principal annotation. Selected interest/debt-service objects are assigned group `903`. These annotations do not themselves delete rows. [Lines 407–428.] |
| Functional groups | Sequential rules assign legislative, judicial, education, Medicaid, public-safety, and other groups. A comment explicitly preserves several smaller agencies as separate groups because combining them hides their totals. [Lines 438–580.] |

**Documented rationale:** Medicaid/CHIP activity is separated from the parent agency, and the notes justify retaining CURE healthcare-provider relief within Medicaid on the basis of its public-health purpose. This is a classification decision, not a claim that every record in the category is an identical program. [Research export, lines 433–435, 479 onward.]

**Unresolved implementation detail:** initial healthcare grouping uses `ifelse()` on a `group_name` that is otherwise missing. Non-healthcare rows can initially receive missing group codes, with later rules restoring only explicitly covered cases. Review residual groups before treating the classification as exhaustive. A diagnostic displays `group_name == "Check name"`, but does not stop an export. [Lines 328–345, 601.]

## 7. Filling historical appropriation labels

**Documented rationale:** older records lack appropriation descriptions, and the author seeks to fill them using later labels. **Implemented:** group by `(agency, appr_org, fund)`, sort descending by year, and fill `wh_approp_name` down and up. [Research export, lines 606–620.]

**Unresolved:** the grouping does not include `obj_seq_type` or `approp_number`. Consequently, filling can cross appropriation numbers within the same agency/organization/fund. The operation also propagates available labels in order; it is not an explicit selection of one latest label for each appropriation identifier. Users should verify affected labels before treating them as historical descriptions.

## 8. Revenue classifications

**Implemented:** federal revenue type `57` is subdivided into Medicaid reimbursements (`58`) for selected sources under agency `478`, transportation (`59`) under agency `494`, and remaining federal revenue (`57`). Codes `6` and `9` are standardized to `06` and `09`. [Research export, lines 652–668.]

Selected health-insurance-reserve sources receive an `Employee Premiums` annotation. Fund-specific rules subsequently reassign additional revenue categories. Some conditions mix `&` and `|`; for example, the rule for fund `0473` does not require `in_ff == TRUE`, while the adjacent `0742` condition does. Interpret the actual condition rather than assuming a shared inclusion restriction. [Lines 684–710.]

The implemented exclusion-category list is `32`, `45`, `51`, `66`, `72`, `75`, `76`, `79`, `98`, and `99`. These rows receive `Dropped Category` in `drop_reason`; they are not filtered out by this block. The prose explains exclusions such as fiduciary receipts, borrowing proceeds, and interagency receipts, but its enumerated list omits code `76`. [Lines 714–746.]

The inherited `local` variable is explicitly described as not updated or used by the author. The keyword vectors for local/amnesty searches do not themselves implement a refreshed classification. [Lines 70–81.]

## 9. Export behavior and observed data

The exporter removes several helper fields, filters expenditures to positive amounts, and writes dated CSVs with `Sys.Date()`. Revenue has no corresponding amount filter. `write.csv()` leaves row names enabled and writes missing values as empty strings. [Research export, lines 754–764.]

| Saved file | Observed rows | Years | Zero/negative amounts |
|---|---:|---|---:|
| `budget_data_exp_2026-09-13.csv` | 190,517 | FY1998–FY2026 | 0 |
| `budget_data_rev_2026-09-13.csv` | 75,996 | FY1998–FY2026 | 788 |

Both contain an unnamed first column. The expenditure file has 36 columns including that column; revenue has 25. These observations confirm properties of saved exports, not their complete lineage. No uniqueness claim is made for a proposed record key.

**Important scope distinction:** the stated aspiration to preserve “all observations” is limited by the positive expenditure filter and upstream cleaning/joins. Exclusion annotations preserve many fiscal-gap-excluded items, but do not make these files untouched copies of the source data.

## 10. Reproduction and release checklist

1. Record source delivery dates, completeness, and preliminary/final status; preserve original files.
2. Align annual filenames and year variables across the cleaning and export scripts.
3. Run current-year cleaning chunks manually; the annual Word instructions explicitly say the historic reconstruction chunk is unnecessary for a normal update.
4. Review identifier changes and update maintained lookup workbooks and both streams' fund recodes.
5. Check lookup key uniqueness, unmatched funds/sources, row counts, and amounts before and after joins.
6. Validate functional groups, code/label consistency, and historical appropriation fills. A blank `drop_reason` should not be interpreted as a proven inclusion decision.
7. Run the research-export stage and quantify excluded nonpositive expenditure records and amounts.
8. Compare selected totals with independently defined benchmarks, specifying fund scope, transfer treatment, and refund method.
9. Save the exact code/crosswalk versions, package versions, source vintages, and output filenames together.

No package lockfile or complete website configuration was identified in the inspected file inventory. The HTML files demonstrate saved page artifacts, not successful reproduction or deployment from this checkout. References to `Everything.qmd`, healthcare, and pension pages point to related project material that is not established as part of this repository's current build.

This review provides a traceable description of the current local workflow. The remaining checks above are release tasks, not claims of errors already measured in every output.
