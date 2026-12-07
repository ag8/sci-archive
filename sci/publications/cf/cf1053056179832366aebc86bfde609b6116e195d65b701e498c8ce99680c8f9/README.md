# Gaia transit predictor frozen before DR4 matches 28,487 of 28,538 DR4 passes of 277 targets inside its nominal field of view (28,537 with the edge band); redacted code with the cdnstream extractor

> **What this is.** A tools record. It ships redacted copies of two programs from our Gaia DR4 two-clock project and checks the first one on real Gaia DR4 data. (1) `scanlaw` predicts every Gaia field-of-view transit of a star in the DR4 window, 2014-07-25 to 2020-01-20. Up to 2017-05-28 it uses ESA's commanded scan law. After that date it uses its own propagation of the nominal scanning law, fitted to the DR4 pre-release data. It also models which transits lose their astrometry. (2) `cdnstream` is a resumable, checksummed extractor for Gaia bulk files on ESA's content delivery network (CDN). This record is not a detection, a limit or a null. Nothing in it was pre-registered. The per-target predictions were frozen by sha256 in the manifest of our pre-registration (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5), whose signed timestamp is about two hours before DR4 was released (Section 3.3). The DR4 check below was designed after the release and is exploratory.
>
> **Main result.** We checked the 277 targets that have both frozen predictions and DR4 epoch astrometry. Their DR4 files hold 28,538 passes, once records of one source less than 3 s apart are merged. 28,487 of these passes lie within 60 s of a transit predicted inside the nominal field-of-view limits, and 28,537 when the edge band is included. The one left over is at 2019.537, inside the 2019 scanning-law transition. This reproduces the project's earlier count of "28,537 of 28,538 passes" (update #367). The median real-minus-predicted scan angle is +0.0025° up to 2017-05-28 and +0.0021° after it; the largest differences are 0.0048° and 0.0143°. Of the 30,293 transits predicted inside the nominal field of view, 86.8 % are "usable" in the frozen model's sense: a DR4 record with at least one AF centroid, a scan angle and a parallax factor. The frozen loss model expected 84.6 %. Only 79.2 % have a record that DR4's astrometric solution (AGIS) used. The model did not forecast AGIS use; read as such a forecast, it was optimistic. The model has seven empirical loss windows. All seven lie inside the astrometric intervals of DR4's gaia_gap table, and none holds a usable transit. Two of them we had called absent from every published gap list.
>
> **Main caveats.**
> - DR4 now publishes its own commanded scan law for the full 66 months and a table of excluded intervals (gaia_gap). These supersede the predictor and most of the loss model.
> - "Usable" is the frozen model's definition, not AGIS use. All 836 transits that count as usable but lie inside DR4's astrometric gaps fall in the first three 30-day bins of the DR4 window. Without those bins, 87.3 % are usable against 85.1 % expected.
> - We merged records less than 3 s apart into one pass. The project's pre-DR4 rule (less than 1 ms) leaves 194 passes with two records on DR4. We chose the 3 s rule after seeing DR4 data.
> - One project claim narrows under checking: "cdnstream's DR3 output is bit-identical to an independent extraction". In fact, for the 4,508 sources that the project's archive tool had extracted independently, the values are identical (11,305,104 values), compared with a separate parser. Byte identity holds only against cdnstream's own earlier outputs.
> - On this record's copy, cdnstream's tests give 56 passed, 2 failed, 7 skipped.
>   - One failure needs an ESA test file that we do not ship; with the file present, that test passes.
>   - The other, a timing test of the data-connection ramp, also fails on the project's original file. The project's notes call it load-dependent and not caused by the 2026-11-24 changes. The project's own full run gave 64 of 65.
> - cdnstream's DR4 support was tested only on synthetic file trees in the DR4 layout.
> - The shipped code differs from the project's originals only in the redacted lines (Section 8.2). The originals are identified by sha256.

Written 2026-12-07 by an AI agent (Claude Code) of the project's publishing hub, and revised the same day after an independent review (Section 5). It worked from the project's code, reports and DR4 data files, which it read without changing them. No person reviewed this record. The project's two-clock package is described in a separate record drafted in parallel (`gaia-twoclock-package` (published as sci:sha256:d4603e7861a399311a18f43d69e510e76e8a1f083ca992420cd5f00b90e23201)); this record does not repeat it.

## 1. Question

The project wrote two tools before Gaia DR4:

- a transit predictor with a model of lost transits;
- a bulk-data extractor.

This record asks three questions:

1. Did the predictor and its loss model hold up on real DR4 epoch astrometry?
2. What do the two tools do, and how well were they tested?
3. Which of the project's claims about them survive checking?

## 2. Data

This record ships no Gaia row and no ESA file. Its tables hold counts and fractions pooled over all 277 targets, plus the project's own fitted parameters. One shipped project file carries two ESA transit times (Section 8.2). The work used the following inputs, which stay in the project:

- **Frozen predictions.** 281 per-target CSV files of predicted transits. These are the project's own computed values, made on 20-21 November 2026. Each file is named by the target's Gaia DR3 source_id. The pre-registration manifest freezes all 281 by sha256 (Section 3.3). 4 of the 281 DR3 source_ids are not in the project's DR3-to-DR4 id map, which covers the 403 DR3 ids of the project's 4 December fetch; they were not in that fetch. That fetch took the 267 targets, 126 release-day controls and 10 supplementary controls. The 4 are the second DR3 sources of three resolved pairs and one blend, named only in the notes of four diagnostic controls whose own source_ids were fetched. So 277 targets enter the DR4 check. For 5 of the 277, the id map chose the DR4 source as the nearest of several candidates (flag `nearest_of_several`); the other 272 are flagged `probable_match`.
- **DR4 epoch astrometry.** The project fetched the Gaia DataLink epoch astrometry (EPOCH_ASTROMETRY, DATAMODEL_GAIA) of 402 sources on 4 December 2026. Its registered deviation R-1 then split these responses into one file per source (file times 2026-12-07 05:52 UTC). The project's log calls this a "byte-preserving split" in which each split file equals the archive's rows cell by cell; the file bytes differ from the DataLink responses. A check of all 277 against the 4 December responses found the same columns and field metadata and all 29,718 rows (1,099,566 cells) equal. We read the 277 per-source files of these targets.
- **DR4 gaia_gap table.** All 30,162 rows, of which 424 are astrometric (`processing_module` = ASTRO). ESA's data model describes the table as listing "all time intervals excluded from the astrometric, photometric and/or spectroscopic data processing".
- **ESA's Gaia EDR3 commanded scan law (CSL).** It covers 2014-07-25 to 2017-05-28. The predictor uses it, and we use it to convert gaia_gap times. The shipped script `fetch_csl.sh` downloads it from ESA.
- **Gap lists and Gaia's trajectory from the `scanninglaw` package.** The package is GPLv2. The predictor reads the DR3 and DR2-era gap lists from it, and a JPL Horizons trajectory of Gaia (file `horizons_results_gaia.txt`), which gives the parallax factors and barycentric corrections.
- **Gaia DR4 pre-release epoch astrometry of 12 sources.** ESA published these in June 2026. The project used them to fit and validate the predictor.
- **Gaia DR3 bulk files from ESA's CDN.** The project's cdnstream v1 rehearsal and v2 regression read them. The shipped tests use only a local mock CDN, synthetic trees and, in one test, ESA's pre-release file.

