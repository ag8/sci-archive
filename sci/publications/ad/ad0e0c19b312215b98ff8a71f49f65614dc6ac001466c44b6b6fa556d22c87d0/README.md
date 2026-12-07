# TESS full-frame-image occultation search, version 2: complete G<15 stars, 14 events pass (2 new: one confirmed by an independent re-check, one with an unreliable depth), frozen threshold unchanged

> **Status.** Version 2 of a search of archival full-frame images (FFIs) of the Transiting Exoplanet Survey Satellite
> (TESS) for stellar occultations by known small bodies (a star dims for seconds while an asteroid passes in front of
> it), predicted from TESS's own orbit. It is a **detection** result. It supersedes version 1
> (sci:sha256:dc945b61d282e3507c8d1bdc2427e505e5150ff5fedbedda317f3adca226888a), whose counts were provisional
> because only 64.5% of the planned yield of Gaia DR3 stars with G 13-15 had been fetched.
>
> **Main result.** With the G 13-15 star coverage completed, the FFI lane was re-run end to end under the detection
> rule frozen on 26 November 2026 (`files/threshold_v3_ffi.json`, sha256 b6ab95ae..., not regenerated): z <= -5 in
> the predicted frame, plus a pixel vet, rank 1 among the light curve's control frames, and isolation. **14 events
> pass** (12 in v1); **all 12 v1 detections are recovered** with identical photometry and none is lost. The forward
> model expected **15.85** (Poisson probability of 14 or fewer: 0.38). The 2 new events are main-belt asteroids
> crossing stars in the G 13-15 bin: **(36) Atalante** (sector 67, 2023-07-23, z -7.55) and **(506) Marion**
> (sector 103, 2026-05-06, z -6.30). 3 candidates fall below the rule, one of them new ((906) Repsolda, z -4.86). No
> occultation by a trans-Neptunian object (TNO) or Centaur was found (0.72 and 0.023 expected).
>
> **Main caveats.** The 2 new events were re-checked independently by two AI agents, one per event, each blind to the
> project's conclusion and told to try to refute it (section 5). **(36) Atalante: real**; its measured amplitude,
> 2.70%, is slightly below the 2.90% predicted at the event's read phase. **(506) Marion: inconclusive** on depth and
> significance. The occultation itself is geometrically certain (an independent JPL Horizons query gives a miss of
> 21.3 mas inside the 30.7-mas shadow radius) and the dip is not an artefact, but the measured amplitude, 3.12%, is
> about 1.9 times the 1.67% predicted at the read phase, so the depth is noise-boosted and **unreliable**; injections
> of the predicted signal reached the threshold in only 7% of trials (section 4.2). Both remain "detections" in v1's
> grading. Both pass the same automated rule and vetting as the v1 detections, and the common-mode and
> matched-null-stratum tests (section 4.2). The new candidate was not re-checked. Each event is a single 200-s frame,
> so **no chord or size is claimed**. The grades that v1's adversarial check gave the 12 earlier events still apply: 6
> secure, 5 detections (one method-dependent, one marginal) and (210) Isabella probable. The rule's declarations are
> time-stamped log lines, not a hashed pre-registration, and 10 of the 12 v1 detections were known before it was
> declared (section 3.3); the 2 new events and the new candidate were first predicted and measured in v2, 11 days
> after the rule was frozen.

Drafted on 7 December 2026 by an AI agent of the project's publishing hub from the project's result files, code and
notes (v2 files written on 7 December 2026; v1 files and its adversarial check of 26 November 2026). No new analysis was
run for this record, except that the hub built the shipped event table from the project's files (section 8), converted
the predicted times to UTC, compared the v1 and v2 files row by row, recomputed the Poisson probabilities and the
false-alarm budget for the larger v2 trial set (section 4.5), counted the G 13-15 approaches in the v1 and v2
screens, the v2 selection and the v2 values of the 73 dropped predictions, and re-ran v1's local arXiv metadata search
(section 7). The project's AI agents fact-checked the draft on 7 December 2026 and supplied the re-check results and
the v2 check files cited here.

## What changed since v1

| item | v1 (26 Nov 2026) | v2 (7 Dec 2026) |
|---|---|---|
| G 13-15 star coverage of the planned yield | 64.5% (fetch stopped: the catalogue mirror was slow) | complete (progress log: planned yield fraction 1.0 in every body group; 696,935 stars) |
| approaches screened | 126,804 (3,793 on 3,784 distinct G 13-15 stars) | 142,614 (19,603 on 19,553 distinct G 13-15 stars; 5.2 times) |
| selected predictions (in-path A / near-path B / lottery C) | 999 (50 / 230 / 719) | 2,154 (80 / 279 / 1,795) |
| measured | 895 | 1,896 |
| events passing the frozen rule | 12 | 14 (the same 12 plus Atalante and Marion) |
| candidates (z <= -4, vet, rank 1, below the rule) | 2 ((9431) Pytho, (2014 YR72)) | 3 (the same 2 plus (906) Repsolda) |
| expected detections (sum of P_occ x P_det) | 13.38 | 15.85 |
| detection rule | threshold v3, declared 26 Nov 2026 | the same file, byte-identical (sha256 b6ab95ae...) |
| matched null and frame-level null | `null_measurements.csv`, `threshold_v3.json` | the same files, byte-identical |

- **Why coverage was incomplete, and the RA-wrap bug.** In v1 the G 13-15 star fetch from the CfA VizieR mirror was
  stopped at 64.5% of the planned yield because the mirror was slow (progress log, 26 November 2026, 17:18:59Z). On 7
  December the fetch was run to the end: 31,513 of 31,626 planned query boxes came back. The other 113 failed. 89 of
  them were boxes straddling RA = 0: the planner passed RA bounds near 366-367 deg, the fetcher centred the query near
  RA 367 deg instead of about 7 deg, and the mirror returned a header-only reply that the fetcher counted as
  truncated. About 24 were thin track boxes with no G < 13 star (n13 = 0), to which the planning model gives almost
  no yield; there the mirror dropped the connection. Per the progress log the 113 boxes carried 0.058% of the planned
  yield (0.0112 of 19.42 expected events). They were re-fetched by a one-off script
  (`code/occult2/deepffi/repair_wrap_boxes.py`) that normalises the query-centre RA into 0-360 deg and uses longer
  timeouts. For a box with n13 = 0 that script records the box as empty when the mirror returns no data table or
  fails. The progress log then reports 0 boxes missing. The fetcher module itself (`gaia_vizier.py`) was last
  modified on 26 November 2026, so the normalisation lives only in the repair script. The bug therefore explains a
  0.058% sliver, not the 35.5% gap; the gap was closed by finishing the fetch. None of the three new events' stars
  lies near RA = 0. The regenerated screen (`screen_all.parquet`) shows the effect: approaches to G 13-15 stars rose
  from 3,793 to 19,603, on 3,784 and 19,553 distinct stars (5.2 times; counted by the hub from the v1 and v2
  screens).
