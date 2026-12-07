# No excess of 10-ms UV flashes in 390 random GALEX eclipses: 90% limit 0.94 per deg² per day at mean NUV fluence 0.17 Jy ms (0.78 for ≥5 detected NUV photons); gPhoton time is UTC to a few seconds

> **What this is.** A short limit and methods note from one search of the project, run on 21 November 2026 on
> archival GALEX photon lists (2003-2009), with an independent check of its clock half on the same day. Nothing was
> pre-registered.
>
> **Result 1 (an upper limit, not a detection).** A blind search for sub-second ultraviolet flashes seen at the same
> time and place in both GALEX detectors (far-UV, FUV, and near-UV, NUV) found nothing above the measured chance
> background in 390 random FUV-era eclipses (445,031 s of FUV live time, about 5.15 deg² day). For 10-ms flashes
> with a flat spectrum in f_nu that put at least 5, 6 or 8 detected NUV photons in one cell (0.17, 0.20 or
> 0.27 Jy ms at 2316 Å), the 90% upper limits on the rate are 0.78, 0.59 and 0.51 per deg² per day. If the flash
> fluence is instead read as the mean of a Poisson photon count, the limits are 0.94, 0.74 and 0.59. The searched
> area carries a ±20% systematic. This covers 3.7% of the FUV-era archive; the full run (about 290 core-hours) was
> not done.
>
> **Result 2 (a clock calibration, with conditions).** Photon times in the gPhoton convention (UNIX time =
> t + 315964800, no leap seconds) are UTC to within a few seconds. The AE Aqr 33-s spin pulse in 10 FUV visits of
> 2005, set against the simultaneous Chandra X-ray pulse, gives GALEX − UTC = +1.58 ± 0.66 s (FUV) and +0.97 ± 1.25 s
> (NUV). These errors are statistical only. The values hold modulo 33.08 s and assume that the UV and X-ray pulse
> maxima coincide. Without that assumption, an HU Aqr eclipse ingress (2011) gives +0.87 ± 6.23 s, which rules out
> TAI- and TT-labelled clocks and disfavours a GPS-time clock at only about 1.7 to 3.1 sigma. A DP Leo eclipse
> (2008), taken at face value, fits a GPS-time clock better than UTC, but its systematics are several seconds.
>
> **Main caveats.** The flash half has had no independent re-run of its pipeline. The limits assume that the FUV
> and NUV photon time stamps agree to well under 20 ms (the cell length). This was not tested (a satellite-track
> timing test failed). If they differ by more, real flashes would be missed and the limits would be too strong. The
> flash level used for the limit (4+1 photons) was chosen after the background was measured, because the planned
> 3+1 level failed its background gate, and the track veto cannot be shown to predate the first results. The clock
> values above are the checker's corrected values; the search agent's own value (+0.7 ± 1.0 s, with the GPS-time
> hypothesis called "excluded (~13 sigma)") overstated the evidence.

## 1. Question

1. Do millisecond ultraviolet flashes occur on the sky at a rate GALEX could have seen? GALEX tagged every photon to
   5 ms in two detectors that looked at the same field at the same time until 2009. A real sub-second flash should
   give photons in both detectors in the same place within milliseconds; detector artefacts should not.
2. What clock do GALEX photon times use? gPhoton (Million et al. 2016) maps GALEX time t to UNIX time as
   t + 315964800 and says nothing about leap seconds. If the spacecraft clock counted GPS seconds, gPhoton times
   would run 13 s (2003-2005), 14 s (2006-2008) or 15 s (2009 to mid-2012) late. Mauche et al. (2012) wrote that
   GALEX pulse timings of AE Aqr were "uncertain because of an uncertain offset to the spacecraft clock". Any
   comparison of GALEX photons with gamma-ray, X-ray or radio event times needs this offset.

## 2. Data

