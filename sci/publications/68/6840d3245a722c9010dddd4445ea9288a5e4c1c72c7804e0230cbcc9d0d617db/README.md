# XRT 200515: the listed "UTC" flare start is consistent with TT (as UTC it is 61 s after the first X-ray photon); no INTEGRAL SPI-ACS excess at the onset (3σ < 1.2e-7 erg/cm² in 0.1 s, hard spectrum)

> **What this is.** A timing note with gamma-ray upper limits for the fast X-ray transient XRT 200515, found in
> Chandra observation (ObsID) 23022 by Dillmann et al. (2025, MNRAS 537(2), 931; arXiv:2412.01150). Their Table 8
> lists the flare start as "Flare start time t0 (UTC) 2020-05-15 18:36:46". The archival Chandra event file time-stamps
> events in Terrestrial Time (TT). Its first onset photon arrived at 18:36:54.517 TT, which is 18:35:45.333 UTC at
> Chandra and 18:35:44.995 UTC at the geocentre.
>
> **Main result.** Read as UTC, the listed t0 is 61.005 s after the first onset photon (geocentric), after the whole
> 3-frame X-ray spike. Read as TT, it is 8.517 s before that photon. The same table's observation start is correctly
> converted to UTC. So the listed flare start is consistent with a TT time labelled UTC (TT - UTC = 69.184 s). It is
> not "69 s late". The paper's own Fig. 15 light curve, which runs from t0 to t0 + 920 s, contains the three-frame
> spike; that is not possible if t0 is read as UTC, and it fits the TT reading. At the event-file onset, INTEGRAL
> SPI-ACS shows no significant excess (best S/N 2.78 in a 2-s box; per-trial p 0.0038-0.0119 across the six box
> widths; about 0.18 after correcting for the ±7-s window and the six widths with effective trials; the conservative
> Sidak values are 0.66-0.97). The 3-sigma fluence limits for a hard, GRB-like spectrum are 8.5e-8 erg/cm² in 50 ms
> and 1.2e-7 erg/cm² in 0.1 s. At the distance of the Large Magellanic Cloud (LMC, 50 kpc) that is E_iso < 2.6e40 and
> < 3.5e40 erg.
>
> **Main caveats.** The paper does not say how t0 was derived. Why the TT reading is 8.5 s early is not known. A 20-s
> grid anchored at the observation start (TSTART) has an edge that rounds to the listed value. But the paper's "around
> 23.5 ks into the observation" points to a different time origin (the good-time-interval start), and with that origin
> the edge does not fit. The explanation is post hoc and unconfirmed. The SPI-ACS limits exclude a giant-flare initial
> spike of 1e44 erg or more only if the source is in the LMC or in a host within about 3.1 Mpc for a spike of 50 ms or
> less, or 2.7 Mpc at the 0.1-s headline limit (31 and 27 Mpc for 1e46 erg; median calibration). The paper places its
> giant-flare option behind the LMC, in a low-redshift galaxy, and already argued against a magnetar in the LMC. So
> this record does not overturn the paper's conclusions. It adds the event-file onset time in UTC and a sub-threshold
> limit at that time. The SPI-ACS calibration is a single direction-blind median. The project's own Fermi GBM search
> found an unconfirmed sub-threshold excess at 50-300 keV (S/N 4.75; p 0.037 for its width within the ±7-s window and
> 0.046 in a post hoc hour test over 5 of the 7 searched widths; about 2 sigma). SPI-ACS and Swift-BAT do not support
> it.
>
> **Detection, limit or null.** A timing comparison and upper limits; no detection. The GBM excess is an unconfirmed
> hint.
>
> **Pre-registration.** None. No rule was frozen in a file before the data were read.
>
> **Checks.** An adversarial check with three lenses ran on 2026-12-07. The publishing hub's network checks (paper text,
> event-file header, errata, provider terms) also ran on 2026-12-07. The record was fact-checked by the tess project's
> AI agents on 2026-12-07; GO after the provenance-disclosure fix (sections 5.2 and 5.6). All reviews were run by AI
> agents; no person reviewed the record.

## 1. Question

Dillmann et al. (2025) list the start of XRT 200515 as 18:36:46 UTC. Is that the time the X-rays arrived? If not,
what time should be used to search other instruments' data? And at that time, did INTEGRAL's SPI-ACS or Fermi's GBM
record a hard gamma-ray spike like the initial spike of a magnetar giant flare? The question matters mainly to anyone
who searches other instruments' data at the listed time.

## 2. Data

- **Chandra ACIS, ObsID 23022.** The level-2 event file `acisf23022N003_evt2.fits.gz` and the orbit file
  `orbitf705758705N001_eph1.fits.gz`, from the Chandra Data Archive (CDA). The project read them on 2026-11-21; its
  copies were later deleted. The publishing hub re-fetched both on 2026-12-07 (sha256 in section 9) and re-read the
  header and the onset.
- **Dillmann et al. (2025).** arXiv:2412.01150 v1 (2 Dec 2024) and v2 (4 Mar 2025). The v2 PDF is the MNRAS version of
  record (its page 1 reads "MNRAS 537, 931–955 (2025)"). Both were read by the hub on 2026-12-07.
- **INTEGRAL SPI-ACS.** 50-ms count rates of the SPI anti-coincidence shield, from the MMODA service of the University
  of Geneva, fetched by the project on 2026-11-21. Windows: 300 s either side of 18:35:48.0 UTC, of 18:36:46 UTC
  (comparison) and of 18:35:44.753 UTC (sibling lane). The SPI-ACS controls and the calibration came from further
  queries to the same service (section 9). No sha256 was recorded, and the files were later deleted.
- **Fermi GBM.** Continuous time-tagged events (CTTE) for the hour and the daily position history (poshist), from
  HEASARC.
- **Swift-BAT.** Rate data of observation 00080002003, its attitude file and the BAT calibration files (teldef and
  aperture), from HEASARC.
- **SPI-ACS calibration.** The project's calibration on 42 short GRBs: SPI-ACS net counts against the GBM catalogue
  fluence (10-1000 keV). Median 5.92e9 counts per erg/cm² (16-84%: 3.53e9 to 8.62e9). A soft value of 2.1e9 (2.06e9
  rounded) comes from the X-ray burst of SGR 1935+2154 on 2020 April 28: SPI-ACS net counts over the Konus-Wind
  fluence of 7.63e-7 erg/cm² (20-200 keV) reported in GCN Circular 27669. That fluence is taken from the project's
  notes (`notes/affordances/photon_events.md`). The project has no copy of the circular, and the value was not
  checked against it; re-fetch GCN 27669 to confirm.

## 3. Methods

### 3.1 Onset time from the event file

The project's onset rule (a sibling analysis lane, 2026-11-21) works on events within 17.54 arcsec of the source at
0.5-7 keV. It finds Bayesian blocks and takes the first block with at least 10 times the quiescent rate and at least
3 events. The first onset photon is the first event of that block, after stepping back over earlier events closer
than about one frame. The source region holds 226 events; the onset block holds 39.

Times are converted as follows:
- MET (mission elapsed time) is seconds since MJD 50814.0 in TT.
- UTC = TT - 69.184 s (37 leap seconds plus 32.184 s).
- The geocentric time adds Chandra's light time toward the source, -0.338360 s, computed from the eph1 orbit.
- With TIMEPIXR = 0.5, an event's time is the middle of its 3.14104-s ACIS frame.