- **The unrelated covariance-loader change.** For two TNOs designated in 2025 (2025 ND193 and 2025 NY191), the
  Small-Body Database (SBDB) returns a covariance block without an `elements` sub-key, which crashed the loader.
  `covariance.py` now falls back to the orbit's elements (code comment dated 7 December 2026). Per the progress log
  both are far misses (miss-to-radius ratio 581 and 855) and not targets, and v1 bodies are unaffected.
- **The 12 v1 detections.** Row by row, their photometry (z, rank, depth, vet, P_det) is identical in v1 and v2; the
  photometry was reused from v1's cached measurements (progress log). Only the orbit-uncertainty columns changed,
  because the covariance Monte Carlo was re-run: for example P_occ of (4489) Dracius 0.930 -> 0.893, (772) Tanete
  0.550 -> 0.509, (1093) Freda 0.894 -> 0.907. Over the 926 predictions common to both versions, no category, result,
  z or P_det changed; P_occ changed in 857 (by at most 0.050), and their summed expectation moved from 13.381 to 13.380.
- **Predictions added and dropped.** 1,228 predictions are new in v2 (1,206 on G 13-15 stars and 22 on G < 13 stars;
  2.47 expected detections; they hold the 2 new events and the new candidate). 73 v1 predictions were not selected
  again (53 on G < 13 stars; none was a detection or candidate; 0.0018 expected detections together). In v1 they had
  been selected on P_occ values near the selection limits (35 near-path with P_occ 0.010-0.033 from
  condition-code-model sigmas, 38 lottery with P_occ 1.0e-4 to 8.9e-4); all 73 approaches are still in the v2
  screen. In v2 all 73 have P_occ < 0.01 (minimum 0, median 9.9e-5, maximum 0.00995), and none meets a v2 A, B or C
  cut: none has a miss-to-radius ratio below 3 (the smallest is 4.2), none has P_occ >= 0.01, and none is an outer
  body with P_occ >= 1e-4 and best-case SNR >= 3 (`dropped73_v2_poccs.csv`; counts checked by the hub). They are
  marginal outer bodies (36 TNOs, 35 Jupiter Trojans, 2 Centaurs; 53 with condition-code-model sigmas) that, per the
  project, the fuller v2 statistics put just below the selection limits.
- **Regression against round 1 (21 November 2026).** `regression_vs_round1.csv` compares 8,540 G < 13 approaches
  common with round 1: miss distances agree to a median of 3.4e-5 mas (maximum 0.0093 mas), closest-approach times
  to a median of 4.0e-5 s (maximum 0.81 s). The file is byte-identical to the one in the v1 snapshot; the G < 13
  screen was not re-run.
- **Expected against observed by class**: section 4.4.
- **Not changed:** the fast-cadence lane (20-s and 2-min target light curves; one formal detection, (33695) 1999 KH3,
  a candidate after v1's check), v1's adversarial check and its grades, and the entries outside the FFI rule
  ((888) Parysatis, (165) Loreley; section 4.7). The FFI lane's `summary.json` was not regenerated for v2 and still
  holds v1's numbers.

## 1. Question

Does the eight-year TESS archive contain stellar occultations by known asteroids, Jupiter Trojans, TNOs or Centaurs
at the times and places predicted from TESS's position? If so, how many, and does the number agree with what the
orbits and the instrument predict? Version 2 asks whether the answer holds when the fainter (G 13-15) stars are
complete.

## 2. Data

- **TESS images.** SPOC-calibrated FFIs (MAST), sectors 1-110 (sector 110 up to 2026-11-13), read by byte range from
  the AWS Open Data copy of the MAST TESS archive; 200-s, 600-s and 1800-s FFIs, depending on the mission phase.
- **Small bodies.** SBDB orbits with covariances, fetched on 2026-11-26 with full-precision elements: 21,463 bodies
  (every TNO, Centaur and Jupiter Trojan with condition code 0-7, and the 643 numbered bodies of other classes with a
  diameter of 50 km or more). For v2, covariances were fetched for 928 more bodies, so that all 6,279 bodies on the
  covariance list have one (progress log).
- **Stars.** Gaia DR3: all-sky for G < 13 (7,369,627 stars, unchanged from v1), and G < 15 stars from the Gaia DR3
  catalogue (I/355/gaiadr3) at the CfA VizieR mirror along the track segments that can give a detectable event. v1
  used 393,455 such stars (64.5% of the planned 13 <= G < 15 yield); v2 uses 696,935 (the complete plan; progress
  log). Gaia values are used in the analysis but not shipped (section 9).

## 3. Methods

### 3.1 Prediction and selection

The orbits were integrated with ASSIST (DE440 planetary ephemeris plus 16 large asteroids, with general relativity)
on a 4-day grid, and positions were computed as seen from TESS. The chance that the shadow touched TESS (P_occ) comes
from 256 clones drawn from the SBDB covariance where one was fetched; in-path and near-path approaches without one use
the JPL Horizons error ellipse (quantity 37, with position angle = 90 deg - Theta), and lottery approaches the median
clone sigma for their group and condition code. The screen keeps approaches with a miss below 12 arcsec for outer
bodies and below 6 arcsec for main-belt bodies. Three categories are measured: in-path predictions (A), near-path
predictions (B: miss-to-radius ratio 1-3 or P_occ >= 0.01) and lottery predictions of outer bodies (C:
1e-4 <= P_occ < 0.01, searched over a window of +-3 sigma_t). The v2 pipeline is archived in the project's code
folder: `run_v2_g15_chain.sh` (screen, covariance and target preparation for the G 13-15 stars) and `run_v2_tail.sh`
(covariance run, target preparation, assembly of the target list, measurement and analysis with the frozen
threshold); the selection logic is in `build_targets.py` and `prep_targets.py`. The authoritative v2 selection,
`targets_abc_all_v2.parquet`, has 2,154 rows, exactly the prediction keys of the v2 `events_all.csv` (A 80, B 279,
C 1,795; checked by the hub). Its G < 13 subset is byte-equal to v1's (progress log).

### 3.2 Photometry and vetting

A per-pixel quadratic-in-time reference from the 5 good frames on each side, with the event frame excluded; a
template-weighted amplitude A, normalised by the robust scatter of the same statistic over the light curve's control
frames (good frames more than 2 frames from the event) to give z; and a pixel vet (the deficit image must be centred
within 0.5 px of the star and correlate with the star's image above max(0.6, the control frames' 95th percentile)).
The onboard cosmic-ray mitigation (CRM), which drops the highest and lowest 2-s read in each group of 10 reads, is
modelled read by read. **Depth** in this record is the measured deficit divided by the dilution (the star's share of
the template flux), as in v1 (project column `frac_dilcorr`). **Predicted depth** is the project's `deficit_pred`:
the CRM deficit for the predicted chord at the nominal impact parameter, averaged over the read phase, for the star
alone. (v1's catalogue gave the predicted depth at the predicted read phase instead, which is not in the v2 files;
for the 12 v1 detections the two agree within 11%, except for the grazing (772) Tanete, where the phase value is
1.66 times larger.) The project's public summary of v2 quotes the amplitude before the dilution correction (2.7% for
Atalante and 3.1% for Marion); the dilution-corrected depths are 3.29% and 3.93%.