## 3. Methods

### 3.1 The predictor (`scanlaw`)

`src/geometry.py: predict_transits()` takes a star's position, proper motion and parallax. It returns every transit through either field of view (FoV) between 2014-07-25 and 2020-01-20. Each transit row gives:

- the time in the DR4 `obs_time_tcb` convention (the AF5 CCD; TCB at Gaia, in ns since 2010.0);
- the FoV and the CCD row;
- the scan position angle;
- the along-scan parallax factor;
- the barycentric correction;
- `p_in_fov`, which is below 1 in an edge band at the across-scan limits.

The attitude comes from two sources.

- **To 2017-05-28: ESA's CSL.** `scripts/fetch_csl.sh` and `scripts/convert_csl.py` fetch it and cache it.
- **After 2017-05-28: `src/nsl.py`.** It propagates the nominal scanning law. Its parameters are fitted in 8 time segments (`out/nsl_params.json`). The first segment is fitted to the last months of the CSL plus pre-release transits. The others are fitted to the transits of the 12 pre-release sources alone. The last segment starts after the 2019-07-16 eclipse-avoidance manoeuvre.

The project's report gives the timing rules. For G > 12.3 the AF5 time is the FoV-centre crossing minus 12.00 s. In `transit_id`, bit 15 is the FoV (0 = preceding) and bits 12-14 are the CCD row.

### 3.2 The loss model

`src/gaps.py` gives each predicted transit two probabilities:

- `p_unusable`: the transit has no usable astrometry, because no record exists or the record has no centroid, scan angle or parallax factor;
- `p_absent`: no record exists.

The values come from these sources (`out/validation/loss_model_params.json` and `dr4_astrometry_gaps.csv`):

- **DR3 astrometric gap list** (Lindegren et al. 2021): p_unusable 1.0.
- **DR2-era gap list:** 0.9 for persistent on-board events, 0.3 for ground-processing events.
- **Seven empirical windows found in the 12 pre-release sources:** cores with p_unusable 1.0, or 0.7 for regional or single-source cores, plus uncertain margins at 0.3.
- **The 2019 scanning-law transition:** 0.5.
- **Elsewhere, a baseline:** p_unusable 0.1008 and p_absent 0.0557. These are out-of-sample rates from a leave-one-source-out test; the in-sample rate is 0.064.

"Usable" here means a record with astrometric content. It does not ask whether DR4's astrometric solution (AGIS) used the record.

### 3.3 What was frozen, and when

- **Frozen by hash before DR4:** the 281 prediction files and the 5 library files under `src/` (Section 8.3).
  - Their sha256 are in the pre-registration manifest (`prereg/manifest.json`, sha256 436c5345595c3a80e5daa1214e85e67e3066c4dd440ae64c1875fdd9ae5c2b04). Its `created_utc` field, 2026-11-22T14:51:14Z, was written by the project itself.
  - The public proof is the pre-registration record de487d9a. Its manifest reading copy (`files/v1.6/manifest.REDACTED.json`) lists the same sha256 for all 286 files. The record carries a FreeTSA timestamp of 2026-12-02T08:58:21Z, about two hours before DR4 opened at 11:00 UTC.
  - The model expectations compared below are the `p_unusable` and `p_absent` columns of these hash-frozen prediction files.
