# SPHEREx survey images (May 2025 to October 2026) caught near-infrared afterglows of 3 of 53 gamma-ray bursts and X-ray transients within 10 days, as a model expects (2.7); exploratory fits find 3 more

Written 2 December 2026. Analysis done 20 November to 2 December 2026 with AI agents (Claude Code; see
`files/sciscape/agents.json`). All data are public. Nothing in this bundle was circulated to GCN, ATel or TNS.

**Terms used.** *Afterglow*: the fading light after a gamma-ray burst (GRB, a short flash of gamma rays from a distant
explosion) or an Einstein Probe (EP) fast X-ray transient. *T0* (the trigger): the time a satellite first detected the
burst. *NIR*: near-infrared light, here 0.75 to 5 µm. *″* (arcsecond): 1/3600 of a degree. *Aperture*: a small circle
in which we add up the light. *PSF* (point-spread function): the image shape of a point of light; a PSF fit models it
and the nearby stars. *Difference imaging*: subtracting an earlier image of the same sky. *Census*: the same
measurement for every event. *Control*: a test measurement where no afterglow can be (blank sky, field stars, or other
times). *z*: excess brightness divided by its uncertainty; *Z2*: the second-highest z of an event. *3σ limit*: the
excess plus three times its noise; a brighter source would very probably have been seen. *µJy, mJy*: millionths and
thousandths of a jansky, a unit of brightness. *AB*: a logarithmic brightness scale; a larger number is fainter.
*β, α*: the spectral and decay indices in F_ν ∝ ν^−β t^−α. *Galactic extinction*: dimming by dust in our Galaxy.
*Up-the-ramp*: SPHEREx reads each pixel many times in an exposure and fits a slope, which gives the middle of the
exposure the most weight. *TRANSIENT flag*: an onboard SPHEREx marker of a sudden jump in one pixel during an
exposure. *Hash-frozen*: fixed, with a recorded SHA-256 fingerprint of the files. *Chromatic*: different at different
wavelengths. *GCN, ATel, TNS*: NASA General Coordinates Network circulars, The Astronomer's Telegram and the Transient
Name Server, where astronomers report new events. *GBM*: the Gamma-ray Burst Monitor on NASA's Fermi satellite. *SVOM*
(GRM, C-GFT): a Chinese-French burst mission, with its gamma-ray monitor and a ground telescope. *Swift* (XRT, UVOT): a
NASA burst satellite, with its X-ray and ultraviolet-optical telescopes. *TESS*: a NASA satellite that images large
areas of sky. *USNO-B1*: an all-sky star catalogue used to calibrate brightness. *LCOGT*: the Las Cumbres Observatory
telescope network.

## Summary

- **Sample.** 281 gamma-ray bursts (GRBs) and Einstein Probe (EP) fast X-ray transients from 2025-05-01 to 2026-11-22
  have positions to 10″ or better. 264 of them came before the end of the public SPHEREx data on 2026-10-24. Public
  SPHEREx images cover 53 of them with a usable exposure between the trigger (T0) and T0 + 10 d.
- **Detections.** Six afterglows are detected in the routine SPHEREx survey images.
  - **Three pass the calibrated aperture rule** (two measurements at z ≥ 4.8; 0.011 expected false detections over the
    census): GRB 260120B, GRB 250808A and EP251023a.
  - **Three more do not pass the calibrated aperture rule.** Two other methods detect them: PSF fits that also model
    the nearby stars, and difference imaging. They are GRB 251024A, GRB 250716A and GRB 250919A. Two independent
    re-measurements (a second PSF code, and difference imaging without a star catalogue) recover all three. **A PSF-fit
    census under the same blind calibration as the aperture census has not been done.** An exploratory PSF run over
    all events recovers all six and finds no other afterglow. We tuned its fit and cuts on these six fields, so it is a
    consistency check, not a blind recovery.
- **Rate.** A model based on the published optical afterglow brightness distribution (Wang et al. 2013) expects
  **2.7 detections** under the aperture rule. We ran it through the real SPHEREx epochs and noise after the census.
  Other assumed fading rates give 2.3 to 3.2; this range is only the spread over the decay-index variants. With chance
  fluctuations, the 68% range is 1 to 4, and P(N ≥ 3) = 0.53. Two simplifications make 2.7 too high: every aperture is
  treated as centred on the source, and EP transients are treated like GRB afterglows. Allowing for off-centre
  apertures, the expectation is about 2.1 to 2.7 (section 5.3). We observe **3**. The count agrees with the model and
  shows nothing new about afterglows as a group. This is about 2 afterglows per year under the aperture rule and about
  4 per year by any method.
- **Limits.** The other 47 events give SPHEREx 3σ near-infrared (NIR) limits (`files/tables/limits_47.csv`). The
  median of the deepest limit per event is 158 µJy (AB 18.4), typically about 5 d after T0.
- **GRB 260120B.** A SPHEREx exposure was open from T0 − 10.8 s to T0 + 104.4 s (115 s). The γ-rays lasted about 8 s
  (SVOM/GRM T90 8.5 s). With both averaged over that exposure, the 2.48-µm flux is **36 to 56 times** the prompt
  γ-ray spectrum carried to that wavelength. This uses the best-fit slope of the SVOM/GRM fit (GCN 43506); the range
  comes from two ways to weight time in the exposure. At the soft limit of the slope uncertainty the factor is 4 to 7.
  It falls to 1 at a photon index of −1.46 to −1.50. Suppose the flux was zero before T0 and
  did not rise again after 68 s. Then the 0.77-µm flux (corrected for Galactic extinction) exceeded
  **4.1 mJy (AB ≤ 14.9)** at some time before T0 + 68 s. This allows for the SPHEREx up-the-ramp response. The bright
  early optical emission is already public (SVOM/C-GFT, GCN 43483). What is new is the SPHEREx measurement at 0.76 and
  2.48 µm during the burst, and its comparison with the γ-ray spectrum.
- **GRB 251024A.** We carried the SPHEREx 2.7-µm flux at 7.3 h to 0.64–0.8 µm with an assumed spectral slope
  (β = 0.48 to 1.06). The one ground-based point is from LCOGT at 0.5–1.05 h (GCN 42428), calibrated to the USNO-B1
  catalogue. The carried flux is 9 to 19 times that point in the I band, or 6 to 13 times in the R band. These ranges
  leave out the point's ±0.2–0.3 mag error. Over 1.4 h to 7.3 h the X-rays became 2.4 ± 0.8 times brighter (3.6 ± 1.0
  at the X-ray peak at 3.2 h; 1σ). Swift-XRT has no data from 0.14 h to 1.35 h. If the X-rays did not dip in that gap
  (true for any monotonic decay), the optical-to-X-ray ratio rose 1.6 to 8 times. That would be a chromatic
  rebrightening. The low end of that range, 1.6 ± 0.4 (R band against the X-ray peak; X-ray errors only), is not
  clearly above 1.
  **This rests on one ground-based point and on that assumption, and needs confirmation.**
- **GRB 260302A.** Only Fermi GBM localized this burst. SPHEREx exposures were open from T0 − 79 s to T0 + 37 s and
  from T0 + 50 s to T0 + 165 s. A two-instrument (SPHEREx + TESS) search finds **no afterglow candidate**. Its rule
  was hash-frozen (2026-12-01 09:34:52 UTC) before any flux pixel of the two SPHEREx burst exposures was measured.
  Earlier, on 2026-11-21, another project step had read the onboard TRANSIENT-flag planes of exposure 0127_3. It
  found 59 to 70 flag pairs per detector pair, consistent with chance. The TESS data at the burst time were not
  blinded. Earlier project steps read them on 2026-11-20, 2026-11-21 and 2026-11-26. This search read the public MIT
  TESS-GRB candidates on 2026-11-29 (section 5.5). A project copy of the MIT index from 2026-11-20 already gave their
  number. The null is weak by construction: the searched sky holds 0.171 of
  the GBM position probability. At the SPHEREx stage the search recovers 60 to 70% of afterglows brighter than 1 mJy at
  1.5 µm 100 s after the burst. A Tier-J pass also needs TESS, and the sky off TESS needs a higher SPHEREx threshold
  (completeness 0.29–0.37), so the full rule recovers fewer.
