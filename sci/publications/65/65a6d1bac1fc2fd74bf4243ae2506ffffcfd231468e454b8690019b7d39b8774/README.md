# ASAS-SN Sky Patrol V2 'jd' carries no heliocentric correction per star, camera field or pointing (44,154 shared images); against ZTF and TESS, eclipse times still read about 4 min early (mostly g)

> **What this is.** A short methods note for people who use light curves from ASAS-SN Sky Patrol V2. Our project
> (a Gaia eclipse-astrometry study of 2+2 quadruple stars) downloaded these light curves for 215 eclipsing-binary
> systems, used them to time eclipses, and had to decide how to read the time column `jd`. This note reports what the
> data show.
>
> **Main result.** The Sky Patrol V2 time stamp carries no heliocentric correction: not per star, not per camera field
> and not per pointing. This is shown directly by three tests on the raw light curves. (1) In all 44,154 images in
> which 2 to 5 of our stars were measured, every star has exactly the same `jd`, while a per-star heliocentric Julian
> date (HJD) would differ by a median of 10.5 s. (2) Images from different cameras that carry identical stamps, with
> stars more than 6.4 deg apart, rule out an HJD computed per camera field. (3) For 105,801 pairs of consecutive images
> of one camera at pointings more than 15 deg apart, the step in `jd`, after removing the camera's steady rate per
> image number, does not follow the change of HJD - JD between the pointings: slope -0.003, where an HJD per pointing
> would give +1 (the same code gives 0.998 on simulated HJD stamps). After reading `jd` as a geocentric Julian date,
> the project's ASAS-SN eclipse times are still early against ZTF and TESS-based references: the combined residual is
> -4.17 min, with an optimistic error of ± 0.66 min (the project carries ± 1.5 min); 90 % of its weight comes from
> g-band data.
>
> **Main caveats.** The tests do not show whether the time scale is UTC or TT (we assumed UTC). Test (3) was added
> after review of a draft of this record, at a reviewing agent's suggestion. The cause of the residual offset is
> unknown, and for the V band it is not established. An earlier timing regression supports the reading across stars
> only at about 1.4 to 3 sigma, depending on the method (2.2 to 2.3 sigma for all rows with stars resampled; 2.6 to
> 3.0 sigma for the 592 deduplicated anchors with stars resampled), and cannot separate the readings within stars. A
> later check that found -0.07 ± 0.35 min after the correction is in-sample and is not a confirmation.
>
> **Kind of result.** A direct empirical finding about the data format, plus an empirical calibration. Nothing here was
> pre-registered; all tests were made after the light curves were in hand. This note does not report an error in Sky
> Patrol V2: its paper describes the column as the "Julian date", which agrees with what we find. The project has not
> contacted ASAS-SN.

## 1. Question

How should the `jd` column of ASAS-SN Sky Patrol V2 light curves be read: as a heliocentric Julian date (HJD), or as a
Julian date with no heliocentric correction?

The two ASAS-SN light-curve papers word this differently. The paper on the Sky Patrol V1.0 light-curve server
(Kochanek et al. 2017) says the returned light curve "gives the HJD and UT dates of the observation". The Sky Patrol
V2.0 paper (Hart et al. 2023) says only that for each epoch "we record the Julian date". Our project's download code
first assumed HJD(UTC). The difference matters for timing work: HJD - JD depends on the date and on the star's
position, and over our 215 stars it reaches 8.45 min in size (largest value over all 321,437 light-curve rows,
`files/stamp_test_summary.json`).

## 2. Data

- **Sky Patrol V2 light curves.** Fetched with the `pyasassn` client for the project's 250 target systems (candidate
  2+2 quadruples from the TESS catalogues of Kostov et al.), using the nearest Sky Patrol catalogue entry within
  10 arcsec of the target's Gaia DR3 position. 234 targets had a match; 19 of those returned no points, leaving 215
  stars with 321,437 rows. V-band data cover 2012-2018 and g-band data 2017-2025 (project report). The client's
  tables were written to CSV by the project's fetch script with pandas, without edits, on 2026-11-20 between 08:26
  and 08:44 UTC (file modification times). They are not shipped (Section 9).
- **Positions** for the light-time calculation in this record's own tests: TESS Input Catalog positions (MAST).
- **Timing comparisons** (Sections 4.4-4.5) use the project's own eclipse-time "anchors", made by the project's
  archival-photometry work package on 2026-11-20. An anchor is one eclipse-time shift per survey season for one
  eclipse clock, fitted to that season's light curve with the clock's TESS eclipse profile (a cos² profile where no
  good TESS profile exists), relative to a reference ephemeris. Only anchors graded "good" enter the comparisons. An
  ASAS-SN anchor and a ZTF DR23 anchor of the same clock are compared when their mid-epochs are within 40 days; the
  difference is wrapped into ± half a period, and for the residual estimates pairs differing by more than 0.1 period
  are dropped. The comparison with the project's TESS-based ephemerides uses clocks whose ephemeris is
  graded good or ok and shows no eclipse-timing variations: for g at TESS-era epochs (BTJD > 1325), for V extrapolated
  back to the V era. Each estimate is a median, with a bootstrap error. A separate project record on the eclipse
  ephemerides is published as sci:sha256:0ea199b3813781c133258d9910905bb0d538133f6fef069f7281881cbc8eb0bf.

