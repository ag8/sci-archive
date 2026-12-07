# No compiled public FRB or magnetar burst fell in an open SPHEREx exposure, Apr 2025 to Oct 2026 (0 seen, 0.11 expected); SPHEREx saw no source at FRB 20240114A 37 s after a 156-burst FAST session

> **What this is.** A search of public SPHEREx survey images at the times and positions of fast radio bursts (FRBs)
> and magnetar bursts, from 24 April 2025 to 24 October 2026. It is a **null result with upper limits**. Nothing was
> detected. The claim covers the bursts compiled here; the compilation is known to be incomplete (Section 5.2, C5).
>
> **Main result.** We compiled 139 bursts with a public time and position. None of them fell inside its error region
> in an open SPHEREx exposure, or within ±300 s of one. The only exception is a sliver of one 24° Fermi GBM error
> region (bn260310349): probability 1.1e-4 to 1.7e-4 for the exposure open at the trigger, and up to 3.6e-4 for any
> exposure within ±300 s. The event list assigns this burst to CXOU J164710.2−455216, whose position was in no
> exposure. A geometric model expects 0.120 bursts in an open exposure and 0.350 within ±300 s (0.110 and 0.316 when
> the GBM rows, which repeat the magnetar bursts, are dropped). So seeing none is expected: the Poisson probability of
> none is 0.70 for the ±300 s number.
>
> **Closest case.** SPHEREx began an exposure of the repeating FRB 20240114A 37 s after a FAST radio session ended.
> FAST had recorded 156 bursts in that 20-minute session. The last bright (S/N ≥ 20) burst in the FAST catalogue came
> 63 s before the exposure opened (53 of the session's bursts are in that catalogue; fainter ones may have come up to
> the session end). SPHEREx saw no near-infrared source. The 3σ limits over the four exposures are < 72–79 µJy at
> 0.83–0.89 µm and < 52–99 µJy at 2.7–3.0 µm. Each range spans two photometry methods. These are averages over 37–540 s
> after the session; the first exposure alone gives < 146–165 µJy at 0.83 µm and < 102–136 µJy at 2.74 µm.
>
> **Main caveats.** The public burst sample is small: no CHIME/FRB burst after August 2025 was public on TNS on
> 27 November 2026. CHIME/FRB's real-time alerts are broadcast publicly (Abbott et al. 2024; now a GCN Kafka topic that
> needs a free GCN account), but this work did not subscribe, and no archive of past alerts was found. If they can be retrieved, we estimate they
> hold about 1.2 coincidences (bootstrap 95% range 0.5–2.2). The quoted 3σ limits are measurement limits; the frozen
> detection rule itself was much less sensitive (Section 5.2, C4).
>
> **What was fixed in advance.** Nothing was pre-registered publicly. The photometric detection rule was computed by
> script from control positions and from time-shifted copies of the targets. It was written to a file at 03:59:15 UTC
> on 27 November 2026, before the targets' statistics in the test window were computed (03:59:40). PSF fluxes of all
> measurable targets, including their test-window epochs, already existed then, and the onboard flags at
> FRB 20240114A had been viewed. Whether anyone looked at target fluxes before the rule cannot be verified
> (Section 3.3). The coverage count has no free threshold.
>
> **Check.** A separate AI agent run re-did the work with different code and methods. It confirmed the null and the
> timing of the closest case. It corrected three statements; this record uses the corrected versions (Section 5.2).

Written on 7 December 2026 (UTC) from the project's analysis of 27 November 2026. AI agents (Claude Code) did the
work (Section 10). Nothing was sent to GCN, ATel, TNS or any observatory.

Terms used here. *Exposure*: one SPHEREx exposure of about 115 s (the onboard up-the-ramp fit uses 113.58 s of it).
Detectors D1–D3 image three adjacent fields, and D4–D6 image the same three fields at longer wavelengths. D1–D3 cover
0.75–2.4 µm (SWIR) and D4–D6 cover 2.4–5 µm (MWIR). *Open*: between the start and end times of an exposure. *f_open*:
the fraction of the 542-day span in which a position was inside an open SWIR exposure. *f_300*: the fraction of the
span in which an exposure of the position overlaps the interval t ± 300 s. *z*: excess flux over the reference level
divided by its uncertainty. *Z1*: the highest z of an event in its test window. *Z2*: the second-highest. *Zp*: the
highest value, over exposures, of the smaller of the SWIR and MWIR z of the same exposure.

## 1. Question

SPHEREx maps the whole sky in near-infrared light from 0.75 to 5 µm. A typical position has 140–320
detector-exposures in the 542-day span; positions in the deep field near the north ecliptic pole have far more
(FRB 20200913C: 15,125). Did any of these routine exposures happen to cover a known FRB or magnetar burst while it
happened, or shortly after? If so, what do the images say about near-infrared (NIR) emission?

## 2. Data