### 3.2 Comparing the listed t0 with the event file

The listed value "18:36:46" is compared with the event file in two readings: as UTC, and as TT (a spacecraft clock
reading). This record's build script recomputes all times with plain arithmetic from the stored onset values and the
header constants (section 5.5).

### 3.3 SPI-ACS search

The project's code (2026-11-21) did the following:
- It corrected for light travel time: the wave front reached INTEGRAL 0.417 s after the geocentre.
- It searched boxes of 0.05, 0.1, 0.2, 0.5, 1 and 2 s whose geocentric start lies within ±7 s of 18:35:48.0 UTC, i.e.
  18:35:41.0 to 18:35:55.0. That covers the onset frame and the brightest frame.
- Background: a quadratic fit to bins more than 15 s from the expected arrival.
- Noise: 1.4826 times the median absolute deviation of box sums away from the window.
- The per-trial p is the fraction of off-window boxes with an S/N at least as high. The code's global p is a Sidak
  correction over the 281 overlapping box starts. That correction is conservative.
- The 3-sigma upper limit is (net counts, if positive, plus 3 sigma) divided by the calibration.
- E_iso = 4 pi d² times the fluence, at d = 50 kpc (4 pi d² = 2.99e47 cm²).

The same search was run around the listed t0 read as UTC (box starts 18:36:46 ±10 s).

### 3.4 Fermi GBM and Swift-BAT

- **GBM** (project code, 2026-11-21). It used the NaI detectors within 60° of the source, at 50-300 keV, with box widths
  of 2 ms to 2.048 s whose start lies within ±7 s of 18:35:48.0 UTC.
  - The fluence calibration comes from two extragalactic giant flares, GRB 200415A and GRB 231115A: 1.64e8 and
    2.50e8 counts per erg/cm² per unit cosine weight; the geometric mean is used.
  - A look-elsewhere test, written after the excess had been seen, took the minimum p over 5 of the 7 searched widths
    (0.016-2.048 s; the 2-ms and 8-ms boxes were left out) and compared it with 195 blocks of 14 s in the same CTTE
    hour.
  - A crude localisation fitted a cosine response to the 12 NaI detectors.
- **Swift-BAT** (project code, 2026-11-21). The source's position in the BAT field was computed from the attitude file
  and the calibration files. The rate data were read at the time of the GBM excess.

### 3.5 What was decided when

- Nothing was frozen in a file before the data were read.
- The ±7-s window around 18:35:48.0 and the box widths are the inputs of the project's first recorded SPI-ACS and GBM
  runs at the event-file onset.
- The project's notes call the GBM window and widths pre-registered. But the 195-block hour test was written after the
  GBM excess had been seen (file times: GBM result 09:50 UTC, hour-test script 09:55 UTC). It also left out the 2-ms
  and 8-ms widths of the first search (the 2-ms box had the highest S/N in the window, 6.28, with a per-width global
  p of 0.140). An earlier per-width version of the hour test, run minutes before, gave a tail fraction of 0.005 for
  the 0.256-s width; this record quotes the more conservative test.
- The timing comparison with Table 8 was not planned; it came from re-deriving t0.

## 4. Results

### 4.1 What the paper lists

These quotes are from the version of record (arXiv v2 PDF, read by the hub on 2026-12-07); v1 has the same wording
(apart from small spelling differences, such as "lightcurve" in v1).

- Table 8, p14/944: "Observation start time (UTC) 2020-05-15 11:45:37" and "Flare start time t0 (UTC)
  2020-05-15 18:36:46". The MNRAS HTML page shows the same rows (read through a summarising fetch tool).
- The only definition of t0, p14/944: "the beginning of the flare (t0)".
- The stated binnings:
  - Fig. 14 uses 20-s bins, and "The zero start time is taken as the start of the Chandra observation ObsID 23022".
  - Fig. 15 uses 3.2-s bins, and "The zero start time is taken as the flare start time t0".
  - The text says the flare starts "at around 23.5 ks into the observation".
- The interval the paper analyses starts at t0. Its wavdetect image covers "the time interval from the beginning of the
  flare (t0) until a time t0 + 920 s" (p14/944). Fig. 15 shows the light curve "for the time interval t0 + 920 s", and
  "The light curve exhibits a spike in the count rate across only 3 bins (with a total of 4, 31, and 9 counts,
  respectively)" (p14-15/944-945). The spectrum was extracted "only from the time interval t0 + 920 s" (p15/945).
- The counterpart search, section 4.3.4, p16/946: "no significant X-ray or γ-ray events in the field around the X-ray
  source coordinates and flare start time t0 reported in Table 8 were detected by" Fermi, Swift-BAT, INTEGRAL or MAXI.
  No time window, method or threshold is stated.
- The giant-flare option, p17/947: "if XRT 200515 is a GMF, it must be located behind the LMC, in a low-redshift
  galaxy". The introduction ("behind the Large Magellanic Cloud (LMC)", p2/932) and the conclusions ("behind the LMC",
  p18/948 and p19/949) agree. The paper places only its Type I X-ray burst option in the LMC.
- The paper does not rank its options. Section 4.3.9 gives "the two most likely scenarios" (a giant flare behind the
  LMC, or a Type I X-ray burst in the LMC; p18/948), and the conclusions list the scenarios "in no particular order"
  (p19/949).

### 4.2 Event-file times

From `files/onset_timing.csv`:

| Quantity | Time |
|---|---|
| First onset photon, MET 705955014.517038 | 18:36:54.517 TT = 18:35:45.333 UTC at Chandra |
| First onset photon, geocentric | 18:35:44.995 UTC |
| Onset frame (geocentric) | 18:35:43.424 to 18:35:46.565 UTC |
| Brightest frame (geocentric) | to 18:35:49.706 UTC |
| Next frame (geocentric) | to 18:35:52.847 UTC |
| TSTART, MET 705930405.82746 | 11:46:45.827 TT = 11:45:36.643 UTC |

Counts per frame, from the hub's re-read of the archive file on 2026-12-07:

| Band and aperture | Onset frame | Brightest | Next | Following |
|---|---|---|---|---|
| 0.5-7 keV, circle r < 17.54″ (the project's) | 4 | 30 | 9 | 1 |
| 0.3-7 keV, 20″×15″ ellipse, 6 orientations | 4 | 30 to 32 | 9 | 1 |
| all energies, r < 17.54″ | 5 | 30 | 9 | 1 |

The paper's "4, 31, and 9" (0.3-7 keV, 15×20-arcsec ellipse of unstated orientation) is reproduced at some
orientations. The difference from 30 is a choice of aperture. Without an energy cut the onset frame has 5 counts,
because one event is at 7.71 keV.

### 4.3 The listed t0 under two readings

| Reading of "18:36:46" | Compared with | Offset (s) |
|---|---|---|
| UTC | first photon at Chandra | +60.667 |
| UTC | first photon, geocentric | +61.005 |
| UTC | onset-frame start, geocentric | +62.576 |
| TT | first photon at Chandra | -8.517 |
| TT | onset-frame start at Chandra | -6.947 |
| TT | onset-frame start, geocentric | -6.608 |

- **Read as UTC**, the listed t0 falls 61.005 s after the first photon (geocentric) and 53.153 s after the end of the
  3-frame spike (18:35:52.847 geocentric). That is after the "<10 s" burst the paper describes.
- **Read as TT**, it falls 8.5 s before the first photon.
- **The paper's own use of t0 points the same way.** The paper's Fig. 15, its wavdetect image and its spectrum use the
  interval from t0 to t0 + 920 s (p14-15/944-945), and Fig. 15 shows the three-bin spike ("4, 31, and 9 counts")
  inside it (section 4.1). Read as UTC, t0 is 53 s after the last spike frame ends, so that interval could not contain
  the spike. Read as TT, 3.2-s bins starting at t0 put the three spike frames (event times t0 + 8.517, + 11.658 and
  + 14.799 s) in the third, fourth and fifth bins, one frame per bin (`files/onset_timing.csv`).
- **The observation start is correct UTC.** The table's observation start (11:45:37) is TSTART correctly converted to
  UTC (11:45:36.643). So the same table has one time in UTC and one that is consistent with a TT reading.
- **Barycentring does not explain it.** The barycentric light travel time is -14.126 s (astropy built-in ephemeris).
  That puts the first photon at 18:36:40.055 TDB, 5.9 s before the listed value, so the listed value is not a
  barycentric onset time either.
- **A possible reason for the 8.5 s (post hoc, unconfirmed).**
  - Read as TT, the listed value is MET 705955006.000, which is TSTART + 24600.173 s.
  - A 20-s grid anchored at TSTART, the binning the paper states for Fig. 14, has an edge at TSTART + 24600 s =
    18:36:45.827 TT. That is the start of the bin holding the first photon (bin 1230), and it rounds to 18:36:46.
  - The same holds for any bin width of 10 s or more that divides 24,600 s.
  - **Against this:** the paper's "around 23.5 ks into the observation" matches the onset's offset from the start of
    the S4 good-time interval (23.484 ks; GTI start MET 705931530.737) rather than from TSTART (24.609 ks). A 20-s
    grid anchored at the GTI start would put the onset bin's start at 18:36:50.737 TT, not 18:36:46 (hub check).
  - So the explanation stays post hoc. The paper does not say how t0 was derived. Only its authors could say.
- **Effect on the paper's counterpart search** (a conditional, not a finding). The paper does not state the time window
  of its counterpart search. If a search was centred on t0 read as UTC, it was centred 61 s after the onset.

### 4.4 INTEGRAL SPI-ACS at the event-file onset

Geometry and data quality:
- The source was 23.4° from the Earth's centre as seen from INTEGRAL (Earth's angular radius 2.7°), so it was not
  occulted.
- The window has no data gaps. The median background is 6,788 counts per 50 ms.

From `files/spiacs_onset_limits.csv` (box starts 18:35:41.0-55.0 geocentric UTC):

| Box width (s) | Best S/N | Per-trial p | Sidak p (281 starts) | 3σ UL, hard (erg/cm²) | 3σ UL, soft (erg/cm²) | E_iso UL, hard, 50 kpc (erg) |
|---|---|---|---|---|---|---|
| 0.05 | 2.57 | 0.0067 | 0.849 | 8.543e-8 | 2.408e-7 | 2.556e40 |
| 0.1 | 2.40 | 0.0103 | 0.945 | 1.179e-7 | 3.324e-7 | 3.527e40 |
| 0.2 | 2.61 | 0.0063 | 0.828 | 1.725e-7 | 4.862e-7 | 5.159e40 |
| 0.5 | 2.67 | 0.0038 | 0.661 | 2.847e-7 | 8.026e-7 | 8.517e40 |
| 1 | 2.35 | 0.0119 | 0.966 | 3.698e-7 | 1.043e-6 | 1.106e41 |
| 2 | 2.78 | 0.0049 | 0.745 | 5.621e-7 | 1.585e-6 | 1.681e41 |

- **No significant excess.** The best box by S/N is 2 s from 18:35:51.02 geocentric: S/N 2.78, per-trial p 0.0049.
  The 0.5-s box has a lower per-trial p (0.0038).
  - The project's Sidak value (0.745) treats 281 overlapping starts as independent, so it is too conservative.
  - Effective trials (independent starts = window span / box width; columns `n_independent_starts` and
    `p_effective_trials` in `files/spiacs_onset_limits.csv`) give 0.0335 for the 2-s width alone, the smallest of
    the six widths, and 0.18 across the six widths (Sidak over six of that smallest value). The adversarial check's
    estimates were about 0.034 and 0.19. The smallest Sidak p across widths is 0.661.
  - None is significant.
- **Headline limit.** We quote 0.1 s as the headline: 1.2e-7 erg/cm², E_iso < 3.5e40 erg at 50 kpc. A spike of 50 ms
  or less can straddle two 50-ms bins. The soft-spectrum limit at 50 ms is 2.4e-7 erg/cm² (E_iso < 7.2e40 erg).
- **At the listed t0 read as UTC** (box starts 18:36:46 ±10 s), the best box by S/N is 0.2 s from 18:36:51.725: S/N
  3.90, per-trial p 0.0003, Sidak p 0.102. All six widths have S/N 3.27-3.90 there, more than at the onset. With the
  same effective-trials method, the smallest value is 0.0036 (2-s box from 18:36:51.675) and the value across the six
  widths is 0.021 (hub arithmetic, from the same columns). That is about 2 sigma at most, in a window that was searched
  only for comparison. It lies about 67 s after the first X-ray photon, in the X-ray tail, and is consistent with a
  background fluctuation. This record does not interpret it.
- **A sibling lane** re-ran the search with a narrower window centred on its own onset (±1.81 s around 18:35:44.753
  geocentric). With the global background: best S/N 2.27 (0.1 s), look-elsewhere p 0.60. With a 10-s running-median
  background: look-elsewhere p 0.37. The 3σ limit in 0.1 s is 1.15e-7 (global) and 1.12e-7 erg/cm² (local). This
  lane shares the SPI-ACS code with the first.

### 4.5 Comparison with giant-flare initial spikes

- A 1e44 erg spike at 50 kpc gives 3.34e-4 erg/cm², 3,913 times the 50-ms limit.
- The known giant flares in Trigg et al. (2026, A&A 710, A139; arXiv:2510.23367v1) Table 2 have E_iso from about
  1.2e44 erg (GRB 790305B, the 1979 LMC event) to 5.3e46 erg (GRB 051103). So a floor of 1e44 erg is slightly
  conservative. Table 2 labels these values "Eiso"; calling them initial-spike energies is this record's reasoning,
  not the table's.

From `files/giant_flare_margins.csv` (margin = log10 of the 1e44-erg LMC fluence over the limit):

