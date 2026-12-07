# LMC nova AT 2025xvc: TESS narrows the start of the eruption on 15 September 2025 to about an hour (first detected light about 19:14 UTC), and SPHEREx shows dust forming about 67.5 days later

> **What this is.** A record of one nova in the Large Magellanic Cloud (LMC), AT 2025xvc (LMCN 2025-09a, GOTO25hfy),
> seen by two NASA satellites. TESS took an image every 200 s while the eruption started. SPHEREx measured the nova at
> 0.75 to 5 µm for more than a year.
>
> **Main results.** (1) TESS caught the start of the eruption on 15 September 2025. Ground surveys had narrowed the
> start to a 20-hour window (as quoted from ATel 17400); TESS narrows it to about an hour. The extrapolated zero-flux
> time is 18:25 to 19:15 UTC, depending on the model. The first light TESS can detect (T about 17) comes at about
> 19:14 UTC (± 10 min). (2) The TESS light curve gives the early shape at a known distance: a pause at absolute
> magnitude M_T about −5.7 for about a day, a first maximum on day 4.1 and the peak, M_T = −7.54, on day 19.1.
> (3) SPHEREx shows the nova formed dust. The infrared-to-near-infrared flux ratio, measured in the same exposure, jumps
> from about 0.5 to more than 10 between days 68 and 81. The project's estimate of the start of dust formation is about
> 67.5 days after the onset (a judgment from daily medians, not a fitted value).
>
> **Main caveats.** The onset time is known to about an hour, not to minutes as first reported. The project's check
> found the first flux scale 0.077 mag too faint and corrected it. The decline flares are real but their number depends
> on the detection rule. A 3.68-hour modulation is only a candidate orbital period. The exact dust-onset day and the
> dust temperatures come from analyses made after the frozen rule was run.
>
> **Kind of result.** Detections (onset, light curve, dust). No precursor was seen in TESS before the eruption (limits);
> the limits are too shallow to test a precursor like that of AT 2026hnf.
> **Pre-registered:** the SPHEREx tests were run by a rule frozen and hashed before any SPHEREx flux of the nova after
> the eruption was computed (section 3.3; shown by file times, and the raw images were already on disk). The TESS
> analysis was exploratory and then re-done by an independent check.
> AI agents (Claude Code) did all the work; no person reviewed it.

## 1. Question

Space telescopes that image large parts of the sky can catch a nova before anyone knows it exists. We asked what
TESS and SPHEREx saw of AT 2025xvc. TESS was observing the field when it erupted. SPHEREx covered it often because it
lies about 1.8 degrees from SPHEREx's deep field near the south ecliptic pole. The LMC distance is well known, so the
brightness can be given as luminosity. We asked: when did the eruption start, how did the light rise, and did the
nova form dust?

## 2. Data

- **TESS.** Sector 97, camera 4, CCD 2, full-frame images every 200 s, from the TESSCut cubes at MAST (anonymous
  byte-range reads of `tess-s0097-4-2-cube.fits`). Sectors 96, 94, 93 and 87 cover the same position before the
  eruption. Sector 97 starts on 15 September 2025 at 03:41 UTC (first good frame 03:51 UTC), about 15.5 hours before the
  eruption, and covers days 0 to 54 after it.
- **TESS calibration stars.** Isolated stars of the TESS Input Catalog (TIC-8, Stassun et al. 2019; queried at MAST)
  on the same CCD. Only the flux-scale factors computed from them are used. No catalogue row is in this record.
- **Extinction.** E(B−V) at the nova position from the IRSA DUST service (Schlegel et al. 1998; Schlafly and
  Finkbeiner 2011).
- **SPHEREx.** Level-2 spectral images at IRSA (collections DR1, DR1 deep, QR3 and QR3 deep), read as 19 × 19-pixel
  stamps. 4,184 exposures (8,191 detector images) cover AT 2025xvc; the first after the eruption is at day +2.86.
  Neighbouring sources for the image fits came from CatWISE2020 and 2MASS at IRSA. The pipeline also measured 220
  random positions 1.5′ to 5′ from four Magellanic novae, and four controls: the emission-line star LHA 120-S 61, the
  symbiotic star LHA 120-N 67, and the Galactic novae PRIME26ahygn and V572 Vel.
- **Context values quoted in the text** (single values only; none is shipped): the ground detections and the last
  ground non-detection in ATel 17400 (GOTO discovery report), and the peak, decline time t2 and spectral class of the
  nova in Shafter (2026). The SPHEREx photometry is centred on the TNS position of the nova.

## 3. Methods

### 3.1 TESS photometry

- **First analysis.** Difference images against the median of the 238 good frames before the eruption (window 03:41
  to 17:55 UTC on 15 September, as stated by the first analysis; the first good frame is at 03:51), a local plane
  background, a fixed-centre Gaussian PSF and 3 × 3 and 5 × 5 pixel apertures, four off-target null apertures and
  comparison stars. Flux scale from 39 isolated TIC stars.
- **Independent check.** Own cube reader, own aperture and difference-image photometry (radii 1.5 to 3 pixels, annulus
  background), and own flux scale from 8 bright isolated TIC stars (aperture factor k3 = 0.981 ± 0.009). It imports no
  code of the first analysis. Its magnitudes are the ones used in this record.
- **Magnitudes.** T = 20.44 − 2.5 log10(F), F in e⁻/s. Absolute magnitude M_T = T − µ − A_T, with distance modulus
  µ = 18.477 ± 0.026 (Pietrzyński et al. 2019, 49.59 kpc) and A_T = 1.715 E(B−V). We adopt E(B−V) = 0.15 ± 0.09. This
  brackets the Galactic foreground (about 0.06) and the total-column value at this position (0.245, Schlafly and
  Finkbeiner 2011, from IRSA DUST). So M_T = T − 18.734. The total systematic error of M_T is ± 0.16 mag. The LMC disc
  depth adds about ± 0.05 mag (an estimate of the check, unverified).
- **Onset.** A power law F = A (t − t0)^n fitted to the first hours, with a profile likelihood for t0 in the check, and
  a data-driven first detection on single frames and 1000-s bins.
