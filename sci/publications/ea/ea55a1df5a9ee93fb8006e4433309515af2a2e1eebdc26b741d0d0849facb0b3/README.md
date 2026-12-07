# No significant optical excess in TESS images during 812 bursts of FRB 20220912A: 3-sigma T > 19.43 averaged over 200-s burst frames, for emission of about 4 s or longer; 63.9-h Parkes x TESS census

> **What this is.** A record of optical upper limits from TESS full-frame images (FFIs) taken while the hyperactive
> repeating fast radio burst (FRB) source FRB 20220912A was bursting, in TESS Sector 57 (October 2022), and an
> inventory of Parkes (Murriyang) radio search-mode time that coincides with TESS FFI exposures of known FRB repeaters,
> magnetars and one long-period transient.
>
> **Main result.** 812 of the 821 unique catalogued bursts fall inside 250 good 200-s FFIs. At the EVN position there is
> no significant optical excess. The stacked 3-sigma upper limit on the mean excess per burst frame is < 2.263 e/s
> (T > 19.553, nuL_nu < 2.32e42 erg/s) as computed, or < 2.519 e/s (T > 19.437, nuL_nu < 2.582e42 erg/s) when one
> artefact frame is dropped. We lead with the conservative value. Under a constant optical-to-radio fluence ratio, the
> ratio of spectral fluences is eta < 0.1042 for a 4-s flash (< 0.1096 conservative) and < 0.0651 (< 0.0685) for
> emission of about 20 s that falls inside the burst frame; longer emission is diluted (section 4.3). That eta is
> model-dependent and good only to a factor of a few.
>
> **Main caveats.** (1) Onboard cosmic-ray mitigation removes any flash confined to one 2-s read, so millisecond
> optical flashes are not constrained at all; the limits apply to emission lasting about 4 s or more, averaged over
> 200 s. Emission lasting hours is absorbed by the running baseline and is not constrained. (2) The burst frames show
> a marginal, not significant, positive mean excess: 0.86 +- 0.34 e/s (z 2.53) with the nominal error, 0.86 +- 0.47
> e/s (z 1.85) with the empirical error scale. Empirical p-values are 0.006 to 0.04 against three nulls, before about
> 12 statistic and estimator trials. It is not a detection. (3) Deeper simultaneous limits on the same source already
> exist (Hiramatsu et al. 2023), and survey images without scheduled radio observations were used before to limit the
> optical-to-radio fluence ratio of a repeater (Andreoni et al. 2020, ZTF). The difference here is exact simultaneity
> with 812 catalogued bursts over about 16 days of continuous coverage, not depth.
>
> **Parkes census.** 63.9 h of Parkes search-mode time on known repeaters, magnetars and one LPT coincides with recorded
> TESS FFI exposures (including frames later flagged for quality). 49.0 h of it is public data. The other 14.9 h is
> counted only from the public index entries of files that were embargoed at the 2026-11-21 crawl; none of those data
> were downloaded or used. This is a coverage
> inventory, not a set of joint limits: only about 8 h (SGR J1555.2-5402) was searched in radio. One published Parkes
> burst, FRB 20201229E from FRB 20180301A (burst B05 of Kumar et al. 2023), falls inside a TESS Sector 33 600-s FFI
> that shows no excess (z -0.76; 3-sigma T > 17.24 per 600 s with an idealised PSF, about 16.7 to 17.0 allowing for
> PSF wings). The burst's time, fluence and TNS name were checked against Table 2 of the paper (arXiv version and
> journal page, read 2026-12-07), and the frame times against the FFI headers.
>
> **Pre-registration.** None formal. The FRB 20220912A stack was exploratory (section 3.5). The Parkes census was the
> planned test of a project idea with a rule stated in advance: drop the joint radio and optical arm if under 1 h. That
> rule was not hash-frozen, and the files do not show it was written before the crawl.

## 1. Question

Do repeating FRBs emit optical light, lasting seconds or longer, at the time of their radio bursts? TESS images a
large field continuously for about 27 days and writes a full-frame image every 200 s (600 s and 1800 s in
earlier sectors). When an active repeater lies in that field, every catalogued radio burst gets a simultaneous optical
exposure without any scheduling. FRB 20220912A was in TESS Sector 57 (camera 2, CCD 2) during its most active phase in
October 2022, when radio telescopes recorded hundreds of bursts. We ask what the TESS images say at those times, and
how much other simultaneous radio and TESS coverage of FRB repeaters and magnetars sits in the public Parkes archive.

## 2. Data

**TESS.** 6,554 calibrated 200-s FFIs of Sector 57 camera 2 CCD 2 (MAST), with frame start times from
2022-10-13 21:48:43.912 UTC to 2022-10-29 11:58:43.300 UTC; the last analysed frame ends at about 12:02 UTC. 6,548
frames are good. Two downlinks split the data into three segments (2022-10-14 17:52 to 22:55 and 2022-10-22 02:32 to
07:35 UTC). The downlink of 2022-10-10 to 10-13 removes the first catalogued bursts. No 2-min or 20-s target stamp
contains the source (nearest 2-min target TIC 252699482 at 5.57 arcmin; nearest 20-s target TIC 252724461 at
22.6 arcmin), so only FFIs are available.

**Bursts.** The project compiled 839 catalogue rows of FRB 20220912A bursts in the Sector 57 window and merged them into
821 unique bursts (cross-telescope detections of one burst and CHIME/FRB sub-bursts of one event were merged; the
fluence of a merged burst is the median over telescopes). The sources are:

- Nancay (NRT): Konijn et al. 2024, 384 rows (Zenodo 13889738).
- FAST: Zhang et al. 2023, 195 rows on 2022-10-28 (ScienceDB doi:10.57760/sciencedb.08058).
- GBT: Feng et al. 2023, 128 rows on 2022-10-24.
- CHIME/Pulsar: Abbott et al. 2026, 41 rows (the paper tabulates the first 60 of its bursts).
- CHIME/FRB Catalog 2: 32 rows.
- Stockert 32, Westerbork 10, Torun 8 rows: Ould-Boukattine et al. (OB24 in the project; Zenodo 11261763).
- ATA: Sheikh et al. 2024, 6 rows. DSA-110: Ravi et al. 2023, 2 rows. Northern Cross: Pelliciari et al. 2024, 1 row.

812 bursts fall inside FFI exposures. 9 fall in gaps: 6 on 2022-10-12 and 10-13, before the first frame, and 3 on
2022-10-22, in the downlink. The last catalogued burst in the sector is on 2022-10-28, so the end of the data loses no
burst. None of the transcribed burst times, fluences or positions is shipped (section 9).

The list is not complete. Bursts without public machine-readable arrival times were not included: the EVN bursts of
Hewitt et al. 2024 (150 bursts in two October 2022 epochs), Effelsberg bursts (used by Cook et al. 2024) and bursts
reported only in ATels (Effelsberg, Arecibo, Lovell). CHIME/Pulsar tabulates only the first 60 of its bursts. Some
comparison frames may therefore hold known bursts that were not compiled.

**Position.** The EVN localisation of Hewitt et al. 2024 (arXiv:2312.14490): 23:09:04.8988 +48:42:23.908, which falls at
FFI pixel x 645.44, y 1229.61 (0-based). The per-frame WCS spread is at most 0.13 px.

**Parkes.** The CSIRO Parkes Pulsar Data Archive (PPDA; Toomey et al. 2025) index of search-mode files, crawled on
2026-11-21 for MJD 58320 to 61368 (432,590 files). Only index metadata (file names, times, pointing, frequency and the
embargo flag) was used to compute hours. No embargoed data content was read or downloaded.