| Calibration (counts per erg/cm²) | Margin, 50 ms (dex) | Margin, 0.1 s (dex) | Reach for 1e44 / 1e45 / 1e46 erg (50 ms) | Reach for 1e44 / 1e45 / 1e46 erg (0.1 s) |
|---|---|---|---|---|
| median, hard, 5.92e9 | 3.59 | 3.45 | 3.13 / 9.9 / 31 Mpc | 2.66 / 8.4 / 27 Mpc |
| 16th percentile, 3.53e9 | 3.37 | 3.23 | 2.42 / 7.6 / 24 Mpc | 2.06 / 6.5 / 21 Mpc |
| 5th percentile, 1.57e9 | 3.01 | 2.87 | 1.61 / 5.1 / 16 Mpc | 1.37 / 4.3 / 14 Mpc |
| GRB 231115A's own SPI-ACS counts per GBM fluence, 2.35e9-2.51e9 | 3.19-3.22 | 3.05-3.08 | 1.97-2.04 / 6.2-6.4 / 20 Mpc | 1.68-1.73 / 5.3-5.5 / 17 Mpc |
| soft spectrum, 2.1e9 | 3.14 | 3.00 | 1.86 / 5.9 / 19 Mpc | 1.59 / 5.0 / 16 Mpc |
| soft spectrum at the 16th percentile, 1.25e9 | 2.92 | 2.78 | 1.44 / 4.6 / 14 Mpc | 1.23 / 3.9 / 12 Mpc |
| worst single calibrator of 42, 3.87e8 | 2.41 | 2.27 | 0.80 / 2.5 / 8 Mpc | 0.68 / 2.2 / 7 Mpc |

What this excludes and what it does not:
- **Excluded:** a giant-flare initial spike of 1e44 erg or more at the X-ray onset, if the source is in the LMC or in a
  host within about 3.1 Mpc for a spike of 50 ms or less, or 2.7 Mpc at the 0.1-s headline limit (about 9.9 and
  8.4 Mpc for 1e45 erg, 31 and 27 Mpc for 1e46 erg; median calibration). A longer spike puts only part of its fluence
  in a 50-ms box, so the 0.1-s values are the safer ones.
- **Not tested:**
  - a giant flare in a more distant galaxy behind the LMC, which is the only placement the paper allows for its
    giant-flare option (the paper gives a giant flare and a Type I X-ray burst as its two "most likely scenarios",
    without ranking them);
  - the paper's Type I X-ray burst option, for which no SPI-ACS signal is expected (the project's notes: bursts with
    kT of about 2 keV "give nothing at 50 keV"; a remark in no result file, in notes last written during a stopped
    duplicate agent run, section 5.2);
  - fainter giant flares below 1e44 erg.
- **Already known.** The paper reports no hard X-ray or γ-ray detection "despite the LMC direction being in good
  visibility" (p17/947), and does not state the method, window or threshold of that search (section 4.1). Its
  "strongest argument" against a magnetar in the LMC is the old stellar population (p17/947). This record adds the
  event-file onset time in UTC and a sub-threshold limit at that time. It does not reverse the paper's conclusion.
- **No direction-dependent SPI-ACS response was used.** The project's notes give the LMC as 148.7° from INTEGRAL's
  pointing (from HEASARC's INTEGRAL science-window table), but that value is in no result file and was not re-checked
  (it is in notes last written during the duplicate run, section 5.2).
  The direction- and spectrum-dependent calibration of Minaev & Pozanenko (2023) was not applied.

### 4.6 Fermi GBM: an unconfirmed hint, reported for completeness

Fermi's view of the source:
- The source was 84.6° from the Earth's centre (Earth radius 67.5°), so it was not occulted. Fermi was not in the SAA.
- The facing NaIs were n7 (19.3°), n6 (29.1°), n9 (43.7°), nb (46.0°) and n8 (55.9°).

From `files/gbm_hint_widths.csv` and `files/gbm_hint_detectors.csv`:
- **Best box.** 0.256 s from 18:35:46.13 geocentric, at 50-300 keV, S/N 4.75. That is 1.1 s after the first X-ray
  photon and 0.4 s before the brightest X-ray frame.
- **Significance.** Global p 0.037 for the 0.256-s width within the ±7-s window (0.033-0.037 for the 0.064-2.048-s
  widths; not corrected across widths). In the hour-block test (minimum over 5 of the 7 widths against 195 same-hour
  blocks; written after the excess was seen, section 3.5), p 0.046. About 2 sigma.
- **Per detector at 50-300 keV.** z = 3.86 (n6), 2.98 (nb), 2.77 (n8), 2.19 (n7) and 0.66 (n9). The far-side
  detectors are near zero. There is no excess at 300-1000 keV, and none in either BGO detector (z -1.40, -0.21).
- **Direction.** The LMC direction fits better than an isotropic (particle-like) pattern by ΔlogL 8.1. But the LMC lies
  outside the crude 90% region (612 deg²): 2.6% of the visible sky scores higher, and the best position is 15.9° from
  the LMC. For comparison, the project's notes give GBM localisation errors of 8-18° (the offsets, in the Perera
  catalogue, of the project's three control giant flares there: GRB 231115A and two candidates from Trigg et al.;
  8.2°, 8.6° and 18.1°). These offsets are in no result file and were not re-checked: they rest only on two project
  notes last written during a stopped duplicate agent run (section 5.2), the same status as the 148.7° angle of
  section 4.5. The localisation values above come from a result file written before that run.
- **Not supported elsewhere.**
  - SPI-ACS at the same box, delay-corrected: z 0.80 (0.25 s; up to 1.20 at 2 s). If the GBM fluence were real and
    the spectrum hard, like the one assumed for that fluence, the median SPI-ACS calibration would predict about
    4.0 sigma in the 0.25-s box (2.4 sigma at the 16th-percentile calibration). So SPI-ACS weighs against a
    hard-spectrum signal. For the soft constant it predicts about 1.4 sigma and does not constrain. (Hub arithmetic
    from the stored GBM and SPI-ACS values, printed by `files/code/build_record_files.py`; direction-blind
    calibration.)
  - Swift-BAT: the source was 48.2° off-axis, inside the partially coded field (coding fraction about 0.61, a 1-D
    estimate). BAT gives z -0.32 at the box start (0.256 s; -0.94 at 1.024 s, -0.48 at 2.048 s, -1.13 in the 1-s
    data). BAT's largest z inside its own ±7-s window (centred on the GBM box start) is about 3.0, in a 0.256-s box
    starting about 18:35:42.79 UTC, about 0.6 s before the X-ray onset frame begins. Its per-box tail fraction (0.002)
    is not corrected for the roughly 219 box starts (14 s in 0.064-s steps) and 3 widths searched, so it is not
    significant. No quantitative BAT expectation was computed.
  - The untriggered GBM catalogue of Perera et al. (2026) has no event at this time. But that catalogue also lacks the
    bright giant flares GRB 200415A and GRB 180128A, so it has gaps.
- **If real.** About 1.4e-7 erg/cm² (3σ upper limit 2.3e-7 in 0.256 s), which is about 4.3e40 erg at 50 kpc. That is
  far below any known giant-flare spike. If confirmed, hard emission at 50-300 keV would argue against a Type I X-ray
  burst.

So "no significant excess" in this record refers to SPI-ACS; GBM has the unconfirmed hint above.

## 5. Controls and checks

### 5.1 Controls in the analysis