- **Flares.** A rule on 1-hour bins: the baseline is a rolling 25th percentile (± 2 d, smoothed over ± 1 d); an event is
  a run with F/B − 1 > 0.04 that peaks at 0.10 or more and lasts at least 3 hours, after day 6.5. This rule and its
  windows were fixed before any SPHEREx data were read; their hashes are inside the SPHEREx rule.
- **Period.** Lomb-Scargle periodogram from 4 to 30 cycles per day on days 21 to 54.5, after removing a 0.25-day
  rolling median.

### 3.2 SPHEREx photometry

The pipeline fits each stamp with the SPHEREx L2 effective PSF, the 20 brightest CatWISE/2MASS neighbours, and a
constant plus a plane. The excess flux of each sample is measured against earlier images of the same position, same
detector and wavelength within 3 %. For AT 2025xvc the reference images end one day before the TESS onset. Detectors D1
to D3 cover 0.75 to 2.4 µm and D4 to D6 cover 2.4 to 5 µm; D1/D4, D2/D5 and D3/D6 see the same sky at the same time
through a dichroic. So a ratio from one exposure is free of variability.

### 3.3 Frozen rule and its timing

The SPHEREx rule is `files/rule.json` (sha256 `449de993f39e6f87327ee83c4806e408e97d6aaf9fbb18d15287936e656ba607`,
declared 2026-11-28 02:04:59 UTC). It was written from phase-1 data only: random positions, injected fake sources and
the nova's own images from before the reference cut. No phase-2 (post-cut nova) cache file existed before 02:05:02.88
UTC; the first one holding a nova flux was written at 02:05:19.9 UTC. An AI checker verified this order from file
times and from the cache contents (0 of 14,384 nova rows of phase 1 are after the cut). The rule also lists the hashes of the 18 code files and
of the TESS flare windows; all match.

- **Dust test.** For each time bin, F_L is the mean flux at 3.8 to 4.4 µm and F_S at 1.1 to 1.6 µm (test B); test A uses
  3.8 to 5.0 µm against 2.0 to 2.45 µm. z_dust = (F_L − K·F_S) / σ with K = 1.30 (B) or 1.25 (A). Dust is flagged
  when z_dust ≥ 5. K was meant to lie above the ratio of a hydrogen nebular continuum; the second check found that
  bound fragile (section 4.7), which does not matter for the observed ratios.
- **Detection test.** The first exposure with z ≥ 3, followed within 1.5 days by another.
- **Line test.** z_line ≥ 5 and line flux at least 10 % of the continuum, in R ≈ 40 spectra binned by time.
- **Flare-colour test (A4).** A regression of SPHEREx colours on the TESS flare signal during days 6.5 to 54.5.

**What was known before the rule.** The TESS light curve was known: it sets the reference cut and the flare windows.
The raw SPHEREx stamps of the nova after the eruption had been on disk for about 8 to 10 hours (fetched 16:11-18:29
UTC on 27 November; rule frozen 02:04:59 UTC on 28 November). No file or log shows that they were examined.

**What came after the rule.** The daily same-exposure colours, the dust-onset day, the 1-µm fade, the blackbody fits,
the nebular comparison, the line checks against simultaneous continuum and a second A4 run are post hoc. The daily
same-exposure colours, the dust-onset day and the 1-µm fade were reproduced by the second check's independent aperture
photometry. The blackbody fits, the line checks against simultaneous continuum and the second A4 run were made once,
on the pipeline photometry, and were not reproduced.

## 4. Results

Days are counted from the first analysis's fitted onset, 2025-09-15 18:51 UTC (MJD 60933.786). The corrected first
light (section 4.1) is about 23 minutes later.

![TESS and SPHEREx light curves of AT 2025xvc](files/fig1_at2025xvc_tess_spherex.png)

### 4.1 Onset (TESS)

- The last ground non-detection is ASAS-SN g > 17.43 at 2025-09-15 09:45:29 UTC (ATel 17400). The first ground
  detection is ASAS-SN g = 13.391 at 2025-09-16 06:07:03 UTC (same source). These ASAS-SN values are the first
  analysis's reading of the ATel 17400 text through ADS full-text search (27 Nov 2026); the check could confirm only
  the GOTO epoch.
- Independent photometry, r = 1.5 px: the frames at 18:57:41 to 19:11:01 UTC (mid-exposure) read 8, 4, −3, −14 and
  −1 e⁻/s (frame noise 7.1 e⁻/s). The first positive frames come at 19:14 UTC (2 to 3 σ). The 1000-s bin 19:13 to
  19:30 UTC is at 4.8 σ (15 e⁻/s, T about 17.5). The first frame at 5 σ or more is at 19:34:21 (r = 1.5 px) or 19:37:41 UTC (r = 2 px).
- **Corrected statement:** first detectable light at about 19:14 ± 10 min UTC (T about 17, M_T about −1.7). The
  extrapolated zero-flux time is 18:25 to 19:15 UTC, depending on the model.
- **What changed.** The first analysis quoted t0 = 18:51:25 UTC ± 2.4 min from the power-law fit. The check found that
  this error ignores the t0–n trade-off. On the same photometry the profile likelihood gives 18:42:51 to 18:57:59
  (1 σ). Moving the fit window end by +0.03 d moves the best t0 to 19:26:12 (n = 1.0). So TESS narrows the start of
  the eruption from 20 hours to about one hour, not to minutes.
- The onset light lies 1.0 ± 2.7″ from the bright-phase nova (19:10 to 20:00 UTC stack). No momentum dump or quality
  flag falls near the onset.

### 4.2 Light curve (TESS, corrected flux scale)

The check's flux is 7.3 % higher than the first analysis's (median ratio 1.073; 5 to 95 %: 1.061 to 1.103). All
first-analysis magnitudes must be shifted by −0.077 mag. The shape agrees to ± 2 to 4 % across the sector. Values from
`files/tess_at2025xvc_1h.csv`:

| phase | day | T | M_T | first analysis |
|---|---|---|---|---|
| pause before maximum | 0.5 to 1.4 | 12.83 to 13.09 (median 13.01) | −5.72 | T 13.05 to 13.1 |
| first maximum | 4.15 | 11.38 | −7.35 | T 11.43 |
| peak (2025-10-04, about 20:20 UTC) | 19.06 | 11.20 | −7.54 | T 11.27, M_T −7.47 |
| end of sector | 53.5 to 54 (median) | 12.76 | −5.98 | T 12.86 |

