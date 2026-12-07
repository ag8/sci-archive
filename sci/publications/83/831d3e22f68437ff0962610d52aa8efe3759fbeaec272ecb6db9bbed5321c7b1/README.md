# GRB 221009A (the BOAT) appears as a burst of "cosmic-ray" hits in JWST, TESS and (unchecked) Chandra data: JWST NIRSpec counted 4.3 and 4.5 times its quiet hit rate over T0+198 to 344 s

> **What this is.** A record of archival recordings of a known event. On 9 October 2022 the brightest gamma-ray
> burst on record, GRB 221009A ("the BOAT"), sent gamma rays through spacecraft that were observing other targets.
> Their detectors logged the burst as extra "cosmic-ray" hits. This record collects the recordings in JWST, TESS and
> Chandra data, with their checks. It is a detection of a known event in new channels. It is not new burst physics,
> and nothing was pre-registered: every analysis was done after the burst was known.
>
> **Main result.** JWST was exposing during the burst (programme 1180, JADES). In NIRSpec detector NRS1 the two 73-s
> readout differences that cover T0+198 to 344 s hold 32,145 and 33,519 hit events, against 7,432 ± 115 in quiet
> differences of the same exposure: 4.3 and 4.5 times the normal count (NRS2: 3.5 and 3.6 times). The project's idea
> service found this excess first; its truth check and then the project's own code (the numbers above) reproduced it
> (the truth check gives ratios of 4.7 and 5.1). NIRCam, exposing in parallel, shows excess hits in all 10 detectors
> in one code; 4 of them were re-measured by the project's code (2 also by the truth check). TESS (Sector 57) and
> Chandra ACIS (ObsID 24366) show excesses timed to the burst's brightest emission (T0+220 to 280 s, An et al. 2023).
> T0 is the Fermi GBM trigger, 2022-10-09 13:16:59.99 UTC.
>
> **Main caveats.** (1) The TESS spike on its own is weak evidence: TESS shows larger instrumental spikes elsewhere in
> the sector. For a stamp-count version of the TESS metric (703 against about 166 stamps), the idea service's truth
> check put the chance of such a spike in the burst window at about 1e-4 (about 3.5 to 4 sigma), from count and
> timing alone; this was not recomputed for the 877-event count used here. With clean sky tracks only, the burst
> cadence ranks 7th in the sector. What makes the TESS recording convincing beyond this is its spread over all 16
> CCDs, its particle-like morphology, its decay over the next cadences, and its agreement with JWST. (2) A 14.6-s JWST
> light curve comes from a split-readout method that only one code implements, and has a known bias. (3) The Chandra
> part comes from one pipeline that no independent check has repeated. (4) The idea has precedent: Gaia's star
> mapper, Insight-HXMT's X-ray telescopes and many particle detectors recorded the same burst. (5) Our prior-art
> search covered arXiv titles and abstracts; full texts (ADS) and instrument-team reports were not searched.
>
> **What changed.** An idea-service version of this result was rated HOLD (about 1.0 on the project's 0 to 3 scale)
> in the project's vetting shortlist of 2026-12-06, mainly because it led with a "41.7 sigma" TESS spike. This record
> leads with the JWST group-level counts, gives the TESS significance as about 4 sigma for the stamp-count metric,
> corrects several counts and adds prior art (end of Section 5); the prior-art gap is only partly closed.

## 1. Question

Gamma rays from a very bright burst can pass through a spacecraft and deposit charge in its detectors, directly or
through secondary particles. Pipelines treat such deposits as cosmic rays and flag or discard them. Did GRB 221009A
leave a measurable record in the science detectors of JWST, TESS and Chandra, which were observing other targets at the
time? How strong is each record, how well is it checked, and what is new about it?

## 2. Data

All data are public and come from NASA archives (MAST, HEASARC, and the Chandra Data Archive through its HEASARC
mirror).

- **JWST** (MAST, `_uncal` files with every readout group). Programme 1180 (JADES), observation 29:
  - NIRSpec multi-object exposure `jw01180029001_09101_00003`, detectors NRS1 and NRS2. IRS2 readout, 17 groups of
    72.944 s, 5 frames averaged per group (14.589 s per frame), open from T0+38 to T0+1293 s.
  - NIRCam DEEP8 exposure `jw01180029001_09201_00003`, exposing in parallel: 6 groups of 214.7 s, T0+46 to T0+1206 s.
    The project measured detectors NRCA1, NRCALONG, NRCB1 and NRCBLONG; the idea service measured all 10.
  - Controls: the preceding exposures of the same visit, `..._09101_00002` (NRS1, T0-1217 to T0-50 s) and
    `..._09201_00002` (NIRCam).
- **Fermi GBM** (HEASARC): CTIME files of trigger bn221009553, summed over the 12 NaI and 2 BGO detectors, binned to
  the JWST frames. GBM's own data are compromised by pile-up at T0+219 to 277 s and 508 to 514 s (Fermi SSC caveats
  page for GRB 221009A, as cited in the project notes).
- **TESS** (MAST), Sector 57: the SPOC `TARGET COSMIC RAY` extensions of all 2,309 20-s target-pixel files, and the 20-s
  collateral smear rows of all 64 readout outputs (50,526 pixels). The 20-s collateral data have no onboard cosmic-ray
  filter. For mission-wide context: the SPOC cosmic-ray tables of the 20-s collateral data of Sectors 27 to 108.
- **Chandra** (Chandra Data Archive, HEASARC mirror): ACIS-I ObsID 24366 (pointed at a molecular cloud in the
  Galactic centre region), per-frame `stat1` counts of threshold-crossing pixels (THR_PIX), 3.141-s frames.

The project also looked at XMM-Newton channels during the burst. XMM-Newton is an ESA mission, that part was not
checked, and it is left out of this record.

## 3. Methods

Nothing here was frozen in advance. Each analysis used the known burst time from the start; the burst served as a
positive control for tools built to read discarded hit records.

