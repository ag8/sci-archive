# TESS images record 16 predicted stellar occultations by asteroids (6 secure, 5 detections, 3 probable, 2 candidates); 12 pass the full-frame-image rule (10 known beforehand); v1, counts provisional

> **Status.** Version 1 of a catalogue of stellar occultations by known small bodies (a star dims for seconds while
> an asteroid passes in front of it), found in archival images of the Transiting Exoplanet Survey Satellite (TESS)
> by predicting each shadow path as seen from TESS's own orbit. It is a **detection** result. The counts are
> provisional (last paragraph of this box).
>
> **Main result.** 16 events: after the project's adversarial check, 6 secure, 5 detections, 3 probable and 2
> candidates. All bodies are main-belt asteroids except two Jupiter Trojans, (4489) Dracius (secure) and (9431) Pytho
> (candidate). In the full-frame images (FFIs), 12 events passed a detection rule written in a time-stamped log
> before the new in-path photometry was read; the forward model expected 13.38 (the project's notes say 13.35;
> section 4.2). Ten of the 12 (all on G < 13 stars) were known from round 1 and its checks, and the photometry had
> been validated on 9 of them before the rule was declared, so only (344) Desiderata and (210) Isabella are blind
> detections. Under its own pre-declared replication rule the adversarial check replicated 5 of the 12 (including
> Isabella), weakened 3 and did not replicate 4, which it traced mostly to its baseline choice. With a statistic like
> the FFI lane's it reproduced 11 (Tugela marginally, Desiderata only method-dependently) and, post hoc, moved
> Isabella to probable. No occultation by a trans-Neptunian object or Centaur was found (0.48 and 0.018 expected).
>
> **Main caveats.** Every event is a single image (one 200-s frame for 14 of the 16). The chord lengths carry
> systematic errors of 10-20% for clean events and up to a factor of 2 when the asteroid is bright, so this record
> makes no new size claim. Thresholds were declared in a time-stamped progress log, not in a hashed or published
> pre-registration (section 3.3). The status tiers were defined after the event statistics were known. The coverage
> of stars with Gaia G 13-15 is 64.5% of the planned yield.
>
> **What changed in the check.** The synthesis listed 6 secure, 6 detections, 2 probable and 2 candidates. The
> check moved (210) Isabella from detection to probable, (33695) 1999 KH3 from probable to candidate and (165)
> Loreley from candidate to probable, and withdrew a suggested preference for AKARI diameters (section 5).
>
> **Version 1; counts provisional.** The project is extending the G 13-15 star coverage (64.5% of the planned yield
> so far). On 7 December 2026 it decided to publish this version now and a version 2 after that extension. The event
> counts may change.

Drafted on 7 December 2026 by an AI agent of the project's publishing hub from the project's own notes and result
files (the round-2 files were written on 26 November 2026; round-1 notes of 21 November 2026 and the project's public
update entries are cited where used). No new analysis was run for this record, except that the hub built the shipped
table and figures from the project's files, recomputed the Poisson probabilities, summed the expected yield of the
in-path predictions that were not detected (section 4.2), checked which kept columns would imply a Gaia-derived
magnitude (section 8), and searched the arXiv metadata again (section 7).

## 1. Question

Does the eight-year TESS archive already contain stellar occultations by known asteroids, Jupiter Trojans,
trans-Neptunian objects (TNOs) or Centaurs, at the times and places predicted from TESS's position? If so, how many,
and does the number agree with what the orbits and the instrument predict?

## 2. Data

- **TESS images.** SPOC-calibrated full-frame images (MAST), sectors 1-110 (sector 110 up to 2026-11-13), read by
  byte range from the AWS Open Data copy of the MAST TESS archive; 200-s, 600-s and 1800-s FFIs, depending on the
  mission phase. For the fast-cadence lane: SPOC 20-s and 2-min target light curves and target pixel files.
- **Small bodies.** JPL Small-Body Database (SBDB) orbits with covariances, fetched on 2026-11-26 with full-precision
  elements: 21,463 bodies for the FFI lane (every TNO, Centaur and Jupiter Trojan with condition code 0-7, and the
  643 numbered bodies of other classes with a diameter of 50 km or more) and 78,775 bodies for the fast-cadence lane
  (inner bodies down to 5 km, and all outer bodies).
- **Stars.** Gaia DR3: all-sky for G < 13 (7,369,627 stars), and 393,455 stars (330,219 of them with
  13 <= G < 15) fetched along the highest-yield track segments, which hold 64.5% of the planned yield for
  13 <= G < 15 (limited by the query speed of the catalogue mirror). Gaia values are used in the analysis but not
  shipped (section 9).
- **Published sizes, for comparison only.** SBDB diameters; the IRAS Minor Planet Survey and the compilation of
  asteroid occultation results (Dunham et al. 2017), both from NASA's Planetary Data System (PDS); NEOWISE and AKARI
  diameter catalogues, and ground chords parsed from the public CORA archive. The last three are not shipped (section
  9).

## 3. Methods

### 3.1 Prediction

The orbits were integrated with ASSIST (DE440 planetary ephemeris plus 16 large asteroids, with general relativity)
on a 4-day grid, and positions were computed as seen from TESS. For the G < 13 events, these positions agree with
JPL Horizons (observer TESS) to 2 mas or better; (344) Desiderata is 3.2-3.3 mas off, and the SPK-positioned
perturbers Pallas and Eunomia 39-42 mas. The chance that the shadow touched TESS (P_occ) comes from 256 clones drawn
from the SBDB covariance where one was fetched (10,593 approaches); in-path and near-path approaches without one used
the Horizons error ellipse (quantity 37, with the corrected angle), and lottery approaches the median clone sigma for
their group and condition code. The FFI lane kept 126,804 approaches (miss below 12 arcsec for outer bodies and below
6 arcsec for main-belt bodies). It selected 50 in-path predictions (A), 230 near-path predictions (B) and 719
"lottery" predictions of outer bodies with 1e-4 <= P_occ < 0.01 (C), of which 44, 203 and 648 were measurable, and
1,809 control approaches (the matched null). The fast-cadence lane screened 1,083,299 target star-sectors and kept
75,539 approaches closer than 60 arcsec.

### 3.2 Photometry and vetting

FFI lane: a per-pixel quadratic-in-time reference from the 5 good frames on each side, with the event frame
excluded; a template-weighted amplitude z, normalised by the robust scatter of the same statistic over the light
curve's control frames; and a pixel vet (the deficit image must be centred within 0.5 px of the star and correlate
with the star's image). The onboard cosmic-ray mitigation (CRM), which drops the highest and lowest 2-s read in each
group of 10 reads, was modelled read by read. It converts a frame deficit into an occulted time and hence a chord.
Fast-cadence lane: a constrained matched filter over all cadences and read phases in a window around the predicted
time, compared with same-width windows elsewhere in the same light curve.