- The rise is fast for about 6 hours. A pause follows at M_T about −5.7 from day 0.5 to 1.4. Small steps follow, then
  a 3-day climb to the first maximum on day 4.15.
- Days 6 to 9.5 show oscillations with a range of 0.69 mag. The deepest dip (days 6.15 to 6.40) runs into a 5-hour
  data gap. The other dips are 0.3 to 0.5 mag.
- A broad maximum follows (days 9 to 20), then a slow decline with flares.
- Consistency with the ground (not a calibration test, because nova colours are unknown): T − g = −0.27 (ASAS-SN),
  T − o = −0.15 (ATLAS), T − L = −0.24 (GOTO), with the ground values as quoted from ATel 17400. The check could
  confirm only the GOTO epoch from the ADS abstract.
- Shafter (2026) gives, from ATLAS: peak o = 11.6 on September 29.59, decline time t2 = 56 ± 5 days, M_V,max =
  −6.86 ± 0.22, and an Fe II spectrum. Shafter's peak falls on day 13.8, inside the broad TESS maximum (days 9 to 20).
  The 0.68-mag gap between that M_V,max and the TESS peak M_T may reflect the different bands (V against T, which
  includes H-alpha) and the adopted extinction and distance; we did not reconcile them.

### 4.3 Flares in the decline (TESS)

- The first analysis listed 22 flares and 2 dips on days 6.5 to 54, with amplitudes 0.10 to 0.44 mag; 9 had
  amplitudes of 25 % or more.
- The same rule on the check's photometry gives 20 flares and 2 dips (19 flares if runs are not split at data gaps;
  the first code's comment says it splits them, the code does not).
- With a rolling-median baseline instead of the 25th percentile, the result is 10 flares and 6 dips, and none reaches
  25 %. The 25th-percentile baseline sits 5.3 % below the median.
- Event F07 (72 hours) is the light-curve maximum itself.
- All events are real brightness changes of a point source at the nova: their flux ratio between apertures of 3 and
  1.5 pixels is 1.08 to 1.35, against 1.23 for the PSF and about 4 for a background residual.
- Seven events (F06, F12, F13, F14, F20, F21, F22) coincide with changes of scattered light; the first analysis flagged
  four. F07 and F20 contain momentum dumps and 6-hour gaps.
- **Corrected statement:** 10 to 20 brightenings of about 5 to 35 % on time scales of 0.2 to 3 days. Their number and
  amplitudes depend on the baseline by up to a factor of 3. The table is `files/tess_at2025xvc_flares_vetted.csv`.

### 4.4 Candidate 3.68-hour period (TESS)

- In the decline (days 21 to 54.5), the strongest peak is at P = 0.15340 d (3.68 h) in the check's photometry (local
  S/N 21.3, rank 1, semi-amplitude 0.0046 mag). The first analysis found 0.15334 d (S/N 18.5 to 20.1). Both halves of
  the decline show it.
- It is not instrumental. 31 comparison stars on the same CCD show S/N ≤ 6.2 at this frequency. The nova's centroid
  and background show nothing. The phased pixel map is positive in all 25 pixels and follows the PSF.
- It is not a blended neighbour. Before the eruption (Sectors 96, 94, 93, 87) the semi-amplitude at this frequency is
  at most 0.21 ± 0.10 e⁻/s, against 7.3 ± 0.4 e⁻/s in the decline. Injected signals of that size are recovered.
- The phase is stable: 7 of 8 segments lie within ± 15°. The amplitude varies from 1.5 to 15.5 e⁻/s between segments.
- 48 searches on non-variable comparison stars give a maximum S/N of 18.4. The false-alarm chance against non-variable
  stars is therefore about 2 % per search or less. The nova's own light curve has flares and red noise that the
  0.25-day detrending removes only in part, which may raise it. The first analysis's null built from the nova's own
  light curve (segment-wise circular shifts) stays below 21.3 (maximum 19.6), but that null is not clean, because it
  keeps the signal.
- A control: the same code on the Galactic nova V606 Vul recovers 0.12801 d (published 0.12771 d).
- **Status:** a candidate orbital period, in the 3 to 4 hour range of cataclysmic variables. It is not confirmed: there
  is no second sector and no spectroscopy.

### 4.5 No precursor in TESS

Three-sigma limits per 1-day bin, on the corrected scale (check): Sector 96 T > 17.59; Sector 94 T > 18.53; Sector 93
T > 17.83; Sector 87 T > 18.47. Sector 96 ends at 2025-09-14 22:37:41 UTC, about 0.86 days before the first light. So
the nova was fainter than M_T about −1.1 in the last covered day. The limits are uncertain by about ± 0.5 mag
depending on the method.

These limits are too shallow to test a precursor like the one seen before the LMC nova AT 2026hnf. T > 17.59 is
about 14 e⁻/s (3σ), or about 236 µJy with an unverified TESS-to-µJy conversion (1 e⁻/s = 17.07 µJy), against about
150 µJy expected for such a precursor. The project's hnfdeep analysis of the same Sector 96 data finds its declared
test not constraining (3σ 871 µJy, set by one noisy null aperture). That analysis is a separate record of this
project on the AT 2026hnf precursor (sci:sha256:b27da32b091af97cea33538ba2d973555a3934801ecc278907b4a87aee343955; section 7).

### 4.6 SPHEREx under the frozen rule

From `files/spherex_at2025xvc_rule_results.csv` (outputs of the frozen rule):

| days | ratio_B (3.8-4.4 / 1.1-1.6 µm) | z_dust_B | dust flag | lines detected |
|---|---|---|---|---|
| 3 to 7 | 0.264 | −156.9 | no | |
| 15 to 25 | 0.439 | −142.9 | no | |
| 25 to 40 | 0.531 | −91.0 | no | Pa-β (z 6.60) |
| 40 to 54 | 0.471 | −35.0 | no | |
| 54 to 80 | 3.648 | 90.7 | **yes** | O I 1.129 µm (z 6.68) |
| 80 to 120 | 43.47 | 114.4 | **yes** | |
| 120 to 200 | 56.28 | 130.5 | **yes** | |
| 200 to 300 | 30.54 | 15.2 | **yes** (test A also: ratio 4.71, z 67.8) | Pa-α (z 9.22) |
| 300 to 420 | 26.13 | 24.0 | **yes** | Pa-β (z 5.40) |