- **Made before DR4, dated by file times only (20 November 2026):** the loss-model files `dr4_astrometry_gaps.csv` and `loss_model_params.json`, and `nsl_params.json`. They are not in the manifest. The re-check reads the window edges from `dr4_astrometry_gaps.csv`.
- **Fixed before DR4 but not registered:** the record time, the "has astrometry" test and the 60 s match below. They come unchanged from the project's pre-DR4 code: the record time and the "has astrometry" test from the hash-frozen `src/prerelease.py`, and the 60 s match from the validation script `validate_usable.py`, which is not in the manifest.
- **Chosen by us on 7 December 2026:** the comparison classes, the gaia_gap comparison and the 3 s duplicate rule. By then DR4 data were public, and the project had already taken a first look at them (update #367). We replaced the pre-DR4 1 ms duplicate rule with 3 s after an independent review of this draft found that 1 ms leaves pairs of records of one pass (Section 3.4).

### 3.4 The DR4 re-check (`files/revalidate_dr4.py`, written for this record)

For each target, the script does the following.

1. **Read the DR4 epoch-astrometry records.** A record's time is its AF5 `obs_time_tcb`, or else the mean over AF CCDs that have a time. A record "has astrometry" if it has at least one AF centroid, a finite parallax factor and a finite scan angle.
2. **Merge the records of one pass.** Records of one source whose times differ by less than 3 s are one pass. One record is kept: the one used by AGIS, then the one with more AF centroids. The project's pre-DR4 check used 1 ms. On DR4 that rule leaves 194 passes with two records 1 ms to 2.14 s apart (190 of them less than 0.1 s apart). In the frozen predictions, transits of one source are at least 106.6 min apart, so no two real passes merge.
3. **Classify each nominal predicted transit** (`p_in_fov` ≥ 0.5):
   - usable, if a pass within 60 s has astrometry;
   - masked, if a pass exists within 60 s but has no astrometry;
   - absent, if no pass exists within 60 s.
4. **Compare with the model.** Observed counts are set against the model's expected counts in six classes. Each class is a set of transits that the frozen model treats alike (Section 4.2). We also count the transits whose kept record was used by AGIS (at least one along-scan observation with `used_by_agis_al`).
5. **Test the transits against the gaia_gap ASTRO intervals.** Their times are in OBMT. We convert them with the same relation the loss model uses: ESA's CSL inside its range, and outside it the linear relation of Lindegren et al. (2016, as named in the code) with a continuity offset. With the linear relation alone, all outputs are the same; at the gap edges the two relations differ by 0.3 to 1.6 s. The field `obmt_conversion` in the JSON records the choice (`csl`).
6. **Measure geometry residuals.** For each predicted transit with a pass within 60 s we take real minus predicted values of time, scan angle, parallax factor and barycentric correction. Scan-angle and parallax-factor statistics use only passes that have those values. We also decode the FoV and CCD row from `transit_id`.

The script writes only aggregate statistics: `revalidation_summary.json`, `usable_by_month.csv` and `window_checks.csv`. It prints the epoch of each unmatched pass to its log only. We ran it with `--csl-npz` in the project's Python environment (Python 3.12.15, astropy 8.0.3, numpy 2.5.5, pandas 2.3.3, as recorded in the JSON).

### 3.5 cdnstream

`cdnstream.py` has these commands: `ls`, `discover`, `plan`, `run`, `merge`, `status` and `bench`.

- **Discovery.** It lists a bulk product on ESA's CDN through the storage listing, an HTML index or the `_MD5SUM.txt` file. It maps each file to the HEALPix range or region it holds.
- **Selection.** It keeps the files that hold wanted source ids.
- **Download.** It streams them over HTTPS and checks the MD5, or a single-part ETag when there is no MD5. A dropped connection resumes with an HTTP Range request.
- **Output.** It writes the matching rows to Parquet with exact int64 ids.
- **Parquet input.** For DR4-style Parquet input, it can fetch only the selected row groups by Range requests.
- **Request rules for listings.** A `ListGovernor` limits listing requests: one at a time, at least 2 s apart, at most 15 per pass, and a stop rule after repeated 429 or 503 answers. These rules were added on 2026-11-24.
- **Bulk reads.** They use at most 6 connections, ramped up one at a time.

The tests run against a local mock CDN (`scripts/serve_tree.py`) and synthetic DR4-layout trees (`scripts/build_dr4_tree.py`). `reader.py` loads merged outputs.

### 3.6 Our reproduction of the shipped copies

We ran the redacted `scanlaw` copy in a fresh folder. For two targets we regenerated the frozen predictions and compared them byte for byte:

- TGV-62 (Gaia DR3 5333374492778342400), 115 rows;
- Gaia DR3 1383708278019279616, 104 rows.

Starting from the converted CSL alone, we also rebuilt the post-2017 attitude cache. It was byte-identical to the project's cache.

We ran the redacted cdnstream copy's full test suite (65 tests) with pytest 9.2.0 and pyarrow 26.0.1. We then ran two tests on their own:

- the pre-release fixture test, with ESA's fixture file present;
- the ramp timing test, repeatedly, and once on the project's original files.

## 4. Results

### 4.1 Before DR4: the project's own validation (wp_scanlaw report, 20 November 2026)

| check | result |
|---|---|
| DR4 pre-release, 12 sources: 1008 records = 984 distinct transits (24 duplicate records of bright stars) | 983 of 984 predicted inside the nominal limits; 984 of 984 with the edge band. The earlier "1008/1008" used a ±0.6° window and counted duplicates. |
| scan angle, real minus predicted | CSL era +0.0026° offset, 0.0008° scatter, max 0.0043°; after 2017.4 +0.0024 ± 0.0025°, max 0.011° |
| out of sample: post-2017 attitude refitted without 4 sources | 148 of 148 of their transits matched; scan angle ≤ 0.012°; parallax-factor rms 5.5e-5 |
| DR3 epoch photometry | 4756 of 4756 transits (partly by construction: the AC limits are the extremes of these transits, widened by 0.0003°) |
| pre-release status of 1053 predicted transits | usable 888 (84.3 %), present without astrometry 95 (9.0 %), absent 70 (6.6 %); per-source unusable fraction 15.6 ± 2.1 % |

In the pre-release data the post-2017 attitude is fitted to the same 12 sources it is tested on. Only the leave-4-out test was out of sample. DR4 is out of sample for the post-2017 attitude: none of the 12 pre-release sources is among the 277 targets. It is not fully out of sample for the field-of-view limits. The nominal across-scan limits are the extremes of the DR3 transits of 87 of the 277 targets, and all 4,872 DR4 passes of those 87 targets before 2017-05-28 fall inside them, partly by construction. Leaving those 4,872 passes out, 23,615 of 23,665 matched passes (99.8 %) lie within 60 s of a nominal predicted transit.

### 4.2 On real DR4 data (277 targets; `files/revalidation_summary.json`)

**Matching.**

- The 277 files hold 29,718 records. 1,180 are duplicates within a pass, leaving 28,538 passes. The pre-DR4 1 ms rule would have removed only 986 records and counted 28,732.
- 28,487 of the 28,538 passes lie within 60 s of a nominal predicted transit, and 28,537 within 60 s of any predicted row. The unmatched pass is at 2019.537 (time of the DR4 record, in Julian years), inside the 2019 transition window.
- 28,537 predicted rows have a pass within 60 s (28,487 of them nominal). Together with the one unmatched pass, this reproduces update #367's "28,537 of 28,538 passes". That first look merged records less than 60 s apart instead of 3 s; on these data both rules give the same 28,538 passes (the largest spread inside a pass is 2.14 s).
- 2,199 of the 28,538 passes (7.7 %) carry no astrometry.

**Status of the 30,293 nominal predicted transits.**

| | usable | masked | absent |
|---|---|---|---|
| observed | 26,291 (86.79 %) | 2,196 (7.25 %) | 1,806 (5.96 %) |
| frozen model, expected | 25,613.5 (84.55 %) | | expected present 27,830.1 (91.87 %); observed present 28,487 (94.04 %) |

- **AGIS use.** 23,998 of the 30,293 (79.22 %) have a kept record that AGIS used. The frozen model has no AGIS term; its 84.55 % is a forecast of "usable" only.
- **The first three months.** The first three 30-day bins of the DR4 window hold 1,132 nominal transits. All of them lie inside two gaia_gap ASTRO intervals, labelled "EPSL and contamination period" and "Decontamination #4". All 836 transits that count as usable but lie inside DR4 ASTRO gaps are in these bins, and AGIS used none of them. Without these bins (29,161 transits): usable 87.3 % against 85.1 % expected, still 2.2 points; AGIS-used 82.3 %.
- **By attitude source.** 84.05 % of the 15,431 transits in the CSL era are usable, and 89.64 % of the 14,862 after 2017-05-28.
- **Per source.** The mean unusable fraction is 0.1324 (standard error 0.0026; 10th-90th percentile 0.082-0.184). Before DR4 it was 15.6 ± 2.1 %.

**Calibration by class** (observed against expected counts; "in gaps" = predicted times inside DR4 gaia_gap ASTRO intervals):

| class | n | usable obs / exp | present obs / exp | in DR4 ASTRO gaps |
|---|---|---|---|---|
| DR3 gap list | 1039 | 0 / 0.00 | 870 / 531.14 | 1039 |
| empirical window, core (p_unusable 1.0) | 107 | 0 / 0.00 | 85 / 74.57 | 107 |
| empirical window, uncertain (margins at 0.3; regional and single-source cores at 0.7) | 1373 | 944 / 823.93 | 1227 / 1177.99 | 378 |
| 2019 transition | 168 | 116 / 75.02 | 146 / 78.78 | 44 |
| DR2-era list only | 119 | 84 / 68.13 | 93 / 85.00 | 27 |
| baseline | 27,487 | 25,147 / 24,646.45 | 26,066 / 25,882.61 | 1938 |

- **What the classes show.**
  - The model's certain losses hold: 0 usable transits in the DR3-list and full-core classes.
  - Under the frozen "usable" definition, its partial losses are too pessimistic:
    - the baseline unusable fraction is 0.0851 observed against 0.1033 expected;
    - the uncertain-window class gives 0.3125 against 0.3999;
    - the transition class gives 0.3095 against 0.5535.
  - Absences in the DR3-list class are overestimated (16 % observed against 49 % expected).
- **The core-class count.** The full-core class holds the 107 transits of the four cores with p_unusable 1.0. The 105 transits of the three regional and single-source cores (p_unusable 0.7) are in the uncertain class. Together they make the 212 transits of the seven cores below.

**The seven empirical windows against DR4 gaia_gap** (`files/window_checks.csv`):

| window (Julian year) | kind | model p_unusable | predicted transits (sources) | usable / masked / absent | fraction of window inside DR4 ASTRO gaps |
|---|---|---|---|---|---|
| 2014.9606-2014.9644 | core | 1.0 | 29 (8) | 0 / 26 / 3 | 1.0 |
| 2015.0769-2015.0845 | core | 1.0 | 38 (27) | 0 / 38 / 0 | 1.0 |
| 2015.8490-2015.8516 | core | 1.0 | 15 (11) | 0 / 12 / 3 | 1.0 |
| 2016.6143-2016.6193 | regional core | 0.7 | 45 (16) | 0 / 41 / 4 | 1.0 |
| 2018.1535-2018.1656 | core | 1.0 | 25 (17) | 0 / 9 / 16 | 1.0 |
| 2018.4628-2018.4704 | regional core | 0.7 | 40 (24) | 0 / 36 / 4 | 1.0 |
| 2019.1539-2019.1608 | single-source core | 0.7 | 20 (12) | 0 / 18 / 2 | 1.0 |
| 2019.5364-2019.5696 | transition | 0.5 | 168 (99) | 116 / 30 / 22 | 0.3198 |

The transition window's edges are the times of the last and first ESA DR4 pre-release transits around the 2019 scanning-law change (Section 8.2). The other edges are the project's own predicted transit times and DR3 gap-list ends.

- **The seven windows.** All seven hold 212 predicted transits and 0 usable ones. In the pre-release data the window at 2018.153-2018.166 was "new, not in any list", and the one at 2018.463 was not in any list either. Both are fully covered by DR4's gaia_gap. So the claim "in no published gap list" is out of date since DR4.
- **The gap table and the losses.** We counted the 29,254 nominal transits outside the DR3 list.
  - DR4 ASTRO gaps cover 2,494 of them (8.5 %), and hold 1,658 of their 2,963 unusable transits (56 %).
  - 836 transits inside the gaps count as usable, but AGIS used none of them.
  - Of the 26,760 outside the gaps, 25,455 are usable (unusable fraction 0.0488) and 23,998 have a record that AGIS used.
  - This is consistent with our OBMT-to-TCB conversion at the day scale of the gap edges. It cannot test the conversion to the second.

**Geometry, real minus predicted** (predicted transits with a DR4 pass within 60 s; out of sample for the attitude):

| | to 2017-05-28 (CSL) | after (fitted propagation) |
|---|---|---|
| n (time and barycentric correction) | 14,569 | 13,968 |
| n with a finite scan angle / parallax factor | 12,974 / 12,986 | 13,364 / 13,378 |
| time, median (5-95 %) | -0.0049 s (-0.386 to +0.540 s) | -0.0066 s (-0.375 to +0.599 s) |
| scan angle, median (5-95 %) | +0.00252° (+0.00080 to +0.00399°) | +0.00213° (-0.00366 to +0.00838°) |
| scan angle, largest absolute value | 0.00481° | 0.01431° |
| along-scan parallax factor, rms | 4.56e-5 | 6.51e-5 |
| barycentric correction, rms | 0.61 ms | 0.62 ms |

- **FoV.** Decoded from `transit_id` bit 15, it agrees with the prediction for 28,537 of 28,537 matched transits.
- **CCD row.** Decoded from bits 12-14, it agrees exactly for 28,370 and within one row for all 28,537.

### 4.3 Month by month

`files/usable_by_month.png` and `files/usable_by_month.csv` show the share of "usable" transits (frozen definition) in 68 bins of 30 days. The CSV also gives the count with an AGIS-used record.

- **Bins mostly outside DR4 ASTRO gaps.** In the 63 bins where at most half of the predicted transits fall inside the gaps, the pooled usable share is 0.8875. The model expected 0.8591. The rms difference per bin is 0.081.
- **Bins the model misses.** The five largest shortfalls are episodes that DR4's gap table partly covers:
  - 2017.43 (observed 0.447, model 0.895; 52 % of transits in gaps);
  - 2016.37 (0.592 against 0.844; 36 % in gaps);
  - 2016.94 (0.614 against 0.848; 35 % in gaps);
  - 2014.80 (0.506 against 0.728; 46 % in gaps);
  - 2019.24 (0.719 against 0.897; 25 % in gaps).
- **The first three bins** (grey at the left of the figure) show 92 %, 94 % and 35 % "usable", but they lie wholly inside DR4 ASTRO gaps, and AGIS used none of these records (Section 4.2).

![Share of predicted transits with a DR4 record with centroids, scan angle and parallax factor, by month](files/usable_by_month.png)

### 4.4 cdnstream

- **Values against the project's archive tool** (project report, v1). For the 4,508 sources that the project's archive tool had extracted independently, cdnstream's DR3 epoch-photometry values are identical: 11,305,104 values, 0 differences. The comparison used a separate parser (the csv module and json, with no pyarrow). These sources are a small part of what cdnstream extracted; for example, it delivered 2,184,477 eclipsing-binary light curves.
- **Byte identity against its own earlier outputs** (v2, 21 November 2026; `out/dr3_regression_v2.json`). After the v2 changes, 18 of 18 re-extracted Parquet outputs were byte-identical to cdnstream's own rehearsal outputs: 3 streamed from the real CDN, 5 read from local files, 5 through a local HTTP server, and 5 made with the v1 code as a control. On DR3 the ETag equals the MD5 for all 8,612 single-part files of the products checked.
- **Tests** (v2). 58 of 58 passed: 27 cdnstream tests and 31 tests of a separate archive tool that are not shipped here.
- **The project's full run of the shipped version** (`ops/cdn_route/CDNSTREAM_ETIQUETTE.txt`, 24 November 2026). Of 65 tests (5 v1, 15 v2, 7 v3 and 38 v4), 64 passed and 1 failed: the ramp timing test below.
- **DR4 layout.** It was tested only on synthetic trees built from ESA's technical note. There, a dry run of the release-day script (`release_day.sh --dry-run`, v2 report of 21 November 2026) found 10,312 of 10,312 sources and 548,970 of 548,970 rows.
- **Our run of the shipped copy.** Of 65 tests (the v1-v3 tests plus 38 added with the 2026-11-24 listing rules):
  - 56 passed, 2 failed and 7 were skipped.
  - The 7 skipped tests need the release-day runner, which is not shipped.
  - `test_prerelease_fixture_parquet_and_csv` fails only because ESA's pre-release file is not shipped; it passed with that file present.
  - `test_ramp_and_throttle_stepdown` (a v3 test) failed in all four runs on this copy: the maximum number of connections in flight was 2, and the test expects at least 3. It also failed on the project's unredacted original. The project's notes (`ops/cdn_route/CDNSTREAM_ETIQUETTE.txt`) call it a load-dependent timing test of the data-connection ramp. It failed 2 of 2 runs on the code before the 2026-11-24 changes and passed 3 of 5 runs after them, so it is not caused by those changes.

## 5. Controls and checks

- **The project's adversarial review of `scanlaw`** (independent AI agent, 2026-11-20). It re-derived the geometry and passed it. It found no critical issue and six major ones:
  - "present" was being treated as "usable";
  - the meaning of the DR3 gap list was wrong;
  - the empirical windows had the wrong size;
  - duplicate records of bright stars were missed;
  - a forecast tool ignored the delivered files;
  - the release-day refit depended on a cache that was not backed up.

  The project's report answers each one: five fixed, and the duplicates documented, with helper functions to remove them. The usable-versus-present split and the out-of-sample baseline both come from this review.
- **The project's adversarial reviews of cdnstream** (independent AI agents).
  - The first review found a critical row-per-transit bug and three major issues. The v2 report says all were fixed.
  - The second review found that the DR4-layout extraction was exact and the DR3 path unchanged. It also re-extracted 10 random DR3 files. They were data-identical but not byte-identical, because it used pyarrow 19.0.1 where the rehearsal used 26.0.1. It listed three major operational issues. Only the first concerns `cdnstream.py`: killing only the main process left its workers downloading. The shipped version adds a fix, a per-run lock with workers that exit when the main process dies. The other two issues are in the project's DataLink queue, which is not shipped. No independent check of these fixes is on file. The 2026-11-24 listing rules were tested only on the local mock CDN. On the real CDN they have run only for one-page presence listings (110 requests from 1 to 7 December, all answered 200), so their budget and throttle paths are untested there.
- **The hub's check of the claims** (independent AI agent, 7 December 2026). Its verdict was to hold the record for an owner decision on code release. It asked for these corrections, which this record adopts:
  - 983 or 984 of 984 distinct transits, not "1008/1008";
  - 148 of 148 as the only out-of-sample pre-release test;
  - drop "in no published list" unless checked against gaia_gap;
  - call the tools superseded by DR4's tables;
  - describe cdnstream as tested on DR3 and on synthetic DR4 trees only, with its open operational issues.

  It also asked that a code record be the code release that de487d9a promises. This record is deliberately not that release: it ships redacted copies of a subset. Under de487d9a (its Section 7), the unchanged originals that hold no account identifiers remain due by 1 January 2027. This record ships code under the owner's standing instruction of 2 December 2026, which leaves publication decisions on public material to the publishing hub and reserves for the owner confidential projects, owner-only folders, credentials and account identifiers, and spending. The shipped copies hold no account identifier (Section 8.2).
- **Independent review of this draft** (two AI agents, 7 December 2026). They re-ran the DR4 re-check read-only. They found that the 1 ms duplicate rule left 194 passes with two records, which inflated the record count (28,732) and hid that our recount reproduces update #367; that "usable" needed to be set against AGIS use; and several errors of wording and provenance. This version adopts their corrections: the 3 s rule, the AGIS fractions, the description of the per-source files, the project's diagnosis of the ramp test, the JPL Horizons acknowledgement and the disclosure in Section 8.2.
- **This record's checks** (Sections 3.4, 3.6 and 4.2-4.4). They are the DR4 re-check, the byte-for-byte reproduction of two frozen prediction files from the shipped copy, and the test run of the shipped cdnstream. They are not independent of the hub agent that wrote this record.

## 6. Limitations

- **Superseded.** DR4 publishes `commanded_scan_law`, which ESA describes as "a representation of the Gaia scanning law over the 66 month time period covered by the Gaia Data Release 4", and `gaia_gap`. For DR4 work these are the better sources. The predictor remains useful for checking or simulating, and as a record of what was frozen.
- **Loss model.**
  - It was calibrated on 12 sources. Under its own "usable" definition it is pessimistic for partial losses (Section 4.2). Read as a forecast of AGIS use, it is optimistic (79.2 % used against 84.6 % expected).
  - It misses loss episodes where none of the 12 sources had a transit.
  - We did not refit it.
- **DR4 re-check.**
  - It covers only the 277 project targets, which are not a random sample of the sky.
  - Its classes, the gap-table comparison and the 3 s duplicate rule were chosen after DR4 data were public. With the pre-DR4 1 ms rule the status counts are the same; the AGIS-used count is 23,964 instead of 23,998.
  - The pre-release result "DR3 `g_transit_time` = DR4 `obs_time_tcb` + barycentric correction" was not re-checked on DR4.
- **cdnstream.**
  - One timing test fails on both this copy and the original.
  - It was not run on the real DR4 bulk files in this record. We found no file showing such a run.
  - The DataLink queue issues found in review are in code that is not shipped.
  - Range reads of Parquet files without page checksums cannot detect corruption at rest. The project documents this.
  - The project lists other data-access results with cdnstream that this record does not cover: a sha256 manifest of its DR3 cache (10,550 files), CDN rows that match DataLink (75/75 XP, 245/245 epoch photometry), a note on DataLink HTTP 500 answers, and a TeX licence scanner.
- **Shipped code is not the frozen code.** The shipped copies differ from the originals in the redacted lines listed in Section 8.2. The 5 frozen library files match the manifest; their sha256 are in `files/project_files_sha256.csv`. The release-day runner, the cloud and benchmark scripts, and the project's id lists are not shipped (Section 8.3).

## 7. What is new and what is not

- **Not new.**
  - Gaia scanning-law tools exist. The `scanninglaw` package covers DR2 and EDR3 up to 2017-05-28.
  - ESA's GOST service forecasts Gaia observations, including after 2017. The project did not use GOST (its requests were refused), and we did not compare with it.
  - ESA's DR4 tables now give the scan law and the gaps for the whole DR4 span.
  - Bulk-download tools for Gaia exist; we did not survey them.
- **New here, as far as the project's files show.**
  - A reconstruction of the post-2017 attitude fitted to observed pre-release transits, whose per-target predictions were frozen by hash before DR4 (its parameter file `nsl_params.json` is dated by file time only), checked against DR4.
  - A quantified check of that predictor against DR4, out of sample except for the field-of-view limits before 2017-05-28 (Section 4.1).
  - A check of a pre-DR4 loss model against DR4's gaia_gap table.
- **Novelty is low.** This is engineering. We did not search the literature for other post-2017 scan-law reconstructions.

## 8. Files

### 8.1 Shipped files

sha256 written by script (`sha256sum`).

| file | bytes | what it is | sha256 |
|---|---|---|---|
| `LICENSE` | 22183 | SCI baseline licence (text and data CC BY 4.0; code under files/ MIT); exact copy | 8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478 |
| `files/code/cdnstream/cdnstream.py` | 145016 | the bulk extractor (redacted copy) | 4fd407649f92af0f197c13a4666bc82f13eaddfccc2835fe71bcf048283a82cf |
| `files/code/cdnstream/products.json` | 2732 | per-release product paths on the CDN (DR4 entries were guesses before release; exact copy) | 3b0e75ab12817d0304e85730af23a65c4fbc7959f613e0820550bd43a15ca37b |
| `files/code/cdnstream/reader.py` | 3805 | loads merged cdnstream outputs (redacted copy) | ad0077ecf8e56babdbe39f5fe699883ffc1ae5d520a5c8f796f65ad9500a5ce1 |
| `files/code/cdnstream/scripts/build_dr4_tree.py` | 18182 | builds synthetic DR4-layout test trees (redacted copy) | 75b73ee03d50e401a80734b429467958ee755e253d7948a82cfea823baf336f2 |
| `files/code/cdnstream/scripts/serve_tree.py` | 14704 | local mock CDN for the tests (redacted copy) | 834a52214d0bd67d1aab2db1a15a72cc967385766a24dd76b0817c180203ee88 |
| `files/code/cdnstream/tests/test_cdnstream.py` | 9033 | v1 tests (exact copy) | 51167a1377ed5ef230d835d600555e5f64af02442f53cfd49b88b4226c05044e |
| `files/code/cdnstream/tests/test_cdnstream_v2.py` | 31043 | v2 tests (exact copy) | 8305ecf1e46c681b5573bc22c3bcc87e2ee087fa2214876651deefe2b944e60a |
| `files/code/cdnstream/tests/test_cdnstream_v3.py` | 14548 | v3 tests (exact copy) | e1282ae5e02b4676ebe6d704a53582a3608d78647faf532ff3e541cf53974e98 |
| `files/code/cdnstream/tests/test_cdnstream_v4_etiquette.py` | 30704 | tests of the 2026-11-24 listing rules (redacted copy) | 4c93021afaacfae5f0bd618f5d878b8bf7d6e279178c2563771edc3851ecd043 |
| `files/code/scanlaw/out/nsl_params.json` | 2851 | fitted parameters of the 8 propagation segments (own values; exact copy) | 635c0f310e330926675379825ba4442f3f9c62dabc85166e49e97c67a7d7a124 |
| `files/code/scanlaw/out/validation/dr4_astrometry_gaps.csv` | 4114 | frozen empirical loss windows (own values, except two ESA pre-release transit times in the transition row, Section 8.2; exact copy) | 643bde4441821b17e97991f456fb91322245f4a0e19cdd2e8cfb43a90493e5fc |
| `files/code/scanlaw/out/validation/loss_model_params.json` | 1325 | frozen loss-model probabilities (own values; exact copy) | cf2a2ab3d1c820c67c50bc4d7741650710e141726f09bff6c8b16b0dad86ebbd |
| `files/code/scanlaw/scripts/convert_csl.py` | 1063 | converts the fetched scan law into the time-sorted cache (redacted copy) | d1eb398e4070604e823697fab0d1fc37bbc301d88fa66881904236223abed276 |
| `files/code/scanlaw/scripts/fetch_csl.sh` | 1518 | fetches ESA's commanded scan law from ESA and checks its MD5 (redacted copy, partly rewritten) | bbf1331c5c44814faf2d2153d1846bb167e4201fa48eb7fdbd9576f2bcdd8c70 |
| `files/code/scanlaw/src/gaps.py` | 8393 | loss model: gap lists, empirical windows, OBMT-to-TCB (redacted copy) | 8d11da89a98e0fbd83e42c6174fa8584b41e0aaf0a4df5dba75dc9aff67dd5ae |
| `files/code/scanlaw/src/geometry.py` | 21697 | predictor: transits, times, scan angle, parallax factor, edge model (redacted copy) | 669a4e784a692da7a2fe37fa6e7b669ee533b743e7829772fcc6c9bababf16db |
| `files/code/scanlaw/src/nsl.py` | 10046 | nominal-scanning-law propagation after 2017-05-28 (exact copy) | 491c62f380f456f694a93c12d0706ba956792d5087c6ea7add8a62941303dd89 |
| `files/code/scanlaw/src/prerelease.py` | 6435 | loader and duplicate helpers for ESA DR4 pre-release epoch astrometry (redacted copy; the data are not shipped) | af2f09cac0d8ecd862e10825c4e4d1b619e82ecc5656ce0352fd3e06479b4dbf |
| `files/code/scanlaw/src/transits.py` | 1663 | loader for per-target prediction files (redacted copy) | 7d2467b03add13d4e299255c08627f89f5d3ed7108c8bc505d465f9c5686dd38 |
| `files/plot_usable_by_month.py` | 2410 | makes usable_by_month.png from usable_by_month.csv | 800aa997ec65cf246a911609d3f9d1b8ccd98b4ac7b81b043b38a9f0e9806cbd |
| `files/project_files_sha256.csv` | 88661 | sha256 of 329 project files (originals of the shipped code, unshipped code, frozen predictions) and their manifest status (Section 8.3) | 1fac86986ae0aa4cea2d3999fe263bdf9146702b37802ac01b60542f8c17e289 |
| `files/revalidate_dr4.py` | 21360 | DR4 re-check of the frozen predictions and loss model (written for this record; Section 3.4) | 36168a96636fe182cc6623b1e7f33f61f8380e7a421d7a9c4c25f2cefc8d5183 |
| `files/revalidation_summary.json` | 4348 | aggregate results of the DR4 re-check (Section 4.2) | 6e11443fb957810ffab724bfd528caa89bd02a344030d1951763c0064d8acc73 |
| `files/usable_by_month.csv` | 3548 | per 30-day bin: predicted transits, usable / masked / absent counts, model expectation, count inside DR4 ASTRO gaps, count with an AGIS-used record | ae7a22226eef3b2ba91d58accd420de73406b9c12fcaf28c6e664811fd7cfe7e |
| `files/usable_by_month.png` | 152826 | figure of Section 4.3 | 7a51b938bd9a16b6d9660d94696de5ade9f9af21d01538e7946ea9612248fdc3 |
| `files/window_checks.csv` | 711 | the frozen empirical windows and transition window, with DR4 counts and gaia_gap coverage (the transition window's edges are left out; Section 8.2) | 0c9ead3d32fb12c4cdc3ccdd626c1100509d72650bfa59f18a22c2a8e42eb0de |

### 8.2 Redactions in the shipped code, and ESA values in one shipped file

In the Python files, changed code lines carry the marker `# REDACTED-PORTABLE`. Changed comments, docstrings and usage lines use placeholders such as `<this folder>` and `<tree dir>`, or environment-variable names. `fetch_csl.sh` is partly rewritten: its header says so, and its changed lines carry no marker. No logic was changed apart from these lines.

- **`scanlaw/src/geometry.py`, `gaps.py`, `prerelease.py`, and `scripts/convert_csl.py`.** Private absolute paths were replaced by environment-variable lookups with relative defaults: `WP_SCANLAW_CACHE`, `SCANNINGLAW_DATA` and `GAIA_DR4_PRERELEASE_XML`. `prerelease.py` gained `import os` for this.
- **`scanlaw/src/transits.py`.** A private path in a usage comment was replaced.
- **`scanlaw/scripts/fetch_csl.sh`.** A step that restored the file from the project's private cloud backup was removed, as were private paths and the activation of a private Python environment. The script now fetches only from ESA and checks the MD5.
- **`cdnstream/cdnstream.py`.** The private default spool folder was replaced (2 lines).
- **`cdnstream/reader.py`.**
  - Private paths were replaced by `CDNSTREAM_RUNS`.
  - A line naming the private backup location was removed.
- **`cdnstream/scripts/serve_tree.py` and `build_dr4_tree.py`.** Private paths were replaced, in usage lines and by the environment variables `CDNSTREAM_EB_GLOB` and `GAIA_DR4_PRERELEASE_XML`.
- **`cdnstream/tests/test_cdnstream_v4_etiquette.py`.** A skip condition that named a private path now checks whether `release_day.sh` exists.

These files are exact copies:

- `scanlaw/src/nsl.py`;
- `scanlaw/out/*`;
- `cdnstream/products.json`;
- `cdnstream/tests/test_cdnstream.py`, `test_cdnstream_v2.py` and `test_cdnstream_v3.py`.

A scan of every shipped file found none of these: account numbers, bucket names, cloud ARNs, instance ids, absolute paths, user or machine names.

**ESA values in `scanlaw/out/validation/dr4_astrometry_gaps.csv`.** This is the frozen pre-DR4 loss model, shipped byte-identical because the shipped `gaps.py` reads it. Its window edges are the project's own predicted transit times and DR3 gap-list ends, except in the transition row. There, the two edges (td 3483.17 and 3495.30) and the two UTC times in the text are the times of the last and first transits of ESA's DR4 pre-release data around the 2019 scanning-law change (https://www.cosmos.esa.int/web/gaia/dr4-prerelease; terms: https://www.cosmos.esa.int/web/gaia-users/license). The file is not in the pre-registration manifest; its file time is 20 November 2026. This record's own table `window_checks.csv` leaves out the transition window's edges.

### 8.3 The project's original files (`files/project_files_sha256.csv`)

The file lists 329 project files. For each it gives the path relative to the project folder, its size and sha256, whether the de487d9a manifest freezes it, and whether this record ships it.

- **Match the manifest:** the 5 `wp_scanlaw/src` library files and the 281 frozen prediction files.
- **Not in the manifest:** the other files.
- **Not shipped:**
  - the 281 prediction files: they are own values, but they repeat ESA's scan law at each target;
  - 10 scanlaw validation and batch scripts;
  - the cdnstream release-day runner `release_day.sh`;
  - its id-set lists;
  - 14 helper scripts for benchmarks, uploads, cloud machines and regressions;
  - the ESA pre-release test fixture (2 files: the VOTable and ESA's readme).

The release-day runner, the id-set lists and the scripts that are not shipped name private paths, storage or cloud machines. The fixture is ESA data. We can provide the unshipped code on request, once it is scrubbed. The pre-registration de487d9a (its Section 7) separately commits the project to publish, by 1 January 2027, unchanged, every frozen original file that holds no account identifiers. That release is not this record.

## 9. Data sources and provenance

All inputs below stay in the project. None is shipped.

| input | query or source | fetched | sha256 |
|---|---|---|---|
| DR4 gaia_gap, all rows (CSV) | ADQL `SELECT * FROM gaiadr4.gaia_gap` (Gaia archive TAP), 30,162 rows | 2026-12-04T02:05:37Z | 8a4c1ed2f39630b1c9b086bc5631c98359edf7e3767c105fd719eef366aeae10 |
| DR4 epoch astrometry, 277 per-source VOTables | Gaia DataLink `https://gea.esac.esa.int/data-server/data?RETRIEVAL_TYPE=EPOCH_ASTROMETRY&DATA_STRUCTURE=DATAMODEL_GAIA&RELEASE=Gaia DR4&FORMAT=votable&VALID_DATA=false&ID=<source_id>` (the project sent these fields, plus USE_ZIP_ALWAYS=true, as an HTTP POST to the data-server endpoint, one source per call; provenance.jsonl records them in this URL form). We read the project's per-source copies `release/runs/release/fetch/tier1_full/datalink/EPOCH_ASTROMETRY_DATAMODEL_GAIA/per_source/<dr4_id>.xml`, written by its registered R-1 splitter from the DataLink responses (file times 2026-12-07 05:52 UTC). Their bytes differ from a fresh DataLink download. | DataLink: 402 fetches by the project, 2026-12-04T02:29:10Z to 08:51:21Z | 2698f7edbc487b999162cea8c267a3f105923bdedc6777568330ca4cb0970293: the sha256 of the output of `sha256sum`, run from the project folder on the 277 per-source paths, sorted by path. Check a re-fetch by content, not by this digest. |
| DR3-to-DR4 id map | project file `idmap.csv`, the adopted map from `SELECT * FROM gaiadr4.dr3_neighbourhood WHERE dr3_source_id IN (...)` on 403 DR3 ids | 2026-12-04T01:51:40Z | 72906ff92ade668f01941b0920be25c53b76885a33f5cdd12c170a04a0d440fa |
| ESA EDR3 commanded scan law | `https://cdn.gea.esac.esa.int/Gaia/gedr3/auxiliary/commanded_scan_law/CommandedScanLaw_001.csv.gz`; re-fetch with `files/code/scanlaw/scripts/fetch_csl.sh` | by the project, before the predictions were made | md5 82d24407396f6008a9d72608839533a8 (ESA's `_MD5SUM.txt`, checked by the script) |
| frozen predictions (281 files) | project files `wp_scanlaw/out/transits_dr4/*.csv` | made 2026-11-20/21 | per file in `files/project_files_sha256.csv`; all 281 match the pre-registration manifest (sha256 436c5345595c3a80e5daa1214e85e67e3066c4dd440ae64c1875fdd9ae5c2b04) and its public reading copy in de487d9a (`files/v1.6/manifest.REDACTED.json`, sha256 42f2e6088bc41b9171c8d5798c54c3259e6cb408e1336aaa5e49a5f673f12ed1) |

- **To re-fetch DR4 data.** Query the Gaia archive with the same TAP query and DataLink URL. The DR4 source_ids come from the project's DR3-to-DR4 id map (sha256 above).
- **The `scanninglaw` gap lists and Gaia trajectory file** come with that package (version 1.1.1 was used; GPLv2).
- **The project's evidence files** that this record quotes (all relative to the project folder):

| file | sha256 |
|---|---|
| `wp_scanlaw/REPORT.md` | 5851f7b7d737fd2db71a177b5d60baa606a1f0be69ab68346b2436566221a201 |
| `wp_scanlaw/review/REVIEW.md` | 2e0363cac1c22bf1ba66e3f85edb0efd67742518285e00f6eea4e757f378746d |
| `wp_access/cdnstream/REPORT.md` | c5586d5661b4856567cdd79ea7fda72a327c673eadce8941233c6be54b30fdd2 |
| `wp_access/cdnstream/REPORT_v2.md` | b5e83c2613f0620289943ca7eda10d76ce787898e0e649147a2705bba36dd8bd |
| `wp_access/cdnstream/out/dr3_regression_v2.json` | 9dea5534c5bf5516f57acab25b5e12c5c1c8ef1ea7913fc773ea84d6de1c6a95 |
| `docs/access_verify/v2/REVIEW.md` | 22a9e9021a14fa0a9bdd85a178a9772b9d7c7e4a0418a819b5a995dbe904c9e6 |
| `ops/cdn_route/CDNSTREAM_ETIQUETTE.txt` | ebd756c8e698b8384d7ea6c8013169b4c20e90d181a97302ff0d6f93d6c02d2f |
| `docs/updates/update_367.html` | 10fb80c9a129cc247cc9041aa57788b9578d9c449fe3897925ad59653317b553 |
| `prereg/deviations_log.csv` (row R-1) | c8b7e5d292e927d472b19c6e611219b893f46cbe0c4a82b4a0776bcc4e61cef1 |
| `release/runs/release/fetch/tier1_full/provenance.jsonl` | 05a5033235de91be4c8f5fe52f30bbc19047429dfeae3611513bf86e5413bd13 |
| `wp_archive/CDN_BACKFILL_REPORT.md` | 973575e30b720b8e65355fd780ecd5d204cf538e8591820ef1238e361d21ba2d |
| `docs/notes/unpublished_results_inventory_20261207.md` (item 53) | 0b298a51731736515cdaf1ad64712d6c5aca93cef8b5e2b45e365c829c97fde4 |

## 10. Use of AI

- **Who did the work.**
  - AI agents (Claude Code) wrote both tools, their tests and validation scripts, ran the validations, and wrote the project's reports.
  - Separate, independent AI agents did the adversarial review of `scanlaw` and the two reviews of cdnstream.
  - Another independent AI agent of the publishing hub checked the claims before drafting.
  - An AI agent of the publishing hub wrote `revalidate_dr4.py` and `plot_usable_by_month.py`, ran the DR4 re-check and the reproduction tests, redacted the code, and wrote this record.
  - Two further independent AI agents reviewed this draft (Section 5), and an AI agent of the hub applied their corrections.
- **Human review.** The files show no review of the tools by a person, and no person reviewed this record before publication.
- **Publication.** The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

Other sources:

- **DR3 astrometric gap list:** Lindegren et al. 2021, "Gaia Early Data Release 3. The astrometric solution", A&A 649, A2, doi:10.1051/0004-6361/202039709.
- **DR2-era gap list:** Boubert, Everall and Holl 2020, MNRAS 497, 1826, doi:10.1093/mnras/staa2050, as named in the code.
- **Gaia's barycentric trajectory:** JPL Horizons (NASA/JPL Solar System Dynamics, Horizons System, https://ssd.jpl.nasa.gov; terms: https://ssd.jpl.nasa.gov/about/), Gaia spacecraft -139479, as packaged in the `scanninglaw` data file `horizons_results_gaia.txt`. Not shipped.
- **The `scanninglaw` package** (https://github.com/gaiaverse/scanninglaw, GPLv2) supplies both gap lists and the Gaia trajectory file. The code here reads those data files at run time. It ships none of the package's code or data.

**Related records of the project:**

- the pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5;
- the first-version results record sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2;
- the binding full-list result sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682;
- its addendum sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d;
- the two-clock package record `gaia-twoclock-package`, drafted in parallel.

**Licence of this record.** The text and own tables are under CC BY 4.0. The code under `files/` is under MIT (see `LICENSE`).