### 3.3 The declared rules, and when they were declared

All declarations are lines in the project's progress log (UTC, 26 November 2026). None was hashed when written,
except that the fast-cadence threshold file's MD5 prefix was logged; the file's MD5 still begins with that prefix.

- **FFI lane.** The detection rule was declared at 16:05:15Z with Z_THR = min(-5, Z_F, Z_N): a floor of -5 and two
  terms to be derived from the null. Applied to the matched null, it gave an unusable threshold (minus infinity), so
  it was amended at 16:46:32Z (v2: the false-alarm rate counts only vet-passing control frames, and rank 1 among the
  light curve's control frames is required) and again at 16:52:32Z (v3: isolation from the neighbouring frames
  added; the rate counts only vet-passing, rank-1, isolated frames). The v3 threshold, z <= -5.0 for a single
  predicted frame in every FFI product, was written at 16:52:55Z (`files/threshold_v3_ffi.json`). The value -5.0 is
  the floor of the first declaration: the null-derived terms did not make it stricter in any product (the file gives
  -5.0 for 200, 600 and 1800 s). That floor was written 3 minutes after the photometry had been run on the round-1
  events (next bullet). In the vetted null, 2 of 52,343 200-s control frames pass the vet, rank-1 and isolation
  criteria at z <= -4.5 (the deepest at -5.02). The declaration counted 165 single-frame trials at 200 s; the final
  set has 280 single-frame trials over all FFI products, with at most 0.05 false detections expected per product.
  The in-path photometry ran from 16:47:43Z into a folder that, per the log, was not read until v3 had been written.
- **Not fully blind.** At 16:02:13Z, before any declaration, the photometry and vet were validated on events known
  from round 1 (21 November 2026) and its checks: the 6 events round 1 claimed, and Germania, Eugenia, Parysatis,
  Freda and Dido, passed; Ate and Helena failed. Nine of the 12 declared-rule detections are among those that passed
  (Kreusa, Washingtonia, Dracius, Hispania, Tugela, Germania, Eugenia, Freda, Dido); Washingtonia had been round 1's
  positive control. Tanete was also known: a round-1 check had called it "unexplained or possible". So 10 of the 12
  were known before the rule was declared, and the threshold is blind only for the two new detections, Desiderata
  and Isabella, and for the candidate Loreley. Pytho, the known Trojan candidate, sits just short of the floor
  (z -4.61).
- **Detection probability.** P_det, the fraction of injected occultations recovered at the declared threshold with
  a passing vet, was defined with v3. The expected number of detections in a class is the sum of P_occ x P_det over
  its measured predictions.
- **Fast-cadence lane.** Threshold declared at 16:10:55Z before any in-path window statistic was computed: per-event
  p <= 0.01/138 (median S threshold 6.41), with pixel vetting, and a validity check on near-miss controls. The
  pre-declared expectation was sum P_occ x P_det = 0.028. The family and the 0.028 were computed with the misread
  ellipse angle (section 5); with the corrected angle the in-path set changes from 143 to 117 events, 101 in common
  (synthesis numbers, not verified by the check).
- **Decided after seeing data.** (888) Parysatis (D 44.7 km, below the 50-km cut, so not a declared trial) was
  measured after a 17:55:47Z declaration that capped it at "probable". The status tiers in 3.4 (including the
  z <= -8 cut for "secure") were set by the synthesis after all event statistics were known; Desiderata (z -8.3) and
  Dido (z -7.9) sit on either side of that cut. Pass 2 of the G 13-15 photometry (71 new targets, which produced
  Isabella) was launched, and the star fetch was stopped at 64.5% of the planned yield, after the pass-1 results had
  been read (17:15:46Z-17:18:59Z); the threshold did not change. The check's status changes are post hoc (section
  5): Isabella down although it passed the checker's own rule, Loreley up although it fails the FFI lane's declared
  vet, Desiderata kept although the checker's rule did not replicate it. The larger NEOWISE diameter of 33695
  (6.86 km), used in a posterior, was chosen after its depth was seen.

### 3.4 Status definitions (set by the synthesis after the results were known)