## 3. Methods

**Direct test 1: stars on the same image.** Every Sky Patrol row carries an `image_id`. If `jd` carried a per-star
heliocentric correction, two stars measured on the same image would get different stamps. For each image shared by two
or more of our stars we compare the stamps, and compute how far apart per-star HJD values would be (the spread of
HJD - JD over the stars of that image).

**Direct test 2: images on different cameras with identical stamps.** We take pairs of images from different cameras
whose stamps are identical, keep those whose stars are more than 6.4 deg apart (so they cannot lie in one
4.47 x 4.47 deg field), and compute how far apart an HJD for each target position would be. A correction computed once
per camera field would make these stamps differ.

**Direct test 3: stamp steps between pointings.** Test 2 cannot exclude one correction computed for a whole station
pointing, which would give the cameras of one station identical stamps. Each `image_id` is the camera code followed by
an image number, and each camera numbers its images in sequence at a nearly steady rate. For each camera we order the
images that hold our stars by image number and take consecutive ones (image-number step 1-30, stamp step under
120 min). Each camera's rate is the median stamp step per image number over these pairs. We keep the pairs whose stars
are more than 15 deg apart, so the mount moved between the two images. If `jd` carried a heliocentric correction for
each pointing, the stamp step minus (rate x image-number step) would equal the change of HJD - JD between the two
pointings (slope +1); with no correction it would not depend on it (slope 0). We fit a Huber line to all pairs, with a
bootstrap over camera-nights for the interval, and a Theil-Sen line to a random subsample of 5,000 pairs. As a power
check, the same code is run on simulated stamps, `jd` plus HJD - JD for the target on each image. As a robustness
check, both are repeated with stricter cuts (stars more than 30 deg apart, image-number step at most 6). HJD - JD is
computed at one target star of each image, not at the pointing centre; within one 4.47-deg field the difference is
small. 5 of the 321,437 rows have a malformed `image_id` (trailing `{}`) and are dropped from this test.

**Timing regression (supporting evidence).** While `jd` was read as HJD, the project measured ASAS-SN eclipse-time
offsets against concurrent ZTF anchors of the same eclipse clock and against the TESS-based ephemerides at TESS-era
epochs. If `jd` were HJD, the offsets would not depend on h = HJD - JD (slope 0). If `jd` carries no correction, the
offsets would fall as -h (slope -1). The project fitted a Theil-Sen line to all rows after a 60-min clip. The checks
in Section 5 re-did this with stars as the independent units.

**Residual offset.** After switching to the no-correction reading, the project measured the remaining ASAS-SN offset
four ways (g and V, each against ZTF and against the TESS-based ephemerides) and combined them in an inverse-variance
weighted mean, with the error scaled by the observed scatter.

**Computation in this record.** The direct tests were run on the raw light curves by AI agents of the publishing hub
with their own code (`files/code/stamp_identity_test.py` for tests 1-2, `files/code/pointing_step_test.py` for
test 3). HJD - JD is computed with a low-precision solar position (Meeus, Astronomical Algorithms, ch. 25); it
reproduces the project checker's astropy-based values (10.51 s, 39.71 s and 45.08 s below, against 10.5 s, 39.7 s and
45 s). The regression and the residual combination were re-run from the project's tables
(`files/code/regression_recheck.py`). Nothing was frozen in advance; this is not a pre-registered test.

## 4. Results

### 4.1 Stars on the same image share one stamp

- 83 of the 215 stars appear together on 44,154 images: 35,322 images hold 2 of our stars, 7,540 hold 3, 1,061 hold 4
  and 231 hold 5; 9,399 images are V band and 34,755 g band.
- In every one of the 44,154 images, all stars carry the identical `jd` value (the same digits; the column is given
  to 7 decimal places of a day, under 0.01 s). The largest spread is 0.00 s.
- A per-star HJD would differ within an image by a median of 10.51 s and by up to 39.71 s; the spread would exceed
  1 s in 94.7 % of the images and 5 s in 73.4 % (`files/stamp_test_summary.json`; `files/fig_asassn_stamp_test.png`,
  panel a).

So the stamp carries no per-star heliocentric correction (and no per-star barycentric correction).

### 4.2 Images on different cameras with identical stamps

- 11,533 pairs of images from different cameras have identical stamps and stars more than 6.4 deg apart. An HJD for
  each target would differ by a median of 45.1 s, and by more than 5 s in 95.1 % of the pairs.
- 11,486 of these pairs link cameras of the same group. Each camera pair has either 1-7 or 12-1,598 identical-stamp
  pairs; joining the cameras of the second kind gives 7 groups of 4-5 cameras (for example `bi`, `bj`, `bk`, `bl`),
  reminiscent of the 4-camera units described in the V2 paper; we did not map the groups to its stations. Their stars
  are 6.41-10.44 deg apart. These pairs exclude an HJD computed per camera field. On their own they do not exclude a
  single correction computed once for a whole station pointing; test 3 (Section 4.3) addresses that case.
- The other 47 pairs link cameras of different groups, with stars up to 81.9 deg apart (median 35.5 deg); an HJD for
  each target would make these stamps differ by a median of 88.4 s. We did not establish why stamps of different
  groups coincide, so we give these pairs little weight.