- **JWST group level** (the project's `ramps.py`, shipped). For each pair of consecutive readout groups, the
  difference image is compared with each pixel's median difference. Pixels more than 6 robust standard deviations and
  30 DN above it are hits; connected hit pixels form one event. Counts are per difference (73 s for NIRSpec, 215 s for
  NIRCam). Quiet level: the mean and standard deviation over differences 8 to 16 of the same exposure (T0+636 to
  1292 s). Because each group averages 5 frames, a deposit inside a group shares its charge between two consecutive
  differences, so group-level counts include some deposits twice. The de-duplicated split-ratio count of NRS1 over
  the same 146 s gives about 4.1 times its quiet level, against 4.4 at group level. Difference 2 also carries the
  reset artefact (1.30 times in the control exposure; Section 4.1).
- **JWST frame level** (split-ratio timing, `split_timing` in `ramps.py`). A deposit that arrives before frame j of a
  5-frame group puts (6-j)/5 of its charge in one difference and (j-1)/5 in the next. The ratio gives the frame, so the
  time resolution is 14.6 s, and each deposit is counted once ("owned"). The project's script (`boat_vs_gbm.py`,
  shipped with local paths replaced) sums NRS1 and NRS2 per frame, takes as the baseline the median over frames after
  T0+650 s and four frames at T0+139.7 to 198 s (1,669 deposits per frame), and correlates the excess with the GBM
  excess over 58 frames (T0+139.7 to 985.9 s). JWST times in the shipped tables are relative to MJD 59861.55347
  (13:16:59.81 UTC), 0.18 s before the GBM trigger, and are not corrected for the light-travel time between Fermi and
  JWST at L2 (up to about 5 s, per the project note). Both are small against a 14.6-s frame.
- **JWST, three codes.** The project's idea service (a separate AI pipeline run for this project) counted hits with
  its own code in two stages. Its explorer (ex14) counted all 10 NIRCam detectors and both NIRSpec detectors at a
  300-DN threshold. Its truth check re-did NRS1, NRCA1 and NRCB1 with another method (column destriping and a
  leave-one-out median reference; thresholds 200 to 2,000 DN). Order of work: the explorer found the JWST excess first
  (its evidence files are dated 2026-11-21 01:45 UTC); the truth check re-did it at 04:36 to 04:50 UTC; the project's
  JWST agent then re-did it from the raw files with `ramps.py` (07:30 to 09:20 UTC) as an independent check. All three
  knew the burst time, and the later two knew the first result.
- **TESS cosmic-ray tables.** For every 20-s target-pixel file, flagged pixels that touch each other in one cadence
  form one event; events are summed over all files per cadence. Baseline: a robust median and scatter of the
  per-cadence totals (the project's analysis script).
- **TESS smear rows.** The project's own counter reads the raw 20-s smear-row words of all 64 outputs. Adjacent
  columns in one smear row form one cluster; columns where all three stored smear rows fire are vetoed as light.
  Baseline: 227 cadences more than 300 s before or 1200 s after T0. Per-CCD values were recomputed for this record.
- **Chandra ACIS.** The project's `boat_check.py` (one pipeline; not shipped) reads the per-frame THR_PIX sums of
  ObsID 24366 and computes z = (value - median) / (1.4826 × MAD) over the 4,749 frames of the observation.
- **This record.** `files/code/recompute_numbers.py` recomputes the numbers of Section 4 that come from the shipped
  tables (`files/results/derived_numbers.json`); numbers marked project note, truth check or adversarial check are
  quoted from those documents. `files/code/make_figures.py` makes the three figures.
  `files/code/prior_art_arxiv.py` runs the prior-art search of Section 7.

## 4. Results

### 4.1 JWST NIRSpec, group level (the most reproduced result)

| detector | quiet events per difference (diffs 8-16) | T0+198 to 271 s | T0+271 to 344 s | T0+490 to 563 s |
|---|---|---|---|---|
| NRS1 | 7,431.7 ± 115.2 | 32,145 (4.33×) | 33,519 (4.51×) | 10,030 (1.35×) |
| NRS2 | 7,301.2 ± 170.2 | 25,904 (3.55×) | 26,473 (3.63×) | 8,744 (1.20×) |

(For NRS2 the differences start about 0.5 s later.) The first difference of the exposure (T0+125 to 198 s, before the
main emission) holds 11,982 NRS1 events, close to the 12,187 in the first difference of the control exposure. Both
are raised by a reset artefact that affects the first two differences of every exposure (control: 1.67 and 1.30
times its quiet level; at most 1.10 times in differences 3 to 16). The burst differences are the second and third
of the exposure. The artefact adds about 0.3 times to the second and at most 0.10 times to the third, so it cannot
explain them.

The excess does not end at T0+344 s. NRS1 differences 4 to 7 (T0+344 to 636 s) hold 8,837, 8,567, 10,030 and 9,365
events, 1.15 to 1.35 times the quiet level (NRS2: 1.07 to 1.20 times). The idea service's explorer reads this as the
burst's later emission episode; it is not limited to GBM's second pile-up interval (508 to 514 s), which falls in
difference 6.

The idea service's two codes, which came first (Section 3), find the same excess in differences 2 and 3:
- the idea service's truth check (NRS1, 300-DN threshold): 4.72 and 5.09 times the median difference (4.89 and 5.32
  at 1,000 DN), and 1.72 times in the first difference;
- the idea service's explorer (300-DN threshold): 30,282 and 33,335 NRS1 events and 24,146 and 25,621 NRS2 events in
  the two burst differences, against about 6,600 to 7,200 in late differences.

In differences 4 to 7 the codes agree less well: the truth check gives 1.48, 1.28, 1.37 and 1.25 times its median
difference at 300 DN, the project's code 1.19, 1.15, 1.35 and 1.26 times its quiet mean.

The quiet level of the frame-level counts, 1,669 deposits per 14.6-s frame for two detectors, equals 4.2 events per
cm² per s per detector (project note). Rauscher & Fixsen (2025) report, in their abstract, NIRSpec dark-exposure
rates that fell from about 4.3 to 2.3 ions per cm² per s over the first three years of operation; the project note
quotes 4.2 as their mean rate, which was not checked against the paper's full text for this record. Our October 2022
value is close to their early-mission rate. Their event definition differs, so this is a consistency check, not a
calibration.

### 4.2 JWST NIRCam

The NIRCam difference that spans the burst covers T0+132 to 347 s. Ratios of its hit count to the mean of the other
differences of the exposure:

- Idea-service explorer (300 DN), all 10 detectors: 1.377 to 1.754, all 10 above 1.3; the same difference of the
  control exposure 20 minutes earlier: 1.003 to 1.067. Total excess 77,439 events. Module A shows more excess
  than module B.
- The project's own counter, four detectors: NRCA1 1.696, NRCALONG 1.878, NRCB1 1.373, NRCBLONG 1.717; control
  NRCA1 1.104 (the first-difference reset artefact, about +10%).
- Truth check (own method): NRCA1 1.69, 1.86 and 2.37 at 200, 500 and 2,000 DN against 1.08, 1.09 and 1.17 in the
  control; NRCB1 1.37, 1.46 and 1.76.

The explorer's Poisson z values (42 to 90 per detector) ignore extra scatter and are not false-alarm probabilities.

### 4.3 JWST NIRSpec, 14.6-s light curve (one implementation)

- Brightest frame, T0+227.3 to 241.9 s: 22,346 deposits, +20,677 above the quiet level of 1,669 (13.4 times the
  quiet level). The scatter of 23 quiet frames (T0+650 to 986 s) is 391.6, so the excess is 52.8 times that scatter;
  over T0+600 to 1200 s the scatter is 416.8.
- That scatter is mostly a sawtooth inside each 5-frame group. Quiet frames over T0+600 to 1200 s average -608.5 ±
  285.5 in slot 1 and +584.1 ± 248.8 in slot 5, but -43.2 ± 72.9, -28.1 ± 55.0 and -15.1 ± 48.3 in slots 2 to 4. The
  brightest frame is in slot 3, so its excess is not a product of the bias, and the ratio to 391.6 understates it.
- Second peak, T0+256.5 to 271.0 s: +13,425. It sits in slot 5, which is biased upwards. The next frame (slot 1)
  shows only +26 although GBM still shows emission there, which suggests charge assigned to the wrong slot. The
  timing of the second peak agrees with GBM, Chandra (Section 4.5) and the Fermi-LAT tracker noise (peaks at 225 to
  236 and 257 to 265 s, per the Fermi SSC page cited in the truth check). Its amplitude and its ratio to the scatter
  (34.3) are not reliable.
