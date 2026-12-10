# Addendum 1 to an exploratory census of eclipse-locked light-centre jumps in Gaia DR4: none of the 16 census stars with non-single-star DR4 astrometry has a VIM solution type; P2 holds

> **What this is.** An exploratory, post hoc, non-binding addendum to the published record "Exploratory census of eclipse-locked light-centre jumps in Gaia DR4 eclipsing binaries: 92 of 152 noisy-astrometry stars, 1 of 124 clean; chance neighbours implausible by rate, cause not established" (sci:sha256:ab15e8219fa2f6d49bcc26de651d859a5f4a463628491e16627557131985470e; "the parent record"). The parent's VIM cross-match read only DPAC's DR4 table `nss_vim_fl`. The parent listed one further check as frozen and pending: the DPAC solution types of the 16 census stars whose DR4 astrometry comes from a two-body orbit (`nss_two_body_orbit`) or an acceleration solution (`nss_acceleration_astro`), the two other non-single-star (NSS) tables that can hold VIM-type solutions. This addendum reports that check. Like the parent, it lies outside the project's registered eclipsing-binary census, and no registered or frozen verdict of the project changes.
>
> **Result, in the frozen words.** All 16 stars have a solution type, and none is a VIM (variability-induced mover) type. "P2 HOLDS (ALL THREE NSS TABLES)": 0 of 183 (P2a, limit 9) and 0 of 124 (P2b, limit 6), counting `nss_vim_fl` for every census star and the `solution_type` of the two other tables for the 15 and the 6 of them among the 16. No detection has a VIM label in the tables read: none of the 93 has an `nss_vim_fl` row, and the 1 detection among the 16 has no VIM solution type. So the novelty word stays "LARGELY NEW TO DPAC".
>
> **Scope.** There is no VIM label in the `solution_type` column of either queried table (`nss_two_body_orbit`, `nss_acceleration_astro`) for these 16 stars. "VIM type" means a `solution_type` label that starts with VIM, as the frozen rule says; no returned label contains "vim" anywhere, and DPAC's definitions of the labels were not read. That is not "no VIM input of any kind": call 2 read no other column. Call 1 also lists the two-body table's `original_solution_types` and `subtype` columns, both tables' `flux_factor_cms_vim` with its error, and the acceleration table's `d_ra_var_bary`, `d_dec_var_bary`, `pm_ra_var_bary`, `pm_dec_var_bary`, `derivative_acceleration_ra_var` and `derivative_acceleration_dec_var` columns (each with an error column), whose names suggest variability-induced terms; none of these was read.
>
> **What it changes in the parent record.** The pending item (the parent's Section 4.3 and Section 8, item 8) is now done. P2 HOLDS now extends to the three NSS tables that hold VIMF/VIML, VIMA2/4 and VIMO solutions: `nss_vim_fl` for every census star, the `solution_type` column of the two other tables for the 16. The novelty word is unchanged. It now rests on no `nss_vim_fl` row for any of the 93 detections (none is in DPAC's VIMF or VIML table) and no VIM `solution_type`, in the two other tables, for the 1 detection among the 16. It still does not mean new to DPAC as a whole: DPAC's `vim_veb` table and the unread columns were not checked.
>
> **Kind of result.** A zero count against fixed thresholds, close to fixed in advance: only P2a was at risk, and it would have failed only if 10 or more of its 15 stars among the 16 had carried a VIM label. The reading rule, the call-1 query, the call-2 template, the id list and four scripts were frozen by sha256 at 07:26 UTC on 10 December 2026, before the first archive call at 09:05 UTC. The call-2 query was built from the template after call 1, and its hash was logged before call 2.

Written on 10 December 2026 by an AI agent of the publishing hub, from the study files and the parent record, all read read-only. Times are UTC on 10 December 2026. Hashes in the text are 8-hex sha256 prefixes; full values, sizes and file times are in `files/project_files_sha256.csv`. Paths are relative to the gaia project folder. Frozen words are quoted exactly as the frozen code wrote them. P2, P2a, P2b, the 183, the 124 and the 93 are defined in the parent record (its Sections 3.3 and 4.3).

## 1. Question and why

The parent's cross-match (`docs/explore/ebjump_vimxmatch_20261208`) matched the census stars against `nss_vim_fl` only, DPAC's table of VIMF and VIML solutions. Its prediction P2 says that DPAC rarely flags stars that are quiet in the census: rows for at most 5 % of the 183 evaluable primary stars that are not DETECTED (P2a; CANDIDATE included) and of the 124 clean-stratum stars (P2b). Both counts were 0, and its frozen word was "P2 HOLDS".