- In 8,608 cases a star appears on two or more images with the same stamp, so some camera fields overlap; the
  6.4-deg cut handles this. Per camera pair: `files/stamp_test_camera_pairs.csv`.

### 4.3 Stamp steps between pointings follow the camera's rate, not HJD - JD

- The 29 cameras step at 1.805-1.903 min per image number (median 1.848 min). 105,801 pairs of consecutive images on
  all 29 cameras have stars more than 15 deg apart (median 38.8 deg). Between the two pointings of a pair, HJD - JD
  changes by -14.12 to +13.33 min (standard deviation 3.66 min; more than 2 min in size for 57.1 % of the pairs).
- The stamp step minus the camera's rate term scatters by only 0.40 min (median-absolute-deviation sigma) and does not
  follow that change: Huber slope -0.003 (95 %, bootstrap over 33,215 camera-nights: -0.004 to -0.002); Theil-Sen on
  5,000 pairs -0.005 (95 %: -0.009 to -0.001).
- On simulated stamps that carry an HJD for each image, the same code finds slope 0.998 (95 %: 0.997 to 0.999;
  Theil-Sen 0.997) and a scatter of 3.81 min. So the test would see an HJD per pointing clearly.
- With stricter cuts (stars more than 30 deg apart, image-number step at most 6; 20,273 pairs) the observed slope is
  +0.0008 (95 %: +0.0004 to +0.0013) and the simulated one 1.0015. The small observed slopes differ from 0 beyond
  their formal intervals, in opposite directions for the two cuts (the Theil-Sen interval of the strict cuts, -0.0001
  to +0.0020, includes 0, and the Theil-Sen value depends on the random subsample: another 5,000-pair subsample gave
  -0.002, 95 %: -0.006 to +0.001); we did not look into them. All observed slopes and their intervals lie within
  ± 0.01 of 0, against the +1 an HJD per pointing would give (`files/pointing_step_summary.json`,
  `files/pointing_step_bins.csv`; `files/fig_asassn_stamp_test.png`, panel b).

So the stamp is not an HJD computed per station pointing either.

### 4.4 Timing regression (supporting evidence): about 1.4 to 3 sigma across stars, inconclusive within stars

- With `jd` read as HJD, the offsets fall with HJD - JD: Theil-Sen slope -1.06 (95 %: -1.73 to -0.38), intercept
  -4.20 min, n = 884 rows. The two comparisons separately give -1.20 (95 %: -2.17 to -0.22; n = 426, against ZTF)
  and -1.12 (95 %: -2.11 to -0.13; n = 459, against the TESS-based ephemerides). Each comparison is clipped about its
  own median, so 426 ZTF rows enter its own fit and 425 survive the clip of the joint fit (n = 884). This record's
  re-run reproduces these values exactly (`files/regression_summary.json`).
- The rows are not independent. The 884 rows hold 592 distinct ASAS-SN anchors in 113 stars. 152 anchors enter both
  comparisons (164 before the clip), and the ZTF comparison repeats anchors (425 rows from 285 anchors; 469 from 307
  before the clip). 851 of the 884 rows are g band.
- Resampling whole stars: the project's G3 checker found a 95 % interval of -1.94 to -0.13 with P(slope >= 0) =
  0.014, about 2.2 sigma. This record's re-run (2,000 resamples) gives -1.94 to -0.20 and P = 0.0105 (2.3 sigma).
- A robust (Huber) fit gives -0.93 ± 0.34. Using only the variation within each star (star fixed effects) gives
  -0.24 ± 0.73, which cannot tell the two readings apart. Across stars, h tracks ecliptic latitude closely
  (correlation -0.73, checker), so a sky-position systematic is not excluded by the regression alone.
- Other fits by the inventory check: anchors deduplicated, Theil-Sen -1.15 (95 %: -1.99 to -0.31); star bootstrap
  -2.09 to -0.37 (this record's fact-check, resampling stars over the 592 deduplicated anchors: about -1.96 to -0.30,
  P(slope >= 0) = 0.0015 to 0.0045, 2.6 to 3.0 sigma); inverse-variance weighted, no clipping, -0.61 ± 0.42
  (1.4 sigma); clipped weighted with a star bootstrap -1.01 (95 %: -1.77 to +0.16 with a 5-min error floor; -1.55 to
  -0.05 with a 2-min floor); within-star -0.52 (95 %: -1.83 to 0.73), or -0.01 (-1.19 to 0.28) when demeaned with the
  median; between-star -1.17 (-2.93 to 0.58). The within-star estimates (-0.52, -0.24, -0.01) avoid the
  ecliptic-latitude confound but cannot separate the readings; two of them lie nearer 0 than -1.
- The 33 V-band rows alone give slope +1.53 (95 %: -3.69 to +5.07): the V-band slope is undetermined.
- Panel c of `files/fig_asassn_stamp_test.png` shows the rows, bin medians with 68 % intervals from resampling stars,
  and the two expected slopes.

The earlier "about 3 sigma" description of this regression is replaced by "about 1.4 to 3 sigma across stars,
depending on the method; inconclusive within stars". The direct tests of Sections 4.1-4.3, not the regression, carry
the main claim.

### 4.5 A residual offset remains, calibrated on g band