- **SPI-ACS controls.** SPI-ACS recovers three extragalactic giant flares in 0.1-s boxes: GRB 200415A at S/N 196.7,
  GRB 231115A at 11.3 and GRB 241107A at 34.7. The best boxes start +0.020, -0.026 and -0.075 s from their trigger
  times (`files/spiacs_controls.csv`). This supports the SPI-ACS UTC time base to within 0.08 s. The control times
  (the `t_utc` values of the project's event list, `results/litmine/highenergy_mm/fxt_events_pilot.csv`) are Fermi
  GBM trigger times. The list does not record where they came from, so that is inferred: SPI-ACS recovers all three
  within 0.08 s of them, and the listed 08:48:05.564 UTC for GRB 200415A is the GBM trigger time of the NGC 253 giant
  flare.
- **GBM controls.** GBM CTTE recovers GRB 200415A at S/N 147 and GRB 231115A at 19.6 (0.256 s).
- **Light time.** The hub recomputed the Chandra light time from the eph1 file: -0.338360 s, which agrees with the
  stored value to 5e-9 s.

### 5.2 Earlier project work

- The first analysis (literature-mining lane, 2026-11-21, 09:40-10:35 UTC) found the time offset, ran the SPI-ACS and
  GBM searches and wrote the "69 s late" wording.
- A sibling lane (2026-11-21, about 12:50-13:50 UTC) re-derived the onset with its own onset code (section 3.1),
  knowing the first lane's result: it used XRT 200515 as a control (its result file labels the source "T0 control:
  litmine spike 18:35:43-46 UTC"). It re-ran SPI-ACS and GBM. Its geocentric onset-frame start, 18:35:43.424, matches.
  Its SPI-ACS and GBM searches share code with the first lane. So it is a reproduction with new onset code, not a blind
  or independent check.
- A note in the project's code folder says a duplicate copy of the literature-mining agent ran from 10:43 to
  10:50 UTC and was stopped. File times show that three sets of files were written in that window, after the first
  lane's stated end (10:35 UTC):
  - the Swift-BAT rate check (`bat_xrt200515.txt` and its script, 10:45 UTC), which most likely comes from that
    duplicate run. The lane's notes still list BAT as a next test. The sibling lane later used the BAT result;
  - the lane's notes, `notes/litmine/highenergy_mm.md` (last written 10:45:14 UTC);
  - the lane's code-folder README, `code/litmine/highenergy_mm/README.md` (last written 10:45:23 UTC).
- These two notes are the only source of the Perera-catalogue localisation offsets of the control giant flares
  (8.2°, 8.6° and 18.1°; section 4.6) and of the remark that bursts with kT of about 2 keV give nothing at 50 keV
  (section 4.5). The 148.7° INTEGRAL pointing angle (section 4.5) is also in these notes only.
- Mitigation: the first lane's quantitative SPI-ACS, GBM and localisation values come from its result files, written
  before the duplicate run (`fxt_passport_xrt200515.json` 09:46:13, `gbm_xrt200515.json` 09:50:21 and
  `loc_xrt200515.json` 10:01:55 UTC, in `results/litmine/highenergy_mm/`). The project's fact-check of 2026-12-07
  reproduced all of them exactly (section 5.6). The sibling lane's SPI-ACS values (section 4.4) and the BAT
  field-of-view geometry (section 4.6) come from result files written after the duplicate run, in
  `results/stacks2/gamma_archaeology/` (`fxt_passport_chandra.json` and `fxt_spiacs_local_chandra.json` 13:31 UTC,
  `bat_fov_xrt200515.json` 13:03 UTC). So, apart from the 148.7° angle, which was already flagged, only the Perera
  offsets and the kT remark lack backing in a result file.
- The project's skeptic check of that lane checked a different claim (a giant-flare localisation test) and did not
  cover XRT 200515.

### 5.3 Adversarial check before publication (2026-12-07)

The publishing hub ran an adversarial check with three lenses (re-derivation, refutation, and prior art and licence) on
2026-12-07. Its verdict was HOLD pending the hub's network checks (paper text, event-file header, citations and
errata, provider terms). All were done except an ADS full-text citation search (section 6). The re-derivation
reproduced the timing with three independent arithmetic routes that agree to the millisecond. What it changed:

- "69 s late" and "about one minute late" were dropped. The offsets are now given against each reference (section
  4.3); 69.184 s is only the TT - UTC offset.
- "About 7 s unexplained" became the 8.5/6.9/6.6-s offsets, with the bin-edge explanation labelled post hoc. The
  barycentric explanation was tested and does not fit.
- The look-elsewhere p was corrected: the Sidak 0.75 is conservative, and effective-trials values were added.
- The GBM hint, missing from the earlier claim, is now disclosed in full, with SPI-ACS and BAT.
- "More than 3 orders of magnitude below any giant flare" became "a giant-flare initial spike of 1e44 erg or more",
  with the calibration margins listed and the distance limits stated.
- "Flips a published conclusion" and "argues against the giant-flare reading" were dropped.
- The gamma-to-X-ray fluence ratio was omitted: its X-ray fluence has no provenance in the project's files.
- The provenance limits and the licence handling were stated (sections 6, 9 and 11).

### 5.4 Publishing hub's network checks (2026-12-07)

The hub's network checks ran on 2026-12-07 (all sources read 2026-12-07). Where they settled an open item, their
result is used here:
- **Paper text.** Read in arXiv v1 and in v2, which is the version of record (section 4.1). Table 8 is the same in both.
- **Event-file header.** Confirmed from the re-fetched archive file `acisf23022N003_evt2.fits.gz` (CDA, fetched
  2026-12-07, sha256 `f1a6c96e5e75adc4523ffd441879bd49083727dfdeeb268d8460958c52d9d3d3`): TIMESYS 'TT', TIMEREF 'LOCAL', MJDREF 50814.0,
  TIMEZERO 0, TIMEPIXR 0.5, TIMEDEL 3.14104, TSTART 705930405.82746, TSTOP 705957481.71661. The project's code had
  defaults for some of these, so its stored values alone could not prove them.
- **Onset values.** The first-photon MET 705955014.517038 and the 4/30/9 frame counts were confirmed. So was the light
  time.
- **Table 8 consistency.** Its exposure (25.06 ks) equals the header ONTIME, and its observation start is TSTART in UTC.
- **Errata.** No erratum or correction was found:
  - arXiv stops at v2 (4 Mar 2025);
  - Crossref lists no update relations;
  - the MNRAS article page shows no correction notice. That page was read only through a summarising fetch tool,
    because direct download was blocked.
- **Later papers.** No later paper was found that gives a corrected t0 or a gamma-ray limit for XRT 200515 (search
  scope in section 7.2).
- **Trigg et al. Table 2.** Read for the 1e44 erg floor (section 4.5).
- **Provider terms** (section 11).

### 5.5 Re-computation for this record

`files/code/build_record_files.py` recomputes the times, offsets, limits and margins of sections 4.2 to 4.6 from the
project's stored result files and the header constants above. The frame counts and the good-time-interval values come
from the hub's check and are not recomputed. It uses plain arithmetic, plus astropy's built-in ephemeris for the
barycentric check. Its assertions check the recomputed UTC times against the project's stored strings to the
millisecond. The margins reproduce the adversarial check's values (3.59, 3.45, 3.37, 3.01, 3.19-3.22, 3.14, 2.92 and
2.41 dex). It also prints the effective-trials summaries of section 4.4 and the SPI-ACS expectation at the GBM box
(section 4.6). It was run with Python 3.12, numpy 2.5.5, matplotlib 3.11.2 and astropy 8.0.3. Before the review
fixes of 2026-12-07, a re-run of the first version reproduced all its outputs byte for byte; the fixes added the 0.1-s
reach columns, the effective-trials columns, the t0 + 920 s bin check and six more provenance hashes, and changed the
figure's label for the listed-t0 window from "a fluctuation" to "about 2 sigma at most after trials".