### 3.3 The frozen rule, and when it was declared

All declarations are lines in the project's progress log (UTC, 26 November 2026). None was hashed when written; the
threshold file has been byte-identical since (sha256 b6ab95ae4355c46514061272a48379a33afd3f3c2c3144161d7581de87a680ca
in v1, the v1 snapshot and v2).

- The rule was declared at 16:05:15Z with Z_THR = min(-5, Z_F, Z_N). Applied to the matched null it gave an unusable
  threshold (minus infinity), so it was amended at 16:46:32Z (v2: the false-alarm rate counts only vet-passing control
  frames, and rank 1 is required) and at 16:52:32Z (v3: isolation added; neither neighbouring frame may have
  z <= -3 unless the predicted chord +-3 sigma_t reaches it). The v3 threshold, z <= -5.0 for a single predicted
  frame in every FFI product, was written at 16:52:55Z. The value -5.0 is the floor of the first declaration: the
  null-derived terms did not make it stricter in any product. Window thresholds for lottery predictions are stricter
  (section 4.5).
- **Not fully blind in v1.** At 16:02:13Z, before any declaration, the photometry and vet were validated on events
  known from round 1 (21 November 2026); 9 of the 12 v1 detections were among them, and (772) Tanete was also known.
  So 10 of the 12 were known before the rule was declared; the rule was blind for (344) Desiderata and (210) Isabella.
- **v2.** The rule file was reused unchanged (progress log: "FROZEN threshold_v3.json ... NOT regenerated"). The
  stars of the 2 new events and of the new candidate were not in v1's screen (no approach to them in v1's
  `screen_all.parquet`), so these predictions were first made and measured in v2, on 7 December 2026, 11 days after
  the rule was frozen.
- **Detection probability.** P_det is the fraction of injected occultations of the predicted depth (times the
  dilution) recovered at the threshold with a passing vet. The expected number of detections in a class is the sum of
  P_occ x P_det over its measured predictions.

### 3.4 Grades

The project's files label every event that passes the rule "detection". The project's public summary of v2 calls all
14 "secure". This record keeps v1's grades, which v1's adversarial check assigned (secure: passes the rule with
z <= -8 and an independent re-measurement agrees; detection: passes the rule; probable: strong signal outside a
declared trial family, or a formal pass that is physically marginal or method-fragile; candidate: fails one declared
criterion). The grades were set after the v1 results were known. The 2 new events are labelled "detection" with
their re-check status.

## 4. Results

### 4.1 Events (all 14 that pass the rule, and the 3 candidates)

Columns: v1 record id; body; TESS sector; predicted mid-time of the occultation as seen from TESS (UTC; the frame that
contains it starts up to 200 s, or 600 s for Pytho, earlier); depth in % with 1-sigma error (predicted depth in
brackets); z; rank among the light curve's control frames (1 = deeper than all of them) and number of control frames;
the deepest control frame's z; the star's Gaia DR3 source_id; grade. Values from `files/occultation_events_v2.csv`.

