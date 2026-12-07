# JWST guide stars (7,604 h), TESS 20-s data (1.44e7 star-h): no significant KBO occultations; for q=3.8 extended to 0.1 km, N(r>0.25 km) < 3.1-3.4e7 deg^-2 at the ecliptic (90%), not yet constraining

> **What this is.** A search of two public space archives for serendipitous stellar occultations by small, unknown
> Kuiper-belt objects (KBOs): the 64-ms guide-star photometry that JWST records on every visit, and the TESS 20-s
> light curves of stars near the ecliptic. It is a **limit**, not a detection.
>
> **Main result.** JWST: in the new 10-20 degree band (3,147 good hours) no candidate survived the vetoes. In the
> first run's |beta| < 10 degree bands (4,456 h), one marginal dip (S = 8.4) passes all six vetoes and was set aside
> by judgement, so the primary count over all 7,604 good hours is 0. With that count the 90% upper limit is
> **N(r > 0.25 km) < 3.1-3.4e7 per square degree** at the ecliptic, for a size distribution with q = 3.8 extended
> down to 0.1 km and the project's primary latitude profile; counting the dip, it is 5.2-5.7e7. **This limit rests
> about 82% on the first ("litmine") run** (its |beta| < 10 degree bands carry 0.724 of the 0.879 expected events
> for the HST normalisation), **which no independent check covered**. The pre-registered new band alone gives
> N(r > 0.25 km) < 1.8-1.9e8 (1.6e8 as filed; hub arithmetic from the per-band expectations), **about 5.7 times
> weaker**. TESS: in 1.44e7 near-ecliptic 20-s star-hours there is no significant excess over a high-latitude
> control; monosize 90% limits are about **N(r > 4.2 km) < 5.1-6.5e4** and **N(r > 8.8 km) < 1.8-2.0e4 per square
> degree**.
>
> **Main caveats.** (1) The limits **do not yet constrain published size distributions**: the JWST power-law limit is
> about 3 times above the HST measurement (1.1e7). The JWST null is consistent with the HST and Arimatsu et al.
> measurements (two-experiment P = 0.48 and 0.22 under the primary profile; 0.25-0.73 and 0.11-0.43 across profiles).
> The TESS null is consistent with Arimatsu et al. (P = 0.13-0.38 across rate models), and the two archives together
> give P = 0.19 against Arimatsu et al. (2) The JWST number is model-dependent: 74% of the expected signal comes from
> radii below 0.25 km, an extrapolation; with no bodies below 0.25 km the limit is 1.2-1.3e8, and across latitude
> profiles it spans about 6 times. (3) The JWST zero rests on a judgement: the marginal first-run dip above passes
> every veto. (4) Most of the JWST signal is not from the pre-registered band (see below). (5) The 3.1-3.4e7
> includes a correction by the project's adversarial check for an alignment bug in the frozen vetting code (the
> search first filed 2.9e7); the correction is an estimate, not a rerun. (6) TESS: the pre-specified cascade left one
> unconfirmable single-cadence dip, and a post-hoc variant left three; they are not detections. A later
> re-examination found that one of the sector-43 events is the same kind of unexplained sub-2-s deficit as the
> sector-44 one (Section 4.2). The TESS efficiencies carry three known, unpropagated biases (Section 6).
>
> **Pre-registered.** For the new JWST 10-20 degree band the rules (data, frozen search, V1-V6, decision rule, rate
> model) were written in a working note between 12:18 and 12:30 UTC on 21 November 2026 (machine clock). They were
> not all fixed before those data were downloaded. The selection file for the band was written at 12:19 UTC, the
> search of the band (code frozen since the first run) was launched right after it, and at 12:20 UTC the agent saw
> three per-file progress lines (raw peak counts, all 0 at S >= 8). V6 was then changed twice (about 12:22-12:34
> UTC) and its thresholds were fixed at 12:44 UTC, all on calibration data. New-band vetting began at 13:01 UTC. So
> the rules were fixed before any new-band candidate was vetted, not before the data were downloaded; this rests on
> the agent's own log and on file times. The pre-registration is a section of a working note, not a hashed or
> published document. The pre-registered band carries only 18% of the expected signal (0.155 of 0.879 events for the
> HST normalisation under the primary profile). The other 82% comes from the first run: its vetoes V3 and V4 were
> added after that run's survivors had been seen, its last survivor was set aside by judgement, its small-radius
> efficiencies were not re-measured, and no independent check covered it. The TESS cascade ("variant A") was fixed
> before the full search, but it came from an earlier run that had already found its one survivor.

Drafted on 7 December 2026 by an AI agent of the project's publishing hub from the project's notes and result files
(written on 21 November 2026). No new analysis was run, except that the hub built the shipped tables and figure from
the project's result files, applied the check's V1 correction factor to every JWST limit (Section 4.1), and searched
the arXiv metadata again (Section 7). This record does not overlap the project's separate work on predicted
occultations by catalogued asteroids, which reports detections of predicted events; this record is a blind search for
unknown small KBOs and reports only limits.

## 1. Question

How many kilometre and sub-kilometre KBOs are there? They are too faint to see directly, but each one that crosses
the line of sight to a star dims it for a fraction of a second (with diffraction fringes for sub-km bodies). Two
public archives sample many star-hours near the ecliptic at fast cadence: JWST's Fine Guidance Sensor (FGS), which
records its guide star every 64 ms, and TESS, which has 20-s light curves for thousands of stars. Do they contain
such events, and what limits do they set on the surface density N(>r) of KBOs larger than radius r?