- First detection under the rule: day 3.880. The first exposure after the eruption is at day 2.86, but its D1/D4
  samples have no reference within 3 % in wavelength, so they are never tested.
- Days 7 to 15 have no sample for test B.

### 4.7 Dust condensation (post hoc; colours from two independent photometry runs, fits from one)

Same-exposure ratios, daily medians (`files/spherex_at2025xvc_daily_ratios.csv`; pipeline photometry, then the
independent aperture photometry of the second check):

| day | F(2.4-3.8 µm) / F(0.75-1.1 µm) | 2.4-3.8 µm flux (mJy, pipeline) |
|---|---|---|
| 40 to 67 | 0.29 to 0.54 / 0.28 to 0.60 | 6.2 to 8.4 (days 60 to 67) |
| 68 | 0.62 / 0.61 | 11.6 |
| 70 | 1.05 / 1.00 | 14.9 |
| 72 | 1.68 / 1.88 | 23.5 |
| 73 | 2.76 / 2.35 | 38.8 |
| 75 | 4.12 / 3.86 | 45.6 |
| 78 | 6.69 / 6.39 | 69.5 |
| 81 | 12.0 / 10.3 | 65.1 |

- **Onset of dust:** on days 3 to 67 the daily median ratio stays between 0.23 and 0.72 (pipeline) and between 0.23
  and 0.70 (check); the highest values in both come from a single exposure on day 33. Day 68 (0.62 / 0.61) is above
  every day from 40 to 67, but only marginally in the check (0.61 against 0.60 on day 46), and it is not above day 33.
  Day 69 is above all earlier days only in the pipeline photometry (0.80; the check gives 0.696 against 0.699 on day
  33). From day 70 (1.05 / 1.00) both photometries are clearly above every earlier day. The 2.4-3.8 µm flux falls to
  6.2-8.4 mJy on days 60 to 67 and then rises (11.6 on day 68, 14.9 on day 70, 23.5 on day 72); 11.6 mJy alone is not
  unusual, since days 36 to 38 and 57 read 11.4 to 11.8 mJy while the 0.75-1.1 µm light was brighter. The project's
  estimate of the condensation time is t_cond about 67.5 days after the onset (about 22 November 2025). The ± 1 d
  quoted by the write-up is a judgment from daily medians, not a fitted error. The D2/D5 pair has no exposure between
  days 55.9 and 72.95; the D1/D4 pair fills that gap.
- **The 0.75-1.1 µm light fades at the same time:** the pipeline median falls from 16.1 mJy (days 60 to 71, 172
  exposures) to 4.8 mJy (days 82 to 84, 15 exposures), about 1.3 mag. The check's aperture photometry shows the same
  fade, 1.1 mag (113 and 11 exposures in the same windows). This may be the start of an optical dust dip. No optical
  light curve covers it: TESS ended at day 54.
- **The infrared source is at the nova.** In the second check's maps for days 80 to 120, the 3.8-4.4 µm centroid is
  (+0.03″, −0.03″) from the nova. The 2.4-3.8 µm map centroid is (+1.3″, +1.3″), about 0.3 of a 6.2″ pixel.
- **It is not hot gas.** A hydrogen nebular continuum (free-free plus free-bound) gives ratio_B 0.96 to 0.99 with the
  Gaunt factor held at 1, and up to 1.53 if the infrared Gaunt factor rises with wavelength (second check; no nebular
  value was computed for the 2.4-3.8 / 0.75-1.1 µm ratio). Optically thick free-free gives 0.51. The observed ratio_B
  is 26 to 56 after day 80. A 1000-K blackbody gives 38.
- **It is not line emission.** Before day 70, the only 3.8-4.4 / 1.1-1.6 µm ratios above 1.3 are samples on the Br-α
  line (4.03 to 4.07 µm), which the dust test excludes. The 3.8-4.4 µm continuum is smooth. That pair has no exposure
  on the onset days, though; for those days only the D4/D1 pair exists. Its rise appears at every sampled 2.4-3.8 µm
  wavelength: in four wavelength bins (2.4-2.8, 2.8-3.2, 3.2-3.6 and 3.6-3.9 µm) the medians of days 72 to 76 are 3.29,
  2.35, 5.43 and 3.41 (28, 12, 3 and 2 pipeline pairs), against 0.33 to 0.48 on days 40 to 67. So it is continuum,
  not one line.
- **Temperatures** (blackbody plus power law, `files/spherex_at2025xvc_sed_fits.csv`; pipeline photometry only, not
  reproduced; approximate): 842 K (68 % bootstrap 832 to 856 K) on days 80 to 120, L_dust about 1.5 × 10⁴ L☉;
  918 K (906 to 986 K) on days 120 to 200, L_dust about 4.3 × 10³ L☉; 708 K (661 to 750 K) on days 300 to 420. The fits for days 54 to 80 and 200 to 300 are
  poor, because those bins mix epochs of a fast-changing source.
- The 3.8-4.4 µm flux reaches 0.21 Jy (day 110.8) and is not saturated in the used samples.

### 4.8 Lines and the flare-colour test

- **Lines.** Each detection keeps a positive contrast against continuum samples taken within 0.25 days. Only Pa-α on
  days 200 to 300 is well sampled (79 pairs; median contrast 0.42). Pa-β (days 25 to 40) and O I 1.129 µm (days 54 to
  80) rest on 1 pair each, Pa-β (days 300 to 420) on 2. In the rule's injection tests, at the better of two continuum
  levels, 55 % of injected Pa-α lines, 49 % of Pa-β lines and 13 % of O I 1.129 µm lines were recovered, so a
  missing line means little.
- **Flare colours (A4): inconclusive, not a null.** Only 112 samples (D2 61, D5 51) had references, against 793 in the
  declared power test. Result: S(D5 − D2) = −1.51 ± 1.04 (p 0.359). Neither declared claim ("colour change" or
  "constant colour") can be made. The second check found the cause: the power test gave every covering exposure a
  synthetic excess and ignored the reference requirement, so its D1/D4 samples did not exist in the real test. This
  was knowable before the rule was frozen. A post-hoc run with all usable samples (n = 623) gives β_D1 = 1.00 ± 0.13
  (SPHEREx 0.75-1.1 µm tracks TESS) and S(D4 − D1) = −0.25 ± 0.17; it is still neither "change" nor "constant".

