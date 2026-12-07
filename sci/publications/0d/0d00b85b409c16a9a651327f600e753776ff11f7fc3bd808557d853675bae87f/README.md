# Audit of a pre-DR4 catalogue of eclipsing binaries with close companions: 446 of 485 pass; on Gaia DR4 its raw amplitude scale (0.77, 95 % 0.17-1.28) is 3.5-5x less precise than registered mocks

> **Status.** This is an audit of a catalogue and a note on how it performed on Gaia DR4. It is not a detection.
>
> **What the catalogue is.** Before Gaia DR4, the project built an "external-truth" calibration catalogue: eclipsing binaries (EBs) that have a Gaia DR3 source id and a companion in the Washington Double Star Catalog (WDS) at 8.5 to 550 mas at epoch 2017.4. Its build has **485 entries, which cover 480 distinct double-star pairs**. Only **180** of the entries are in the Gaia DR3 eclipsing-binary table; the other **305** are EBs from other catalogues (VSX or the TESS EB catalogue) that have a DR3 id. **457** of the 485 entries carry a frozen predicted DR4 shift. The catalogue files are bound by sha256 in the pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5 (frozen 22 November 2026, timestamped 2 December 2026 before DR4 opened). This record does not republish the catalogue.
>
> **Main audit result.** The project's association audit keeps **446** systems (446 OK + 26 resolved by Gaia + 12 other source + 1 multiple source = 485). Of the 446, **422** have a frozen predicted DR4 vector, and only **62** have the eclipsing star (the host) fixed by the eclipse-depth bound; the rest carry a brightness prior. The companion positions are weaker than the build report says: 84 rest on the WDS summary entry (no individual measure matched; separations rounded to 0.1 arcsec), 70 to 71 rest only on 1991 Hipparcos/Tycho measures (71 in this record's recount, 70 in the project's own check; the count depends on the matching rule), and for 146 the nearest measure is more than 10 yr from 2017.4. Five rows of the catalogue file have position-angle errors above 90 deg (the largest 1005 deg). The frozen predictions already clip them at 90 deg; the catalogue file does not, so they are flagged here.
>
> **Main DR4 result.** On real DR4 data the frozen estimator, on the 11 calibrators below 100 mas, gives a raw amplitude scale of **0.770 (95 %: 0.168 to 1.275)**. Divided by the registered pipeline factor k_pipe = 0.96, this is the official c_H9 = **0.802 (95 %: 0.174 to 1.353)**. The value is close to the registered prior median (0.763). Its precision is not: the bootstrap spread of c_H9 (0.276) is **3.5 to 5 times** the spread in the registered H9 mocks (0.080 at c = 1, 0.055 at c = 0.7), and dropping FIN 381 alone moves the raw value to 1.06. The registered H9 verdict is **SUPPORTED**, with c not calibrated. Axes agree: in the 17 axis calibrators at 170 mas or less, all 11 detections lie within 15 deg of the catalogue axis. As the registered collapse test (E2, CONSISTENT) expected, the frozen amplitude predictions at 170 to 350 mas failed: all 11 pairs there forecast at S/N 10 or more for both hosts were measured below S/N 3. The 137 audited predictions beyond 350 mas were not tested.
>
> **What was registered.** The catalogue, its predictions and the H9 calibration test were registered in de487d9a. The project's addendum 2 to its full-list result (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271) reports the full H9 outcome; this record states the H9 verdicts it needs but not the full H9 tables. The recounts and the leave-one-out and forecast-against-measurement comparisons here were made after DR4 and are **exploratory**.

Written on 2026-12-07 by an AI agent of the publishing session, from the project's files, read from about 10:30 to 10:42 UTC. Revised the same day, from about 10:57 to 11:15 UTC, after two independent AI review passes; every applied finding was checked against the project's files. The fixes of the project's independent AI fact-check were applied from about 11:54 to 11:55 UTC. No person reviewed it.

## 1. Question

The project measures eclipse-locked shifts of Gaia's light centre. To calibrate the size of such shifts, it needs stars whose answer is known in advance: an EB with a companion whose position and brightness are already measured by other telescopes. During the eclipse, the light centre should move along the line to the companion, by an amount set by the companion's light fraction and separation, times an amplitude scale c (c = 1 means the forward model is right).

This record asks two things:

1. How good is the catalogue that the project froze for this purpose? Which entries are sound, and how well is each companion's geometry known?
2. How did the catalogue and its frozen estimator of c perform on real Gaia DR4 data?

## 2. Data

- **The catalogue build** (`wp_calib/calibset/data/calib_systems.csv`, 485 rows) and its **frozen DR4 predictions** (`wp_calib/calibset/out/calib_predictions_frozen.csv`, 457 rows). The builder made both on 21 November 2026 from:
  - the Gaia DR3 eclipsing-binary table, plus VSX EBs and TESS EB catalogue EBs with DR3 counterparts;
  - WDS pairs, INT4 measures (speckle, interferometry and the Hipparcos/Tycho measures; the cached copy ends at 2017.66), ORB6 orbits, and SOAR speckle tables from 2016 to 2025.