Secure: passes a declared rule with z <= -8, and an independent re-measurement agrees (in the synthesis this is the
round-1 check's aperture photometry, and for Dracius also a PRF fit). Detection: passes a declared rule. Probable: a
strong signal outside a declared trial family, or a formal pass that is physically marginal or method-fragile.
Candidate: fails one declared criterion. The check re-assigned statuses with these definitions (section 5). Under
the checker's own pre-declared rule, Germania was weakened (rank 4) and Eugenia not replicated (rank 2, vet); both
keep "secure" on the checker's post-hoc judgement from its method variants, not on its declared rule.

## 4. Results

### 4.1 The catalogue

Columns: event id; body and class; TESS sector, camera and CCD; predicted mid-time of the occultation as seen from
TESS (UTC); cadence; measured deficit in % (dilution-corrected; predicted value in brackets); detection statistic
(rank among control frames); chord from the deficit at the predicted read phase, 1-sigma statistical range; status in
the synthesis and after the check. Values from `files/tess_occultation_catalogue.csv`.

| id | body (class) | S cam-ccd | mid-time UTC | cad. | depth % (pred.) | statistic | chord km | synthesis | after check |
|---|---|---|---|---|---|---|---|---|---|
| TOCC-01 | (488) Kreusa (MBA) | 72 1-3 | 2023-11-30 18:22:12.1 | 200 s | 7.59 +- 0.25 (6.93) | z -30.5, 1/124 | 181-192 | secure | secure |
| TOCC-02 | (241) Germania (MBA) | 71 2-3 | 2023-10-30 21:23:17.7 | 200 s | 6.57 +- 0.36 (5.94) | z -18.2, 1/207 | 123-134 | secure | secure |
| TOCC-03 | (4489) Dracius (Jupiter Trojan) | 72 1-4 | 2023-11-13 03:01:58.7 | 200 s | 4.25 +- 0.26 (2.18) | z -16.3, 1/208 | 105-116 | secure | secure |
| TOCC-04 | (804) Hispania (MBA) | 103 1-2 | 2026-05-07 04:54:12.0 | 200 s | 8.32 +- 0.52 (7.88) | z -15.9, 1/207 | 134-148 | secure | secure |
| TOCC-05 | (45) Eugenia (MBA) | 98 1-3 | 2025-12-06 14:01:27.6 | 200 s | 4.74 +- 0.42 (7.14) | z -11.2, 1/207 | 128-147 | secure | secure |
| TOCC-06 | (886) Washingtonia (MBA) | 66 1-4 | 2023-06-28 12:26:19.3 | 200 s | 2.33 +- 0.26 (1.63) | z -9.1, 1/184 | 69-79 | secure | secure |
| TOCC-07 | (344) Desiderata (MBA) | 91 3-3 | 2025-04-24 19:51:56.9 | 200 s | 3.16 +- 0.38 (5.36) | z -8.3, 1/208 | 50-59 | detection | detection (method-dependent) |
| TOCC-08 | (209) Dido (MBA) | 67 1-3 | 2023-07-04 23:45:51.0 | 200 s | 2.31 +- 0.29 (5.44) | z -7.9, 1/208 | 84-95 | detection | detection |
| TOCC-09 | (772) Tanete (MBA) | 93 1-2 | 2025-06-27 05:32:31.9 | 200 s | 1.40 +- 0.22 (0.29, graze) | z -6.3, 1/208 | 57-68 | detection | detection |
| TOCC-10 | (1093) Freda (MBA) | 91 3-1 | 2025-05-01 01:50:18.7 | 200 s | 1.71 +- 0.27 (2.59) | z -6.2, 1/208 | 57-67 | detection | detection |
| TOCC-11 | (210) Isabella (MBA) | 71 3-1 | 2023-10-30 12:21:59.7 | 200 s | 3.64 +- 0.67 (8.71) | z -5.4, 1/89 | 26-35 | detection | probable |
| TOCC-12 | (1323) Tugela (MBA) | 71 2-2 | 2023-11-02 18:48:23.5 | 200 s | 1.70 +- 0.32 (2.20) | z -5.3, 1/208 | 58-72 | detection | detection (marginal) |
| TOCC-13 | (888) Parysatis (MBA) | 87 1-3 | 2024-12-22 18:41:17.5 | 200 s | 1.08 +- 0.09 (1.54) | z -11.9, 1/207 (post hoc) | 34-37 | probable | probable (post hoc) |
| TOCC-14 | (33695) 1999 KH3 (MBA) | 70 3-2 | 2023-10-13 19:26:23.0 | 2 min | 0.33 +- 0.06 (<= 0.24) | S 5.14 vs 4.80 | >= 6.5 (1 sigma) | probable | candidate |
| TOCC-15 | (165) Loreley (MBA) | 92 1-1 | 2025-05-26 20:45:06.8 | 200 s | 8.0 +- 1.4 (10.1) | z -5.9, 1/207, vet fail | - | candidate | probable (post hoc) |
| TOCC-16 | (9431) Pytho (Jupiter Trojan) | 42 4-2 | 2021-09-14 08:43:17.1 | 600 s | 0.48 +- 0.10 (0.39) | z -4.6, 1/158 | - | candidate | candidate |

The stars are identified by their Gaia DR3 source_id in the shipped table. In every FFI entry the event frame is
more negative than all control frames of its light curve (rank 1). In the 14 FFI entries with a common-mode test
(Parysatis has none), the minimum z of other stars in the cutout at the event frame is -3.3 (Kreusa) or higher; all
others -2.2 or higher. For 33695 (2-min, 40 stars) it is -2.35.

### 4.2 Expected against observed (figure 1)

| class | expected (sum of P_occ x P_det) | passed the declared rule | judged robust by the checker (post hoc) |
|---|---|---|---|
| main belt, stars G < 13 | 8.97 | 9 | 9 |
| main belt, stars G 13-15 | 2.70 | 2 | 1 |
| Jupiter Trojans, G < 13 | 1.18 in path (+0.04 near-path and lottery) | 1 (+ Pytho, candidate) | 1 |
| TNOs | 0.48 | 0 | 0 |
| Centaurs | 0.018 | 0 | 0 |
| **FFI total** | **13.38** | **12** | **11** |
| fast-cadence lane (20-s and 2-min targets) | 0.028 | 1 (33695) | 0 |

- The project's notes quote 13.35 expected, the sum of the class values rounded to two decimals; the same classes
  summed exactly give 13.34. The shipped file `files/expected_vs_observed_ffi.csv`, which also includes 0.04 from
  near-path and lottery Trojan approaches, sums to 13.38. Poisson probability of 12 or fewer: 0.42 (0.43 for
  13.35). Of 11 or fewer, as the check counts: 0.32.
- The last column is the checker's judgement after its method variants (section 5), not a replication under a rule
  fixed in advance: its pre-declared rule replicated 5 of the 12 FFI detections.
- Single predictions follow the model less well than the totals. Three in-path predictions with a high expected
  yield were not detected: (978) Aidamina in sector 91 (P_occ 1.00, P_det 0.97, z +1.5; its star has Gaia DR3 RUWE
  11.5, and round 1 attributed the miss to an unreliable star position), a second (209) Dido event in sector 67 on a
  G 13-15 star (P_det 0.93, z -3.6) and (101) Helena in sector 58 (P_det 0.53, z -0.8). The in-path predictions that
  did not pass the rule (including Pytho and Loreley) carry 2.87 expected detections. Conversely, (772) Tanete
  counts as observed with P_det = 0 at its nominal grazing geometry, and Loreley (P_det 0.07) reached z -5.9.
- With 0.48 expected TNO detections, finding none has probability 0.62. A swept-area estimate gives about 1.34 TNO
  occultations of G < 13 stars in sectors 1-110, but only 0.48 expected detections fall in predictions sharp enough
  to look at. The shipped file also counts one TNO lottery candidate, (2014 YR72) in sector 97 (z -4.29 over a
  129-frame window, against the window threshold of -9.35 used for it): noise level, not an occultation.
- The fast-cadence lane found 1 formal detection against 0.028 expected (Poisson probability of one or more: 0.027).
  The check re-measured it weaker and classes it a candidate.

### 4.3 Sizes

The chord is the length of the shadow's path across the body; it bounds the projected size from below. The
like-for-like comparison is with the chord expected at TESS's nominal impact parameter.

- **(4489) Dracius.** The TESS chord, 105-116 km (1 sigma at the predicted phase; the check's independent
  normalisation gives 107.8 km), exceeds the NEOWISE diameter in SBDB, 76.6 km, at any impact parameter. This is
  **not new**: the AKARI (95.0 +- 2.5 km) and IRAS (92.9 +- 7.4 km) diameters are larger, and ground chords longer than
  76.6 km from 2023-11-07 and 2023-11-26 are in the public CORA archive. TESS gives an independent, space-based chord.
- **No other size claim.** Kreusa's chord (181-192 km) is 10-16% longer than the chord expected from its SBDB
  diameter (central value 13%), unexplained. Eugenia's (128-147 km) is shorter than the 191.5-km chord expected from
  its SBDB diameter at the nominal impact parameter (known to about 1 km), and its star has Gaia DR3 RUWE 4.44 (a
  likely unresolved binary), so a partial occultation of one component is one possible explanation. For bright, slow
  asteroids the asteroid's own light enters the reference image and biases depths low (section 5).

## 5. Controls and checks

**Controls in the analysis.** Matched null of 1,809 control approaches (none of the 1,625 measurable ones passes the
vet at z <= -5 in the predicted frame); vetted frame-level null; rank among control frames; common mode of other
stars; for the fast-cadence lane, 295 near-miss controls, of which 0.68% have p <= 0.01 (1% expected by chance).

**Earlier checks (round 1, 2026-11-21).** Two AI checker agents re-measured the round-1 events with their own code
(aperture photometry on TESScut cutouts of the same calibrated FFIs, and a PRF fit for Dracius). They confirmed 8 of
the 12 FFI detections, called Tugela marginal and Tanete unexplained, and found that the round-1 vet had rejected
real events (Germania, Eugenia, Dido, Freda, Parysatis).

**The adversarial check of this catalogue (2026-11-26, 18:08-18:55 UTC).** A separate AI agent with its own code:

- **Geometry.** Its own JPL Horizons geometry reproduces all 16 predicted mid-times to 0.23 s or better.
- **Its own declared rule.** It declared a replication rule at 18:28:55Z, from its own null of 2,235,395 star-frames
  (200 s), before reading any event number of its re-measurement. Result: replicated Kreusa, Dracius, Hispania,
  Washingtonia, Isabella and Loreley; weakened Germania, Dido, Tanete, Parysatis and Pytho; not replicated Eugenia,
  Desiderata, Freda and Tugela. Of the 12 declared-rule FFI detections it replicated 5, weakened 3 and did not
  replicate 4. For the asteroid-bright events the checker traced the failures to its baseline choice (a
  leave-three-out cubic), which cannot follow a bright asteroid sliding across the star and leaves a residual whose
  sign depends on the weighting. For Tugela, whose asteroid is faint, its aperture statistics give z -3.5 to -4.2 and
  template statistics -5.2 to -5.7: marginal.
- **Method variants.** Six baselines times three statistics, plus an "asteroid track null" (the same statistic with
  the asteroid at other positions on its own track). For 8 events checked, none of 112-304 track positions reached
  half of the event's deficit. A statistic like the FFI lane's (shipped column `check_V1_T_z`) gives rank 1 and a z
  within 1.3 of the catalogue value for every FFI entry, except Kreusa (-41.1 against -30.5) and Washingtonia (-11.5
  against -9.1), both stronger, and Isabella (-3.6 to -3.8, rank 3 of 91, against -5.44, rank 1 of 89).
- **What it changed.**
  - (210) Isabella: detection -> **probable**, post hoc. It passed the checker's pre-declared aperture rule (z -5.57,
    rank 1 of 297), but the checker's implementation of the FFI lane's template statistic gives z -3.6 to -3.8, rank
    3 of 91, against -5.44, rank 1 of 89; a Gaussian deficit at the star gives z -7.2.
  - (344) Desiderata: stays a detection, but its significance against the asteroid's own light is 4.3-5.5 sigma, not
    "z -8.3 against the null"; the asteroid is 9-11 times brighter than the star. Under the checker's declared rule
    it is rank 11 and fails the vet and the asteroid self-null (mean track residual 0.51 times the event).
  - (33695) 1999 KH3: probable -> **candidate** (re-measured z -4.7 against -5.14; pixel correlation 0.69 below the
    control 99th percentile 0.74; the depth needs a chord of at least 6.5 km against an SBDB diameter of 5.88 km).
  - (165) Loreley: candidate -> **probable, post hoc** (passes the checker's rule; Gaussian z -12.6; its vet
    failure is plausibly the reference-image problem).
  - **Depths and chords.** The reference image of slow, bright asteroids holds their smeared light (2.9 times the
    expected star flux for Isabella, 1.7 times for Desiderata, relative to clean events), so their depths are biased
    low. Chords of asteroid-bright events are uncertain by up to a factor of 2.
  - **AKARI hint withdrawn.** The synthesis had noted, post hoc, that the TESS chords fit AKARI diameters better than
    SBDB diameters (Spearman rho -0.64, p 0.018). The check showed that this statistic is negative by construction
    (SBDB on both axes; P(rho <= -0.64) = 0.23 if both catalogues are equally good), that the preference vanishes
    with independently normalised depths, and that ground chords contradict AKARI for Eugenia and Isabella.
  - **Recount.** The checker judged 11 of the 12 declared-rule FFI detections robust after its method variants (post
    hoc; Isabella not): 11 observed against 13.35 expected in its count (13.38 from the shipped file), Poisson
    probability 0.32. The fast-cadence lane has 0 robust events against 0.028 expected.
  - **Novelty framing** corrected (section 7) and 12 sentence-level overclaims in the draft summary fixed.