| v1 id | body (class) | S | predicted mid-time UTC | depth % (pred.) | z | rank / controls | deepest control z | Gaia DR3 source_id | grade |
|---|---|---|---|---|---|---|---|---|---|
| TOCC-01 | (488) Kreusa (MBA) | 72 | 2023-11-30 18:22:12.1 | 7.59 +- 0.25 (6.99) | -30.53 | 1 / 124 | -3.08 | 3424757959203232512 | secure |
| TOCC-02 | (241) Germania (MBA) | 71 | 2023-10-30 21:23:17.7 | 6.57 +- 0.36 (5.40) | -18.19 | 1 / 207 | -7.72 | 68998580891553024 | secure |
| TOCC-03 | (4489) Dracius (Trojan) | 72 | 2023-11-13 03:01:58.7 | 4.25 +- 0.26 (2.02) | -16.33 | 1 / 208 | -2.91 | 3397952071876972160 | secure |
| TOCC-04 | (804) Hispania (MBA) | 103 | 2026-05-07 04:54:12.0 | 8.32 +- 0.52 (8.27) | -15.85 | 1 / 207 | -3.30 | 5952756850504673408 | secure |
| TOCC-05 | (45) Eugenia (MBA) | 98 | 2025-12-06 14:01:27.6 | 4.74 +- 0.42 (6.51) | -11.17 | 1 / 207 | -4.56 | 3389677289102279168 | secure |
| TOCC-06 | (886) Washingtonia (MBA) | 66 | 2023-06-28 12:26:19.3 | 2.33 +- 0.26 (1.53) | -9.10 | 1 / 184 | -3.44 | 5975416307611098880 | secure |
| TOCC-07 | (344) Desiderata (MBA) | 91 | 2025-04-24 19:51:56.9 | 3.16 +- 0.38 (4.86) | -8.30 | 1 / 208 | -4.41 | 6046491213140946688 | detection (method-dependent) |
| TOCC-08 | (209) Dido (MBA) | 67 | 2023-07-04 23:45:51.0 | 2.31 +- 0.29 (6.10) | -7.93 | 1 / 208 | -2.77 | 6749815472473940608 | detection |
| new | **(36) Atalante (MBA)** | 67 | 2023-07-23 10:58:51.3 | 3.29 +- 0.44 (4.34) | -7.55 | 1 / 208 | -3.19 | 6662104230171737472 | detection; independent re-check: real |
| new | **(506) Marion (MBA)** | 103 | 2026-05-06 23:39:03.0 | 3.93 +- 0.62 (1.94) | -6.30 | 1 / 208 | -2.80 | 6004578414001666816 | detection; independent re-check: inconclusive (depth unreliable) |
| TOCC-09 | (772) Tanete (MBA) | 93 | 2025-06-27 05:32:31.9 | 1.40 +- 0.22 (0.18, graze) | -6.26 | 1 / 208 | -3.85 | 6704222367403051648 | detection |
| TOCC-10 | (1093) Freda (MBA) | 91 | 2025-05-01 01:50:18.7 | 1.71 +- 0.27 (2.39) | -6.23 | 1 / 208 | -3.10 | 6260577809374165248 | detection |
| TOCC-11 | (210) Isabella (MBA) | 71 | 2023-10-30 12:21:59.7 | 3.64 +- 0.67 (7.91) | -5.44 | 1 / 89 | -3.79 | 3442149179435784064 | probable (v1 check, post hoc) |
| TOCC-12 | (1323) Tugela (MBA) | 71 | 2023-11-02 18:48:23.5 | 1.70 +- 0.32 (2.03) | -5.32 | 1 / 208 | -2.30 | 164978627371745536 | detection (marginal) |
| new | (906) Repsolda (MBA) | 91 | 2025-05-04 00:52:05.6 | 3.58 +- 0.74 (3.14) | -4.86 | 1 / 208 | -2.95 | 6029407581277257728 | candidate (below -5), not independently re-checked |
| TOCC-16 | (9431) Pytho (Trojan) | 42 | 2021-09-14 08:43:17.1 | 0.48 +- 0.10 (0.45) | -4.61 | 1 / 158 | -2.59 | 24910264856578048 | candidate (600-s frame) |
| - | (2014 YR72) (TNO) | 97 | 2025-11-07 16:56:57.3 | 1.47 +- 0.34 (0, lottery) | -4.29 | 1 / 247 | -4.13 | 5142800987055991168 | lottery window candidate, noise level |

- Every event is in one 200-s frame, except Pytho (one 600-s frame). All 14 events that pass are rank 1, pass the
  vet and are isolated. For the 3 candidates the depth is the hub's computation with the project's formula
  (measured amplitude divided by the dilution); for the 14 it is the project's value.
- Stars: Desiderata, Isabella, Atalante, Marion and Repsolda are on stars in the G 13-15 bin; the others on G < 13
  stars (Gaia DR3).
- (2014 YR72) is a lottery prediction (P_occ 2.5e-4) searched over a 129-frame window; its window minimum, z -4.29,
  is far from the window threshold of -9.35 that applies to it. It is noise-level, as in v1.

### 4.2 The two new events

Both are in-path predictions with P_occ 1.000, on stars that v1 did not have, in 200-s frames.

- **(36) Atalante**, sector 67, camera 1, CCD 1; predicted mid-time 2023-07-23 10:58:51.3 UTC, 20.1 s into the
  frame that starts at 10:58:31.2. SBDB diameter 132.8 km; asteroid V 13.0 (Horizons); predicted chord crossing
  9.6 s. Depth 3.29 +- 0.44% against 4.34% predicted (0.76 times). z -7.55, deeper than all 208 control frames (the
  deepest is -3.19); neighbouring frames z +2.19 and +3.12; vet: centroid 0.26 px from the star, correlation 0.81
  against a control 95th percentile of 0.50. Aperture statistics: z -6.24 (radius 1.5 px) and -6.37 (2.5 px).
  Injections of the predicted signal into this light curve were recovered in every trial (P_det 1.0; median
  injected z -9.81). At the event's read phase the predicted amplitude is 2.90% (3.53% for the star alone;
  `vet_detail_new_events_v2.csv`), against the measured 2.70 +- 0.36% before the dilution correction: slightly
  below the prediction, and consistent with it.
- **(506) Marion**, sector 103, camera 1, CCD 4; predicted mid-time 2026-05-06 23:39:03.0 UTC, 192.1 s into the
  frame that starts at 23:35:50.8 (the project's public summary gives 23:36, the frame start). SBDB diameter 105.9 km;
  asteroid V 14.0; predicted chord crossing 5.4 s. Depth 3.93 +- 0.62% against 1.94% predicted (2.0 times). z -6.30,
  deeper than all 208 control frames (the deepest is -2.80); neighbouring frames z +0.39 and +3.38; vet: centroid
  0.15 px, correlation 0.80 against 0.42. **Aperture dependence:** z -6.09 at radius 1.5 px and -5.33 at 2.5 px,
  against -6.30 for the template statistic; the 2.5-px aperture deficit, normalised by the project's star-flux
  estimate for that aperture (`frac_ap25`), is 6.0%, against 2.8% for Atalante. The independent re-check (section 5)
  traced this to crowded-field photometry, not to the event: the star's template sum falls with aperture radius
  (7 neighbouring stars and the background), which inflates `frac_ap25`, and a weaker z in the larger aperture is
  the normal loss of signal-to-noise for a point source. Injections of the predicted signal reached the threshold in
  6.7% of trials (P_det 0.067; median injected z -3.08), so Marion was an a-priori unlikely detection. **Depth
  excess:** at the event's read phase the predicted amplitude is 1.67% (2.09% for the star alone;
  `vet_detail_new_events_v2.csv`); the measured 3.12 +- 0.50% before the dilution correction is about 1.9 times
  that, 2.9 sigma by the hub's computation (the re-check's log entry gives 2.38 sigma against a geometric depth of
  1.94%). The re-check judged the excess a favourable noise fluctuation, as expected for a threshold-selected event
  with P_det 0.067, so Marion's depth and significance are unreliable.