**FRB 20180301A burst B05.** Kumar et al. 2023 (MNRAS 526, 3652; arXiv:2304.01763), Table 2: B05 = FRB 20201229E, with an
arrival time of MJD 59212.57645719 (the table's footnote: "Time of arrival in Barycentric Dynamical Time (TDB) at
ν = ∞") and a fluence of 2.4(3) Jy ms, as transcribed by the project's checker and checked against the paper for this
record (section 4.5). TESS Sector 33 600-s FFIs of camera 1 CCD 1, within +-1 day of the burst (339 frames).

## 3. Methods

### 3.1 Burst times and burst frames

- Catalogue times were converted to UTC at the geocentre at infinite frequency, then to arrival at TESS:
  t_TESS = t(TDB) - r_TESS . s / c, with the TESS position from JPL Horizons vectors (target -95). The Earth-TESS term
  projected on the source is only -0.138 to +0.143 s in Sector 57 (all 821 bursts; -0.138 to +0.122 s for the 812 in
  the data).
- A frame is a burst frame if it overlaps +-2 s around any burst's TESS arrival time. A burst within 2 s of a frame
  edge marks both frames (18 bursts do). This gives 250 good burst frames, 245 of them containing a burst's nominal time.
  They hold 3.32 bursts and 33.0 Jy ms of catalogued radio fluence per frame on average.
- The 6,298 good frames that are not burst frames form the comparison set. They are not burst-free: the source was
  hyperactive and most bursts were not observed by any radio telescope.

### 3.2 Photometry

- Difference images against a local reference (per-pixel median of good non-burst frames within +-0.25 d, same data
  segment), with a robust plane removed. A running baseline and a 1.4826 x MAD noise come from non-burst frames within
  +-0.1 d. Burst frames never enter the reference, baseline or noise.
- **Primary estimator (w).** A weighted linear fit over a 9 x 9 pixel box of the PSF, a constant and the two gradients
  of the reference image, with weights 1/sigma_pix^2 from the non-burst frames. It was introduced because a T = 6.83
  star 4.2 px away injects pointing-jitter noise into a plain PSF-weighted flux. Median per-frame sigma 5.41 e/s, i.e.
  a per-frame 3-sigma limit of T 17.41.
- **Calibration of w.** Real-star PSF templates (3 field stars, T 8.6 to 10.5, sub-pixel phase within 0.16 px of the
  target) were injected into 600 non-burst frames and the pipeline rerun. The aperture correction is 1.039 (median;
  1.034 to 1.0775 across the three templates). At 30 e/s (T 16.75) an injected source is recovered at >= 3 sigma in
  96.8 to 98.2% of frames.
- **Cross-check estimator (p).** The PSF-weighted flux of the project's standard FFI light-curve code, with a TIC-based
  aperture correction of 0.953 (7 stars).
- **Units.** T = 20.44 - 2.5 log10(F / (e/s)). F_nu(T = 0) = 2583 Jy (Jayaraman et al. 2024), so 1 e/s = 17.22 uJy
  (the project's notes say 17.18; the code computes 17.22). nu = c / 786.5 nm = 3.81e14 Hz. D_L = 361.25 Mpc (Planck18,
  z 0.0771). Luminosities are nu F_nu 4 pi D_L^2 with no k-correction.

### 3.3 Stack, nulls and limits

- **Statistics on the 250 burst frames:** mean SNR, inverse-variance-weighted (IVW) mean excess, a fluence-weighted
  slope (frame excess against the summed radio fluence in the frame), the maximum single-frame SNR, and KS and
  Mann-Whitney tests against the non-burst frames.
- **Nulls.** (a) Lag null: the burst-frame set shifted by k = +-6 to +-400 frames (790 lags). (b) Treatment-matched
  lags: 80 shifted sets, each also excluded from the reference and baseline, with the photometry redone. (c) Random
  positions: 100 positions in the same pixel rows, with the true burst frames.
- **Stacked limit.** UL = max(IVW mean, 0) + 3 x (IVW error x 1.366). The factor 1.366 is the standard deviation of
  the IVW z over the 100 random positions, the largest of the three null scatters (lag null 0.979, treatment-matched
  1.179). This "empirical error scale" is used for every stacked limit and for every z labelled "empirical". It was
  derived for the full 250-frame set. The z values of subsets of frames (sessions, telescopes) and of the slope are
  nominal; where it matters, the empirical value (nominal z / 1.366, or / 1.210 for the slope) is given beside it.
- **Per-burst limits.** Per burst, the frame flux (summed over both frames for a straddler) plus 3 sigma, with sigma
  inflated by the non-burst std/MAD ratio, 1.0398 (computed over frames with |z| < 6; 1.0425 with all frames).
- **Fluence and eta.** A flash of n 2-s reads inside one 20-s cosmic-ray-mitigation group keeps (n-1)/n of its charge.
  For a 4-s flash (n = 2) the optical fluence is S = F x (158.4 s / 0.99) x 2. For emission of about 20 s that falls
  inside the burst frame, the frame excess is the 200-s average and S = F x 200 s; longer emission is diluted
  (section 4.3). The fluence ratio eta = S_opt / S_radio comes from the 3-sigma upper limit of the fluence-weighted
  slope (error scaled by 1.210, the random-position scatter of the slope z), converted with the same factors. This
  assumes every burst has the same eta.
- **What eta is.** eta is the ratio of optical to radio spectral fluence (Jy ms / Jy ms): optical at 786.5 nm, radio
  as reported by each telescope (CHIME and the Northern Cross at 400 to 800 MHz, the other telescopes between about
  0.9 and 2.3 GHz; in practice the Stockert values at 1381 MHz dominate, section 4.3). It is not the band-integrated
  energy ratio used in X-ray work (for example eta_x/r of Cook et al. 2024).
- **Rounding.** Upper limits on eta are rounded up at the 4th decimal. Other values are rounded to the precision shown;
  the unrounded values are in `files/s57_stack_variants.json`.

### 3.4 Parkes x TESS coverage and B05

- **Coverage.** For each target (a literature list of established FRB repeaters, magnetars and long-period transients,
  plus FRB 20180301A, which a check found missing), the union of PPDA search-mode file intervals with pointings within
  max(beam half-width at the band centre, the target's error radius) was intersected with the union of real TESS FFI
  exposure intervals (from the FFI files on MAST, spacecraft clock) for every sector in which the target was on a
  science pixel (from a real FFI WCS). Public and embargoed files were counted separately. Calibration scans were
  excluded. Hours count every recorded FFI exposure, including frames later flagged for quality (for example stray
  light), so usable coverage is lower; the per-frame quality of these hours was not tallied.
- **20-s stamps.** Every SPOC 20-s target pixel file within 1 degree and every 2-min file within 0.5 degree of each
  target, in all 18 target-sectors, was tested with its exact stamp geometry.
- **B05.** The barycentric arrival time was converted to Parkes topocentric UTC (correction 466.2 s), giving
  2020-12-29 13:41:10.5 UTC, which falls 122.6 s after the start of TESS frame tess2020364133909-s0033-1-1-0203
  (13:39:07.898 to 13:49:07.878 UTC, spacecraft clock, quality flag 0). Forced photometry: a 3 x 3 pixel box at the WCS
  position minus a median annulus (5 to 9 px), over the 339 FFIs within +-1 d; robust z of the burst frame against the
  good frames; a Gaussian PSF (sigma 0.75 px) injected into the burst frame gives the box fraction (0.937).

### 3.5 What was decided when

Nothing in the FRB 20220912A analysis was pre-registered. The project chose the estimators, the statistics and the
burst-frame window while doing
the analysis; its files do not record whether that happened before or after the burst-frame stack was first seen.
About 6 statistics with 2 estimators were tried (about 12 trials), and the project's own verdict, written before the
adversarial check, was that the excess does not survive those trials. The artefact-frame variants of section 4.1 were
computed after the result was known; they are reported as sensitivity checks, and the record leads with the more
conservative limit.

The Parkes census was run as the planned "cheapest decisive test" of an idea in the project's catalogue of ideas. That
idea stated a rule: count simultaneous Parkes and TESS hours on known FRB repeaters, magnetars and LPTs, and drop the
joint radio and optical ("tier A") arm if they come to under 1 h. The rule was not hash-frozen, and the project's
files do not show whether it was written before the index crawl. Outcome: 63.9 h (49.0 h public) is above 1 h, so the
arm survives by the letter of the rule; but 0 h falls inside a TESS 20-s stamp, so there is no millisecond arm, and
the project's note calls the archival tier-A arm "dead".

## 4. Results

### 4.1 FRB 20220912A: no significant optical excess

| quantity (w estimator, 250 burst frames) | value |
|---|---|
| mean SNR | 0.179 |
| IVW mean excess, nominal error | 0.863 +- 0.342 e/s (z 2.53) |
| same, empirical error scale (x 1.366) | 0.863 +- 0.467 e/s (z 1.85) |
| lag null (790 lags), p for mean SNR / IVW z / slope z | 0.0063 / 0.0152 / 0.082 |
| treatment-matched lags (80), p for mean SNR / IVW z | 0.025 / 0.025 |
| random positions (100), fraction >= target for mean SNR / IVW z | 0.02 / 0.04 |
| KS p / Mann-Whitney p (assumes independent frames) | 0.032 / 0.0018 |
| maximum single-frame SNR | 3.42 (p 0.0022 single; 0.56 after 250 trials; 1 frame >= 3 sigma) |
| fluence-weighted slope | 0.0056 +- 0.0037 e/s per Jy ms (z 1.51 nominal; 1.25 empirical) |
| p estimator: IVW z (treatment-matched p) / mean SNR (p) | 1.35 (0.049) / 0.064 (0.14) |

The IVW values and the lag-null p for the IVW z were re-computed for this record and match; the other p-values are
from the project's summary file.

**Significance criterion.** We call an excess significant only if it survives the about 12 statistic and estimator
trials on the empirical (random-position) error scale. It does not: with all frames the empirical z is 1.85
(one-sided p 0.032, about 0.39 after 12 trials); without the artefact frame (below) it is 2.37 (p 0.009, about 0.11
after 12 trials). Apart from the maximum single-frame SNR, whose own correction for 250 frames gives 0.56, two
single-test p-values would pass a Bonferroni correction for 12 trials (threshold 0.0042) if taken at face value. The Mann-Whitney p of 0.0018 (about 0.02 after 12 trials) assumes independent frames, which the
nulls contradict (their scatter needs the x1.366 scale). The clipped lag-null p of 0.0025 (below; about 0.03 after
12 trials) is post hoc, because the artefact frame was identified after the data were seen, and it uses the lag
null, whose scatter (0.96) is narrower than the random-position scatter (1.366). The other p-values (0.006 to 0.04)
do not pass. The cross-check estimator shows less (z 1.35). The excess does not grow with radio fluence: the slope is
at z 1.51 nominal (1.25 empirical), and the project found a Spearman rho of -0.02 (p 0.79) between frame SNR and
radio fluence; frames with at most 2 Jy ms of radio fluence have the highest mean SNR (0.56, n = 27).

We call it a marginal hint, not a detection. We cannot tell whether it is a statistical fluctuation, an effect tied
to the Nancay observing sessions, or real. It is reported, not dismissed, because without the artefact frame it
reaches z 3.23 on the nominal error (2.37 on the empirical scale).

**The artefact frame.** One burst frame, tess2022292235844 (start 2022-10-19 23:58:43.673 UTC), sits at w-SNR -6.32
(-19.87 +- 3.15 e/s). The project's notes say its local noise is underestimated (std/MAD 1.35), and the cross-check
estimator gives it SNR -0.66. Its small sigma gives it 3.15 times the weight of a median burst frame (median sigma 5.58
e/s), so it pulls the stacked mean down. We recomputed the stack from the project's per-frame table:

| variant | IVW mean (e/s) | z nominal / empirical | 3-sigma UL (e/s) | T | F_nu (mJy, 200 s) | nuL_nu (erg/s) | eta 4 s | eta ~20 s |
|---|---|---|---|---|---|---|---|---|
| all 250 frames (as computed) | 0.863 +- 0.342 | 2.53 / 1.85 | 2.263 | 19.553 | 0.0390 | 2.32e42 | 0.1042 | 0.0651 |
| artefact frame dropped (249) | 1.111 +- 0.344 | 3.23 / 2.37 | 2.519 | 19.437 | 0.0434 | 2.582e42 | 0.1096 | 0.0685 |
| artefact frame sigma x 1.35 | 0.974 +- 0.343 | 2.84 / 2.08 | 2.378 | 19.500 | 0.0410 | 2.44e42 | 0.1066 | 0.0666 |

Without the artefact frame (a post-hoc cut) the excess is z 3.23 on the nominal error (2.37 on the empirical scale).
Against the lag null with every frame of |SNR| >= 6 clipped from both the true and the shifted sets, p = 0.0025 (790
lags; clipped null mean 0.30, standard deviation 0.96). The frames of the Nancay (NRT) sessions show the largest
share: the 135 burst frames that contain an NRT burst give 1.353 +- 0.474 e/s (z 2.86 nominal; about 2.1 on the
x1.366 scale, which was derived for the full 250-frame set). The other 115 give 0.333 +- 0.493 e/s (z 0.68 nominal;
0.49 empirical), or 0.842 +- 0.499 e/s (z 1.69 nominal; 1.23 empirical) without the artefact frame (which is not an
NRT frame). The NRT and other frames are consistent with each other (difference 0.51 +- 0.69 e/s, artefact frame
dropped). The NRT frames carry 53% of the inverse-variance weight and 64% of the weighted excess. The project's notes
had called the excess spread over sessions ("no single session dominates"). Per telescope (artefact frame dropped;
nominal z), no other set reaches z 1.4 (Stockert 1.33, GBT 1.24, CHIME/FRB 1.00, CHIME/Pulsar 0.85, FAST -0.49,
Westerbork -0.99; on the empirical scale Stockert 0.97 and GBT 0.91). The slope stays insignificant (z 1.78 nominal,
1.47 on the x1.210 slope scale; clipped-lag p 0.056). The size of the excess depends on the assumed burst-time
conventions: the shifts of section 5.4 move the all-frame IVW z between 2.18 and 2.79 (nominal; 2.53 at baseline),
mostly through the +-17 s NRT convention.

The lag profile is a broad hump over k of about -10 to +3 frames (for example IVW z 1.91 at k = -6 and 1.89 at
k = -9, against 0.85 at k = +6). Because burst frames cluster in observing sessions, a small shift puts many shifted
frames back on true burst frames, so this hump cannot tell a burst-locked component from a session-level offset.
Non-burst frames 2 to 10 min from a burst show nothing (project: mean 0.03, z 0.5).

**Stacked limits.** Both rows of the table are valid 3-sigma limits on the mean excess per 200-s burst frame. We lead
with the conservative row (artefact frame dropped): < 2.519 e/s, T > 19.437 (19.43 when rounded in the conservative
direction), F_nu < 0.0434 mJy, nuL_nu < 2.582e42 erg/s (D_L 361.25 Mpc). As a 4-s flash per burst frame the optical
fluence is < 13.9 Jy ms (< 12.5 Jy ms as computed). nu F_nu < 1.49e-13 erg/cm^2/s as computed. These limits:

- are averages over 200-s frames that hold 3.3 bursts each on average, not limits per burst;
- apply only to optical emission lasting about 4 s or more (section 6); millisecond flashes are not constrained, and
  emission lasting hours is absorbed by the running baseline (section 4.3);
- include the positive excess (the limit is max(mean, 0) + 3 sigma), so the limits stay valid if the excess is real.

![Burst-frame SNR and the lag null](files/fig_s57_stack.png)

### 4.2 Per-burst limits

For the 812 bursts in the data, the per-burst 3-sigma limit has median T > 17.25 (range 16.57 to 17.96), median
nuL_nu < 1.93e43 erg/s (200-s average), and for a 4-s flash median fluence < 104 Jy ms and energy < 6.2e45 erg. The
best per-burst ratio is eta < 0.1353 (OB24 burst B43, Stockert). These summaries are the project's, over all 812
bursts. Values per burst are in `files/s57_burst_frame_map.csv` (identifiers, frame assignments and our limits; no
times or fluences, section 9). For licence reasons that file gives frame assignments and limits only for the bursts
of catalogues confirmed under CC BY 4.0 or the MIT licence (666 of the 812 in the data; median T > 17.24, range 16.57 to
17.96); for the other 146 only identifiers, telescope and data/gap status are shipped (section 9).

### 4.3 The fluence ratio eta is model-dependent

eta < 0.1042 (4-s flash) and < 0.0651 (emission of about 20 s inside the burst frame) as computed; < 0.1096 and
< 0.0685 without the artefact frame. These come from a constant-ratio model: every burst is assumed to have the same
optical-to-radio fluence ratio. We treat them as good only to a factor of a few because:

- **The weight sits in a few bursts.** The slope weight of a frame is (summed fluence)^2 / sigma^2. The 10 heaviest
  frames carry 90.5% of it; each holds a single-dish burst of Ould-Boukattine et al. (9 Stockert, and 1 seen by both
  Torun and Westerbork). The 2 heaviest frames, both with a Stockert burst, carry 45.0%.
- **Without Stockert** (dropping the Stockert bursts' fluence), eta < 0.27 for a 4-s flash (0.2694; 0.336 without the
  artefact frame as well).
- **Radio fluences are uncertain.** For the 11 bursts seen by more than one telescope or CHIME backend, the reported
  fluences of the same burst differ by a factor 1.03 to 5.35 (max/min; median 1.88).
- **Radio bands differ.** The radio fluences come from bands between 400 MHz and about 2.3 GHz (section 3.3); in
  practice eta is relative to the Stockert fluences at 1381 MHz that carry most of the weight.
- **CRM straddle loss is not folded in.** A 4-s flash whose two reads fall in different 20-s groups is removed
  entirely, which happens for about 1 in 10 random phases. Folding it in as an average 10% loss would raise the 4-s
  eta to about 0.116 (0.122 without the artefact frame).
- **Longer emission is diluted.** A burst frame is a frame that overlaps +-2 s around a burst. Emission of duration D
  that starts at the burst spills into the next frame, which is usually not a burst frame. For D up to 200 s and a
  uniform burst phase, a fraction of about 1 - D/400 falls in the burst frame, so the 0.0651 becomes about 0.0685 at
  D = 20 s, 0.0868 at 100 s and 0.1302 at 200 s (as computed; isolated bursts assumed, so this is approximate in dense
  sessions). At 200 s this is weaker than the 4-s value. Emission lasting hours enters the +-0.1-d running baseline
  and the +-0.25-d reference and is absorbed; it is not constrained.

### 4.4 Parkes x TESS coverage census

From the PPDA index (crawl of 2026-11-21) and the real TESS FFI exposure windows, 63.9 h (63.938 h) of Parkes
search-mode time on established FRB repeaters, magnetars and one long-period transient coincides with TESS FFI
exposures of the target: repeaters 30.9 h, magnetars 31.1 h, the LPT PSR J0901-4046 1.96 h. These hours count every
recorded FFI exposure, including frames later flagged for quality (for example stray light, which the project found
at Swift J1818.0-1607 in S91 and at FRB 20240114A in S82), so usable coverage is lower; the per-frame quality of these
hours was not tallied.

- **49.0 h (49.039 h) is public data.** The largest parts are FRB 20240114A (17.195 h, S82), SGR J1555.2-5402
  (8.779 h, S39), FRB 20180301A (6.459 h, S33 and S87) and FRB 20240619D (6.063 h, S92).
- **14.9 h (14.898 h) is counted only from public index entries of files that were embargoed at the 2026-11-21 crawl:**
  1E 1547.0-5408 in S102 (8.552 h) and S103 (6.216 h), projects P1102, P1379 and P885, and 0.130 h of Swift
  J1818.0-1607 in S92 (P885). Archive-listed, embargoed as of 2026-11-21; not used. No data from these files were
  downloaded, read or used for any value in this record.
- **This is a coverage inventory, not joint limits.** Only SGR J1555.2-5402 was searched in radio, 7.995 h of PDFB4
  data (the project's lane reports no dispersed pulse at S/N >= 8 on its two clean days). TESS 200-s FFI photometry
  was run during every Sector 56-and-later Parkes window at a target (881 good frames outside stray light, 6 targets;
  2 frames at >= 3 sigma against 1.68 expected; no candidate), and at B05 (section 4.5). No target lies in a TESS 20-s
  stamp (nearest: 24.5 px from a stamp edge), so no millisecond optical constraint exists anywhere in this coverage.
  SGR J1555.2-5402 lies inside the 2-min stamp of TIC 87014482.
- **Completeness.** The first target list missed FRB 20180301A (found by the check from archive source names). Another
  35.8 h of public coincident time on 112 transient-named fields of unestablished repeater status (mostly one-off FRB
  fields) is excluded. The FRB 20180301A cone search of the live archive returns at most 10,000 records (the saved
  index holds 16,098 for that cone).
- **Supersedes an earlier figure.** 63.9 h (49.0 h public) supersedes the 57.5 h stated earlier on the project's
  public updates page (the lane's note split it as 42.6 h public); the difference is FRB 20180301A.

Per target and sector, with project IDs: `files/parkes_tess_hours.csv`. Row values are rounded to 0.001 h; the totals
come from the unrounded rows (the rounded rows sum to 63.939 h and 49.040 h).

### 4.5 FRB 20180301A burst B05 inside a TESS FFI

FRB 20180301A was on TESS silicon during 6.459 h of public Parkes data: S33 (camera 1 CCD 1; P1061, 2020-12-26 and
12-29; 5.269 h) and S87 (camera 1 CCD 4; P1328, 2024-12-18; 1.190 h). The published burst B05 = FRB 20201229E
(Kumar et al. 2023; 2.4 Jy ms) arrived at Parkes at 2020-12-29 13:41:10.5 UTC as transcribed and converted, inside
FFI tess2020364133909-s0033-1-1-0203.

- That frame shows no excess: 423.5 e/s against a median of 428.05 e/s, robust sigma 5.944 e/s, z -0.76.
- None of the 314 other frames with quality flag 0 within +-1 d reaches 3 sigma (maximum z 2.37).
- The 3 frames on each side are within -0.74 to -0.01 sigma. The frame that a naive reading of the published time as
  UTC would pick (tess2020364134909) has z -0.28. So the null does not depend on the time conversion.
- 3-sigma limit: 19.03 e/s, i.e. T > 17.24 per 600 s, with the idealised Gaussian PSF (box fraction 0.937). The check
  estimates that a real PSF with wings would make the limit 0.2 to 0.5 mag brighter (about T > 16.7 to 17.0).
  Injections of 17.8, 29.7 and 59.4 e/s into the burst frame were recovered at z 2.05, 3.93 and 8.61.
- With a radio fluence of only 2.4 Jy ms the limit gives no useful fluence ratio.
- **Checked for this record.** Table 2 of Kumar et al. 2023 lists B05 with TNS event 20201229E, TOA MJD 59212.57645719
  (footnote: "Time of arrival in Barycentric Dynamical Time (TDB) at ν = ∞") and fluence 2.4(3) Jy ms, both in the
  arXiv HTML version v2 (https://arxiv.org/html/2304.01763v2, read 2026-12-07) and on the MNRAS article page
  (https://academic.oup.com/mnras/article/526/3/3652/7280473, read 2026-12-07). These match the checker's transcription.
  The headers of the two S33 FFIs on MAST (https://archive.stsci.edu/missions/tess/ffi/s0033/, read 2026-12-07) give,
  as TSTART - BARYCORR and TSTOP - BARYCORR converted to UTC, 13:39:07.883 to 13:49:07.863 UTC for
  tess2020364133909 and a start of 13:49:07.883 UTC for tess2020364134909. These agree with the times above to 0.02 s,
  and the converted burst time falls 122.6 s after the start of the first frame. The conversion of the TDB time to
  Parkes UTC (466.2 s) is the checker's and was not redone here.

## 5. Controls and checks

### 5.1 Controls in the analysis

- Three nulls for the stack (lag, treatment-matched lag, random positions), with the largest scatter used for the
  limits.
- Injection of real-star PSF templates into 600 non-burst frames for the calibration and the recovery rate.
- Null-frame tails at the FRB position: 28 frames >= 3 sigma, 3 >= 4, 1 >= 5, 1 >= 6; 12 <= -3, 1 <= -4. The
  largest, +6.08 sigma in non-burst frame tess2022289133204, has a profile wider than the PSF (fitted sigma 3 px) and
  p-SNR 2.2; the random-position rate predicts 0.27 such frames. Another blind excess (SNR 8.4, tess2022288060524) is
  sharp and 1.44 px from the position, a particle-like hit. Neither is a candidate.
- Over 100 random positions in the same rows, frames >= 5 sigma occur at 6.8e-5 and >= 6 sigma at 4.3e-5 per frame.
- B05: three injections recovered (section 4.5).

### 5.2 Earlier checks by the project

- A numbers re-derivation for the project's unsubmitted paper draft reproduced the stack from the per-frame table
  (0.863 +- 0.342 e/s, T > 19.55).
- A skeptic check of the Parkes lane on 2026-11-21, with independent code, reproduced the first lane's 57.5 / 42.6 h
  on the lane's own target list to within 0.03 h, found the missing repeater FRB 20180301A (giving 63.9 / 49.0 h), found
  B05 inside an S33 FFI and measured it, and confirmed that no target lies in a 20-s stamp. Spot checks of the saved
  index against the live archive (7 cone and 5 date probes) found identical file sets in the 9 informative probes;
  the FRB 20180301A cone probe hit the archive's 10,000-record cap (every returned record was in the index), and two
  date probes were empty in both. The first lane's own note still
  states 57.5 / 42.6 h and that no bursts are catalogued for the other Parkes-monitored repeaters; both statements are
  superseded by the check, whose result folder is the only source of the 63.9 / 49.0 / 14.9 h and B05 values.

### 5.3 Adversarial check before publication (2026-12-07)

The publishing hub ran an adversarial check on 2026-12-07 with three lenses: re-derivation, refutation, and prior art
and licence. Its verdict was "publish with caveats".

- **Re-derivation** reproduced every headline number from the frame, burst and Parkes tables.
- **Refutation** found the artefact frame (section 4.1), which weakens the limit by about 0.1 mag, and the fragility of
  eta (section 4.3).
- **Prior art** set a TESS FFI search at another repeater, FRB 20180916B (ApJL 2022), as the main method precedent.
  The project's literature review had missed it (the project's Parkes check had cited it). The lens also stated the
  licence handling of section 9.

What it changed, against the project's earlier statements:

- "No optical emission" became "no significant optical excess", with the hint and its p-values reported.
- eta is quoted as < 0.1042 (or < 0.1096), not rounded down to "< 0.10", and is labelled model-dependent.
- The artefact frame is handled and the conservative limit (T > 19.437) is given alongside T > 19.553.
- One error convention is stated, and both z values are given.
- The Parkes sentence was rewritten: 63.9 h in all, 49.0 h public, 14.9 h counted only from index entries of
  embargoed files; a coverage inventory, not limits.
- Prior art is credited (section 7) and no "first" or "deepest" language is used.
- Values that the project's notes get wrong are corrected here: 1 e/s = 17.22 uJy (not 17.18); the data end with the
  frame starting 2022-10-29 11:58:43 UTC (not 14:42); the noise inflation 1.0398 is computed with |z| < 6 (1.0425 with
  all frames).
- Transcribed third-party columns are not shipped (section 9).

### 5.4 Re-computation for this record

The drafting agent recomputed the stack and its variants from the project's per-frame table with its own script
(`files/recompute_s57_stack.py`); all-frame values match the project's summary exactly. It also checked two systematics:

- **Aperture correction.** The record uses the median of the three injection templates (1.039). The templates give
  1.034, 1.039 and 1.0775, and the TIC-based value for the same estimator is 1.0068. Relative to the median, the
  largest template value would make the limits 0.040 mag brighter (shallower; T > 19.397 without the artefact frame)
  and the TIC value 0.034 mag fainter. The median is therefore conservative only relative to TIC.
- **Burst-time conventions.** The time scales of the FAST and GBT MJD columns and the NRT arrival-time definition
  (the Zenodo values differ from the arXiv table by about 17 s) are partly assumed. Moving the FAST or GBT bursts by
  +-69.184 s (UTC against TT/TDB) and the NRT bursts by +-17 s, singly or together, changes T by -0.047 to
  +0.058 mag and eta by less than 0.001. The same shifts move the all-frame IVW z between 2.18 and 2.79 (nominal;
  2.53 at baseline), mostly through the +-17 s NRT convention. In `s57_stack_variants.json` the rows labelled
  FAST+GBT+NRT with shift_s +1.0 or -1.0 mean all three telescopes shifted together, each by its own amount (69.184 s
  or 17 s), with that sign. The photometry was not redone for these shifts, so this is approximate. The adversarial
  check's own shift tests gave at most 0.04 mag.

## 6. Limitations

- **No millisecond constraint.** Onboard cosmic-ray mitigation (CRM) drops the brightest and faintest 2-s read per
  pixel in every 20-s group of FFIs. A flash confined to one read is removed completely; FRB-like millisecond flashes are
  invisible. "About 4 s or more" strictly means at least 2 reads in one 20-s group, which is guaranteed for flashes of
  3 reads (about 6 s) or more. No source in this record is in a 20-s stamp.
- **One frame cannot tell a 4-s flash from longer emission.** The two eta values are two model cases, not a bracket:
  flashes that straddle 20-s groups keep less charge (previous item), and emission longer than about 20 s is diluted
  across frames.
- **Duration range.** Longer emission is diluted: for duration D up to 200 s about a fraction 1 - D/400 falls in the
  burst frame (eta < 0.0868 at 100 s and < 0.1302 at 200 s, as computed). Emission lasting hours is absorbed by the
  running baseline and is not constrained.
- **Frame averages.** The stacked limit is per 200-s burst frame (3.3 bursts on average), not per burst.
- **The excess is unexplained.** The marginal NRT-session excess has no identified instrumental cause and no
  physical interpretation. The random-position null was not rerun with the artefact frame clipped, because the
  pixel data needed (about 2.3 GB) are no longer on local disk; the clipped p-value comes from the lag null only.
- **eta** rests on a constant-ratio model dominated by about 10 single-dish bursts (section 4.3).
- **Calibration.** The aperture correction spans 0.034 mag fainter (TIC) to 0.040 mag brighter (largest template)
  about the median used; burst-time conventions move T by up to about 0.06 mag in our test and the stacked z by
  2.18 to 2.79.
- **Burst list.** Not complete (section 2); some comparison frames may hold known bursts that were not compiled.
- **Parkes census.** Coverage only; it counts quality-flagged frames; the embargo split is as of 2026-11-21; the
  target list was incomplete once.
- **B05** rests on the paper's tabulated time (checked against the paper, section 4.5) and an idealised PSF.
- **Not in this record.** The project also computed single-frame limits at other repeaters (FRB 20180916B, FRB
  20121102A, FRB 20240114A, FRB 20240209A), at the DSA-110 FRBs 20220914A and 20220920A and the ASKAP FRB 20230708A,
  and at CHIME/FRB Catalog 2 one-off fields, and a joint radio and TESS test on SGR J1555.2-5402. These were not part
  of the adversarial check and are not reported here.

## 7. What is new and what is not

Known before:

- **TESS FFIs at a repeating FRB:** Tingay 2022, "A Search of TESS Full-frame Images for an Optical Counterpart of the
  Repeating FRB 20180916B", ApJL 934, L29, doi:10.3847/2041-8213/ac82e6 (single author; CC BY 4.0; journal page
  https://iopscience.iop.org/article/10.3847/2041-8213/ac82e6, read 2026-12-07). It is the closest method precedent, and
  it rules out any claim that this is the first TESS limit on a repeater. It tests the proposed association of the
  optical transient AT2020hur with FRB 20180916B using 30-min FFIs (1426-s exposures) of Sectors 18, 24 and 25, which
  cover at least six of the source's activity windows. It compares the light curve with activity windows, not with
  individual burst times, makes one photometric point per frame (no stacking), gives no numeric limiting magnitude or
  fluence ratio, and concludes that there is no strong evidence for repeated transients lasting more than about 900 s
  at AT2020hur's brightness (the abstract says about 1000 s or more). The difference here: individual catalogued burst
  times, 200-s frames, a stack over 812 bursts, a numeric limit and a model fluence ratio.
- **TESS simultaneous with an FRB, and the CRM loss:** Tingay & Yang 2019 (ApJ; arXiv:1906.09673; FRB 181228, 30-min
  FFIs, T > 16), who quantified how CRM reduces TESS sensitivity to short transients.
- **Deeper simultaneous limits on the same source:** Hiramatsu et al. 2023 (ApJL 947, L28; arXiv:2211.03974) observed 13
  bursts of FRB 20220912A simultaneously (and one with a 0.4-s delay), reaching nuL_nu <~ 1e42 erg/s with 15 to 400 s
  exposures (<~ 2e41 erg/s for the delayed one), f_opt/F_radio <~ 1e-7 per ms, and constraints down to millisecond
  timescales. Our limits (2.32e42 to 2.582e42 erg/s per 200-s frame) are weaker and do not cover millisecond flashes.
  Their data set also includes "serendipitous archival survey observations" for their 15 FRBs, which include
  FRB 20220912A. Checked in the paper (arXiv:2211.03974v2, CC BY 4.0, HTML version and source files including the
  Figure 1 timeline, https://arxiv.org/abs/2211.03974, read 2026-12-07):
  - Their 13 simultaneous bursts are 2 DSA-110 bursts (2022-10-18 and 10-25) and 11 CHIME bursts (1 on 10-20, 2 on
    10-22, 2 on 10-25, 1 on 10-30, 4 on 11-07, 1 on 11-09). Seven fall in the Sector 57 window. Five of them are in the
    TESS data: the two DSA-110 bursts are the two bursts of Ravi et al. 2023 (which they cite for them) in our list,
    with times that agree to within the precision of reading their figure (a few seconds), and the CHIME bursts of
    10-20 (about 05:23 UTC) and 10-25 (about 04:57 UTC) agree in time with CHIME/FRB Catalog 2 bursts in our list. All
    five are therefore among the 812, but the three CHIME matches were made by times read from their figure, not by
    name. The two CHIME bursts of 10-22 (about 05:11 UTC) fall in that day's TESS downlink (02:32 to 07:35 UTC), so
    they are not among the 812. The other six came after the Sector 57 data end.
  - Their archival survey data are ZTF and ATLAS forced photometry; the paper does not mention TESS.
  - Their FRB 20180301A sample (22 bursts) comes from Price et al. 2019, Luo et al. 2020, Laha et al. 2022 and
    Bhandari et al. 2022; Kumar et al. 2023 is not among the sources, so B05 is not in it.
  - Their limits were not converted to a 4-s-flash fluence ratio on our basis for this record.
- **Serendipitous survey limits on a repeater without scheduling, and an optical-to-radio fluence ratio from them:**
  Andreoni et al. 2020 (ApJL; arXiv:2005.06273; ZTF at FRB 180916.J0158+65; eta <~ 200 at 90% confidence, or <~ 3
  under a less robust rate assumption). None of their exposures coincided with a CHIME burst. The difference here is
  exact simultaneity with 812 catalogued bursts.
- **Constant-ratio stacking of FRB 20220912A bursts:** Cook et al. 2024 (arXiv:2408.11895), in X-rays, for 30 bursts.
- **Deeper optical limits on other FRB sources**, on millisecond to minute time scales, exist: for example Kilpatrick
  et al. 2021 and 2023, Niino et al. 2022, Xin et al. 2021, Trudu et al. 2023, Hanmer et al. 2025 and Dhillon et al.
  2026 (references below). They were not compared formally here.
- **Radio data:** Kumar et al. 2023 (the 46 Parkes UWL bursts of FRB 20180301A, including B05); Laha et al. 2022 (FAST and
  NICER on FRB 20180301A); Pelliciari et al. 2024 (FRB 20220912A, multi-wavelength, no optical); Toomey et al. 2025
  (the PPDA archive, no TESS cross-match).
- **The project's own earlier statements:** an earlier public web report (T > 19.55, eta < 0.10), the public updates
  page (57.5 h Parkes x TESS, now superseded; FRB 20180301A T > 17.2) and an unsubmitted paper draft. This record
  corrects them as listed in section 5.3.

Not found in the searches (local arXiv abstracts and the project's OpenAlex searches; no ADS full-text search): a TESS
analysis of FRB 20220912A (not found in abstracts; the archival survey data of Hiramatsu et al. 2023 are ZTF and
ATLAS, not TESS); optical data simultaneous with any FRB 20180301A burst; a census of Parkes x TESS transient
coverage. What may be new is therefore: the continuous stack of 812 bursts in 250 frames of one sector, the Parkes x
TESS coverage census, and the B05 limit. These novelty statements rest on abstract-level searches only.

Related records of the same project (checked on https://sciscape.io, read 2026-12-07): the published records
sci:sha256:fa6bb440ccb88076ca5ff6565c48cce710a440485f7ffd3fd55e9d8996b4adb1 (SPHEREx at FRB and magnetar burst times),
sci:sha256:49d7356e87581a998cfa85380c21f252088fe88b7252cebb5242a099802e41d0 (TESS 20-s single-read flash survey; it
leaves FRB limits from FFIs to this record) and
sci:sha256:d6d6d9349da9588cd414c9d366d5fe3843541746fa6b7d1736e426e47f32967c (GALEX millisecond flashes) and
sci:sha256:0453600ac881792489ba67cd3ac278cba5348151da99db13e5b9ed9bf055fa71 (TESS FFIs at gamma-ray burst triggers).

## 8. Files

All files in `files/` are our own computed values, our code and our figure. sha256 written by script:

| file | bytes | sha256 |
|---|---|---|
| `files/b05_s33_ffi_lc.csv` | 53843 | 8e5df9d1ac8dcac53e7de402eba26026a5bb79c4684988978db39d1fdac2e542 |
| `files/b05_s33_frame_limit.json` | 2517 | cb453d573bbac307be26dd374b361e524d8a90f81510547bd86bddb568a46e5e |
| `files/fig_s57_stack.png` | 99117 | 503d10802c93714e8615746befe9255a7e28016120853757f6fee480b6d34c12 |
| `files/make_b05_limit.py` | 2990 | 0b52c734ccaaaf55573bb353ea831b6e0ce68f2700fc8ec831848c9a6ba05ae6 |
| `files/make_figure.py` | 2982 | 8447876d1f74234a0336b7430d2fae98290ceb452225817f2baee5e01027c8bb |
| `files/make_parkes_table.py` | 3315 | 54c8f8c695cd7ed0d9a9d9a392d595a919ccca1e37d346bdf1b7326d82ca9b8e |
| `files/parkes_tess_hours.csv` | 1584 | 454fcc8dcec032c2413942bea87c315a8c9d07ac51371e29f9d7cee4cb63c63d |
| `files/project_file_hashes.csv` | 4689 | 8c1ffc90e009bc3e276927325872853a58f77acd30ff08035cf5806dbac38dc9 |
| `files/recompute_s57_stack.py` | 17323 | 7ddd4c0618a5d0e68b9be426fa75f0c3e9b2db55ff798dccb83aae4c9f09b9ad |
| `files/s57_burst_frame_map.csv` | 90918 | cacb20e273fa3b3d2bbc180b7533647b9aa68cd0dfa111f72535b14faf217969 |
| `files/NOTICE_FAST_MIT.txt` | 2073 | 96efab2a7164ef89a6caf021d014f2350e70896c6066f5667c4c0c5eda93adff |
| `files/s57_frames_w.csv` | 1028624 | b7730ad35a10ea5d5be39609f0b3664fd221f44ac5b0cccc058254ddbcf4cdb0 |
| `files/s57_lag_null_w.csv` | 32089 | ebbffa6b98941feabe7a958c09bdeab8abc85078f1181aaa12a6312cc991c0ed |
| `files/s57_stack_variants.json` | 11804 | c3943a6433687d1288b0637d9e4f92568ff512e9a9670b1b398df17bbd928163 |

- `recompute_s57_stack.py`, `make_parkes_table.py`, `make_b05_limit.py`, `make_figure.py`: the scripts that wrote the
  other files. Each takes the project's results folder as an argument; no paths are written in them. The first three
  read project files that are not shipped (listed with their sha256 in `project_file_hashes.csv`), because those hold
  transcribed burst times and fluences or archive index metadata.
- `s57_frames_w.csv`: one row per Sector 57 FFI (6,554): frame key, frame start (UTC), spacecraft-clock start and stop
  (TSTART - BARYCORR from the FFI headers, in TESS days), segment, quality, good flag, burst-frame flag, number of
  catalogued bursts, NRT flag, w-estimator flux, sigma and SNR (e/s, aperture-corrected), and p-estimator flux, sigma
  and SNR. No radio fluence.
- `s57_burst_frame_map.csv`: one row per unique burst (821): identifiers, telescopes, status (ok or gap), straddle flag,
  burst frame(s), light-time delay rounded to 0.01 s, and our per-burst 3-sigma limits (e/s, T, F_nu, nuL_nu, 4-s
  fluence, energy). CHIME/Pulsar identifiers that embed the arrival MJD were replaced by time-ordered labels
  CHIMEPSR-Abbott26-S57-01 to -41. **The shipped CSV blanks, for licence reasons (section 9), the columns `straddle`,
  `frames`, `light_time_delay_s` and the six per-burst limit columns in the 154 rows whose bursts come only from
  catalogues not under CC BY 4.0, CC0 or a permissive licence (telescopes GBT, DSA-110 and CHIME/FRB-only rows); `burst_ids`,
  `telescopes` and `status` are kept in every row. `recompute_s57_stack.py` writes these columns in full, so it does
  not regenerate the shipped file byte-identically; blanking those 154 rows of its output gives the shipped file.**
  The limit columns were blanked too because each limit is the frame flux plus 3 sigma of the burst's frame and so
  identifies the frame.
- `s57_lag_null_w.csv`: the 790-lag null, IVW z and slope z, plain and with |SNR| >= 6 frames clipped.
- `s57_stack_variants.json`: the numbers re-computed for this record in sections 4.1, 4.3 and 5.4 (stack variants,
  sessions, clipped lag null, slope weights, eta without Stockert, fluence ratios, shift tests, calibration, data
  span). The p-values of the first table of section 4.1 and the per-burst summary of section 4.2 are the project's
  (its summary file is listed in `project_file_hashes.csv`); the per-burst values are in `s57_burst_frame_map.csv`
  for the rows of CC BY 4.0 and MIT-licensed catalogues.
- `parkes_tess_hours.csv`: Parkes x TESS hours per target and sector (total, public, embargoed index-only), project IDs,
  radio-searched hours and notes.
- `b05_s33_frame_limit.json`, `b05_s33_ffi_lc.csv`: the B05 frame limit and the S33 light curve at FRB 20180301A (339
  frames; frame times as UTC MJD; z added). The burst's arrival time is not in these files.
- `fig_s57_stack.png`: the figure in section 4.1.
- `project_file_hashes.csv`: sha256 of the project files this record was built from (paths relative to the project).

## 9. Data sources and provenance

- **TESS FFIs** (NASA/MAST): Sector 57 camera 2 CCD 2 and Sector 33 camera 1 CCD 1 calibrated FFIs, public on MAST and
  in the STScI public AWS bucket. Our per-frame and stacked values are shipped.
- **Burst catalogues** (not shipped; re-fetch from the sources below). We never ship the times, fluences, positions or
  errors, nor the summed fluence per frame.
  - **Licence ruling.** The tess project's ruling (fact-check of 2026-12-07) is: treat every burst catalogue as
    identifiers-only unless its terms are read and found to be CC BY 4.0 or CC0; for the other catalogues, blank the
    per-burst time-derived columns of the shipped per-burst table (frame assignment, light-time delay, NRT flag); keep
    the frame-level aggregates (frame id, number of catalogued bursts per frame, stacked limit, T, eta), the TESS frame
    boundary times, the burst identifiers and the re-fetch pointers. On re-checking this record (2026-12-07) the project
    refined the ruling: a permissive redistribution licence (CC BY, CC0, MIT, BSD, Apache) lets the derived per-burst
    mapping ship with the licence's required notice; non-commercial, share-alike, non-exclusive or unstated terms mean
    identifiers only. Applied here as follows.
  - **Terms read on 2026-12-07, per catalogue** (rows = rows of `s57_burst_frame_map.csv`; a merged burst keeps its
    columns if at least one of its catalogues may ship, since its frame then follows from that catalogue):

    | catalogue (telescope label) | source of the rows | licence found (read 2026-12-07) | rows | per-burst columns |
    |---|---|---|---|---|
    | Konijn et al. 2024 (NRT) | Zenodo doi:10.5281/zenodo.13889738 | CC BY 4.0 (https://zenodo.org/records/13889738) | 383 + 1 merged | kept |
    | Ould-Boukattine et al. (Stockert 25m, Westerbork RT1, Torun 32m) | Zenodo doi:10.5281/zenodo.11261763 | CC BY 4.0 (https://zenodo.org/records/11261763) | 40 + 3 merged | kept |
    | Sheikh et al. 2024 (ATA) | copy of the paper's table in Zenodo 11261763 | CC BY 4.0 (Zenodo record above; paper https://arxiv.org/abs/2312.07756 also CC BY 4.0) | 4 + 2 merged | kept |
    | Abbott et al. 2026 (CHIME/Pulsar) | table in the arXiv source of arXiv:2604.09098 | CC BY 4.0 (https://arxiv.org/abs/2604.09098) | 39 + 2 merged | kept |
    | Pelliciari et al. 2024 (Northern Cross) | arXiv source of arXiv:2405.04802 | CC BY 4.0 (https://arxiv.org/abs/2405.04802) | 1 | kept |
    | Zhang et al. 2023 (FAST) | ScienceDB doi:10.57760/sciencedb.08058 | MIT licence: the landing page's embedded dataset metadata gives "license": "https://mit-license.org" (https://www.scidb.cn/detail?dataSetId=18a982901dd244f6b236bab445095e57); permissive, so shipped with the MIT notice in `files/NOTICE_FAST_MIT.txt` | 195 | kept |
    | Feng et al. 2023 (GBT) | table in the arXiv source of arXiv:2304.14671 | CC BY-NC-SA 4.0 (https://arxiv.org/abs/2304.14671) | 128 | blanked |
    | CHIME/FRB Catalog 2 (CHIME/FRB) | catalogue file from https://www.chime-frb.ca/catalogs/catalog2 | no licence stated; the page has "© CHIME/FRB Collaboration 2018–2026" and asks users to cite arXiv:2601.09399; the CANFAR archive landing page of its DOI 10.11570/25.0066 asked for a login and could not be read | 24 | blanked |
    | Ravi et al. 2023 (DSA-110) | times in arXiv:2211.09049 | arXiv non-exclusive distribution licence (https://arxiv.org/abs/2211.09049); journal version not checked | 2 | blanked |

  - **What was blanked.** In `s57_burst_frame_map.csv`, the 154 rows of the last three catalogues (146 of them among the
    812 in the data, 8 gap bursts) have `straddle`, `frames`, `light_time_delay_s` and the six per-burst limit columns
    empty; `burst_ids`, `telescopes` and `status` (in the data or in a gap) stay. The limit columns are blanked too,
    because each limit identifies its frame. `s57_frames_w.csv` is unchanged: its `nrt_burst_in_frame` flag refers
    only to the NRT bursts (CC BY 4.0), and `burst_frame` and `n_bursts` are frame-level aggregates that the ruling
    keeps. Because those aggregates count all catalogues, the frames that hold only bursts from the blanked catalogues
    can still be located at 200-s resolution; the ruling accepts this.
  - **Headline numbers.** The stack uses only frame-level columns. From the shipped `s57_frames_w.csv` (good frames
    with `burst_frame` true) the IVW excess is 0.863 +- 0.342 e/s over 250 frames and 1.111 +- 0.344 e/s over 249
    without the artefact frame, giving 3-sigma limits of 2.263 and 2.519 e/s, i.e. T > 19.553 and T > 19.437, as in
    section 4.1. eta needs the summed radio fluence per frame, which was never shipped.
  - **How a reader rebuilds the mapping.** (1) Fetch the catalogue from the pointer in the table. (2) Convert each
    burst time to TDB at the geocentre at infinite frequency, using the catalogue's stated time frame and reference
    frequency and its DM (the conventions assumed for FAST, GBT and NRT are discussed in section 5.4). (3) Correct to
    arrival at TESS: t_TESS = t - r_TESS . s / c, with TESS (target -95) vectors from JPL Horizons and the EVN position
    of section 2. (4) Express t_TESS as JD(TDB) - 2457000 and mark every frame of `s57_frames_w.csv` whose
    [`tsc_start`, `tsc_stop`] overlaps t_TESS +- 2 s; keep frames with `good` true. (5) The per-burst limit is
    max(F, 0) + 3 x 1.0398 x sigma, with F and sigma the `w_flux_e` and `w_sig_e` of the frame (for a straddler, F
    summed over both frames and sigma added in quadrature); the other limit columns follow from it with the
    conversions of section 3.2. Applied to the shipped rows, step 5 reproduced all 471 `ul3_e` values shipped at the
    first check (the CC BY 4.0 rows) to a relative 4e-6; the 195 FAST rows restored afterwards carry the project's
    values unchanged (666 rows with limits in all).
- **Position:** Hewitt et al. 2024 (arXiv:2312.14490), quoted in prose only.
- **TESS zero point:** 2583 Jy at T = 0 from Jayaraman et al. 2024 (arXiv:2308.05148, CC BY-NC-ND 4.0), quoted in
  prose only.
- **JPL Horizons:** TESS (-95) state vectors at 10-min steps, retrieved by the project on 2026-11-20 (file date); only
  our derived light-time delays are shipped.
- **TIC:** used for the cross-check aperture correction and for vetting; no TIC rows are shipped (they carry Gaia DR2
  values). SkyBoT (IMCCE) and the MIT TESS target lists were used only for vetting; nothing from them is shipped.
- **CSIRO Parkes Pulsar Data Archive:** the anonymous JSON endpoint behind the CSIRO Data Access Portal's "ATNF Pulsar
  Observation Search" (https://data.csiro.au/dap/ws/v2/domains/pulsarObservations/search), crawled on 2026-11-21 for
  search-mode files with MJD 58320 to 61368. To re-fetch, query that search by position and date range, and match
  files within max(beam half-width at the band centre, the target's error radius) of each target. The target
  positions and error radii come from the project's target list, which is not shipped (for the targets here: the
  McGill magnetar catalogue for 1E 1547.0-5408, PSR J1622-4950, SGR 1935+2154 and Swift J1818.0-1607; a Swift/BAT
  GCN circular for SGR J1555.2-5402; published localisations for the FRB repeaters; Caleb et al. 2022 for PSR
  J0901-4046). Only aggregate hours per target and sector and project IDs are shipped. Not shipped: the index, file
  lists, presigned URLs and any per-file metadata of embargoed observations. The embargoed 14.9 h is counted from
  public index entries only. Licence: the archive's data are held as CSIRO Data Access Portal collections, mostly one
  per project and semester. A search of the portal's collections for each of the 11 project IDs in
  `parkes_tess_hours.csv` (P885, P1061, P1083, P1101, P1102, P1328, P1363, P1379, PX071, PX127, PX500; through
  https://data.csiro.au/dap/ws/v2/collections, read 2026-12-07) returned 1,268 collection results, all under "Creative
  Commons Attribution 4.0 International Licence", with rights statements of the form "All Rights (including
  copyright) CSIRO 2019." and, for some, access restricted until an embargo date. No separate licence for the search
  index itself was found.
- **Kumar et al. 2023** (MNRAS; arXiv:2304.01763, arXiv licence nonexclusive-distrib; the journal page states "This
  article is published and distributed under the terms of the Oxford University Press, Standard Journals Publication
  Model", https://academic.oup.com/mnras/article/526/3/3652/7280473, read 2026-12-07): the B05 arrival time, fluence
  and TNS name are quoted in prose only.
- **Hiramatsu et al. 2023** (arXiv:2211.03974, CC BY 4.0): comparison values quoted in prose.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the burst compilation, the TESS photometry and statistics, the Parkes
archive crawl and join, the skeptic check of the Parkes lane, the adversarial check of 2026-12-07, the re-computation
in this record, and the writing. The Parkes skeptic check (with its own code) and the three lenses of the
2026-12-07 check were separate AI agent runs from the analyses they checked. The project's files do not record which
model ran the analysis. This record was drafted by an AI agent of the publishing hub (Claude Code, model
claude-opus-5-5) from the project's notes and result files. No person reviewed the analysis, the checks or this record before publication.
The publishing hub signs and publishes this record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **TESS and MAST.** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555." (text as given in the hub licence notice cited below)
- **JPL Horizons.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 20. Horizons System.
  https://ssd.jpl.nasa.gov".
- **CSIRO Parkes (Murriyang).** Index metadata of the Parkes Pulsar Data Archive (CSIRO Data Access Portal) was used.
  Acknowledgement, in the wording of the ATNF publication page
  (https://www.atnf.csiro.au/resources/publications/atnf-publication-acknowledgement-statements/, dated 11 November
  2024, read 2026-12-07): "Murriyang, CSIRO’s Parkes radio telescope, is part of the Australia Telescope National
  Facility (https://ror.org/05qajvd42) which is funded by the Australian Government for operation as a National
  Facility managed by CSIRO." "We acknowledge the Wiradjuri people as the Traditional Owners of the Observatory site."
  For archived data, the page's sentence reads: "This paper includes archived data obtained through the Parkes Pulsar
  Data archive on the CSIRO Data Access Portal (http://data.csiro.au)." Here only the archive's index metadata was
  used, not the data files. Collection licence: CC BY 4.0 (section 9).
- **CHIME/FRB Catalog 2.** The catalogue page (https://www.chime-frb.ca/catalogs/catalog2, read 2026-12-07) states no
  licence and says: "This data is provided by the CHIME/FRB Collaboration. When using this data, please cite the paper
  listed here." (CHIME/FRB Collaboration 2026, arXiv:2601.09399). Its burst rows are identifiers-only here (section 9).
- **CHIME/Pulsar.** Abbott et al. 2026 (arXiv:2604.09098, CC BY 4.0, https://arxiv.org/abs/2604.09098, read
  2026-12-07); no other terms or acknowledgement text were found for the table.
- **Zenodo deposits.** Konijn et al. 2024 (doi:10.5281/zenodo.13889738) and Ould-Boukattine et al.
  (doi:10.5281/zenodo.11261763): both CC BY 4.0 on the record pages (read 2026-12-07 for the licence field); credited
  here by citation.
- **ScienceDB.** Zhang et al. 2023, doi:10.57760/sciencedb.08058, Science Data Bank: licence MIT in the landing page's
  dataset metadata (read 2026-12-07); its per-burst rows are shipped under that licence, with its notice in
  `files/NOTICE_FAST_MIT.txt` (section 9).
- **Other burst catalogues and papers.** Feng et al. 2023 (arXiv version CC BY-NC-SA 4.0); Sheikh et al. 2024 and
  Pelliciari et al. 2024 (CC BY 4.0); Ravi et al. 2023 (arXiv non-exclusive distribution licence); Kumar et al. 2023
  (MNRAS, OUP Standard Journals Publication Model); arXiv licences read 2026-12-07 on the abstract pages. Hewitt
  et al. 2024 (position quoted in prose; arXiv non-exclusive distribution licence per the arXiv metadata). References
  below.
- **SkyBoT.** Used for vetting only; nothing shipped. Its page (https://ssp.imcce.fr/webservices/skybot/, read
  2026-12-07) asks for the acknowledgement "This research has made use of LTE SkyBoT VO tool", given here, or a
  citation of Berthier et al. 2006 (ASP Conf. Ser. 351, 367); it states no licence.
- **MIT TESS target lists.** Used for vetting only; nothing shipped. The page
  (https://tess.mit.edu/observations/target-lists/, read 2026-12-07) states no licence, terms or acknowledgement
  request.
- **TIC:** used for calibration and vetting only; nothing shipped.
- **arXiv** metadata and **OpenAlex** were used for the literature search.

The terms of Gaia (TIC), JPL and AAS journals, as reviewed by the publishing hub, are in the licence notice
sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. CSIRO, Zenodo, ScienceDB, CHIME and the
other journal tables are not covered there; their terms as read on 2026-12-07 are given above and in section 9. Only
identifiers and our own computed values from them are shipped, and per-burst frame assignments only for the
catalogues under CC BY 4.0 or the MIT licence (FAST; notice in `files/NOTICE_FAST_MIT.txt`).

## 12. References

- Abbott, T. C., et al. 2026, arXiv:2604.09098 (CHIME monitoring of FRB 20220912A).
- Andreoni, I., et al. 2020, ApJL, doi:10.3847/2041-8213/ab94a5, arXiv:2005.06273 (ZTF at FRB 180916.J0158+65).
- Berthier, J., et al. 2006, ASP Conf. Ser. 351, 367 (SkyBoT).
- Caleb, M., et al. 2022, Nature Astronomy, doi:10.1038/s41550-022-01688-x, arXiv:2206.01346 (PSR J0901-4046).
- CHIME/FRB Collaboration 2026, arXiv:2601.09399 (Second CHIME/FRB Catalog).
- Cook, A. M., et al. 2024, ApJ, doi:10.3847/1538-4357/ad6a13, arXiv:2408.11895 (X-rays at 30 FRB 20220912A bursts).
- Dhillon, V. S., et al. 2026, arXiv:2611.21861 (HiPERCAM, FRB 20200120E).
- Feng, Y., et al. (arXiv 2023), ApJ, doi:10.3847/1538-4357/ad7a64, arXiv:2304.14671 (GBT, FRB 20220912A).
- Hanmer, K. Y., et al. 2025, MNRAS, doi:10.1093/mnras/staf289, arXiv:2502.10153 (MeerLICHT, FRB 20230808F).
- Hewitt, D. M., et al. 2024, arXiv:2312.14490 (EVN localisation of FRB 20220912A).
- Hiramatsu, D., et al. 2023, ApJL 947, L28, doi:10.3847/2041-8213/acae98, arXiv:2211.03974.
- Jayaraman, R., et al. 2024, arXiv:2308.05148 (TESS zero point used for F_nu).
- Kilpatrick, C. D., et al. 2021, ApJL, doi:10.3847/2041-8213/abd560, arXiv:2011.07561 (FRB 180916.J0158+65).
- Kilpatrick, C. D., et al. 2023, arXiv:2311.09316 (Gemini-N/'Alopeke, FRB 20180916B).
- Konijn, D. C., et al. 2024, MNRAS, doi:10.1093/mnras/stae2296, arXiv:2407.10155 (Nancay, FRB 20220912A).
- Kumar, P., et al. 2023, MNRAS 526, 3652, doi:10.1093/mnras/stad2969, arXiv:2304.01763 (Parkes, FRB 20180301A).
- Laha, S., et al. 2022, ApJ, doi:10.3847/1538-4357/ac63a8, arXiv:2203.07465 (FAST and NICER, FRB 20180301A).
- Niino, Y., et al. 2022, ApJ, doi:10.3847/1538-4357/ac6be8, arXiv:2204.12334 (Tomo-e Gozen, FRB 20190520B).
- Ould-Boukattine, O. S., et al., MNRAS (2025), doi:10.1093/mnras/staf1937, arXiv:2410.17024 (Stockert, Westerbork,
  Torun; FRB 20220912A).
- Pelliciari, D., et al. 2024, A&A 690, A219, doi:10.1051/0004-6361/202450271, arXiv:2405.04802.
- Ravi, V., et al. 2023, ApJL, doi:10.3847/2041-8213/acc4b6, arXiv:2211.09049 (DSA-110, host of FRB 20220912A).
- Sheikh, S. Z., et al. 2024, arXiv:2312.07756 (ATA, FRB 20220912A).
- Tingay, S. J. 2022, ApJL 934, L29, doi:10.3847/2041-8213/ac82e6 (TESS FFIs at FRB 20180916B).
- Tingay, S. J., & Yang, Y.-P. 2019, ApJ, doi:10.3847/1538-4357/ab2c6e, arXiv:1906.09673.
- Trudu, M., et al. 2023, A&A 676, A17, doi:10.1051/0004-6361/202245303, arXiv:2305.18628 (FRB 20180916B).
- Xin, L. P., et al. 2021, ApJ, doi:10.3847/1538-4357/ac1daf, arXiv:2108.06931 (GWAC, FRB 20181130B).
- Toomey, L., et al. 2025, arXiv:2511.22702 (Parkes Pulsar Data Archive).
- Zhang, Y.-K., et al. 2023, arXiv:2304.14665 (FAST, FRB 20220912A); data doi:10.57760/sciencedb.08058.