- **Not verified by the check:** the CORA chords, the section number in Cassese et al. 2026 that the synthesis cites,
  the fast-cadence family numbers after the angle fix, the swept-area TNO expectation, the fast-cadence efficiencies,
  and neighbour stars (at the event frame the asteroid is within 0.05 px of the star, so no pixel test can separate
  "star dimmed" from "asteroid dimmed"; timing and the track null are the discriminants).

**A convention error found and corrected.** JPL Horizons gives the orientation of the error ellipse (quantity 37) as
an angle measured from the direction of increasing RA, so the position angle is 90 degrees minus that angle. Round 1,
one round-1 checker and the fast-cadence lane's code had used the angle directly. The effect on 33695 was recomputed
(P_occ 0.151 -> 0.131); the fast-cadence code itself was not changed.

The checker's overall verdict, in its words: "The core result holds, but several claims are overstated."

## 6. Limitations

- Every event is a single 200-s, 600-s or 2-min sample. Chords are statistical ranges only; systematic errors are
  10-20% for clean events and up to a factor of 2 for asteroid-bright, slow events.
- Desiderata's significance depends on the method; Tugela is marginal; Isabella, Parysatis and Loreley are probable
  (two of them only post hoc); 33695 and Pytho are candidates.
- The FFI threshold is blind only for Desiderata, Isabella and Loreley; 10 of the 12 detections were known before it
  was declared (section 3.3). The declarations are time-stamped log lines, not hashed or published
  pre-registrations. The status tiers were set after the results were known.