### 5.6 Fact-check by the project (2026-12-07)

The record was fact-checked by the tess project's AI agents on 2026-12-07; GO after the provenance-disclosure fix. The
fact-check had an adversarial pass and an independent re-derivation pass. They found no recomputation disagreement:
every S/N, time, p value and hash reproduced. Its verdict was "OK with fixes". What it changed:

- The duplicate-run caveat now covers the two project notes last written in that window, with the mitigation and the
  flag on the Perera offsets (sections 5.2, 4.5 and 4.6). This was its one required fix.
- The listed-t0 SPI-ACS feature is described as consistent with a background fluctuation (section 4.4).
- The SPI-ACS control times are stated to be GBM trigger times, as an inference (section 5.1).
- The Konus-Wind fluence behind the soft calibration is marked as not checked against GCN Circular 27669 (section 2).

No person reviewed the record.

## 6. Limitations

- **Raw gamma-ray data were not kept.** The SPI-ACS light curve and the GBM and BAT files were deleted after the
  project's runs. Every gamma-ray number comes from the project's stored intermediate results. The two SPI-ACS lanes
  share code. No sha256 was recorded for the SPI-ACS fetch, and the optional SPI-ACS re-fetch with independent code
  was not done. The Chandra files were re-fetched and checked (section 5.4).
- **The SPI-ACS calibration is a single direction-blind median.** Its spread is shown in section 4.5. No response for
  the 148.7° off-axis direction was computed, and the INTEGRAL attitude was not re-checked.
- **The 1e44 erg floor** rests on Trigg et al. Table 2. Spikes below it are not excluded.
- **The cause of the 8.5-s difference is unknown.** The bin-edge reading is post hoc. The paper's "23.5 ks" points to
  a different time origin. Only the authors could say how t0 was derived; contacting them is a step for the owner.
- **The paper's counterpart-search window is not stated**, so whether that search covered the onset cannot be told.
- **GBM hint.** About 2 sigma, from a test written after the excess had been seen, over 5 of the 7 searched widths.
  The localisation is crude. BAT's non-detection is not a quantitative refutation, and the BAT check most likely
  comes from a duplicate agent run that was stopped (section 5.2). The Perera offsets used to judge the localisation
  rest only on notes last written during that run.
- **Coverage of later papers is incomplete.** ADS full text was not searched. 2 of the 12 citing works counted by
  Crossref and Web of Science were not identified, and 4 citing works were checked by title only.
- **Not checked:** ISDC's SPI-ACS-specific acknowledgement wording (the pages timed out), the licence of SPI-ACS
  data served by MMODA (section 11), and the Konus-Wind fluence of the soft calibration against GCN Circular 27669
  itself (section 2).

## 7. What is new and what is not

### 7.1 Prior art

- **The discovery.** XRT 200515 is from Dillmann et al. (2025), including its two readings: a giant magnetar flare
  behind the LMC, or a Type I X-ray burst in the LMC. So is the reported gamma-ray non-detection (its method, window
  and threshold are not stated).
- **Time systems.** That time standards can differ by about a minute is a known pitfall (Eastman, Siverd & Gaudi
  2010). Only this instance is new.
- **SPI-ACS limits.** Targeted, sub-threshold SPI-ACS limits are an established method (Savchenko et al. 2016, 2017;
  Pozanenko et al. 2019). Minaev & Pozanenko (2023) give a direction- and spectrum-dependent calibration, not used
  here.
- **Giant flares.** Trigg et al. (2026) give energetics and rates. Mereghetti et al. (2024) report the M82 giant flare
  and note the one local giant flare from the LMC (1979).
- **Closest method analogues.** Ravasio et al. (2026) and Zhang et al. (2025) ran targeted gamma-ray searches for
  Einstein Probe transients, without SPI-ACS.
- **Untriggered GBM transients.** Perera, Zackay & Venumadhav (2026) list untriggered GBM transients.

### 7.2 Searches and their scope

To our knowledge, no earlier work corrects the t0 of XRT 200515 or gives a sub-threshold gamma-ray limit at its onset.
The searches behind this statement (all as of 2026-12-07):
- arXiv abstracts to 2026-12-03 (local metadata, 3,283,260 records);
- the 10 citing works listed by Semantic Scholar, 6 of them read in full text;
- Crossref update metadata and the MNRAS article page;
- a web search.

ADS full text was not searched (section 6).

### 7.3 Earlier disclosure by us

The project's consolidated day-1 report of 21 November 2026 is on the project's progress page, which is open to anyone
with its link but is not indexed or announced. Its table of smaller finds (section 3.9) has a row whose "Find" cell
reads "X-ray transient XRT 200515: its published "UTC" onset is really TT" and whose "Key numbers" cell reads "69 s
late; at the corrected time, INTEGRAL SPI-ACS excludes an LMC giant flare by > 3 orders of magnitude". Its status
was "merge agent's on-disk re-check only; not skeptic-checked". This record supersedes that wording:
- The offset is 60.7-62.6 s, depending on the reference, not 69 s.
- The limit excludes a spike of 1e44 erg or more only for the LMC or hosts within about 2.7-3.1 Mpc. The paper's own
  giant-flare option is a background galaxy.

The project plans to annotate that report with a one-line pointer to this correction.

### 7.4 Related records

- The project's GALEX record (sci:sha256:d6d6d9349da9588cd414c9d366d5fe3843541746fa6b7d1736e426e47f32967c) uses the
  same SPI-ACS tool and calibration.
- The project's record on the 2004 SGR 1806-20 giant flare in Chandra HRC-I
  (sci:sha256:a80f30a9c0254db7fc030d2ebe84596ae9ffe1f773a6c22c0a53c1a80f58f9d5) is another Chandra timing record.

This record overlaps neither.

## 8. Files

All files in `files/` were made by this drafting step from the project's result files. No SPI-ACS light curve, binned
SPI-ACS counts or other ESA data rows are shipped; the SPI-ACS table holds only our own computed S/N, p values, limits
and E_iso. No GBM, BAT or Chandra event data are shipped; the GBM tables hold our own computed values.