### 4.9 Quiescent counterpart

Before the eruption, SPHEREx measures 79.8 ± 3.6 µJy (D2), 49.1 ± 1.4 µJy (D3), 8.0 ± 7.9 µJy (D5) and 2.8 ± 4.2 µJy
(D6) at the nova. These sit at the 52nd to 75th percentiles of the random positions, so the counterpart is not
distinguished from the crowded LMC field. The check found that the pipeline's neighbour model (only the 20 brightest
sources per stamp) can bias absolute fluxes in crowded fields; it does not affect the excess fluxes above.

## 5. Controls and checks

**Controls.**

| control | result |
|---|---|
| SPHEREx random positions, sample z | 662,271 samples, robust std 0.84 (errors slightly conservative) |
| double-detection false rate | 0 of 440 random windows at z = 3 to 10 |
| dust test on random positions | test A: 460 bins, max z 3.58; test B: 1,398 bins, max z 4.72; none ≥ 5 |
| dust test on injected continua | flat or blue: 0 false flags; red F_ν ∝ λ^+1: 27 % (A), 79 % (B) trigger (stated in the rule) |
| line test on random positions | 9,306 bins, robust std 0.90, fraction ≥ 5: 2.1 × 10⁻⁴ |
| static emission-line star LHA 120-S 61 | 4 lines found (pass) |
| symbiotic star LHA 120-N 67 | 0 lines (fail); the second check notes it is a variable Z And-type symbiotic (arXiv:2603.06344), not a clean static control |
| Galactic nova V572 Vel | photometry equals the project's earlier census (same code basis, not independent); no dust flag, but no SPHEREx bin covers the dust epoch reported in ATel 18127 |
| Galactic bulge nova PRIME26ahygn | photometry equals the project's earlier census (same code basis, not independent); dust test A flagged at days 120-200 (ratio 60, z 114); its reddening cannot be separated (Galactic bulge), so it is not a clean positive control |
| TESS period code on V606 Vul | recovers 0.12801 d (published 0.12771 d) |

**Checks by independent AI agents, and what they changed.**

| check | date (UTC) | method | outcome |
|---|---|---|---|
| TESS check | 27 Nov 2026, 23:07-23:46 (progress log) | own cube reader, own photometry and calibration; no code of the first analysis | holds in substance; onset precision about 1 hour, not minutes; flux scale −0.077 mag; flares rule-dependent, 7 (not 4) coincide with scattered light; period candidate reproduced |
| SPHEREx write-up and check | 28 Nov 2026, 11:01-12:00 | blind order from file times; post-hoc colours, fits and line checks on the pipeline photometry; imports the pipeline's A4 code for the A4 rerun (not independent) | blind order holds; dust real; A4 inconclusive; t_cond = 67.5 ± 1 d (a judgment from daily medians) |
| SPHEREx adversarial check | 28 Nov 2026, 11:42-12:39 | stamps verified byte-identical to fresh IRSA reads (7 files); own aperture photometry; no pipeline code | dust onset confirmed independently; nebular bound up to 1.53, not 0.99 (irrelevant for observed 3.6 to 56); A4 design flaw found; lines thin except Pa-α; LHA 120-N 67 not a clean control |

The check of the TESS part also counted SPHEREx exposures of another nova, AT 2026hnf: 85 fall between the last
ground non-detection and discovery. The hnfdeep record (sci:sha256:b27da32b091af97cea33538ba2d973555a3934801ecc278907b4a87aee343955) gives 114 for days -5 to 0, a longer window.

A later project audit (3 December 2026) of stale TESS cube metadata found this analysis unaffected: it read no
Sector 110 data, and the check's cube reader takes the frame count from each cube header.

## 6. Limitations

- The onset time depends on how faint light is extracted. The ± 10 min applies to the first detectable light; the
  extrapolated zero-flux time is uncertain by about an hour.
- M_T has a systematic error of ± 0.16 mag from extinction and distance.
- The ground times and magnitudes, including the ASAS-SN non-detection and first detection that set the 20-hour
  window, are quotes from ATel 17400 as read by the first analysis. The check verified only the GOTO epoch.
- The flare catalogue depends on the baseline; treat it as a description of variability, not a fixed list.
- The 3.68-hour period is a single-sector candidate with a false-alarm chance of about 2 % against non-variable stars;
  the nova's own red noise may raise it.
- t_cond, the dust temperatures and the 1-µm fade are post hoc; none comes from a frozen rule. t_cond and the 1-µm
  fade rest on two independent photometry runs; the dust temperatures rest on the pipeline photometry only. The ± 1 d
  on t_cond is a judgment, and in the check photometry the ratio is clearly above its earlier range only from day 70.
  The blackbody fits are approximate, and the fade's depth in the optical is unknown.
- The SPHEREx raw stamps were on disk for about 8 to 10 hours before the rule was frozen. No file shows that they were
  examined, but this cannot be proven from files.
- The line detections other than Pa-α rest on one or two near-simultaneous pairs.
- The TESS precursor limits cannot test a precursor like that of AT 2026hnf (section 4.5).
- We did not check the exact relation between t2 and t_cond in other novae. Shafter's t2 is counted from the ATLAS
  peak (September 29.59, day 13.8 here), so the 2-mag point falls near day 70 ± 5. That is near the dust onset (day
  67.5) and within the 1-µm fade (days 68 to 84). The dust dip may have shortened t2, so the t_cond–t2 comparison may
  be partly circular.

## 7. What is new and what is not

**Prior reports on AT 2025xvc.** The GOTO discovery (ATel 17400, with ASAS-SN and ATLAS points), the TNS discovery and
MeerLICHT classification reports, and Shafter (2026, ApJS 286, 31), which gives the ATLAS peak, t2 and class. The
lane and its checks searched ADS full text and arXiv on 27 and 28 November 2026 and found no TESS or SPHEREx study of
this nova, and no TESS paper on any Magellanic Cloud nova. For this record we searched the local copy of arXiv
metadata (titles, abstracts and comments; newest entries dated 3 December 2026) on 7 December 2026 at 09:56 UTC for
"2025xvc", "GOTO25hfy", "LMCN 2025" and "2025-09a": no hit. A search for abstracts with SPHEREx and nova, or TESS with
Magellanic and nova, found only Galactic SPHEREx nova work (arXiv:2602.07129, 2603.12991) and five papers on other subjects. A paper
in preparation by the discovery teams remains possible.