- The checker's pre-declared replication rule replicated 5 of the 12 FFI detections; "robust" in this record is its
  post-hoc judgement.
- The model agrees with the totals, not with every prediction: the near-certain in-path prediction for (978)
  Aidamina gave no dip (section 4.2).
- Coverage: G 13-15 stars are 64.5% of the planned yield (at most 6.8 more main-belt events expected, an upper bound);
  bodies of 25-50 km were not screened against G 13-15 stars; 20-s and 2-min data of sectors 109-110 were not yet
  public.
- No TNO, Centaur, satellite or ring was seen.
- All analysis and checks were done by AI agents of the same model; no person reviewed the work or this record.
- This is version 1; the event counts are provisional (status box).

## 7. What is new and what is not

**Searches.** On 26 November 2026 the project's synthesis searched the arXiv metadata and ran 20 full-text and 18
exact-phrase NASA ADS queries, plus a name-plus-TESS-plus-occultation query for each of 17 bodies; the check ran 16
more ADS queries. Phrase tests had negative controls. Most broad ADS queries were truncated: 16 of the synthesis' 20
full-text queries and 5 of the check's 16 had more hits than were listed (up to 2,127), and only the first 60 of each
were read. The per-body name-plus-TESS-plus-occultation queries returned 0 or 1 papers each. For this record the hub
searched the local arXiv metadata again on 7 December 2026 (titles and abstracts containing "occultation"; newest
entries dated 3-4 December 2026): of the two papers whose newest version is dated after 20 November 2026, one reports
a ground-based occultation campaign ((1201) Strenua, arXiv:2610.27453) and the other proposes a lunar-occultation
helioscope for solar axions (arXiv:2611.28019); neither is a space-based small-body occultation.

**New, as far as these searches show.**
- The first detections of stellar occultations by small bodies in TESS data, and the first predicted small-body
  occultations recovered from archival space-survey photometry.
- The first space-based stellar occultations by main-belt asteroids (14 of the 16 entries; 13 of them secure,
  detection or probable after the check) and by a Jupiter Trojan (Dracius; Pytho a candidate).