<!-- FILES_TABLE_START -->
| file | what it is | sha256 |
|---|---|---|
| `files/onset_timing.csv` | Event-file times of the onset (MET, TT, UTC at Chandra, geocentric UTC), frame boundaries, TSTART, the offsets of the listed t0 under the UTC and TT readings (including from the end of the 3-frame spike), the spike-frame times relative to t0 read as TT with their 3.2-s bin index, the TSTART-anchored 20-s bin and the barycentric check. | `0275d4a72a56ffe9eceab5b3cd080f5349d1f8a3070aa3993f16ab37b6b74cfd` |
| `files/spiacs_onset_limits.csv` | INTEGRAL SPI-ACS search at the event-file onset and at the listed t0 read as UTC: per box width, best box start (geocentric UTC), S/N, per-trial p, Sidak p, number of independent starts and effective-trials p, 3-sigma fluence limits (hard and soft) and E_iso limits at 50 kpc. Own computed values only. | `8225b701f67c4187c99eb76cb84bf2c9852aa7fc3c357e291a2a92f43bd61c85` |
| `files/giant_flare_margins.csv` | Margins (dex) between a 1e44-erg giant-flare spike at 50 kpc and the SPI-ACS limits, and the distance reach for 1e44, 1e45 and 1e46 erg at the 50-ms and 0.1-s limits, for eight calibration choices. | `d0785656c216b7fc76384674515d6be16bd23c5dc7a186abd7423451d42b33b2` |
| `files/spiacs_controls.csv` | SPI-ACS positive controls (GRB 200415A, 231115A, 241107A): S/N in 0.1 s and the offset of the best box from the trigger time. | `8c37fa2a325e03d4ea2db8ff0e4cc33627f02403d96dac3310e3af5aa2f07cc5` |
| `files/gbm_hint_widths.csv` | Fermi GBM search at the onset (NaIs facing the source, 50-300 keV): per box width, box start, S/N, global p within ±7 s and 3-sigma fluence limit. | `c0b44f2d3421d505cd3ad96bac7386094e9f2b5cdfda7d72885b16ee486f778c` |
| `files/gbm_hint_detectors.csv` | Fermi GBM per-detector z in the 0.256-s box of the hint, in three NaI bands and for the two BGO detectors, with each detector's angle to the source. | `99664e7f4108d4a9a0a6de504d03f0f3185a22b839a20b51552e173b4e05f1a9` |
| `files/fig1_onset_timeline.png` | Figure 1: the X-ray onset frames, the listed t0 under both readings, and the SPI-ACS and GBM windows on one time axis. | `6e95712c59dd15481fe2bfcf0196018f020f8af35486556257d078cad3e21326` |
| `files/code/build_record_files.py` | Script that writes every file above and `project_source_sha256.csv` from the project's result files (Python with numpy and matplotlib; astropy optional). | `1ed4f86a50d337637f8b6bd8b773bd97a30b0d066d5f23f827cba0f2ceb658b7` |
| `files/code/refetch_spiacs_mmoda.py` | Script that repeats the project's MMODA SPI-ACS query and prints sha256 of the result; not run for this record. | `c56e51bae6bc0c5f4a1bfdbe83aabf1a7ea020b11e97261ada7f8e00a9a81919` |
| `files/project_source_sha256.csv` | sha256 and size of the 34 project files read for this record (results, notes, code and the day-1 report; paths relative to the project folder, which is not public). | `3208dbc93dd6fbde77b371e91e96742ce10584b4ab7e0eb443282280cddbaac3` |
| `LICENSE` | The SCI baseline licence. | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
<!-- FILES_TABLE_END -->

`files/code/build_record_files.py` takes the project folder and an output folder as arguments. It holds no local paths.
The project's own analysis code is not shipped: it contains local paths and depends on other project modules. Its
sha256 values are listed in `files/project_source_sha256.csv`. The hub's own event-file check script was a scratch file
and is not shipped (sha256 `ae5ac77d8634f3b36b1183099fbfec18997ce3a6f33576f6868d504ce89973e7`). Its output, which
holds the frame counts and the good-time-interval values of sections 4.2 and 4.3, is not shipped either (sha256
`e23ac9b0cfff487dc86aff96eaccb60e480258b6c4a49e5d4360acb70cb08d80`). `files/code/refetch_spiacs_mmoda.py` repeats
the project's MMODA query; it was not run for this record (no network access).

## 9. Data sources and provenance