- **No chord or size claim.** The deepffi events are single 200-s frames. The frame time is about 20-40 times the
  predicted chord crossing (9.6 s for Atalante and 5.4 s for Marion), so the chord length is not resolved. For Marion,
  the model chord that the project's code derives from the measured depth (phase-averaged inversion, `chord_km_mid`)
  is 126.9 km (1 sigma 104.0-159.6 km), already longer than its SBDB diameter of 105.9 km. Version 2 therefore makes
  no chord or size claim. A future size test would need a rule frozen in advance and data that resolve the chord,
  such as the 20-s fast-cadence lane.
- **Common-mode, matched-null-stratum and Horizons checks of the new events: run, both pass**
  (`vet_detail_new_events_v2.csv`, `horizons_check_new_events_v2.csv`). Common mode (the other stars in the cutout
  at the event frame): Atalante's 5 have z from -0.34 to +2.00, Marion's 7 from -1.45 to +2.03, so neither dip is a
  field-wide systematic. Matched-null stratum (the test v1 ran on its events, `vet_detail_p1.csv` and
  `vet_detail_p2.csv`): 0 of 194 (Atalante) and 0 of 196 (Marion) matched null approaches reach the event's z with a
  passing vet and rank 1; the deepest null in each stratum is z -3.39. v2 JPL Horizons cross-check: for Atalante a
  miss of 19.72 mas (miss-to-radius ratio 0.43, P_occ 1.000) and closest approach 0.03 s before the prediction; for
  Marion 21.31 mas (ratio 0.69, P_occ 0.998) and 0.11 s after it. The independent re-check (section 5) also covered
  artefacts, the 208 control frames, its own JPL Horizons query, star identity and variability, and depth
  plausibility, including Marion's aperture dependence.

### 4.3 The candidates

(906) Repsolda (new; sector 91, 2025-05-04) passes the vet, is rank 1 and isolated, but z -4.86 is above the -5.0
threshold; P_det 0.13. (9431) Pytho (sector 42, 600 s; z -4.61, P_det 0.27) is unchanged from v1 except for its
P_occ (0.925 -> 0.937). (2014 YR72) is described in section 4.1. Candidates are reported and not counted.

### 4.4 Expected against observed

Sum of P_occ x P_det over the measured predictions, by class and star stratum (`files/expected_vs_observed_ffi_v2.csv`,
a verbatim copy of the project's file; v1 values from the v1 snapshot's file, which is byte-identical to the one v1
shipped).

| class | stars | v1 expected | v1 observed | v2 expected | v2 observed | v2 candidates |
|---|---|---|---|---|---|---|
| main belt | G < 13 | 8.965 | 9 | 8.977 | 9 | 0 |
| main belt | G 13-15 | 2.704 | 2 | 4.458 | 4 | 1 (Repsolda) |
| Jupiter Trojans | G < 13 | 1.218 | 1 | 1.198 | 1 | 1 (Pytho) |
| Jupiter Trojans | G 13-15 | (none selected) | - | 0.480 | 0 | 0 |
| TNOs | G < 13 | 0.474 | 0 | 0.477 | 0 | 1 (2014 YR72) |
| TNOs | G 13-15 | 0.004 | 0 | 0.238 | 0 | 0 |
| Centaurs | G < 13 | 0.016 | 0 | 0.016 | 0 | 0 |
| Centaurs | G 13-15 | 0.001 | 0 | 0.007 | 0 | 0 |
| **total** | | **13.38** | **12** | **15.85** | **14** | **3** |

- By category, the 4 main-belt G 13-15 detections (Desiderata, Isabella, Atalante, Marion) all come from the 49
  in-path predictions on those stars (41 measured), which carry 4.44 expected detections; the near-path ones carry
  0.015.
- Poisson probabilities (hub computation): 14 or fewer for 15.85 expected, 0.38 (v1: 12 or fewer for 13.38, 0.42);
  main belt 13 or fewer for 13.43, 0.53; Trojans 1 or fewer for 1.68, 0.50; TNOs none for 0.72, 0.49.
- Single predictions follow the model less well than the totals, as in v1: (978) Aidamina in sector 91 (P_occ 1.00,
  P_det 0.97) gave z +1.48, and a second (209) Dido event on a G 13-15 star in sector 67 (P_det 0.93) z -3.64.
  (772) Tanete counts as observed with P_det 0 at its nominal grazing geometry, and Marion with P_det 0.07.
- The swept-area TNO estimate of v1 (about 1.34 TNO occultations of G < 13 stars in sectors 1-110) is in the
  project's `summary.json`, which was not regenerated for v2.

### 4.5 Statistics: false-alarm rate and control distribution

From `threshold_v3.json` (unchanged since 26 November 2026). The frame-level null is the vetted control frames of 400
null light curves. F3 counts control frames that pass the vet, are rank 1 and are isolated.

| product | null frames | vet & rank 1 & isolated, z <= -4.5 | their z | vet & isolated | trials counted at declaration: single-frame (A/B) / windowed (C) | Z_THR |
|---|---|---|---|---|---|---|
| 200 s | 52,343 | 2 | -5.02, -4.53 | 4 | 165 / 479 | -5.0 |
| 600 s | 16,164 | 1 | -4.68 | 1 | 73 / 133 | -5.0 |
| 1800 s | 3,288 | 1 | -24.54 | 6 | 16 / 57 | -5.0 |

- Single-frame rule: Z_THR(product) = min(-5, the z at which n_trials x max(F3(z), 3/N_frames) <= 0.05). Window
  thresholds (lottery predictions, n_win frames) in the file: 200 s -5.0 (n <= 2), -5.8 (5), -7.65 (10-20), -8.7
  (100), -9.35 (200), -10.0 (400); 600 s -5.0 (n <= 5), -6.9 (20), -10.15 (100); 1800 s -15.05 (1), -24.55 (3-20),
  -31.2 (100).
- Matched null at the predicted frame (`null_measurements.csv`, unchanged): of 1,625 measured control approaches, 5
  have z <= -4 and 3 have z <= -5 (deepest -16.52); 1 passes the vet at z <= -4 and none at z <= -5.
- Per event, the control distribution is summarised in section 4.1 (number of control frames, rank, deepest control
  frame).