**Prior art that lowers the novelty.**
- TESS has followed Galactic nova eruptions: V606 Vul (Sokolovsky et al., arXiv:2311.04903), the rise of PGIR22akgylf
  with periodic variations (arXiv:2606.12532), post-eruption variability of V1405 Cas, V1716 Sco and V1674 Her
  (arXiv:2511.06399; A&A 708, A352, 2026), the orbital period of V1674 Her from TESS (arXiv:2310.02220; BAAA 65, 60)
  and new orbital periods of classical novae (RNAAS 9, 213). Finding the period of a nova with TESS after its eruption
  is therefore an established method; for the 3.68-hour period, what is new here is only that the nova is
  extragalactic.
- SPHEREx has detected a Galactic nova before discovery (ATel 17601) and dust in a Galactic nova (V572 Vel, ATel
  18127), and has classified Galactic infrared transients (Karambelkar et al. 2026, arXiv:2602.07129).
- Dust has been seen in LMC novae before: LMCN 2009-05a (t2 46 d; arXiv:2508.13851, which finds that LMC novae follow
  the Galactic t_cond–t2 trend) and ASASSN-17pf (t2 > 100 d, dust about day 125; Aydi et al., arXiv:1903.09232).
  Fast LMC novae with infrared data show no dust (for example LMC 2012, arXiv:1412.6492). A Spitzer survey of novae
  in M31 found that faster novae form dust earlier (arXiv:1011.5988). AT 2025xvc (t2 = 56 ± 5 d,
  t_cond 67.5 d) lies between LMCN 2009-05a and ASASSN-17pf in t2. That is consistent with the pattern; we did not
  check the trend line. Caution: Shafter's t2 is counted from the ATLAS peak (September 29.59, day 13.8 here), so the
  2-mag point falls near day 70 ± 5. That is near the dust onset (day 67.5) and within the 1-µm fade (days 68 to 84).
  The dust dip may have shortened t2, so this comparison may be partly circular.

**What is new here, as far as we found.** The onset of an extragalactic nova caught by TESS to about an hour; its
early light curve at a known distance (pause at M_T −5.7, first maximum, peak M_T −7.54); a candidate 3.68-hour period;
and a daily-resolved dust-formation curve of an extragalactic nova at 0.75 to 5 µm with t_cond about 67.5 d. The
project described these results on its public update page on 28 November 2026 (TESS onset at 01:43 UTC, SPHEREx dust
at 12:41 UTC).

**Relation to other records of this project.**
- **SPHEREx afterglows (sci:sha256:af7bba5062929c8fa0a6f42a161dd15c00c047ac3cd1aa6fa39399e4c6032a19).** Its
  reproduction folder ships `code/mcnovae_check/cube_cut.py`, the TESS cube reader written for the TESS check of this
  nova (the same file: sha256 `63cecfe292c11c8c17471148b8304bd719c6992e5cbb9859643680c2e79c28a4`). There it is a shared
  library for TESS Sector 101 data of GRB 260302A. That record holds no data, number or figure of AT 2025xvc; it
  mentions novae only as SPHEREx work by others. This record is the nova result itself and does not repeat any of its
  results.
- **Gaia DR4 nova pre-registration (sci:sha256:15bd7dbd44cbadf433772365cc09cab6a863303f7eb639d7e1d1468b3a3d6358).** It
  summarises the AT 2026hnf precursor and does not discuss AT 2025xvc.
- **hnfdeep (sci:sha256:b27da32b091af97cea33538ba2d973555a3934801ecc278907b4a87aee343955), a separate record of this project on the AT 2026hnf
  precursor.** The same SPHEREx pipeline and rule first found that precursor; the canonical write-up
  and its frozen rule belong to hnfdeep. hnfdeep also tests AT 2025xvc for a similar precursor: SPHEREx has only one
  1.1-1.6 µm sample in its last 7 days before the eruption, and its declared TESS Sector 96 test is not constraining.
  Our per-day TESS limits (section 4.5) are a simpler test based on the scatter of daily bins; neither shows a
  precursor, and neither can exclude one like AT 2026hnf's.
- The frozen rule (`files/rule.json`) also covers AT 2026hnf, AT 2026fbz and AT 2026oyp. Their results are not part of
  this record. The lane also bounded the decline of the 2020 LMC nova LMCN 2020-11a with TESS; that is not part of
  this record either.

## 8. Files

Every file is listed with its SHA-256, computed by script (`sha256sum`) after the files were written.