## 2. Data

- **JWST FGS guide-star photometry.** Fine-guide products (`gs-fg` calibrated files) from the MAST
  `Mast.Jwst.Filtered.GuideStar` service, read anonymously and processed one file at a time (nothing kept). The
  project's census lists 136,330 segments and 25,082 hours (July 2022 to November 2026), of which 21,627 h were
  public at the time. The onboard flux has a median noise of 0.49% per 64-ms frame (project measurement).
  - First run ("litmine", 21 November 2026): every released segment at ecliptic latitude |beta| < 10 degrees, 24,702
    searched files, 4,456 good hours (a 72-h pilot at |beta| < 5, then the full |beta| < 5 and 5-10 bands).
  - New band (stack round 2, same day): every public segment at 10 <= |beta| < 20 degrees. Of 15,986 selected
    segments, 15,735 were searched (245 had fewer than 500 good frames; 6 lacked the centroid packet): 3,147 good
    hours. A fresh MAST query found no segment released since the census (0 h added).
  - Proprietary segments were excluded by their public release date.
- **TESS 20-s light curves.** All 159,446 SPOC 20-s light-curve files of sectors 27-108 (MAST). The near-ecliptic
  sample is every file with |beta| < 15 degrees: 24,875 star-sectors in 72 sectors, 1.441e7 good star-hours. The
  control sample has |beta| > 40 degrees: 10,507 star-sectors in 65 sectors, 6.64e6 good star-hours, matched in
  magnitude (Tmag quantiles) but not in camera. Raw-pixel follow-up used the 20-s target pixel files (RAW_CNTS) and
  the 2-s spacecraft quaternions.
- **Published size distributions** (single values used as model normalisations): Schlichting et al. 2012 (HST FGS),
  Arimatsu et al. 2019, the W-FAST 95% upper limit (Nir et al. 2023), and a MIOSOTYS normalisation (N(r > 0.54 km) =
  1.0e7, Doressoundiram et al. 2025, as cited in the project's notes) with the slopes the project used (q = 4.0
  above 0.54 km and 1.1 for 0.25-0.54 km). The MIOSOTYS source was not re-checked for this record.

## 3. Methods

### 3.1 JWST FGS: search, frozen vetoes and pre-registration

- **Search (frozen code, identical in both runs).** The onboard guide-star count rate, frames with good centroid
  flags only, an 8-s running-median detrend, and a matched filter of 72 Fresnel-diffraction templates (radius R =
  0.25-3 km, impact parameters 0-1.2 times the larger of R and the Fresnel scale, three speeds, distance 43 au, shadow
  speed from each file's JWST state vector). The same search on the sign-flipped series gives the "null bumps", a
  background control. A clean peak has S >= 8 and no other peak of S/2 or more within 60 s. Four injections per file
  measure the efficiency.
- **Vetoes.** V1: the dip must appear with a consistent amplitude in the ground-processed 8x8 science-pixel sum, not
  only in the onboard flux. V2: a diffraction template must beat a top-hat and a step, with edge, centroid and
  point-spread-function shape cuts. V3: no larger opposite-sign event within 48 frames. V4: quiet neighbourhood (no
  other S >= 8 peak within 60 s, onboard-centroid scatter below twice the file median). V1-V4 are the first run's
  final rules, but they were not all fixed before that run looked at its data: V1 was chosen after the 72-h pilot's
  survivors had been seen (and then fixed for the full first run), and V3 and V4 were added after the full first
  run's survivors had been seen (the first run's note calls them "post hoc but physically motivated"). The new band
  added V5 (a guide star with another V1+V2-level event anywhere is vetoed) and V6 (an amplitude-1 opaque disc of
  some radius must explain the dip: explained-power fraction Q >= 0.80 and free amplitude 0.05-6.15).
- **Pre-registration.** Section 0 of the search's working note was written on 21 November 2026, 12:18-12:30 UTC
  (machine clock). Its heading says it was written before any 10-20 degree segment was downloaded, but the same note
  and the file times show that the new-band search was already running then: the band's selection file was written
  at 12:19 UTC and the search workers were launched right after it (the note allowed the frozen search to run while
  calibration ran, with its outputs not inspected beyond progress counts). Section 0 fixed the data, the frozen
  search, V1-V6, the decision rule (GO: at least one new-band data dip passing V1-V6; method-kill flag: 3 or more null
  survivors) and the rate model. The V6 thresholds were set by rule from 409 calibration injections (S >= 8, of 476)
  into already-searched |beta| < 10 files and written into the note at 12:44 UTC; new-band vetting started at 13:01
  UTC. The rules were therefore fixed before any new-band candidate was vetted, not before the data were downloaded.
  - Two deviations (about 12:22-12:28 and 12:28-12:34 UTC), both made before any new-band candidate was vetted, while
    looking at calibration injections into |beta| < 10 files and at V6 values for the first run's 78 real vetted
    events: the V6 template bank was rebuilt (radius interpolation; an odd-length template centring fix), and the V6
    cut uses the explained-power fraction Q instead of a chi-square difference, which proved unusable at slow shadow
    speeds. So V6 was not blind for the first run's bands, and neither was V5, which was motivated by a repeating
    guide star found in the first run.
  - At 12:20 UTC, while the new-band search ran, the agent saw one worker's last three progress lines (raw peak counts
    of 3 files, all 0 at S >= 8), then only line counts.
  - The note was edited after the result (sections 3-8), so its current hash does not certify the pre-registration.
    The frozen thresholds file and the calibration snapshot are listed with their sha256 in Section 9. Those sha256
    values were computed on 7 December 2026 and show the files' content, not when they were written. The only time
    evidence is file modification times, which are not tamper-evident: the thresholds file was last modified at 12:44
    UTC, and the results-folder copy of the calibration snapshot was written at 13:18 UTC, after vetting.