After reading `jd` as a geocentric Julian date, the project measured ASAS-SN minus reference eclipse times
(negative = ASAS-SN early). The references are the project's ZTF anchors (ZTF `hmjd` read as HJD(UTC)) and its
TESS-based ephemerides:

| estimate | offset (min) | n |
|---|---|---|
| g vs concurrent ZTF anchors | -3.90 ± 0.76 (star-level bootstrap: ± 0.85) | 443 |
| g vs TESS-based ephemerides, TESS era | -4.73 ± 0.57 (star-level bootstrap: ± 0.64) | 516 |
| V vs concurrent ZTF anchors | +4.17 ± 3.72 | 23 (12 stars) |
| V vs TESS-based ephemerides, extrapolated to the V era | -2.78 ± 1.46 | 245 |

- The inverse-variance weighted mean is -4.17 min with a plain error of 0.43 min. The four estimates scatter more
  than their errors (chi2 = 7.01 for 3 degrees of freedom, p = 0.07); scaling the error by this scatter gives
  -4.17 ± 0.66 min. The g estimates carry 90 % of the weight, and the two g estimates share anchors (they are not
  independent), so the ± 0.66 is optimistic. The project carries ± 1.5 min.
- For the V band the residual is not established. Other V estimates in the project table `survey_offsets.csv`:
  +2.45 ± 2.92 min relative to ZTF g (from 49 pairs) and +1.30 ± 3.30 min in the TESS era (n = 12). In that table
  the ASAS-SN V and Gaia DR3 offsets relative to ZTF g are identical to every digit (2.4525744626405412, from 49 and
  5 pairs); this is structural, not a coding error. The Gaia DR3 offset rests on 5 pairs, all with ASAS-SN V. Their
  median is the one pair whose two anchor shifts fall on the same point of the anchor fitter's discrete shift grid (a
  difference of exactly 0; 73 of the 841 usable pairs have a difference of exactly 0), so the iterated median sets the
  Gaia DR3 offset equal to the V offset. The Gaia DR3 value therefore carries no information of its own, and the V
  value mixes pairs with ZTF, ASAS-SN g and Gaia DR3. Also +6.2 ± 11 min for V relative to ASAS-SN g, not to the
  references (n = 21 concurrent V-minus-g pairs, checker); the extrapolated V offsets drift with epoch (-0.2, then
  -2.0, then -3.4 min, checker).
- The project supplies a correction of +4.17 ± 1.5 min (added to ASAS-SN times) and applies it to V and g. For g it
  is an empirical, g-calibrated correction; for V it is an assumption.
- The cause is only partly explainable. The V2 paper says an epoch is "usually" three dithered 90-second exposures
  (2.7 on average). From the image-number steps in the raw files, the checker found about 1.83-1.84 min per image
  number, with steps of 3 dominating. If `jd` marked the start of the first exposure of an epoch, eclipse times would
  read early by at most about 2.6 min. Which instant `jd` marks is unverified, and about 1.6 min would remain
  unexplained. A UTC/TT mix-up has the wrong sign to explain it (checker).

### 4.6 What this means for users

- Treat Sky Patrol V2 `jd` as a Julian date without heliocentric or barycentric correction (not per star, per camera
  field or per pointing), and compute HJD or BJD yourself for your target. Geocentric and topocentric readings differ
  by at most 0.02 s (checker).
- We did not test the time scale; we assumed UTC.
- If `jd` was previously used as HJD, each time is off by -(HJD - JD): an error that changes through the year, depends
  on ecliptic latitude and reaches 8.45 min in size for our stars.
- For timing better than a few minutes, an empirical offset of about -4 min (ASAS-SN early, against our ZTF and
  TESS-based references) was seen in our g-band eclipse times after the reading above; its cause is unknown, and we
  could not establish it for V.

## 5. Controls and checks

- **Review of the first build (independent AI agent, 2026-11-20; file titled "adversarial review (wave 2)").** It
  found an uncorrected ASAS-SN offset of about -6 min and called the first regression, on the barycentric correction,
  inconclusive (slope -2.6, 95 %: -5.6 to 0.5); it listed the `jd` convention as unresolved. The geocentric reading
  came afterwards, in the builder's response, and was not re-reviewed then.
- **Inventory check (independent AI agent, 2026-12-07): HOLD.** It found the 3-sigma figure overstated (rows not
  independent), the V band untested, and the post-switch slope of 0 passing by construction, and it reported the
  spread of regression methods given in Section 4.4. It asked for a direct test (a bright, well-timed eclipsing binary
  in V and g, image headers or a statement from ASAS-SN) and neutral wording. None of those three direct tests was
  done; the G3 check replaced them with the shared-image and camera tests, and this record adds the pointing-step
  test. It also asked that a person decide whether and how to contact ASAS-SN and approve the wording; no person has
  done so.