- **Novelty.** We found no earlier report of SPHEREx data on any GRB or EP afterglow by others in the sources we
  searched (scope in [section 10](#10-novelty-and-priority-record)). Our own short summaries appeared on a progress page
  and in a report from 2026-11-21 onwards; section 10 lists them.

![Light curves](files/fig1_six_afterglows.png)

---

## 1. Question

SPHEREx images the whole sky at 0.75 to 5 µm on a fixed schedule, with a short-wavelength and a long-wavelength
detector that see the same sky at the same time. How often does this routine survey catch a GRB or EP afterglow by
chance, with what false-alarm rate, and what do those chance detections add to the ground-based data?

## 2. Background

- **Afterglows.** After a GRB or a fast X-ray transient, a relativistic blast wave produces a fading afterglow from
  radio to X-rays. NIR data constrain the spectral slope, host dust and, at the earliest times, reverse-shock or
  "onset" emission. A prompt NIR flash during a GRB was seen from the ground for GRB 041219A (Blake et al. 2005,
  Nature 435, 181).
- **SPHEREx.** NASA's SPHEREx (Doré et al. 2014) maps the sky with linear variable filters, so the wavelength changes
  across each detector. Each exposure takes about 115 s; the detectors D1 to D3 cover 0.75 to 2.4 µm and D4 to D6 cover 2.4 to 5 µm. The
  pixels are about 6.2″. The level-2 (L2) calibrated images are public at IRSA.
- **SPHEREx and transients.** Published work uses SPHEREx for Galactic infrared transients (FU Ori outbursts and novae;
  Karambelkar et al. 2026, ApJL 1000, L8; ATel 17601 and 18127) and for a few nearby extragalactic transients. A WISE
  transient pipeline appeared in late November 2026 (De et al., arXiv:2611.38160; entered ADS on 2026-12-01); it is not
  about afterglows. We found no
  SPHEREx afterglow detection, rate or search ([section 10](#10-novelty-and-priority-record)).

## 3. Events, positions and identifiers

Best published positions (J2000) for follow-up. The SPHEREx photometry used the "SPHEREx position" column; the offset
column is the distance between the two. The pixels are about 6.2″, so offsets ≤ 2″ change the measured fluxes by a few
per cent at most. Machine-readable: `files/tables/positions.csv`.

| Event | Other identifiers | T0 (UTC) and source | Best published position (J2000) | Uncertainty | Position source | SPHEREx position offset |
|---|---|---|---|---|---|---|
| GRB 260120B | Swift trigger 1442454; Fermi GBM bn260120750 | 2026-01-20 18:00:26.049 (GBM catalogue) | 18:58:38.35 +61:54:18.3 (284.65980, +61.90508) | about 0.5″ | SVOM/C-GFT, GCN 43483. Swift-XRT enhanced: 284.65977, +61.90497, 2.3″ (90%), GCN 43484 | 0.40″ (XRT position used) |
| GRB 250808A | SVOM sb25080803; Fermi GBM bn250808768 | 2025-08-08 18:25:12.483 (GBM catalogue) | 04:14:12.39 −22:49:23.5 (63.551625, −22.823194) | not stated | VLT/X-shooter candidate counterpart, GCN 41305 | 0.00″ |
| EP251023a | EP-WXT trigger 01709247295; AT 2025abju = GOTO25ixt | 2025-10-23 02:31:09 (EP-WXT, GCN 42388) | 08:28:32.21 +20:51:51.5 (127.134217, +20.86431) | not stated; the TNS position is 0.2″ away | GOTO, GCN 42387 | 0.00″ |
| GRB 251024A | Swift trigger 1406589 | 2025-10-24 17:47:02.250 (Swift-BAT) | 20:26:23.48 −68:34:20.6 (306.59782, −68.57239) | 2.2″ (90%) | Swift-XRT enhanced, GCN 42430. No optical position is published | 0.00″ |
| GRB 250716A | AT 2025rhc = GOTO25eyp; Fermi GBM bn250716062 | 2025-07-16 01:29:06.241 (GBM catalogue) | 04:27:05.394 −46:33:59.07 (66.772473, −46.566409) | not stated | TNS AT 2025rhc (GOTO). Swift-XRT enhanced: 66.77171, −46.56649, 2.7″ (90%), GCN 41108 | 1.91″ (XRT position used) |
| GRB 250919A | EP250919a; AT 2025xzd = MASTER OT J195412.82-485016.5; Fermi GBM bn250919020 | 2025-09-19 00:28:52.285 (GBM catalogue) | 19:54:12.820 −48:50:16.50 (298.553417, −48.837917) | not stated | TNS AT 2025xzd (MASTER). Swift-XRT enhanced: 298.55415, −48.83775, 2.5″ (90%), GCN 41885 | 1.84″ (XRT position used) |
| GRB 260302A | Fermi GBM bn260302597 (GBM only) | 2026-03-02 14:19:40.445 (GBM) | 239.3, −61.8 (GBM, GCN 43895) | 2.7° statistical; 5.07° 68% radius with the systematic | Fermi GBM, GCN 43895 | not applicable (area search) |

Redshifts: EP251023a z = 2.232 (GCN 42398; Jiang et al. 2026, A&A 713, L5); GRB 250919A z = 1.145 (GCN 41883);
GRB 250716A: photometric redshift 0.98 ± 0.21 of a coincident faint galaxy, the probable host (GCN 41103). None is reported for the others.

**Correction to our own input file.** In `files/repro/results/spherex_census/events.csv`, several positions carry
wrong labels: positions labelled "UVOT" (and some labelled "OPT" or "median of optical/NIR/radio positions") are often
Swift-XRT enhanced positions with 90% radii of a few arcseconds. This affects the four detections below and 11 of the
47 limit events (GRB 250516A, 250605A, 250628A, 250704A, 250809A, 250904A, 251011B, 251014D, 251103B, 251106A and
260127A), whose listed position equals a Swift-XRT position in the cited circular. For 8 of these 11 the listed
uncertainty was too small. `files/tables/limits_47.csv` gives their corrected type and 90% radius (2.0–3.4″) and the
old label (`pos_note`); the positions and limits do not change. We checked only rows whose cited circulars give decimal
coordinates, so other labels can also be wrong. For the four detections, the values are the Swift-XRT enhanced
positions, not UVOT or optical positions:
GRB 260120B ("UVOT", 1.0″; really XRT, 2.3″), GRB 250716A ("UVOT", 1.0″; XRT, 2.7″), GRB 251024A ("UVOT", 1.9″;
XRT, 2.2″) and GRB 250919A ("median of 3 optical/NIR/radio positions", 2.5″; equal to the XRT position). The
photometry is not affected beyond the offsets listed above; free-position PSF fits put the source within 0.32 px (2″)
of the catalogued afterglow position in every detection epoch with S/N > 6.

GRB 260302A is not the same event as EP260302a (GCN 43899), which came 9.3 h later and 41° away.

## 4. Data

- **SPHEREx.** Public IRSA L2 images, read by byte range from the anonymous AWS bucket `nasa-irsa-spherex` (us-east-1).
  The exposure index came from the IRSA TAP table `spherex.obscore`: 1,671,640 detector-exposures (280,634 exposures),
  2025-05-01 to 2026-10-24 (collections dr1, dr1_deep, qr3, qr3_deep). Its per-collection counts equal an IRSA TAP
  `GROUP BY` on 2026-11-26. The aperture census read 30,588 L2 files with zero read errors.
  All SPHEREx times here are the L2 header times, which are UTC (`TIMESYS = 'UTC'`). A separate test in this project
  (the streak of the near-Earth asteroid 162882 against a JPL Horizons ephemeris) confirmed this to about ±2 s. The
  statements that an exposure was open during a burst depend on this.
- **Events.** A merged high-energy event catalogue (GCN circulars to #46320, the HEASARC Swift Burst Advocate table
  `swiftgrbba`, the Fermi GBM catalogues and Swift notices), refreshed from the public GCN circular archive to #46367
  (downloaded 2026-11-26). EP and SVOM transients enter through GCN.
- **Ground and X-ray data for the case studies.** GCN circular photometry (every value string-checked against the
  circular text) and Swift-XRT light curves from the UK Swift Science Data Centre (UKSSDC), target IDs 01442454
  (GRB 260120B) and 01406589 (GRB 251024A). Galactic extinction: E(B−V) from Schlafly & Finkbeiner (2011) with the
  F99 and G23 extinction laws (R_V = 3.1).
- **GRB 260302A.** Fermi GBM HEALPix localization map (r68 = 5.07° with the systematic), HEASARC `fermigtrig`
  (bn260302597: trigger type GRB, reliability 0.9216), SPHEREx L2 exposures 2026W10_1A_0127_1 to _4, TESS Sector 101
  full-frame images (TESSCut), and the public MIT TESS-GRB candidate lists.

## 5. Methods

### 5.1 Aperture census (the calibrated rule)

1. For each event, all SPHEREx detector-exposures covering the position in [T0 − 30 d, T0 + 10 d] were listed.
2. **Forced photometry.** Aperture of radius 1.6 px minus the median of a 4–7 px annulus; multiplied by the pixel solid
   angle and divided by the encircled fraction of the effective PSF (ePSF) from the L2 file; error from the VARIANCE
   plane.
3. **Reference flux.** Same detector, |Δλ| < 0.10 λ, epochs outside [T0 − 2 d, T0 + 30 d] and more than 2 d from the
   tested epoch; linear in λ when at least two references lie on each side, else a weighted mean. The error is
   inflated by the reference scatter k = max(1, √(χ²/dof)).
4. **z** = (flux − reference) / combined error for each post-burst measurement. Measurements with a TRANSIENT pixel in
   the aperture, a single-pixel spike, HALO, STREAK or GHOST in the central 3 × 3, or PERSIST in the aperture are
   dropped ("cut E").
5. **Statistic.** Z2 is the second-highest z over an event's usable post-burst measurements (all detectors and
   wavelengths, T0 to T0 + 10 d). Detection: **Z2 ≥ T2 = 4.8**, that is at least two independent measurements (distinct
   exposure or detector) at z ≥ 4.8. A secondary single-measurement rule needs Z1 ≥ 18.2.
6. **Calibration** on 12,742 control units measured in the same L2 files by the identical pipeline: 2,160 blank-sky
   positions, 592 field stars (476 matched in brightness to the afterglows), 193 copies of the event positions with T0
   moved to earlier SPHEREx visits, and 9,797 time-shifted copies of the spatial controls. T2 is the smallest threshold
   at which the expected number of false detections over the 54-event census is below 0.05 for every control class and
   the 95% Poisson upper bound from the pooled count (UL95(k)/12,742 × 54) is also below 0.05. The point estimates
   alone would give 4.5; the upper bound (0.050 at 4.5 to 4.7) moves T2 to 4.8. At T2 = 4.8 the expected number
   is **0.011**: the sum over events of the pass fraction of each event's own controls (4 of 12,742 units pass, all
   time-shifted controls; the pooled estimate 4/12,742 × 54 is 0.017; largest class 0.016). The 95% upper bound is
   0.039 if all units are independent and 0.075 from the blank class alone. (54 events have a post-burst exposure;
   one, EP250827b, has none usable, which leaves the 53 of the census.)
7. The first version of the rule (v1, T2 = 5.0) was frozen before any event statistic was seen; it gave the same
   three detections (`files/repro/results/spherex_census/v1_frozen/`). After v1 missed the three other known
   afterglows, we tried reference and flag-cut variants. We chose among them on controls and injections only; every
   variant gives the same detection list.

### 5.2 PSF fits and independent re-measurements

- **Check 1 (independent code, same day).** A 15 × 15 px variance-weighted fit of the target ePSF plus an ePSF for
  every CatWISE2020, 2MASS and Gaia DR3 (G < 20.5) source in the stamp, plus a plane. Same-detector references within
  5% in λ. Own controls: 60 per event, and 400 each for GRB 250716A, GRB 250919A and EP251023a. With a PSF-shape cut (χ²/pixel < 4 in the
  central 5 × 5, waived above S/N 30), **0 of 1,553 control units reach Z2 ≥ 4.8**, while the six targets have Z2 of
  5.2 to 39.6. Asteroids (JPL Small-Body Identification), persistence, flags, free-position offsets and reference
  choice were checked for every detection epoch.
- **Exploratory PSF census.** The check-1 method run over all 54 events, with 12,846 control units in five classes
  and image-level injections. Its rule (Z2 ≥ 4.55) was declared from controls and injections before any target was
  evaluated at its true T0. All six afterglows pass (Z2 5.05 to 42.3) and the next event has Z2 = 3.33. **Its fit,
  cuts and references were developed on these six fields, so it is a consistency check, not a blind recovery.**
- **Check 2 (difference imaging).** Reference images resampled onto each science image, no star catalogue, a
  single-source fit on the difference. All six are recovered (Z2 4.95 to 38.8; for GRB 250716A the
  value from the 2.4–5 µm detectors alone, see 6.1); 0 of 371 in-stamp controls reach Z2 ≥ 4.55.

### 5.3 Afterglow population model

The observer-frame R-band distribution at 10³ s from Wang et al. (2013) is represented as a split normal (median R
22.9). Assumptions: decay index α ~ N(1.0, 0.3) after 10³ s (variants 0.8, 1.2 and a shallow-then-steep shape), flat
before 100 s, intrinsic spectral index β ~ N(0.65, 0.2), 30% dark bursts with host A_V 0.5–2.5 mag (SMC law), the rest
exponential with mean 0.15 mag, and a lognormal redshift distribution around z = 2. Each draw is passed through every
real census epoch (time, wavelength, effective error) with the census rule (F_ν ∝ t^−α ν^−β).

The model was run after the census result, so 2.7 is an expectation, not an advance prediction. It treats every
aperture as centred on the source and treats the 11 EP transients like GRB afterglows. Both simplifications make the
expectation too high. The 13 events with 10″ positions contribute 0.64 of the 2.72, and EP261003a, whose exposure was
open at T0, contributes 0.37 alone; for these events the aperture can be off-centre by up to about 1.6 px. If those 13
events had zero efficiency, the expectation would be 2.08. The 11 EP transients contribute 0.69. The spread of 2.30 to
3.23 over the decay variants (section 6.2) does not include these effects.

### 5.4 GRB 260120B timing

SPHEREx slopes are unweighted least-squares up-the-ramp fits (Zemcov et al. 2016), so a varying source is weighted by
a parabola that vanishes at both ends of the exposure. The light curve was modelled with this kernel (reads 3–77,
1.5349 s apart), assuming zero flux before T0. The prompt γ-ray spectrum is the SVOM/GRM cut-off power law (photon
index −1.16 +0.16/−0.18, E_peak 307 keV, fluence 3.78 × 10⁻⁶ erg cm⁻² for T0 to T0 + 5 s; GCN 43506), extrapolated to 2.48 µm and
averaged over the exposure.

### 5.5 GRB 260302A open-shutter search

- The list of blinded SPHEREx files was frozen on 2026-11-29 05:41 UTC. Before the rule was frozen, this search read
  only FITS header bytes of those files, and every read was logged.
- **Rule frozen** 2026-12-01 09:34:52 UTC: `files/repro/results/spxopen/rule.json`, sha256
  `ce7177fb232b634d58a2feb05d30bb3973d9f7b95303ef90b4d002b0dfecad18`. It holds the hashes of the analysis code and of
  the declared inputs. First read of burst-exposure pixels by this search: 09:35:41 UTC (`blind_get_log.csv`). The
  hash was committed internally; it was not lodged in a public registry.
- **What was seen before the freeze.** The blinding covers the flux pixels of the two SPHEREx burst exposures, not all
  burst-time data.
  - *SPHEREx flags.* On 2026-11-21 (result files written 08:17–08:57 UTC), an earlier project step read the onboard
    TRANSIENT-flag planes of exposure 0127_3, not its image or variance planes. It counted flag pairs between the
    short- and long-wavelength detectors: 70, 59 and 65 pairs against 69, 46 and 64 expected by chance, with no clean
    pair of consistent timing (`rule.json`, field `prior_project_work`). That step read only the headers and flag
    planes. The project records show no read or measurement of a flux pixel of 0127_3 or 0127_4 before the freeze.
  - *TESS.* The TESS Sector 101 frames at the burst time were not blinded. From 2026-11-20, earlier project searches
    read them over the GBM region: target-pixel flash scans of 191 stars in the field (results written 08:25 UTC; the
    idea-generation run that the project started from had searched the same stamps: by the run's activity log, a first
    pass at 05:48–05:54 UTC with empty on-source windows, then the search run at 05:56–06:03 UTC; results on file by
    07:30 UTC), a
    full-frame-image flash search (results written 12:48 UTC; best candidate S/N 14.2, false-alarm probability 0.67)
    and a search of the 20-s target-pixel stamps (results written 12:55 UTC; 25 events against 24.8 expected). On
    2026-11-21 (results written 09:07 UTC; checked 10:53 UTC), an earlier step counted cosmic-ray hits in the TESS
    20-s data at 1,440 GBM bursts. It used the hits that the TESS pipeline flags within T90 ± 10 s of each burst, this
    one included (Sector 101). It tested for γ-ray hits on the detectors and found no excess here (z = −0.4; the
    checker −0.6). On
    2026-11-26 (11:22 UTC) the project computed a TESS limit at one blank point (T 17.26,
    3σ). On 2026-11-29 (06:18 UTC) this search read the public MIT TESS-GRB candidate list for the burst
    (52 candidates) and hashed it into the rule. A project copy of the public MIT TESS-GRB index (files written
    2026-11-20 12:38 UTC) already gave their number (13 multiple, 39 single). Earlier project steps used it on 20 and
    21 November.
- At every 6.15″ grid point inside exposures 2026W10_1A_0127_3 (T0 − 78.6 s to + 36.6 s) and _0127_4 (T0 + 50.4 s to
  + 165.5 s), a matched-filter ePSF flux is compared with a reference fitted to all other visits. S is the weaker of
  the two post-T0 excess significances, with vetoes for pre-T0 excess, reference variance, colour and band
  consistency. Tier P has a pre-T0 exposure; tier N does not.
- Thresholds from 42 null regions (3 same-sky tiles at other times, 39 regions elsewhere): tier P z_J = 10.0 and
  z_S = 30.8; tier N z_J = 8.9 and z_S = 125.2.
- **Tier J** needs S ≥ z_J and a TESS Sector 101 excess zT ≥ 4 (TESS null false-pass rate 2.5 × 10⁻³ per trial).
  **Tier S** needs S ≥ z_S from SPHEREx alone.

## 6. Results

### 6.1 Detections

Rule epochs, with SPHEREx observation IDs. Fluxes are excess over the reference epochs in µJy; z in brackets. "Aperture"
is the calibrated census; "PSF" is the exploratory PSF census. All measurements of the six events with z ≥ 3 in any
method, with exposure start and end times in UTC, are in `files/tables/detection_epochs.csv`.

| Event | Exposure (obs ID) and detector | t − T0 | λ (µm) | Aperture | PSF |
|---|---|---|---|---|---|
| GRB 260120B | 2026W04_1A_0353_3 D1 | −10.8 s to +104.4 s | 0.763 | 3,194 ± 81 (39.6) | 3,103 ± 73 (42.3) |
| | 2026W04_1A_0353_3 D4 | −10.8 s to +104.4 s | 2.483 | 11,296 ± 169 (66.7) | 11,149 ± 128 (87.0) |
| | 2026W04_1A_0353_4 D1 | +118.2 s to +233.3 s | 0.781 | 467 ± 54 (8.6) | 483 ± 42 (11.4) |
| | 2026W04_1A_0353_4 D4 | +118.2 s to +233.3 s | 2.552 | 1,704 ± 74 (22.9) | 1,668 ± 56 (30.0) |
| GRB 250808A | 2025W32_2D_0230_1 D4 | +114.4 s to +229.5 s | 2.811 | 481 ± 50 (9.7) | 462 ± 43 (10.6) |
| | 2025W32_2D_0230_2 D4 | +243.3 s to +358.5 s | 2.888 | 575 ± 59 (9.8) | 550 ± 40 (13.8) |
| EP251023a | 2025W43_2A_0032_1 to _4 D4 | +12.95 h to +13.06 h | 2.49–2.70 | 251–376 (4.4–7.5) | 321–365 (4.3–8.4) |
| GRB 251024A | 2025W43_2A_0339_1 D4 | +7.29 h | 2.713 | 332 ± 46 (7.2) | 285 ± 30 (9.5) |
| | 2025W43_2A_0368_1 D4 | +10.55 h | 2.788 | 174 ± 39 (4.5, below 4.8) | 220 ± 30 (7.4) |
| GRB 250919A | 2025W38_2C_0317_3 D4 | +26.71 h | 3.169 | 196 ± 105 (1.9) | 231 ± 31 (7.5) |
| | 2025W38_2C_0317_4 D4 | +26.75 h | 3.255 | 186 ± 96 (1.9) | 188 ± 37 (5.1) |
| GRB 250716A | 2025W29_2A_0152_1, _0152_2 D4 | +48.75 h, +48.79 h | 2.77, 2.85 | 274 ± 244, 136 ± 209 (< 1.2) | 135 ± 25 (5.5), 148 ± 26 (5.6) |
| | 2025W29_2A_0299_1, _2, _4 D4 | +63.40 h to +63.51 h | 3.09–3.35 | (< 1.1) | 133–138 (4.7–5.1) |

- **Aperture census:** Z2 = 39.6 (GRB 260120B), 9.66 (GRB 250808A), 7.08 (EP251023a). The next events are
  GRB 251024A (4.49) and GRB 250919A (3.53); then the first event that is not a known afterglow, at Z2 = 2.68. At
  Z2 ≥ 7.08 no control unit of any class passes.
- **Why the aperture misses three.** GRB 250919A sits in a crowded field with a CatWISE neighbour at 8″, and a bright
  neighbour dominates the aperture of GRB 250716A; for these two, reference-scatter inflation makes the aperture errors
  large (table above). GRB 251024A is just below the threshold (Z2 4.49 < 4.8; at Z2 ≥ 4.4 the pooled expected false
  count is 0.031).
- **PSF detections** (check 1 / exploratory PSF census / check 2 difference imaging): GRB 251024A Z2 7.2 / 7.43 / 7.86;
  GRB 250716A 5.3 / 5.46 / 4.95 (D4–D6 only; the all-detector value 5.16 comes from a
  D1 epoch whose aperture flux is negative); GRB 250919A 5.2 / 5.05 / 6.17. These three are known optical or X-ray afterglows at
  those positions, and each shows a coherent signal over several exposures. In the GRB 250716A field, single exposures
  are not safe: 27 of 400 controls have one epoch above the target's best single-epoch z. The claim rests on the
  two-measurement statistic with the shape cut.

### 6.2 Rates and the population model

| First usable SPHEREx epoch after T0 | Events | Aperture rule | Any method |
|---|---|---|---|
| < 1 h (exposure open at or just after T0) | 3 | 2 | 2 |
| 1–24 h | 15 | 1 | 2 |
| 1–3 d | 13 | 0 | 2 |
| 3–10 d | 22 | 0 | 0 |
| all | 53 | 3 (5.7%; 68% interval 2.6–10.9%) | 6 (11.3%; 6.9–17.5%) |

- "Any method" mixes the aperture census with targeted PSF fits that covered the events with a first epoch within 3 d
  and GRB 251024A. The exploratory census-wide PSF run (not blind) finds no seventh afterglow; a blind PSF census could
  also lose one of the three weaker PSF detections (prediction 2). Within 3 d it is 6/31 = 19% (12–29%).
- Over the 17.8 months of data that is about 2 per year at the aperture rule and about 4 per year by any method.
- **Model:** 2.72 expected detections for α ~ N(1.0, 0.3) (16–84% range 1–4; P(N ≥ 3) = 0.53); 2.30 to 3.23 over the
  decay variants; P(N ≥ 3) = 0.41–0.64 and P(N ≥ 6) = 0.015–0.094 over the variants. Observed: 3. About 0.8–1.2 of the
  expected detections come from the three events with an exposure in the first hour (2 seen). The third is EP261003a,
  whose exposure was open at T0; it is not detected, and its 10″ position means the aperture can be off-centre. The
  model does not allow for that, nor for EP transients being unlike GRBs; both make 2.72 too high (about 2.1 if the 13
  events with 10″ positions had zero efficiency; section 5.3).
- **Where the model fails.** At 1 d it gives only 0.3% of afterglows with R < 19.5, but 2 of 31 ground-followed census
  events were that bright (GRB 250716A and GRB 250919A). Of the four detections after 1 h, two had long-lived,
  non-standard light curves (the EP251023a plateau and the GRB 251024A rebrightening). With n = 4 this is a remark, not
  a result.

### 6.3 Limits

47 events have SPHEREx epochs in (T0, T0 + 10 d] and no detection by any method. Per-epoch 3σ limit =
max(excess, 0) + 3σ_eff. Median of the deepest limit per event: 158 µJy (AB 18.4); best 85 µJy (GRB 260618B, AB 19.07,
+23.6 h, 2.90 µm). 14 of the 47 have their first post-burst epoch within 24 h and 25 within 72 h. Crowded or
bright-star positions are nearly blind (GRB 250809A 9.1 mJy, EP260711a 6.6 mJy). Thirteen limit events have 10″ X-ray
positions, for which the aperture can be off-centre by up to about 1.6 px, so those limits are optimistic by an
unmeasured factor. The exploratory PSF census gives limits about 1.7 times deeper (median 86 µJy; `psf_deepest_*`
columns in `files/tables/limits_47.csv`; for five events the PSF census measured at an updated optical or NIR position
2.1–5.3″ away, given in the `psf_ra`, `psf_dec` columns). The `ra`, `dec` of that table are the positions used for the
aperture photometry, with the label corrections of section 3.

### 6.4 GRB 260120B: SPHEREx exposure open during the burst

![GRB 260120B](files/fig2_grb260120b_flash.png)

- Exposure 1 (T0 − 10.8 s to + 104.4 s): D1 0.763 µm and D4 2.483 µm detected at z 39.6 and 66.7. Exposure 2
  (+118 s to +233 s): both detected again. After Galactic extinction correction the spectral index between 0.76 and
  2.5 µm is **β = 1.01 ± 0.04** (F_ν ∝ ν^−β), the same in both exposures.
- **Model-free flash bound.** If the flux was zero before T0 and did not rise again after 68 s, the 0.77-µm flux
  exceeded **4.1 mJy (AB ≤ 14.87)**, 2.0 times the C-GFT flux at 68 s, at some time before T0 + 68 s. The SPHEREx D1
  exposure average is 1.74 ± 0.12 times the C-GFT i flux at 68 s, because the exposure includes the brighter early
  phase.
- **Model-dependent.** A smoothly broken power law with the up-the-ramp response puts the peak at about 21 s (18–24 s,
  Δχ² = 1) and about 8 mJy at 0.77 µm, then a decay t^−1.49±0.10. The peak time depends on the assumed shape.
- **Comparison with the γ-ray spectrum.** The SVOM/GRM spectrum extrapolated to 2.48 µm gives 0.32 mJy averaged
  uniformly over exposure 1, or 0.20 mJy with the up-the-ramp weighting. The measured 11.5 mJy (extinction-corrected)
  is **36 to 56 times** higher for the best-fit GRM photon index (−1.16). The factor depends steeply on that index: it
  is 4 to 7 at −1.34 and 240 to 380 at −1.00 (quoted range +0.16/−0.18), because the extrapolation spans about five
  decades in energy. The Fermi GBM fit (GCN 43489; index −0.19 ± 0.01, E_peak 214 keV) gives a factor above 10⁶. So
  most of the NIR light in this exposure is not the low-energy tail of the prompt spectrum, unless the low-energy photon
  index is −1.46 or softer (−1.50 with the up-the-ramp weighting). That is about 1.7 to 1.9 times the quoted error
  below the best fit; GCN 43506 does not give the confidence level.
- **What the comparison does not show.** It compares averages over the 115-s exposure, while the γ-rays lasted about
  8 s (GRM T90 8.5 s). During the γ-ray fit interval itself (T0 to T0 + 5 s), the extrapolated flux at 2.48 µm is
  7.3 mJy (62 mJy at −1.34), so the comparison does not show that the NIR was brighter than the prompt tail at any one
  moment. The GRM fluence covers T0 to T0 + 5 s only; including the rest of the burst could lower the factor by up to
  about 1.7 times (8.5 s / 5 s). The up-the-ramp value also depends on the read timing: one frame earlier or later
  gives 51 to 62 times, and if the exposure start marks the reset rather than the first fitted read, it is about 80
  times. The uniform average (36 times) is the lower end. A reverse-shock or afterglow-onset flash is a plausible
  reading; we do not test it.
- **What is already public.** SVOM/C-GFT reported i = 15.74 ± 0.04 AB at T0 + 68 s, fading by about 3.4 mag in
  1000 s (GCN 43483); Swift/UVOT reported white 18.38 at 149–299 s (GCN 43487). No redshift is reported.
- **Withdrawn.** An earlier internal reading of a UV deficit as a redshift hint did not survive the independent check
  (no time correction had been applied; the UVOT u point lies on the β = 1.0, t^−1.5 extrapolation). We make no
  redshift claim.

### 6.5 GRB 251024A: a possible chromatic rebrightening that needs confirmation

- SPHEREx D4 detections at +7.29 h (285 ± 30 µJy) and +10.55 h (220 ± 30 µJy), PSF values; non-detection
  68 ± 27 µJy at +30.1 h (check 1).
- The only other optical point is LCOGT R = I = 21.2 at 0.51–1.05 h, calibrated to USNO-B1 (GCN 42428). Read as
  Vega magnitudes with a ±0.3 mag systematic, the I value is I_AB 21.65, or 8.4 µJy after Galactic extinction
  correction. SPHEREx did not measure 0.8 µm at 7.29 h: we carried the D4 2.71-µm flux to 0.8 µm with an assumed
  spectral slope, β = 1.06 (the X-ray index) or 0.48. The flux at 0.8 µm at 7.29 h is then **9.3 to 19.0 times** the
  I point (a 2–4σ D1 point gives 19 ± 8). The R point (R_AB 21.41, 10.8 µJy after extinction correction, at 0.64 µm)
  gives **5.8 to 13.3 times** instead. Its R − I colour (0.0 ± 0.22, Vega) is bluer than a normal afterglow (about
  0.4), which suggests a calibration error of a few tenths of a magnitude in one band. These factors use the table
  value of the D4 flux (285 µJy) with the Galactic extinction correction applied once (the 2.7-µm flux needs about
  1%). The script `synth_extra.py` gives 9.1 to 18.4 (I): it uses an earlier PSF measurement of the D4 flux
  (263 µJy) and applies the 0.82-µm Galactic extinction correction (about 6%) to the carried flux instead of the
  2.7-µm one (about 1%), which raises its factors by about 5%. The factors do not include the point's ±0.2–0.3 mag
  error.
- Swift-XRT (UKSSDC 01406589), 0.3–10 keV flux in erg cm⁻² s⁻¹: 0.96 and 0.89 × 10⁻¹² at 1.35 and 1.54 h (their
  mean, 0.92 × 10⁻¹², is the reference level for the factors here), 3.36 × 10⁻¹² at 3.19 h, and 2.22 × 10⁻¹² at
  7.29 h, interpolated in log flux and log time between the detections at 5.94 and 9.02 h (`xrt_at_spherex.csv`).
  The net rise is 2.4 times (2.3 or 2.5 against either early point alone), and 3.6 times at the peak. With the UKSSDC
  1σ flux errors they are 2.4 ± 0.8 and 3.6 ± 1.0. Each error adds in quadrature the relative errors of the two
  fluxes in the ratio. These are 25.5% at 7.29 h (`xrt_at_spherex.csv`; the bracketing points have 24.9% and 26.2%)
  and 18.2% at 3.19 h. The mean at 1.35–1.54 h has 18.7% (26.4% and 26.5% for the two points). This gives ±0.76 and
  ±0.95; we round the latter up. Random draws of the fluxes give 68% ranges of 1.7–3.3 and 2.8–4.7. These X-ray
  times are on the UKSSDC time axis, whose T0 is 31.6 s after ours; the shift changes none of these values (the
  table lists the two bracketing points at 5.95 and 9.03 h after our T0). `synth/synth_numbers.json` and
  `synth/indices.csv` use 2.0 × 10⁻¹² at 7.29 h instead, from one power law fitted to the four points at
  3.19–11.3 h, across the peak. `synth_numbers.json` also gives `X_7.29h_over_X_0.78h` = 9.6. That value fits one
  power law to
  the 1.35-, 1.54- and 1.67-h points and extrapolates it back to 0.78 h, into the data gap. The X-rays had already
  risen to 1.70 × 10⁻¹² at 1.67 h, so the fit rises steeply (F ∝ t^2.6). At 0.78 h it gives 0.21 × 10⁻¹², 4.4 times
  below the 1.35–1.54 h level (9.6 = 2.0/0.21). It is the X-ray dip case below, not a measurement.
  β_OX below is 0.91 either way (2.22 × 10⁻¹² with the D4 table value, 285 µJy; or
  2.0 × 10⁻¹² with 263 µJy). Swift-XRT has no data between 0.14 h (still in a steep decay, 1.9 × 10⁻¹¹) and
  1.35 h, so the X-ray factor starts at 1.35–1.54 h, not at 0.8 h. If the X-ray flux at 0.8 h was not below its
  1.35–1.54 h level (true for any monotonic decay through the gap), the optical-to-X-ray ratio rose 1.6 to 8 times
  (from 5.8/3.6, the R point against the X-ray peak, to 19.0/2.4, the I point against the net rise), and the
  rebrightening is chromatic. The low end, 1.6 ± 0.4 with the X-ray errors alone, is not clearly above 1. The 10%
  error of the SPHEREx flux and the R point's ±0.1 mag statistical error make it ±0.5. The R point's ±0.3 mag
  systematic makes it ±0.6. An X-ray dip in the gap below that level by a factor of 1.6 to 8, followed by a rise
  before 1.35 h, would remove the difference.
- After 7 h the afterglow is standard: β_NIR 0.41 ± 0.23, β_OX 0.91, β_X 1.06, and the NIR and X-ray decay rates agree
  (α_NIR 1.02 ± 0.29, α_X 1.27 ± 0.12).
- **This anomaly rests on one USNO-B1-calibrated ground point, on the extrapolation from 2.7 µm and on the X-ray
  assumption above, and needs confirmation.** No other optical or NIR data
  at 1–30 h are published in GCN, arXiv metadata, ADS or OpenAlex (checked 2 December 2026); we did not read the
  tables of the SVOM/VT overview paper (RAA 26, 104025). Other readings: a structured or off-axis jet, or the LCOGT
  source not being (only) the afterglow.

### 6.6 The other four

- **EP251023a** (z = 2.232, +13.0 h, on the published plateau). From the r band to 2.6 µm, β = 1.04 ± 0.05, which
  matches the published plateau index of 1.05 (Jiang et al. 2026). r and D4 lie on one power law (rest frame 0.19 and
  0.80 µm) with no NIR excess; D1 is 2.4σ above it (SPHEREx-only β = 0.65 ± 0.22). The +27.5 h non-detection is
  consistent with the published post-break t^−4 decay, but any fade by more than a factor 5 would also pass. The new
  part is the NIR data only.
- **GRB 250808A** (+114 s to +358 s). The only early NIR data of this optically faint burst. Red NIR spectrum
  (β = 1.4–1.5 ± 0.25), only 1.0–1.4σ steeper than the X-ray index (1.07, error not given in GCN 41300). Host dust with
  A_V ≈ 0.2–1 mag is possible if a cooling break lies between the NIR and X-rays; it is not shown. D4 rose from 481 to
  575 µJy between the two exposures (1.2σ).
- **GRB 250716A** (+49 to +68 h) and **GRB 250919A** (+27 to +59 h): standard spectra below the cooling break
  (β ≈ 0.45). For GRB 250919A a wind medium fits the optical, NIR and X-ray decays together. Ground data: GRB 250716A
  Lesedi r′ = 18.67 AB at 25.96 h (GCN 41106); GRB 250919A optical counterpart and decay (GCN 41877, 41894, 41906,
  41961). Every ground point used, with its circular number, is in `files/repro/results/spherex_census/ancillary.csv`.

### 6.7 GRB 260302A: no afterglow in the open-shutter search

![Calibration and GRB 260302A](files/fig3_calibration_and_grb260302a.png)

- **Coverage.** Both post-T0 exposures cover 0.171 of the GBM probability (independent check: 0.170); 0.152 is also on
  TESS Sector 101 silicon.
- **Result.** Tier J: 0 candidates. Tier S: 0 candidates. One tier-P cluster crossed z_J (S = 12.75 against 10.0, at
  RA 257.31494, Dec −67.33756). Both of its hits are detector-fixed hot or warm pixels at 3.6–3.7 µm: the same detector
  pixels read the same values in earlier exposures that point elsewhere. It has no 0.75–2.4 µm excess and TESS zT is
  0.7–1.6. One such cluster is what the nulls predict (1.6 to 3.0 false clusters per search for tier P).
- **Threshold choice.** The thresholds pool both time directions, and the time-reversed direction dominates the null
  tail. With thresholds from forward-time nulls only (9.5 for tier P, 6.9 for tier N), one more cluster would pass the
  SPHEREx stage: tier N, S = 7.45 at RA 249.1964, Dec −64.1047, beside bright stars. Its TESS zT is 0.16 (−0.75 in the
  independent check), so Tier J stays empty. z_S for tier P depends on where the tail fit starts (24.3–34.0); no
  cluster is near it.
- **Power.** Run blind with the same frozen code over the GRB 260120B field, the burst is the top cluster: S = 21.6
  (above z_J, below z_S), 4.2″ from the C-GFT optical position (4.5″ from the Swift-XRT position; the grid step is
  6.15″). That field had about four times more reference samples per point than the GRB 260302A field (median 85
  against about 22), and the injections here recover only 50 to 67% of afterglows of 2–3 mJy. A burst as bright as
  GRB 260120B would therefore probably, but not certainly, have been a SPHEREx candidate here, and its Tier-J status
  would have rested on TESS.
- **Completeness** at the SPHEREx threshold z_J (the SPHEREx stage only) for injected afterglows F_ν ∝ t^−1 ν^−0.75:
  plateau 0.6–0.7 for
  F(100 s, 1.5 µm) ≥ 1 mJy (0.71 for tier P, n = 38; 0.63 for all sites, n = 48); 50% at 1.0–1.3 mJy; above that the
  binned fraction stays between 0.5 and 0.86 and falls back to 0.50–0.54 at about 2.7 mJy; 90% not reached (injections
  up to 3 mJy). A Tier-J pass also needs TESS zT ≥ 4 (injection recovery 78% at 0.5–1 mJy and 98% at 1–2 mJy), and the
  0.019 of probability off TESS silicon needs z_S, where the completeness is only 0.29–0.37. A flash confined to
  exposure 0127_3 cannot pass the
  statistic and is untested.
- **Independent check** (confidence 0.85 that the null holds): coverage recomputed with independent code; thresholds
  re-derived from the null tables; the blinding order verified from the read log and code. An independent, shallower
  re-search (its addendum was declared at 12:06 UTC on 1 December, before the checker read any burst-exposure pixel at
  12:37 UTC, after the null tail of its first version suggested that version might lack power; the first version then
  failed its power test) found 9 candidates, all explained in the raw pixels (hot pixels, steady sources, bright
  neighbours), none with
  TESS zT ≥ 4. None of the 60 MIT TESS-GRB candidates inside the tested area has a SPHEREx counterpart.

## 7. Controls

| Control | What it tests | Result |
|---|---|---|
| 2,160 blank positions, 592 field stars, 193 time-shifted event positions, 9,797 time-shifted controls (aperture census) | false-alarm rate of the rule, in the same files | 4 of 12,742 units pass T2 = 4.8 (expected 0.011 false detections); 0 at Z2 ≥ 7.08 |
| Per-epoch control z (280,041 values) | noise model | Gaussian core (robust σ 1.01) with a heavy tail (std 2.42; max 18.1): single-epoch claims need z ≥ 18.2 |
| Positive controls: the six afterglows known before the census | recovery | aperture 3 of 6; PSF methods 6 of 6 |
| Injected afterglows F_ν = F24 (t/24 h)^−1 (λ/2.5 µm)^0.7 at the blank controls | efficiency | 31.5% of blank units detected at F24 = 300 µJy (aperture rule) |
| 1,553 own controls of check 1 | PSF-fit false alarms | 0 reach Z2 ≥ 4.8 with the shape cut |
| 12,846 units, five classes (exploratory PSF census) | PSF-census false alarms | 6 time-shifted units pass Z2 ≥ 4.55 (5 are non-point-like artefacts admitted by the S/N > 30 shape-cut waiver); spatial classes 0 of 3,355 (expected < 0.048) |
| 42 null regions, sign-flipped and time-reversed sequences (GRB 260302A) | false-cluster rate | 1 forward cluster above z_J, as expected |
| GRB 260120B run blind through the frozen GRB 260302A code | power | recovered as the top cluster |
| TESS: 1,600 pseudo-T0 trials; GRB 251002A and GRB 250901A | TESS stage | false pass 2.5 × 10⁻³; positive controls zT 205 and 5.3 |

## 8. Independent checks

Each lane was checked by a separate agent told to find errors; the corrected values are used throughout.

1. **Census check (2026-11-26).** Re-measured all six from the raw L2 pixels with its own PSF code, references,
   controls and asteroid check; all six recovered. Corrections it made, applied here: the GRB 260120B flash bound is
   4.1 mJy (not 4.9 mJy, which assumed a uniform exposure average), peak about 21 s and 8 mJy (not 15–18 s and
   12 mJy); the GRB 260120B UV/redshift hint is withdrawn; there are 47 limit-only events (not 50); "12,742 control
   units" (not positions); the GRB 250808A colour and the EP251023a single power law are not significant. It confirmed
   12 of 12 spot-checked GCN numbers.
2. **Exploratory PSF census check.** Verified from the run log that the threshold was declared before any target was
   evaluated at its true T0; re-measured all six by difference imaging; corrected what sets the threshold and the
   depth gain (1.7 times, not 2 times); found that the pipeline itself was tuned on these fields (see 5.2).
3. **GRB 260302A check** (2026-12-01): see 6.7. It also corrected the description of the rejected cluster (hot pixels,
   not cosmic rays) and the completeness wording.
4. **Literature checks** on 2026-11-26 and again on 2026-12-02 ([section 10](#10-novelty-and-priority-record)).

## 9. Limitations

- **Only 3 of 6 detections pass the calibrated aperture rule.** The other three rest on PSF fits (confirmed by difference
  imaging) whose calibration (own controls per field, and an exploratory census-wide run tuned on these fields) is not
  the same blind calibration.
  A PSF-fit census under the same blind calibration has not been done.
- **Small numbers.** Six afterglows with two to three colours each cannot measure a population property. The rate
  agrees with a model that has one published anchor (three numbers from one abstract) plus our assumptions on decay,
  dust and redshift; the model under-predicts bright late afterglows.
- **Control units share files.** Upper bounds that treat units as independent are slightly optimistic (blank class
  alone: 0.075 at T2).
- **Event list completeness.** EP and SVOM transients without a GCN circular are missing. 34 events kept an X-ray
  position although an optical counterpart was reported.
- **Ground data are preliminary GCN values** with mixed calibrations (USNO-B1 for LCOGT, VLT z without an error, UVOT
  white λ_eff assumed 0.39 µm). The GRB 251024A anomaly depends on one such point.
- **GRB 260120B.** The up-the-ramp kernel assumes an unweighted fit of reads 3–77 from the exposure start; it was not
  tested on flight ramps (shifting the read grid by ±1 frame changes the bound by < 0.3%, and the up-the-ramp prompt
  factor from 56 to 51–62; about 80 if the exposure start marks the reset; section 6.4). The flash bound assumes no
  flux before T0 and no rise after 68 s. The factor between the NIR flux and the γ-ray extrapolation depends steeply on
  the GRM photon index (36 to 56 at the best fit, 4 to 7 at its soft limit; section 6.4).
- **GRB 260302A.** Weak null: the searched sky holds 17% of the position probability; completeness at the SPHEREx
  threshold is 60–70% above 1 mJy and lower for Tier J (TESS also needed) and off TESS silicon; a flash in 0127_3
  alone is untested.
  "Pre-registered" means hash-frozen internally, not in a public registry. Blinding evidence is our own read log plus
  code (public S3 has no server log). The blinding covers the flux pixels of the two SPHEREx burst exposures. The
  TRANSIENT-flag planes of 0127_3 were read on 2026-11-21 in an earlier step, and the TESS data at the burst time were
  not blinded (section 5.5).
- **Code copies.** Private paths were replaced in the copies of the code (`files/repro/REDACTION.md`), so most copies no
  longer match the code hashes inside `rule.json`; `files/repro/code_manifest.csv` lists both hashes. The checker's
  frozen `rules_v1.json` named a local file path, so we ship only a redacted copy (`rules_v1.redacted.json`); its
  recorded hash refers to the unredacted original, which the project keeps and will show on request.

## 10. Novelty and priority record

**Novelty.** We found no earlier report of SPHEREx data on any GRB or Einstein Probe afterglow by others. Checked on
2 December 2026: GCN Circulars to #46397; ATel to #18174 (bodies read through ADS to #18168, titles only for
#18169–18174); TNS reports to 2 December 2026 and TNS AstroNotes to AstroNote 2026-344 (posted 2 December 2026,
00:06 UTC); arXiv metadata to the announcement of 2 December 2026; and ADS full text to the arXiv batch of 1 December
2026. OpenAlex, SIMBAD, VSX and the IRSA SPHEREx pages were also searched. This statement
covers only these sources.

| Event | Status in the sources searched | What is new here |
|---|---|---|
| GRB 260120B | Early optical counterpart public (GCN 43483, 43487); no paper | the 0.76 + 2.48 µm data during the burst and the comparison with the γ-ray spectrum (36 to 56 times for the best-fit GRM slope) |
| GRB 250808A | Counterpart public (GCN 41305); passing mention in an SVOM overview (RAA 26, 104005) | the NIR detection at +114 s to +358 s |
| EP251023a | Afterglow, redshift and plateau published (Jiang et al. 2026); passing mentions in arXiv:2611.16421 and 2610.41005 | the NIR data only |
| GRB 251024A | One optical point (GCN 42428); no paper | the NIR detections and the chromatic rebrightening |
| GRB 250716A | Optical afterglow in GCN; passing mention in arXiv:2609.14411 | the NIR data |
| GRB 250919A | Optical afterglow and z in GCN; passing mentions in ApJ 997, 353; ApJ 999, 51; arXiv:2610.32861; RAA 26, 104025 | the NIR data |
| GRB 260302A | GCN 43895. GCN 44184 (a GRB 260402A circular) contains the name by a typo. The ADS full text of arXiv:2606.18353 (JWST on GRB 250702B) contains the string "260302A" in a context we did not read; its abstract does not mention this burst | the open-shutter search and its null |
| 47 limit events | no SPHEREx report (ADS full text) | the NIR limits |

We do not claim a first prediction of the SPHEREx afterglow rate: white papers mention SPHEREx and afterglows, and we
could not read their full text. Any "first" in this bundle means "in the sources we searched".

**Earlier disclosure by us.** Short, preliminary summaries of these results appeared on our own progress page, which
is open to anyone with its link but is not indexed or announced, and in a consolidated report linked from it. They gave
some fluxes, times and significances, but no afterglow positions, no full observation IDs, and no code or data. The link is available on
request. The entries (times as posted):

- 2026-11-21 09:46 UTC, progress page: the EP251023a afterglow (about 320 µJy at 2.5–2.7 µm, 12.9–13.0 h after T0)
  and a probable detection of GRB 251024A.
- 2026-11-21 10:18 UTC, progress page: GRB 251024A upgraded to a secure detection.
- 2026-11-21 21:53 UTC, progress page: the consolidated report (page written 21:50 UTC). It has a section on the
  EP251023a and GRB 251024A afterglows (fluxes, times and significances) and a one-line early reading of the
  GRB 260120B in-burst exposure (10 mJy at 2.48 µm) from an earlier internal idea-generation run.
- 2026-11-26 15:16 UTC, progress page: the first pass of the census (3 detections, matching the 2 to 3 expected;
  GRB 251024A just below the threshold).
- 2026-11-26 16:19 UTC, progress page: all six afterglows, the census rate, the model and the GRB 260120B comparison
  with the γ-ray spectrum.
- 2026-11-26 18:55 UTC, progress page: the exploratory PSF census (it recovers all six, finds no new afterglow and gives
  limits 1.7 times deeper). It called the rule fixed before any burst was measured, with the caveat that only the
  threshold was blind; section 5.2 says that the pipeline was tuned on these fields.
- 2026-12-01 14:02 UTC, progress page: the GRB 260302A null.
- 2026-12-01 14:23 UTC, progress page: a correction to the GRB 260302A completeness wording.

Other entries named these results only in passing (status lines and ratings), without new numbers. A 2026-11-21
13:47 UTC entry reported a related SPHEREx test of 31 bursts for high-redshift dropouts (none found; no burst named).

Some statements there are superseded here. The 21 November report quoted an idea-generation run that "≥ 94% of the
light is afterglow" for GRB 260120B; this bundle makes no such split. The same report called GRB 251024A a "chromatic
optical rebrightening of about 3 mag" while "the X-rays also rebrightened ×3.8"; here the optical factor is 6 to 19
times against an X-ray rise of 2.4 times (3.6 at the X-ray peak), with the caveats of section 6.5. The headline of the
26 November entry counted all six afterglows together,
and it called the GRB 260120B NIR flux "at least 36 times" the γ-ray extrapolation, without the factor of 4 to 7 at
the soft slope limit. The 1 December entry said the GRB 260302A rule was frozen "before any burst pixel was read"
(narrowed here; section 5.5) and gave the GRB 260120B control cluster as 4.1″ from the Swift position (now 4.2″ from
C-GFT and 4.5″ from Swift-XRT). Some early fluxes and counts there differ from the checked values here. Where the
two differ, this
bundle is correct. This bundle is the first complete, citable record with positions, times, observation IDs, code and
data.

## 11. Predictions and follow-up tests

1. **Rate.** The same aperture rule (the code and T2 = 4.8 in `files/repro`, unchanged), applied with the same event
   selection to the 12 months of public SPHEREx data that follow 2026-10-24, will give 0 to 5 detections (model mean
   1.8, that is 2.7 per 17.8 months; P(N > 5) ≈ 1%). More than 5 would show that the model under-predicts. One year
   cannot test too few (P(N = 0) ≈ 0.16).
2. **PSF census.** A PSF-fit census by a team that did not tune the PSF pipeline on these fields, with a blind
   calibration declared before any event is evaluated, will recover at least 5 of the 6 afterglows and will find at
   most 1 new afterglow among the 47 limit events in the same data. Here a new afterglow means Z2 at or above that
   census's own threshold, with a point-like fit, confirmed by difference imaging.
3. **GRB 251024A.** Any calibrated optical or NIR image of 20:26:23.48 −68:34:20.6 taken about 6 to 8 h after T0 will
   show the afterglow at AB 18.4–19.2 near 0.8 µm at 7.29 h (the factor 9.3 to 19.0 applied to the LCOGT point; the
   SPHEREx D1 flux at 7.29 h is 154 ± 38 µJy, AB about 18.4), or at AB 18.2–19.3 from 6 to 8 h for a decay index
   α = 1. A value outside AB 17.9–19.6 would contradict the SPHEREx flux or the assumed slopes. This allows ±0.3 mag,
   about three times the 0.11 mag error of the SPHEREx D4 flux. These values are corrected for Galactic extinction
   (Schlafly & Finkbeiner E(B−V) = 0.038); as observed, the source is about 0.07 mag fainter. A recalibration of the
   LCOGT 0.5–1.05 h data against a modern catalogue tests the chromatic rebrightening. In it, the optical rise in
   both bands exceeds the X-ray rise. It is refuted if the I point becomes brighter by 2.3 mag or more, or the R point
   by 1.9 mag or more. The optical rise in that band then falls to the net X-ray rise (2.4 times) or below for every β
   from 0.48 to 1.06. This supports an achromatic rebrightening. It survives if the I point becomes brighter by less
   than 1.0 mag and the R point by less than 0.5 mag. A point that becomes fainter meets its limit. The optical rise then
   exceeds the X-ray rise to the peak (3.6 times), and so the net rise, for every β. This supports the chromatic
   rebrightening, with the X-ray gap assumption of section 6.5. Any other change leaves the claim undecided, and we
   will report which β the new data favour. The boundaries come from 2.5 log10 of the optical factor over the X-ray
   factor. Against the net rise this gives I 1.47–2.24 and R 0.95–1.86 mag; against the peak, I 1.03–1.80 and
   R 0.50–1.41 mag. We round them to 0.1 mag so that both outcomes hold for every β.
4. **GRB 260120B.** Any optical or NIR data covering T0 to T0 + 68 s will show a peak brighter than 4.1 mJy
   (AB ≤ 14.9) at 0.77 µm, most likely at about 20 s. This value is corrected for Galactic extinction (Schlafly &
   Finkbeiner E(B−V) = 0.054, A ≈ 0.10 mag at 0.77 µm); as observed it is about 3.7 mJy (AB ≈ 15.0). A fully sampled
   light curve that stays fainter than this throughout 0–68 s would falsify the SPHEREx bound or its time-response
   model.
5. **EP251023a.** Any NIR photometry of EP251023a at 12.5–13.5 h will agree with the SPHEREx D4 value, 345 ± 48 µJy
   at 2.60 µm (check-1 PSF fit, four exposures stacked with the shared reference error; not corrected for Galactic
   extinction, which is about 1% here), within 2σ of the combined error, after scaling to 2.60 µm with β = 1.0. The
   index from the r band to the NIR will lie in 0.9–1.2 (we measure 1.04 ± 0.05). An index
   outside 0.8–1.3 would contradict the no-excess statement.
6. **GRB 260302A (completeness, not the null).** A single later localization cannot falsify this null, because at the
   SPHEREx stage the search misses 30–40% of afterglows above 1 mJy (up to half at 2–3 mJy). The completeness estimate
   can be tested. Take the first two future GBM-only bursts that have SPHEREx exposures open at T0 + 100 s, are later
   localized inside those exposures, and are shown by other data to have F(100 s, 1.5 µm) ≥ 1 mJy. Run the frozen code
   on each, with z_J re-derived by its frozen null procedure. If both fail the SPHEREx stage (S < z_J), our 60–70%
   completeness is too high (probability 0.09–0.16 under our estimate); if either passes, it stands. Fields count
   whatever their reference depth (here about 22 samples per point); we will report the depth with the result. Under
   the full rule (TESS or z_S also needed), two misses are more likely.

Cheapest follow-ups: archival optical images of GRB 251024A at 1–7 h; UKSSDC time-resolved XRT spectra of
GRB 250919A; a multi-epoch SPHEREx stack at GRB 260618B (an unclassified, slowly fading source, r ≈ 20.5–21.6 for three
weeks).

## 12. Data sources and provenance

| Source | Used for | Access |
|---|---|---|
| SPHEREx L2 images, IRSA | all photometry | anonymous S3 `nasa-irsa-spherex` (byte-range reads); index from IRSA TAP `spherex.obscore` (2026-11-26) |
| GCN Circulars archive | event list, positions, ground photometry | `https://gcn.nasa.gov/circulars/archive.json.tar.gz` (to #46367 for the census; to #46397 for the 2 Dec literature check) |
| HEASARC | Swift BA table, Fermi GBM catalogues, `fermigtrig` | HEASARC TAP |
| UKSSDC | Swift-XRT light curves | `https://www.swift.ac.uk/xrt_curves/<target ID>/` |
| CatWISE2020, 2MASS PSC, Gaia DR3 | neighbour catalogues for PSF fits (2026-11-26) | IRSA TAP |
| JPL Small-Body Identification API | asteroid check | `ssd-api.jpl.nasa.gov` |
| Fermi GBM HEALPix map, TESS Sector 101 (TESSCut), MIT TESS-GRB lists | GRB 260302A | public web services |
| Literature | prior art and model anchor | arXiv metadata, ADS API, OpenAlex, TNS, ATel RSS (abstracts and metadata only) |
| Gaia DR3 (ESA Gaia archive TAP) and CDS Sesame | positions of stars named in EP flare circulars, to clean the event list (2026-11-20) | `code/catalog_he/ep_stars.py` |

The 680 ground-photometry rows taken from GCN circulars in `files/repro/results/spherex_census/ancillary.csv` were
extracted from the circular text with an LLM (Claude Opus 5.5 on Amazon Bedrock) and then checked by string match
against the circular (columns `verbatim`, `verbatim_ok`, `value_ok`). Six of them, whose numbers are printed as
mantissas or asymmetric errors or are abbreviated in the snippet, failed the automatic match and were checked by hand
(noted in `t_flag`). `value_ok` is empty for 3 rows that give no number. One further row (EP251023a, r = 24.67) comes
from Table F.2 of arXiv:2606.24329 (Jiang et al. 2026) and is not string-checked.

## 13. Reproduction

Everything below runs from `files/repro`, which mirrors the project layout (`code/`, `results/`). See
`files/repro/README.md` for the full order, the environment and what is not included.

1. Summary tables and figures from the included results (minutes; numpy, pandas, matplotlib):

   ```
   cd files/repro
   python code/bundle/make_tables.py     # -> ../tables/*.csv
   python code/bundle/make_figures.py    # -> ../fig*.png
   ```
2. Aperture census (reads about 30,600 L2 files by byte range from public S3). `W` is a new empty work folder:

   ```
   python code/campaign1/spherex_bursttimes/build_exposure_index.py   # SPHEREx index (IRSA TAP)
   python code/spherex_census/refresh_index.py OUTDIR                 # newer rows; then set SPX_INDEX
   python code/spherex_census/build_events.py                         # needs the event catalogue (code/catalog_he)
   python code/spherex_census/coverage.py $W/plan_events.parquet
   python code/spherex_census/census_run.py $W plan
   python code/spherex_census/census_run.py $W controls 16
   python code/spherex_census/census_run.py $W phot 16
   CENSUS_REF_CLIP=0 CENSUS_REF_FLAGCUT=1 CENSUS_TAG=_v3a python code/spherex_census/census_analyze.py $W
   python code/spherex_census/census_report.py $W
   python code/spherex_census/finalize.py
   ```
3. Case studies and the model: `synth_sed.py`, `synth_extra.py`, `synth_detfrac.py` in `code/spherex_census/`; the
   GRB 260120B timing check `code/spherex_census/check/ck_260120b.py`.
4. Checks: `code/spherex_census/check/` (check 1), `code/spherex_census2/` (exploratory PSF census) and
   `code/spherex_census2/check/` (difference imaging). In `results/spherex_census/positive_controls.csv`, the
   EP251023a entry "check1 PSF 342+-23" is the joint PSF fit of an earlier checker (first campaign, 21 November
   2026), not check 1 of this bundle (345 ± 48 µJy; prediction 5). `files/repro/README.md` gives the details.
5. GRB 260302A: `code/spxopen/` (see its README; the frozen rule and its hash are in `results/spxopen/`) and the
   checker's `code/spxopen_check/`.

## 14. Files

- `files/fig1_six_afterglows.png`, `files/fig2_grb260120b_flash.png`, `files/fig3_calibration_and_grb260302a.png`.
- `files/tables/`: `positions.csv`, `detection_epochs.csv`, `limits_47.csv` and a column guide (`README.md`).
- `files/repro/`: code and result files (census, checks, case studies, the GRB 260302A search and its frozen rule),
  `code_manifest.csv` (original and bundle sha256 of every file) and `REDACTION.md`.
- `files/sciscape/agents.json`: the AI tools and model IDs used.

## 15. References

- Blake, C. H., et al. 2005, Nature 435, 181, doi:10.1038/nature03520 (GRB 041219A infrared flash).
- De, K., et al. 2026, arXiv:2611.38160 (WISE Transients Project).
- Doré, O., et al. 2014, arXiv:1412.4872 (SPHEREx).
- Greiner, J., et al. 2011, A&A 526, A30, doi:10.1051/0004-6361/201015458 (dark GRBs; model assumption).
- Jiang, S.-Q., et al. 2026, A&A 713, L5, doi:10.1051/0004-6361/202661547 (EP251023a).
- Karambelkar, V. R., et al. 2026, ApJL 1000, L8, doi:10.3847/2041-8213/ae4aa9 (SPHEREx infrared transients).
- Sari, R., Piran, T., & Narayan, R. 1998, ApJ 497, L17, doi:10.1086/311269 (closure relations).
- Wang, X.-G., et al. 2013, ApJ 774, 132, doi:10.1088/0004-637X/774/2/132 (optical afterglow brightness
  distribution; model anchor).
- Zemcov, M., et al. 2016, doi:10.1142/S2251171716500070 (up-the-ramp slope estimation).
- GCN Circulars 40468, 40642, 40854, 40950, 41103, 41106, 41108, 41300, 41305, 41313, 41711, 41877, 41883, 41885,
  41894, 41906, 41961, 42201, 42284, 42387, 42388, 42398, 42428, 42430, 42558, 42611, 43483, 43484, 43487, 43489,
  43506, 43535, 43895, 43899 (`https://gcn.nasa.gov/circulars/<number>`). The other circulars behind the event list and
  the ground photometry are named row by row in `files/repro/results/spherex_census/events.csv` and `ancillary.csv`.
- TNS: AT 2025abju, AT 2025rhc, AT 2025xzd (`https://www.wis-tns.org/object/<name>`).

## 16. Change log

Edits after the final check of 2 December 2026 (times in UTC, from the system clock):

- 2026-12-02 07:51:28. Section 6.7, power test: the distance of the recovered GRB 260120B cluster is now given from the
  C-GFT optical position (4.2″) and the Swift-XRT position (4.5″), with the grid step (6.15″). The earlier
  "4.1″ from the catalogued position" used the rounded position 284.66, +61.905 that was declared before the run
  (`dist_true_arcsec` in `files/repro/results/spxopen/controls/ctl_260120B_clusters.csv`).
- 2026-12-02 07:51:40. Figure 3, panel b: the y-axis label now gives z_J = 10.0 for tier P and 8.9 for tier N (the
  "all sites" curve includes tier-N sites). `files/repro/code/bundle/make_figures.py` changed; figure re-made.
  Figures 1 and 2 are unchanged.
- 2026-12-02 07:52:49. Code and result copies in `files/repro`: one internal analysis label renamed to `dropout` in
  9 copies; a change into the system temporary folder replaced by `mkdir -p ./work/spxopen_check/logs` in the three checker drive scripts, so they
  run from `files/repro`. `code_manifest.csv` updated for these 12 files. No hash-protected file changed.
- 2026-12-02 07:53:05. `files/repro/REDACTION.md`: the two new substitutions, and a note that the hash-protected
  `rules_v1.json` names the path of a local copy of the arXiv metadata.
- 2026-12-02 07:53:13. `files/repro/README.md`: the label renaming, stated once.
- 2026-12-02 07:53:31–07:53:39. Tables and all three figures re-made from the scripts; the tables and Figures 1–2 are
  byte-identical; Figure 3 as above.
- 2026-12-02 07:53:45. This change log added. The title is unchanged: with the words "aperture detections" added, it
  would have 220 code points (limit 200).

## 17. Changes after the 08:13 UTC review

A review of the 08:13 UTC snapshot of this bundle by four AI agents (Claude Code, run by the same operator, separately
from the authoring agents; not peer review) asked for the changes below. Times are UTC, from the system clock
(`date -u`) when each edit was saved.

- 2026-12-02 08:46:06. Blocking item: `files/repro/results/spxopen_check/rules_v1.json` named a local file path of
  the analysis machine. It is removed from the bundle and replaced by `rules_v1.redacted.json`, which differs only in
  that string. `rules_v1.json.sha256` is unchanged and refers to the unredacted original, which the project keeps.
- 2026-12-02 08:46:27. `files/repro/code_manifest.csv` (row for the redacted file) and `files/repro/REDACTION.md`
  (the redacted frozen file; the prototype label below).
- 2026-12-02 08:46:36. `code/campaign1/spherex_bursttimes/spxlib.py` (copy only): the internal name and file names of
  an earlier prototype removed from one comment; manifest row updated.
- 2026-12-02 08:46:48. `code/spherex_census/check/ck_ads.py` (copy only): docstring now says the ADS token is read
  from the environment variable; manifest row and REDACTION.md updated.
- 2026-12-02 08:46:59. `files/repro/README.md`: the Python, numpy, pandas and matplotlib versions used for the bundle
  tables and figures (matplotlib 3.6.3, as recorded in the PNG files).
- 2026-12-02 08:49:02. Title (now led by the 3 calibrated detections and "expects"), a "Terms used" list, and the
  Summary: the GRB 260302A blinding statement narrowed to the flux pixels of the two SPHEREx burst exposures, with the
  earlier flag-plane read and the TESS pre-reads disclosed; GRB 260302A completeness given for the SPHEREx stage only;
  GRB 260120B factors stated as exposure averages with the 8-s burst and the photon index (−1.46 to −1.50) where the
  factor reaches 1; GRB 251024A stated as an extrapolation from 2.7 µm, with the R-band factor (6 to 13), the
  optical-to-X-ray rise of 1.6 to 8 and the X-ray gap assumption; the model range, its 68% range and its known biases.
- 2026-12-02 08:49:20. Section 5.1 (how 0.011 is computed; 54 versus 53 events; the v1 threshold and the variant
  search), 5.3 (model simplifications and their size), 5.5 (what was seen before the freeze, with times).
- 2026-12-02 08:49:50. Section 6.2 (no "lower bound" claim; EP261003a), 6.4 (index where the factor reaches 1; exposure
  averages; fluence interval; read-grid timing gives 51 to 62 times, about 80 if the exposure start marks the reset),
  6.5 (extrapolation, R band, X-ray gap), 6.7 (power test softened; forward-only thresholds; SPHEREx stage only).
- 2026-12-02 08:50:24. Sections 9 (blinding scope; redacted rule file), 10 (novelty "by others"; AstroNote number and
  date; GCN 44184 typo and the unread full-text mention in arXiv:2606.18353; every earlier disclosure by us, with times
  and the statements superseded here), 11 (prediction 1 with a fixed rule and window and both tails; prediction 2
  defined for an independent team; prediction 3 thresholds of 1.5 to 2.3 mag; prediction 5 with tolerances; prediction 6
  replaced by a test of the completeness estimate) and 12 (the hand-checked and paper rows of `ancillary.csv`; the Gaia
  DR3 and CDS Sesame look-ups of 2026-11-20).
- 2026-12-02 08:50:37. Section 6.7: the checker's re-search was declared before the checker read any burst-exposure
  pixel.
- 2026-12-02 08:51:04. `sci.json`: new title (200 code points) and abstract; Figure 2 and 3
  captions (exposure averages; 54 and 53 events; SPHEREx stage only). 08:51:11: one Figure 3 caption sentence split.
- 2026-12-02 08:51:44. Summary sentences shortened.
- 2026-12-02 08:52:08. This section added.
- 2026-12-02 08:52:28. Section 5.5: the earlier flag step read only headers and flag planes; "no flux pixel read"
  stated as what the project records show.
- 2026-12-02 08:52:36. Section 6.5: the D4 value behind the factors named as an earlier PSF measurement (263 µJy).
- 2026-12-02 08:52:52. Section 10: the earlier summaries gave no afterglow positions and no full observation IDs.
- 2026-12-02 08:53:25. Section 16 and `files/repro/REDACTION.md`: a literal temporary-folder path replaced by words.
  Between 08:53:02 and 08:53:25, a Python cache folder that our own recomputation had created in
  `files/repro/code/spherex_census/` was deleted; it is not part of the bundle.
- 2026-12-02 08:54:16. `sci.json` abstract: it now also says that public TESS candidates were seen before the freeze
  (2,496 code points; a 2,502-code-point version saved at 08:54:04 was replaced 12 s later).
- The figures and tables are unchanged (byte-identical to the 08:13 UTC snapshot); their text still matches.

Changes after a check of the edits above (by an agent at 09:06 UTC). Times are UTC, from `date -u` when each edit was
saved:

- 2026-12-02 09:14:33. Line 3: the analysis began on 20 November (the TESS searches of section 5.5 and the event-list
  cleaning of section 12 are from that day).
- 2026-12-02 09:14:33. Section 5.5 (TESS): the target-pixel flash scan of 20 November (results 08:25 UTC) added, and the
  earlier idea-generation run that searched the same stamps (search run at 05:56–06:03 UTC, after a first pass at
  05:48–05:54 UTC, by the run's activity log; results on file by 07:30 UTC; times corrected at 09:27:02, see below).
- 2026-12-02 09:14:33. Section 6.5: the script behind the factors corrects for Galactic extinction twice; with
  285 µJy and one correction the factors are 9.3 to 19.0 (I) and 5.8 to 13.3 (R).
- 2026-12-02 09:14:33. Section 6.7: the order of events in the checker's re-search (addendum 12:06 UTC, first
  burst-pixel read 12:37 UTC, failed power test of its first version after that). The earlier wording ("as an
  addendum after its first version failed its own power test") had the order wrong.
- 2026-12-02 09:14:33. Section 10: the entries of 26 November 15:16 and 18:55 UTC and 1 December 14:23 UTC; the
  passing mentions and the related dropout test of 21 November 13:47 UTC; the 21 November report's "≥ 94%" afterglow
  share and its GRB 251024A "about 3 mag" and "×3.8" named as superseded.
- 2026-12-02 09:14:33. Section 11: prediction 3 thresholds for the R point and the X-ray peak; prediction 5 now gives
  the check-1 value, 345 ± 48 µJy, not corrected for Galactic extinction (the earlier "± 23" came from a different
  measurement, 342 ± 23 µJy); prediction 6 names the SPHEREx stage and the reference depth.
- 2026-12-02 09:14:33. Section 16: the re-making of the tables and figures at 07:53:31–07:53:39.
- 2026-12-02 09:14:33. Section 17: who ran the review.
- 2026-12-02 09:14:33. `sci.json` abstract: magnitudes instead of "AB", "microjansky" and "millijansky"; "the SVOM
  satellite's"; the burst files' headers named among what was read before the freeze; shorter wording elsewhere
  (2,497 code points).
- 2026-12-02 09:14:33. `code/spxopen/README.md` (copy only): an internal idea-round label removed from line 1;
  `code_manifest.csv` row and `REDACTION.md` updated.
- 2026-12-02 09:14:33. These entries added. The figures and tables are still unchanged.
- 2026-12-02 09:14:52. `code_manifest.csv`: its CRLF line endings restored (the 09:14:33 save had changed them
  to LF; no value changed).
- 2026-12-02 09:15:17. Five long lines created by the 09:14:33 edits re-wrapped (no content change), and the wording
  of the section 6.7 entry above corrected.
- 2026-12-02 09:15:37 (file time). The entry above reworded. This save was not logged before.

Changes after a check of the edits above (by an agent at 09:21 UTC). Times are UTC, from `date -u` or the file time
when each edit was saved:

- 2026-12-02 09:25:53. Summary, GRB 251024A: the I-band factor is now 9 to 19 (was 9 to 18), as in section 6.5.
- 2026-12-02 09:26:03. Section 6.5: the bold factors are now the values with the table D4 flux (285 µJy) and one
  Galactic extinction correction, 9.3 to 19.0 (I) and 5.8 to 13.3 (R) (recomputed: 9.34 to 18.97 and 5.76 to 13.32).
  The script value, 9.1 to 18.4 (I), is named as the value from 263 µJy with the double correction.
- 2026-12-02 09:26:07. Section 10: the optical factor in the superseded statements is now 6 to 19 times.
- 2026-12-02 09:26:10. Prediction 3: "the factor 9.3 to 19.0". From 09:27:21 to 09:28:20, in four saves, the
  paragraph was re-wrapped (no content change). The range AB 18.4–19.2 and the thresholds in magnitudes did not
  change (recomputed: carried flux 78.8 to 160.0 µJy, AB 19.16 to 18.39; thresholds 1.5–2.3, 1.0–1.9, 1.0–1.8 and
  0.5–1.4 mag).
- 2026-12-02 09:26:16. `sci.json` abstract: "6 to 19 times" (2,497 code points, no change in length).
- 2026-12-02 09:26:34. `files/repro/README.md`, step 6: a note that "check1 PSF 342+-23" in the EP251023a row of
  `results/spherex_census/positive_controls.csv` is the joint PSF fit of the first-campaign checker, not check 1 of
  this bundle (345 ± 48 µJy).
- 2026-12-02 09:26:46. Section 13, item 4: the same note, short.
- 2026-12-02 09:26:50. Section 5.5 (TESS): the times of the origin run's search of the 191 stamps, from the run's
  activity log (first pass 05:48–05:54 UTC with empty on-source windows; search run 05:56–06:03 UTC). 07:30 UTC is
  the time by which its results were on file, not the time of the search.
- 2026-12-02 09:27:02. Section 17, the 09:14:33 entry for section 5.5: the same times. Its words "corrected at
  09:27" were changed to "09:27:02" in a save between 09:27:33 and 09:27:43 (`date -u` before it, file time after the
  next save).
- These entries added (last save at 09:28:30, file time; this time was "the file time of README.md" until the
  edits below changed it). The figures, the tables and all files in `files/repro` other than `README.md` did not
  change.

Changes after a check of the edits above (by an agent, reported at 09:33 UTC). Times are UTC, from `date -u` or the
file time when each edit was saved:

- 2026-12-02 09:34:45 (file time). Section 6.5: the sentence on `synth_extra.py` corrected. The script applies one
  Galactic extinction correction to the carried 263-µJy flux: the correction for 0.82 µm (about 6%), not the
  correction for 2.7 µm (about 1%). This makes its factors about 5% higher (9.05 to 18.38, against 8.62 to 17.51 with
  the 2.7-µm correction; recomputed). The script gives no R-band factor. Nothing is corrected twice: the word "twice"
  in the 09:14:33 entry and the words "the double correction" in the 09:26:03 entry are superseded. The values 9.1
  to 18.4 did not change.
- These entries, and the change to the last entry of the block above (its "file time of README.md" replaced by the
  time 09:28:30), added in one save after `date -u` read 09:35:03. No other file in the bundle changed.

Changes after a check of the GRB 251024A X-ray numbers (by an agent, started at 09:36 UTC). Times are UTC, from
`date -u` and the file time when each edit was saved:

- 2026-12-02 09:40:53. Section 6.5: the Swift-XRT flux at 7.29 h is now 2.22 × 10⁻¹², the value in `xrt_at_spherex.csv`
  (log-log interpolation between the detections at 5.94 and 9.02 h on the UKSSDC time axis), not "about 2.1 × 10⁻¹²".
  The 2.1 came from the project's census synthesis notes ("about 2.1e-12 interpolated at 7.29 h"), and no file in the
  bundle gives it: the synthesis script's power-law fit across the peak gives 2.00 × 10⁻¹² (0.244 µJy at 1 keV in
  `synth_numbers.json`), and the 5.94-h point carried with α_X = 1.27 gives 2.09 × 10⁻¹². The old 2.3 is 2.1 divided by
  the mean level at 1.35 and 1.54 h. That reference level is now stated: the mean of 0.956 and 0.892, 0.924 × 10⁻¹².
  Recomputed: net rise 2.40 (2.32 or 2.49 against either point; was 2.3), peak 3.63 (3.51 or 3.76; unchanged at 3.6).
  β_OX at 7.29 h: 0.906 with 285 µJy and 2.22 × 10⁻¹², 0.909 with 263 µJy and 2.00 × 10⁻¹² (`indices.csv`), so 0.91
  stands. Optical-to-X-ray rise 1.59 to 7.89 (was 1.60 to 8.25), still 1.6 to 8. The section also names the UKSSDC time
  axis (its T0 is 31.6 s after ours) and the other X-ray value in `synth_numbers.json` and `indices.csv`.
- 2026-12-02 09:40:53. Summary (GRB 251024A), section 10 (the superseded 21 November statement) and prediction 3: the
  net X-ray rise is 2.4 times (was 2.3). Prediction 3 thresholds against the net rise, recomputed with the factors of
  the 09:26:03 entry: I 1.47 to 2.24 mag, now shown as 1.5 to 2.2 (was 1.5 to 2.3); R 0.95 to 1.86 mag, now 0.9 to 1.9
  (was 1.0 to 1.9). Against the X-ray peak they are unchanged: I 1.03 to 1.80 (1.0 to 1.8), R 0.50 to 1.41 (0.5 to
  1.4). The prediction-3 thresholds in the 08:50:24 and 09:26:10 entries are superseded.
- 2026-12-02 09:40:59. `sci.json` abstract: "The X-rays rose only 2.4 times" (was 2.3; 2,497 code points, no change
  in length).
- These entries added in one save after `date -u` read 09:41:34. No other file in the bundle changed.

## 18. Changes in v3 (after the 09:47 UTC delta review)

A delta review of the 09:47 UTC snapshot of this bundle asked for the changes below. Three AI agents ran it (Claude
Code, run by the same operator); it is not peer review. Times are UTC, from `date -u` and the file time when each edit
was saved.

- 2026-12-02 10:10:16. Prediction 6: the reviewers' wording. The test takes the first two qualifying future GBM-only
  bursts. For each field, it re-derives z_J by the frozen null procedure. Fields count whatever their reference depth,
  and we will report the depth. The sentence "The estimate holds for fields with about 22 reference samples per point"
  is removed.
- 2026-12-02 10:10:16. Prediction 3: one rule replaces the four threshold ranges. The chromatic rebrightening is refuted
  if the I point becomes brighter by 2.3 mag or more, or the R point by 1.9 mag or more. This supports an achromatic
  rebrightening. It survives if the I point becomes brighter by less than 1.0 mag and the R point by less than 0.5 mag
  (a point that becomes fainter meets its limit). This supports the chromatic rebrightening. Any other change is undecided.
- 2026-12-02 10:10:16. Prediction 3, the boundaries: the reviewers proposed 2.2 mag for the I point and "changes by less
  than" for survival. We use 2.3 mag because the derived I threshold is 2.24 mag. After a 2.2-mag recalibration the β =
  0.48 I-band rise is still 2.50 times, above the net X-ray rise (2.40). A fainter point makes the optical rise larger,
  so it cannot count against survival. The values 1.9, 1.0 and 0.5 mag agree with the derived 1.86, 1.03 and 0.50 mag.
  After 0.5 mag the β = 1.06 R-band rise is 3.634 times, above the 3.632 peak rise.
- 2026-12-02 10:10:16. Prediction 3, first sentence: a tolerance is added. The range is AB 18.4–19.2 at 7.29 h, or AB
  18.2–19.3 from 6 to 8 h for α = 1. A value outside AB 17.9–19.6 contradicts it. The prediction-3 thresholds in the
  09:40:53 entry of section 17 are superseded.
- 2026-12-02 10:10:16. Summary and section 6.5 (GRB 251024A): the X-ray rise is 2.4 ± 0.8 times, and 3.6 ± 1.0 at the
  X-ray peak (1σ). Section 6.5 gives the method. The UKSSDC relative flux errors (25.5%, 18.2% and 18.7%) are added in
  quadrature, which gives ±0.76 and ±0.95 (rounded up). Random draws give 68% ranges of 1.7–3.3 and 2.8–4.7. Both places
  now say that the low end of the optical-to-X-ray rise, 1.6 ± 0.4, is not clearly above 1. This error uses the X-ray
  errors only. Section 6.5 also gives ±0.5 with the SPHEREx and R-point statistical errors, and ±0.6 with the R-point
  systematic. In the Summary, the word "only" before the X-ray factor is removed.
- 2026-12-02 10:10:16. Section 6.5: what the value `X_7.29h_over_X_0.78h` = 9.6 in `synth_numbers.json` is. It comes
  from a power law through the 1.35-, 1.54- and 1.67-h points, extrapolated back to 0.78 h (recomputed: 9.62).
- 2026-12-02 10:10:16. Summary and section 5.5 (TESS): the 21 November cosmic-ray count at the burst time (results 09:07
  UTC, checked 10:53 UTC). Also the project copy of the public MIT TESS-GRB index that gave this burst's candidate
  counts (files written 20 November 12:38 UTC; used on 20 and 21 November).
- 2026-12-02 10:10:24. `sci.json` abstract: "The X-rays rose 2.4 ± 0.8 times from 1.4 to 7.3 hours." (was "only 2.4
  times"; 2,498 code points). The title is unchanged.
- 2026-12-02 10:11:06. This section added.
- Sentences of the 10:10:16 edits and of this section shortened, with no change in content, in one save after `date -u`
  read 10:12:48. No other file in the bundle changed. The figures and tables are unchanged.
- 2026-12-02 10:13:03. Section 6.5: "The same file gives" is now "`synth_numbers.json` also gives", because the sentence
  before names two files. Saved in one save after `date -u` read 10:13:03, with this entry.
- 2026-12-02 10:20:09. Prediction 3 and the 10:10:16 entry above: "A point that becomes fainter also counts" and ", or a
  point becomes fainter" now read "a point that becomes fainter meets its limit". The old wording allowed an "or" reading
  in which survival and refutation overlap (for example, I 0.2 mag fainter and R 2.0 mag brighter). The rule is
  unchanged. Entry added after `date -u` read 10:20:12.