- **The larger v2 trial set (hub computation, not in the project's files).** v2 measured 216, 84 and 20 A/B
  predictions (200, 600, 1800 s; a few of them searched over a window) against the 165, 73 and 16 counted at
  declaration. With the rule's own bound,
  the expected false detections at z <= -5 are 216 x 3/52,343 = 0.012, 84 x 3/16,164 = 0.016 and 20 x 3/3,288 = 0.018,
  each below the rule's 0.05, so the -5.0 floor still meets the rule's own criterion. For the lottery windows, v2
  measured 1,317, 208 and 51 predictions against 479, 133 and 57 at declaration; scaling the declared 0.05 budget by
  these ratios gives at most 0.14 (200 s) and 0.08 (600 s) expected false window detections. No lottery prediction
  passed, so this changes no count.

### 4.6 Sizes

No size claim is made for any body in this version. From v1, unchanged: the TESS chord of (4489) Dracius at the
predicted read phase, 105-116 km (1 sigma; v1 snapshot `detections.csv`), exceeds its SBDB diameter of 76.6 km at any
impact parameter, which was already known from other diameters and ground chords (v1, section 4.3); chords carry
systematic errors of 10-20% for clean events and up to a factor of 2 when the asteroid is bright and slow (v1's
check).

### 4.7 Entries outside the FFI rule (from v1, unchanged)

From the v1 catalogue (`results/occult2/catalogue.csv`, unchanged since v1); not re-measured for v2.

| v1 id | body | S | frame / cadence | statistic | grade after v1's check |
|---|---|---|---|---|---|
| TOCC-13 | (888) Parysatis (MBA; 44.7 km, below the 50-km cut, not a declared trial) | 87 | 200 s | z -11.86, rank 1 of 207 | probable (post hoc) |
| TOCC-14 | (33695) 1999 KH3 (MBA; fast-cadence lane) | 70 | 2-min | S 5.14 against a threshold of 4.80 | candidate |
| TOCC-15 | (165) Loreley (MBA) | 92 | 200 s | z -5.87, rank 1 of 207, fails the pixel vet (still so in v2) | probable (post hoc) |

## 5. Controls and checks

**Controls in the analysis.** Matched null of 1,809 control approaches (none of the 1,625 measurable ones passes the
vet at z <= -5 in the predicted frame); vetted frame-level null; rank among control frames; isolation; injections.

**v1's adversarial check (26 November 2026).** A separate AI agent with its own code reproduced all 16 v1 catalogue
mid-times with its own JPL Horizons geometry (to 0.23 s or better), declared its own replication rule before reading
its re-measurement, and replicated 5 of the 12 FFI detections under it (weakened 3, did not replicate 4, mostly from
its baseline choice); with a statistic like the FFI lane's it reproduced 11 and moved (210) Isabella to probable, post
hoc. It found that the reference image of slow, bright asteroids holds their light, which biases their depths low.
Its overall verdict, in its words: "The core result holds, but several claims are overstated." Details: v1, section 5.

**v2.** The re-run is the project's own; as a whole it was not re-checked by a second agent. It inherits v1's check
for the method and the threshold. The 2 new events and the new candidate pass the same automated vetting. The
row-by-row comparison of v1 and v2 (section "What changed since v1") found the 12 v1 detections unchanged.

**Independent re-check of the 2 new events (requested by the hub; done on 7 December 2026).** Two AI agents, one per
event, each blind to the project's conclusion and told to try to refute it; scope: artefacts, the 208 control frames,
an independent JPL Horizons query, star identity and variability, and depth plausibility, including Marion's aperture
dependence. Their files are in the project's results folder (`recheck_v2/atalante/`, `recheck_v2/marion/`; cited
with sha256 in `files/project_files_sha256.csv`).

- **(36) Atalante: real.** The checker's notes (`recheck_v2/atalante/NOTES.md`; also the progress log, about
  15:45 UTC) give the verdict "REAL - survives refutation", with all 5 checks passing: the difference image at the
  event frame is a single negative blob centred on the star (correlation 0.809 against a control 95th percentile of
  0.498), not a cosmic ray or hot pixel; z -7.55, rank 1 of 208, every frame unflagged; the checker's own JPL
  Horizons query (TESS as observer) gives closest approach at 2023-07-23 10:58:51.25 UTC, within 0.04 s of the
  prediction, with a miss of 19.74 mas inside the 45.57-mas shadow radius; the star's identity and Gaia DR3 quality
  flags are clean; and a forward model at the correct read phase predicts 2.90% (before the dilution correction)
  against the measured 2.70 +- 0.36%, slightly under the prediction.
- **(506) Marion: inconclusive** on depth and significance, not on whether the event happened. The verdict is in the
  progress log (about 15:55 UTC); `recheck_v2/marion/` holds the checker's code and raw Horizons output. The
  artefact, orbit-and-timing and star-identity checks pass; the control comparison passes within the light curve
  but was rated unclear across the survey, and the depth check unclear. The checker's own JPL Horizons query puts
  closest approach 0.11 s after the prediction with a miss of 21.32 mas, well inside the 30.7-mas shadow radius, so
  an occultation of this star is geometrically certain; the star's Gaia DR3 quality flags are clean. The aperture
  dependence is a crowded-field photometry effect, not evidence against the event (section 4.2). But the measured
  depth exceeds the prediction (section 4.2), and the checker attributes about 38% of the z of -6.30 to a favourable
  noise fluctuation, expected for a threshold-selected event with P_det 0.067. In the progress log's words, the
  occultation occurred but the detection is "noise-boosted and not cleanly confirmable". Marion stays a "detection"
  in this record, with an unreliable depth and no size or chord claim.
- **(906) Repsolda**, the new candidate, is not part of the requested re-check.

**Public statements.** On 7 December 2026 the project's public live-updates page reported v2 (entry u91). It says
that v1 reached only 64.5% of the planned G 13-15 rows "because of a right-ascension-wrap bug in the fetcher"; the
project's own progress log shows that the v1 fetch was stopped for speed and that the bug affected 113 boxes with
0.058% of the planned yield. It calls all 14 events "secure" (section 3.4). Its figure plots the amplitude before
the dilution correction against the predicted depth for the star alone (section 8). These statements are those of
the version read for this record (cited by sha256); per the progress log, the project corrected all three later on
7 December 2026. The page is not a citable record.

## 6. Limitations