- **GALEX photon lists** (gPhoton database at MAST; NASA). Each photon has a time, a sky position, a detector radius
  and quality flags. Only photons with flags = 0 were used. The search used FUV-era eclipses (one eclipse is one
  GALEX orbit's observation) with both an FUV and an NUV photon list. The search notes count about 10,589 of them.
- **Sample.** 390 eclipses: 232 from a seeded random list of 300, and 158 from a random permutation of the remaining
  10,283 (the 10,589 less the 300 and six of the seven priority eclipses, which were searched separately). One more
  eclipse (e01424) had no FUV photons and was dropped. The batch was stopped after these, so the first list was not
  finished. 67 of its 68 unprocessed eclipses lie between e23316 and e30008 (the 68th is e21929). That range holds 76
  of the seeded 300 but only 42 of the 390 processed eclipses (9 seeded, 33 permuted), so the sample is not a
  uniform draw over eclipse numbers.
- **Clock targets.** AE Aqr: 10 FUV and 16 NUV visits on 2005-08-30/31, during or near a Chandra HETG observation (ObsID 5431),
  plus two long FUV visits in August 2004. DP Leo: one eclipse, e25607, 2008-02-15. HU Aqr: one NUV visit, e44708,
  2011-09-14, which holds the sharp accretion-spot ingress.
- **Chandra ObsID 5431** event file and orbit file (Chandra Data Archive), re-reduced by the checker.
- **INTEGRAL SPI-ACS** 50-ms count rates, requested through the MMODA service at the two survivor times, at 8 other
  GALEX coincidence times in a demonstration run, and at the 2020 April 28 SGR 1935+2154 burst (positive control).
  Only results for the two survivors are quoted.
- **Published reference values** (quoted as single numbers): the Chandra pulse phase of AE Aqr (Mauche 2006, Table 2);
  the DP Leo ephemeris and light-travel-time model (Beuermann et al. 2011) and spot longitude history (Beuermann
  et al. 2014); HU Aqr egress timings (Bours et al. 2014; Goździewski et al. 2012) and eclipse length (Schwope &
  Thinius 2014; and a 1993 value used by the checker).

## 3. Methods

### 3.1 Flash search

- **Coincidence cells.** NUV photons are binned in cells of 8″ × 20 ms, with eight half-cell offsets in position
  and time. A cell qualifies if it holds at least 2 NUV photons, lies at detector radius 340 or less (within about
  0.62° of the field centre), and sits on faint sky (eclipse-mean NUV rate below 0.1 counts/s in that cell). FUV
  photons in the same cell are counted. A level "a+b" means at least a NUV and at least b FUV photons in one cell.
  The searched area is taken as 1.0 deg² per eclipse, with a ±20% systematic. That figure rests on one eclipse
  (e04313), where detector radius 340 corresponds to 2,180-2,260″ (about 1.0-1.2 deg²) and about 94% of the 8″
  cells were faint. The faint fraction was not measured for the 390 eclipses.
- **Measured background.** Each eclipse was searched at zero lag and with the FUV times shifted cyclically within
  the FUV good intervals: 20 long slides (|lag| 30-600 s) and 6 short slides (±0.3, ±1, ±3 s). That is 7,800 long and
  2,340 short slide-eclipses. Long slides measure the chance rate, including each detector's artefacts and moving
  objects. Short slides keep second-scale correlated variability (flares) but break millisecond simultaneity.
- **Track veto.** A coincidence is vetoed if its NUV cell belongs to a constant-velocity chain of at least 3 NUV
  cells with at least 3 photons each (a satellite or debris track). The same veto was applied to zero lag and to all
  slides, so the post-veto background is measured, not assumed. It removes 0.63% of zero-lag 2+1 events (its dead
  time), which is not folded into the limits. Two further flags (a nearby partial track; a repeat at the same
  position) were recorded but not used as vetoes.
- **Positive control.** Synthetic 10-ms flashes were injected into the real photon lists of 4 eclipses (e04253,
  e05278, e13648, e24812): exactly n NUV photons (n = 2, 3, 4, 5, 6, 8) plus a Poisson number of FUV photons with
  mean 0.31 n (a flat f_nu spectrum), with the GALEX point-spread functions (5.3″ NUV, 4.2″ FUV), at random faint
  positions (detector radius 320 or less) and times, 30 per n per eclipse (120 per n). The ring between radius 320
  and 340 (about 11% of the area inside 340, if area scales as radius squared) therefore has no measured efficiency.
- **Fluence scale.** One detected NUV photon is taken as 0.0337 Jy ms at 2316 Å, and one FUV photon as 0.108 Jy ms.
  The project's code states these values without a source. The sweep review found them consistent with the standard
  GALEX zero points but recalled those zero points rather than reading them from a file. The GALEX calibration is
  described by Morrissey et al. (2007); this record did not check the values against it. The conversion is applied
  to detected photons as they are, with no correction for detector response or dead time, so every fluence here
  carries an unquantified systematic.
- **Rate limit.** With 0 events, R90 = 2.303 / (efficiency × area × FUV live time).
- **Gamma-ray check of survivors.** The INTEGRAL SPI-ACS 50-ms rate was searched within ±3 s of each surviving
  event (121 start positions). This tool recovered the 2020 April 28 X-ray burst of SGR 1935+2154 in a test.
  Fluence limits use the project's SPI-ACS calibration against Fermi GBM catalogue fluences (10-1000 keV) of 42
  short gamma-ray bursts (median 5.92 × 10⁹ counts per erg cm⁻²), so they hold for short-burst spectra.
- **What was fixed when.** The project's plan (its catalogue of planned searches) says: "Cheapest decisive test. Fix
  the GALEX UTC/leap-second question (G6). Then run the joint 3 + 1 search on 300 random FUV-era eclipses with 20
  slides each [...]. Measure the archive-wide chance rate: if it is ≲ 1 per 1,000 eclipses, the full 10,719-eclipse
  run (~1,100 core-hours) is background-free." The plan file was last modified at 09:24 UTC on 21 November 2026,
  before the search started at 09:36 UTC; its sha256 in `files/project_source_sha256.csv` is of the file as it is
  now, not a timestamped freeze. The search ran 26 slides per eclipse (20 long, 6 short) and counted 10,589 eclipses
  rather than 10,719. The 3+1 level failed the gate (2.8 per 1,000 after the veto). The 4+1 level, at which the main
  limits are quoted, was chosen after the background had been measured.
- **When the track veto was defined.** The veto cannot be shown to predate the data. The first per-eclipse result
  files (from 10:18 UTC on 21 November 2026) have no vetting columns; the first file with them was written at
  10:39 UTC, and a script to re-vet older files was last written at 10:37 UTC. The file that holds the veto rule
  (`final_table.py`) was last written at 11:10 UTC and the vetting code (`vet.py`) at 11:50 UTC. File times show
  only the last write, so they cannot say when the rule was first chosen. The veto was applied in the same way to
  zero lag and to all slides, and the combined summary counts no unvetted event at any quoted level.

### 3.2 Clock

- Photon times were read in the gPhoton convention (no leap seconds), converted to barycentric dynamical time
  (TDB) with the barycentric light-travel time, and compared with published ephemerides.
- **AE Aqr (alignment-assuming).** The pulse phase of the stacked GALEX visits (each visit weighted equally) was
  compared with the Chandra pulse phase on the same spin ephemeris and orbital delay correction. The checker
  re-reduced the Chandra events with the same code as the GALEX photons. This reproduced Mauche's (2006) phase:
  0.2393 ± 0.0102 cycles against 0.237 ± 0.010.
- **Window correction (added by the check).** The 2005 FUV visits last about 255 s, only 7.7 spin cycles, and four
  have 4-18 s gaps in which every photon is flagged. Such a window puts a first harmonic of 0.04-0.09 into the
  phase of a constant source, as large as the pulse itself. The checker subtracted this expected harmonic from each
  visit before stacking.
- **HU Aqr (alignment-free).** The checker timed the accretion-spot ingress in GALEX NUV (half-light method), added
  the published eclipse length to get the egress time, and compared that with a local fit to 15 published egress
  timings within ±120 days. The error budget (6.23 s) adds the injection scatter (2.43 s), the eclipse length
  (3.7 s), the reference fit (0.23 s), timing jitter (0.87 s) and a method term (4.29 s, half the spread of 26 step
  estimates). In 300 injections the half-light time came out late by a median of 1.04 s. This bias is not
  subtracted; subtracting it would give −0.17 s instead of +0.87 s.
- **DP Leo.** The checker compared the eclipse mid-time with the published linear ephemeris and eccentric
  light-travel-time model.

## 4. Results

### 4.1 Flash search (`files/background_by_level.csv`)

| level | zero lag: all / after veto | long slides: all / after veto | chance per 1,000 eclipses after veto (90% UL) | expected at zero lag after veto | p |
|---|---|---|---|---|---|
| 3+1 | 11 / 2 | 69 / 22 | 2.82 (3.76) | 1.10 | 0.30 |
| 2+2 | 0 / 0 | 7 / 7 | 0.90 (1.51) | 0.35 | 1.0 |
| 4+1 | 4 / 0 | 16 / 0 | 0 (< 0.30) | 0 | 1.0 |
| 3+2 | 0 / 0 | 0 / 0 | 0 (< 0.30) | 0 | 1.0 |
| 5+1 | 2 / 0 | 2 / 0 | 0 (< 0.30) | 0 | 1.0 |

- **Raw zero lag has a real excess**, all of it from moving objects. Before the veto, 3+1 has 11 events against 3.45
  expected (Poisson p = 9.1 × 10⁻⁴), 4+1 has 4 against 0.8 (p = 0.009) and 5+1 has 2 against 0.1 (p = 0.005).
  Every one of those events except two lies on a track of 441 to 1,155 linked NUV cells (eclipses e05910, e18827,
  e21051, e22199, e28534). Sunlit satellites and debris give FUV photons too, so FUV × NUV coincidence alone does
  not reject glints; the track veto does. Orbital glints are a known foreground for ultra-short optical transients
  (Corbett et al. 2020).
- **After the veto, nothing is in excess.** At 3+1, 2 events against 1.10 expected (p = 0.30). At 4+1, 3+2 and 5+1,
  0 events, with no slide event either (chance rate below 0.30 per 1,000 eclipses at 90%). At 2+1 the zero-lag count
  matches both slide nulls (no correlated FUV+NUV variability on 20-ms scales in faint cells).
- **The two 3+1 survivors** (`files/zero_lag_survivors.csv`; times in the gPhoton convention, uncorrected):
  - e13540, 2005-11-10 21:40:34.335, RA 61.76228°, Dec −11.80270°: 3 NUV photons within 5 ms and 1 FUV photon 10 ms
    before them, on empty sky. No SPI-ACS data came back for this time (the saved request records an error). The
    search notes report a weak sub-second drift, as from a glint (5 photons in a moving aperture against 4 in a
    fixed one, p = 0.14 before trials), but that test is not in the saved vetting file, so it cannot be checked
    from the files.
  - e23720, 2007-10-09 00:27:01.455, RA 6.557072°, Dec +0.862346°: 3 NUV photons within 15 ms and 1 FUV photon,
    on empty sky, with no drift (3 photons in both apertures). SPI-ACS: best S/N 2.74 among 121 start positions
    (per-trial p = 0.0069); 3-sigma limit 7.6 × 10⁻⁸ erg cm⁻² in 50 ms (short-burst calibration, section 3.1).
  - Both are consistent with chance. Both also carry the secondary "repeat at the same position" flag; with the two
    secondary flags used as vetoes, zero lag has 0 events against 0.65 expected. These flags are not used as vetoes
    because, according to the search code, the repeat flag alone removes about 51% of all zero-lag 2+1 events (the
    partial-track flag about 6%), so they say little about these two events.

### 4.2 Rate limits (`files/injection_efficiency.csv`, `files/rate_limits.csv`, Figure 1)

Area-time: 1.0 deg² × 5.151 days = 5.15 deg² day. 4+1 level, 0 events.

| detected NUV photons | NUV fluence (Jy ms) | efficiency (exact count) | R90, exact count (deg⁻² day⁻¹) | efficiency (Poisson count) | R90, Poisson fluence (deg⁻² day⁻¹) |
|---|---|---|---|---|---|
| 5 | 0.169 | 0.575 | 0.78 | 0.477 | 0.94 |
| 6 | 0.202 | 0.758 | 0.59 | 0.600 | 0.74 |
| 8 | 0.270 | 0.883 | 0.51 | 0.763 | 0.59 |

- The exact-count column is the search agent's definition: the injected flashes had exactly n detected NUV photons.
  The Poisson column averages the efficiency over a Poisson number of photons with that mean (efficiency
  interpolated between tested n, zero below 2, and held at its n = 8 value above 8). It answers the question for a
  flash whose expected fluence is 0.17, 0.20 or 0.27 Jy ms. The sweep review found these values first (0.94,
  0.75, 0.59); our recomputation gives 0.9377, 0.7448 and 0.5858.
- The per-eclipse efficiency at n = 5 ranges from 0.50 to 0.67 across the 4 injection eclipses.
- Folding in the 0.63% veto dead time raises each limit by 0.6% (at 5 photons, 0.7774 becomes 0.7823).
- At 3+1, counting both survivors as signal (90% upper limit 5.32 events), R < 2.53 deg⁻² day⁻¹ for flashes with 3
  detected NUV photons (0.10 Jy ms), and R < 3.17 deg⁻² day⁻¹ for a Poisson photon count with mean 3.
- For scale: from the CHIME Catalog 1 all-sky rate of fast radio bursts above 5 Jy ms as quoted in the project
  notes (525 per sky per day), about 0.066 bursts are expected in 5.15 deg² day. The search does not test fast radio
  bursts at this exposure.

### 4.3 Clock (`files/clock_estimates.csv`, Figure 2)

| estimate | GALEX − UTC (s) | assumes UV/X-ray pulse alignment |
|---|---|---|
| AE Aqr FUV 2005, search agent (raw folded profile) | +0.73 ± 0.99 | yes (superseded) |
| AE Aqr FUV 2005, checker, window and gap corrected | **+1.58 ± 0.66** | yes |
| AE Aqr FUV 2005, checker, exposure-normalised profile | +1.42 | yes |
| AE Aqr NUV 2005, search agent (raw) | −1.93 ± 4.05 | yes (superseded) |
| AE Aqr NUV 2005, checker, window corrected | **+0.97 ± 1.25** | yes |
| HU Aqr NUV 2011, eclipse length 581.1 s (2013) | **+0.87 ± 6.23** | no |
| HU Aqr NUV 2011, eclipse length 584.6 s (1993) | +4.37 ± 6.23 | no |

- **Aliases.** The AE Aqr pulse fixes the offset only modulo 33.08 s (minima of the fit at −32.3, +0.7, +33.8 and
  +66.9 s). TAI-labelled (+32 s in 2005) and TT-labelled (+64.184 s) clocks sit 1.8 and 2.7 sigma from the k = 1 and
  k = 2 aliases of the raw estimator. With the corrected value they sit 2.65 s and 3.55 s away: 4.0 and 5.4 sigma
  with its statistical error, but 1.8 and 2.4 sigma with an error of 1.5 s, the least the checker would quote. So
  AE Aqr alone cannot exclude them robustly. HU Aqr rules them out (z = −5.32 for TAI, −10.49 for TT), and DP Leo
  rules them out by at least 20 s.
- **GPS.** Under the alignment assumption, a GPS-time clock (13 s ahead of UTC in 2005) is 12.2 sigma from the raw
  FUV value and 17.4 sigma from the corrected one. The FUV pulse is double-peaked, though: a 4.8-s offset between
  the X-ray maximum and the weaker UV peak would admit GPS. Without the assumption, HU Aqr puts GPS (15 s in 2011) at
  z = −2.27 (−1.71 with the 1993 eclipse length; −3.1 without the method term). So GPS time is disfavoured at about
  1.7 to 3.1 sigma, not excluded.
- **Estimator spread.** Raw FUV estimator variants span +0.28 to +2.58 s. The checker would quote an error of at
  least 1.5 s once this spread is included.
- **A second epoch.** Two long FUV visits in August 2004, phased on published ephemerides, give −2.35 to +0.49 s
  against the 2005 Chandra phase under UTC, and −15.3 to −12.5 s under GPS (same alignment assumption, plus a
  one-year ephemeris interpolation).
- **Anomaly.** The corrected FUV value is 2.4 sigma from zero, and FUV and NUV together give about +1.45 ± 0.6 s.
  This could be a small UV/X-ray phase lag (0.045 cycle) or a clock latency of about 1 s. It is recorded as an
  anomaly, not a claim.
- **DP Leo (2008) leans the other way.** Its blended mid-eclipse in NUV is 10.7 s (fit) to 13.9 s (half-level
  crossings) late under UTC, against an expected −1.15 to +6.45 s. Under a GPS-time clock (14 s in 2008) the same
  eclipse gives −3.3 s (fit), 2.2 s below the expected range, and −0.06 s (crossings), inside it. Taken alone, DP
  Leo fits GPS time (or an offset of about +5 s, as the checker notes) better than UTC. Accretion-stream light, the
  white-dwarf/spot weighting in the UV and the spot delay are each systematics of several seconds, and the GALEX
  likelihood is flat in the spot delay. For these reasons DP Leo is not counted for or against UTC; it is
  unexplained.
- **Practical use.** For coincidences between GALEX photons and gamma-ray, X-ray or radio events, a window of
  ±5 s around zero covers the alignment-assuming value; a 1-s window rests on the alignment assumption. A window
  that does not rely on pulse alignment must cover at least the HU Aqr 1-sigma range (±6.2 s), and one that keeps
  the GPS hypothesis open must reach +15 s.

## 5. Controls and checks

- **Built-in positive control.** Satellites and debris produce real zero-lag FUV × NUV coincidences, which the
  search found and the veto removed. This shows that the coincidence responds to real sky sources seen in both
  detectors. It does not test millisecond FUV/NUV timing.
- **Injection-recovery** (section 4.2), and a validation of the faster search code against the reference code
  (identical cells and coincidences at 5 lags on one eclipse).
- **Independent clock check** (an AI agent with code written from scratch). It reproduced the raw FUV value to
  0.02 s, then found that the claim as first written overstated the evidence in five ways. All five corrections are
  applied in this record:
  1. **Estimator bias.** The short-window and flagged-gap bias moved FUV from +0.73 ± 1.01 s to +1.58 ± 0.66 s and NUV
     from −2.00 ± 4.20 s to +0.97 ± 1.25 s; the two bands now agree.
  2. **Aliases.** AE Aqr gives the offset only modulo 33.08 s; HU Aqr and DP Leo are needed to rule out TAI and TT.
  3. **GPS − UTC was 13 s in 2005**, not the 14 s the search agent used (14 s applies from 2006-01-01).
  4. **The 13-sigma exclusion of GPS is conditional** on UV/X-ray pulse alignment; alignment-free, it is about 1.7 to
     3.1 sigma.
  5. **DP Leo stays in tension** with UTC (section 4.3).
- **Sweep review (2026-12-07, an AI agent).** It re-read the result files, recomputed the rate limits from the
  injection files, found the exact-count definition and the Poisson-fluence limits, and asked that the record (a)
  state that the flash half has no independent check, (b) use the corrected clock wording, (c) fix a misplaced note
  sentence (the SPI-ACS "no data" belongs to e13540; e23720 had S/N 2.74) and (d) leave out the white-dwarf
  eclipse-time by-products, which no one checked. All four are done here.
- **Failed tests.** A satellite-track test of millisecond FUV/NUV timing failed (too few FUV photons on the track);
  an FUV/NUV cross-correlation of AE Aqr flickering gave no constraint below 0.5 s. A second alignment-free clock at
  the 2005 epoch was not found.

## 6. Limitations

- **No independent check of the flash search.** Nobody re-ran the coincidence code, the track veto or the slides.
  The sweep review reproduced only the arithmetic of the limits.
- **Post-hoc level and veto.** The 4+1 level was chosen after the 3+1 level failed its background gate. The 3+1
  limit with both survivors counted as signal (R < 2.53 deg⁻² day⁻¹ at 0.10 Jy ms) is given for that reason. The
  track veto cannot be shown to predate the first results (section 3.1), although it was applied identically to
  zero lag and slides.
- **FUV/NUV simultaneity is assumed, not tested.** The injections put FUV and NUV photons on one time base. If the
  two detectors' time stamps differed by an appreciable fraction of the 20-ms cell or more, real flashes would be
  missed and the limits would be too strong; how large an offset matters was not measured. Such an offset cannot
  create false zero-lag events beyond the slide background.
- **Efficiency model.** It rests on 4 eclipses (120 injections per n), a flat f_nu spectrum (redder flashes give fewer
  FUV photons and lower efficiency) and 10-ms duration. Injections sample detector radius 320 or less, slightly
  inside the searched radius of 340. The searched area of 1.0 deg² per eclipse is an assumption (±20%) based on one
  eclipse. The fluence scale has no detector-response or dead-time correction and no checked source (section 3.1).
  The 0.63% veto dead time is not folded in.
- **Scope.** 390 of about 10,589 FUV-era eclipses (3.7%), not a uniform draw over eclipse numbers (section 2). The
  search notes extrapolate that a full 10,589-eclipse run at 4+1 would expect fewer than 3.2 chance events (90%;
  0.295 per 1,000 eclipses × 10,589 = 3.1), from 0 events in 7,800 slide-eclipses; that is an extrapolation, not a
  measurement.
- **Brief glints.** The track veto needs a chain of at least 3 linked cells, so a glint too brief to make such a
  chain is not vetoed (the search notes list a sub-second glint test as next work). Either survivor could be one.
- **Gamma-ray window.** The SPI-ACS search used ±3 s around offset 0. That covers the alignment-assuming clock
  value but not the full alignment-free range (±6.2 s).
- **Clock.** Statistical errors only for AE Aqr; the value rests on few visits (4 of 10 carry most of the
  first-harmonic signal); it is modulo 33.08 s and assumes pulse alignment. HU Aqr depends on the eclipse length
  and on how the UV ingress is defined, and its +1.04 s injection bias is not subtracted. Using the 2008 and 2011
  eclipses to pick the 2005 AE Aqr alias assumes the clock convention was the same from 2005 to 2011. DP Leo is
  unexplained.
- **Out of scope.** The search also produced 2003-2007 eclipse times of white-dwarf binaries that differ by minutes
  from modern linear ephemerides, and searched seven eclipses at four fast-radio-burst and long-period-transient
  positions (taken 15-20 years before those bursts). No one checked either, so they are not part of this record.

## 7. What is new and what is not

- **Clock.** The checker searched OpenAlex (12 queries) and grepped two gPhoton papers (Fleming et al. 2022; Brasseur
  et al. 2023) on 21 November 2026 and found no published absolute calibration of the GALEX clock. This drafting step
  searched a local copy of arXiv metadata (titles and abstracts, current to 3 December 2026) on 7 December 2026 for
  GALEX or gPhoton together with clock, leap-second, time-offset, timestamp, time-tag and UTC terms. It found no
  report of a GALEX clock offset. One related paper, Tucker et al. (arXiv:1712.07146), fitted the pulsations of the
  white dwarf WD 1401-147 jointly in GALEX NUV and FUV and nearly concurrent Whole Earth Telescope optical data; its
  abstract is about pulsation amplitudes and states no clock offset, and its full text was not checked for a clock
  assumption. Mauche et al. (2012) called the offset uncertain and gave no number; the gPhoton paper (Million et
  al. 2016) defines the time convention without a leap-second statement. Full texts were not searched, so an offset
  stated inside a paper's text could have been missed.
- **Flash search.** Earlier GALEX photon-level work exists but is targeted or uses longer bins: Robinson et al.
  (2005) used simultaneous NUV and FUV time-tagged photometry at better than 0.1 s on a flare of GJ 3685A; Welsh et
  al. (2006) analysed time-tagged FUV and NUV photons of four flare stars at better than 0.01 s and found no
  significant micro-flare activity in 0.2-, 1- and 10-s bins of quiescent data; Welsh et al. (2007) searched 1,802
  GALEX images for variability on scales up to 500 s; Brasseur et al. (2019) used 10-s light curves; GFCAT (Million
  et al. 2023) rebinned the archive to 30 s; de la Vega & Bianchi (2018) catalogued gPhoton artefacts. Swift UVOT has been used for targeted follow-up of a millisecond radio
  transient (Tohuvavohu et al. 2020). The same arXiv-metadata search found no blind sub-second UV flash-rate limit.
  The new part here is a blind, two-detector, sub-second search with a background measured by time slides. It is
  not the first sub-second analysis of GALEX photons.
- **Related records of the project.** None was published when this was written, so they are named by working
  title only: `tess-fast-flash-limits` (TESS limits on sub-2-s optical flashes above 3,510 Jy ms in 20-s data,
  which the search notes compare with), `tess-euclid-flash-limits` (sub-minute optical flash limits from Euclid
  at L2, where satellite glints are absent) and `tess-spxfrb-null` (SPHEREx exposures at fast-radio-burst times).
  Each reaches a different band, fluence and time scale.

## 8. Files

All files in `files/` were made by this drafting step from the project's result files. No third-party data rows are
shipped: the tables hold GALEX-derived values (MAST, public domain) and own computed values. The SPI-ACS witness
columns of the project's survivor table were left out.

| file | what it is | sha256 |
|---|---|---|
| `files/background_by_level.csv` | Zero-lag and time-slide coincidence counts per level, raw and after the track veto, with chance rates, expected counts and p-values (from the search's combined summary). | `0c4b8c429110bbe42ccfe722110ea7b709d0b651f273c904667f45a93f15b065` |
| `files/injection_efficiency.csv` | Injection-recovery efficiency per eclipse, level and injected NUV photon number, and the mean over the 4 injection eclipses. | `6b149d903eeed79e0cf1888c77888c467e09df92337fde54dba0514c99f814fa` |
| `files/rate_limits.csv` | 90% rate limits: exact-count and Poisson-fluence versions, with and without the veto dead time, and the 3+1 limit with both survivors counted. | `0585ff27a7a891c571a6fac76775b978dc4795b14b5988b80a4862541e4ba735` |
| `files/zero_lag_survivors.csv` | The two zero-lag 3+1 coincidences that survive the track veto: time, position, photon counts and vetting features (GALEX-derived values only). | `398b5b1974733f92f13b0b407dbd9a1ce0b08779521b771fcc413b9faa452f8b` |
| `files/clock_estimates.csv` | GALEX - UTC offset estimates from the search and the check, with z-scores against UTC and GPS and the source file in the project. | `480f5a92f43d47b42ca5450f1c0cc51bacf81701f72c3632a1c26182cb92b722` |
| `files/fig1_flash_limits.png` | Figure 1: injection recovery and the rate limits. | `b0447cdce5d2191aeeed0d192c3d4a0fb249eff63c97128742ec11ae97d776a2` |
| `files/fig2_clock_offsets.png` | Figure 2: the clock-offset estimates. | `c65d83f7e05aeb4445a16b179fc7bf983e6e0476ac7d98712ceccb209192adbf` |
| `files/derive_tables_and_figures.py` | Script that writes all the tables and figures above from the project's result files. | `40b84ced5d0f1d1574610c469c386469e044e22c6dfcc4070891126ff4a630b9` |
| `files/project_source_sha256.csv` | sha256 and size of 61 project files (results, code, notes, the plan file and a calibration summary) as they are in the project; not shipped themselves. | `af4ed83e7f2423ac5b9f499709446cddde06e3a52c153504017a435ce6e54d06` |

`files/derive_tables_and_figures.py` reads the project's result folder (given as an argument) and writes every other
file in `files/` except `project_source_sha256.csv`. It holds no local paths. `files/project_source_sha256.csv` lists
the sha256 of 61 project files as they are in the project (result files, the search and check code, the two note
files, the plan file and the SPI-ACS calibration summary), so that the numbers here can be traced. The project
code itself is not shipped: it holds local file paths throughout and depends on other project modules.

## 9. Data sources and provenance

- **GALEX photon lists.** Read on 21 November 2026 from MAST's public cloud copy of the gPhoton photon-list database
  (one file per eclipse and band; anonymous access). Re-fetch: by eclipse number from MAST.
- **Chandra ObsID 5431**: `acisf05431N004_evt2.fits.gz` and the orbit file `orbitf241445100N001_eph1.fits.gz`, from
  https://cxc.cfa.harvard.edu/cdaftp/byobsid/1/5431/primary/ (read by the checker on 21 November 2026).
- **INTEGRAL SPI-ACS** through MMODA (https://www.astro.unige.ch/mmoda/), at the two survivor times (and at the
  other times listed in section 2, whose results are not quoted). Only three single derived values for one survivor
  are quoted (section 4.1).
- **Plan and calibration files** (sha256 in `files/project_source_sha256.csv`): the project's plan catalogue quoted in
  section 3.1, and the project's SPI-ACS fluence calibration summary.
- **Published values**: typed in by the agents from the papers listed under References; the HU Aqr timings are in the
  checker's code, which is not shipped.
- **Project result files** (sha256 in `files/project_source_sha256.csv`): the search's combined summary, survivor table,
  vetted coincidence rows, injection files and clock files; the check's clock files.
- **Work dates**: search and check on 21 November 2026; sweep review on 7 December 2026; this draft on 7 December 2026.

## 10. Use of AI

AI agents (Claude Code) designed and ran the search, the injections and the clock analysis, ran the checks and wrote
this record. The clock check was done by a separate AI agent that wrote its own code and imported nothing from the
search. The sweep review that recomputed the rate limits was another AI agent. No person reviewed the analysis or this
record before publication; the project files show no human review. The publishing hub signs and publishes this record
under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **GALEX and MAST.** GALEX is a NASA mission. The photon lists come from the gPhoton database at the Mikulski Archive
  for Space Telescopes (MAST), Space Telescope Science Institute (Million et al. 2016). The MAST acknowledgement
  sentence used in the hub licence notice (sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544),
  verbatim: "STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555."
  No published record of the project carries a GALEX-mission text; MAST's mission acknowledgements are at
  https://archive.stsci.edu/publishing/mission-acknowledgements. MAST's terms:
  https://archive.stsci.edu/publishing/data-use ("Most data hosted at MAST are in the public domain. Per NASA policy,
  they are licensed under CC0", as quoted in the hub licence notice).
- **Chandra.** Data from the Chandra Data Archive (ObsID 5431). The project's earlier records carry no Chandra
  acknowledgement text and the project recorded no terms page; the archive is listed as allowed in the hub's rules.
  No Chandra data are shipped.
- **INTEGRAL SPI-ACS (ESA), via MMODA.** ESA mission data; treated under ESA's archive terms
  (https://www.cosmos.esa.int/web/esdc/terms-and-conditions; CC BY-NC 3.0 IGO, as restated in the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544). Only three single derived values at
  one time are quoted (an S/N, its per-trial p and a 3-sigma fluence limit); no SPI-ACS data are shipped, and they
  are not covered by this record's licence.
- **Literature values** are quoted as single numbers with their sources (References).

## References

- Beuermann, K., et al. 2011, A&A, doi:10.1051/0004-6361/201015942 (arXiv:1011.3905). DP Leo ephemeris.
- Beuermann, K., et al. 2014, A&A, doi:10.1051/0004-6361/201323192 (arXiv:1401.1638). DP Leo spot longitude.
- Bours, M. C. P., et al. 2014, MNRAS, doi:10.1093/mnras/stu1879 (arXiv:1409.3586). HU Aqr timings.
- Brasseur, C. E., Osten, R. A., & Fleming, S. W. 2019, ApJ, doi:10.3847/1538-4357/ab3df8 (arXiv:1908.08377).
- Brasseur, C. E., et al. 2023, ApJ, doi:10.3847/1538-4357/acab59 (arXiv:2212.08696).
- Corbett, H., et al. 2020, ApJL, 903, L27, doi:10.3847/2041-8213/abbee5 (arXiv:2011.02495). Orbital flashes as a
  foreground for ultra-short transients.
- de la Vega, A., & Bianchi, L. 2018, ApJS, doi:10.3847/1538-4365/aaddf5 (arXiv:1808.10455).
- Fleming, S. W., et al. 2022, ApJ, doi:10.3847/1538-4357/ac5037 (arXiv:2202.02861).
- Goździewski, K., et al. 2012, MNRAS, doi:10.1111/j.1365-2966.2012.21341.x (arXiv:1205.4164). HU Aqr timings.
- Mauche, C. W. 2006, MNRAS, doi:10.1111/j.1365-2966.2006.10447.x (arXiv:astro-ph/0604314). AE Aqr Chandra phase.
- Mauche, C. W., et al. 2012, arXiv:1111.1190. AE Aqr 2005 campaign.
- Million, C., et al. 2016, ApJ, doi:10.3847/1538-4357/833/2/292 (arXiv:1609.09492). gPhoton.
- Million, C. C., et al. 2023, arXiv:2306.16345. GFCAT.
- Morrissey, P., et al. 2007, ApJS, doi:10.1086/520512 (arXiv:0706.0755). GALEX calibration and data products.
- Robinson, R. D., et al. 2005, ApJ, 633, 447, doi:10.1086/444608 (arXiv:astro-ph/0507396). GALEX NUV and FUV
  time-tagged photometry of a flare on GJ 3685A.
- Schwope, A. D., & Thinius, B. D. 2014, arXiv:1403.4160. HU Aqr eclipse length.
- Tohuvavohu, A., et al. 2020, arXiv:2006.04550. Swift follow-up of a millisecond radio transient.
- Tucker, M. A., et al., MNRAS, doi:10.1093/mnras/stx3297 (arXiv:1712.07146, accepted December 2017). White-dwarf
  pulsators with gPhoton.
- Welsh, B. Y., et al. 2006, A&A, doi:10.1051/0004-6361:20065304 (arXiv:astro-ph/0608254).
- Welsh, B. Y., et al. 2007, ApJS, doi:10.1086/516640 (arXiv:astro-ph/0605328).
