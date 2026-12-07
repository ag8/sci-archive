# Euclid VIS self-calibration-field data show 3 stellar flares under a frozen two-exposure rule and at least 8 in all, in 4.92 million star-hours; an extrapolated 95% bound on single-exposure flare impostors from hosts fainter than I_E 27.5 is 0.026 per square degree per hour

> **Status.** This is a detection record with a derived, extrapolated upper limit. We searched the 16 visits of the
> Euclid self-calibration field (SCF) in Euclid Data Release 1 (DR1) for white-light flares on faint stars. A rule
> frozen before the real candidate list was computed finds **3 flares** (0.83-1.37 mag in a 560-s VIS exposure, on
> stars of I_E 21.7-23.2). A post-hoc criterion adds 4, and the project's independent check found 1 more real flare
> that the pixel test had lost: **at least 8 real flares** in all (0.57-1.37 mag; hosts I_E 19.2-23.2), plus one
> flare-like event that is not confirmed. The check re-measured all 8 from the detector pixels and found them real.
> None is confined to one exposure. This is expected by design: the rule requires a detection in the following short
> exposure, which selects against one-exposure flares. The analysis therefore did not use this fraction and set it to
> 1 in the bound. The informative result is that no flare reaches A >= 4 (1.75 mag).
>
> By extrapolating the measured limit on flares with A >= 4 (none seen), we bound the rate of stellar flares that
> could pose as single-exposure optical flashes: **below 0.026 per deg² per hour (95%) for hosts fainter than
> I_E 27.5** (range 0.023-0.039; Section 4.4). No monitored star is that faint, so this value is entirely an
> extrapolation: hosts at I_E 27.5-31 are assumed to flare like the I_E 17.5-26.5 point sources, and the amplitude
> distribution is extended from A >= 4 to the A >= 20.5 needed at I_E 27.5 with index 0.43, the shallow 95% end of a
> fit to the 3 tier-A flares. With no host cut the analysis's bound is 0.161.
>
> **What the check changed.** The analysis first gave 0.016 for that bound. The check showed that it used the
> detection efficiency of all injected flares rather than that of single-exposure flares, which is lower, and
> corrected the bound upward by a factor of about 1.7. The check also showed that one of the
> analysis's controls, a +12.5-sigma near-infrared (NISP Y) excess during the brightest tier-A flare (2174/84575), is
> an artefact. The frozen wording asks for a bright tier-A flare; the control is now met only by a tier-A flare on a
> faint host (5027/18865, the faintest tier-A host), not by a bright one, and also by one post-hoc flare. This record gives the corrected numbers throughout.
>
> **Main caveats.** The sample is small and the flare count above tier A is post hoc. We have no spectral types or
> distances for 7 of the 8 hosts. The impostor bound rests on three stated, unverified assumptions (Section 6).
> **Pre-registered:** the detection rule and the path for choosing its strict tier (`rule.json` written
> 2026-11-27 18:41:16 UTC, its hash logged 18:41:26 UTC); the tier itself was chosen from time-shifted and dimming
> null pairs only (2026-11-28 00:29:07 UTC), before the real list was read. The freeze rests on file times, hashes and
> the progress log; no external timestamp exists. The impostor estimator's general form was frozen in `rule.json`.
> Its upper-value construction and all of the check's corrections were chosen after the real list was read.

Written on 7 December 2026 (UTC) by an AI agent of the SCI publishing hub, from the project's write-up, check notes
and result files. The analysis and the check ran on 27-28 November 2026. No person reviewed this record.

## 1. Question

Euclid's visible imager (VIS) takes long exposures of 560.52 s. In the self-calibration field it repeats them about
every 20.7 minutes for about a day, and an 89.52-s short exposure follows most long ones at the same commanded
pointing. Two questions:

1. Can this structure give a clean sample of white-light stellar flares, despite the many cosmic rays in each long
   exposure?
2. How often could a stellar flare look like a flash confined to a single 560-s exposure? The project's separate
   Euclid optical-flash search (sci:sha256:b44654a646f3c6b7bd499fbd9ccdf018fea754ab92069b805515e8f8f6ff9102) needs this number as an impostor budget. It is not part of this record.

## 2. Data

- **Visits.** All 16 SCF visits in DR1 (Euclid observation ids 519, 2174, 2724, 3348, 4022, 5027, 5642, 6185, 6860,
  7321, 7825, 65765, 65776, 65803, 65811, 67067), starting between 2023-10-01 and 2025-05-20. Each spans 22.6-26.0 h,
  with 75-76 long and 65-72 short VIS exposures (67 and 63 in 67067); 1,206 long and 1,119 short in all. The field
  lies at Galactic latitude b = +30.3 deg (l = 94.9 deg).