- Every event is a single 200-s or 600-s frame; no chord is resolved and no size is claimed.
- The independent re-check found Atalante real (2.70% measured against 2.90% predicted at the read phase) but was
  inconclusive for Marion: its occultation is geometrically certain and not an artefact, and it passes the
  common-mode and matched-null-stratum tests, but its measured amplitude is about 1.9 times the phase-correct
  prediction (3.12% against 1.67%), with a 7% a-priori detection probability, so its depth and significance are
  noise-boosted and unreliable. The aperture dependence (z -6.09 to -5.33) was traced to crowded-field photometry.
  The new candidate was not re-checked.
- The declarations are time-stamped log lines, not hashed or published pre-registrations. 10 of the 12 v1 detections
  were known before the rule was declared; the grades were set after the v1 results were known.
- Single predictions follow the model less well than the totals (section 4.4).
- Completeness of the G 13-15 coverage rests on the progress log: the coverage accounting files in the results folder
  (`gaia15_segments_covered.parquet`, `gaia15_run_yield.parquet`) were not regenerated for v2; they are byte-identical
  to the v1 snapshot's (hub check) and, per the project, still show 64.5%. The regenerated screen supports the
  completion (approaches to G 13-15 stars rose from 3,793 to 19,603, on 5.2 times as many distinct stars). For boxes
  with no G < 13 star, the repair script recorded failed queries as empty.
- The FFI-lane `summary.json` was not regenerated.
- The windowed lottery search had about 2.7 times more 200-s trials than counted when its thresholds were declared;
  the scaled false-alarm budget is at most 0.14 against the declared 0.05, and no lottery prediction passed
  (section 4.5).
- No TNO, Centaur, satellite or ring was seen. Bodies of 25-50 km were not screened against G 13-15 stars (v1); the
  fast-cadence lane was not re-run.
- All analysis and checks were done by AI agents of the same model; no person reviewed the work or this record.

## 7. What is new and what is not

**New in v2.** Two more events of the same kind as v1's, by (36) Atalante (confirmed by an independent re-check) and
(506) Marion (re-check inconclusive: the occultation is geometrically certain, but its measured depth is
unreliable), and complete G 13-15 coverage, which brings the observed count (14) and the expected count (15.85) to
the full planned star list.

**Novelty, as in v1.** As far as v1's searches showed (arXiv metadata and NASA ADS, 26 November and 7 December 2026),
these are the first detections of stellar occultations by small bodies in TESS data, the first predicted small-body
occultations recovered from archival space-survey photometry, and the first space-based stellar occultations by
main-belt asteroids and by a Jupiter Trojan. For this record the hub re-ran v1's local arXiv metadata search on 7
December 2026 (titles and abstracts containing "occultation", newest version after 20 November 2026): the metadata's
newest entries are still dated 3-4 December 2026, and it returns the same two papers as for v1 (arXiv:2610.27453, a
ground-based occultation campaign, and arXiv:2611.28019, a lunar-occultation axion helioscope); neither is a
space-based small-body occultation. No new ADS search was run.

**Not new.**
- The idea of predicting occultations from TESS's position: Cassese et al. (2026, AJ 171, 136; arXiv:2601.02637) ran
  predictions for 13,313 target-asteroid pairs on 2-min and 20-s targets, report "no evidence of any occultations"
  and "did not embark on a systematic search". This lane extends the idea to field stars in full-frame images.
- Earlier space-based small-body occultations, all of another kind: targeted events (CHEOPS: Quaoar, Morgado et al.
  2022, A&A 664, L15; JWST: Quaoar, Proudfoot et al. 2025, PSJ 6, 146, and Chariklo, arXiv:2510.06366); blind sub-km
  Kuiper-belt events in HST Fine Guidance Sensor data (Schlichting et al. 2009, 2012); possible blind TNO events
  claimed in CoRoT light curves (conference abstracts, 2012 and 2014); and a serendipitous stellar occultation through
  the coma of comet 67P seen by Rosetta's Alice (Keeney et al. 2019, AJ 157, 173).