- **Rate model and limits.** Expected events per file = sum over radius of dN(R) x chord width x efficiency(R) x
  shadow speed x good time x latitude weight, with each file's own speed and time. The primary latitude profile G1
  puts half of the density in a 2.5-degree and half in a 12-degree Gaussian about the ecliptic; alternatives are flat
  (an upper bound off the ecliptic), cold only and hot only. Limits are 90% Poisson upper limits (2.303 for 0 events;
  3.89 when the marginal old-band survivor is counted), expressed as ecliptic-plane densities.
- **Small-radius efficiency.** After the result, the new band's efficiency below 0.25 km was measured directly (198
  usable of 200 random files, 396 injections per radius at R = 0.1-0.25 km, the frozen search and vetoes) instead of
  scaling the first run's values. At 0.25 km it reproduced the main run (0.417 vs 0.407). Below 0.2 km the scaled
  values had been 2-3 times too high. The measured values are used here; the first run's bands keep their own values
  (not re-measured).

### 3.2 TESS 20-s: cascade, control and rate model

- **Light-curve stage.** SAP flux with a quality mask, 31-cadence running median, single-cadence z in 4-h blocks;
  isolated dips with z < -8 go to raw-pixel follow-up (5,803 near-ecliptic, 1,469 control).
- **Cascade "variant A" (pre-specified).** Raw 20-s pixels (no onboard or SPOC cosmic-ray processing): a raw dip
  with z_raw < -8; no common-mode or background change; depth at most 2 s of the stellar flux; no same-cadence twin;
  the star has at most 2 raw dips; the deficit is shaped like the star's image (aperture PSF test); and a duration
  certificate (the onboard trimming of extreme 2-s reads must have removed part of the deficit, rho > 0
  at 3 sigma). Variant A is the cascade of an earlier exploratory run on 6 sectors (4.87e6 star-h), which had already
  found the S44 event; the full search re-ran it unchanged on 3 times the data.
- **Variant B (post hoc).** Injections showed the aperture PSF test is not robust at high signal-to-noise, so variant
  B replaces it by a 1,500-cadence pixel null test. It was applied identically to both samples.
- **Efficiency.** 597,000 light-curve injections and 3,300 raw-pixel injections with the onboard trimming simulated
  read by read.
- **Rate model.** KBOs at 40 au, transverse speed from each star's sector date (median 22.1 km/s), blackbody stellar
  radius, Fresnel scale 1.55 km, the same latitude profile G1, 24,531 stars and 1.254e7 live star-hours. Monosize
  90% limits use the Poisson upper limit for the observed count: 3.89 for variant A (1 event) and 6.681 for variant B
  (3 events).

### 3.3 TESS: how much could better cleaning help?

A separate pre-registered test fitted the 2-s pointing jitter of bright 20-s stars and asked whether removing it
would make occultations easier to detect (GO at a 2-times gain, KILL below 1.5 times). Its pre-registration is a
section of a working note (no hash). The note records a shorter window than planned (2.0 instead of 2.5 days per
star) and three deviations, stated as made before the go/kill numbers were seen: pixel-level GLS statistics were
replaced by combinations of scalar channels; a template-free aperture test was added, on which the saturated-star
decision rests, because the saturated-star injections turned out to depend on an unphysical template; and a
photon-noise bound was added. Its check computed a population ceiling: the event-count gain if every star were
brought exactly to its photon limit.

## 4. Results

### 4.1 JWST FGS

**New band, |beta| 10-20 degrees (3,147 h, 15,735 files).** 0 data dips and 0 null bumps pass V1-V6
(`files/jwst_fgs_vetting_stages.csv`):

| stage (cumulative) | data dips | null bumps | injections |
|---|---|---|---|
| clean S >= 8, vetted | 1,709 | 1,386 | 400 |
| + V2 top-hat and morphology | 120 | 163 | 318 |
| + V1 onboard vs science pixels | 10 | 9 | 315 |
| + V3 dip dominance | 4 | 3 | 315 |
| + V4 quiet neighbourhood | 0 | 0 | 262 |
| + V5 same-star repetition | 0 | 0 | 262 |
| + V6 diffraction-consistent amplitude | 0 | 0 | 257 |

By the pre-registered rule this is no GO; the method-kill flag (3 or more null survivors) is not raised. Of 8
near-misses, 5 sit on an abrupt 0.03-0.06 arcsec step of the onboard centroid; the check showed these are onboard
subwindow relocations that the flight software flags in the centroid packet.

**Older bands, |beta| < 10 degrees (4,456 h).** The first run's V1-V4 tally was 2 data and 1 null survivor, judged
non-credible. Re-vetted with V5 and V6, 1 data dip still passes: a marginal event (S = 8.4, Q = 0.986) in file
jw01201102001 segment 003, which the first run judged "SCI too noisy to confirm". The primary count sets it to 0; the
"conservative" limit counts it. It was never checked independently. These older bands carry 82% of the G1
expectation (0.724 of 0.879 events for the HST normalisation; `files/jwst_fgs_expected_events.csv`).