- **SPHEREx.** Public IRSA level-2 (L2) images, read by byte range from IRSA's public AWS copy without credentials.
  5,366 L2 files were read with 0 errors. The exposure index came from IRSA's SPHEREx table and spans MJD
  60789.751–61332.004 (2025-04-24 to 2026-10-24), with 840,432 SWIR detector-exposures. No newer SPHEREx week was
  public at the time (the project's census of 26 November found none; IRSA was not re-queried on 27 November).
- **Bursts (139 rows, 94 distinct sources; 138 in the index span).**
  - 73 public FRB reports on the Transient Name Server (TNS) from a search of discovery dates 2025-04-20 to
    2026-11-28 (reports dated 2025-04-21 to 2026-10-29): 63 CHIME/FRB, 5 DSA-110, 2 CRAFT, 1 MeerTRAP, 1 Icarus,
    1 GREENBURST. The 3 CHIME reports of 21–22 April 2025 precede the SPHEREx index, so 70 are in the list
    (60 CHIME/FRB).
  - 5 rows from the project's FRB catalogue built earlier: two Nançay bursts of FRB 20121102A on 2025-08-13 (Snelders
    et al. 2025) and three CHIME bursts of FRB 20251229A (GCN 43334/43431).
  - 15 rows typed in from Astronomer's Telegrams (ATels 17310, 17557, 17580, 17588, 17591, 17671, 18039).
  - 27 magnetar bursts from the project's high-energy event list (GCN Circulars to #46320 and the Fermi GBM trigger
    catalogue). 20 of them are GBM-localised triggers that the event list assigns to the nearest known magnetar (an
    ambiguous attribution); the 22 GBM error-region rows cover these bursts without that assumption.
  - 22 Fermi GBM triggers classed as SGR since 2025-04-24, each as an error region (from the HEASARC table
    `fermigtrig`).
  - 73 + 5 + 15 + 27 + 22 = 142 rows; without the 3 April CHIME reports, 139.
  - The GCN circular archive was re-downloaded on 27 November 2026 (to #46371).
- **Radio sessions with exact start and end times.** 111 FAST sessions on FRB 20240114A from the session log of
  Zhou et al. (2026; arXiv:2507.14708), and 11 sessions from ATels 17274, 17310, 17557, 17633, 17642 and 17921.
- **For the check.** The FAST polarization catalogue of FRB 20240114A (Wang et al. 2026, ApJS 284, 77), with 6,131
  topocentric 1.5-GHz arrival times of bursts with S/N ≥ 20; the McGill magnetar catalogue (Olausen & Kaspi 2014);
  and JPL Horizons ephemerides of the near-Earth asteroid (162882).
- **Neighbour stars for the PSF fits.** CatWISE2020, 2MASS and Gaia DR3 positions and fluxes near each target.

Section 9 lists every source with its terms and what this record ships from it.

## 3. Methods

### 3.1 Burst times and positions

- CHIME/FRB times on TNS are topocentric UTC at 400 MHz. We verified this on FRB 20250206A: TNS gives 21:26:27.957 and
  GCN Circular 39216 gives "21:26:27.956253 UTC (topocentric at 400 MHz)". We moved each time to infinite frequency
  with the dispersion delay and from the CHIME site to the geocentre.
- For other TNS reporters the reference frequency is not given. We used the midpoint of the possible range of
  infinite-frequency times, with half the range as the uncertainty. With ±300 s windows this matters only within about
  1 s of an exposure edge, and no burst was that close.
- One exception: TNS gives FRB 20261014A (Icarus) at 00:00:00.000, probably a date only, so its ±300 s test is not
  meaningful. Its share of the expected number (its f_open) is 4.5e-4, so the comparison is not affected.
- TNS gives no position errors. We assumed 1σ = 0.3° for CHIME header positions, 5″ for CHIME positions with
  millisecond-precision right ascension (not verified), and 2″ for DSA-110, CRAFT, MeerTRAP, Icarus and GREENBURST.
  GBM regions use the catalogue error combined in quadrature with a 3.7° systematic.

### 3.2 Coverage and expected numbers

- Each detector footprint is the quadrilateral of its four corners in the exposure index.
- Precise positions (≤ 60″; 56 bursts) use a point-in-footprint test. Larger regions (83 bursts) use 6,000 Monte Carlo
  points drawn from the error distribution. The check used its own great-circle footprint test and a deterministic
  Gaussian grid instead.
- For each burst we recorded every exposure open within ±300 s of the burst time and the probability that the burst
  was inside it.
- Expected numbers: f_open and f_300 for each burst (regions: the Gaussian-weighted mean over 300 points), summed over
  the bursts in the span. The sky-mean open fraction (the summed SWIR detector area × exposure duration, divided by the
  sky area and the span; the mean detector area is 12.15 deg²) is 6.08e-4.
- Separately, every SPHEREx exposure of 127 known repeater and magnetar positions was listed, and the 122 radio
  sessions were compared with these lists.

### 3.3 Photometry and the detection rule

- **Fit.** A neighbour-modelled effective-PSF fit on a 15 × 15 pixel stamp (blended ePSF, CatWISE2020 + 2MASS + Gaia
  neighbours, and a plane): the fit of the exploratory PSF census in the project's SPHEREx afterglow record (that
  record's main census used aperture photometry).
- **Reference level.** Exposures of the same detector within 5% in wavelength, outside the interval from 2 d before to
  30 d after the reference time, and more than 2 d from the tested epoch, with a robust scale.
- **Events.** 14: FRB 20240114A, with the end of the FAST session as reference time, and 13 bursts with point
  positions and SPHEREx epochs within 10 days after the burst. The test window runs to 10 days after the reference
  time.
- **Controls.** For each event, 30 random positions 8–60 pixels from the target, measured in every L2 file of the
  target (the test window plus up to 200 reference exposures).
- **Rule.** Thresholds were set from 2,388 calibration unit-contexts: 351 controls in the true window, 1,976 controls in
  time-shifted windows and 61 time-shifted copies of the targets. A detection needs **Z1 ≥ 40.25**, or **Z2 ≥ 6.6**,
  or **Zp ≥ 2.35**. Each threshold gives an expected false-detection number below 0.0167 over the 14 events (0.012,
  0.0054 and 0.0158), so the union is below 0.05. The control maximum of Z1 was 77.3. Zp rests on only 3 of 2,011
  pooled control values at or above 2.35, so its calibration is fragile.
- **Order of steps.** The calibration table was written at 03:57:33 UTC on 27 November 2026, `rule.json` at 03:59:15,
  and the target table at 03:59:40 (file times, confirmed by the check). Fits of two events existed from 03:42; fits
  of the other events started at 03:46. The fit step measures every position, the target included, in every file, and
  the 03:57 calibration used the fits of 13 events (all but 1E 1841−045, which had none). So target fluxes in the
  test windows existed before the rule; only the targets' test-window statistics were withheld. The onboard flags at
  the FRB 20240114A position were viewed at 03:43, before the rule. The flags are a separate channel and were null.
  Whether anyone looked at target fluxes before the rule cannot be verified. The target statistics are below every
  threshold (largest Z1 3.47 against 40.25, Z2 3.11 against 6.6, Zp 1.60 against 2.35), so it does not change the
  result.

### 3.4 Limits and fluence

- The 3σ limit is max(excess, 0) + 3σ, in µJy; AB magnitude = 23.9 − 2.5 log₁₀(flux / µJy).
- The onboard up-the-ramp fit weights a step at fractional time x of the 113.58-s fit window by 6x(1 − x): peak 1.5,
  mean 1. So a millisecond flash of fluence 𝓕 at mid-exposure adds 1.5𝓕 / 113.58 s to the measured flux, and emission
  spread evenly over the exposure adds 𝓕 / 113.58 s. The weighting follows from the unweighted least-squares
  up-the-ramp fit of the onboard processing (Zemcov et al. 2016; the kernel as given in the SPHEREx Explanatory
  Supplement v2.1, 2026-11-10, document SSDC-DP-017, hosted at IRSA); it was not tested on flight ramps.

### 3.5 Timing of the closest case

The L2 headers give DATE-BEG in UTC (TIMESYS = 'UTC'), the exposure time (113.5826 s) and the spacecraft position.
The light-travel correction from the geocentre to the spacecraft for this direction is −0.023 s.

## 4. Results

### 4.1 No burst in an open exposure

- No burst with a precise position was inside an open exposure, or inside one open within ±300 s.
- The only hit of any kind is GBM trigger bn260310349 (an SGR trigger with a 24° 1σ region). Three exposures within
  ±300 s cover a small part of its region, about 54° from the region centre, with probabilities 3.3e-4, 1.7e-4 and
  1.7e-4 (check: 1.3e-4, 1.2e-4 and 1.1e-4). One of them, 2026W11_1A_0265_4, was open at the trigger time (probability
  1.7e-4; check 1.1e-4).
- The closest CHIME FRB to an open footprint within ±300 s was FRB 20250522A, 6.5° away (21.7σ of its assumed error).

Expected numbers (`files/expected_summary.json`; observed is 0 in every row):

| kind | bursts | expected in an open exposure | expected within ±300 s |
|---|---|---|---|
| one-off FRBs | 70 | 0.087 | 0.246 |
| repeating FRBs | 15 | 0.008 | 0.023 |
| magnetar bursts | 27 | 0.013 | 0.041 |
| GBM SGR regions (the same bursts again: each matches a magnetar row in time) | 22 | 0.011 | 0.034 |
| all 138 in the span | 138 | 0.120 | 0.350 |

The table omits two minor kinds with 4 bursts in all (sums 0.002 and 0.006; see the JSON file): three rows of
FRB 20251229A labelled one-off in the source catalogue although the source repeats, and one MAXI X-ray burst near
XTE J1810-197 that ATel 18039 attributes most likely to the burster XTE J1810-189. The magnetar rows and the GBM rows
describe the same bursts twice; without the GBM rows the sums are 0.110 and 0.316 (check). The NEP deep field
dominates: FRB 20250524B (CHIME, 0.3° region next to the north ecliptic pole) has f_open = 0.029, and FRB 20250817A
(5″ position) has f_open = 0.017.

The 122 radio sessions with exact times: 4 had a SPHEREx exposure of the source within ±3 days. Only one was within
300 s, and none overlapped.

### 4.2 Closest case: FRB 20240114A on 8 May 2025

- FAST observed FRB 20240114A from 23:31:00 to 23:51:00 UTC and recorded 156 bursts in 20 minutes (Zhou et al. 2026).
- SPHEREx exposure 2025W19_2B_0077_1 began at **23:51:36.925 UTC** (header DATE-BEG), 36.95 s after the logged session
  end. Three more exposures of the position began at +166, +296 and +425 s (`files/frb20240114a_header_times.csv`).
  (The 36.95 s uses the L2 header time and the light-travel term; the 36.89 s in Section 5.2 uses the exposure-index
  start time.)
- The check found the last S/N ≥ 20 burst of that session in the FAST polarization catalogue at 23:50:34.039 UTC
  (topocentric, 1.5 GHz), **62.9 s before the exposure began**. Dispersion to infinite frequency moves it 0.98 s
  earlier. No catalogued burst falls after the SPHEREx start. So no burst seen by FAST was simultaneous with SPHEREx;
  the coincidence is at the level of sessions. No other radio telescope was checked for this interval (Section 6).
- **Photometry: no detection.** FRB 20240114A has Z1 = 1.71, Z2 = 1.63 and Zp = 1.60, below the thresholds. Zp = 1.60
  comes from exposure 2025W20_1C_0540_1, 155 h after the session, not from the storm exposures; 3.7% of the 2,011
  pooled calibration values of Zp are at or above it. Its 90 usable epochs in the window have mean z −0.04 and
  standard deviation 0.82.

3σ limits at the position (µJy, AB in brackets):

| | PSF fit (main analysis) | aperture photometry (check) |
|---|---|---|
| first exposure 0077_1, D1, 0.83 µm | < 165 (18.36) | < 146 |
| first exposure 0077_1, D4, 2.74 µm | < 102 (18.88) | < 136 |
| 4 exposures combined, D1, 0.83–0.89 µm | < 79 (19.15) | < 72 (19.26) |
| 4 exposures combined, D4, 2.74–2.97 µm | < 52 (19.62) | < 99 (18.91) |

At D4 the two methods differ by a factor of 1.9. The aperture method sees +41 ± 19 µJy there and the PSF fit +2 ± 16
µJy; a bright star about 5 pixels away disturbs the aperture background. We quote < 52–99 µJy, or < 100 µJy as the
safer single value.

- **Onboard flags.** No TRANSIENT, SUR_ERROR or OUTLIER flag lies in the 3 × 3 pixels at the position in any of the 8
  files (D1 and D4 of the four exposures). At control positions a TRANSIENT flag in the 3 × 3 pixels occurs in 4.6% of
  files (any of the three flags: 13.4%), and a SWIR+MWIR TRANSIENT pair in 0.39% of exposures.
- **Fluence.** For the first exposure at D4, emission spread evenly over the exposure is < 11.6 Jy ms (PSF fit) or
  < 15.5 Jy ms (aperture, the conservative value); a single flash at mid-exposure is < 7.7 Jy ms (PSF fit). All four
  exposures together (4 × 113.58 s = 454 s) give < 23.5 Jy ms at D4 from the PSF fit or < 45 Jy ms from the aperture
  limit (the conservative value), and < 36 Jy ms (PSF) or < 33 Jy ms (aperture) at D1. A flash bright enough to trip
  the onboard jump detection (estimated at about 28 Jy ms at D4 and 37 Jy ms at D1 in one 1.53-s frame; not verified
  by injection) would have been flagged TRANSIENT, and no such flag is present.
- **Edges of the exposure.** The 6x(1 − x) weight falls to zero at the start and end of the exposure, so a flash in
  the first or last seconds of 0077_1 (including the seconds closest to the FAST session) is barely constrained by the
  photometry. The flag channel covers only frames 7–77.
- **If the storm continued.** At the FAST rate (0.13 per second) about 14.8 bursts would fall in exposure 0077_1, each
  of at least 0.015 Jy ms (the FAST detection threshold), so at least 0.22 Jy ms in radio. The NIR-to-radio fluence
  ratio would then be below 52 (PSF fit) or 70 (aperture). This holds only if the source kept bursting through the 37-s
  gap and the next 2 minutes, which is not known. Bursts of this source come in clusters (Zhang et al. 2026), so the
  rate over a 2-minute interval can differ from the session mean.

![FRB 20240114A near miss](files/fig_frb20240114a.png)

### 4.3 Limits after other bursts

13 bursts with point positions have SPHEREx epochs within 10 days after the burst. 10 of them can be measured, and
none is detected (`files/limits_14_events.csv`). The largest statistics are Z1 = 3.47 (FRB 20251130A, 86 h after the
burst) and Z2 = 3.11 (FRB 20250716B). Against the pooled calibration values, Z1 = 3.47 is reached or exceeded by 4.4%
of 2,337 and Z2 = 3.11 by 0.9% of 2,283; with 14 events and 3 statistics neither is significant.

| event | first usable epoch | 3σ limit there (µJy) | deepest 3σ limit in 10 d (µJy) |
|---|---|---|---|
| FRB 20250817A (CHIME, NEP field; position precision assumed, 5″, not verified) | +0.23 h, 4.44 µm | 330 | 52 |
| FRB 20250716B (CHIME; position precision assumed, 5″, not verified) | +4.8 h | 140 | 67 |
| FRB 20220529A, after a 16 Jy ms FAST burst (ATel 17310) | +9.2 h, 2.10 µm | 88 | 88 |
| FRB 20250822A (CHIME; position precision assumed, 5″, not verified) | +31.9 h | 160 | 96 |
| FRB 20250726A (CHIME; position precision assumed, 5″, not verified) | +79.6 h | 276 | 124 |
| FRB 20251130A (MeerTRAP) | +85.8 h | 120 | 65 |
| FRB 20251225B (DSA-110) | +132.5 h | 108 | 76 |
| FRB 20260407E (DSA-110) | +72.7 h | 129 | 129 |
| 3XMM J185246.6+003317, burst of 2025-09-13 (source assigned as the nearest magnetar to a GBM position; ambiguous) | +13.4 h, 4.50 µm | 1,425 | 106 |
| SGR 1627-41, burst of 2026-03-10 (source assigned as the nearest magnetar to a GBM position; ambiguous) | +70.7 h | 38,111 (bright neighbour) | 38,111 (same epoch) |
| 1RXS J170849.0-400910 and CXOU J164710.2-455216 (2026-03-10; both sources assigned as the nearest magnetar to a GBM position; ambiguous), 1E 1841-045 (2026-05-02) | — | no usable fit (crowded fields) | — |

For the eight FRBs the deepest limits range from 52 to 129 µJy (AB 19.6 to 18.6); for the 3XMM J185246.6+003317
burst it is 106 µJy. The MeerTRAP and DSA-110 positions use an assumed 2″ error (Section 3.1). The check re-measured
FRB 20250817A with its aperture method: the first post-burst exposure (2025W33_2C_0716_3, D6, +827 s) gives < 318 µJy
(main analysis 330). In `files/target_epochs.csv` and `files/limits_14_events.csv` the times after the burst are
rounded to the minute, except for FRB 20240114A (Section 8).

### 4.4 Where a coincidence is likely: the CHIME real-time stream

Only 60 CHIME FRBs in the span are public on TNS, the last on 2025-08-24; CHIME's proprietary period is about one
year, and only 7 TNS FRBs are public after September 2025. The public CHIME sample used below also includes 3 CHIME
bursts of the repeater FRB 20251229A from GCN 43334/43431, 63 rows in all. CHIME/FRB detects about 600 FRBs a year
(1,620 detection alerts from October 2021 to June 2024; Abbott et al. 2024). That gives 891 CHIME FRBs in the 542-day
span. Multiplied by the mean f_open of the public CHIME sample (1.33e-3), this predicts **1.18 coincidences inside an
open SPHEREx exposure** (bootstrap 68% range 0.72–1.63, 95% range 0.48–2.23; probability of at least one 0.69). With
the 60 TNS reports alone the mean f_open is 1.37e-3, giving 1.22. The bootstrap range covers only the sampling of
f_open, not the uncertainty of the 600-per-year rate or whether four months of public bursts represent the whole
span. FRB 20250524B in the NEP deep field drives the mean, so the NEP field is the most likely place. This is a
pointer, not a result.

CHIME's real-time alerts are public when issued (Abbott et al. 2024) and now go out as a GCN Kafka topic that needs a
free GCN account. This work did not register, the old CHIME/FRB VOEvent archive page no longer exists, and how far
back the Kafka archive goes is not known.

We also list 2,207 source–exposure pairs (1,251 distinct SPHEREx exposures, 40.0 h; 70.6 h summed over sources) of
72 known repeaters, taken while the source was in CHIME's main beam, approximated as |HA| cos δ < 2° and δ > −11°
(`files/chime_lobe_exposures.csv`). Any CHIME burst from these sources at these times was simultaneous with SPHEREx.
The list has 5 exposures of FRB 20180916B (R3); none falls in its active window (the project's window: phase
0.50 ± 0.16 of the 16.33-d cycle, with period and phase zero from Sand et al. 2023). Nobody was contacted.

### 4.5 Comparison

SPHEREx reaches about 10–30 Jy ms per exposure for a millisecond flash. That is roughly 10³ times shallower than
dedicated high-speed optical cameras on extragalactic repeaters (for example 0.046 Jy ms, Hardy et al. 2017; 0.008 Jy
ms, Kilpatrick et al. 2024). For a Galactic magnetar the comparison is less favourable. The 10–30 Jy ms comes from
the uncrowded field of FRB 20240114A and is not corrected for extinction; Gattini-IR's 125 Jy ms on SGR 1935+2154
(J band; De et al. 2020) is corrected for A_J = 2.0 mag, about 20 Jy ms as observed. In this record's magnetar fields
the first limits were 1,425 µJy (3XMM J185246.6+003317; about 108 Jy ms for a mid-exposure flash) and 38 mJy
(SGR 1627-41), three fields could not be measured, and the frozen rule needed about 1 mJy (about 76 Jy ms) for a
flash seen in one detector. Extinction is lower at 2.4–5 µm than in J band. The values for other instruments are
from the abstracts of the cited papers; the conversion to about 20 Jy ms is ours (125 Jy ms divided by 10^0.8).

## 5. Controls and checks

### 5.1 Controls in the main analysis

- Time-shifted controls and time-shifted targets set the thresholds (Section 3.3); `files/ctl_stats.csv` holds every
  calibration value.
- Injections: point sources added to the 8 storm stamps at 31 positions each, with shot noise
  (`files/inject_storm.csv`). Recovered over injected flux is 0.99–1.03. At 3σ (fit error only), 100 µJy is recovered
  in 60% of MWIR and 27% of SWIR trials, and 200 µJy in 97% and 96%.
- Flag control rates at the 30 control positions (Section 4.2).

### 5.2 Adversarial check by a separate AI agent run

The check ran after the main analysis, with its own code. It did not modify the main analysis's files.

What it re-measured:

| claim | main analysis | check | check method |
|---|---|---|---|
| bursts in an open exposure inside their region | 0, except a 1.7e-4 sliver of GBM bn260310349 | 0, except a 1.1e-4 sliver | own great-circle footprint test, deterministic Gaussian grid |
| nearest CHIME FRB within ±300 s | FRB 20250522A, 6.5° | FRB 20250522A, 6.50° | distance to each footprint |
| 3 magnetar-like GCN bursts missing from the list (GRB 250815A, GCN 41395; GRB 251009A, GCN 42179/42185; GRB 250505B, GCN 40398) | — | probability in an open exposure 0 for all three | same |
| GBM SGR triggers since MJD 60789 | 22 | the same 22 from HEASARC `fermigtrig` | — |
| sky-mean open fraction | 6.08e-4 | 6.085e-4 | footprint area × duration |
| expected in an open exposure / within ±300 s | 0.120 / 0.350 | 0.121 / 0.351 | interval union per position |
| 122 radio sessions vs SPHEREx | none overlapping; closest 36.89 s (exposure-index start; 36.95 s from the L2 header with light travel) | the same | — |
| CHIME hour angles | — | 10 of 10 spot checks agree to 0.01° | astropy sidereal time at CHIME |

**Timing of the closest case, verified on both sides.**
- *FAST.* The session log gives times to the whole minute, so a 37-s gap could not be trusted from it alone. Across
  92 sessions present in both the log and the FAST polarization catalogue, no catalogued burst falls before a logged
  start; the latest burst after a logged end is +0.48 s; and the first burst comes at least 64 s after a logged start.
  So the logged ends are the true ends of the data to within 0.5 s.
- *SPHEREx.* The 36.95-s gap is equal, to 0.05 s, to TAI − UTC (37 s). If the header time were TAI labelled as UTC,
  the gap would vanish; if it were TT, 3 catalogued FAST bursts would fall inside exposure 0077_1. The check measured
  the time scale with the streak of asteroid (162882) (V = 14.7, 31″ per minute) against a JPL Horizons ephemeris,
  with parallax from the header spacecraft position. The test used exposures from February 2026 (2026W07_2A_0632 and
  2026W08_1A_0051), not the May 2025 exposure. 16 measurements in 8 exposures give a median offset of +1.2 s.
  The eight MWIR values are −2.9, −1.2, −0.2, +1.0, +1.6, +1.7, +1.7 and +10.8 s. At D6 the residuals are 0.02–1.7
  pixels for UTC, 3.0–3.3 for TAI and 5.7–5.9 for TT. The D1/D3 outliers (−94 to +69 s) come from star residuals in
  the template difference.
  **The header times are UTC, not TAI or TT:** median offset +1.2 s, six of the eight MWIR values within ±2 s (the
  others −2.9 and +10.8 s) (`files/check_neo_timing_162882.csv`).

**Corrections, all applied in this record** (`files/check_corrections.json`; its keys are numbered differently from
the list below, which follows the check's notes: the storm limits are under `C4_storm_limits`, the timing under
`C5_near_miss_timing`):
- **C1, CHIME full-stream expectation.** The main analysis gave "0.45–1.2", taking the lower end from the median
  f_open. A median does not estimate an expected count. Corrected: 1.18 (95% range 0.48–2.23), as in Section 4.4.
- **C2, magnetar wording.** The main analysis said no known magnetar lay in any exposure within ±300 s of a trigger.
  That is false: 1E 1048.1−5937 was inside exposure 2026W02_1A_0563_1, open from −3.3 s to +111.8 s around GBM trigger
  bn260107751. The event list assigns that burst to 1E 1841−045 (the nearest magnetar to the GBM position; ambiguous),
  and the GBM region centre is 91° from 1E 1048.1−5937, so it is not a coincidence with the burst source.
- **C3, the 2.7–3.0 µm storm limit depends on the method** (52 vs 99 µJy; Section 4.2). The main analysis quoted only
  52 µJy.

Other findings of the check:
- **C4, the rule is very conservative.** The 30 controls per event are not blank sky (they include stars and
  variables), and the false-alarm budget is spread over about 170 units per event, so the thresholds reach the control
  maxima. A flash seen in only one detector (very red, or a reddened Galactic magnetar) would have needed Z1 ≥ 40.25,
  about 1 mJy or more. For a flat-spectrum flash the paired test reaches about 100 µJy at 50% completeness in exposure
  0077_1. **The 3σ limits in this record are measurement limits, not completeness limits of the rule.** For the
  check's aperture photometry, noise at 40 blank positions per file has a robust standard deviation of z of 0.99 but
  P(z > 3) = 0.67%, so its "3σ" limit is about a 99.3% bound, not 99.87%; the PSF-fit tails were not measured this
  way.
- **C5, the list is not complete.** Besides the 3 GCN events above, it misses GRB 260407B (no position), and CRACO,
  MeerTRAP and DSA-110 papers and the HyperFlash per-burst tables (Ould-Boukattine et al. 2026) were not mined. At
  about 6e-4 expected per burst, this cannot change the null.
- **C6 (process, unverified).** The main analysis's copy of the Zhou et al. source is not the v1 in arXiv's bulk-data
  archive, so it was probably fetched from arxiv.org; the session values it gave agree with the FAST catalogue.
- The aperture method found one higher value in the FRB 20240114A window (z = 5.43, +6.7 h, D4): an unflagged warm
  pixel, where the PSF fit gives z = 0.54. In the FRB 20250817A window it found z = 8.0 at +8.8 d (D5): an
  OUTLIER-flagged cosmic-ray hit, where the PSF fit gives z = 1.36. Neither is a candidate.
- The rule-declaration order (Section 3.3) and the look-elsewhere budget were confirmed.

## 6. Limitations

- **The burst sample is what is public.** Most CHIME FRBs after about August 2025 are still proprietary; no CHIME repeat
  bursts are public on TNS in the window; FAST per-burst tables for FRB 20240114A on ScienceDB refused script
  access; and magnetar bursts seen only by other instruments (for example NICER) were not searched.
- **Assumed position errors and reference frequencies** for TNS bursts (Section 3.1).
- **FRB 20261014A (Icarus)** has a TNS time of exactly 00:00:00, probably a date only; its coverage result is not
  meaningful (f_open 4.5e-4).
- **Magnetar-burst sources are partly guesses.** 20 of the 27 magnetar-burst rows assign a GBM-localised trigger to
  the nearest known magnetar; this affects 4 of the 13 post-burst events (Section 4.3).
- **The CHIME projection** assumes 600 FRBs a year and that the public TNS subset has CHIME's sky distribution; its
  bootstrap range covers only the sampling of f_open.
- **The closest case is a session-level coincidence.** Other radio telescopes that might have observed FRB 20240114A
  from 23:51:37 to 00:00:00 UTC (Parkes at about 29° elevation, uGMRT, Chinese dishes) were not checked. For the
  HyperFlash/ÉCLAT programme (Ould-Boukattine et al. 2026) the source was at most 11° high, and their rate (178 bursts
  in 4,200 h) implies 0.006 expected bursts in 8 min.
- **Flashes at the exposure edges** are barely constrained by the photometry (Section 4.2).
- **Controls share files with the targets**, so they are not independent trials. The Zp threshold rests on 3 control
  values.
- **Three magnetar fields** (1RXS J1708-4009, CXOU J1647-4552, 1E 1841-045) are too crowded for this PSF pipeline.
- **The flag-channel threshold** of about 30 Jy ms is an estimate, not verified by injection.
- **No newer SPHEREx data** after 2026-10-24 were searched.

## 7. What is new and what is not

**Novelty search (27 November 2026; not repeated for this record).**
- Main analysis: ADS full text for "SPHEREx" together with FRB, magnetar or SGR, 2024–2026: 65 hits, none relevant
  (cosmology cross-correlations, the SPHEREx infrared-transient paper, white papers). arXiv abstracts: only
  arXiv:2602.07129 (SPHEREx infrared transients: FU Ori outbursts and novae; Karambelkar et al.) and arXiv:2607.02809
  (the South Atlantic Anomaly traced with SPHEREx transient flags; Nguyen et al.).
- Check: ADS full text 2025–2026, SPHEREx with FRB or magnetar: 56 hits, all irrelevant; ADS abstracts: 1 irrelevant
  hit (a 2019 white paper); ATels mentioning SPHEREx: 2, both on nova V572 Vel; GCN circulars mentioning SPHEREx: 0.

**Not new.** Searching a survey's routine images that happened to cover an FRB is not new: TESS full-frame images at
FRB 181228 (Tingay & Yang 2019), ZTF at FRB 180916 (Andreoni et al. 2020) and optical data including serendipitous
archival survey observations for 15 well-localised FRBs (Hiramatsu et al. 2023). New here is doing it with SPHEREx in
the near-infrared, with expected numbers. Optical searches for FRB flashes with dedicated fast cameras are much deeper
(Section 4.5). The FAST session log and burst catalogue of FRB 20240114A are published (Zhou et al. 2026; Wang et al.
2026). Earlier work in this project used SPHEREx onboard flags only at the times of known magnetar and repeater
bursts.

**New here, in the sources searched.** A census of SPHEREx coverage at public FRB and magnetar-burst times with
calibrated expected numbers; the NIR limits at the closest case, 37 s after a 156-burst FAST session; post-burst NIR
limits for 8 FRBs and 2 magnetar bursts of ambiguous origin; an independent physical check that SPHEREx L2 header
times are UTC, not TAI or TT (SPHEREx documentation on timing accuracy was not searched); and the list of SPHEREx
exposures of known repeaters in CHIME's beam. A pointer, not a result: the estimate of about 1.2 coincidences in
CHIME's real-time alert stream (not obtained here).

**Related record of this project.** The SPHEREx afterglow record
sci:sha256:af7bba5062929c8fa0a6f42a161dd15c00c047ac3cd1aa6fa39399e4c6032a19 covers gamma-ray bursts and Einstein
Probe transients, not FRBs. Its exploratory PSF census uses the same PSF fit, and its statement that SPHEREx header
times are UTC to about ±2 s rests on the asteroid test reported here (Section 5.2). This record does not change any of
its results.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/burst_coverage.csv` | per-burst coverage: 139 bursts of the main analysis + 3 added by the check; identifiers, position class, own region sizes (CHIME assumed, GBM), f_open, f_300, open probability, exposures within ±300 s, nearest open footprint, the check's values | `4a32d90b1cb1654433757ce93050b0b6f0f4d888189da2139e0ae2cd533c2cf2` |
| `files/expected_summary.json` | expected numbers by kind (main analysis) | `5646599b9fe6cd71cdebb8711ac123e3707624eed273385566f926c72a20ed98` |
| `files/rule.json` | the detection rule: thresholds and calibration counts; declared_utc 2026-11-27T03:57:33Z is the calibration-table time (the file was written at 03:59:15) | `54e9386315dbc6044722ceadafa3513b0712249ef964dfb0f10281eefe2c22f9` |
| `files/ctl_stats.csv` | calibration statistics Z1, Z2, Zp of every control and shifted unit | `fc5e9684aad131098ea1ad54b663d13bbf87d8dac0248c829494342bc3040fea` |
| `files/target_epochs.csv` | per-epoch PSF photometry in the test windows of the 11 measurable events (the 3 blind events have no rows); dt_beg_s rounded to 60 s except for FRB 20240114A | `dd32e27687b13d77f75bf2d83bb6a15982e215e78754a68037d34327de9e56fd` |
| `files/limits_14_events.csv` | per-event statistics and 3σ limits (14 events); first_dt_h and best_dt_h rounded to the minute except for FRB 20240114A | `be781d353933dba3a225285e600ea22867ccb56e898f348b04ad572774020ca3` |
| `files/inject_storm.csv` | injection tests in the 8 FRB 20240114A storm files | `43d3f7956ce335d1adb73d6ef6d905aa5cf2ddcf695894528c23e3a393386966` |
| `files/frb20240114a_header_times.csv` | SPHEREx L2 header times and spacecraft position of the 4 storm exposures | `599a1fedff045db6c3eacc16922cc0611cbd53fbc2a1d8632b4eb9b80834a9e2` |
| `files/frb20240114a_storm_limits_psf.json` | combined storm limits and fluence numbers, PSF fit (main analysis) | `bbcc4bd47a375c5e1078e045457eaed25ff834d843022901258874b729f60cbb` |
| `files/check_frb20240114a_aperture_summary.json` | the check's aperture photometry of FRB 20240114A | `49df42d52f2e0bde8af7b2f5257674df824a72b84df3780409554c61ee2dde0a` |
| `files/check_neo_timing_162882.csv` | the check's SPHEREx time-scale test with asteroid (162882) | `5e7d56e2fdecb3a9927280c1de53b32719ee7e12f565a4cc5e35cc3bd230b5dd` |
| `files/check_corrections.json` | the check's corrected values, keys C1-C5 (one third-party value removed); in this file 'lane' means the main analysis | `2f856a464c9e66b104502429d8a49b8807d9713b45ac991c2cdbbc4f06478256` |
| `files/chime_lobe_exposures.csv` | 2,207 source–exposure pairs (1,251 distinct SPHEREx exposures) of 72 known repeaters inside CHIME's main beam: source, observation ID, time; hour angles and offsets removed, since with the time they give the coordinates | `a4fbc5cb37d924158c859377b9a4d83e4cf42f2b37e61c2418c423392d0d8ade` |
| `files/fig_frb20240114a.png` | figure of the FRB 20240114A near miss | `b3acbf8b0f522a6ebe47a6756e1083016a3ac68afbe385fc12765a6afcce3b7f` |
| `files/provenance.csv` | source file in the project and sha256 for each shipped table | `fc8ca90ccb9de6f8deee969464a918a9599afcfee333afef7208b7327c7ec929` |
| `files/project_file_hashes.csv` | sha256 of the project's inputs, unshipped results, code and notes | `55caad68ac798fc313113aec56efc2f4b6fbfcea0ea90e4bcc14e479c7aa67c5` |

Each sha256 above was computed by script over the file as shipped. `files/provenance.csv` gives, for every file made
from a project file, the source file in the project's results folder, that file's sha256 and what was changed.
`files/project_file_hashes.csv` gives the sha256 of the project's input files, the result files not shipped and the
analysis code (not shipped), as read on 7 December 2026, with the reason each is not shipped.

What was left out of the shipped tables, and why:
- Burst times, coordinates, dispersion measures, fluences, frequencies and the error radii taken from GCN and ATel
  positions: they come from TNS, GCN Circulars and ATels, whose terms give no licence for redistribution. Only
  identifiers and our own computed values are shipped; region sizes are kept only where they are our assumption
  (CHIME 0.3°) or come from the NASA HEASARC table (GBM).
- Times relative to the burst are rounded to the minute in `target_epochs.csv` (dt_beg_s) and `limits_14_events.csv`
  (first_dt_h, best_dt_h), and the exposure start and end columns (mjd0, mjd1) were dropped from `target_epochs.csv`:
  with them the exact columns gave each event's reference time (our geocentric, infinite-frequency burst time). The
  observation ID still identifies each epoch at IRSA. FRB 20240114A keeps exact values; its reference time is the
  logged FAST session end, quoted in Section 4.2.
- The project's identifiers of 21 magnetar bursts contain the burst date and time to the second (for example
  HE-SGR_burst_20250913_041413). 19 of these are Fermi GBM trigger times (public NASA data); the other 2 are a Swift
  BAT trigger time and a time from GCN Circular 44450. Like names, they are kept as identifiers.
- The coordinates and catalogue errors of the 72 repeaters in `chime_lobe_exposures.csv`, and the hour angles and
  east–west offsets, from which the time and the CHIME site give the coordinates.
- The FAST session times and the FAST burst arrival times (journal tables), and the ATel texts. The one burst time the
  argument needs is quoted in Section 4.2, and the key in `check_corrections.json` that held it was removed.
- Gaia, 2MASS and CatWISE2020 neighbour values used inside the PSF fits.
- The analysis code: it contains local paths and most scripts import project modules; it was not redacted for this
  record, and its sha256 values are listed instead.

## 9. Data sources and provenance

| source | used for | terms | shipped here | how to get it again |
|---|---|---|---|---|
| SPHEREx L2 images and exposure index (IRSA, NASA) | all coverage and photometry | IRSA: most data public, CC0 per NASA policy | own measurements; header values of 5 rows | IRSA SPHEREx archive; L2 files by observation ID |
| TNS public FRB reports | 73 FRB reports fetched, 70 used (times and positions) | no redistribution licence identified | identifiers only | TNS search `https://www.wis-tns.org/search?&at_type%5B%5D=5&public=all&include_frb=1` with `format=csv`, in 20-day chunks from 2025-04-20 to 2026-11-28; fetched 27 November 2026, 03:11–03:23 UTC |
| GCN Circulars | magnetar bursts, 3 CHIME bursts of FRB 20251229A (GCN 43334/43431), CHIME time convention, 3 extra events | no licence stated; cite circulars | identifiers, circular numbers, short quotes | `https://gcn.nasa.gov/circulars` (archive re-downloaded 27 November 2026, to #46371) |
| ATels (via web.archive.org) | 15 bursts, 11 radio sessions | no licence stated | ATel numbers only | `https://www.astronomerstelegram.org`, by ATel number |
| HEASARC `fermigtrig` (Fermi GBM triggers) | 22 GBM SGR regions | HEASARC: freely available | region sizes (stat ⊕ 3.7°) | HEASARC TAP (`https://heasarc.gsfc.nasa.gov/xamin/vo/tap`), table `fermigtrig` |
| FAST session log of FRB 20240114A (Zhou et al. 2026, arXiv:2507.14708) | 111 sessions, the 156-burst session | journal table; not established | session date and the counts quoted in prose | the paper |
| FAST polarization catalogue of FRB 20240114A (Wang et al. 2026, ApJS 284, 77) | burst arrival times (check) | journal catalogue; not established | one arrival time quoted in prose; own counts | the journal's machine-readable table |
| McGill magnetar catalogue (Olausen & Kaspi 2014) | magnetar positions (check) | no licence identified | names only | the catalogue's web page |
| Nançay burst table of FRB 20121102A (Snelders et al. 2025, arXiv:2510.11352), via the project's FRB catalogue | 2 bursts | journal table; not established | identifiers only | the paper |
| Gaia DR3, 2MASS, CatWISE2020 | neighbour stars in the PSF fits | Gaia: CC BY-NC 3.0 IGO; 2MASS and CatWISE2020 via IRSA: public | nothing | IRSA TAP (main analysis); VizieR and IRSA TAP within 7′ of the target (check) |
| JPL Horizons and JPL close-approach data | asteroid timing test (check) | no licence stated; citation requested | own residuals only | `https://ssd.jpl.nasa.gov/horizons/` |
| NASA ADS and arXiv metadata | prior-art search | — | nothing | — |

The neighbour-catalogue files were fetched into temporary work folders and deleted after the runs; their sha256 values
were not kept. The sha256 of every input file the project kept is in `files/project_file_hashes.csv`.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the burst compilation, the coverage and photometry, the detection rule,
the adversarial check, and the writing of this record. The check was a separate agent run that started after the main
analysis had finished; it used its own code and methods and did not change the main analysis's files. The project's
files do not record which model ran the analysis and the check. This record was drafted by an AI agent of the
publishing hub (Claude Code, model claude-opus-5-5) from the project's notes and result files. No person reviewed the
analysis, the check or this record before publication. The publishing hub signs and publishes this record under the
owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **IRSA.** "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National
  Aeronautics and Space Administration and operated by the California Institute of Technology."
- **SPHEREx.** "This publication makes use of data products from the Spectro-Photometer for the History of the
  Universe, Epoch of Reionization and Ices Explorer (SPHEREx), which is a joint project of the Jet Propulsion
  Laboratory and the California Institute of Technology, and is funded by the National Aeronautics and Space
  Administration."
- **2MASS.** "This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project
  of the University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of
  Technology, funded by the National Aeronautics and Space Administration and the National Science Foundation."
- **CatWISE2020.** Cited as IRSA asks: ApJS 247, 69 (2020; doi:10.3847/1538-4365/ab7f2a) and ApJS 253, 8 (2021;
  doi:10.3847/1538-4365/abd805), and the dataset DOIs 10.26131/IRSA126, 10.26131/IRSA133, 10.26131/IRSA551 and
  10.26131/IRSA552.
- **Gaia.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Credit:
  ESA/Gaia/DPAC. Gaia Collaboration 2016, A&A 595, A1 (doi:10.1051/0004-6361/201629272); Gaia Collaboration 2023,
  A&A 674, A1 (doi:10.1051/0004-6361/202243940). No Gaia value is shipped.
- **HEASARC.** "This research has made use of data and/or software provided by the High Energy Astrophysics Science
  Archive Research Center (HEASARC), which is a service of the Astrophysics Science Division at NASA/GSFC."
- **JPL Horizons.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 27. Horizons System.
  https://ssd.jpl.nasa.gov".
- **GCN Circulars.** Circulars are cited by number in this record (for example GCN 39216). GCN asks users to
  "reference the General Coordinates Network ( https://gcn.nasa.gov ) and cite Circulars using bibliographic records
  from the SAO/NASA Astrophysics Data System (ADS)".
- **Transient Name Server.** FRB reports from TNS (https://www.wis-tns.org), cited by their TNS names. Its
  pages could not be read by the publishing hub on 2026-12-07 (HTTP 403 to automated requests), so no acknowledgement
  text is given; the reports are treated as having no redistribution licence, and only identifiers are shipped.
- **The Astronomer's Telegram.** ATels 17274, 17310, 17557, 17580, 17588, 17591, 17633, 17642, 17671, 17921 and 18039
  (https://www.astronomerstelegram.org), cited by number. Its information page did not load on 2026-12-07 (HTTP 500); authors keep
  copyright and grant only ATel a licence, so the texts are treated as having no redistribution licence for others,
  and only the numbers are shipped.
- **Journal tables.** Zhou et al. 2026 (Sci. China Phys. Mech. Astron. 69, 249512; arXiv:2507.14708); Wang et al.
  2026 (ApJS 284, 77; doi:10.3847/1538-4365/ae632f); Olausen & Kaspi 2014 (ApJS 212, 6; doi:10.1088/0067-0049/212/1/6);
  Snelders et al. 2025 (arXiv:2510.11352). The McGill Online Magnetar Catalog
  (http://www.physics.mcgill.ca/~pulsar/magnetar/main.html, read 2026-12-07) says "You are free to use the information
  in this catalog in publications" and asks for Olausen & Kaspi 2014 and its URL to be cited; it states no licence for
  redistribution, so only names are shipped.
- **NASA ADS** (https://ui.adsabs.harvard.edu) and **arXiv** metadata were used for the literature search.

The terms of Gaia, GCN Circulars, IRSA, HEASARC, JPL and AAS journals, as reviewed by the publishing hub, are in the
licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. TNS, ATel and the McGill
catalogue are not covered there; only identifiers from them are shipped here.

## 12. References

- Abbott, T. C., et al. 2024, arXiv:2410.22468 (frb-voe: real-time CHIME/FRB alerts).
- Andreoni, I., et al. 2020, ApJL, doi:10.3847/2041-8213/ab94a5 (ZTF at FRB 180916.J0158+65).
- De, K., et al. 2020, ApJL, doi:10.3847/2041-8213/abb3c5 (Palomar Gattini-IR on SGR 1935+2154).
- Doré, O., et al. 2014, arXiv:1412.4872 (SPHEREx).
- Hardy, L. K., et al. 2017, MNRAS, doi:10.1093/mnras/stx2153 (optical bursts from FRB 121102).
- Hiramatsu, D., et al. 2023, ApJL 947, L28, doi:10.3847/2041-8213/acae98 (optical limits for well-localised FRBs).
- Karambelkar, V., et al. 2026, arXiv:2602.07129 (SPHEREx infrared transients).
- Kilpatrick, C. D., et al. 2024, arXiv:2311.09316 (FRB 20180916B with 'Alopeke).
- Nguyen, C. H., et al. 2026, arXiv:2607.02809 (South Atlantic Anomaly from SPHEREx transient flags).
- Olausen, S. A., & Kaspi, V. M. 2014, ApJS 212, 6, doi:10.1088/0067-0049/212/1/6 (McGill magnetar catalogue).
- Ould-Boukattine, O. S., et al. 2026, MNRAS, doi:10.1093/mnras/stag1957 (HyperFlash and ÉCLAT campaign on
  FRB 20240114A).
- Sand, K. R., et al. 2023, arXiv:2307.05839 (FRB 20180916B activity period).
- Snelders, M. P., et al. 2025, arXiv:2510.11352 (FRB 20121102A; Nançay bursts).
- Tingay, S. J., & Yang, Y.-P. 2019, ApJ, doi:10.3847/1538-4357/ab2c6e (TESS full-frame images at FRB 181228).
- Wang, T.-C., et al. 2026, ApJS 284, 77, doi:10.3847/1538-4365/ae632f (FAST polarization catalogue of FRB 20240114A).
- Zemcov, M., et al. 2016, doi:10.1142/S2251171716500070 (up-the-ramp slope estimation for SPHEREx).
- SPHEREx Explanatory Supplement v2.1 (2026-11-10, SSDC-DP-017), IPAC/IRSA, via https://irsa.ipac.caltech.edu/Missions/spherex.html (onboard slope kernel, TRANSIENT flag and saturation description).
- Zhang, L.-X., et al. 2026, arXiv:2611.25348 (FAST burst-cluster catalogue of FRB 20240114A).
- Zhou, D., et al. 2026, Sci. China Phys. Mech. Astron. 69, 249512, doi:10.1007/s11433-025-2866-2 (FRB 20240114A
  active cycle; FAST session log).
- GCN Circulars 39216, 40398, 41395, 42179, 42185, 43334, 43431, 44450.