- Total excess, T0+198 to 345 s: 44,956 deposits above the 1,669 baseline. Per detector, against medians of the
  frames after T0+650 s only (as the project's script prints them), NRS1 holds 25,596 and NRS2 19,590 (sum 45,186).
  The two differ because the 1,669 median also includes four frames at T0+139.7 to 198 s (the per-detector medians,
  842 and 804, add to 1,646).
- Pearson r between the JWST excess and the GBM NaI excess: 0.928 (BGO: 0.918) on the 58 frames T0+139.7 to 985.9 s
  that the project's script selected. Moving that 58-frame window gives 0.894 (one frame earlier), 0.942 and 0.947
  (one and two frames later). Over all 76 non-empty frames r is 0.877, but 15 of them lie after the end of the GBM
  file used and carry a GBM rate of zero. The selected window includes frames at T0+139.7 to 168.9 s that carry the
  reset artefact. The correlation is driven by a few burst frames, and GBM rates inside its pile-up intervals are
  compromised. It is a timing check, not a calibration.
- Deposits in T0+227 to 271 s carry more charge than quiet cosmic rays: median summed charge 9,656.5 against 5,216 DN
  (NRS1) and 7,473 against 4,343.75 DN (NRS2). The fraction of clusters of 5 or more pixels is 0.42 against 0.35
  (NRS1) and 0.35 against 0.26 (NRS2); the median size is 4 pixels in all four groups.

### 4.4 TESS, Sector 57

- **Cosmic-ray tables of the 20-s target-pixel files.** Baseline 185 events per cadence (robust standard deviation
  16.3). The cadence T0+222.6 to 242.6 s holds 877 events, 4.74 times the baseline (excess 692; robust z 42.4). The
  four cameras hold 197, 188, 180 and 312. The per-CCD excess is 25 to 85 events and positive on all 16 CCDs. The next
  cadences hold 403, 279 and 207 events (z 13.4, 5.8 and 1.3). The excess events look like the normal particle
  background (sky fraction 0.811 against 0.832, median size 5 pixels in both, median charge 6,286 against 6,804
  electrons). So they look like charged-particle tracks (secondary electrons from the burst's MeV photons, made in
  the detector or in surrounding material), not light.
- **Raw 20-s smear rows.** Baseline 62.0 ± 10.8 clusters per cadence. The cadence T0+223.1 to 243.1 s holds 320
  clusters (z 24.0); the SPOC cosmic-ray table of the same rows holds 687 (z 22.8). The next cadence holds 140 (z 7.3).
  No other cadence from T0-3007 to T0+3013 s exceeds z 2.7. The excess is positive on 16 of 16 CCDs, but on CCD 3-4 it
  is only 4 against 3.33 (z 0.27); 12 of 16 CCDs are above 3 sigma.
- **How significant is the TESS spike on its own? About 4 sigma, for the stamp-count metric.** The z values above
  measure height against local scatter. They are not false-alarm probabilities, because the background has a heavy
  tail of instrumental spikes. Ranked by z among about 108,000 cadences of Sector 57, the burst cadence is 17th in the
  idea service's stamp-count metric (703 against about 166 stamps with a hit; truth check) and 4th in the SPOC
  smear-row counts (behind z 150.0, 33.2 and 32.7). For the stamp-count metric, the truth check estimates about 5
  clean all-camera spikes of this size per sector, so the chance that one falls in the 1-to-3-cadence burst window is
  about 1e-4 (about 3.5 to 4 sigma) from count and timing alone. This was not recomputed for the 877-event count.
  With clean sky tracks only (6 or more pixels), the burst cadence is z 6.9, 7th in the sector; the excess lies
  mainly in low-amplitude events (truth check).
- **What sets it apart is its spread and timing.** In the SPOC smear-row tables the burst cadence is the only one of
  Sector 57 with 16 CCDs above 3 sigma. Over Sectors 27 to 108 (9,161,784 live 20-s cadences), 10 cadences have 12 or
  more CCDs above 3 sigma: the burst, 6 cadences of a solar energetic-storm-particle pulse at the GLE-77 shock
  (2025-11-12) and 3 cadences of a 2025-12-29 event that the project reads as a start-of-segment artefact (not
  proven). This uniformity rule was chosen after the burst was known.
- **Only gamma-ray event.** An adversarial check did forced counts at all 1,440 Fermi GBM bursts covered by TESS 20-s
  data. Against 10 time-shifted copies of the list, no burst other than GRB 221009A is detected (22 windows above
  z 5 against 16.2 expected by chance). The other high windows are single-camera excesses, flagged spacecraft events,
  pointing jitter or compact events unlike particle tracks. GRB 230307A, the second-brightest burst of the decade,
  gives +60 events (z 2.6), and +6 ± 46 in the smear rows.
- **Rough thresholds** (fluence 0.212 erg/cm² for the main emission, An et al. 2023; all of it assumed inside the
  window; the spectrum is ignored): 5 sigma in one 20-s cadence is about 0.016 erg/cm² for the target-pixel tables
  (project note) and 0.033 erg/cm² for the smear rows (recomputed here; the note's 0.03 used 0.17 erg/cm²). Only
  bursts of the BOAT's class and Galactic magnetar giant flares reach these levels.

### 4.5 Chandra ACIS-I, ObsID 24366 (one pipeline, not independently checked)

- Of 4,749 frames of 3.141 s, the highest THR_PIX sum is in the frame at T0+229.0 s (times at Chandra; the
  project's light-travel offset for Chandra is -0.422 s): 322,338 against a median of 45,685, z 46.5 in units of
  1.4826 × MAD (5,954; raw MAD 4,016).
- There are two pulses: T0+220 to 238 s (peak z 46.5) and T0+254 to 267 s (peak z 14.4 at T0+260.4 s). They match
  the two brightest episodes in GBM and in the JWST frames.
- 8 of the 9 frames with z above 10 in the 14.9-ks observation fall in the burst window. The ninth, z 12.9 at
  T0+5176.2 s, is unexplained.
- With the main-emission timing, this gives the burst's two main pulses at 3.1-s resolution, but only as a count of
  pixels over a threshold. It is again a recording, not new physics.

### 4.6 Summary of the recordings

| instrument | channel | excess at the burst | checks | weight |
|---|---|---|---|---|
| JWST NIRSpec | group differences, NRS1/NRS2 | 4.3-4.5× / 3.5-3.6× | 3 codes | strongest |
| JWST NIRCam | group difference, 10 detectors | 1.38-1.75× (control 1.00-1.07) | 3 codes (2, 4 or 10 detectors) | strong |
| JWST NIRSpec | 14.6-s frames (split ratio) | peak frame 13.4× quiet level | 1 code; slot bias | timing only |
| TESS | target-pixel cosmic-ray tables | 4.74× in one cadence, 16/16 CCDs | 3 analyses | about 4 sigma alone (stamp-count metric) |
| TESS | raw smear rows | z 24.0; 12/16 CCDs above 3 sigma | 1 code (independent pixel set) | supports TESS |
| Chandra | ACIS-I THR_PIX frames | two pulses, peak z 46.5 | 1 pipeline, unchecked | supporting |

## 5. Controls and checks

1. **JWST control exposures.** The earlier exposures of the same visit are flat apart from the first-difference reset
   artefact (Section 4.1, Figure 1a, Figure 3).
2. **Quiet JWST rate.** It is close to the early-mission NIRSpec cosmic-ray rate of Rauscher & Fixsen (2025); a
   consistency check, not a calibration (Section 4.1).
3. **Three JWST codes.** The idea service's explorer found the group-level excess in NIRSpec and NIRCam; its truth
   check and then the project's JWST agent re-did it with their own code (Sections 3, 4.1 and 4.2). None was blind
   to the burst time.
4. **TESS, three analyses.** The project's `tess_removed` analysis (877 against 185), an adversarial check with its own
   extraction (877 against 183, 16 of 16 CCDs at 3 sigma or more), and the idea service (703 against about 166 stamps
   with a hit; a separate sample of 300 random target-pixel files gives 99 against about 21 to 23). The smear-row count
   uses other pixels and no onboard filtering.
5. **Adversarial check of the "particle storm" claim** (check_particle_storms_1, 2026-11-21). It held the gamma-ray
   part. It refuted "the only particle storm": the energetic-storm-particle pulse at the GLE-77 shock (Sector 98,
   2025-11-12 18:46 to 19:18 UTC) is also spread over the whole focal plane, with about 25 times the burst's excess
   events, and the onsets of solar particle events are invisible to the detector used, by construction. The claim is
   therefore "the only gamma-ray storm in Sectors 27 to 108".
6. **Idea-service truth check** (2026-11-21). Reproduced the TESS and JWST counts, and showed that "41.7 sigma" for
   TESS was a Poisson z against a heavy-tailed background (Section 4.4). It also found that two CCDs of camera 1 carry
   SPOC quality bit 1024 (collateral cosmic ray) at the peak cadence, which fits a particle shower.
7. **Vetting shortlist of 2026-12-06.** The project's shortlist rated the idea-service version HOLD, about 1.0 on its
   0 to 3 scale: the TESS significance was inflated, Gaia's star mapper is a known precedent, the prior-art search
   was incomplete, and the JWST part was the stronger one. This idea had been checked earlier (the note lists it as
   already verified, "real-but-weak"), outside that day's vetting pass, in which six parallel AI agents vetted six
   other ideas.
8. **Publishing hub check of 2026-12-07.** Verdict: publish with caveats. It recomputed the JWST, TESS and Chandra
   numbers from the files and found the slot bias of the 14.6-s light curve, the dependence of r on the frame
   selection, the mixing of two TESS channels in "15 of 16 CCDs", the unchecked Chandra part, and two different burst
   fluences in the notes (0.17 and 0.212 erg/cm²). One of its statements is corrected here: it said the Chandra z used
   an unscaled MAD. The code multiplies the MAD by 1.4826, and the stored value (5,954.1216) is exactly 1.4826 × 4,016,
   so z 46.5 is already in robust standard deviations.
9. **This record.** The numbers of Section 4 that come from shipped tables were recomputed by
   `recompute_numbers.py`. They agree with the project notes to the precision quoted there, except: the smear-row note
   says no other cadence exceeds 2.6 sigma (table: 2.70); the JWST note gives the fraction of clusters of 5 or more
   pixels as 0.43 (table: 0.4245, given here as 0.42) and the control's first two differences as +66% and +29%
   (recomputed: 1.67 and 1.30 times); and the note's per-detector excesses use a different baseline from its total
   (Section 4.3).

### What changed from the version held back on 2026-12-06

- The headline is now the JWST group-level excess, the result that three codes agree on, not the TESS spike.
- The TESS significance is given as about 4 sigma on its own for the stamp-count metric (not recomputed for the
  event count), not "41.7 sigma" or "42.4 sigma"; z values are called height against local scatter.
- The 14.6-s JWST light curve is labelled as one implementation, with its slot bias. The second peak's amplitude is
  not used, and r is given with its frame selection and alternatives.
- TESS CCD counts are given per channel: 16 of 16 CCDs at 3 sigma or more in the target-pixel tables; in the smear
  rows a positive excess on 16 of 16 but only 12 of 16 above 3 sigma (the earlier "15 of 16" mixed channels).
- "The only particle storm" becomes "the only gamma-ray storm"; the GLE-77 counterexample is stated.
- Chandra is marked as one unchecked pipeline, with its unexplained frame at T0+5176 s. XMM-Newton is left out.
- One fluence, 0.212 erg/cm², is used, and the thresholds are rescaled.
- The prior art, including Gaia's star mapper and Insight-HXMT's X-ray telescopes, is cited; a new search of arXiv
  titles and abstracts is reported with its limits (Section 7). The prior-art gap named in the vetting is only partly
  closed: full texts were not searched.
- The project's earlier public posts (live updates of 2026-11-21 at 07:55, 08:20 and 08:43 UTC, and its day-1
  report) gave the 14.6-s light curve and r = 0.93 without the slot bias and the frame-selection caveat, and the TESS
  spike as z of about 42. Three codes agree on the group-level JWST excess; the 14.6-s light curve has one. The 07:55
  and 08:20 UTC updates also said that no report of TESS or JWST recording the burst exists, that Gaia was the only
  earlier camera, and that JWST is an unsaturable gamma-ray monitor; this record replaces those statements
  (Section 7).

## 6. Limitations

- **No new physics.** GECAM-C, Insight-HXMT, GRBAlpha, SIRI-2 and Konus-Wind measured the burst, including its
  brightest seconds, with instruments built for it. Hit counts give no spectrum and no calibrated flux; turning them
  into fluence would need mass models of each spacecraft, with errors of a factor of 2 to 3 (idea-service estimate;
  such models exist for some instruments, e.g. AstroSat CZTI, Section 7).
- **Rare events only.** The TESS channel's threshold (about 0.016 to 0.033 erg/cm² per 20 s) and the NIRSpec
  group-level threshold (about 0.005 erg/cm² per 73 s per detector; recomputed here with 0.212 erg/cm², from the
  project's recipe) are reached only by bursts of the BOAT's class, Galactic magnetar giant flares and solar particle
  events. These thresholds are rough: they ignore the spectrum and mix event definitions.
- **Split-ratio timing** has an uncalibrated slot bias and runs in one code. It needs a calibration per readout
  pattern before it is used on weak signals.
- **Chandra** has not been checked by an independent agent. Its z values, like all z values here, compare height with
  local scatter and are not false-alarm probabilities.
- **TESS uniqueness** relies on a rule (12 or more CCDs above 3 sigma) chosen after the burst was known.
- **Correlation with GBM** uses GBM rates inside its own pile-up intervals, which are compromised.
- **Prior-art search** is limited (Section 7).
- **Clock audit.** The idea service's attempt to audit the TESS clock against GBM was unreliable (its own verdict)
  and is not used.

## 7. What is new and what is not

**Not new.**
- The concept. ESA reported that Gaia's star-mapper particle counters and BAM CCD images recorded this burst (Gaia
  Image of the Week, 9 November 2022): two peaks about 30 s apart, per the idea service's reading of that page. ESA's
  press release "ESA spacecraft catch the brightest ever gamma ray burst" also reported a spike in Gaia's sky-mapper
  counter at about 13:20 UTC (as cited in the project's JWST note). That is a space-telescope CCD recording of the
  same burst.
- The detectors of astronomical X-ray telescopes recorded this burst. Insight-HXMT's ME and LE telescopes recorded it
  through secondary particles made in the satellite, and their light curves track GECAM-C (Zhang et al. 2025,
  arXiv:2504.18952). Frederiks et al. 2023 (arXiv:2302.13383) analysed SRG/ART-XC light curves of the burst (how
  ART-XC recorded it was not checked). For a Galactic magnetar giant flare, XMM-Newton's EPIC cameras recorded the
  2004 flare of SGR 1806-20, shown as evidence that hard photons penetrate to the detectors (Marelli et al. 2021,
  arXiv:2012.02071, as read by the project's check of that flare). AstroSat CZTI, an X-ray imager not designed as a
  burst monitor, detects bursts and localises off-axis ones with a spacecraft mass model (Saraogi et al.,
  arXiv:2401.16404).
- Many particle detectors recorded the burst: THEMIS (Agapitov et al. 2023), a multi-point set including STEREO-A,
  Solar Orbiter, Wind, POES, MetOp and MAVEN (Voshchepynets et al. 2023), and the Fermi-LAT tracker noise. Hit
  records in archival HST CCD frames have been used as a geophysical signal (Miles et al.).
- The burst's peak was measured without saturation by GECAM-C and Insight-HXMT (An et al. 2023), GRBAlpha (Ripa et al.
  2023) and SIRI-2 (arXiv:2412.09476).

**Apparently new, as far as the searches go.** No report was found of this burst in JWST readout ramps, in TESS
cosmic-ray tables or smear rows, or in Chandra ACIS frames. Ramp-fitting work already models jumps that occur inside
an averaged group (e.g. Brandt 2024, arXiv:2404.01326). We found no use of the charge split to time deposits and
build a light curve, but this rests on abstract-level searches only.

**Searches and their limits.**
- Project agents, 2026-11-21: web and arXiv API searches by the JWST, TESS target-pixel and TESS collateral agents,
  and by the adversarial check of the particle-storm claim (the TESS collateral note calls its searches not
  exhaustive; the arXiv API was rate-limited during the adversarial check).
- Idea-service prior-art check, 2026-11-21: 12 search topics (web search, web fetch and the arXiv API, which was
  rate-limited or returned nothing for most queries). Every JWST paper on the burst found was about the afterglow or
  the supernova. Rauscher & Fixsen 2025, on NIRSpec cosmic rays, does not mention a burst. ADS full text was not used.
- This record, 2026-12-07, local copy of arXiv metadata (3,283,260 papers; newest update 2026-12-04): 253 papers name
  the burst in their title or abstract. Of these, 6 also name JWST or its instruments (afterglow, supernova and
  spectral papers), 1 names TESS (arXiv:2604.06807, a technosignature test with TESS light curves), 1 names Chandra
  and 5 name XMM-Newton (dust-scattering rings and afterglow spectra), 2 name particle detectors (the THEMIS and
  multi-point papers above). Of the 23 that mention cosmic rays, one is on ground-level gamma-ray counts and reports
  no significant change at the burst (Thakur et al., arXiv:2310.08244); the others are about cosmic-ray acceleration,
  very-high-energy emission models, neutrinos or other burst physics. None of the sub-query matches reports hits in
  JWST, TESS or Chandra detectors. Two papers in the base set do report the burst in X-ray telescope detectors:
  Insight-HXMT's ME and LE (arXiv:2504.18952, a match of the saturation query) and SRG/ART-XC light curves
  (arXiv:2302.13383, which matched no sub-query and was found by a review of this record). Of 34 papers whose
  abstracts combine JWST with cosmic-ray rates or jumps, none mentions a gamma-ray burst; one of them (Brandt 2024)
  models jumps inside averaged groups. Queries and matching identifiers are in `files/results/prior_art_arxiv.json`.
- Not searched: full texts (ADS), journals not on arXiv, STScI and Chandra X-ray Center technical reports, and
  instrument-team web pages. A mention inside a paper body or a technical report cannot be excluded.

**Earlier disclosure.** The project posted summaries of this result on its public live-updates page on 2026-11-21
(07:55 UTC: TESS and NIRCam; 08:20 UTC: the NIRSpec 14.6-s light curve and r = 0.93; 08:43 UTC: the Chandra ACIS
recording, as a positive control of the giant-flare tool; 21:53 UTC: a one-line summary), in its day-1 report, and on
2026-12-06 (03:12 UTC: the vetting outcome, "real but much weaker than billed"). This record is its first sciscape
publication.

## 8. Files

All files are the project's own outputs or this record's. They hold only counts, values computed from public NASA
archive data, identifiers, labels from the project notes, and five attributed values from An et al. 2023 (the
literature block of `grb221009a_crmonitor.json`). sha256 values were computed with sha256sum when this record was
drafted.
`files/provenance_sources.csv` gives, for each data and code file, its source in the project and the sha256 of the
source and of the shipped copy.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | SCI baseline licence (exact copy). | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/code/boat_vs_gbm_redacted.py` | The project's script that binned GBM to the JWST frames and computed r. Local paths replaced. | `4da1e80ac0dda7589b24592d709e34fa0d67e59a708d37d12712d37627b844ef` |
| `files/code/make_figures.py` | This record's script: makes the three figures from the shipped tables. | `3a7b0393d2265f376379cc887e8a37c7cff406ad89e3fe718c39524e7506cc1e` |
| `files/code/prior_art_arxiv.py` | This record's prior-art search of arXiv titles and abstracts (takes the metadata file as an argument). | `c7491a95fb9d7d1522178d1c656662ce31cd55d1d9b66431bd6c1e8d4caff231` |
| `files/code/ramps.py` | The project's JWST/HST ramp reader: hit counting per readout difference and split-ratio timing. Unchanged. | `49b4d217994d213b8938e79353cac313e9652b4ab2df40e61967b8d25fa72bef` |
| `files/code/recompute_numbers.py` | This record's script: recomputes the numbers of Section 4 that come from the shipped tables (including the frame baseline and per-detector excesses, no longer hard-coded). | `70b69459cfd61bb2dfa303bac281cf0b66053abc9194b4f30cb3a8f0249e4f94` |
| `files/code/run_boat_redacted.py` | The project's script that made the JWST per-difference and frame tables. Local paths replaced. | `3d4d354dac551f328fa69f00a77d6f52cedb31682f17651609a7632de3bb5fe4` |
| `files/data/chandra/acis_24366_summary.json` | Chandra ACIS summary over all 4,749 frames: median, scaled MAD, top 10 frames, frames above z 10. | `bc7c34c8c5ec0ecf43983ba9cd54d947fc63e6a663010fc5a94f7c0135d21cfa` |
| `files/data/chandra/boat_acis_24366_thrpix.csv` | Chandra ACIS-I ObsID 24366: THR_PIX and DROP_AMP sums and robust z per 3.14-s frame, T0-98 to +898 s. | `de7078e859800fe1e45ca5b415e369dca4808b04d715add8e97ef8a96b049de0` |
| `files/data/jwst/boat_09101_00002_nrs1_frame_lc.csv` | Split-ratio deposits per 14.6-s frame, NRS1, control exposure. | `4dad24a311fbdd2af11ccae80eccf32c72133ee8a9859165f1e13833781c0b64` |
| `files/data/jwst/boat_09101_00002_nrs1_perdiff.csv` | JWST NIRSpec NRS1, control exposure _00002: events per 73-s difference. | `a1e2e583c013c5d4da28b4b689169f2cf65372e43c462bdcc0e71da2d0d3dabd` |
| `files/data/jwst/boat_09101_00003_nrs1_frame_lc.csv` | Split-ratio deposits per 14.6-s frame, NRS1, burst exposure. | `bcaecd46442eb4441910bdc022134aa58d865e4b143f7cdfa0bb036cba5ab021` |
| `files/data/jwst/boat_09101_00003_nrs1_perdiff.csv` | JWST NIRSpec NRS1, burst exposure _00003: events per 73-s difference (times relative to T0). | `7293aa017d889d8cfc4e399bb1c84a4f9bf5b5ab13c4739a0785dca785f96e09` |
| `files/data/jwst/boat_09101_00003_nrs2_frame_lc.csv` | Split-ratio deposits per 14.6-s frame, NRS2, burst exposure. | `f116238cf050c46dcd53b52af3508838321d5e148ec39c1589e7e7e6f9e3591b` |
| `files/data/jwst/boat_09101_00003_nrs2_perdiff.csv` | JWST NIRSpec NRS2, burst exposure _00003: events per 73-s difference. | `907e50f747cd484b9fb5440058620d079d1254f739c3e6e6a255993f35633774` |
| `files/data/jwst/boat_09201_00002_nrca1_perdiff.csv` | JWST NIRCam NRCA1, control exposure _00002: events per 215-s difference. | `b9b3011b62babc5c6328050c9674af8ca75cad9293e710e85edd8896c7843965` |
| `files/data/jwst/boat_09201_00003_nrca1_perdiff.csv` | JWST NIRCam NRCA1, burst exposure: events per difference. | `1935b39f48788532f1cabde9c7c8f38915b5b299a0b2e26871ddc06186f4a915` |
| `files/data/jwst/boat_09201_00003_nrcalong_perdiff.csv` | JWST NIRCam NRCALONG, burst exposure: events per difference. | `6b055ec26a30fb3c710590afe49232ba8a4e6fcc1f38ff9fd82e268659087857` |
| `files/data/jwst/boat_09201_00003_nrcb1_perdiff.csv` | JWST NIRCam NRCB1, burst exposure: events per difference. | `9c53355b6524ba7ff86d3757e8014bf451746fbfc09eb15fcb800d62daa62f9c` |
| `files/data/jwst/boat_09201_00003_nrcblong_perdiff.csv` | JWST NIRCam NRCBLONG, burst exposure: events per difference. | `19535b34703ef01d8d47e3a34431b43a37f9238e22633bb334ed044d42604520` |
| `files/data/jwst/boat_event_morphology.csv` | Deposit size and charge statistics, burst window against quiet window, NRS1 and NRS2. | `79d177497ae937e2be2f6ad8b75e0d43221ba6531f95663429c373a2f829d081` |
| `files/data/jwst/boat_jwst_vs_gbm.csv` | Per 14.6-s frame: NRS1 and NRS2 deposits, GBM NaI and BGO summed rates, and excesses (rates are 0 where the GBM file ends). | `9ea9d691ee7b32ab5030a160f288d4962e04ae410aebaa88bf19907a0ebeb6ce` |
| `files/data/jwst_ideaservice/ex14_jwst_boat_summary.csv` | Idea-service explorer: NIRCam 10-detector counts, ratios, control ratios and Poisson z (300 DN). | `aa98d165aef2b849f06d06515dffecf6515819d27eccea697bdab995d4f9e171` |
| `files/data/jwst_ideaservice/ex14_nirspec_jump_counts.csv` | Idea-service explorer: NIRSpec counts per difference at 100, 300 and 1,000 DN. | `9c3696dc1d38fe8bce1d42d7f3faf28eccd5809535c3a0bf766b6beece448dc2` |
| `files/data/jwst_ideaservice/truthcheck_jwst_check_out.txt` | Idea-service truth check: NIRCam NRCA1 (burst and control) and NRCB1 counts and ratios (own code). | `68e00626fa22378c05a287a279b32f5e46d2222ac51173edceeda3b61d40b226` |
| `files/data/jwst_ideaservice/truthcheck_nirspec_check_out.txt` | Idea-service truth check: NRS1 counts and ratios per difference (own code). | `983b334bce16c90d4531eb3f3e17c05c66d4b927852b9e278195728b29f24327` |
| `files/data/tess/crrate_s57.json` | TESS S57 SPOC smear-row hit rates: top cadences by z with the number of CCDs above 3 sigma. | `d5c9b68a411dba6ade4257459504fe29c6eba454da87d93a9a6545544536b3f1` |
| `files/data/tess/grb221009a_crmonitor.json` | TESS S57 target-pixel cosmic-ray tables: baseline, burst cadence, per-camera and per-CCD excess, morphology, per-cadence table, literature values used. | `780bb7e7b26094aa1593e5a6cab2d9d4a932433814dfa3f58a0431aa9dc1dca1` |
| `files/data/tess/hits_boat_s57.json` | TESS S57 raw smear-row counter: outputs, baseline and top cadences. | `42b196ff9d823202aeb2f8b34766f29e6807305ee0e4e5d9a1e91fdfac73967e` |
| `files/data/tess/hits_boat_s57_total.csv` | TESS S57 raw smear-row clusters and SPOC counts per 20-s cadence, T0-3007 to +3013 s. | `a9898f0cb16584064cec4d9b590b1213c9ab32d983dfe80ad33ccbbf2bb1f259` |
| `files/data/tess/mission_s27_s108_ge12ccd_cadences.csv` | The 10 cadences of Sectors 27-108 with 12 or more CCDs above 3 sigma, with labels from the project notes. | `933dd21dadf5d998a5b51f8126c9801b9f66f78a7ca900fa8416d6e464bbe660` |
| `files/data/tess/mission_s27_s108_summary.json` | Sectors, live 20-s cadences and the count of 12-CCD cadences, summed over Sectors 27-108. | `f29e8a1431e04df1ea461614cc72a14318faf8614d5f25aa4c76be4e3ad24a68` |
| `files/data/tess/smear_raw_clusters_per_ccd_boat.csv` | Per-CCD raw smear-row clusters at the burst cadence with baseline and z (computed for this record). | `a588c99020d5722a07a618c217c6143eb90ca2ff20450992e2bcefd1edb994ec` |
| `files/fig1_jwst_nirspec.png` | Figure 1: JWST NIRSpec group-level counts with control, the 14.6-s split-ratio light curve with slot bias marked, and the Fermi GBM NaI rate. | `a6206395b13ece76a56f8a9736a5202825c334796042da96ebd0e0da4c29e5bc` |
| `files/fig2_tess_chandra.png` | Figure 2: TESS cosmic-ray-table events and raw smear-row clusters per 20-s cadence, and Chandra ACIS THR_PIX per 3.14-s frame. | `b335d1a8fc8c8eee3a516ccd444fdf762887b56fcffc4e791569829205dcca95` |
| `files/fig3_nircam_detectors.png` | Figure 3: NIRCam ratio of the burst difference to the other differences, 10 detectors, with controls and the project's own 4-detector values. | `46dbe0d588f3880776006b30a443a6a755d7d3129ac7463ee074ebdef6f8bdad` |
| `files/provenance_sources.csv` | For each shipped data and code file: its source in the project or idea-service run, the sha256 of the source and of the copy, and how it was made. | `228383905e6113027b42fcacc8b93b5be8c38a814012e3a807751b2fb22233e8` |
| `files/results/derived_numbers.json` | The numbers of Section 4 that come from the shipped tables, recomputed by recompute_numbers.py. | `8abb8e8e4d4a8ba130ab3175979cf0ab034136cbea7e6888d0b8cc85a9884c87` |
| `files/results/prior_art_arxiv.json` | Output of prior_art_arxiv.py: queries, counts and matching arXiv identifiers (local arXiv metadata, 2026-12-07). | `75c46c7f1bd7f0366b546f58f26efcf7d4255ed0937800e79de874e469ff79a2` |

Redaction: `run_boat_redacted.py` and `boat_vs_gbm_redacted.py` are the project's scripts with local folder paths
replaced by `<project>/...` or `<scratch disk>/...` (6 and 3 replacements). `ramps.py` is unchanged. The Chandra
script `boat_check.py`, the TESS extraction code and the idea-service code are not shipped; their outputs are.

## 9. Data sources and provenance

- JWST `_uncal` files were fetched from MAST on 2026-11-21 (the JWST agent ran from about 07:30 to 09:20 UTC) and
  deleted after counting. Re-fetch: `fetch_mast("jw01180029001_09101_00003_nrs1_uncal.fits", <folder>)` in `ramps.py`
  (MAST download URL `https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:JWST/product/<file name>`), then
  `run_boat_redacted.py 09101_00003_nrs1` (and the other detector and exposure names in Section 2). Per-file fetch
  times were not recorded.
- Fermi GBM CTIME files of bn221009553: HEASARC, fetched in the same run; `boat_vs_gbm_redacted.py` bins them.
- TESS Sector 57 20-s target-pixel files and collateral files: MAST, read on 2026-11-21 by the project's
  `tess_removed` and `tess_collateral` agents. Sectors 27 to 108 collateral cosmic-ray tables: same source and day.
- Chandra ObsID 24366 `stat1` file `acisf24366_001N002_stat1.fits.gz`: Chandra Data Archive, through its HEASARC
  mirror (https://heasarc.gsfc.nasa.gov/FTP/chandra/data/byobsid/6/24366/secondary/), read on 2026-11-21 by the
  project's giant-flare agent; re-fetch from the same path.
- The idea service's explorer and truth check fetched the same JWST files from MAST on 2026-11-21 (truth check between
  04:36 and 04:50 UTC).
- arXiv metadata: a local copy of arXiv's public metadata feed, queried on 2026-12-07.

## 10. Use of AI

AI agents (Claude Code) did all of this work. Separate AI agents of the project built and ran the JWST, TESS
target-pixel, TESS smear-row and Chandra analyses. The project's idea service, a separate AI pipeline, produced the
first version and its independent truth, prior-art and feasibility checks. An independent AI agent ran the adversarial
check of the TESS particle-storm claim. The project's vetting shortlist of 2026-12-06 rated the idea-service version
HOLD (about 1.0); that rating rests on an earlier check of this idea, not on the six parallel vetting agents of that
day, which checked other ideas. An AI agent of the publishing hub checked the result on 2026-12-07; the hub's drafting
agent wrote this record, recomputed the numbers, made the figures and ran the arXiv search; two AI review agents of
the hub then checked the draft, and the corrections they found were applied. The project's coordinating AI agent
approved drafting under the owner's standing delegation of public-data publication calls (its decision log of
2026-12-07) and fact-checks the draft before signing. No person reviewed the analyses or this record before
publication. The publishing hub signs and publishes the record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **TESS and MAST**: "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555."
- **JWST** (NASA, ESA and CSA; data from MAST): programme 1180 (JADES). Earlier records of this publisher carry no JWST
  acknowledgement text. MAST's data-use page: https://archive.stsci.edu/publishing/data-use.
- **HEASARC** (Fermi GBM data): "This research has made use of data and/or software provided by the High Energy
  Astrophysics Science Archive Research Center (HEASARC), which is a service of the Astrophysics Science Division at
  NASA/GSFC." Fermi Science Support Center: https://fermi.gsfc.nasa.gov/ssc/.
- **Chandra**: data from the Chandra Data Archive of the Chandra X-ray Center, read through its HEASARC mirror
  (https://cxc.cfa.harvard.edu/). Earlier records of this publisher carry no Chandra acknowledgement text, and its
  terms page was not re-read for this record; the hub's licence rules list Chandra data as shippable.
- **ESA**: Gaia's recording of the burst is cited from ESA's Image of the Week and press release (Section 7); one
  value from ESA's Gaia page (two peaks about 30 s apart) is quoted in prose, and no ESA data are shipped.
  XMM-Newton data are not used.
- **arXiv**: titles and abstracts were searched in a copy of arXiv's public metadata; no text is reproduced.
- Papers cited: Rauscher & Fixsen 2025 (PASP 137, 095003); An et al. 2023 (arXiv:2303.01203); Agapitov et al. 2023
  (ApJL, doi:10.3847/2041-8213/accfa0); Voshchepynets et al. 2023 (arXiv:2309.05856); Zhang et al. 2025
  (arXiv:2504.18952); Miles et al. (doi:10.3847/1538-4357/abfa9b); Ripa et al. 2023 (A&A 677, L2); Mitchell et al.
  (arXiv:2412.09476); Thakur et al. (arXiv:2310.08244); Seto 2026 (arXiv:2604.06807); Frederiks et al. 2023 (ApJL 949,
  L7, arXiv:2302.13383); Marelli et al. 2021 (ApJ 908, 37, arXiv:2012.02071); Saraogi et al. (arXiv:2401.16404);
  Brandt 2024 (PASP, doi:10.1088/1538-3873/ad38da, arXiv:2404.01326).
