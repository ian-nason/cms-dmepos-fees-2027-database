# CMS DMEPOS Fee Schedules 2027

Complete recognized CSV products in the official DME27-A (January 2027) DMEPOS fee schedule archive: DMEPOS rates, former CBA rates, national mail-order diabetic testing supplies, former CBA ZIP crosswalks, rural ZIP list, and January PEN rates. 2027 only, and currently the January (DME27-A) edition only: later 2027 quarterly editions were not listed by CMS as of December 20, 2026.

**Source availability versus effective date.** The DME27-A archive was listed on the official CMS DMEPOS fee schedule page and retrieved in December 2026; its rates take effect for dates of service beginning January 1, 2027. The 2026 fee schedules remain a separate product, `cms-dmepos-fees-2026`, which is unchanged by this release.

**36,244 product rows in 6 tables.** Rates are payment schedules, not observed utilization or spending, and do not establish individual coverage. Quarter and revision context matters; never sum different schedules, modifiers, geographic rates or quarters. Wide CSV state columns preserve rural/nonrural and source distinctions. TXT, XLSX and PRN alternatives are retained in the source ZIP but are not counted as additional tables. Headers are trimmed and empty/duplicate header positions receive explicit names; original headers and every source record, preamble, note and blank row are preserved in provenance and _source_rows. Third-party HCPCS/CPT descriptions and notices remain subject to their source terms.

[Official CMS source](https://www.cms.gov/medicare/payment/fee-schedules/dmepos/dmepos-fee-schedule). The original ZIP, immutable SHA256 manifests and full validation records accompany this release. Independent CSV parsing was compared with all database cells; every source CSV record is reconstructible from _source_rows. Companion workbooks/PDFs are retained but not automatically counted as distinct data. Source table boundaries remain explicit. Technical metadata/audit tables are excluded from catalog counts.

```sql
INSTALL httpfs; LOAD httpfs;
ATTACH 'https://huggingface.co/datasets/Nason/cms-dmepos-fees-2027-database/resolve/main/cms-dmepos-fees-2027.duckdb' AS db (READ_ONLY);
SELECT * FROM db.fees_dme27_a_cb7261731f1e_6 LIMIT 5;  -- DMEPOS27_JAN.csv
```

The `cms-dmepos-fees-2027` dataset id is not yet in the datapond registry; `datapond.connect('cms-dmepos-fees-2027')` / `dp_connect('cms-dmepos-fees-2027')` require that registry entry (tracked in BACKLOG.json). Until then use the direct ATTACH above.

Queries return bounded samples; remote scans can still occur. Preserve CMS attribution and original third-party notices; no blanket CC0 claim. No patient-level restricted claims or employer data were used.

| Table | Official CSV member | Rows |
|---|---|---:|
| `fees_dme27_a_cb7261731f1e_1` | Former CBA Fee Schedule File - JAN2027.csv | 617 |
| `fees_dme27_a_cb7261731f1e_2` | Former CBA National Mail-Order DTS Fee Schedule - JAN2027.csv | 8 |
| `fees_dme27_a_cb7261731f1e_3` | Former CBA ZIP Code File - JAN2027.csv | 16124 |
| `fees_dme27_a_cb7261731f1e_4` | DME Rural Zip Code Quarter 1 2027.csv | 15907 |
| `fees_dme27_a_cb7261731f1e_5` | DMEPEN27_JAN.csv | 50 |
| `fees_dme27_a_cb7261731f1e_6` | DMEPOS27_JAN.csv | 3538 |

Immutable release: https://huggingface.co/datasets/Nason/cms-dmepos-fees-2027-database/tree/42b98e81e4fa1aea1f5b0c6baa164cd13eae98e7

The build uses one thread, bounded memory/spill and a 5 GiB reserve. The original source archive is retained. Reproduction uses the included builder and frozen inventory from this checkout (`build_fees2027.py` reads `cms-all-fee-links.json` beside it); no builder publishes. BACKLOG.json records remaining scope, including the later 2027 quarters once CMS lists them.