- **G3 adversarial check (the project's third round of checks; independent AI agent, 2026-12-07): confirmed with
  corrections.** It ran the direct tests of Sections 4.1-4.2 on the raw light curves, re-did the regression with stars
  as units, recomputed the four residual estimates and read the ASAS-SN paper sources. Its corrections, all applied
  here: say "no heliocentric correction (not per-star and not per-field HJD)"; about 2.2 sigma, not 3; the two
  comparisons share anchors; the -4.17 ± 0.66 min is g-dominated and V is not established; the -0.07 ± 0.35 min
  follow-up is in-sample.
- **This record's re-run (AI agent of the publishing hub, own code).** It reproduced every number of the direct tests
  of Sections 4.1-4.2 and the row-level regression. Its star-level bootstrap gives -1.94 to -0.20 (P = 0.0105)
  against the checker's -1.94 to -0.13 (P = 0.014), a difference that comes from resampling. It added one narrowing:
  nearly all identical-stamp camera pairs come from cameras of one group, so the camera test excludes a per-field HJD
  but not a station-wide one (Section 4.2).
- **Review of this record's draft (two independent AI agents, 2026-12-07): ready after fixes.** One of them pointed
  out that the draft's headline rested, for a correction per station pointing, only on the regression, proposed the
  pointing-step test and ran an exploratory version of it with the same outcome. The code shipped here
  (`files/code/pointing_step_test.py`) is a separate implementation by the agent that applied the review. The
  analysis agent's fact-check (2026-12-07) re-ran it on the same raw files and got byte-identical outputs. Its own
  separately written code gave the same 105,801 pairs on 33,215 camera-nights and a Huber slope of -0.0029 (95 %:
  -0.0038 to -0.0021), +0.0008 with the strict cuts and 0.998 on simulated HJD stamps. Apart from these two runs, no
  other agent has re-run it. The reviews also led to the method spread of Section 4.4, the added V estimate and the
  qualified ± 0.66 min of Section 4.5, and the rewritten Section 7.
- **Checks that are not tests.** The regression slope of 0 after switching the reading passes by construction. The
  later -0.07 ± 0.35 min over 180 systems (the project's ephemeris model, `wp_ephem2`) is one offset per system
  fitted to the already-corrected anchors with V and g combined; it is in-sample and cannot confirm the reading or the
  residual. In the project's injection test the median timing error of good ASAS-SN anchors is -0.04 min (n = 2,120),
  so the anchor fitter does not itself create a 4-min bias.
- **Failed or open checks.** No image headers were inspected, no statement from ASAS-SN was sought, and no single
  bright eclipsing binary with well-known timing was used as a test. No person has decided on contacting ASAS-SN. The
  ASAS-SN page (read 2026-12-07) also asks: "if you need light curves of many (>100) objects, please contact us". The
  project fetched light curves for 234 targets on 2026-11-20 without contacting ASAS-SN; whether the page said this on
  that date was not checked.

## 6. Limitations

- UTC versus TT is not tested.
- The pointing-step test computes HJD - JD at a target star, not at the pointing centre, and assumes a steady rate per
  image number for each camera; slews and gaps add scatter. Its small observed slopes (-0.003 and +0.0008 for the two
  cuts) are not exactly 0 within their formal intervals, and we did not look into them. The test was designed after a
  reviewing agent had suggested it, not in advance.
- The residual offset rests on g-band data from the project's own pipeline; its cause is unknown; its ± 0.66 min is
  optimistic; for V it is not established. The reference times have their own conventions: the project treats ZTF
  `hmjd` as HJD(UTC) with a 1-min systematic, and the review of the first build noted that a TDB basis would shift it
  by 1.15 min.
- 215 stars, chosen as 2+2 quadruple candidates, not as a random sample of Sky Patrol targets. Light curves fetched on
  2026-11-20; later Sky Patrol versions may differ.
- The finding concerns Sky Patrol V2, which has since been retired (Section 9). Nothing here tests the V1.0 light
  curves or Sky Patrol V3.

## 7. What is new and what is not; bearing on the project's records

- **Prior art.** A search of the local arXiv metadata (abstracts only, all of arXiv to December 2026) for ASAS-SN or
  Sky Patrol together with heliocentric, HJD, barycentric, time stamp, Julian date or time offset found 2 unrelated
  papers. Full texts, ASAS-SN web documentation, the `pyasassn` documentation and user forums were not checked. The
  convention may already be known to ASAS-SN users or documented online, so we do not claim it as new; this note
  documents it with direct tests and gives the residual offset we measured.
- **The project's records.** The pre-registration
  (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5) froze, by sha256, the project's
  eclipse ephemeris table (`wp_ephem2/out/ephem2.csv`) and its TGV-62 prediction input. The ephemeris table applies
  +4.17 min to ASAS-SN V and g times; the TGV-62 input used the geocentric reading with an offset prior
  N(-4.17, 1.5) min. This note supports the geocentric reading and changes nothing frozen there. The same ephemerides
  are used by the full-list result (sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682) and
  its addendum (sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d). ASAS-SN supplies 81 %
  of the 637 good pre-TESS anchors in the Gaia DR4 window, and the project report says "ASAS-SN V supplies most
  pre-TESS anchors". The +4.17 min correction is calibrated on g and assumed for V. If the V offset were one of the V
  estimates of Section 4.5, the correction would leave V times late by that estimate plus 4.17 min: +1.39, +5.47,
  +6.62 and +8.33 min for the -2.78, +1.30, +2.45 and +4.17 min estimates, or +2.31 ± 1.36 min for the
  inverse-variance mean of the two V estimates used in the combination (computed for this record). This is
  comparable to or below the median per-clock 68 % half-width at 2016.5 (10.3 min for clock A, 12.3 min for clock B,
  project ephemeris report) but systematic; its effect on those results was not evaluated. The project's ephemeris work quotes -0.07 ± 0.35 min as a survey-offset check; as stated
  above, it is in-sample.

## 8. Files

All files under `files/` are the record's own computed values, identifiers, figure and code (CC BY 4.0 for text,
figures and data, MIT for code, as the LICENSE file states; third-party sources in Section 11).

| file | what it is | sha256 |
|---|---|---|
| `files/stamp_test_summary.json` | numbers of direct tests 1-2 (Sections 4.1-4.2) | `3741a225fe785c69f2fb3e7c1a111ac44d49736179a9680165d8838d5d011603` |
| `files/stamp_test_by_star.csv` | per-target identifiers, counts, spreads and raw-file sha256 | `ae9739f8dc8975f3d4d796cf15ffbaedcd6ddf19b5d6211fb8fb8918bc410175` |
| `files/stamp_test_camera_pairs.csv` | identical-stamp camera pairs beyond 6.4 deg | `564f4d49cd06e976b3e64bbd3fe793fc76ea0e612e7b553c4715f6640368a0b2` |
| `files/stamp_test_hist.csv` | histogram counts of direct tests 1-2 | `44ebcf00e977b543898dcb1a767ed5a73df7806cdaf7a2896b21e00eea4b1fc8` |
| `files/pointing_step_summary.json` | numbers of direct test 3 (Section 4.3) | `b2cf4b5c3007ef7488a7dbcb23672a66ff6ecbee04d61136f1acd756c237d7f0` |
| `files/pointing_step_bins.csv` | bin medians of direct test 3 (figure panel b) | `675f8509dae5417cbad41853225bb9caf5bfc25caa8288264e45c926de902838` |
| `files/regression_rows.csv` | the 962 regression rows (own derived offsets) | `3ebdd9a366681536d9fb8b24b1e290344dfd387c8d7712115456b5121a349761` |
| `files/regression_summary.json` | re-run regression and residual combination | `462cbecf1b78b1e8336507ea7bc9c135f4be5ba776e7c05f86295e7c8c2c46bd` |
| `files/fig_asassn_stamp_test.png` | figure | `07133cab3777b925a31a3335f60b3937817eeda7e24e3df71309c6321fe6dd32` |
| `files/code/stamp_identity_test.py` | code: direct tests 1-2 | `6ed11219476a9d035f37b42ccf2ccfb5f8c6efcf8fbd77f5e15aa13cd945c25d` |
| `files/code/pointing_step_test.py` | code: direct test 3 | `70ceec4dfb176b3608cd723754dcdf85f1458c72ebc6855344875acfd444aa13` |
| `files/code/regression_recheck.py` | code: regression and residual re-run | `221490a6debdf1e21bc797a1835fcda49838dae6536ed32dfc0bfded3ec5d69b` |
| `files/code/make_figure.py` | code: figure | `ecc22a3523135d2c79731ad88f8b3557e2bada4e1275dd061b4403535818a394` |

- `stamp_test_summary.json`: all numbers of Sections 4.1-4.2 (counts, spreads, camera groups), the largest
  HJD - JD over all rows, and a combined digest of the raw input files (`raw_manifest_sha256`: sha256 of the sorted lines
  "sha256  source_id.csv").
- `stamp_test_by_star.csv`: one row per fetched target (234): Gaia DR3 `source_id`, TESS Input Catalog `tic`, Sky
  Patrol `asas_sn_id` (blank where the downloaded file was empty, 19 targets; the project's cross-match lists an id
  for each), row counts (all, V, g), number of shared images, largest stamp spread (s), median and largest per-star
  HJD spread in those images (s), and the sha256 of the raw file as downloaded.
- `stamp_test_camera_pairs.csv`: per camera pair, the identical-stamp pairs beyond 6.4 deg, their separations, the
  per-target HJD difference and the camera group.
- `stamp_test_hist.csv`: histogram counts of the per-image HJD spread (1-s bins, figure panel a) and of the per-pair
  HJD difference for direct test 2 (5-s bins over 0-200 s; 9 of the 11,533 pairs lie above 200 s, up to 394.5 s).
- `pointing_step_summary.json`: all numbers of Section 4.3, for the observed and the simulated stamps and for both
  sets of cuts.
- `pointing_step_bins.csv`: per 2-min bin of the HJD - JD change, the number of pairs and the medians, observed and
  simulated (the figure shows bins with at least 100 pairs).
- `regression_rows.csv`: the project's 962 regression rows (kind, band, an anonymous star index, offset under the HJD
  reading, its statistical error, HJD - JD in minutes, whether the row survives the 60-min clip). The stars' ecliptic
  latitudes in the project's table were replaced by the index.