**Exposure and efficiency** (`files/jwst_fgs_bands.csv`). Total 7,604 good hours (7,603.8) in 40,437 files. The
combined efficiency at 0.25 km is 0.49-0.52 in the old bands and 0.41 in the new band, where shadows are faster
(exposure-weighted 11.1 km/s against 7.4-8.9 km/s).

**Limits** (90% CL, ecliptic-plane density, deg^-2; `files/jwst_fgs_limits.csv`). "As filed" is the search's
number; "corrected" multiplies it by 1.075-1.171, the check's estimate of the V1 alignment bug (Section 5.1): 1/0.93
for exposure weighting and 0.991/0.846 for per-injection weighting.

| latitude profile | N(>0.25 km), q = 3.8 to 0.1 km | counting the marginal survivor | no bodies below 0.25 km | monosize at 0.25 km |
|---|---|---|---|---|
| **G1 (primary), corrected** | **3.10-3.38e7** | 5.24-5.70e7 | 1.18-1.29e8 | 1.43-1.55e8 |
| G1, as filed | 2.88e7 | 4.87e7 | 1.10e8 | 1.33e8 |
| flat (optimistic), corrected | 1.36-1.48e7 | 2.30-2.50e7 | 4.75-5.17e7 | 5.92-6.45e7 |
| cold only, corrected | 8.16-8.89e7 | 1.38-1.50e8 | 3.42-3.73e8 | 3.91-4.26e8 |
| hot only, corrected | 1.91-2.08e7 | 3.23-3.52e7 | 7.14-7.78e7 | 8.72-9.50e7 |