- The Dracius size excess (section 4.6).
- A blind TESS search for TNOs by image stacking (arXiv:2611.18452) is not an occultation search.
- The project's own published limit on serendipitous occultations by small, unknown Kuiper-belt objects in JWST
  guide-star and TESS 20-s data (sci:sha256:4d9b67061ed98dbfcac550d7d01c4ae22a4d8ade97a49cd9d33a24801397316f) is a
  different search (unknown bodies, no predictions).

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/occultation_events_v2.csv` | the 14 events that pass the rule and the 3 candidates: 17 rows, 66 columns; identifiers and the project's own values (what was removed is listed below) | `543be38490c40e5c15b1ce9bf380a9abe7f69e29f5fa6638faae63f3094f818c` |
| `files/expected_vs_observed_ffi_v2.csv` | expected (sum of P_occ x P_det) and observed counts by class, star stratum and category; verbatim copy of the project's `expected_vs_observed.csv` | `78ecb8b185334fddd3456abe877aa94adf2e481a98b37ba8b330d1f5b809bc1f` |
| `files/threshold_v3_ffi.json` | the frozen FFI threshold (v3) and its null numbers; verbatim copy, same bytes as in v1 | `b6ab95ae4355c46514061272a48379a33afd3f3c2c3144161d7581de87a680ca` |
| `files/project_files_sha256.csv` | path (relative to the project folder), content, size in bytes and sha256 of every project file this record cites | `ef135d3cd36b7912486bbbfe9174c21605ea4e19eca3aeb6557370e6334790af` |
| `LICENSE` | the SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

Description of `files/occultation_events_v2.csv` (written by the hub from the project's `detections.csv`, 14 rows and
119 columns, and `candidates.csv`, 3 rows and 107 columns):
- Kept or derived: identifiers (project key `tid`, v1 record id, body number and name, class, Gaia DR3 source_id,
  sector, camera, CCD, product, FFI file name); timing and geometry computed by the project (frame start, phase in
  frame, asteroid V from Horizons, distance, shadow speed, SBDB diameter and its source, condition code, miss distance,
  shadow radius, impact ratio, cross- and along-track sigma, sigma_t, sigma source); category, P_occ, P_det and
  expected; predicted and maximum chord crossing time (s); dilution, measured amplitude, depth and predicted depth;
  z, rank, control count and deepest control, neighbouring-frame z, aperture z (1.5 and 2.5 px), window statistics,
  the threshold used, vet values and flags, median injected z; the star stratum ("G<13" for the all-sky table,
  "G13-15" for the fetched stars); the grade after v1's check, and the re-check status. Added by the hub:
  `mid_time_pred_utc` (the project's TDB Julian date converted to UTC with astropy; it equals frame start plus phase to
  1 ms) and, for the 3 candidates, `depth_pct` and `depth_err_pct` from the project's formula (`depth_source` says
  which).
- Removed: Gaia DR3 values (`G`, `star_ra`, `star_dec`, `plx`, `ruwe`, `dup`, `nss`, `ipdfmp`, `varflag`, `bp_rp`,
  `sigma_pos_mas`, `brightest_nb_G_1p5px`, `n_nb_1p5px`), `T` (computed from Gaia G and BP-RP), `glim_run` (a G
  limit), and `noise_frac`, `snr_pred` and `snr_max` (computed from the star's G, so close derivatives of a Gaia
  value); `tmpl_flux` and `frac_ap25` (not needed; `frac_ap25` is quoted in
  prose); the duration and chord columns (`dur_*`, `chord_*_km`), because this version makes no chord or size claim;
  and columns not needed here (for example the motion rate and direction, heliocentric distance, phase angle, pixel
  position, mean and maximum central deficits, the injected fraction, and duplicated or status columns).
- The figure the project made for its public summary of v2 (`results/updates/figs/u91_occult2_v2.png`) shows no Gaia
  magnitudes, but it is not shipped: in the version read for this record (since replotted by the project), its title
  calls all 14 events "secure", and its panel (a) plots the amplitude before the dilution correction against a
  predicted depth for the star alone, which misplaces events with strong dilution (for example (804) Hispania,
  dilution 0.58: 4.8% against 8.3%). Its light curves are read from working files outside the project's results
  folder.

Project files cited, not shipped: `files/project_files_sha256.csv` (66 files, sha256 of each as read on 7 December
2026, including the v2 check files of the new events, the 18 files of the independent re-check in
`results/occult2/deepffi/recheck_v2/`, the v2 selection and its pipeline scripts, the G 13-15 coverage accounting
files, and `dropped73_v2_poccs.csv`; the progress log and the decision log are live files that the project may append
to). The v2 selection files (`targets_abc_all_v2.parquet`, `cov_out_v2.parquet`, `approaches_sigma_v2.parquet`)
contain Gaia star positions, parallaxes and magnitudes and are not shipped. `dropped73_v2_poccs.csv` holds identifiers
and the project's own values, but it is not shipped either: its `snr_max` column is computed from the star's G (see
above), and its summary is in "What changed since v1".

## 9. Data sources and provenance

- **TESS** (MAST, CC0 per MAST's data-use page): SPOC-calibrated FFIs, read anonymously from the AWS Open Data copy
  (registry.opendata.aws/tess). The FFI file of each event is in the shipped table.
- **JPL SBDB and Horizons** (no data licence stated; a citation is requested): SBDB query and lookup APIs on 2026-11-26
  (orbits, covariances, diameters) and, for v2, covariances of 928 more bodies (7 December 2026, per the progress log);
  Horizons with observer TESS (code -95) for error ellipses and, for v2, the cross-check of the 2 new events and the
  re-checkers' own queries. Integration with ASSIST; TESS orbit and camera geometry
  with tess-point and astropy.
- **Gaia DR3** (ESA, CC BY-NC 3.0 IGO; **not shipped**): G < 13 stars from an all-sky table queried from the ESA Gaia
  archive in round 1; 13 <= G < 15 stars from the Gaia DR3 catalogue (I/355/gaiadr3) at the CfA VizieR mirror, on
  2026-11-26 (v1) and in the fetch completed on 7 December 2026 (v2). The project kept no hash of these responses. To
  re-fetch: query `gaiadr3.gaia_source` (ESA Gaia archive) or VizieR I/355/gaiadr3 by the `gaia_dr3_source_id` in the
  shipped table.
- **Literature**: arXiv metadata (local copy, searched 7 December 2026).

## 10. Use of AI

AI agents (Claude Code) did all of this work: the predictions, the photometry, the star-fetch repair, the v2 re-run,
the checks and the drafting. v1's adversarial check (26 November 2026) and the two round-1 checks (21 November 2026)
were separate AI agents told to find errors, with their own code; they are not independent replications by people,
and they used the same model. The v2 re-run was done by the project's own agent. The independent re-check of the 2
new events was done by two more AI agents of the same model, one per event (section 5): Atalante real, Marion
inconclusive. This record was drafted by an AI agent of the project's publishing hub from the project's files, and
fact-checked by the tess project's AI agents on 2026-12-07; OK with fixes. No person reviewed the work or this
record. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **TESS.** This work uses data from the TESS mission, public at the Mikulski Archive for Space Telescopes (MAST).
  NASA's Science Mission Directorate funds the TESS mission. (Wording as in the project's earlier records.)
- **Gaia.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Credit:
  ESA/Gaia/DPAC (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1; Gaia Collaboration, Vallenari et al. 2023, A&A
  674, A1). Gaia data stay under ESA's CC BY-NC 3.0 IGO terms (hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544); no Gaia value is shipped.
- **VizieR.** "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23" (the
  text as shown on that page; Ochsenbein et al. 2000). Catalogue used: I/355 (Gaia DR3).
- **JPL Solar System Dynamics** (SBDB and Horizons): https://ssd.jpl.nasa.gov/about/ (no data licence stated; a
  citation is requested).

## References (short form)

- Cassese et al. 2026, AJ 171, 136; arXiv:2601.02637; doi:10.3847/1538-3881/ae346a.
- Gaia Collaboration, Prusti et al. 2016, A&A 595, A1; Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1.
- Keeney et al. 2019, AJ 157, 173 (Rosetta/Alice, comet 67P).
- Morgado et al. 2022, A&A 664, L15 (CHEOPS, Quaoar); Proudfoot et al. 2025, PSJ 6, 146 (JWST, Quaoar);
  arXiv:2510.06366 (JWST, Chariklo).
- Schlichting et al. 2009, 2012 (HST FGS); Doressoundiram et al. 2012, 2014 (CoRoT abstracts).
- arXiv:2611.18452 (TESS TNO search by stacking).
- Ricker et al. 2015 (TESS); Jenkins et al. 2016 (SPOC); Astropy Collaboration 2022; tess-point.
- Version 1 of this record: sci:sha256:dc945b61d282e3507c8d1bdc2427e505e5150ff5fedbedda317f3adca226888a.