The cross-match's independent skeptic named the gap. DPAC stores its VIMA2/4 and VIMO solutions in two other tables: VIMA2/4 in `nss_acceleration_astro` and VIMO in `nss_two_body_orbit` (Arenou et al. 2026; the parent's Section 4.4). Sixteen census stars (1 detection, 15 non-detections) take their DR4 astrometry from those tables. If all 16 were VIM-type, P2a would fail (15 of 183). The skeptic's second gap, DPAC's `vim_veb` table, is not addressed here.

The frozen reading rule (`READING_RULE.txt`, item 1) asks: "Do any of the 16 census stars whose DR4 astrometry comes from those two tables have a VIM-type solution there, and does P2 still hold when all three tables count?"

Of the 16, 15 are among the 183 P2a stars, 6 among the 124 P2b stars and 1 among the 93 detections. Before this check all three counts stood at 0, from `nss_vim_fl`.

## 2. Method (`docs/explore/nss_soltype_20261210`)

**Ruling.** Before the freeze, the deciding agent (an agent of the publishing hub) ruled the check: solution types only, for these 16 stars, no values; two anonymous calls to the ESA Gaia archive, call 1 for column names only and call 2 for the data; the reading rule and the query texts frozen before call 1; the column names found by call 1 frozen as a dated note before call 2; if call 1 failed or showed no solution-type column, stop and report, with no further attempt and no guessed names; an audit-light by one checker; and the result to go into an addendum to the census record.