- 74% of the G1 expectation (0.738) comes from radii 0.1-0.25 km, below the radii where any survey has measured
  KBOs. There the efficiency is 0-0.29 in the new band (measured) and 0.02-0.42 in the old bands (scaled from the
  first run's pilot).
- The first run alone, with a flat profile, gave 1.9e7; this run reproduces that and replaces it.

**Comparison with published normalisations** (`files/jwst_fgs_expected_events.csv`, profile G1).

- The HST normalisation (Schlichting et al. 2012) predicts 0.88 events as filed (0.75-0.82 after the V1 correction;
  hub arithmetic); P(0 events) = 0.42 as filed. The HST measurement is 1.1e7 at 0.25 km; our corrected limit is 2.8-3.1
  times higher.
- Two-experiment tests against the measurements themselves (split of the total count between the two experiments):
  P = 0.48 against HST (2 events) and P = 0.22 against Arimatsu et al. (1 event; 0.19 together with TESS). Across the
  other latitude profiles P is 0.25-0.73 (HST) and 0.11-0.43 (Arimatsu).
- Extending the Arimatsu et al. density (measured at 1.2 km) or the W-FAST upper limit (at 1 km) down to 0.1-0.25 km
  with q = 3.8-3.93 would predict 3.9 and 5.0 events (P(0) = 0.021 and 0.0066, as filed). Those numbers test the
  extrapolations, not the measurements, and are not a claim against either. Even the comparison with the
  extrapolations holds only under G1 with the marginal survivor set aside: counting it, the corrected limit
  (5.24-5.70e7) is above the Arimatsu et al. line extended to 0.25 km (4.85e7 = 6e5 x (0.25/1.2)^-2.8) and just
  below the W-FAST one (5.81e7 = 1e6 x 0.25^-2.93); under the cold-only profile (8.16-8.89e7) it is above both
  (hub arithmetic).

### 4.2 TESS 20-s

**Cascade** (`files/tess20s_veto_cascade.csv`). Of 5,803 isolated near-ecliptic light-curve dips, 1,826 were positive
raw spikes (SPOC cosmic-ray over-corrections) and 2,633 were raw dips; 37 survived the star-level cut, 3 were
PSF-shaped, and 1 passed the duration certificate. In the control, 23 survived the star-level cut and none was
PSF-shaped.

- **Variant A: 1 survivor**, a 2.1-2.3% deficit (2.1-2.2% in the check, 2.3% in the later re-examination) in one
  20-s cadence of TIC 27222822 in sector 44. The check found it real and star-confined, and no instrumental channel
  it tested explains it. Under a noise model that includes the
  measured pointing jitter, it fits a deficit inside one 2-s read, and its distance is unconstrained: a KBO, an
  uncatalogued main-belt asteroid or an unlit particle near the camera all fit. It cannot be confirmed with any
  other data. It is an unconfirmable single-cadence curiosity, not a detection.
- **Variant B: 3 survivors** (sector 44 plus two in sector 43, all on CCD 1 of their cameras, 17 September to 28
  October 2021, from the events' BTJD times), control 0. If the three were background at the same rate per live
  star-hour, the control (5.88e6 live h against 12.70e6) would expect 1.39 and saw 0 (Poisson P = 0.25): **no
  significant excess**. All three falling in two adjacent sectors has P of about 0.001-0.01 under the KBO model, which
  points to an episode or chance rather than a population.
  - One sector-43 event (TIC 5550874, z_raw -40.9; 3.25% deep, cleaned z 37.7 in the re-examination) was first
    judged not KBO-like, because its deficit seemed spread over at least three 2-s reads. A later re-examination with
    jitter-aware read models (during the jitter test of Section 3.3) reversed this: it fits one 2-s read or an uneven
    (80:20 or more) two-read split, and it is the same kind of star-confined, PSF-proportional deficit as the
    sector-44 event (TIC 27222822; 2.1-2.3% deep, cleaned z 18.4 in the re-examination). The project
    treats this pair as an open anomaly that, because of the clustering, more likely points to an instrumental or
    near-field episode than to KBOs. Neither event can be confirmed, and this re-examination was not independently
    checked.

**Monosize limits** (90% CL, ecliptic-plane density, deg^-2), at the search's radii. The as-filed column is in
`files/tess20s_monosize_limits.csv`. The check-model columns are the values the check's note gives at the search's
radii (interpolated in the check's independent rate model); the shipped table holds the same model on its own radius
grid (for example 6.35e4 at 4.2 km, saturation-corrected).

| radius | variant A, as filed | variant A, check's independent model | variant A, saturation-corrected (check model) | variant B, saturation-corrected (check model) |
|---|---|---|---|---|
| 1.965 km | 4.1e5 | 4.95e5 | 7.0e5 | 8.4e5 |
| 4.168 km | 5.07e4 | 5.19e4 | 6.45e4 | 8.9e4 |
| 8.8 km (search: 8.841 km) | 1.75e4 | 1.78e4 | 2.04e4 | 3.2e4 |

- The quoted range for variant A, **N(r > 4.2 km) < 5.1-6.5e4 and N(r > 8.8 km) < 1.8-2.0e4**, runs from the as-filed
  value to the check's saturation-corrected value.
- At 2 km the as-filed 4.1e5 was too tight; the check gives about 5-7e5.
- These monosize limits lie above all three model lines at every radius (Figure 1). Near 1 km the TESS limit (7.1e6
  at 1.02 km, as filed) is far weaker than the W-FAST ground-based limit (1e6).
- We quote no TESS power-law limits: they rest on the assumed slope and on the saturated-star correction.

### 4.3 TESS: the jitter-cleaning ceiling

The pointing-jitter model cleaned single pixels well (core-pixel 20-s scatter cut 9.3 times on the S44 star) but
did not help detection, because the aperture sum already cancels most of the jitter. The pre-registered test was a
KILL. The realised gain in expected events was 1.05-1.07 times. Its check found (`files/tess20s_jitter_ceiling.csv`):

- For the median unsaturated star (T 6.9-9.5, the check's sample) the detection statistic is 1.15-1.23 times above
  the photon, background and read-noise limit.
- Even perfect cleaning would raise the expected event count by at most 1.29-1.47 times for T 6.25-9.5 stars and
  1.31-1.49 times for all unsaturated stars, which carry 75% of the expected events. Including saturated stars at
  their linear-model share it is 1.37-1.62 times.
- Exception: 2.4% of T 6.25-9.5 star-sectors (3.9% of a 180-star sample) are jitter-dominated and could gain more
  than 2 times (2-9 times in pixel-level tests), mostly where the aperture clips the image or sits beside a brighter
  neighbour. They carry under 1% of the expected events. (Counting all unsaturated stars, including faint T > 9.5
  stars, about half have a ceiling gain above 2, but together they carry 0.5% of the expected events.)

So better processing of the existing TESS 20-s data cannot turn these limits into a constraint.

## 5. Controls and checks

The new-band JWST result, the TESS limit, the sector-44 event and the jitter ceiling each went through an
independent adversarial check by a separate AI agent with its own code. The first JWST run (|beta| < 10 degrees, 82%
of the expected signal), its marginal survivor and its small-radius efficiencies were not independently checked, nor
was the re-examination of the sector-43 event (Section 4.2). Each check narrowed the claim; none refuted the null
result.

### 5.1 JWST check

- **Recount** from the raw outputs with its own implementation of the cuts: identical stage table. All 15,986
  selected files have a result row; every clean S >= 8 peak was vetted.
- **Re-vet** of all 283 V2-passing events with V1 at each file's true alignment: 0 changes.
- **Independent detector** (shares no code) on 800 random new-band files: no missed candidate.
- **Fresh MAST queries:** the census matches MAST in three random 20-day windows; all 36 new-band segments released
  since MJD 61355 are in the selection.
- **What carries the zero.** V1 removes 110 data dips that have no counterpart in the science pixels; without V1, 12
  quiet onboard-only data dips (and 25 null bumps) would pass every other veto. V4 removes the 4 dips that pass
  V1-V3. 3 of the 4 coincide within 2 frames with flagged onboard subwindow relocations, and the 4th sits in a
  centroid-oscillation episode. V6 rejects those 4 only through its amplitude floor, which would also reject 5-19% of
  real 0.125-0.2 km events, so V6 is weak evidence there.
- **Bug in the frozen V1 efficiency (correction applied in this record).** The vetting code never tries the true
  alignment lag within about 400 frames of each file's start or end, because the science cube is 14 frames shorter
  than the centroid packet. The frozen injections could not see this. A faithful injection control gives P(V1 | V2) =
  0.846 (345/408), against 0.991 (315/318) for the frozen injections; 0.121 in the edge zones and 0.985 inside. The
  count is unaffected (all real events were re-vetted at the true lag), but the efficiency is overstated: limits are
  7.5% (exposure-weighted: about 6.8% of good time lies in the edge zones, so P(V1) is about 0.93) to 17% (per
  injection) weaker. The old bands use the same code and need the same correction, which this record applies to all
  bands alike.
- **Not checked:** the check covered only the new band, which carries 18% of the G1 expectation. The first run's
  bands (82%), their marginal survivor and their small-radius efficiencies were not checked independently; if those
  efficiencies are as overstated as the new band's were, the G1 limit moves toward the no-extrapolation value
  (1.2-1.3e8 corrected).

### 5.2 TESS checks

- **Limit check** (own rate model, written from scratch): verified the cascade counts, star-hours and the 1.39
  control expectation. The original expected counts reproduce to 12%. Real occultations of saturated stars (T < 6)
  are almost undetectable by the cascade (with a charge-conserving bleed model, neither cascade detects occultations
  of T < 5.5 stars); saturated stars carried 26% (A) and 36% (B) of the original expectation. This weakened the
  2-km limit by about 1.7 times (the limits at 4.2 km and above roughly hold) and **withdrew the search's claim**
  that the Arimatsu et al. density was excluded at 99.8%: two-rate tests against the measurement give P = 0.13-0.38
  across rate models (0.09 even for an ideal detector).
- **Event check** (S44): confirmed a real, PSF-proportional deficit confined to the star; reversed the search's
  "two adjacent 2-s reads" reading (the duration certificate had been calibrated with a shot-noise-only read model,
  while the measured read-to-read scatter of bright pixels is 5-10 times larger because of pointing jitter); found
  that a near-field particle is not excluded; and found that "first space-based KBO occultation" was false (HST FGS,
  Schlichting et al. 2009, 2012).
- **Jitter-ceiling check:** confirmed the KILL with independent code over full sectors, found the 2-4% exception and
  computed the ceiling in Section 4.3. It tested the photon-limit claim only, not the jitter test's re-examination of
  the sector-43 event.

## 6. Limitations

- **Not yet constraining.** Neither archive constrains any published size distribution. The JWST limit is about 3
  times above HST's 1.1e7 and consistent with both HST and Arimatsu et al.; the TESS limits lie above all model lines
  and are weaker than ground-based surveys such as W-FAST at km scales. Reaching HST's 1.1e7 under G1 needs about 2.6
  times the current latitude-weighted JWST exposure (the search's estimate; 2.8-3.1 times after the V1 correction,
  hub arithmetic), more than the public archive holds at low latitude today.
- **JWST model dependence.** The headline is mostly extrapolation (74% from 0.1-0.25 km). The limit spans about 6
  times across latitude profiles (flat 1.36-1.48e7 to cold-only 8.16-8.89e7, corrected). The V1 correction is an
  estimate from injections, not a rerun.
- **JWST background control.** The sign-flipped null cannot reproduce dip-only instrumental dropouts. An off-ecliptic
  control run (|beta| >= 60 degrees) was planned but not run.
- **JWST marginal survivor.** One old-band dip passes V1-V6 and was set aside by judgement; counting it, the G1 limit
  is 5.2-5.7e7 (corrected).
- **TESS duration-certificate bias.** The certificate's efficiency was calibrated with a shot-noise-only read model,
  which the checks showed is wrong for bright stars (T below about 9). No limit file corrects this; the direction is
  toward weaker limits, mostly at small radii and modest signal-to-noise.
- **TESS saturation correction.** Its direction is robust, but the bleed model behind its size failed a photon-noise
  consistency test in the later jitter test (Section 3.3), so the upper ends of the ranges (6.5e4, 2.0e4) are
  uncertain.
- **TESS light-curve stage.** The limit check found that 3.0% of raw dips are weakened by more than 30% before the
  light-curve search (z_LC/z_raw < 0.7), most of them on saturated stars but including one unsaturated PSF-shaped dip
  (z_raw -28.8, z_LC -8.1). Light-curve-level injections cannot see this loss. The possible few-percent efficiency
  loss was not propagated.
- **JWST pre-registration scope.** Only the new band (18% of the G1 expectation) was searched under rules written
  before its candidates were vetted. In the first run's bands (82%), vetoes V3 and V4 were set after that run's
  survivors had been seen (Section 3.1).
- **TESS control.** The control is not matched in camera, and raw single-cadence dips depend on camera (pointing
  jitter), so "control 0" is weaker than it looks.
- **Distances and geometry.** Single assumed distances (43 au for JWST, 40 au for TESS), circular orbits and one
  latitude-profile family.

## 7. What is new and what is not

- **Not new:** space-based and guide-star occultation searches. HST FGS data gave two sub-km KBO events (Schlichting
  et al. 2009, 2012); Pan-STARRS guide-star video data were searched for sub-km TNOs (Wang et al. 2010); CoRoT light
  curves were searched too (Liu et al. 2015, as cited in the project's check notes). Using JWST guide stars for
  serendipitous occultations was proposed by Santos-Sanz et al. (2016). This record is **not** the first space-based
  KBO occultation search.
- **New, to the extent searched:** we found no earlier executed search of JWST FGS guide-star data for KBO
  occultations and no earlier TESS KBO occultation search. Sources: the project agents' OpenAlex and web searches
  (21 November 2026), the hub's query of the arXiv metadata abstracts (papers created up to 3 December 2026) on 7
  December 2026 for JWST with occultation and guide/FGS/Kuiper/serendipitous/TNO terms, TESS with occultation and
  Kuiper/TNO terms, and guide-star occultation papers. NASA ADS and full texts were not searched.
- **Exposure.** 1.44e7 TESS star-hours exceeds TAOS (about 1.16e6) and W-FAST (about 1e6 usable) in star-hours, but
  star-hours at 20-s cadence are not the sensitivity metric, and the limits are weaker.
- **Earlier public mentions by the project.** The project's public live-updates page reported the TESS search (21
  November 2026, 09:17 UTC), the first JWST run (11:17 UTC; 1.9e7 under a flat profile) and the combined JWST run
  (13:47 UTC; "fewer than 3x10^7"), and its day-1 report gives the corrected values used here. The 09:17 update said
  the TESS search ruled out the Arimatsu et al. density extended to smaller sizes, and called a sector-43 dip "lasting
  at least 6 s". The first statement was withdrawn and is listed in the day-1 report's corrections, as is the 13:47
  update's "undocumented" centroid step (an onboard subwindow relocation that the data flag). The second was reversed
  by the later re-examination (Section 4.2); the day-1 report lists the sector-43 and sector-44 dips as open
  anomalies, not claims. None of these is a citable record.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/jwst_fgs_bands.csv` | JWST: per latitude band, files searched, good hours, exposure-weighted shadow speed, median abs(beta), combined efficiency by radius, data dips passing all of V1-V6, and the primary count after judgement (the one abs(beta) < 5 dip that passes is set to 0 by judgement; Section 4.1). | `b93d6bd4364343f581bbb2860c1b893ab856937e39b760547b63ea1778cd2cb9` |
| `files/jwst_fgs_vetting_stages.csv` | JWST new band (abs(beta) 10-20 degrees): cumulative veto stages for data dips, sign-flipped null bumps and injections. | `fdbecde946a3b352dda4c2dba800912cb927278c73380fa930d706960471737b` |
| `files/jwst_fgs_limits.csv` | JWST: 90% limits per latitude profile (power law, conservative count, no extrapolation, monosize), as filed and with the check's V1 correction (low and high), and the share of the expectation from R < 0.25 km. | `81a2bbf3600e43a39455ac72b04707318374a248d0c095addc48a1ba3e0803a2` |
| `files/jwst_fgs_expected_events.csv` | JWST: expected events per band for each model normalisation and latitude profile, Poisson P(0), V1-corrected totals (as-filed total divided by 1.1715 and by 1.0753), two-experiment P against the HST and Arimatsu measurements. | `b29de1c21d88ea8123bfb5c23910fc38f951a5d7482068b30980079a93644d59` |
| `files/tess20s_veto_cascade.csv` | TESS: the pre-specified variant-A cascade counts for the near-ecliptic and control samples (star-sectors, then star-hours in units of 1e6; the project's row label "stars" is written as "star-sectors"). | `0c9cff1d033e44b2269a05a5e33db24085c1fe9a510f45ba4a8a6a47c610ced2` |
| `files/tess20s_monosize_limits.csv` | TESS: monosize 90% limits by radius for variants A and B, from the search's model (as filed) and the check's independent model with and without the saturated-star correction. | `9e391792b99729bda66ac16d8f000ded51dadbb88161bea33e9830f5cc2ccfc4` |
| `files/tess20s_jitter_ceiling.csv` | TESS: population ceiling of the event-count gain from perfect jitter cleaning, by star group, and the realised gain. | `200ca6d50167a39c8263579269b267cda3c1edbc1adc614d763303fd3bc34204` |
| `files/provenance_inputs.csv` | The project result files used for this record (the build script reads part of them), plus the notes, frozen-rule files, code and file lists cited here, with bytes, sha256 and role (paths relative to the project folder). | `d71c555e930aae0f79beb45e1cde4539bf2ee20bb4c2e762bfe466a52c5d357e` |
| `files/fig1_kbo_limits.png` | Figure 1: JWST FGS and TESS 20-s 90% limits (V1-corrected JWST ranges as primary, as-filed values as thin lines) against published normalisations. | `0f7f9e97df15af57477d75f189c752d30d85a17a84bba0fe89dcfda808bddf18` |
| `files/code/build_record_files.py` | The script that wrote all files above from the project's result files (python3 with numpy and matplotlib). | `04b0e4d4a3d982ef36113fe37aa509aa40f6a40401e043d7618bc502a4c6fd8d` |
| `LICENSE` | The SCI baseline licence. | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

The build script takes its values only from project result files; it reads the cited notes, code and file lists
only to hash them, except the first run's two JWST selection lists, which it also reads to assign the old-band dip
that passes V1-V6 to its latitude band. All are listed with their sha256 in `files/provenance_inputs.csv` (paths
relative to the project folder; the files themselves are not public). It writes no JWST or TESS pixel or light-curve
value, sky position or time stamp. It contains no local path; the project folder is a command-line argument. Nothing
was redacted from it. The V1 correction factors are computed in it from the check's injection counts (and its
exposure-weighted estimate 0.93, typed from the check's note).

## 9. Data sources and provenance

- **JWST FGS fine-guide products** (MAST, `Mast.Jwst.Filtered.GuideStar`; NASA/ESA/CSA). Streamed and discarded by
  the project on 21 November 2026; no file or file hash was kept. To re-fetch: query that MAST service for `gs-fg`
  calibrated products and select by public release date and ecliptic latitude. The project's census and selection
  lists (not shipped) have these sha256:
  census `5c52196e5ae3ace55ac67154f6ca417a7cc902cb8359248eb81a9e0ac2f39938`;
  |beta| < 5 selection `1029aa6b143f08283f93a710170218057ec41bf8fe2b91c1eb80d7a958a2af0e`;
  5-10 selection `508c1e731c6ac9becaef63d18defb5d9a2a91e9856a1f3967cda90de48d6ddd1`;
  10-20 selection `8b5d426278f0a998debce31def5db8f0eb3796471960de238c7a65703db99c32`.
- **JWST frozen rule files** (not shipped; sha256 as they are in the project now):
  V6 thresholds `43b9ffe363aca0305707a902974872bb5769e664a25e1ad3237c57944351c6c8`;
  calibration snapshot behind them `70f44e97909e7cec2ddb9783daba11c116b4964689f53778af0c8d385378b128`;
  the working note with the pre-registration (edited after the result)
  `b3f4cedc68bfbff202af5f14f9e55fa8880daec7257ea070f516c763f0816f88`.
  These hashes were computed on 7 December 2026; they fix the content, not the time of writing. File times (machine
  clock, 21 November 2026): thresholds file 12:44 UTC; the results-folder copy of the calibration snapshot 13:18 UTC,
  after new-band vetting (13:01-13:09 UTC). Neither hash is a timestamp.
  The search code imports the first run's modules and contains local paths, so it is not shipped; the sha256 of its
  main scripts are in `files/provenance_inputs.csv`.
- **TESS SPOC 20-s light curves and target pixel files** (MAST; AWS Open Data copy,
  https://registry.opendata.aws/tess/). File lists (not shipped):
  near-ecliptic `4c6430563b7a4bf97c600a5b700d623db397d0cc3bbc0ee23990d0a23a7271b3`;
  control `eae3d6e7aa0a9169d13169926d1bd0bce307d4bee231841ee212cd56c1485585`.
- **Single values quoted in prose:** the published normalisations of Section 2, the identifiers of two TESS stars
  (TIC 27222822, TIC 5550874) and of the JWST file of the marginal survivor, and a few event depths and z values
  computed by the project.
- No Gaia, VizieR-sourced or other restricted value is used in the shipped files.

## 10. Use of AI

AI agents (Claude Code) did all of the work: the census and first JWST run, the pre-registration and second JWST run,
the TESS search, the jitter test, the analysis, and the writing of this record. Each adversarial check (one for the
new-band JWST run, two for the TESS search, one for the jitter test) was done by a separate AI agent with its own
code. The first JWST run and the jitter test's re-examination of the sector-43 event had no independent check. The
project files record no person reviewing the analysis or this record before publication. The publishing hub signs
and publishes this record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **TESS and MAST**: "This paper includes data collected with the TESS mission, obtained from the MAST data archive
  at the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by
  the NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc.,
  under NASA contract NAS5–26555." Most MAST data are in the public domain and licensed under CC0 by NASA policy
  (https://archive.stsci.edu/publishing/data-use). TESS mission: Ricker et al. (2015). SPOC: Jenkins et al. (2016).
- **TESS-SPOC data on AWS**: https://registry.opendata.aws/tess/.
- **JWST** (NASA/ESA/CSA): guide-star fine-guide products obtained from MAST at STScI. No earlier record of the project
  gives an acknowledgement text for JWST; the provider's terms page is https://archive.stsci.edu/publishing/data-use.
  JWST mission: Gardner et al. (2023). No JWST data values are shipped.
- **arXiv metadata**: "A Creative Commons CC0 1.0 Universal Public Domain Dedication will apply to all metadata."
  (https://info.arxiv.org/help/license/index.html).
- **OpenAlex** (used by the project agents for prior-art searches): https://openalex.org.

## References

- Arimatsu et al. 2019, Nature Astronomy 3, 301 (doi:10.1038/s41550-018-0685-8).
- Cassese et al. 2026, AJ 171, 136 (doi:10.3847/1538-3881/ae346a).
- Doressoundiram et al. 2025, MNRAS 543, 2706 (MIOSOTYS; as cited in the project's notes, not re-checked).
- Gardner et al. 2023, PASP (doi:10.1088/1538-3873/acd1b5; JWST mission).
- Huber et al. 2022, AJ 163, 79 (doi:10.3847/1538-3881/ac3000).
- Jenkins et al. 2016, Proc. SPIE (doi:10.1117/12.2233418; TESS SPOC).
- Liu et al. 2015, MNRAS 446, 932 (CoRoT occultation search; as cited in the project's check notes, not re-checked).
- Nir et al. 2023, W-FAST KBO occultation search (arXiv:2303.12020).
- Ricker et al. 2015, JATIS (doi:10.1117/1.JATIS.1.1.014003; TESS).
- Santos-Sanz et al. 2016, PASP 128, 018011 (doi:10.1088/1538-3873/128/959/018011).
- Schlichting et al. 2009, Nature (doi:10.1038/nature08608).
- Schlichting et al. 2012, ApJ 761, 150 (doi:10.1088/0004-637X/761/2/150).
- Sicardy et al. 2024, A&ARv 32, 6 (doi:10.1007/s00159-024-00156-x).
- Wang et al. 2010, AJ (doi:10.1088/0004-6256/139/5/2003; Pan-STARRS guide-star video mode).
- Zhang, Q. et al. 2023, AJ 166, 242 (doi:10.3847/1538-3881/ad03e3; CHIMERA).
- Zhang, Z.-W. et al. 2013, AJ (doi:10.1088/0004-6256/146/1/14; TAOS).