- **Cadence** (headers, re-derived by the check for visits 2174 and 65803). Long exposures start every 20.72 and
  20.88 min (medians). Each short starts 14.717 min (2174) or 14.633 min (65803) after its long. The NISP Y exposure
  (87.24 s) starts 4.3 s before (2174) or 3.7 s after (65803) the VIS short, so Y is simultaneous with the short to
  about 5 s. "Same pointing" in this record means the commanded pointing: the refitted pointings of L_i and S_i
  differ by 0.3-7.5 px (up to 0.75"), so the short does not fall on exactly the same pixels.
- **Catalogues read.** 1,206 long and 1,119 short VIS calibrated-frame catalogues (987 GB) and 3,635 NISP Y/J/H
  catalogues. VIS detector quadrant images (DET) were read by byte range for the pixel tests.
- **Stars monitored.** Persistent point sources: detected in at least half of at least 10 covering long exposures.
  474,889 star-visits, or 46,792 unique point sources (0.3" match), with a median of 12 visits each. That is
  14,266,670 star long-exposures, or 4.92 x 10^6 star-hours (covered long exposures x 20.7 min). The check
  reproduced the source, visit and epoch counts.
- **Other catalogues** (host properties and the known-variable control): Gaia DR3 and its variability summary, Pan-STARRS1 DR2 mean
  photometry, CatWISE2020 (Section 9).

## 3. Methods

**Photometry.** Calibrated 7-px (0.7") aperture fluxes from the VIS catalogues. Each star's baseline is the median of
its covered long (or short) epochs. Errors are scaled by the robust scatter of the star's own epochs, and z is the
excess over baseline in units of that error.

**Detection rule** (`files/scfflare/rule.json`). A flare candidate needs:
- a clean, morphology-consistent excess in a long exposure L_i (z_L, and a flux ratio F/b over baseline);
- no detection at z >= 3 in the previous long exposure, if that started within 40 min (a rise);
- confirmation in the short exposure S_i of the same pointing, which starts 14.7 min after L_i (z_S).

A single cosmic ray cannot pass this test. Chance coincidences, such as cosmic rays or deblending errors on the same
star in both exposures, can, and they were measured with time-shifted and dimming pairs: 155.7 expected at tier B and
0.58 at tier A before the pixel test, and 0 at tier A after it (95% upper value 0.2; Section 5).

Confirmation by the next long exposure L_{i+1} was dropped before the freeze: on null pairs it was dominated by cosmic
rays. The LACosmic flag is not used as a veto.

**Pixel rule.** Each candidate is re-measured in the DET pixels: a template-fit shape test (P1) and a forced-aperture
excess against quiet reference epochs (P2), both in L_i and S_i. P1 is weak against a cosmic ray landing on a star
(pass rate 0.86-0.92), as the rule declares.

**Tiers.** Tier B (z_L 5, z_S 3, about 0.1 mag) is used only statistically. Tier A is the first step of a frozen path
whose null background after the pixel rule is at most 0.1 for the whole survey. The background comes from
time-shifted star pairs (L_i with S_{i+k}, 12 shifts with |k| = 3-8) and sign-flipped dimming pairs. The steps
(z_L, z_S, F/b) and their backgrounds were (7, 4, 1.5): 0.25, fails; (7, 4, 1.75): 0.17, fails; **(8, 5, 2.0): 0,
chosen** (`files/scfflare/tierA.json`).

**Freeze order.** Before the freeze, only null pairs, galaxy and compact-source samples, quiet-epoch statistics and
pixel-test calibrations were examined, on the first reduced visits. The real point-source two-exposure output was never
computed before the freeze. Times, from the progress log and file times, as verified by the check:
- `rule.json` written 2026-11-27 18:41:16 UTC and its hash recorded 18:41:26 UTC (the logged freeze time), sha256
  `73b5e6c3d07ddc8567040df51b80538b5aee8ddf562faaff070dd53ae0422c4c`;
- `tierA.json` written 2026-11-28 00:29:07 UTC from nulls only, sha256
  `06e2dfc0cc063655d09fa5f9ae8fa9dda3241b5ec9a593e534a560280b7a169c`;
- real search run at 00:33 UTC. The search code refuses to run unless `rule.json` matches its stored hash.

**Completeness.** 32,000 flares with the Davenport et al. (2014) template were injected into real point-source light
curves (half-times 30-3600 s), integrated over the true exposure windows.

**Impostor rate.** An impostor is a flare that a single-exposure flash search would see as a lone flash. It must give
at least F0 = 0.4376 Jy ms in one 560.52-s exposure (mean I_E <= 24.17), while the star stays below 0.2 x that flux in
every other exposure of four consecutive long exposures. That requires a 560-s-mean relative amplitude A = dF/F_q >= 4
(1.75 mag). The rate has two parts. The measured part covers persistent-star hosts. The extrapolated part covers hosts
too faint to be persistent: it uses point-source counts extended flat to I_E 31, and the 95% upper rate of A >= 4
flares (0 seen) extended to larger amplitudes as A^-0.43, where 0.43 is the shallow 95% end of a power-law index fitted
to the 3 tier-A flares (A 1.1-2.5). The rate is per deg² per hour of long-exposure sky time. `rule.json` froze only the
general form of this estimator (a power law fitted for A >= 1, a single-exposure fraction of 1 in the upper value).
The 95% construction above was finalized in the analysis code after the real list was read: the progress log lists
the code as a draft at 20:04:59 UTC on 27 November, and the impostor file was written at 01:47:40 UTC on 28 November,
after the real search at 00:33 UTC.

## 4. Results

### 4.1 Flares (`files/flares.csv`, Figure 1)

| set | visit/source | L_i start (UTC) | host I_E | 560-s amplitude | z_L / z_S | DET check: later exposures with z >= 3 | NISP Y (PSF, check) |
|---|---|---|---|---|---|---|---|
| tier A | 65803/48831 | 2023-10-17 11:26:07 | 23.23 | 1.37 mag | 71.4 / 5.5 | 1 | +14%, 2.7 sigma |
| tier A | 2174/84575 | 2024-06-19 09:46:33 | 21.72 | 1.30 mag | 89.8 / 10.2 | 5 | +4.8%, 2.8 sigma |
| tier A | 5027/18865 | 2024-12-01 05:15:03 | 22.96 | 0.83 mag | 37.4 / 8.7 | 3 | +28%, 5.4 sigma |
| post hoc | 3348/355014 | 2024-08-23 21:06:59 | 20.57 | 0.70 mag | 27.5 / 29.5 | 10 | +10%, 7.3 sigma |
| post hoc | 4022/178350 | 2024-09-29 04:55:56 | 20.99 | 0.57 mag | 18.5 / 8.5 | 1 | no Y at that pointing |
| post hoc | 5642/199858 | 2025-01-04 02:56:40 | 21.73 | 0.61 mag | 46.8 / 4.8 | 3 | no Y at that pointing |
| post hoc | 6860/263094 | 2025-03-11 16:07:35 | 19.22 | 0.62 mag | 23.7 / 4.4 | 0 (a second, earlier flare 41.6 min before; see below) | no Y at that pointing |
| added by check, real | 65765/19042 | 2023-10-02 03:11:17 | 20.88 | 0.70 mag | 24.9 / 7.7 | 7 | - |
| found by check, flare-like | 4022/40608 | 2024-09-28 19:02:48 | 24.16 | 0.61 mag | 10.9 / 4.7 | 2 | - |

Times are the start of L_i, cut to the second. "Later exposures" counts consecutive later exposures, at other detector
positions, with z >= 3 in the check's own pixel measurement. The check judged the earlier brightening of 6860/263094
(41.6 min before; L +89%, S +20%) a second real flare. It was not in the analysis's list, so it is not counted in the 8.

- **Tier A: 3 flares.** The null background after the pixel rule is 0 (0 of 7 catalogue-level shifted pairs passed).
  The check puts it below 0.2 (95%). The frozen criterion (at most 0.1) is therefore met by the point estimate only;
  the 95% upper value (0.2) and the analysis's galaxy-scaled estimate (about 0.4) exceed it. The three flares rise
  fast and decay over 40-60 min across 4-6 exposures. Each is seen again in later exposures at other detector
  positions, so none can be a detector artefact at one position, and each is confirmed individually.
- **Post hoc: 4 more (labelled post hoc).** The criterion asks that the pixel and catalogue excesses agree (ratio
  0.5-2) and that the wing fraction W lies in 0.25-0.5, in both L_i and S_i. At F/b >= 1.5 it gives 7 real events
  (including the 3 of tier A) against a star null of 1.2.
- **Added by the check.** 65765/19042 is a real long flare: S_{i-1} +38%, L_i +92%, S_i +32%, then +9 to +23% in the
  8 later exposures over the next 2 h. The pixel rule rejected it only because no quiet reference short exposure was
  found. 4022/40608 is flare-like but failed the post-hoc W window by 0.008. We count it as unconfirmed.
- **Energies in the 560-s exposure.** E_IE(L_i) = 4.4 x 10^32 to 9.2 x 10^33 erg x (d / 1 kpc)^2 for the 8 real
  flares (I_E band, AB flux x 2.4 x 10^14 Hz x 560.52 s; only the L_i exposure counts).
- **Hosts.** Only 6860/263094 has a Gaia DR3 parallax (Gaia DR3 1440832438272107776; 1.83 +- 0.29 mas). It lies at
  about 550 pc and about 0.28 kpc above the plane, which gives E_IE(L_i) of about 2.7 x 10^33 erg. The host of
  65765/19042 has no Gaia DR3 source within 30". Five hosts (four reported by the analysis, plus 65765/19042, whose
  colour was computed for this record) have Pan-STARRS1 i-z of 0.74-1.05. That points to roughly M3-M6 dwarfs, but
  no colour-type calibration was applied, so the types are unverified. 4022/178350 has i-z 0.30. Two tier-A hosts
  (5027/18865 and 65803/48831) have no Pan-STARRS1 or Gaia match; their stellar nature rests on point-like
  morphology and the flare light curves. The brief's check of the typing against QSOs and compact galaxies was not
  done. None of the 7 hosts reported by the analysis has NISP Y-J >= 0.4, so none is an L or T dwarf. The only host
  with a Gaia DR3 match (6860/263094) is not a Gaia DR3 known variable; the others have no Gaia DR3 match, so this
  test does not apply to them.
- **Not single-exposure.** None of the 8 real flares is confined to one exposure. This is expected by design: the rule
  requires a detection in the following short exposure, which selects against one-exposure flares. The analysis
  therefore did not use this fraction and set it to 1 in the bound. The informative result is that none reaches
  A >= 4 (1.75 mag), the smallest amplitude of a single-exposure impostor.

### 4.2 Small flares

Flares below about 25% amplitude cannot be told apart from photometric systematics at a given pointing. At tier B
the real count after the pixel rule is 91, against a null expectation of 83.2. No small-flare rate is claimed.

### 4.3 Rates (`files/scfflare/rates.csv`, `ffd.csv`, `completeness.csv`)

- Flares with 560-s-mean amplitude A >= 1 (>= 0.75 mag), completeness-weighted, from the 3 tier-A flares:
  8.5 x 10^-7 per star per long exposure (95% upper value 2.2 x 10^-6), or about 2.5 x 10^-6 per star-hour. This uses
  the analysis's completeness (with P2 assumed to pass 0.95 of quiet stars); it is not corrected for the 7.4% of
  candidates the pixel rule loses for lack of a reference epoch.
- A >= 4: 0 flares; the 95% upper limit is 4.0 x 10^-7 per star-exposure.
- No tier-A flare occurred on the 2.28 x 10^6 star-hours of hosts with I_E 23.5-26.5 (sum over `rates.csv`). The
  analysis note gives 2.6 x 10^6 star-hours for this statement; that total matches the 23.0-26.5 range, which holds
  one flare.
- Rates against spectral type and Galactic height were not measured: there are too few flares, and the hosts lack
  types and distances.

### 4.4 Impostor rate (`files/scfflare_check/impostor_rate_corrected.json`, `files/impostor_rate_ladder.csv`, Figure 2)

| quantity (hosts fainter than I_E 27.5 unless stated) | value, deg^-2 h^-1 |
|---|---|
| 95% upper value, as first computed by the analysis | 0.016 |
| **95% upper value, corrected by the check (adopted)** | **0.026** |
| range over the amplitude-weighting choice (the check's range; its lower end omits the 7.4% pixel-reference correction) | 0.023-0.039 |
| 68% upper value, corrected | 0.016 |
| 95% upper value if the host veto is complete only to I_E 26.8 | 0.038 |
| 95% upper value with no host cut (analysis value, not recomputed by the check; it includes the direct bound from 0 qualifying flares in about 49 deg² h of persistent-star sky; the check's erratum on the I_E 26.5 value, a Poisson term that double counts hosts, may also apply here) | 0.161 |
| placeholder the flash search used before this measurement | 0.05 |

The analysis used the tier-A completeness of all injected A >= 4 flares (0.581). Impostors are single-exposure flares,
for which the completeness is lower: 0.384 from the analysis's own injections, 0.364 from the check's independent
injections. The pixel rule also loses 7.4% of candidates that lack a quiet reference epoch. Both corrections together
raise the bound from 0.016 to 0.026, a factor of about 1.7. The central value of 1.9 x 10^-4 extrapolates a power law
from 3 flares (A = 1.1-2.5) to A >= 20; the check judged it not meaningful, and we do not quote it as a rate.

For hosts fainter than I_E 27.5 the measured part is zero by construction, because no monitored star is that faint
(the faintest bin of `rates.csv` is I_E 26.5-27.0). The 0.026 therefore comes entirely from the extrapolation and its
assumptions (Section 6). The first value above, 0.016, is the analysis's estimator as run: its general form was frozen,
its 95% construction was finalized after the real list was read (Section 3), and the check's corrections were also
made after the data were seen.

The project's flash search used this bound. Its SCF arm used the uncorrected 0.016; the project's check of that arm
called this moot because its candidate count was zero. Its Wide-survey arm used the corrected 0.026. The check
recommended the I_E 26.8 value (0.038) for the Wide survey, where the host veto relies on the Euclid MER catalogue;
this did not matter, because the Wide count was zero. That search found one probable one-exposure stellar flare,
W594743: a PSF-like 4.6 Jy ms brightening of a faint persistent point source, which was at most 0.07 of that flux in
the other exposures. It passed the frozen absence test, its MER host check was not possible (MER coverage of that
field was unverified), and its core carried 32 COSMIC-flagged pixels. This is the impostor class bounded here. It is
described in the project's separate record of that search (sci:sha256:b44654a646f3c6b7bd499fbd9ccdf018fea754ab92069b805515e8f8f6ff9102).

## 5. Controls and checks

**Positive controls.**
- **Injections.** Tier-A recovery of injected flares with A >= 4, when the star is covered at the peak: 0.58 (the
  check's independent injections: 0.62). For A >= 4 it is 0.44 for half-times of 30-120 s and 0.63 for 10-60 min
  (the check's reconstruction of the analysis's injections).
- **Known variables** (Gaia DR3 variability summary). RR Lyrae stars were recovered as variable in 14 of 20
  star-visits, eclipsing binaries in 34 of 53, other Gaia-classified sources in 1 of 626. The check notes that these
  are only 2 RR Lyrae stars and 4 eclipsing binaries, and one binary was recovered in 0 of 14 visits.
- **NISP Y simultaneous with S_i.** The frozen rule required at least one bright tier-A flare with a NISP Y excess
  simultaneous with S_i. The analysis claimed +12.5 sigma (aperture photometry) for 2174/84575. **The check found this
  to be an artefact.** The Y detection is extended (FWHM 7.4 px against 1.0-1.3 px when quiet) and offset by 0.19".
  PSF photometry gives +4.8% (+2.8 sigma). The control is now met only by a tier-A flare on a faint host,
  5027/18865 (I_E 22.96, the faintest tier-A host; PSF +28%, +5.4 sigma), not by a bright tier-A flare as the frozen
  wording asks. The post-hoc flare 3348/355014 also shows it (PSF +10.4%, +7.3 sigma; aperture
  agrees). The excess colours of the four flares with Y data agree with one another (dY/dVIS 0.85-1.3), cooler than a
  9,000 K blackbody.
- **Not done or only partly met:**
  - no ZTF light curves were checked, although the brief listed them as a control;
  - the frozen quiet-star pixel-rule pass control (>= 0.94) was not measured: P1 alone is 0.97, and P2 was assumed to
    be 0.95;
  - the declared nulls of COSMICPC in flare exposures against all exposures (the brief: the rate must not track
    COSMICPC across the 16 visits) and of CCD/quadrant uniformity were not reported;
  - the known-variable control was only partly met: one of the 4 eclipsing binaries was never recovered (0 of 14
    visits).

**Nulls.**
- Tier B, catalogue level: 944 time-shifted pairs over 12 shifts and 77 dimming pairs, an expected background of
  155.7; after the pixel rule, 83.2. Real tier-B events: 189 in the vetted list, 91 after the pixel rule. The progress
  log of the search gives 190 tier-B catalogue candidates.
- Time-reversed rule (confirmation by the preceding exposures): 115 at tier B against 190 forward; 1 at tier A
  against 5 forward. Flares should be rarer when reversed, and they are. But the reversed count is also below the
  forward null expectation (155.7), so the reversed variant has its own background; the comparison is qualitative
  only.
- Galaxies and compact sources (the brief: such "flares" must be about 0). At catalogue level this null failed:
  galaxies gave 379 real events against a shifted mean of 227.5 at tier B, and at tier A galaxies gave 9 against 3.4
  and compact sources 3 against 0.5. These are same-pointing excesses of extended sources. The pixel rule passes 0 of
  the 9 real tier-A galaxy events and 1 of the 3 real compact-source events. Counting time-shifted pairs too, 8
  galaxy and compact-source events pass the pixel rule. All 8 look like cosmic rays, with a pixel excess 3-30 times
  the catalogue excess. Scaled by source counts, the galaxy pass rate would predict about 0.4 star events at tier A.
  This does not affect the 3 tier-A flares, each of which decays over later exposures at other detector positions.

**Independent adversarial check.** A separate AI agent wrote its own code and did not modify the analysis's files.
- **Reproduced:** the freeze order and the rule hash; the cadence from the headers; the source counts; the tier-A
  and tier-B real, shifted and dimming counts (tier B 187 / 899 / 78 against 189 / 944 / 77; tier A 4 / 5 / 0 against
  5 / 7 / 0); the impostor arithmetic.
- **Re-measured from the DET pixels:** the 7 reported flares, with its own reader and its own position, flux, PSF and
  neighbour fits. For each it ruled out a slow mover, persistence from earlier exposures, a ghost or an edge effect.
  It measured 65765/19042 the same way (Section 4.1).
  - PSF widths: 0.93-1.08 of the star's quiet width. 5642/199858 gives 1.24, but it sits near a quadrant edge where
    its quiet epochs are just as broad.
  - Excess centroids lie within 0.08" of the star.
- **71 non-reported events re-measured:** 14 pixel-rejected events with F/b >= 1.5, 12 random pixel-rejected
  events, 6 pixel-passing events not reported, 19 events with F/b >= 4 and 20 random events with 2 <= F/b < 4 that
  reach tier-A amplitude only without the morphology and flag cuts. None of the measurable events with F/b >= 2 is a
  flare: they are cosmic rays on L_i with no S_i excess, streaks, or extended artefacts at the same pointing. 20 of
  the 71 (10 of the 19 with F/b >= 4) lay in masked or unmeasurable detector regions and could be neither confirmed
  nor excluded. None of the 71 passed the frozen tier-A rule (they failed the pixel rule or the morphology and flag
  cuts, or are below tier A), so the frozen counts are unchanged: tier A stays at 3, and the measured count of A >= 4
  flares stays at 0. Below F/b = 2, the check's descriptive classifier (whose criteria were written after looking at
  the reported flares) calls 7 further events flare-like. On inspection, the check called 65765/19042 a real flare and
  4022/40608 flare-like (Section 4.1). It called the others ambiguous, small flares at tier-B level, or variable
  stars.
- **Errata it recorded** (`files/scfflare_check/errata.json`):
  - the impostor-rate correction (Section 4.4);
  - the NISP Y artefact;
  - B_A is below 0.2, not exactly 0;
  - the lost flare 65765/19042;
  - the point-source density is about 6,480-6,650 per deg² per mag, not 7,780 (a text error; the computed rates used
    the right values);
  - the analysis's 0.147 bound for a host limit of I_E 26.5 is an artefact of a sparse subset; consistently it is
    0.026 with the analysis's completeness and 0.044 corrected;
  - the short-exposure delay and the Y-to-short offset vary by visit.
- **A finding for flash searches.** In the DET flag images, the cores of 6 of the 7 reported flares carry 6-33 pixels
  flagged COSMIC during L_i, against a median of 0-1 in the same stars' quiet long exposures (4 for the host of
  6860/263094). The catalogue flag is set for only 3 of 7. Real flares therefore get cosmic-ray flags. A flash search
  that vetoes or masks COSMIC pixels could lose real events. The mechanism is unverified. The probable flare W594743
  of the project's Wide-survey flash search also carried 32 COSMIC-flagged core pixels (Section 4.4).

## 6. Limitations

- **Small, mostly post-hoc sample.** Only 3 flares meet the frozen tier. The other 5 real ones were found by a post-hoc
  criterion or by the check.
- **Hosts.** We have no spectral types and no distances, except for 6860/263094. Rates against type and Galactic
  height, a goal of the brief, were not measured.
- **Large flares only.** Systematics at a given pointing (10-40% in both L_i and S_i) limit the method to large flares.
- **Same-pointing artefacts.** Neither the shifted nor the dimming pairs sample artefacts that repeat at one pointing
  in L_i and S_i. The check found such artefacts at tier-A amplitudes (208 real pairs reach tier-A amplitudes without
  the morphology and flag cuts; only 4 of them, the check's tier-A list, pass those cuts). Only the morphology cut
  removes them. The reported flares are not affected, because each is seen at other detector positions later.
- **Lost flares.** The pixel rule rejects candidates with no quiet reference epoch, and this hits long flares most.
  The S_i morphology test cannot pass for stars never detected in short exposures.
- **Impostor rate assumptions** (unverified):
  - stars too faint to be persistent flare like the measured I_E 17.5-26.5 point sources;
  - beyond A = 4 the amplitude distribution falls at least as fast as A^-0.43; an index of 0.8 would give 0.012;
  - point-source counts stay flat to I_E 31.
  The field is a single sightline at b = +30.3 deg. Scaling to other fields with the faint point-source density is
  unverified. For Euclid Wide-survey fields, the host veto depth (likely about I_E 26.5-27, unverified) may make 0.038
  the relevant value. The Wide-survey flash search's probable flare W594743, whose host could not be checked in MER,
  is an example of this host-veto limitation (Section 4.4). Without any host cut the analysis's 95% value is 0.161.
- **Areas.** The persistent-star area per visit, 0.50-0.76 deg², comes from a 30" occupancy grid, not exact
  coverage: about a 10% effect on rates per deg².
- **Departures and process.**
  - P2's pass rate on quiet pairs was not measured; 0.95 was assumed.
  - The ZTF control was not done.
  - After the freeze, code changes fixed bookkeeping (integer ids, a field written in the dimming tables), memory use,
    and the injection morphology for flare-only detections (this affects completeness only). The progress log states
    that none changed rule logic. Three of the six code files hashed at the freeze (`nulls_inj.py`, `search.py`,
    `reduce_visit.py`) differ from their freeze hashes for this reason. The check read the code; it did not undo the
    edits to reproduce the freeze hashes.
  - The analysis ran its light jobs under a looser memory guard than its brief set. The check judged this a process
    departure with no effect on the science.

## 7. What is new and what is not

To our knowledge this is the first sample of white-light stellar flares reported from Euclid VIS data. The project's
separate record of its Euclid flash search (sci:sha256:b44654a646f3c6b7bd499fbd9ccdf018fea754ab92069b805515e8f8f6ff9102) reports one probable flare in a single Wide-survey exposure (W594743,
Section 4.4), found after this sample. This record also gives the first bound, extrapolated from a measured limit, on
stellar-flare impostors for the project's single-exposure Euclid flash searches (the only such searches the project
knows of). Novelty was checked only by:
- the project's brief (27 November 2026), whose searches of arXiv and ADS found no Euclid flare or stellar-variability
  work; the nearest item was arXiv:2611.21896 (H-alpha activity of M7-L1 dwarfs with Euclid DR1, not flares);
- a keyword search of arXiv titles and abstracts (local arXiv metadata, newest entry dated 3 December 2026) for
  Euclid together with flares, made for this record. It found no Euclid stellar-flare paper.

Full texts were not searched, and work outside arXiv could be missed. White-light flares on faint M dwarfs and their
rates are well studied, including against Galactic height (Kowalski et al. 2009, arXiv:0906.2030; Hilton et al.
2010, arXiv:1012.0577; Webb et al. 2021, arXiv:2106.13026, with DECam in the DWF programme). Flares on faint stars
(V = 20-28) have been found in deep space-based imaging (Osten et al. 2012, arXiv:1205.1485, HST). M-dwarf flares are
the known main foreground of fast optical transient searches (Kulkarni & Rau 2006, arXiv:astro-ph/0604343; Berger et
al. 2013, arXiv:1307.5324, who also required detection in consecutive exposures). This record adds no new flare
physics. What it adds: the application of that two-exposure confirmation to Euclid's long-short exposure pairs (a
single cosmic ray cannot pass it; chance coincidences remain and were measured, Section 5); the first Euclid VIS
flare sample; and an extrapolated, assumption-dependent impostor budget for Euclid single-exposure flash searches
(Section 6).

## 8. Files

All files in `files/` hold only the project's own text, identifiers and computed values (host magnitudes and
positions are the project's medians and positions from the Euclid catalogue rows), plus a few single catalogue values
quoted in the check's errata text. None holds a Euclid, Gaia, Pan-STARRS1 or CatWISE catalogue row or column, or a
light curve (Section 9).

| file | what it is | sha256 |
|---|---|---|
| `files/flares.csv` | the 3 tier-A and 4 post-hoc flares, the real flare added by the check and the unconfirmed flare-like event it found: identifiers and own computed values (columns below); made for this record | `ed18aa6b2fbb88da5aa2c5036309a07811668a24ad78f3d00c723593da339c42` |
| `files/impostor_rate_ladder.csv` | the impostor-rate bound step by step, from the analysis's estimator as run to the corrected value, and its sensitivities; made for this record from the two impostor files | `aa62bf23479b7b1e91634c4f3506c7bb44d27cc8e4567c98cacd8e6a6c922ec4` |
| `files/fig1_flare_sample.png` | Figure 1: flare amplitude against host brightness, with the tier-A, post-hoc and impostor amplitudes | `7eb80e6d63d7a239fbf978588d23172349ff3e925d82a411c0bccbf154f69d59` |
| `files/fig2_impostor_rate.png` | Figure 2: the impostor-rate bound as first computed, as corrected, and its sensitivities | `89eea334fae730fb3632bbae2a017c6034a05ce0020bc4a7b378df30ce4b359e` |
| `files/scfflare/rule.json` | the frozen rule, verbatim (sha256 as recorded at the freeze) | `73b5e6c3d07ddc8567040df51b80538b5aee8ddf562faaff070dd53ae0422c4c` |
| `files/scfflare/tierA.json` | the tier-A choice from null pairs only, verbatim | `06e2dfc0cc063655d09fa5f9ae8fa9dda3241b5ec9a593e534a560280b7a169c` |
| `files/scfflare/rates.csv` | star counts, star-hours, flares and completeness-weighted rates per 0.5-mag bin of host I_E, verbatim | `5ec9cc0c96185c524ab8fd0fc1b0bbc2ae92d050a9187e03225b9bdca128779d` |
| `files/scfflare/ffd.csv` | cumulative rate per star-exposure against amplitude A, with 95% upper values, verbatim | `89e44b43ed40fb47033da366775383a946ac46171e3d250f0999e72b3fb13292` |
| `files/scfflare/completeness.csv` | injection-recovery fractions (tier B and tier A) by amplitude and S/N bin, verbatim | `7e70cc9628e1810d970fc0e928af3348f60bcdd1267e28556d1fbf57f81883b2` |
| `files/scfflare/impostor_rate.json` | the impostor rate as first computed by the analysis (superseded at 95% by the corrected file), verbatim | `39a6459c14ab0c8e0f2292ebf56d7dbc0b8bcc3bb26dc24822eafa49b57025a0` |
| `files/scfflare_check/impostor_rate_corrected.json` | the check's corrected impostor rate, verbatim (adopted value) | `40f70b243b61cfd5f9b9d6856ab42f127f0fb0fa99af6ffd52c283ff70d6b36b` |
| `files/scfflare_check/errata.json` | the check's seven errata to the analysis, verbatim | `68867a3eb0fa49a0e70ac008b30dd4b25f7347726de89dcaa0580a1c0d782f89` |
| `LICENSE` | the SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

`files/flares.csv` columns:
- `set`, `obs` (Euclid observation id), `src_id` (the project's master-list number within the visit);
- `ra_deg`, `dec_deg`: the position, rounded to 0.0001 deg, given as an identifier;
- `L_start_utc`;
- `host_IE_mag`: the star's quiet baseline, computed by the project;
- `F_over_b`, `A560` = F/b - 1, `dIE_mag` = 2.5 log10(F/b), `zL`, `zS`, `S_over_L_excess`: rule quantities;
- `det_*`: the check's pixel re-measurement. These are the flux ratio in L_i, the S_i z, the count of consecutive later
  exposures with z >= 3 at other positions, the width ratio, the excess offset and the COSMIC-flagged core pixels;
- `nispY_psf_rel_excess`, `nispY_psf_sigma`: the check's Y PSF excess at S_i;
- `nispY_aper_sigma_frozen_pipeline`: the analysis's aperture value; for 2174/84575 this is the artefact;
- `ps1_i_minus_z`: a colour computed from Pan-STARRS1 magnitudes;
- `E_IE_Li_erg_at_1kpc`: the energy in L_i at 1 kpc;
- `gaia_dr3_source_id`: an identifier only;
- `check_verdict`: the check's descriptive class.

The flares table, the impostor ladder and the figures were made for this record by a script from the project's result
files. The other files are verbatim copies of project files: `rule.json`, `tierA.json` and
`impostor_rate_corrected.json` match the hashes recorded when they were written.

Project files cited but not shipped (sha256 of the file as read on 7 December 2026):

| file | sha256 |
|---|---|
| `results/scfflare/flare_events_hosts.csv` | `6d7c6babb3dc52a49ac04e1af87f9d596e924982f1b2b0695cea96afdcdf9ebf` |
| `results/scfflare/flare_lightcurves.csv` | `085b3169258f267bee0f7d6c42c03084b6c1da62f84b71d7a4bf8756b04ac6ad` |
| `results/scfflare/flares.csv` | `f06900ef050e73ed48c38ffc6bf1149d9ebfd2267dd702dd846a1da30d8d595e` |
| `results/scfflare/candidates_tierB_vetted.csv` | `ff031d6fa0425d33a16d5c255a9e17b6730dbbef98f743aac162cc2c6021febd` |
| `results/scfflare/injections.parquet` | `f78ce8a98bd8eeb3f1785296d9adb8dc9328616a46f28ab5f04de80cd8ffb540` |
| `results/scfflare/impostor_rate_computation.json` | `cc6fee42de273c0ba74104fc041946635e6761536a785f42596f72376eb25492` |
| `results/scfflare/star_counts.csv` | `b8a6683f228159e9d928fad6538265a0164c8ceef96ac503d47cfdc614d3fe0a` |
| `results/scfflare/known_variables_recovery.csv` | `4d45174456029b8720960d2e9023d5d2da2eaedcc6541342ce610603ab47f96f` |
| `results/scfflare/shape_limits.json` | `8e05e0153085c45fb011a74a2507bc4d483385fd76a2548586c7f0343f9051f0` |
| `results/scfflare/scf_files.parquet` | `1c56cb574630df11b419b852b3f5b97818514b00d348c8180f7cb0903efdacd2` |
| `results/scfflare_check/det_remeasure_events.csv` | `b7f4c19ca9c56f25ce32c592b95420d718da758ae1bee49e9430cc115f35b7c4` |
| `results/scfflare_check/det_remeasure_verdicts.csv` | `d94ed36582b2df10810bddf264f9818f2f5d624e34ed3e8cde9d80416f45d87a` |
| `results/scfflare_check/det_remeasure_lightcurves.csv` | `244413f16ea7ba7faa8f01c418f3577f93e18fb5be6f94787645e944cf7edf2b` |
| `results/scfflare_check/nisp_check.json` | `08599ffcb86a960ba569d5d1a1059e39111a7ab95f5bfe4826cd09e99e5f0d03` |
| `results/scfflare_check/single_exposure_completeness.json` | `9c20eddbeb1209214bc57414cf833030e4e2d588e8ea7538d5b5f12a2b6e516b` |
| `results/scfflare_check/inject_check.json` | `863fe6f6d1b5e627a66795358b1433eb9ed3a3fa8533416459b74eadf9ea850d` |
| `results/scfflare_check/impostor_check.json` | `fffd5c6e1d428706612b01e0cf3897b86be6aeb72c7f20a7304251efea1f298a` |
| `results/scfflare_check/cadence_check.json` | `c0adfa7064f3a569acaf68b59715929e3d9d0c25f374822c656461e35d4046ef` |
| `results/scfflare_check/nulls_check.json` | `7651d82f2db3260584f9347a5dc8b2fb32cb0de5796501a24142d016be6dcfbe` |
| `results/scfflare_check/k0_relaxed.csv` | `ea835f209639f17cabc586c085791c1563c8aec9e07665dea1b1adc77df5aee1` |
| `results/scfflare_check/events.csv` | `8eeda6b0c515df46db4159e5bd45421ba8df21850709b7ba2e6897dd96d53e56` |
| `results/scfflare_check/events2.csv` | `0b8a35b85c718f07dd9848471a359c643efeec82cb2d4ee13def73500018244a` |
| `results/scfflare_check/events3.csv` | `4832e457a78db0f44e96ce11d0e17295680c9f3841221c7e8d0e8d7a88b2b93b` |
| `code/scfflare/search.py` | `4b19cfe659ff45fc2a6747128703e5b7296c75d9af69791c97723ca2fe3802f3` |
| `code/scfflare/flarelib.py` | `5d86d58781db144849fb0adf6e00cf51348c538861322e1403020306a7ca8fbc` |
| `code/scfflare/det_vet.py` | `149fc4ef5cc05db4cbcb3b49ae1240ef67d682fb333ced3a06347df00ed923dd` |
| `code/scfflare/pixtest.py` | `85405c685b1a8a5ddabe67e3f5fe21933cd9c69a68e54f91cd6b5b0045e343ee` |
| `code/scfflare/nulls_inj.py` | `74f1efa19820c9a177e4a8445e318472cee16d47099e86be34aaaeaae0d4fb0d` |
| `code/scfflare/choose_tier.py` | `4fe1e79c97dab06f95657ee39f0b30638ce3f96b26d747b0e83d21f08a34a0e4` |
| `code/scfflare/process_candidates.py` | `34a6f306e34b1bba78718410d971c9defc0cd8676e057c9ac7f5010823d85088` |
| `code/scfflare/rates_impostor.py` | `baed24fed5e8d5c1c5eeb4fafb25ada9c470af7807112e4c4ae8b980f077d641` |
| `code/scfflare/reduce_visit.py` | `465b31fa6a1b41b47f0ea770a21c9c1a6e8226a75d0f72e40706512c89281790` |
| `code/scfflare/fetch_external.py` | `af1196456e6a35b38c09f70e4847cc874aaba0cc9ea71bb50717329c854478fc` |
| `code/scfflare_check/measure.py` | `591365d4262f413f130e9295be74700a1373aeebaa0ced9aa587de0a79a4bdf7` |
| `code/scfflare_check/detio.py` | `00e2eaec75ce1be1adb49d3518db6885e0c30ca08dcb0293fcdc81fd7489f598` |
| `code/scfflare_check/nulls_check.py` | `5c5c1917bc3f1c764582f17c788d413a50886d7fddf441872281e2040835957c` |
| `code/scfflare_check/inject_check.py` | `6256747887f02288c1d9c9b8c84252c44552f736dab03396898ca4a611458d3e` |
| `code/scfflare_check/single_exposure_completeness.py` | `87875d32f6e4937e564f03b24bd15e2c2c8bf1850caddb886f0eb70e410e78ae` |
| `code/scfflare_check/impostor_check.py` | `68aec444300ae4629c10c0fabb6b0f888cb5ef7ea184caf158d4c3b12fd92742` |
| `code/scfflare_check/nisp_check.py` | `6e3f4bba33d9c1c200cd6bce48bca351edbef4cc1933cd6be91846e6794d6eae` |
| `code/scfflare_check/classify_events.py` | `8885d5e489fa380c02d94a66cb9da9b02ca76787369f4eff9f0b9571fbe60aca` |
| `code/scfflare_check/errata.py` | `2f3e75d11af70df551e4aefb39a3fea3c80131e4880d0b5db3f324a4ff701f20` |

## 9. Data sources and provenance

- **Euclid DR1 (ESA), restricted.** VIS calibrated-frame catalogues (`dr1/catalogs/VIS_CAL_CATALOG/<obs>/`), NISP
  calibrated catalogues (`dr1/catalogs/NIR_CAL_CATALOG/<obs>/`) and VIS DET quadrant images (`dr1/VIS_QUAD/<obs>/`).
  They were read anonymously from IRSA's copy of Euclid DR1 in the AWS Open Data program, by whole-file streaming
  (catalogues) and by byte range (DET).
  - File list: 23,545 files (4,650 VIS catalogue, 7,270 NISP catalogue and 11,625 VIS quadrant files), written
    2026-11-27 15:51:51 UTC; sha256 of the list `1c56cb574630df11b419b852b3f5b97818514b00d348c8180f7cb0903efdacd2`
    (not shipped).
  - Streaming ran from 2026-11-27 16:00 UTC to 2026-11-28 00:12 UTC. The check's DET reads ran on 2026-11-28 from
    02:23 to 03:49 UTC.
  - No Euclid row, column, flux, light curve or image is in this record. Section 8 lists the computed values that are.
  - To re-fetch, list the same prefixes for the 16 observation ids in IRSA's Euclid DR1 holdings.
- **Gaia DR3 (ESA), restricted.** Cone of radius 0.80 deg around RA 268.75, Dec +65.25, queried through the ARI
  Heidelberg TAP mirror:
  - `SELECT source_id, ra, dec, parallax, parallax_error, pmra, pmdec, phot_g_mean_mag, phot_bp_mean_mag,
    phot_rp_mean_mag, ruwe, phot_variable_flag, bp_rp FROM gaiadr3.gaia_source WHERE 1=CONTAINS(POINT('ICRS', ra,
    dec), CIRCLE('ICRS', 268.750000, 65.250000, 0.800000))`; 15,786 rows; stored file sha256
    `23617ad955d7f44c577aeef54088e9b04149430141e77715501bf79b6910181a`;
  - the same cone on `gaiadr3.vari_summary` joined to `gaiadr3.gaia_source`; 167 rows; sha256
    `652aed54bc3d8ae749a2b176efb0053a795ef85d33395ee14e1ace63b105718d`.
  - File times: 2026-11-27 17:21:50 UTC (variability) and 17:32:53 UTC (the source table, stored after conversion).
    Only one source id and one parallax with its error are quoted. No Gaia column is shipped.
- **Pan-STARRS1 DR2 mean photometry (MAST catalogs API).** Same cone, at least 2 detections; 124,699 rows; stored file
  sha256 `cdbd557ee0b4020bbb1e47da62a46fb0d7b1b0ce301c4fda868dc72d53d23c00` (file time 2026-11-27 17:32:53 UTC). Only
  computed i-z colours are shipped.
- **CatWISE2020 (IRSA TAP).** Same cone; 116,071 rows; sha256
  `e8bc0bc077daa027cb02e4055ca8d6831f54b96c7bbec63dbbfbdc6bbabd1fd3`. It was joined to the hosts, but no CatWISE value
  is used here.
- The queries are written out in the project's `fetch_external.py` (sha256
  `af1196456e6a35b38c09f70e4847cc874aaba0cc9ea71bb50717329c854478fc`; not shipped).

## 10. Use of AI

AI agents (Claude Code) did all of this work:
- One agent did the analysis: data reduction, the null study, the rule freeze, the search, the injections and the
  impostor rate.
- A separate, independent AI agent did the adversarial check, with its own code. It did not modify the analysis's
  files.
- An AI agent of the publishing hub wrote this record from the project's files.

No person reviewed the analysis, the check or this record before publication. The publishing hub signs and publishes
it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **Euclid (ESA).** This work uses Euclid DR1 data from the European Space Agency mission Euclid, read from the copy at
  the NASA/IPAC Infrared Science Archive. ESA's acknowledgement
  (https://www.cosmos.esa.int/web/euclid/dr1-data-credits, read 2026-12-07): "This work has made use of the Euclid DR1
  data from the Euclid mission of the European Space Agency (ESA), 2026, https://doi.org/10.57780/esa-d079c51." ESA's DR1 release page dates "DR1-Foundation" to 12 November 2026 and the full DR1 to 16 June 2027, so the Euclid data used here are from DR1-Foundation; they are cited with the DOI that ESA's DR1 credits page gives. The
  Euclid Consortium's acknowledgement document could not be read on 2026-12-07. Licence: ESA's Euclid data-credit
  pages (https://www.cosmos.esa.int/web/euclid/dr1-data-credits and
  https://cosmos.esa.int/web/euclid/data-credits-acknowledgements, read 2026-12-07) put Euclid DR1 under CC BY-NC 3.0
  IGO: the data are "open and free for non-commercial use" provided credit is given. This includes IRSA's copy of
  Euclid DR1, which the project read; IRSA states no licence of its own for it (IRSA pages read 2026-12-07). We treat
  Euclid data like other ESA archive data under the hub's licence rules: no rows, columns or close derivatives are
  shipped. ESA archive terms: https://www.cosmos.esa.int/web/esdc/terms-and-conditions (CC BY-NC 3.0 IGO, as restated
  in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544). Provider
  pages: ESA's Euclid page (https://www.cosmos.esa.int/web/euclid) and the DR1 data-product documentation that the
  project used (https://euclid.esac.esa.int/dr/dr1/dpdd/visdpd/dpcards/vis_calibratedquadframe.html). Mission paper:
  Euclid Collaboration, Mellier et al. 2025, A&A 697, A1 (doi:10.1051/0004-6361/202450810).
- **Gaia.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." ESA asks for these
  citations: Gaia Collaboration, Prusti et al. 2016, A&A 595, A1 (doi:10.1051/0004-6361/201629272); Gaia
  Collaboration, Vallenari et al. 2023, A&A 674, A1 (doi:10.1051/0004-6361/202243940). Gaia DR3 was read from the ARI
  Heidelberg mirror. The providers' terms are in the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.
- **NASA/IPAC Infrared Science Archive.** "This research has made use of the NASA/IPAC Infrared Science Archive, which
  is funded by the National Aeronautics and Space Administration and operated by the California Institute of
  Technology." (https://irsa.ipac.caltech.edu/ack.html, read 2026-12-07.) IRSA also asks for each dataset's DOI and
  primary reference. CatWISE2020 Catalog: doi:10.26131/IRSA551. IRSA's Euclid page lists DOIs for Q1 products only, so
  for Euclid DR1 the ESA DOI above is given.
- **Pan-STARRS1.** "The Pan-STARRS1 Surveys (PS1) and the PS1 public science archive have been made possible through
  contributions by the Institute for Astronomy, the University of Hawaii, the Pan-STARRS Project Office, the
  Max-Planck Society and its participating institutes, the Max Planck Institute for Astronomy, Heidelberg and the Max
  Planck Institute for Extraterrestrial Physics, Garching, The Johns Hopkins University, Durham University, the
  University of Edinburgh, the Queen's University Belfast, the Harvard-Smithsonian Center for Astrophysics, the Las
  Cumbres Observatory Global Telescope Network Incorporated, the National Central University of Taiwan, the Space
  Telescope Science Institute, the National Aeronautics and Space Administration under Grant No. NNX08AR22G issued
  through the Planetary Science Division of the NASA Science Mission Directorate, the National Science Foundation
  Grant No. AST–1238877, the University of Maryland, Eotvos Lorand University (ELTE), the Los Alamos National
  Laboratory, and the Gordon and Betty Moore Foundation." Chambers et al. (2016), arXiv:1612.05560. Read through the
  MAST catalogs API.
- **Flare template.** Davenport, J. R. A., et al. 2014, ApJ 797, 122 (doi:10.1088/0004-637X/797/2/122).
- Software: Python with NumPy, pandas, PyArrow, Matplotlib and httpx.