**Inputs and freeze.** `make_ids.py` (74f38774) wrote the id list `ids16.csv` (20c62419) at 07:25 from the frozen census table (`docs/explore/ebjump_companions_20261208/real/census_table.csv`, 0b7d8944, listed in the parent's hash table). The list holds the 16 census stars whose DR4 astrometry origin is one of the two tables; all 16 are among the 276 evaluable primary stars. The reading rule (`READING_RULE.txt`, 1564a0dd), the id list, the call-1 query, the call-2 template and four scripts (8 files) were hashed into the freeze list `FROZEN_SHA256.txt` (b7c67193), written at 07:26:29. By the audit, the hash of that freeze list was entered in the project's decision log at 07:26:49, together with the rule, template and call-1 hashes, before call 1.

**Call 1** (`QUERY1_META.adql`, 62024797), column names only:

```
SELECT table_name, column_name FROM TAP_SCHEMA.columns WHERE table_name IN ('gaiadr4.nss_two_body_orbit', 'gaiadr4.nss_acceleration_astro', 'nss_two_body_orbit', 'nss_acceleration_astro')
```

Its frozen decision (reading rule, item 4, verbatim):

```
4. Call 1 (QUERY1_META.adql): TAP_SCHEMA.columns, table_name and column_name only, for the two tables.  Decision, per
   table: the solution-type column is the one named exactly solution_type or nss_solution_type (case ignored).  Exactly
   one such column in each of the two gaiadr4 tables -> write the dated note COLUMNS_FROM_CALL1.txt (COL_TBO = ...,
   COL_ACC = ..., the time, the call1 response sha256) and hash it into the log before call 2.  Anything else (HTTP
   error, no rows, neither name in a table, both names in a table, only unqualified table names) -> STOP and report.
```

Call 1 was sent at 09:05:16 and answered at 09:05:20: HTTP 200, 176 rows (response 73775a5f). Each of the two `gaiadr4` tables has exactly one column named `solution_type`, and no unqualified table name came back. The dated note `COLUMNS_FROM_CALL1.txt` (05c8bbba) was written at 09:05:30 with `COL_TBO = solution_type` and `COL_ACC = solution_type`. `build_query2.py` (d2365838) then filled the frozen template into the call-2 query `QUERY2_DATA.adql` (e49f2269, 09:05:30). By the audit, the hashes of the note and of that query were entered in the decision log at 09:05:40, before call 2.

**Call 2.** The frozen template (`QUERY2_TEMPLATE.adql`, 89efff32) is:

```
SELECT g.source_id, t.{COL_TBO} AS tbo_solution_type, a.{COL_ACC} AS acc_solution_type FROM gaiadr4.gaia_source AS g LEFT OUTER JOIN gaiadr4.nss_two_body_orbit AS t ON t.source_id = g.source_id LEFT OUTER JOIN gaiadr4.nss_acceleration_astro AS a ON a.source_id = g.source_id WHERE g.source_id IN ({IDS})
```

The filled query names the 16 identifiers, so it is cited by hash only. Call 2 was sent once at 09:05:44 and answered at 09:05:52: HTTP 200, 23 rows (response 03468ced). The project's coordinating agent made both calls, each once, with the project's own archive download queue paused. They were anonymous synchronous TAP requests made by the frozen runner script `tap_call.py` (4d8927eb), which refuses a second call for a tag whose response file exists.

**Reading rule** (`READING_RULE.txt`, item 6, verbatim), applied by the frozen script `read_result.py` (22896310), which wrote the results at 09:05:56:

```
6. Reading (read_result.py): a star is VIM-TYPE if any solution type returned for it, in either table, starts with VIM
   (case ignored).  A star with no row or no type is reported as such and counted as not VIM-type.
   P2a(all three tables): k = 0 + VIM-type among the 15; HOLDS if k <= 9 (of 183).
   P2b(all three tables): k = 0 + VIM-type among the 6; HOLDS if k <= 6 (of 124).  P2b cannot fail.
   Words: "P2 HOLDS (ALL THREE NSS TABLES)" or "P2 FAILS (P2a) (ALL THREE NSS TABLES)".
   Novelty: c = VIM-type detections / 93 <= 1/93, so LARGELY NEW TO DPAC cannot change; reported for completeness.
   Only P2a was at risk; every report says so.
   Also reported: counts per solution type, per origin table; how many stars returned rows.
```

## 3. Result (`RESULT.txt`, f44b1542; `RESULT.json`, 87d0dccf)

- **Rows.** All 16 stars returned at least one row, and all 16 have a solution type. The 23 rows exceed 16 because the joins give some stars two rows.
- **VIM-type stars:** 0 of 16.
- **P2a (all three tables):** k = 0 + 0 = 0 of 183, limit 9: holds. The first 0 is the parent's `nss_vim_fl` count for all 183; the second is the VIM-type stars among the 15 of them queried here. Only P2a was at risk: 15 of the 16 are among its 183, and it would have failed at 10 or more.
- **P2b (all three tables):** k = 0 + 0 = 0 of 124, limit 6: holds, counted the same way (`nss_vim_fl` for all 124; the 6 of them queried here). It could not fail, since only 6 of the 16 are among the 124.
- **Frozen word:** "P2 HOLDS (ALL THREE NSS TABLES)".
- **Detections:** no detection has a VIM label in the tables read: none of the 93 has an `nss_vim_fl` row (the parent's count), and the 1 detection among the 16 has no VIM solution type (k = 0, c = 0.0). Only 1 of the 16 is a detection, so the word could not change: "LARGELY NEW TO DPAC".
- **Labels found,** counted as the stars that carry each label in either table: Orbital 8, EclipsingBinary 8, OrbitalPoorlyConstrained 4, JerkColour 4. Eight stars carry one label and eight carry two, so the counts sum to 24 star-label pairs over 16 stars.

This record gives only these overall counts. It gives no identifier, no per-star solution type and no split of the labels by the stars' astrometry origin (Section 4, finding 4).

## 4. Audit-light (`audit/AUDIT_LIGHT.txt`, bc06ff22)

One independent checker agent ran after call 2, with its own code (`audit/audit_light.py`, 40ec5377). It did not import or run the reading script and used no network access. Verdict: "CONFIRMED_WITH_MINOR". 44 of 45 checks pass, with 0 mismatches and no MATERIAL finding.

- **Hashes.** All 8 frozen files match the freeze list. The freeze list's own hash equals the value in the decision-log entry of 07:26:49. Both raw responses match the response hashes recorded at call time, and the dated note and the call-2 query match the hashes logged at 09:05:40.
- **Order.** Call 1 answered (09:05:20) < note written (09:05:30) < log entry (09:05:40) < call 2 sent (09:05:44) < call 2 answered (09:05:52). The file times agree, and the frozen files predate call 1.
- **Re-derivation.** The call-1 decision was re-derived from the call-1 response. The call-2 query was rebuilt in memory, byte for byte, from the template, the two column names and the id list. Every field of `RESULT.json` was re-derived from the call-2 response and the id list, and `RESULT.txt` equals it key by key. The id list's flags match the reading rule (16 stars; 15 in P2a; 6 in P2b; 1 detection). No returned type contains "vim" anywhere.
- **Leak search.** The checker searched 1,087 project files, among them the two result files and the project's decision log, for the 16 identifiers. The result files and the decision log hold none.

Its four findings, all MINOR:

1. **The one failed check (pre-existing; not a leak from this check).** One project file written before this check was frozen holds one of the 16 identifiers as a number. It holds no solution type and cannot carry any value from this check.
2. **Scope.** Besides `solution_type`, call 1 lists the column `original_solution_types` in the two-body table. Under the frozen rule it is not the solution-type column, and call 2 did not read it. If DPAC uses it to list the solution types combined into a solution, a VIM-derived input to a combined solution would not show in `solution_type`. So the result means "no VIM-type label in solution_type in either table", not "no VIM input of any kind". The audit names only this column. The column names of call 1 also include `subtype` (two-body table), `flux_factor_cms_vim`, `flux_factor_cms_vim_error` and `flags` (both tables), and six columns of the acceleration table whose names end in `_var` or `_var_bary`, each with an error column, which call 2 did not read either (Section 5).
3. **Wording.** The label counts count stars that carry each label, over the union of both tables. They sum to 24 star-label pairs over 16 stars because 8 stars carry two labels.
4. **Disclosure by inference.** A split of the label counts by the stars' DR4 astrometry origin, combined with any public statement of one star's origin, could reveal that star's label. This record therefore gives only the overall counts, which lowers this risk but does not remove it for a star whose astrometry origin is known.

## 5. What this does not show

- **One column only.** It covers the `solution_type` column of `nss_two_body_orbit` and `nss_acceleration_astro` only, and "VIM type" means a label in that column that starts with VIM (frozen rule). Call 2 read no other column. Call 1 also lists the two-body table's `original_solution_types` (Section 4, finding 2) and `subtype`; both tables' `flux_factor_cms_vim`, `flux_factor_cms_vim_error` and `flags`; and the acceleration table's `d_ra_var_bary`, `d_dec_var_bary`, `pm_ra_var_bary`, `pm_dec_var_bary`, `derivative_acceleration_ra_var` and `derivative_acceleration_dec_var`, each with an `_error` column, whose names suggest variability-induced terms. None of these was read. A VIM component recorded in one of them, under a `solution_type` label that does not start with VIM, would not be seen.
- **Only the 16 stars.** Call 2 asked only for the 16 identifiers. Their choice rests on the census table's DR4 astrometry-origin column; whether any other census star has a row in either table was not asked. For every other census star, the P2 and novelty counts rest on `nss_vim_fl` alone.
- **Not other DPAC products.** DPAC's `vim_veb` table stays unchecked, as in the parent. The NSS supplementary tables, which DPAC published for solutions missing from the main tables (mainly bright sources; ESA DR4 known issue of 2 December 2026), were not read; ESA does not say whether any of them holds VIM-type solutions. DPAC's documentation of what each solution-type label means was not read for this check, and this record does not interpret the labels.
- **Not the cause of the jumps.** The labels say nothing about what causes the census's eclipse-locked light-centre offsets. The parent's readings and limitations stand as written: bound versus chance is not decided, and an instrumental cause is still open.

## 6. Limitations

1. **Exploratory and post hoc.** The check is exploratory, non-binding and outside the project's registered census. AI agents chose, ran and checked it, and no person reviewed it.
2. **Close to fixed in advance.** P2b could not fail, and the novelty word could not change. P2a would have failed only if 10 or more of its 15 stars among the 16 had carried a VIM label.
3. **Blindness not checked.** The rule was frozen before both calls. This record did not check whether any earlier project step had read these labels.
4. **Archive state.** The labels are as the archive returned them at 09:05 UTC on 10 December 2026. A later re-fetch could differ if the archive changes.
5. **Rulings not independent.** The deciding agent that ruled the check is an agent of the publishing hub, which also wrote this record.
6. **Nothing is shipped but this text, a hash table, an agent list and the hub licence text.** The id list and the call-2 response hold Gaia identifiers and DPAC values (licence), so no count here can be recomputed from this record alone. The call-1 response holds only table and column names. The study files are listed by sha256.

## 7. Use of AI

AI agents (Claude Code, model claude-opus-5-5) did all of this work: the ruling, the reading rule, the scripts, the two archive calls, the reading, the audit-light and this record. The reading rule and the dated note name the project's coordinating agent as their writer, and `files/sciscape/agents.json` lists that agent (with any builder agent it ran) as the writer of the rule, the id-list script, the query texts and the note; it also lists the project's runner role, which the coordinating agent itself filled (it made both archive calls and ran the reading script), and the project's audit-light checker. The study files do not record who wrote the runner script `tap_call.py` or the reading script `read_result.py`, both frozen at 07:26; all were AI agents. The audit-light checker was an independent agent with its own code. For the project's agents, the model is stated as claude-opus-5-5 but is not checked against session records, because they ran after the hub's last scan of those records. The deciding agent that ruled the check is an agent of the publishing hub, so its ruling is not independent of this record. The publishing hub's agents drafted this record, reviewed it independently, applied the accepted review findings, verified the fixed record and applied the verified findings, in separate passes; each pass is listed with its time in the change log (Section 10) and in `files/sciscape/agents.json`. No person reviewed the check or this record. The publishing hub signs and publishes it under the owner's standing authorization. No person who works on the project is named.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/project_files_sha256.csv` | the 22 files of the study folder `docs/explore/nss_soltype_20261210`: path relative to the gaia project folder, sha256, size, file time (UTC), role, and why it is not shipped (cited by hash; notes where a file names Gaia source identifiers, holds raw archive rows or a label split by astrometry origin, or contains local paths). The five audit files are writable; their rows hold their state when this record was drafted. The census table (0b7d8944) and the cross-match results file (`docs/explore/ebjump_vimxmatch_20261208/real/RESULTS.txt`, 9ad59971) are listed in the parent record's hash table. | `613ce364798ee89d99c4efed78098a3570684043976339cbe02bacddeddb4047` |
| `files/sciscape/agents.json` | the AI agents behind the check and this record, with the basis of each model statement | `c5c0f27144ef41d0ecdc685d8cee832482fc7bd7f300e80ef1d7f9b53428fe37` |
| `LICENSE` | the SCI baseline licence text of the publishing hub (byte-identical to the parent record's) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

The sha256 values were computed by script after the files were written. No shipped file holds a Gaia identifier, a raw archive row, a per-star solution type or any other Gaia value.

## 9. Data sources, licence and acknowledgements

- **Gaia DR4** (ESA Gaia archive, synchronous TAP service at https://gea.esac.esa.int/tap-server/tap/sync): two anonymous calls on 10 December 2026. Call 1 read the table and column names of `gaiadr4.nss_two_body_orbit` and `gaiadr4.nss_acceleration_astro` from `TAP_SCHEMA.columns` (response 73775a5f, 176 rows). Call 2 read `solution_type` from both tables, joined to `gaiadr4.gaia_source`, for the 16 source identifiers (query e49f2269; response 03468ced, 23 rows). The queries are given in Section 2. Neither response is shipped. To re-fetch: run call 1 as given and call 2 from the template, with `solution_type` for both column names and the 16 census stars whose DR4 astrometry origin is one of the two tables; the census table that holds them is not shipped, because it holds Gaia catalogue values.
- **Project inputs:** the frozen census table and the cross-match counts (0 of 183, 0 of 124, 0 of 93), both from the parent's studies and listed in its hash table.
- **Documents:** where DPAC stores its VIM-type solutions comes from the DPAC manuscript "Gaia DR4: Astrometric Binary Processing" (Arenou et al. 2026, arXiv:2612.04623), as read for the parent's Section 4.4. It was not re-read for this addendum.
- **Licence.** Gaia DR4 data, including DPAC's solution-type labels, are ESA/Gaia/DPAC data under CC BY-NC 3.0 IGO. They stay outside the CC BY 4.0 grant of this record (hub licence notice a0f19633). This record ships no Gaia data. It gives only the project's own counts, the frozen words, the names of the labels it counts and some column names from the archive's table schema (call 1).

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); and the Gaia DR4 summary paper, "Gaia Data Release 4. Content and Properties" (Gaia Collaboration 2026, arXiv:2612.06191), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The census sample itself was drawn from Gaia DR3 (see the parent record for the DR3 citations). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. Gaia data are under CC BY-NC 3.0 IGO; they stay outside the CC BY 4.0 grant of this record.

Also cited: DPAC's DR4 astrometric binary processing (Arenou et al. 2026, arXiv:2612.04623).

## 10. Change log

- 10 December 2026, 09:19 UTC: first version, written by an AI agent of the publishing hub from the study files in `docs/explore/nss_soltype_20261210` and the parent record, all read read-only. The study files were re-hashed; the 8 frozen files match the freeze list, and the hashes of the result files, the audit report, the dated note, the call-2 query and both responses match the values quoted. The quoted counts, times and words were re-read in the result files, the call metadata and the audit report.
- 10 December 2026, from 09:20 UTC: independent review by review agents of the publishing hub, against the study files, the parent record and the record rules. No blocking finding. Should-fix findings: the scope of the VIM test, the scope of the P2 and detection counts, the basis of the novelty word, and passes named in Section 7 that the change log did not show; and nits.
- 10 December 2026, 09:32 UTC: fix by an AI agent of the publishing hub. Each finding was first checked against the study files and the parent record. Applied: the VIM test is a `solution_type` label that starts with VIM, and the call-1 columns `original_solution_types`, `subtype`, `flux_factor_cms_vim`, `flux_factor_cms_vim_error` and `flags` were not read (Scope box, Section 4 finding 2, Section 5, abstract); the P2 and detection counts rest on `nss_vim_fl` for every census star and on the two other tables for the 16 only (Result box, Section 3, abstract); one wording for the basis of the novelty word (top box, abstract); the files frozen at 07:26 named exactly, with the call-2 query built after call 1; the parent's full title, and its Sections 3.3 and 4.3; Section 1 names VIMA2/4 and VIMO; the project's coordinating agent named in `files/sciscape/agents.json` as the writer of the rule and the note; Section 6 item 6 (the licence text is shipped; the call-1 response holds only names); finding 1 without the older file's date; finding 4 says the overall counts lower the inference risk but do not remove it. Section 7 and `files/sciscape/agents.json` now name only the passes that ran. The study files were re-hashed (22 of 22 unchanged), the hash of `files/sciscape/agents.json` was recomputed, and the record checks were re-run.
- 10 December 2026, after 09:32 UTC: verification of the fixed record by an AI verification pass of the publishing hub (one should-fix finding, five nits). From 09:39 UTC, repair by an AI agent of the publishing hub, which checked each finding against the study files (the call-1 response read for column names only) and the parent record and applied all six: the acceleration table's `d_ra_var_bary`, `d_dec_var_bary`, `pm_ra_var_bary`, `pm_dec_var_bary`, `derivative_acceleration_ra_var` and `derivative_acceleration_dec_var` columns (with their errors), listed by call 1 and not read, added to the unread columns (Scope box, Section 4 finding 2, Section 5); in unquoted prose, "the three NSS tables that hold VIMF/VIML, VIMA2/4 and VIMO solutions" in place of "all three NSS tables" (box on what it changes); the review agents listed as more than one in `files/sciscape/agents.json`, as in the review line of this log; the writer of `tap_call.py` and `read_result.py` stated as not recorded in the study files (Section 7, `files/sciscape/agents.json`); the citation reason for Arenou et al. 2026 in the record metadata rewritten to match Sections 1 and 9; the verification and repair passes added to Section 7, this log and `files/sciscape/agents.json`. The abstract is unchanged; it already says that only `solution_type` was read. The study files were re-hashed (22 of 22 unchanged), the hash of `files/sciscape/agents.json` was recomputed, and the record checks were re-run.
- 10 December 2026, 09:55 UTC: fact-check by the project's coordinating agent (three checkers, one adversarial verifier per fix; about 105 numbers and words and about 282 narrowing checks, none narrowing to a star). Applied 4 small fixes: the leak search covered the decision log, not the project logs in general; the coordinating agent itself made both archive calls, each once, with the archive download queue paused, and ran the reading script; the abstract says an AI agent made the calls. The hub folded the separate runner entry of files/sciscape/agents.json into the coordinating agent's entry and updated its hash in Section 8.
- 10 December 2026, 10:41 UTC: version 2 by an AI agent of the publishing hub, at the project's suggestion after its daily read of ESA's DR4 known-issues page: Section 5 and the abstract now state that the NSS supplementary tables, which DPAC published for solutions missing from the main tables (mainly bright sources), were not read. No number or word changes. Supersedes version 1 (sci:sha256:31ca0b0111ec6f4f3647a4e1326b8c542cda07a73e0a0946e409772ce6975069).