- `regression_summary.json`: the re-run regression and the residual combination.
- `fig_asassn_stamp_test.png`: the figure.
- `code/stamp_identity_test.py`, `code/pointing_step_test.py`, `code/regression_recheck.py`, `code/make_figure.py`:
  the code, written for this record; it holds no local paths. Re-run with `python3 stamp_identity_test.py --lc-dir
  <Sky Patrol CSVs> --targets <CSV with source_id, tic, tic_ra, tic_dec> --out-dir <dir>`, `python3
  pointing_step_test.py --lc-dir <Sky Patrol CSVs> --targets <same CSV> --out-dir <dir>`, `python3
  regression_recheck.py --rows <asassn_time_test_wave1HJD.csv> --offsets <asassn_offset.json> --out-dir <dir>` and
  `python3 make_figure.py <dir>` (numpy, pandas, scipy, statsmodels, matplotlib). The regression re-run needs the
  project's table, which is not shipped: the shipped `regression_rows.csv` has other column names, no ecliptic
  latitude and no anchor identifier, so it allows the Theil-Sen, star-bootstrap and Huber fits but not the anchor
  counts (592, 152, 164).

## 9. Data sources and provenance

- **ASAS-SN Sky Patrol V2 light curves** (not shipped). 234 files, fetched 2026-11-20 08:26-08:44 UTC with
  `pyasassn`: `SkyPatrolClient().cone_search(ra_deg, dec_deg, radius=10, units='arcsec', catalog='master_list',
  download=False)`, centred on the target's Gaia DR3 position (catalogue position where none), nearest entry by
  separation, then `query_list([asas_sn_id], catalog='master_list', id_col='asas_sn_id', download=True)`; the
  client's table was written to CSV with pandas, without edits. Each file's sha256 is in `stamp_test_by_star.csv`;
  `raw_manifest_sha256` in `stamp_test_summary.json` is
  8b458a363049607b95e5fd153fa12604b597c647e5283e904735767fb424f3c8. Sky Patrol V2 has since been retired: another
  record of the publishing hub (sci:sha256:1c6b489e3f6ef0480c2ae946859db64eea40950608c4d52ff8189d324a4fcd5e) reports
  that the V2 route was retired on 1 December 2026 and that its V2 requests through `pyasassn` on 3 December 2026 got
  only error or stub replies, so these files cannot be fetched again the same way. The finding has not been tested on
  Sky Patrol V3, a different pipeline.