| Input | Where from | Fetched | sha256 | Shipped? |
|---|---|---|---|---|
| `acisf23022N003_evt2.fits.gz` (6,922,782 bytes) | CDA, https://cxc.cfa.harvard.edu/cdaftp/byobsid/2/23022/primary/ | project 2026-11-21; hub 2026-12-07 | `f1a6c96e5e75adc4523ffd441879bd49083727dfdeeb268d8460958c52d9d3d3` (hub copy) | derived times and counts only |
| `orbitf705758705N001_eph1.fits.gz` (318,831 bytes) | same folder | project 2026-11-21; hub 2026-12-07 | `6a86f62e6b6fcee4b1c53af2b47f829f751a23f0ea4845209f72fbfcaaea8a72` (hub copy) | light time only |
| SPI-ACS 50-ms rates (three XRT 200515 queries; also the project's queries at the three control giant flares and for the calibration GRBs) | MMODA, https://www.astro.unige.ch/mmoda/dispatch-data | project 2026-11-21 | not recorded; files deleted | no (computed values only) |
| GBM CTTE and poshist, 2020-05-15 | HEASARC, https://heasarc.gsfc.nasa.gov/FTP/fermi/data/gbm/daily | project 2026-11-21 | not recorded | no (computed values only) |
| Swift-BAT rates, attitude, CALDB | HEASARC, https://heasarc.gsfc.nasa.gov/FTP/swift/data/obs/2020_05/00080002003/ | project 2026-11-21 | not recorded | no (computed values only) |
| GBM catalogue fluences | HEASARC fermigbrst (via the project's catalogue file) | project | in `project_source_sha256.csv` | no (used for the GRB 231115A calibration row) |
| Dillmann et al. 2025 | arXiv v1, v2 (version of record) | hub 2026-12-07 | v1 (8,466,058 bytes) `06c1406c544562f78eebbb29c5bec4c2022d7d6eba5b6cb79d6facb60e7f7b4e`; v2 (38,169,870 bytes) `6e716d41b620137a85e2331ab7661b7efb87933cf5dd8d966ab91f74cdaafbae` (hub copies) | short quotes only |
| GCN Circular 27669 (Konus-Wind fluence of the 2020 April 28 burst of SGR 1935+2154) | as quoted in the project's notes (`notes/affordances/photon_events.md`) | project | not recorded | one value quoted in prose |

The SPI-ACS queries, for anyone who wants to repeat them:
- Service: MMODA dispatcher, instrument `spi_acs`, product `spi_acs_lc`, product type `Real`, time bin 0.05 s.
- Windows: 2020-05-15T18:30:48.0 to 18:40:48.0 UTC (event-file onset), 18:31:46 to 18:41:46 UTC (listed t0) and
  18:30:44.753 to 18:40:44.753 UTC (sibling lane).
- The controls and the calibration used the same service and parameters: 300 s either side of the trigger times of
  GRB 200415A, GRB 231115A and GRB 241107A (inferred to be Fermi GBM trigger times, section 5.1; the project's event
  list, `results/litmine/highenergy_mm/fxt_events_pilot.csv`),
  and 60 s either side of the GBM catalogue trigger time of each of 60 sampled short GRBs (42 used;
  `code/affordances/photon_events/pilots/spiacs_calib.py`). No sha256 was recorded for any of these queries. The
  project files named here are hashed in `files/project_source_sha256.csv`.
- Script: `files/code/refetch_spiacs_mmoda.py` (give T1 and T2 for windows other than the default).

`files/project_source_sha256.csv` lists every project file read for this record (results, notes and code; paths
relative to the project folder, which is not public), with its sha256.

Work dates:
- project analysis 2026-11-21;
- adversarial check, hub network checks, this draft and the project's fact-check 2026-12-07.

## 10. Use of AI

- **Analysis.** AI agents (Claude Code) did all of the analysis: the onset derivation, the SPI-ACS, GBM and BAT
  searches and the project's notes.
- **Separate agents.** The sibling lane that re-derived the onset was a separate AI agent run with its own onset code;
  it knew the first lane's result and shared its gamma-ray search code (section 5.2).
- **Pre-publication checks.** The adversarial check (three lenses, 2026-12-07) and the hub's network checks
  (2026-12-07) were separate AI agent runs. The record was fact-checked by the tess project's AI agents on
  2026-12-07; GO after the provenance-disclosure fix (section 5.6).
- **This record.** Drafted by an AI agent of the publishing hub (Claude Code, model claude-opus-5-5) from the project's
  notes and result files and the hub's check files.
- **Human review.** All reviews were AI-run, including the project's fact-check of 2026-12-07 (GO after the
  provenance-disclosure fix). No person reviewed the analysis, the checks or this record.
- **Publication.** The publishing hub signs and publishes this record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **Chandra.** "This research has made use of data obtained from the Chandra Data Archive provided by the Chandra X-ray
  Center (CXC)." (CDA acknowledgement page, https://asc.cfa.harvard.edu/cda/acknowledgment.html, read 2026-12-07.) CDA
  data are in the public domain after their release date (https://asc.cfa.harvard.edu/cda/public.html). Derived times
  and counts are shipped.
- **HEASARC** (GBM and Swift-BAT data). "This research has made use of data and/or software provided by the High
  Energy Astrophysics Science Archive Research Center (HEASARC), which is a service of the Astrophysics Science
  Division at NASA/GSFC." (https://heasarc.gsfc.nasa.gov/docs/heasarc/acknow.html, read 2026-12-07; no licence
  statement.)
- **Swift.** "We acknowledge the use of public data from the Swift data archive."
  (https://swift.gsfc.nasa.gov/sdc/swift_acknowledge.html, read 2026-12-07.) Swift data have no proprietary rights; no
  licence is stated.
- **Fermi GBM.** The Fermi Science Support Center pages read on 2026-12-07 give no acknowledgement wording and state
  that GBM data were never proprietary. By convention we give the HEASARC sentence above and cite the GBM instrument
  paper (Meegan et al. 2009).
- **INTEGRAL SPI-ACS, through MMODA.**
  - "Based on observations with INTEGRAL, an ESA project with instruments and science data centre funded by ESA member
    states (especially the PI countries: Denmark, France, Germany, Italy, Switzerland, Spain) and with the
    participation of Russia and the USA." (https://www.cosmos.esa.int/web/integral/data-publication-credits, read
    2026-12-07.) Credit: ESA (the ESA archive credit format is "ESA, Name of Proposal PI"; we know of no proposal PI
    for the SPI-ACS rate data).
  - MMODA (https://www.astro.unige.ch/mmoda/, read 2026-12-07) asks users of its SPI-ACS product to cite Neronov et al.
    (2021), cited here.
  - We acknowledge the INTEGRAL Science Data Centre (ISDC), University of Geneva, for the SPI-ACS data service. The
    ISDC's SPI-ACS page (https://www.isdc.unige.ch/~savchenk/spiacs-online/spiacs.pl) and its GRB page
    (https://www.isdc.unige.ch/integral/science/grb) timed out on 2026-12-07. A search snippet says the SPI-ACS page
    asks for an acknowledgement of the SPI-ACS data provider and of the ISDC infrastructure at the University of
    Geneva; the exact wording was not obtained.
  - ESA's INTEGRAL AO-21 policy document (https://integral.esac.esa.int/AO21/Overview_Policies_Procedures.pdf,
    section 4.1.7, read 2026-12-07) says the "time history recorded by the SPI-ACS are public". No licence is stated
    there.
  - Licence: ESA archive data are CC BY-NC 3.0 IGO (https://www.cosmos.esa.int/web/esdc/terms-and-conditions). The
    licence of the SPI-ACS service at MMODA is not stated on any page read, so whether that licence applies is not
    confirmed. We use the conservative handling: only our own computed values are shipped; no SPI-ACS data are shipped,
    and none are covered by this record's licence.
- **GCN Circulars** (NASA General Coordinates Network, https://gcn.nasa.gov/circulars). GCN Circular 27669
  (Konus-Wind) is cited for one fluence value used in the soft SPI-ACS calibration (section 2). No licence is stated
  and no text is copied. GCN asks users to "reference the General Coordinates Network ( https://gcn.nasa.gov ) and
  cite Circulars using bibliographic records from the SAO/NASA Astrophysics Data System (ADS)".
- **Dillmann et al. (2025).** The MNRAS version is open access under CC BY 4.0 (stated in the article and in Crossref).
  The arXiv copies are under arXiv's non-exclusive distribution licence. Only short attributed quotes and single values
  are given.
- **Literature search.** arXiv metadata (CC0), Semantic Scholar and Crossref.

The terms of ESA archive data and HEASARC, as reviewed by the publishing hub, are in the licence notice
sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

## 12. References

- Dillmann, S., Martínez-Galarza, J. R., Soria, R., Di Stefano, R., & Kashyap, V. L. 2025, MNRAS 537, 931,
  doi:10.1093/mnras/stae2808 (arXiv:2412.01150, first posted December 2024).
- Eastman, J., Siverd, R., & Gaudi, B. S. 2010, PASP 122, 935, doi:10.1086/655938 (arXiv:1005.4415).
- GCN Circular 27669 (Konus-Wind; SGR 1935+2154 burst of 2020 April 28), https://gcn.nasa.gov/circulars/27669.
- Meegan, C., et al. 2009, ApJ 702, 791, doi:10.1088/0004-637X/702/1/791 (arXiv:0908.0450).
- Mereghetti, S., et al. 2024, arXiv:2312.14645 (giant flare in M82).
- Minaev, P. Yu., & Pozanenko, A. S. 2023, MNRAS, doi:10.1093/mnras/stad2416 (arXiv:2308.10266).
- Neronov, A., Savchenko, V., Tramacere, A., Meharga, M., Ferrigno, C., & Paltani, S. 2021, A&A 651, A97,
  doi:10.1051/0004-6361/202037850 (arXiv:2002.12895).
- Perera, A., Zackay, B., & Venumadhav, T. 2026, MNRAS 551, 1, doi:10.1093/mnras/stag1592 (arXiv:2605.31554).
- Pozanenko, A. S., et al. 2019, Astronomy Letters 45, 710, doi:10.1134/S1063773719110057 (arXiv:1912.13112).
- Ravasio, M. E., et al. 2026, A&A 715, A402, doi:10.1051/0004-6361/202662045 (arXiv:2610.28734).
- Savchenko, V., et al. 2016, ApJL, doi:10.3847/2041-8205/820/2/L36 (arXiv:1602.04180).
- Savchenko, V., et al. 2017, ApJL, doi:10.3847/2041-8213/aa8f94 (arXiv:1710.05449).
- Trigg, A. C., et al. 2026, A&A 710, A139, doi:10.1051/0004-6361/202558217 (arXiv:2510.23367).
- Zhang, Y.-Q., et al. 2025, arXiv:2506.05920.