- **The association audit** (`prereg/out/v15/calibration/dr3c/out/c19_assoc.csv`; registered as rule F7 of the v1.5 DR3 rules). For each entry it checks whether the EB is the DR3 source the WDS pair belongs to.
- **The builder's measure set**: INT4 technique codes (the project's cached `int4.parquet`) and the builder's SOAR tables, read through the builder's own SOAR loader. They are used here only to flag the technique behind single-measure geometry (INT4 codes Ht = Tycho, Hh = Hipparcos, Hf = HST Fine Guidance Sensor) and to split the builder's "linear" geometry into local and global fits.
- **The official H9 run on Gaia DR4** (`release/runs/release__secondary_v15/h9/`: `calib_fits.csv` and `h9_summary.json`), made with the frozen H9 fitter and evaluator on 7 December 2026. Per the project's addendum 2 (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271), it ran from 09:59:51 to 10:00:35 UTC through a non-frozen wrapper (a modified copy of the release tool h9_release.sh, whose sha256 de487d9a lists), which under a literal reading of plan Sec. 10 counts as a deviation; 32 of the 42 H9 sources were cut from the release queue files with the byte-preserving splitter of deviation R-1 (logged 1 December 2026, before DR4; the logged row does not name H9's queue files, and de487d9a counts this use as part of the h9_release.sh adaptation; the split report shows 32 written, 32 verified). An earlier unofficial run of the same frozen code on copies gave byte-identical outputs, and its headline (SUPPORTED, c 0.80, 95 % 0.17 to 1.35) was posted on the project's public progress page at 09:49 UTC, before the official run.
- **The registered H9 operating characteristics** (`prereg/out/v15/calibration/mocks/h9_oc_summary.csv`, 400 simulated universes per scenario, on the frozen H9 samples; tabulated in plan Sec. 22.4; hash-bound in the frozen manifest).
- **The catalogue's own fast mocks** (`wp_calib/calibset/out/oc_summary.json`, 2000 universes with the method working). They cover a different, 9-system calibrator set ("c_all": amplitude and decisive classes) and are not bound in the frozen manifest.

The sha256 of each project file used is in `files/project_files_sha256.csv`. The frozen ones match the v1.6 manifest of de487d9a.

## 3. Methods

### 3.1 What was frozen, and when

- `calib_systems.csv` (sha256 `331b336eb6ec5c74...`) and `calib_predictions_frozen.csv` (sha256 `c5be490c865e999d...`) were written on 21 November 2026. Both are entries of the plan's frozen manifest, created on 22 November 2026 at 14:51:14 UTC (the manifest's own field). Before Gaia DR4 opened on 2 December 2026 at 11:00 UTC, de487d9a published the sha256 of that manifest (`436c5345...`) and a redacted reading copy that lists these file hashes. The external proof of the freeze is de487d9a's trusted timestamp, 2 December 2026 08:58:21 UTC.
- The frozen files also include the association audit and its raw TAP response, the estimator code (`calest.py`), the H9 samples and thresholds (`h9_config.json`), the H9 evaluator (`h9_eval.py`) and the registered H9 operating characteristics. All of their sha256 values match the manifest (`files/project_files_sha256.csv`, column `frozen_manifest_sha256_match`).
- The catalogue's reference epoch is 2017.4 (`T_REF = 2017.4` in `calcore.py`).
- k_pipe: the staged H9 text (H9.4) says to divide by 0.91. Before DR4, the frozen plan v1.6 (Sec. 22.4, integrator correction C9) made the frozen config value k_pipe = 0.96 +- 0.067 (photocentre-referenced) authoritative and stated that 0.91 +- 0.05 is the same dry run in grid units. The official c_H9 uses 0.96, as registered.

### 3.2 The audit (done for this record, after DR4)

`files/calibset_audit.py` reads the frozen files and writes one row of flags per catalogue entry. It never changes a project file. The flags are:

- the association verdict (assoc_v15) and whether the pair key appears twice in the build;
- whether the EB has a Gaia DR3 EB model, and which list the EB came from;
- the separation regime at 2017.4 (the builder's right-closed bins);
- the adopted geometry source (ORB6 orbit, linear motion fit, single measure, or WDS summary entry only);
- for linear geometry, whether the builder's fit is **local** (kernel-weighted around 2017.4: at least 2 measures within about 6.4 yr of 2017.4, spanning at least 0.5 yr) or **global** (all measures; the builder falls back to this and still labels it "linear"). The script replicates the builder's branch and asserts that it reproduces the builder's measure count for every row and its local-measure count for every linear row;
- for single-measure geometry, the technique of the adopted (nearest) measure: ground-based (INT4 or SOAR), HST Fine Guidance Sensor, a 1991 Hipparcos/Tycho measure although ground measures exist, or **Hipparcos/Tycho only** (all precise INT4 measures have technique code Ht or Hh, and the nearest measure to 2017.4 is one of them). The measure filters are the builder's own (same WDS id and discoverer, separation within a factor of 2.5 of the WDS value, epoch after 1985, finite position angle and separation);
- whether the nearest measure is more than 10 yr or more than 20 yr from 2017.4;
- the class of the position-angle error at 2017.4 in the catalogue file (up to 30 deg, 30 to 90 deg, above 90 deg, missing);
- the source of the light fraction (speckle, WDS magnitudes, none);
- whether the depth bound fixes the host;
- whether a frozen DR4 prediction exists, whether it is for a separation above 170 mas and above 350 mas, and its frozen class (decisive, amplitude, axis);
- membership in the registered H9 samples.

The script also counts these flags over all 485 entries and over the 446 association-OK systems (`files/calibset_audit_counts.csv`).

### 3.3 DR4 performance (exploratory, after DR4)

The script loads the frozen estimator (`calest.py`) and the frozen H9 evaluator (`h9_eval.py`) by path, without changing them. It then:

- reruns the H9 amplitude component E1 on the official H9 fits. This uses the 11 usable calibrators below 100 mas and predictions referenced to the photocentre, as registered, and 2000 bootstrap resamples (registered) with the frozen evaluator's default seed 1;
- repeats the estimate 11 times, each time leaving one calibrator out (profile maximum only);
- compares the bootstrap spread of c_H9 (raw spread / k_pipe) with the registered H9 operating characteristics, and the raw spread with the catalogue's own fast mocks;
- counts detections (S/N 5 or more, from the chosen host fit as in `h9_eval`) and their angles to the catalogue axis in the H9 axis sample at 170 mas or less;
- in the H9 collapse sample (170 to 350 mas), counts the systems whose frozen forecast S/N is 10 or more for both possible hosts, and compares their measured S/N and measured-over-predicted ratios with the forecasts;
- for the H9 calibrators at 170 mas or less with frozen forecast S/N (`snr_exp`) of 8 or more, counts detections and computes |measured 2-D shift| / |frozen prediction| for the chosen host.

## 4. Results

### 4.1 Composition of the catalogue

| quantity | all 485 entries | 446 association-OK |
|---|---|---|
| distinct WDS pairs | 480 | 446 |
| EB in the Gaia DR3 EB table (DR3 EB model) | 180 | 169 |
| other catalogued EB with a DR3 id (VSX 238, TESS EB catalogue 67) | 305 | 277 |
| DR3 EB model and separation at most 200 mas | 73 | 71 |
| separation regime < 60 / 60-100 / 100-200 / 200-350 / > 350 mas | 34 / 60 / 104 / 118 / 169 | 32 / 59 / 100 / 115 / 140 |
| with a frozen DR4 prediction | 457 | 422 |
| frozen prediction at more than 170 mas | 320 | 291 |
| ... of which at 170 to 350 mas / beyond 350 mas | 156 / 164 | 154 / 137 |
| frozen classes decisive / amplitude / axis | 4 / 8 / 26 | 4 / 8 / 26 |

The separation at 2017.4 runs from 8.5 to 550.0 mas. Four Tycho-only TDS pairs (TDS3813, TDS5587, TDS5736, TDS8734) sit at exactly 550 mas, the upper limit of the range: their single Tycho measure is 0.55 arcsec, while the WDS summary gives 0.6 to 0.9 arcsec. Separations taken from the WDS summary are multiples of 0.1 arcsec; 22 rows sit at exactly 100 mas and 24 at exactly 200 mas, mostly WDS-summary rows, so the regime of such rows at the bin edges is uncertain. All 28 entries without a prediction lack a DR3 EB model (project check). All 34 calibrators in the registered H9 samples are association-OK and have a DR3 EB model.

### 4.2 Association audit

The registered audit (F7) gives **446 OK, 26 RESOLVED_BY_GAIA, 12 OTHER_SOURCE and 1 MULTI_SOURCE** (446 + 26 + 12 + 1 = 485). All non-OK entries are excluded from every H9 and DR3-consistency fit.

Five pairs appear twice in the build: MLR 323, B 452, PTR 1, YSC 43 and POW 150. Each keeps at most one OK row (PTR 1, YSC 43 and POW 150 keep one; MLR 323 and B 452 keep none). So the audit also removes the duplicates, and the 446 systems are 446 distinct pairs. For POW 150 the DR3 EB lies 4.86 arcsec from the WDS position, and rule V5 of the DR3 rules says the speckle pair belongs to another DR3 source, 5847439437674291584, which it calls non-variable. That source is the POW 150 row the audit keeps as OK. VSX lists it as an EB (an ASAS discovery), and it has no DR3 EB model. The DR3 EB 4.86 arcsec away has the same period as the VSX entry (0.249 d), and DR3 does not flag the kept star as variable. So the eclipses most likely belong to that neighbour, blended in ASAS's coarse images, and the kept row is then probably not an eclipsing binary. It is in no H9 sample.

### 4.3 Where the companion geometry comes from

| geometry at 2017.4 | all 485 | 446 OK |
|---|---|---|
| ORB6 orbit | 73 | 70 |
| linear motion fit | 111 | 104 |
| ... local fit weighted around 2017.4 | 41 | 37 |
| ... global fit over all measures (fewer than 2 measures within about 6.4 yr of 2017.4, or spanning less than 0.5 yr) | 70 | 67 |
| single measure (all) | 213 | 188 |
| ... ground-based (INT4 or SOAR) | 121 | 108 |
| ... HST Fine Guidance Sensor | 4 | 4 |
| ... nearest is a 1991 Hipparcos/Tycho measure, ground measures also exist | 8 | 5 |
| ... only 1991 Hipparcos/Tycho measures | 80 | 71 |
| WDS summary entry only | 88 | 84 |
| nearest measure more than 10 yr from 2017.4 | 164 | 146 |
| nearest measure more than 20 yr from 2017.4 | 144 | 128 |

So for 155 of the 446 systems (84 + 71) the adopted geometry is not an individually matched ground-based speckle, interferometric or orbit measure. For 84 it is the WDS summary entry: no individual measure was matched, and every such separation is a multiple of 0.1 arcsec. For 71 it rests only on 1991 Hipparcos/Tycho measures. The WDS-summary group need not lack modern measures: for 40 of the 84 the WDS last observation is after 2017.66, where the project's INT4 copy ends, and for 61 it is 2010 or later. Among the 84, discoverer codes include TOI (15 systems), GII (10) and TOK (4). Their summary position may itself come from a recent measure that the project's caches lack; their clear weakness is the coarse, rounded separation. Five more audited systems (A 1208, A 508, A 2436, MLR 111, I 493) adopt a 1991 Hipparcos measure as their nearest measure although older ground speckle exists, and four (CAN 6, CAN 10, SHN 76, FGS 27) adopt an HST Fine Guidance Sensor measure. The build report's phrase "companion measured by speckle, interferometry or a visual orbit" overstates this.

**Position-angle errors.** In `calib_systems.csv`, five rows have an error above 90 deg: PTR 1 (twice, 232 deg), SNA 15 (1005 deg), SNA 13 (179 deg) and CHR 192 (161 deg). Three of them survive the audit (one PTR 1 row, SNA 15 and SNA 13). The frozen predictions used by T7 and H9 already clip e_PA at 90 deg for all five rows. SNA 15 is one of the 11 E1 calibrators and one of the 11 aligned AX detections; its frozen e_PA is the clipped 90 deg. A further 61 rows (60 OK) have errors of 30 to 90 deg, and 59 rows (47 OK) have none. Any reuse of `calib_systems.csv` should cap these errors; the flags table marks the five rows `gt90_cap_at_180`.

### 4.4 Light fractions and host

Among the 446: the light fraction comes from speckle magnitude differences for 295, from WDS magnitudes for 128, and is missing for 23. The eclipse-depth bound fixes the host (the WDS primary) for **62**. The other 384 carry only a brightness prior. A predicted vector exists for 422 systems, but for most of them its sign and size rest on a prior host.

### 4.5 Performance on Gaia DR4

The E1 and AX values below were recomputed with the frozen code on the official H9 fits and match `h9_summary.json`; the verdicts, the c_H9 interval, the E2 ratio and the AX chance probability are quoted from `h9_summary.json` (all in `files/dr4_performance_summary.csv`). The leave-one-out estimates, the comparisons with the mocks and the forecast-against-measurement figures are exploratory computations on the official fits.

- **Registered verdict.** `h9_summary.json` gives overall **SUPPORTED**: E1, E2, E3, AX, SG and HO are CONSISTENT, and c is not calibrated. The RR Lyrae test reads COMPANIONS-SPURIOUS-OR-SUPPRESSED. The field-of-view check is INSUFFICIENT (no amplitude calibrator above 60 mas has a usable split fit with a grid field-of-view asymmetry |g| of 0.05 or more), so the grid's field-of-view asymmetry, which the verifier flagged before DR4, stays untested on DR4.
- **Amplitude scale c (E1, 11 calibrators below 100 mas).** The raw estimate is c = **0.770**: 68 % 0.696 to 1.171, 95 % **0.168 to 1.275**, bootstrap sd **0.265**. These intervals are the registered union of the profile and 2000-resample bootstrap intervals; the profile interval alone is 0.636 to 1.266 (95 %). The official c_H9 = **0.802** (95 %: 0.174 to 1.353) is the raw value divided by k_pipe = 0.96 +- 0.067, as registered (Section 3.1). The release-format dry run gives 0.96 +- 0.067 in the photocentre-referenced units of the DR4 raw c (0.91 +- 0.05 in grid units). c_H9 falls in the registered descriptive class "Hipparcos-like" (0.5 to 0.85). It is not calibrated: the plan requires a 95 % half-width of at most 0.25 c_H9 (0.201), and the measured half-width is 0.589. The value itself is close to the registered prior median of 0.763 (rule R1); it is the precision that falls short.
- **Precision against the mocks.** The registered H9 mocks (plan Sec. 22.4; same frozen samples and estimator) gave a c_H9 spread of 0.080 at c = 1 and 0.055 at c = 0.7, and a calibrated c in only 58 % and 44.5 % of universes. So the plan expected an uncalibrated c in 42 % (c = 1) to 55.5 % (c = 0.7) of its mocks. The DR4 bootstrap spread of c_H9 (0.265 / 0.96 = 0.276) is **3.5 times** the c = 1 spread and **5.0 times** the c = 0.7 spread. Against the catalogue's own fast mocks of a different 9-system set (c_all: median 0.967, sd 0.096, bias -0.033; it includes two calibrators at 216 and 299 mas; not hash-bound), the raw spread is 2.76 times. The mock precision did not carry over to real data.
- **Leave one out.** Leaving out each calibrator in turn, c runs from 0.71 (without DBK 1) to **1.06 (without FIN 381)**. The estimate rests heavily on FIN 381. Before DR4 the independent verifier flagged FIN 381's light fraction as too precise (error 0.017 from two speckle magnitude differences of one group, 1.46 and 1.53, while WDS/ORB6 magnitudes imply a magnitude difference of 0.2). It also noted that FIN 381 is a G ~ 6.2 star, brighter than the first point of the noise curve, with eps_ccd = 0 (its DR3 excess noise attributed entirely to modelled terms), so its noise model is untested. These are candidate explanations for its low ratio, not tested here.
- **c_ref.** The binding scale c_ref = 0.725 (7 calibrators; a45851cd; 68 %: 0.654 to 0.804 in 63d50686) lies inside the H9 interval. c_ref uses 6 of the same 11 calibrators and the same DR4 epoch astrometry, so this agreement is not an independent check.
- **Axes.** The H9 axis sample has 17 systems at 170 mas or less. All of them have orbit, local linear or ground-based single-measure geometry with the nearest measure within 10 yr of 2017.4; none rests on the WDS summary or on Hipparcos/Tycho alone. 11 are detected at S/N 5 or more, and all 11 lie within 15 deg of the catalogue axis (official median 3.9 deg). The registered statistic, all 11 within 30 deg, has a chance probability of 5.6e-6 for random axes. So the catalogue's axes hold for these best-measured systems, where Gaia sees one blended image; the axes of the weaker-geometry part of the catalogue were not tested. The sign component is CONSISTENT (log-ratio 8.2 against the registered threshold of 3.0), but it rests mostly on frozen priors: only 2 systems test the sign directly, and both agree. The host component is CONSISTENT (5 of 5 depth-bound hosts right, with a flat prior).
- **Wide pairs.** The registered E2 test expected the response to collapse at 170 to 350 mas, and it did: the E2 ratio is 0.0 (95 % upper bound 0.027; the registered threshold is 0.5), so E2 is CONSISTENT. In the H9 collapse sample (17 systems at 170 to 350 mas), 11 have a frozen forecast S/N of 10 or more for both hosts. All 11 were measured at S/N below 3, and none has a measured-over-predicted ratio above 0.159 for either host. So **the frozen amplitude predictions at 170 to 350 mas are refuted by DR4**: 154 of the 422 audited predictions lie there. The pre-DR4 verifier (the grid over-predicts 3 to 15 times in DR3 beyond 170 mas) and rule R2 had warned of this. DR4 puts the pooled response at 170 to 350 mas below 0.027 of the response below 100 mas. That is below even the central values of the pre-DR4 rule R2 (0.25 at 170 to 220 mas, 0.15 at 220 to 350 mas) and below R2's lower limit at 170 to 220 mas (0.1); the registered "works" mocks had a median ratio of 0.21. Do not use the frozen amplitude predictions at 170 to 350 mas, and do not substitute R2's central response: the DR4 response there is consistent with zero. The 137 audited predictions beyond 350 mas were not tested by H9; the plan allows no amplitude use there (rule R2; H9.8).
- **Close-pair forecasts.** Of the 12 H9 calibrators at 170 mas or less with a frozen forecast S/N of 8 or more, 10 were detected. The misses are TOK1035 (forecast 16.3, measured 0.3) and WSI 75 (forecast 10.4, measured 2.3). For the 10 detections, the ratio |measured 2-D shift| / |frozen prediction| for the chosen host has a median of 0.88 (range 0.19 to 1.14). This is partly flattered: the host was chosen after the sign was seen. For the three hosts fixed by the depth bound, the ratios are 0.80 to 1.14. The project's adversarial check quoted the range as 0.19 to 1.43; its upper end belongs to TOI3142, whose forecast S/N is 5.2, outside the set.
- **The project's own 2+2 targets.** Three H9 calibrators are flagged in the frozen predictions as the project's own 2+2 targets: TOK1035 (E1 and AX), HDS1532 (AX; the project's TGV-22) and SRM 9 (collapse sample; the project's TGV-63). TOK1035 is the 61-mas speckle companion of TGV-79, a candidate 2+2 quadruple (two eclipsing pairs seen as one star). An unregistered timing-curvature test of the project says that, if the curvature is light-travel time, this companion is not the partner pair but a further star. With at least four stars in the blended image, its one-companion forecast is not a clean external-truth test.

### 4.6 The decisive family T7

T7 (TOK 383, FIN 381, CHR 80, HDS1221) is the catalogue's 4-system decisive family. Its outcome is already published: 63d50686 (Section S2.5 and caveat (k), first stated in Addendum 1 to the status note, b87a9c0b) and a45851cd, which gives the binding T7 PASS and carries the earlier caveats forward in its Section 3. The binding rule gives T7 PASS (k 4 of 4), but only through the wider R7 amplitude window [0.132, 3.60]. The catalogue's own frozen T7 rule (window 0.6 to 1.6) reads INCONCLUSIVE (k 3 of 4, chance probability 0.072), because FIN 381 measures 0.186 of its prediction.

## 5. Controls and checks

- **Recounts.** Every catalogue count in Section 4 was recomputed by `files/calibset_audit.py` from the frozen files. They agree with the project's adversarial check (G3, section 14 of its check notes) except for one: this record counts **80 (71 audited)** single-epoch systems that rest only on Hipparcos/Tycho measures, where the check counts 79 (70). The check's code was not kept (its working folder holds only one H9 table), but a stricter rule reproduces its count exactly: every INT4 entry of the pair, before the builder's filters, must be a Hipparcos/Tycho entry. That rule drops one audited system, HDS2360. Its INT4 list also holds a 2006 entry (technique code Su, reference Hrt2009) that gives the separation only as an upper limit and has no position angle. The builder's filters remove that entry, so the adopted geometry rests on the 1991 Hipparcos measure alone. MLR 585 and HU 692, which have both a Hipparcos (Hh) and a Tycho (Ht) measure, are not the cause.
- **The adversarial check (G3)** confirmed the catalogue item "with corrections". It found:
  - "485 Gaia DR3 eclipsing binaries" is wrong;
  - the inventory's audit numbers had left out the 26 RESOLVED_BY_GAIA;
  - "each entry has a predicted vector" is overstated;
  - "measured by speckle, interferometry or a visual orbit" is overstated;
  - there are five, not one, position-angle errors above 90 deg;
  - the mock precision did not carry over to DR4;
  - the amplitude predictions beyond about 170 mas fail;
  - T7 passes only through the R7 window.

  This record uses these corrected statements, with three exceptions. (1) The check compared c_H9 with the staged H9 text, which divides by 0.91; the frozen plan had replaced that value with 0.96 before DR4 (Section 3.1), so the official c_H9 follows the registration. (2) The check suggested replacing the wide-pair predictions with the R2 response; DR4's E2 bound rules that out (Section 4.5). (3) The check's close-pair range of 0.19 to 1.43 mixes two sets (Section 4.5). The check also found that the build report's "72 % have RUWE > 1.4 (median 5.0)" does not reproduce: it gets 81 % of the 371 entries that have a RUWE (median 5.25). An earlier hub check traced the 72 % (median 4.98) to the catalogue's earlier, pre-restart build of 180 systems. No RUWE value is shipped here.
- **The independent verifier** of the catalogue (before DR4) gave PARTLY CONFIRMED. It reproduced 31 of 31 sampled WDS rows and Gaia ids, and the ORB6 positions of 5 orbit systems to better than 0.01 deg. It named design gaps that still qualify the operating claims:
  - a global sign flip was not simulated (under a flip, T7 false PASS is 0.0225, against the 0.01 limit used to choose the rule);
  - with the known-host prior, the host-accuracy check cannot fail;
  - the axis class included partially resolved systems: 12 of its 26 are at 174 to 375 mas, where DR3 shows the response grid over-predicting 3 to 15 times;
  - P(GO) = 0.81 holds only at c = 1.

  The registered H9 later evaluated host accuracy with a flat prior, which addresses the second gap, and restricted its axis sample to 170 mas or less, which addresses the third. The verifier also noted that the release-format dry run and the mocks render blends with the same LSF model as the response grid, so they check the pipeline, not the physics. That may be one reason the mock precision did not carry over; it was not tested here.
- **The frozen files are unchanged.** The sha256 values of all 19 frozen project files used here equal their manifest entries, and the plan file and the manifest equal the values in de487d9a's SHA256SUMS. The official H9 outputs (`h9_summary.json`, `calib_fits.csv`) have the sha256 values listed in `files/project_files_sha256.csv`.
- **No project file was written.** The audit script runs Python in isolated mode with bytecode writing turned off; it runs the builder's SOAR loader read-only. A file-time check after each run found no new or changed file under the folders it read.

## 6. Limitations

- The catalogue is a pre-DR4 product. Its amplitude predictions at 170 to 350 mas are refuted by DR4 and should not be used, nor replaced by the R2 response. Those beyond 350 mas were not tested; the plan allows no amplitude use there.
- c from this catalogue is not calibrated on DR4. With 11 calibrators and one dominant system (FIN 381), its 95 % range is 0.168 to 1.275 (raw).
- For 384 of the 446 systems the host is only a prior. For 155 of the 446, the companion geometry rests on a WDS summary entry or on 1991 Hipparcos/Tycho measures, and 67 of the 104 linear-motion systems use a global fit rather than measures near 2017.4.
- Separations taken from the WDS summary are rounded to 0.1 arcsec, so their regime at the 100 and 200 mas bin edges is uncertain. Four Tycho-only pairs sit at the 550 mas range limit.
- Three H9 calibrators are the project's own 2+2 targets (Section 4.5); TOK1035's one-companion forecast is not a clean test.
- The 305 entries without a DR3 EB model have literature or TESS clocks. By the frozen rules they are exploratory only.
- The audit flags are only as good as the catalogue's own columns. This record does not re-fetch WDS, INT4, ORB6 or Gaia.
- VSX re-use terms are restrictive, and the SOAR tables state no licence. Nothing from either is shipped. The flags table names only which list each EB came from.

## 7. What is new and what is not

- **Not new:**
  - compiling visual double and multiple stars that contain an eclipsing binary. Zasche et al. (2009, AJ 138, 664; arXiv:0907.5172) published such a catalogue, and the WDS, INT4 and ORB6 are the standard sources. We claim no novelty for the cross-match. Tokovinin's Multiple Star Catalog may also overlap; this was not checked.
  - photocentre motion locked to a star's variability. The frozen plan (Sec. 22.5 and App. G N) states that clock-indexed astrometry in general is not new (VIM; Wielen 1996; Hipparcos; DR3 VIM; Kepler centroids; Plavin 2026). Correction 1 to the pre-registration (sci:sha256:699bbb2270be50ca7903e2e3348fc223c2e147bce424bb3de84b2ac2262a0755) states that eclipse light-centre astrometry in general is not new on Gaia data: Czavalinga et al. (2023, arXiv:2309.01639) modelled eclipse-driven jumps in the Gaia DR3 photocentre orbits of four triples. Among the further overlaps it lists is Cagaš & Pejcha (2012), who analysed centroid positions as a function of flux for a double eclipsing binary.
- **Specific to this work:** the per-system predictions for this external-truth set (companion geometry adopted at Gaia's DR4 mean epoch 2017.4, and forward-model predictions of the eclipse-locked Gaia shift), hash-frozen before DR4 (de487d9a); this audit of that catalogue; and the measured DR4 performance of its estimator.

  The pre-registration (App. G, N.2) lists the external-truth amplitude, axis and host calibration inside DR4 as new. Its search, as stated in Correction 1, was 13 ADS queries (7 of them truncated) and 4 truncated arXiv queries, all by one AI referee agent on 21 November 2026 and not independently checked. We did not repeat it.
- **Already published elsewhere:** T7 and c_ref (63d50686, a45851cd). Addendum 1 to the full-list result (sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d) listed H9 as not yet run and gave an exploratory size factor of 1.25 to 1.35; since H9 did not calibrate c, that factor stays exploratory. The full H9 outcome is in the project's addendum 2 to the full-list result (cited above). The DR3 analysis of the response collapse beyond 170 mas and an imaging compilation that includes TOK1035 are planned as separate records. None of these planned records is published yet.

## 8. Files

Shipped in this record (sha256 computed by script with sha256sum):

| file | what it is | sha256 |
|---|---|---|
| `files/calibset_audit_flags.csv` | per-entry identifiers and audit flags (485 rows) | `9af3c2a6027f497d82ed437c82dc74c6d69baf80f369f34cef90fc1b6dbc6f60` |
| `files/calibset_audit_counts.csv` | counts over the 485 entries and the 446 OK systems | `70f64fc1b87e8b8d043b7bc831b215d51bbfc1fc1a7fe1952ca104b016201a95` |
| `files/dr4_performance_summary.csv` | DR4 estimator, mock and forecast summary (Section 4.5) | `254e5dee6e036d30ff76d1b56e46194cae77d11d667a69438fad325b49348e41` |
| `files/fig_calibset_audit.png` | figure of the audit counts | `e57c61d659562c9803d36eaa6b2b292091e21a3454ba37eae682dc4b10421a3b` |
| `files/calibset_audit.py` | script that writes the three tables and the figure | `0ad6d59520a04b220044820359a4e23ba5190b0af38c398bb5abd38272497e41` |
| `files/project_files_sha256.csv` | sha256 of the project files read (not shipped), with frozen-manifest match | `9c7aed1cc6c77fd3ac89c9dadd82e49f9bedab0372e3d36cff0df948bb1970f0` |
| `LICENSE` | SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

Columns of `calibset_audit_flags.csv` (one row per catalogue entry, 485 rows):

- `dr3_source_id`: Gaia DR3 source id.
- `wds_id`, `discoverer`, `components`: the WDS pair identifiers.
- `eb_list`: which list the EB came from (Gaia DR3 EB table, VSX, TESS EB catalogue).
- `has_dr3_eb_model`: whether the EB has a DR3 EB model.
- `assoc_v15`: the registered association verdict; `in_audited_set`: whether it is OK.
- `pair_duplicated_in_build`: whether the pair key appears twice in the build.
- `regime_2017_4`: separation bin at 2017.4.
- `geometry_source`: orbit, linear, single_epoch or wds_only.
- `linear_fit`: for linear geometry, local or global (Section 3.2).
- `single_measure_source`: for single-measure geometry, ground, hst_fgs, hipparcos_nearest or hipparcos_tycho_only (Section 3.2).
- `hip_tycho_only`: whether the system rests only on Hipparcos/Tycho measures (Section 3.2).
- `epoch_gap_gt10yr`, `epoch_gap_gt20yr`: whether the nearest measure is more than 10 or 20 yr from 2017.4.
- `e_pa_class`: le30, 30_to_90, gt90_cap_at_180 or missing (catalogue file values).
- `light_fraction_source`: speckle, WDS magnitudes or none.
- `host_fixed_by_depth_bound`: whether the eclipse-depth bound fixes the host.
- `has_frozen_prediction`, `frozen_prediction_beyond_170mas`, `frozen_prediction_beyond_350mas`, `frozen_class`: the frozen prediction, its separation band and its class.
- `h9_sample`: membership in the registered H9 samples (amp, collapse, axis).

No separation, position angle, light fraction, magnitude, clock, prediction value or Gaia column is included.

`calibset_audit_counts.csv` gives the counts over all 485 entries and over the 446 OK systems. `dr4_performance_summary.csv` gives the DR4 estimator, mock and forecast figures of Section 4.5 (summary values only; no per-calibrator DR4 value). `project_files_sha256.csv` gives the sha256 of every project file read for this record, with a match flag against the frozen v1.6 manifest (or against de487d9a's SHA256SUMS for the plan file and the manifest).

`calibset_audit.py` reproduces the three tables and the figure: `python3 -I -B calibset_audit.py --project <project root> --out <folder>`. It holds no local paths, but the builder's SOAR loader that it runs reads its cache from a fixed folder on the build machine, outside the project folder (sha256 of the five tables it uses are in `files/project_files_sha256.csv`). It needs the project's frozen files, its INT4 cache and that SOAR cache, which are not shipped; it stops if its replica of the builder's measure set does not reproduce the catalogue's measure counts.

## 9. Data sources and provenance

- **The catalogue and its predictions** are the project's own pre-DR4 products. They are bound by sha256 in de487d9a (`331b336eb6ec5c74...` and `c5be490c865e999d...`; full values in `files/project_files_sha256.csv`). They contain Gaia DR3 archive columns (CC BY-NC 3.0 IGO), VSX columns (personal, non-commercial use only) and values from WDS, INT4, ORB6 and SOAR. So they are not republished, and none of their columns is shipped here.
- **How to rebuild the inputs.** The builder (`s04_build_catalogue.py`, sha256 in `files/project_files_sha256.csv`) documents its sources:
  - the Gaia DR3 `vari_eclipsing_binary` positions (ESA Gaia archive);
  - WDS pairs whose last measured separation is below 1.5 arcsec (VizieR B/wds/wds, Harvard mirror, queried on the last-epoch separation on 21 November 2026; the builder's own first-or-last filter adds nothing to that set);
  - VSX EBs brighter than 13.5 mag and TESS EB catalogue EBs (Prša et al. 2022) with DR3 counterparts;
  - INT4 to 2017.66 and ORB6 (U.S. Naval Observatory text files);
  - SOAR speckle tables (VizieR J/AJ/158/48, 160/7, 162/41, 164/58 and 166/139, and the machine-readable tables of AJ 172, 8).
- **Restricted inputs, with times from the frozen manifest.** The frozen DR3 clocks `vari_eclipsing_binary.csv` (Gaia archive rows) were written on 21 November 2026 at 09:05:45 UTC. The association audit's raw ESA Gaia TAP response, `c19_cone.csv`, was written at 12:40:06 UTC the same day. Its query (`c19_assoc.py`, run against the ESA Gaia TAP service in batches of 40 WDS positions) was `SELECT source_id, ra, dec, phot_g_mean_mag, ruwe, phot_variable_flag FROM gaiadr3.gaia_source` within 8 arcsec of each WDS position. The sha256 of both files are in `files/project_files_sha256.csv`; neither is shipped.
- **Gaia DR4 epoch astrometry and photometry** for the H9 calibrators: fetched through the project's release queue and the binding run's ingest (Section 2); the full description is in the project's addendum 2. No DR4 value per calibrator is shipped.

## 10. Use of AI

AI agents (Claude Code) did all of this work.

- The project's builder agent made the catalogue, the predictions and the estimator before DR4.
- An independent AI verifier agent checked the catalogue before DR4.
- After DR4, the project's analysis agents ran H9 with the frozen code.
- A read-only adversarial AI checker (the G3 check) re-derived the catalogue claims.
- An AI agent of the publishing session drafted this record and wrote and ran the audit script.
- Two independent AI review agents of the publishing hub (one on facts, one on claims) checked the draft. An AI agent of the publishing session checked each finding against the project's files, applied those that held and corrected those that did not.
- An independent AI fact-check agent of the project's analysis session then checked the draft against the project's files, and a further AI agent of the publishing session applied its fixes.

No person reviewed this record before publication. The publishing hub signs and publishes it under the owner's standing authorization. No person who works on the project is named.

## Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

**Hipparcos and Tycho.** Credit: ESA. The Hipparcos and Tycho double-star measures used here enter through INT4 (INT4 references HIP1997a and TYC2002: ESA 1997, The Hipparcos and Tycho Catalogues, ESA SP-1200; Fabricius et al. 2002, 'The Tycho double star catalogue', A&A 384, 180, doi:10.1051/0004-6361:20011822); they decide the `hip_tycho_only` flag and set the adopted geometry of 71 to 76 audited systems. No Hipparcos or Tycho value is shipped.

**Washington Double Star Catalog.** This research has made use of the Washington Double Star Catalog maintained at the U.S. Naval Observatory. (WDS: Mason et al. 2001, AJ 122, 3466, doi:10.1086/323920.) No WDS value is shipped.

**INT4 and ORB6.** The catalogue also uses two other catalogues maintained at the U.S. Naval Observatory: the Fourth Catalog of Interferometric Measurements of Binary Stars (INT4) and the Sixth Catalog of Orbits of Visual Binary Stars (ORB6). The project's cached copies state no licence or required acknowledgement text, and no terms page was checked for this record. No INT4 or ORB6 value is shipped.

**VSX.** This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO, Cambridge, Massachusetts, USA. Terms: https://vsx.aavso.org/index.php?view=about.copyright (personal, non-commercial use). No VSX value is shipped.

**TESS EB catalogue.** Prša et al. 2022, "TESS Eclipsing Binary Stars. I.", ApJS 258, 16, doi:10.3847/1538-4365/ac324a. No value is shipped.

**SOAR speckle.** Speckle measures from the SOAR programme of Tokovinin, Mason and co-authors, read through VizieR (J/AJ/158/48, J/AJ/160/7, J/AJ/162/41, J/AJ/164/58, J/AJ/166/139) and the machine-readable tables of Tokovinin et al. 2026, "Speckle Interferometry at SOAR in 2024 and 2025", AJ 172, 8 (arXiv:2605.01487). No licence is stated in the cached copies, and no value is shipped.

**Prior art.** Zasche et al. 2009, "A catalog of visual double and multiple stars with eclipsing components", AJ 138, 664, doi:10.1088/0004-6256/138/2/664. Czavalinga et al. 2023, MNRAS 526, 2830, doi:10.1093/mnras/stad2759. Cagaš & Pejcha 2012, A&A 544, L3, doi:10.1051/0004-6361/201219815 (both as listed in Correction 1, 699bbb22).