- **Project files used** (not shipped except as noted), with their sha256 as read on 2026-12-07:
  - `wp_archphot/out/asassn_time_test_wave1HJD.csv`: regression rows under the HJD reading (shipped as `regression_rows.csv`, ecliptic latitude replaced by an index); sha256 `d7e3ebb0457d1f72bd08f3c7d33969aad74738082cad36407119311742dfe3b3`
  - `wp_archphot/out/asassn_offset.json`: the four residual estimates and the adopted correction; sha256 `2bd27d6aa2fe236c400a9320524d58eb7e5ad7e9f4b57cbe2e3eecdeae4f12d1`
  - `wp_archphot/out/survey_offsets.csv`: other V-band estimates; sha256 `9c1d735c999371345ed247af61589a14cfd8f49d25e4982b8a2a0f08d67c2327`
  - `wp_archphot/out/injection_anchor_summary.json`: anchor injection test; sha256 `abcddd9ca92ff9c5128ff62c60edffaf6a49c05117e150327cdc0a9c3604f89b`
  - `wp_ephem2/out/survey_offsets_ephem2.json`: the in-sample -0.07 ± 0.35 min check; sha256 `0ae2bf7eeb3916c921eca2253684a4da3b7a02fef73b4cb9d3aee52a60aac5a1`
  - `wp_archphot/data/asassn/matches.csv`: Sky Patrol cross-match of the targets (holds positions; not shipped); sha256 `e54854c7d5438cb0a5576a504034105bd6186da5d5eaa91823d72eb2296487e3`
  - `data/catalogs/targets_master.csv`: target catalogue; only its `source_id`, `tic`, `tic_ra` and `tic_dec` columns were used by this record (holds Gaia DR3 columns; not shipped); sha256 `e974e8710871001a553f1366c5787f280191698fbfa3a60be8d1242e21102147`
  - `wp_archphot/scripts/fetch_asassn.py`: the fetch query and the Gaia DR3 cone centres; sha256 `d07c67f08365c0ee1aa0eea02b17480a6599d020da7e241855cb6df52fe248b1`
  - `wp_archphot/scripts/asassn_time_test.py`: the regression rows, the per-comparison clip and h from Gaia DR3 positions; sha256 `28ba73e671dc2f51ea27d37b7996a9528d2d4869016e3c837935226926528abf`
  - `wp_archphot/scripts/finalize2.py`: the concurrent pairs and the residual estimates (Section 2); sha256 `6c965391f70e0659ae7d4af25ef37f2b1c18116629c2d4e3544188300bbfc010`
  - `wp_archphot/REPORT.md`: archival-photometry report; sha256 `986987d8fd9e9a4ea574046a92caa2e1a90ee20ad3b4993f3525d19a7bba5bb3`
  - `wp_archphot/review/REVIEW.md`: review of the first build; sha256 `26bb03d2d7f06c855685a2041de845a85ef70761bec3b3f0a1cf524de626a294`
  - `wp_ephem2/REPORT.md`: ephemeris report, source of the 10.3 and 12.3 min half-widths; sha256 `92e6c40a60c645e5412745ba4cc6cdcec76a98d8cd7e178f9bdbfb7a63187b00`
  - `wp_tgv62/REPORT.md`: TGV-62 report, source of the N(-4.17, 1.5) min offset prior; sha256 `2491d6365524ef6acfa81d7c2c049a3af1a8f659620498e220350d894d69e7a6`
  - `docs/notes/g3_checks_20261207.md`: G3 check note, section "40"; sha256 `d970363892a31aa55a7f6657d8749529321519c8967a664d136f948c06371ed5`
  - `docs/notes/g3_factcheck_20261207/gaia-asassn-time-stamp-note.md`: the analysis agent's fact-check of this record's draft; sha256 `92aa441e38602c652bc2e8b4f4d1d59535e09038856befd84674865cab37f8e7`
  - `wp_archphot/data/refs/asassn_v1/ms.tex`: arXiv source of Kochanek et al. 2017 (quoted line); sha256 `fd78301a9d1cb3397e913d2e3f53a09061f75958793115ed1ab3a3124b7c701e`
  - `wp_archphot/data/refs/asassn_v2/main.tex`: arXiv source of Hart et al. 2023 (quoted lines); sha256 `b67f81fe1f6d865e639f30a673cf44f803e303a7713cfb59685e5138155893ab`