| file | what it is | bytes | sha256 |
|---|---|---|---|
| `files/code/copy_files.py` | copies the project files and writes the manifest | 1577 | `1ab4b5ef89a2ad66331089a78996fabd5d78f4e23d59e93406d0e78bd56c6ba5` |
| `files/code/make_files.py` | builds the derived tables and the figure | 10099 | `33bab6dadf38433dc3d0e54b1ec8044b57628c6422eb3538fad4045f679c8c45` |
| `files/copied_files.csv` | manifest of the copies: source path and SHA-256 | 1325 | `eb917dc4378b38db36326f4cac8ff311f5026c4152abe28f49e441682cb6d1a9` |
| `files/fig1_at2025xvc_tess_spherex.png` | figure: TESS light curve, onset, SPHEREx ratios and fluxes (own, made by code/make_files.py) | 303805 | `04a1c6393a750e4273c301c90bc5c19efdd6875ff88c134309f9076aa49c515c` |
| `files/rule.json` | the frozen SPHEREx rule (copy, unchanged) | 9536 | `449de993f39e6f87327ee83c4806e408e97d6aaf9fbb18d15287936e656ba607` |
| `files/spherex_at2025xvc_daily_ratios.csv` | daily medians of both pair tables (derived) | 22791 | `239b44f0332205c69e6f19d0e853e1ebea29903a2d4ad0cb4425b6983d897a5b` |
| `files/spherex_at2025xvc_pairs_check.csv` | SPHEREx same-exposure pairs, independent aperture photometry (copy) | 779050 | `21a171e57844254c3547deddfcaf363d653c09f136c67368539179d39e4cecb8` |
| `files/spherex_at2025xvc_pairs_pipeline.csv` | SPHEREx same-exposure pairs, pipeline photometry (copy) | 163692 | `3f4b21f9221d0efc49110ea89e5345170e0a1407598cb70fd4ee3da0f85b4293` |
| `files/spherex_at2025xvc_rule_results.csv` | frozen-rule dust and line outputs per time bin (derived) | 728 | `6bc9e909bd718d967009efa9017e04058f0d71325170d756ce877b93c42f9003` |
| `files/spherex_at2025xvc_sed_fits.csv` | post-hoc blackbody plus power-law fits per time bin (derived) | 836 | `aa32066e62296c69ffcaeea9f197cd7e66ff0411f12a040a8d477d006291bc65` |
| `files/tess_at2025xvc_1h.csv` | TESS 1-h light curve on the corrected scale (copy of the check's table) | 82283 | `2beee87d0cec2e51d29eeef36c1df05a05f021627ce42b3e1b26b750900c8692` |
| `files/tess_at2025xvc_200s_rescaled.csv` | TESS 200-s light curve of the first analysis with corrected magnitudes (copy) | 2101885 | `6c3ab1f4ae929dafd2617c833a3a2e29a77c9d4089316f0210e63f3385e5ecf9` |
| `files/tess_at2025xvc_flares_vetted.csv` | flare and dip list with the check's columns (copy) | 5556 | `371acdd31b3b9909361697e69e2ecdc7d5b078d7ee9e8ecdc6a3c57970d2279e` |
| `files/tess_at2025xvc_onset_frames.csv` | TESS 200-s frames around the onset, independent photometry (derived) | 49152 | `a11721bce2689743b3fc8c27249aa56fa6076c838537fadd8ac22cd574deb06d` |

Notes on the tables:
- `tess_at2025xvc_1h.csv`: jd = JD (UTC) of the bin; F3, F2 = difference-image flux (e⁻/s) in apertures of 3 and 2
  pixels, scaled to total flux with the check's factors (T uses F3); n = frames per bin; day = days from 2025-09-15 18:51:24.5 UTC; T and M_T as in section 3.1.
- `tess_at2025xvc_200s_rescaled.csv`: the first analysis's 200-s light curve (t_bjd = BJD − 2457000, t_sc, utc, F)
  with T and M_T, and T_rescaled and M_T_rescaled shifted by the check's −0.077 mag.
- `tess_at2025xvc_onset_frames.csv`: the check's 200-s frames from 12:00 to 24:00 UTC on 15 September 2025:
  difference-image flux (e⁻/s) in radii 1.5, 2 and 3 px, eight null apertures, background, quality flags, and flux
  minus the pre-onset baseline with its z value (baselines and noise from the check's onset file).
- `tess_at2025xvc_flares_vetted.csv`: the first analysis's flare and dip list, with the check's columns (matches,
  amplitudes on both baselines, background and momentum-dump flags, aperture-ratio test).
- `spherex_at2025xvc_pairs_pipeline.csv` and `spherex_at2025xvc_pairs_check.csv`: one row per same-exposure detector
  pair, with wavelengths (µm), fluxes (µJy) and ratios. Pipeline: flux above the pre-eruption reference where one
  exists; otherwise flux minus that detector's pre-eruption median (zero where there is none, D1 and D4; the quiescent
  star is at most 80 µJy). Check: aperture flux minus the median pre-eruption aperture flux of the same detector,
  radii 3 and 2 px; rows with bad = True are not used.
- `spherex_at2025xvc_daily_ratios.csv`: daily medians of both pair files (no signal-to-noise cut).
- `spherex_at2025xvc_rule_results.csv`: dust and line outputs of the frozen rule per time bin.
- `spherex_at2025xvc_sed_fits.csv`: post-hoc fits per time bin, with a column saying which fits are quoted.
- `rule.json`: the frozen SPHEREx rule, byte-identical to the project file.
- `copied_files.csv`: the project-relative source and SHA-256 of each copied file (source and copy are identical).
- `code/make_files.py` builds the derived tables and the figure; `code/copy_files.py` makes the copies. Both take the
  project root as an argument and contain no local paths. The project's result files they read are not public; the
  tables in this record are the shared products.

## 9. Data sources and provenance

| source | used for | access |
|---|---|---|
| TESS full-frame images, Sectors 87, 93, 94, 96, 97 (MAST) | all TESS photometry | TESSCut cubes in MAST's public cloud bucket, anonymous byte-range reads, 27 Nov 2026 |
| TESS Input Catalog (MAST) | flux-scale stars (derived factors only) | MAST catalogue query, 27 Nov 2026 |
| SPHEREx L2 spectral images (IRSA) | all SPHEREx photometry | anonymous reads of IRSA's public cloud copy, 35,009 files for four novae, controls and random positions, 27 Nov 2026 16:11-18:29 UTC |
| CatWISE2020 and 2MASS (IRSA) | neighbours in the SPHEREx image fits | IRSA query, 27 Nov 2026 |
| IRSA DUST (SFD 1998 and SF11) | E(B−V) bracket | IRSA DUST service, 27 Nov 2026 |
| SIMBAD | choice of the two LMC control stars | K magnitudes and classes of LHA 120-S 61 and LHA 120-N 67, used only to choose the controls (recorded in the first analysis's code); re-query SIMBAD by name; nothing shipped |
| ATel 17400 | ground detections and limits quoted in the text | ATel 17400 text (ADS bibcode 2025ATel17400....1O) read through ADS full-text search, 27 Nov 2026 (ADS results saved 16:32 UTC, values logged 16:34 UTC by the first analysis); re-fetch at https://www.astronomerstelegram.org/?read=17400; single values only, nothing shipped |
| TNS | position of the nova for the photometry; prior reports | TNS position, discovery time and magnitude of AT 2025xvc in the first analysis's nova table (written 27 Nov 2026, 16:04 UTC); the TNS discovery and classification reports (2025TNSTR3737....1O, 2025TNSCR4516....1C) found through ADS the same day; re-fetch at https://www.wis-tns.org/object/2025xvc; single values only, nothing shipped |
| Shafter (2026) | peak, t2, class quoted in the text | journal paper (doi:10.3847/1538-4365/ae915a; arXiv:2607.23849), read 27 Nov 2026; single values only, nothing shipped |

During the SPHEREx check, a list of Gaia DR3 sources within 20″ of AT 2025xvc was made; it is not used in any number
here and is not shipped.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the analysis, the frozen rule, the checks and the writing of this record.
Four agents worked on the analysis and its checks; the last two overlapped in time. The lane agent ran the TESS
analysis and wrote the SPHEREx pipeline, which then ran on its own in a fixed order (rule first, nova photometry
second). A separate agent checked the TESS part with its own code. A third agent wrote up and checked the SPHEREx
results. A fourth agent checked that write-up adversarially with its own photometry. The TESS check and the SPHEREx
adversarial check imported no code of the work they checked and made their own photometry. The SPHEREx write-up agent
worked on the pipeline's photometry and imported the pipeline's A4 code to reproduce that test, so its colours, fits
and A4 rerun are not independent photometry. A further AI agent of the publishing hub drafted this record from their
files, separate AI agents reviewed the draft, and the hub agent applied their corrections. No person reviewed the
analysis or this record before publication. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work uses data from the TESS mission, which are public at the Mikulski Archive for Space Telescopes (MAST).
NASA's Science Mission Directorate funds the TESS mission.

The providers' standard acknowledgement texts, as used in the project's published records:
- "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics
  and Space Administration and operated by the California Institute of Technology."
- "This publication makes use of data products from the Spectro-Photometer for the History of the Universe, Epoch of
  Reionization and Ices Explorer (SPHEREx), which is a joint project of the Jet Propulsion Laboratory and the
  California Institute of Technology, and is funded by the National Aeronautics and Space Administration."
- "This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project of the
  University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology,
  funded by the National Aeronautics and Space Administration and the National Science Foundation."
- "This publication makes use of data products from the Wide-field Infrared Survey Explorer, which is a joint project
  of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of
  Technology, and NEOWISE, which is a project of the Jet Propulsion Laboratory/California Institute of Technology.
  WISE and NEOWISE are funded by the National Aeronautics and Space Administration." (CatWISE2020: Eisenhardt et al.
  2020; Marocco et al. 2021.)
- "This research has made use of the SIMBAD database, operated at CDS, Strasbourg, France" (Wenger et al. 2000).

Data sets at IRSA: SPHEREx DR1 Spectral Images (doi:10.26131/IRSA678); SPHEREx Quick Release 3 Spectral Images
(doi:10.26131/IRSA662); 2MASS All-Sky Point Source Catalog (doi:10.26131/IRSA2); CatWISE2020 Catalog
(doi:10.26131/IRSA551). The E(B−V) values come from the IRSA DUST service (Schlegel, Finkbeiner and Davis 1998;
Schlafly and Finkbeiner 2011).

Values quoted from the Astronomer's Telegram (ATel 17400; terms: https://www.astronomerstelegram.org/) and the
Transient Name Server (https://www.wis-tns.org/) are single values with attribution; no rows from them are shipped.
The hub licence notice (sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544) states how such
third-party values are handled.

## 12. References

- Aydi, E., et al., arXiv:1903.09232, March 2019 (ASASSN-17pf, LMCN 2017-11a: flaring and dust formation).
- Bisht, M. S., et al., arXiv:2508.13851, August 2025 (the dusty nova LMCN 2009-05a).
- Akeson, R., et al. 2026, ApJS 285, 67 (arXiv:2511.15823; the SPHEREx image and spectrophotometry pipeline).
- Bock, J. J., et al. 2026, ApJ 999, 139 (doi:10.3847/1538-4357/ae2be2; arXiv:2511.02985; the SPHEREx mission).
- Karambelkar, V., et al. 2026, ApJL 1000, L8 (doi:10.3847/2041-8213/ae4aa9; arXiv:2602.07129).
- Luna, G. J. M., Dobrotka, A., & Orio, M. 2026, A&A 708, A352 (doi:10.1051/0004-6361/202557972; arXiv:2511.06399;
  TESS view of post-eruption variability in the novae V1405 Cas, V1716 Sco and V1674 Her).
- Luna, G. J. M., Lima, I. J., & Orio, M. 2024, BAAA 65, 60 (arXiv:2310.02220; the orbital period of the nova V1674
  Her as observed with TESS).
- Pietrzyński, G., et al. 2019, Nature (doi:10.1038/s41586-019-0999-4; arXiv:1903.08096; LMC distance).
- Ricker, G. R., et al. 2015, JATIS (doi:10.1117/1.JATIS.1.1.014003; the TESS mission).
- Schaefer, B. E. 2025, RNAAS 9, 213 (ADS 2025RNAAS...9..213S; discovery of 6 new orbital periods for classical
  novae).
- Schlafly, E. F., & Finkbeiner, D. P. 2011, ApJ 737, 103 (doi:10.1088/0004-637X/737/2/103; arXiv:1012.4804).
- Schlegel, D. J., Finkbeiner, D. P., & Davis, M. 1998, ApJ 500, 525 (doi:10.1086/305772; arXiv:astro-ph/9710327).
- Schwarz, G. J., et al., AJ (doi:10.1088/0004-6256/149/3/95; arXiv:1412.6492, December 2014; nova LMC 2012).
- Shafter, A. W. 2026, ApJS 286, 31 (doi:10.3847/1538-4365/ae915a; arXiv:2607.23849; a century of LMC novae).
- Shafter, A. W., et al., ApJ (doi:10.1088/0004-637X/727/1/50; arXiv:1011.5988, November 2010; Spitzer survey of
  novae in M31; cited by the check for the dust-timing trend).
- Sokolovsky, K. V., et al., arXiv:2311.04903, November 2023 (TESS photometry of V606 Vul).
- Stassun et al. 2019 (TIC-8), AJ 158, 138 (doi:10.3847/1538-3881/ab3467; the TESS Input Catalog).
- Sokolovsky, K. V., et al., arXiv:2606.12532, June 2026 (TESS periodic variations during the rise of PGIR22akgylf).
- ATel 17400 (GOTO discovery of GOTO25hfy / AT 2025xvc); ATel 17601 and ATel 18127 (SPHEREx and the Galactic nova
  V572 Vel).