- If the candidate (33695) 1999 KH3 is real (one 2-min cadence; it fails one of the checker's declared criteria),
  it would be the smallest catalogued body (SBDB diameter 5.88 km) with a predicted occultation recorded from space.
  The blind HST FGS events were by smaller, uncatalogued Kuiper-belt objects, and the Rosetta event of comet 67P was
  serendipitous and through its coma.

**Pitfalls others will meet (not claimed as new).** A known asteroid near a star can fake dips in PSF-fit photometry
(Cassese et al. 2026 showed that minor planets can induce apparent brightening and dimming in TESS light curves,
depending on background estimation). The onboard CRM keeps up to 62% of the untrimmed deficit of a 1-s chord that
straddles a 2-s read boundary (none in 55% of read phases; mean 14%). The Horizons error-ellipse angle (quantity 37)
is measured from increasing RA, as the Horizons manual states. The SBDB API returns 4-digit elements unless full
precision is requested.

**Not new.**
- The idea of predicting occultations from TESS's position: Cassese et al. (2026, AJ 171, 136; arXiv:2601.02637) ran
  SORA predictions for 13,313 target-asteroid pairs on 2-min and 20-s targets (12,976 run), report "no evidence of
  any occultations" and "did not embark on a systematic search". The fast-cadence lane is the systematic search of
  the 20-s and 2-min targets they considered; it found one formal detection, now a candidate, and no robust event.
  The FFI lane extends the idea to field stars in full-frame images.
- Earlier space-based small-body occultations exist, all of another kind: targeted events (CHEOPS: Quaoar, Morgado et
  al. 2022, A&A 664, L15; JWST: Quaoar, Proudfoot et al. 2025, PSJ 6, 146, and Chariklo, arXiv:2510.06366); two blind
  sub-km Kuiper-belt events in HST Fine Guidance Sensor data (Schlichting et al. 2009, 2012); 13 possible blind TNO
  events claimed in CoRoT light curves (conference abstracts, 2012 and 2014); and a serendipitous stellar occultation
  through the coma of comet 67P seen by Rosetta's Alice (Keeney et al. 2019, AJ 157, 173).
- The Dracius size excess (section 4.3).
- A blind TESS search for TNOs by image stacking (arXiv:2611.18452) is not an occultation search.

**Earlier public mentions by the project.** On 21 November 2026 the project's public live-updates page reported round
1 as six occultations (Kreusa, Washingtonia and Dracius secure; Hispania, Pytho and Tugela probable), two of them by
Jupiter Trojans, and the project's consolidated report of the same day listed 4 secure (Kreusa, Washingtonia,
Dracius, Hispania) and 2 probable (Pytho, Tugela) events. Pytho is now a candidate, and the 26 November entry
corrected the Trojan count. A short summary of this catalogue appeared on the same page on 26 November 2026; it also
said that the threshold was fixed before the predicted frames were inspected, which section 3.3 corrects. On 6
December 2026 the same page featured the Washingtonia event (TOCC-06) alone, as found and independently re-measured
by a separate exploratory pipeline of the project, crediting Cassese et al. (2026) for the concept. None is a
citable record. The Washingtonia event was first found by that exploratory pipeline before round 1 (21 November
2026).

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/tess_occultation_catalogue.csv` | the catalogue: 16 rows, 66 columns; identifiers and the project's own values (what was removed is listed below) | `ebb02e455c86e6f34dbe15e0db37167e756c6a58fd6bf05f9a068c507d1ad9f1` |
| `files/expected_vs_observed_ffi.csv` | expected (sum of P_occ x P_det) and observed counts of the FFI lane by class, star magnitude range and prediction category; verbatim copy | `b4c21bbf8f382a37f3b5f47f406642052b5a37e8726f372410b34a65a1e19220` |
| `files/threshold_v3_ffi.json` | the declared FFI threshold (v3) and its vetted-null numbers; verbatim copy | `b6ab95ae4355c46514061272a48379a33afd3f3c2c3144161d7581de87a680ca` |
| `files/fig1_expected_vs_observed.png` | figure 1, expected and observed counts by class | `f544690f9d2b06e50d075d6499855b7e468bff42096dba08900f4fd12301fc39` |
| `files/fig2_depth_vs_prediction.png` | figure 2, measured against predicted depth | `3a1c8f6dba33470c917e316f79ce96b40a66079d73d8953fc375bfb4272b7ccb` |
| `LICENSE` | the SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

Description of `files/tess_occultation_catalogue.csv` (16 rows, 66 columns; written by the hub from the project's
`catalogue.csv`, 16 rows and 76 columns):
- Kept: identifiers (event id, body number and name, class, Gaia DR3 source_id, TIC for 33695, sector, camera, CCD,
  product, cadence); timing and geometry computed by the project (frame start, predicted mid-time, sigma_t, read
  phase, asteroid V from Horizons, distance, shadow speed, miss distance, shadow radius, cross-track sigma, impact
  parameter); P_occ and P_det; dilution; measured and predicted depth; statistics, ranks, null and vet values;
  occulted time, chords and implied diameters; SBDB diameter and its reference; IRAS diameter (PDS); occultation
  diameter from the PDS compilation; the round-1 independent-check summary; the 33695 posterior; the synthesis status
  (`status`) and the nine `check_*` columns of the adversarial check (`check_status` is the status after the check).
- Removed: `G`, `Tmag` (computed from Gaia G and BP-RP) and `ruwe` (Gaia DR3); `flux_ratio_ast_star` (the
  asteroid-to-star flux ratio: together with `V_ast` it gives the removed `Tmag` to within 0.08 mag for every row
  that has one, so it is treated as a close derivative of Gaia values; single ratios are quoted in prose);
  `D_NEOWISE_km` and `D_AKARI_km` (journal catalogues fetched through a VizieR mirror); `ground_max_chord_km`,
  `ground_max_chord_date` and `ground_n_events_chords` (CORA, no stated licence); `size_comparison` (free text quoting
  AKARI and CORA values).
- Edited: in the `posterior_occ` cell of TOCC-14, the quoted NEOWISE diameter "(D 6.86 km)" was replaced by "(second
  NEOWISE diameter fit, Masiero et al. 2011)". No other cell was changed. Note: the project's Bayes file gives 0.94
  (not 0.95) as the lower posterior for the 6.86-km fit.
- Caveats on kept columns. `D_implied_km` and its range assume the nominal impact parameter and read phase and
  inherit the depth systematics (10-20%, up to a factor of 2 for bright asteroids); they are not size measurements.
  Washingtonia's star has Gaia DR3 RUWE 2.60. The check called its own Germania values (`check_depth_tic_pct` 9.04,
  `check_chord_tic_km` 168.2) implausible. The `rule` column's "before in-path photometry was read" refers to the
  round-2 in-path run; 9 of the 12 had been measured at 16:02:13Z and Tanete was known from round 1 (section 3.3).
- `files/expected_vs_observed_ffi.csv` and `files/threshold_v3_ffi.json` are byte-identical copies of the project's
  FFI-lane files `expected_vs_observed.csv` and `threshold_v3.json` (own computed values only).
- The figures were drawn by the hub from the shipped files (and, for figure 1, the fast-cadence lane's summary file)
  with matplotlib. The project's own figures were not shipped: two of them plot Gaia G or AKARI and CORA values.

Project files cited, not shipped (sha256 of each file as read on 7 December 2026; paths relative to the project's
folder):

| file | content | sha256 |
|---|---|---|
| `results/occult2/catalogue.csv` | the full catalogue (76 columns, incl. Gaia and third-party size columns) | `712df98bff0f94e6e190dea2b2b9833079a88bf07efc2f675abfbe54f99962da` |
| `results/occult2/check/catalogue_pre_check.csv` | the catalogue before the check added its columns | `4ce8ee30b65bfe84619dd863d7aeb58ac62d9ff11b0342ba806717d5f9cfa80c` |
| `results/occult2/deepffi/threshold.json` | FFI rule as first declared, applied to the null (unusable threshold) | `58d8523cd02377e9ca99131bc5b11197e935cbd569aa63d72f4acbee98017c33` |
| `results/occult2/deepffi/detections.csv` | FFI-lane detections | `d956619c7bb3fb33a2bc6d5102d5eb36f8e88c16f00a36982d05eeb6be5dd3a3` |
| `results/occult2/deepffi/events_all.csv` | all 999 measured FFI-lane predictions with P_occ, P_det and z (section 4.2) | `ec34d8906126398aea34242d36947bd93f19de4b7b91ee329e529980b710ec0a` |
| `results/occult2/deepffi/candidates.csv` | FFI-lane candidates (Pytho and the TNO lottery window) | `f8a554ef1c349d3e0b08ede629714ab35f001ddc82a1e74113434ac7ccf47f60` |
| `results/occult2/deepffi/summary.json` | FFI-lane headline numbers | `a6e027c1f28eee2f8de2d7e8bbbee4a4fcabfcd47dbae40bb0c42aaa0b7b7cbb` |
| `results/occult2/fastcad/thresholds_declared.csv` | fast-cadence thresholds (declared 16:10:55Z) | `a9e7994165d234b1a517ca2c46f9b0a6584dfb806630ffb54fe26bd49bd8c142` |
| `results/occult2/fastcad/summary.json` | fast-cadence headline numbers | `d8928c97b865fb3914d96b9bd43c34784156c42bd4ab36f3a1cc13dcac98e7d5` |
| `results/occult2/check/threshold_check.json` | the checker's null and threshold | `2731e5b437929893ff8fc293bc2451d098d802ca080ce2fb2f771c87e1e1cb58` |
| `results/occult2/check/remeasure_summary.csv` | the checker's re-measurement under its declared rule | `e0900ce26c51b78ab7954036b1f179900297d0100036f94c19f4fd6861bc4e0d` |
| `results/occult2/check/check33695.json` | the checker's re-measurement of 33695 | `3a3aaaf5cfb0cc567c377a46e28c939d01a67763c5c76bf52023d746f3e6d658` |
| `results/occult2/check/fix_log.json` | the corrections the checker applied | `638621fa47ed8738381f1940440dc06a093d53335288228d39a8e3cd426c2a4c` |
| `results/occult2/check/ads_novelty.json` | the checker's ADS novelty queries (hit counts and listed papers) | `901b5adf91d1d796191ac4dd0357860323d473c68d25fa580907adbead8eee4d` |
| `results/occult2/synth/ads_prior_art.json` | the synthesis' ADS full-text queries (hit counts and listed papers) | `4c4048ba4d0fa1db21d670a39268e355ac3283e91e420404431407f328a2dc8b` |
| `results/occult2/synth/ads_bodies.json` | the synthesis' per-body ADS queries | `05fa1212dfcbf5786228ea31204b9d406bf2a4b27d0bb1510f37baa0bfd1cb94` |
| `results/occult2/synth/bayes_33695_theta.json` | posterior of the 33695 event (corrected ellipse angle; both NEOWISE fits) | `b479c7d1f8e095576298a5740a8c36967078e3170993f138d01a5e1ebe8a1909` |
| `results/occult2/synth/published_sizes.csv` | published sizes (SBDB, NEOWISE, AKARI, PDS); restricted values | `6a797f54da861b5176a355cefe6f070336cb570dac218a65dba9e2946ba4b7e1` |
| `results/occult2/synth/ground_occultations_cora.csv` | ground events parsed from CORA; no stated licence | `4e4dd2b657f7a2b45c9bf243f850434d2349b1c85626df6b978b2ab97abecb20` |
| `results/occult2/synth/ground_chords_cora.csv` | ground chords parsed from CORA; no stated licence | `6c443d779a208bab1a59b26b76c63f39b5425810fa1f2615b564f13325b62fcf` |
| `results/occult2/synth/ground_chords_validated.csv` | validated ground chords from CORA; no stated licence | `2548fb57b1ba1a01b65a356546fb1acde0f5310318b903afdd228a65489a2eef` |
| `code/occult2/deepffi/starinfo.py` | the TESS magnitude T computed from Gaia G and BP-RP | `87a3dfd041103a431a7d32613f26b15652569b92ab829b4f980c4b641fe7b7a7` |
| `code/occult2/deepffi/vet_detail.py` | the asteroid-to-star flux ratio computed from V and T | `aa66f8bb3e01cd26bc52d0c2f0681deeb33022c615035924faf4c2374894a609` |
| `notes/occult2_deepffi.md` | FFI-lane write-up | `f078effd9260d38c7efcf69fe470d03d4b21195a61bd3b5d36ed4b112d485ef4` |
| `notes/occult2_fastcad.md` | fast-cadence-lane write-up | `0223225e0c35a21743f2b94f37f6f611b0d68c71fee2b02b2d2713ad0d0aec71` |
| `notes/occult2_synthesis.md` | synthesis, with the check's marked corrections | `dc980165e7d2311dd8799d0ae976faf05ab677be275f0d3edb8323f233f5ba3a` |
| `notes/occult2_check.md` | adversarial check | `4ffd9b20110b85c9bdf5db89da098a7e80daaca5c7772b98a5d0f698c6498a06` |
| `notes/occult2_progress.md` | progress log with the time-stamped declarations | `9837ffe215d903c4a80e57f6bb8bc7d7076b1b3bb761520cd47da799327bc5de` |
| `notes/campaign1/asteroid_occultations.md` | round 1 (21 November 2026) | `33b95cacf59f2ff043a6f712f885186eb2494e33523774b4b96f39a328dcc660` |
| `notes/campaign1/check_asteroid_occultations_1.md` | round-1 check with aperture photometry | `8eb59f3935c4b1735db13134339bb0e0616c46b76c8d5d4c0edd799a48c501a8` |
| `results/updates/u04.json` | public live-updates entry of 21 November 2026 (round 1) | `bc3b46186011cf357614011baec9a205122ba0e516f8ea7b25cded85cbdabac0` |
| `results/updates/u55.json` | public live-updates entry of 26 November 2026 (this catalogue) | `cc54c8a62ad15d160b73976fb60e3931b4dc2ba120adf701a0ac58dc27ada7bc` |
| `report/day1/index.html` | the project's consolidated report of 21 November 2026 | `f0ee7ba53b974414ef1dd65e15bc0da38121a20442cd2bf323b659aae21b170b` |
| `notes/publication_decisions.md` | the project's decision log (the 7 December 2026 entry approves version 1 now and a version 2 after the coverage extension) | `431ad46b7d21620a81510d888ab38defb896d32938325ab569c684a4b907686f` |

## 9. Data sources and provenance

- **TESS** (MAST, CC0 per MAST's data-use page): SPOC-calibrated FFIs, and 2-min target pixel files and light curves,
  read anonymously from the AWS Open Data copy (registry.opendata.aws/tess). The FFI file names of each event follow
  from sector, camera, CCD and frame start in the shipped table.
- **JPL SBDB and Horizons** (no data licence stated; a citation is requested): SBDB query and lookup APIs on
  2026-11-26 (orbits, covariances, diameters); Horizons with observer TESS (code -95) for validation and error
  ellipses. Integration with ASSIST (DE440 and the sb441-n16 asteroid perturbers); TESS orbit and camera geometry with
  tess-point and astropy.
- **Gaia DR3** (ESA, CC BY-NC 3.0 IGO; **not shipped**): G < 13 stars from an all-sky table queried from the ESA
  Gaia archive in round 1; 13 <= G < 15 stars from the Gaia DR3 catalogue (I/355/gaiadr3) at the CfA VizieR mirror,
  on 2026-11-26 between about 16:02 and 17:19 UTC; the check used the same mirror. The fast-cadence lane used the
  same G < 13 table, the CfA VizieR mirror for one star, and MAST TIC positions (from Gaia DR2) for 490 faint target
  stars. The project kept no hash of these responses. To re-fetch: query `gaiadr3.gaia_source` (ESA Gaia archive) or
  VizieR I/355/gaiadr3 by the `gaia_dr3` source_id in the shipped table for G, BP-RP and RUWE (the project computed
  the TESS magnitude T from G and BP-RP).
- **NEOWISE and AKARI diameters** (journal catalogues through the CfA VizieR mirror; **not shipped**): Masiero et al.
  2011 (J/ApJ/741/68), Masiero et al. 2012 (J/ApJ/759/L8), Grav et al. 2011 (J/ApJ/742/40) and AKARI AcuA, Usui et al. 2011
  (J/PASJ/63/1117), queried by asteroid number on 2026-11-26 by the project's `sizes.py`. The values are in the
  project file `results/occult2/synth/published_sizes.csv` (sha256 above). Single values are quoted in sections 4.3
  and 5. The shipped `D_SBDB_km` is SBDB's value; for 13 of the 16 rows SBDB takes it from the NEOWISE diameters in
  PDS, and for the other 3 from the IRAS survey in PDS (`D_SBDB_ref`).
- **CORA** ground-occultation archive (astro.kretlow.de/cora; no stated licence; **not shipped**): public event pages
  read without login on 2026-11-26; chord lengths parsed by the project, observer names not stored. The check did not
  re-fetch them. Their values are in the project files `ground_*.csv` (sha256 above); this record quotes only the
  dates of the Dracius chords.
- **PDS** (NASA): the IRAS Minor Planet Survey (data set IRAS-A-FPA-3-RDR-IMPS-V6.0, `diamalb.tab`; reference key
  of its label: Tedesco et al. 2002) and the asteroid occultation summary table (Dunham et al. 2017, logical
  identifier urn:nasa:pds:smallbodiesoccultations:data:occsummary_tab, version 1.0, `occsummary.tab`). The check's
  copy of the IRAS table was identical (MD5) to the synthesis' copy.
- **TESS target lists** of the 20-s and 2-min programmes (tess.mit.edu) and the TESS Input Catalog (MAST) for the
  fast-cadence lane's target positions; no rows are shipped.
- **Literature**: arXiv metadata and the NASA ADS API (no access credential is stored in any result file).

## 10. Use of AI

AI agents (Claude Code) did all of this work: the predictions, the photometry, the two search lanes, the synthesis,
the novelty searches, the checks and the writing. The adversarial check of 26 November 2026 and the two round-1
checks of 21 November 2026 were separate AI agents told to find errors, with their own code; they are not
independent replications by people, and they used the same model. This record was drafted by an AI agent of the
project's publishing hub from the project's files and revised after two AI reviews. No person reviewed the work or
this record before publication. The publishing hub signs and publishes it under the owner's standing authorization.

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
  text as shown on that page; Ochsenbein et al. 2000). Catalogues used: I/355 (Gaia DR3), J/ApJ/741/68, J/ApJ/759/L8,
  J/ApJ/742/40, J/PASJ/63/1117.
- **NEOWISE.** "This publication makes use of data products from the Near-Earth Object Wide-field Infrared Survey
  Explorer (NEOWISE), which is a joint project of the Jet Propulsion Laboratory/California Institute of Technology and
  the University of California Los Angeles. NEOWISE is funded by the National Aeronautics and Space Administration."
- **AKARI.** Diameters from the AKARI Asteroid Catalog (AcuA; Usui et al. 2011, PASJ 63, 1117,
  doi:10.1093/pasj/63.5.1117), through VizieR. "This research is based on observations with AKARI, a JAXA project
  with the participation of ESA." Origin of the data: ISAS/JAXA. Terms
  (https://darts.isas.jaxa.jp/en/datasets/darts:akari-irc-catalogue-allsky-acua-1.0 and
  https://www.isas.jaxa.jp/en/researchers/data-policy/, read 2026-12-07): "These rules follow Government of Japan
  Standard Terms of Use (Version 2.0)" "and are compatible with Creative Commons BY 4.0"; "When using data, please
  indicate origin of the data as "ISAS/JAXA"." JAXA also asks for the AKARI mission papers listed at
  https://www.ir.isas.jaxa.jp/AKARI/Observation/publish/refs.html; that list was not read for this record.
- **JPL Solar System Dynamics** (SBDB and Horizons): https://ssd.jpl.nasa.gov/about/ (no data licence stated; a
  citation is requested).
- **PDS** (NASA Planetary Data System, Small Bodies Node): IRAS Minor Planet Survey (Tedesco et al. 2002) and the
  asteroid occultation compilation of Dunham et al. (2017). The Small Bodies Node's citations
  (https://sbn.psi.edu/pds/resource/imps.html, https://sbn.psi.edu/pds/resource/doi/occ_1.0.html and
  https://sbn.psi.edu/pds/resource/occ.html, read 2026-12-07): "Tedesco, E.F., P.V. Noah, M. Noah, and S.D. Price.
  IRAS Minor Planet Survey. IRAS-A-FPA-3-RDR-IMPS-V6.0. NASA Planetary Data System, 2004; doi: 10.26033/pf3k-m168"
  and "Dunham, D.W., Herald, D., Frappa, E., Hayamizu, T., Talbot, J., and Timerson, B. (2017). Asteroid Occultations
  V1.0, urn:nasa:pds:smallbodiesoccultations::1.0. NASA Planetary Data System, https://doi.org/10.26033/1jy4-f864."
  The project's copy of the summary table is labelled version 1.0 (section 9), so V1.0 is cited; the current version
  is V4.0 (released 2024-04-22, doi:10.26033/ehqs-jp27, cited as Herald et al. 2024). PDS asks for no acknowledgement
  sentence (https://pds.nasa.gov/datastandards/citing, read 2026-12-07), and these pages state no licence.
- **CORA** (astro.kretlow.de/cora): no licence stated; no values shipped.
- **NASA ADS.** Used for the literature and prior-art searches. Acknowledgement (https://adsabs.github.io/help/terms/,
  read 2026-12-07): "This research has made use of the Astrophysics Data System, funded by NASA under Cooperative
  Agreement 80NSSC25M7105." ADS asks that data obtained from its services not be redistributed; this record ships no
  ADS query results, only literature references and links to ADS abstract pages.

## References (short form)

- Cassese et al. 2026, AJ 171, 136; arXiv:2601.02637; doi:10.3847/1538-3881/ae346a.
- Dunham et al. 2017, PDS small-body occultation compilation (urn:nasa:pds:smallbodiesoccultations).
- Gaia Collaboration, Prusti et al. 2016, A&A 595, A1; Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1.
- Grav et al. 2011 (NEOWISE Jupiter Trojans), VizieR J/ApJ/742/40; Grav et al. 2012, ApJ 759, 49 (NEOWISE Jupiter
  Trojans; SBDB diameters of Dracius and Pytho).
- Masiero et al. 2011, ApJ 741, 68 (J/ApJ/741/68); Masiero et al. 2012, ApJ 759, L8 (J/ApJ/759/L8); Masiero et al.
  2014, ApJ 791, 121 (SBDB diameter references in the shipped table).
- Usui et al. 2011, PASJ 63, 1117 (AKARI).
- Tedesco et al. 2002 (IRAS Minor Planet Survey; reference key of the PDS label).
- Keeney et al. 2019, AJ 157, 173 (Rosetta/Alice, comet 67P).
- Morgado et al. 2022, A&A 664, L15 (CHEOPS, Quaoar); Proudfoot et al. 2025, PSJ 6, 146 (JWST, Quaoar);
  arXiv:2510.06366 (JWST, Chariklo).
- Schlichting et al. 2009, 2012 (HST FGS); Doressoundiram et al. 2012, 2014 (CoRoT abstracts).
- arXiv:2611.18452 (TESS TNO search by stacking).
- Ricker et al. 2015 (TESS); Jenkins et al. 2016 (SPOC); Astropy Collaboration 2022; tess-point.