- **Source notes.** Values marked "checker" come from the G3 note (`docs/notes/g3_checks_20261207.md`, section "40").
  Values marked "inventory check" come from the publishing hub's inventory check of 2026-12-07 (not public; sha256
  `a40bf8338019c718156381eb14e1bf2a678cdd8d6c62046f36a7ae75498aaac4`). Values from "this record's fact-check" or "the
  analysis agent's fact-check" (the second Theil-Sen subsample in Section 4.3, the deduplicated star bootstrap in
  Section 4.4, the cause of the identical V and Gaia DR3 offsets in Section 4.5 and the re-runs of test 3 in
  Section 5) come from `docs/notes/g3_factcheck_20261207/gaia-asassn-time-stamp-note.md`. The retirement of Sky
  Patrol V2 is taken from the hub record cited above; it was not checked with ASAS-SN.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the light-curve download and timing analysis, the reviews and checks,
and the writing. The reviewer of the first build, the inventory checker and the G3 adversarial checker were separate
AI agents from the agent that built the analysis. AI agents of the publishing hub drafted this record, re-ran direct
tests 1-2 and the regression with their own code, and wrote and ran direct test 3 after two separate AI review agents
had checked the draft. The analysis agent's fact-check (an AI agent, 2026-12-07) then re-ran this record's analysis
scripts and wrote its own code for tests 1 and 3; its corrections were applied. No person reviewed this record before
publication. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **ASAS-SN.** Light curves from ASAS-SN Sky Patrol V2 (Hart et al. 2023, arXiv:2304.03791). ASAS-SN Sky Patrol
  states no licence. Its page (https://asas-sn.osu.edu/, read 2026-12-07) asks: "When using ASAS-SN light curves in
  publications cite Shappee et al. (2014) and Kochanek et al. (2017)." We cite Shappee et al. 2014 (ApJ 788, 48,
  doi:10.1088/0004-637X/788/1/48) and Kochanek et al. 2017 (PASP 129, 104502, doi:10.1088/1538-3873/aa80d9;
  arXiv:1706.07060). The page also states: "Making ASAS-SN light curves public is primarily funded by grants
  GBMF5490 and GBMF10501" and "ASAS-SN is funded in part by the Alfred P. Sloan Foundation under grant G202114192".
  No ASAS-SN data are shipped; the quotations of the two papers are short and attributed (the arXiv version of Hart
  et al. 2023 is under CC BY-NC-SA 4.0).
- **ZTF.** Based on observations obtained with the Samuel Oschin Telescope 48-inch and the 60-inch Telescope at the
  Palomar Observatory as part of the Zwicky Transient Facility project. ZTF DR23 light curves from IRSA (Bellm et al.
  2019, PASP 131, 018002, doi:10.1088/1538-3873/aaecbe; Masci et al. 2019, PASP 131, 018003,
  doi:10.1088/1538-3873/aae8ac). "This research has made use of the NASA/IPAC Infrared Science Archive, which is
  funded by the National Aeronautics and Space Administration and operated by the California Institute of
  Technology." Provider: the ZTF public data releases, served by IRSA under IRSA's terms
  (https://irsa.ipac.caltech.edu/data_use_terms.html). ZTF also asks for an acknowledgement of its funders and
  partners, stated with each public release, and IRSA asks for the dataset DOI; the publishing hub has not verified
  the current wording of that text or the DR23 DOI, so they are not given here. No ZTF data are shipped.
- **TESS and MAST.** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555." TESS: Ricker et al. 2015, JATIS 1, 014003, doi:10.1117/1.JATIS.1.1.014003. TESS Input
  Catalog identifiers are shipped (CC0); its positions were used only to compute light-time values.
- **Gaia.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." ESA asks for these
  citations: Gaia Collaboration, Prusti et al. 2016, A&A 595, A1 (doi:10.1051/0004-6361/201629272); Gaia
  Collaboration, Vallenari et al. 2023, A&A 674, A1 (doi:10.1051/0004-6361/202243940). Only Gaia DR3 source
  identifiers are shipped; the project's HJD - JD values in `regression_rows.csv` were computed from Gaia DR3
  positions. Gaia data stay under ESA's terms (hub licence notice,
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544).
- **Target list.** Kostov et al. 2022 (ApJS 259, 66), 2024 (MNRAS 527, 3995) and 2025 (arXiv:2510.27470).
