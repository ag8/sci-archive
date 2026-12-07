# Chandra HRC-I, pointed at M31 with SGR 1806-20 109.5° off-axis, recorded the 2004 giant flare: spike, precursor (131 counts vs 62.7 expected) and 7.56-s pulsating tail; no earlier report found

> **What this is.** A short archival data note. It reports a recording, not a test of a hypothesis, and nothing in it
> was pre-registered.
>
> **Main result.** Chandra HRC-I observation (ObsID) 5926 was pointed at the galaxy M31 when the 2004 December 27 giant
> flare of the magnetar SGR 1806-20 arrived. The source was 109.5° from the boresight, so the gamma rays came from
> behind the telescope and reached the detector through the spacecraft and its shielding. The flare's spike, its faint
> precursor about 143 s earlier and its pulsating tail are all in the event list. The spike is the densest 20-ms window
> of all 1,774,591 events, found without using a predicted time. The precursor gives 131 counts in RHESSI's published
> window against 62.7 expected; none of 569,480 overlapping control windows in the observation reaches 131 (maximum
> 106; of the 27,119 non-overlapping windows, maximum 102). A blind period search of the tail finds a period near
> 7.56 s, the magnetar's spin period. During the spike the detector was nearly all dead time and its telemetry was
> saturated, so the counts show that the flare happened but do not measure its brightness.
>
> **Main caveats.** This adds no flare physics beyond what RHESSI, INTEGRAL, Geotail and other gamma-ray instruments
> measured in 2004. It is an archival curiosity and a timing and calibration note. The HRC's first response lies
> within 2.5 ms of RHESSI's onset; whether it comes just before or just after depends on which published RHESSI time
> is used (section 4.1). "No earlier report" means none in the sources searched (section 7); instrument memos were not
> searched. The XMM-Newton EPIC recording of the same flare
> is already published (Marelli et al. 2021); only XMM-Newton's radiation monitor and RGS channels appear unreported.
> Short notes on this result, with some numbers that are corrected here, appeared on the project's own progress page in
> November 2026 (section 7.3).

Written 7 December 2026 from the project's notes and result files. The analysis and its two adversarial checks were
done by AI agents (Claude Code) on 21 November 2026 (section 10).

**Terms used.** *Giant flare*: a rare, extremely bright outburst of a magnetar (a neutron star with a very strong
magnetic field); it starts with a spike lasting a fraction of a second, followed by a tail of several minutes that
pulses at the star's spin period. *Precursor*: a short, faint burst that preceded the 2004 spike by about 143 s.
*HRC-I*: the High Resolution Camera imaging detector on NASA's Chandra X-ray Observatory. *ObsID*: observation
identifier. *Event*: one detected count, with a time tag. *Geocentric time*: the time at which the flare's wavefront
passed Earth's centre. *RHESSI, INTEGRAL, Geotail*: spacecraft whose gamma-ray or particle detectors measured this flare
in 2004. *Z²*: a statistic that measures how strongly event times cluster at one phase of a trial period. *dtf1, mtl1*:
the HRC dead-time-factor file and the mission time-line file. *EPHIN*: a particle detector on Chandra. *RM, RGS, EPIC*:
XMM-Newton's radiation monitor, Reflection Grating Spectrometers and main cameras. *t_ref*: the time zero of this
record's tables and figure (section 3).

## 1. Question

On 2004 December 27 at about 21:30:26 UTC the most energetic magnetar flare yet seen in our Galaxy, from SGR 1806-20,
saturated nearly every gamma-ray detector that saw it. Space telescopes that were observing other
targets at that moment may also have recorded it, as a burst of background counts. This record asks what Chandra's
HRC-I recorded, and what that record (and XMM-Newton's housekeeping channels) adds.

The project built a tool that asks which spacecraft were exposing at a given time and whether their detectors show a
burst of hits. Run on this flare, it found Chandra HRC-I ObsID 5926 and XMM-Newton observation 0210270201 recording
it. It also confirmed a saturated Spitzer MIPS recording found by an earlier project experiment (not covered by this
record's checks, and its novelty was not searched for this record); found RXTE (already published; Israel et al.
2005); found an inconclusive HST WFPC2 exposure (in the earlier experiment, its control showed more hit clusters than
the flare exposure); and found a SOHO CDS raster that was not tested. This record reports the Chandra recording in
detail and the XMM-Newton channels briefly.

## 2. Data

- **Chandra HRC-I ObsID 5926** (field of M31), from the HEASARC mirror of the Chandra Data Archive: the level-1 event
  list (1,774,591 events), the dead-time-factor file (dtf1), the mission time-line file (mtl1, which carries EPHIN rates)
  and Chandra's definitive orbit file. The observation was a routine M31 exposure; it was chosen only because it was
  exposing at the flare time.
- **RHESSI** observing-summary file of 2004-12-27, used only for RHESSI's orbit position.
- **XMM-Newton observation 0210270201** (field of M86): the radiation-monitor, RGS and EPIC housekeeping files and the
  pipeline event lists, from the HEASARC mirror. These are ESA data; this record quotes single values from them in
  prose and ships none of them (section 11).
- **Literature values**: RHESSI's precursor window and rise time (Boggs et al. 2007), INTEGRAL's pulse phase (Mereghetti
  et al. 2005), the source position (radio counterpart; Gaensler et al. 2005), the spin period used for folding,
  7.5565 s (check 1's choice of a value quoted around the flare; its code cites values near 7.56 s), and the tail
  duration (t_evap = 382 s in GCN 2936, as cited by check 1).
- **JPL Horizons**: a state vector of XMM-Newton at the flare time.

The input files were downloaded on 21 November 2026, used and deleted. Their sha256 values were not recorded. All can
be fetched again from the addresses in `files/inputs.csv`.

## 3. Methods

The project ran in three steps on 21 November 2026, each by a separate AI agent:

1. **Execution.** An agent predicted the arrival time of the flare at each spacecraft, found the Chandra and XMM-Newton
   observations, and measured the spike, precursor and tail.
2. **Check 1 (Chandra).** A second agent tried to break the Chandra claim. It wrote new code from scratch
   (`files/code/check1/`), shared none with the execution, and chose different methods:
   - geometry from Chandra's own definitive orbit file instead of JPL Horizons;
   - the conversion from Chandra's time system to UTC by hand (a 64.184-s offset), cross-checked with astropy;
   - the spike located blind, as the densest 20-ms window of the whole observation, with no predicted time;
   - controls for the precursor and the tail taken from the whole 30-ks observation, not from a short stretch.
3. **Check 2 (XMM-Newton).** A third agent did the same for the XMM-Newton claim, with new code
   (`files/code/check2/`) and its own timing: the RHESSI onset plus its own Horizons light-travel offset, two
   independent clock conversions, and the frame timing of the XMM-Newton pipeline (SAS).

All numbers in this record are the checkers' values. Where they differ from the execution's, section 5 says so.

**What was fixed before counting.** Nothing was hash-frozen. The precursor window was taken from RHESSI's published
times (21:28:03.44 to 21:28:04.49 at RHESSI; Boggs et al. 2007), mapped to Chandra, before the counts in it were used
as the statistic. The execution agent had already looked at the event list when check 1 ran, so this is a window fixed
by the literature, not a blind test. The tail period was searched blind over 2 to 20 s, and the spike was found blind.

**Timing.** Times are measured from a reference t_ref = 21:30:26.6194 UTC at Chandra. Check 1 made it by treating
RHESSI's published onset (21:30:26.64 UTC, measured at RHESSI) as if it were geocentric and adding Chandra's offset from
Earth's centre: Chandra was 117,470 km from Earth's centre and received the wavefront 20.609 ms before the geocentre.
This ignores RHESSI's own offset (RHESSI received the wavefront 13.64 ms before the geocentre), so t_ref is 13.64 ms
earlier than RHESSI's quoted onset fully propagated to Chandra. t_ref is a time zero for bookkeeping, not a predicted
arrival. The precursor window is placed with the same shortcut, so it too is 13.64 ms early, which is small against its
1.05-s length. Section 4.1 makes the timing comparison with RHESSI's offset applied. Chandra's clock is stated in the
file header to be good to 50 µs absolute.

**Statistics.**
- Spike: counts in every 20-ms window that starts at an event.
- Precursor: counts in the RHESSI window, against a local background from −260 to −150 s and −136 to −20 s. Controls:
  all 1.05-s windows of the observation at 0.05-s steps (569,480 overlapping, 27,119 non-overlapping), excluding the
  flare. A maximum-likelihood boxcar fit gives the start and end of the HRC precursor.
- Tail: excess counts per 100-s window against the mean of the background before (−600 to −150 s) and after (+700 to
  +1,300 s); a Z²₂ periodogram over 2 to 20 s on the events from +5 to +300 s; the same search on 92 off-flare segments
  of 295 s as a control.

## 4. Results

![Chandra HRC-I ObsID 5926 around the 2004 giant flare](files/fig1_hrc5926_giant_flare.png)

*Figure 1. Times are from t_ref (section 3, Timing). (a) HRC-I events per 10 s around the flare. (b) The precursor in
0.1-s bins; the shaded band is RHESSI's published precursor window. (c) The tail from +5 to +300 s folded at 7.5565 s,
shown twice. (d) Cumulative event tags in milliseconds around t_ref; the orange lines mark RHESSI's rise start as read
from Boggs et al. (2007) Figure 5 (dashed, +9.64 ms) and RHESSI's quoted onset of 21:30:26.64 (dotted, +13.64 ms), both
propagated to Chandra with RHESSI's own offset applied. Data: `files/hrc5926_*.csv`.*

### 4.1 Spike

- The densest 20-ms window of the observation holds **131 events** and starts at 21:30:26.6308 UTC at Chandra (when
  the wavefront reached the spacecraft). The densest window more than 5 s away holds 12, at +72 s, inside the tail.
  Away from the flare, the maximum is 11.
- **Geometry.** SGR 1806-20 was **109.5° from the HRC-I boresight**, so the photons came from behind the telescope. It
  was 93.0° from Earth's centre as seen from Chandra, against Earth's angular radius of 3.1°, so it was not occulted.
- **Event tags around the onset** (from t_ref). Background tags fall at −68.5, −45.9, −32.7 and −5.9 ms. After a 17.3-ms
  gap, the first dense tag is at **t_ref + 11.41 ms** and the second at **t_ref + 12.11 ms**. Measured instead from
  RHESSI's quoted onset fully propagated to Chandra (t_ref + 13.64 ms), they are at −2.23 and −1.53 ms. The +11.41 ms is
  therefore mostly the 13.64-ms shortcut in t_ref, not a late response. From about 1.1 ms after the first dense tag the
  tag spacing locks at about 0.078 ms, which looks like an on-board processing rate limit. There are 137 events in the
  first 50 ms and 147 in the first 100 ms. For about 4.5 s afterwards the telemetered rate sits near the HRC telemetry
  ceiling of about 180 to 200 per second.
- **First response in geocentric time:** 21:30:26.6514 (first dense tag) to 21:30:26.6521 (second).
- **Comparison with RHESSI.** RHESSI, at 576.5 km altitude, received the wavefront 13.64 ms before Earth's centre.
  Reading RHESSI's rise start from Figure 5 of Boggs et al. (2007) as 0.636 s after 21:30:26 at RHESSI puts it at
  21:30:26.6496 geocentric. The HRC first response is then **1.8 to 2.5 ms after RHESSI's rise start** as read from the
  figure. Against RHESSI's quoted onset instead (21:30:26.64 at RHESSI, 21:30:26.6536 geocentric), it is **1.5 to
  2.2 ms before** it. The sign of the offset depends on which RHESSI value is used. Check 1 takes this agreement as an
  end-to-end test of the Chandra clock, orbit and geometry at the level of a few milliseconds; it cannot test the
  50-µs clock specification.
- **This is the HRC's first response, not an onset time.** It depends on the detector: RHESSI's rise has an e-folding
  time of 0.38 ms (check 1), and the HRC responds about 2 ms after the rise start read from the figure. The comparison
  rests on that reading by eye; RHESSI's quoted onset values (21:30:26.64 in Boggs et al. 2007, 21:30:26.65 in GCN 2936)
  are given only to 10 ms.
- **Tag convention.** The HRC tags each event with the time of the previous trigger. At the total trigger rate of
  about 216 per second (dtf1: median 443 triggers per 2.05 s), there is about a 14% chance that a background event falls
  inside the 0.7-ms bracket between the first two dense tags. So the first dense tag could be a background event.
- **Dead-time counters (dtf1).** The 2.05-s row that contains the spike has 15,771 triggers (11,876 valid; dead-time
  factor 0.0187, i.e. the detector was live for about 2% of the row, against about 99% normally), against a median of
  443 triggers. It ranks 4th in the observation. Ranks 1 to 3 (rows at +24,636, +24,638 and +24,659 s) sit at the
  observation's only break in good time (+24,637 to +24,659 s): two rows at a counter-ceiling value with a status bit
  set and one at 29,043. They look like an instrument reset, not a physical event, and EPHIN is quiet there.

### 4.2 Precursor

- **Counts.** RHESSI's window (−143.20 to −142.15 s from t_ref) holds **131 counts against 62.7 expected** from the
  local background. The Poisson tail probability is 3.7 × 10⁻¹⁴.
- **The background is overdispersed**, so the Poisson figure overstates the significance. The empirical statement is
  more robust: across 569,480 overlapping 1.05-s windows in the observation, the maximum is 106 and **none reaches 131**;
  across 27,119 non-overlapping windows the maximum is 102. No non-overlapping window reaches 131, so the per-window
  chance of a background window reaching 131 is below about 1.1 × 10⁻⁴ (one-sided 95% limit, 3/27,119). The per-window
  figure is the relevant one because the window came from RHESSI, not from these data. The control windows have a mean
  of 61.8 and a standard deviation of 12.52, against 7.9 for Poisson counts; 131 is 5.5 of those standard deviations
  above the mean.
- **Blind scan.** Scanning −1,000 to −5 s, the densest 1.05-s window starts at −143.1 s (135 counts), the precursor
  itself. The next best away from it holds 93.
- **Character.** The precursor events are spread over the whole detector (an 8 × 8 chip map against the background map
  gives χ² = 62.3 for 63 degrees of freedom), so they are not an X-ray source or a hot spot. Their pulse heights are low,
  like the spike's (median 73, spike 68.5, background 115; Kolmogorov-Smirnov p = 7.7 × 10⁻⁶ against background). This
  points to the same penetrating photons.
- **The HRC precursor appears to start late.** A maximum-likelihood boxcar (flat-topped) fit gives an HRC start at
  −143.07 s and an end at −142.20 s (0.87 s), against RHESSI's published window of −143.20 to −142.15 s (1.05 s). The
  first 0.1 s of RHESSI's window holds only 3 HRC counts, against about 14 expected if the HRC had responded from
  RHESSI's start (Poisson probability 5 × 10⁻⁴). So the HRC precursor appears to begin about 0.13 s after RHESSI's
  window opens. The 14 expected assumes the precursor runs at its fitted mean rate from the start of RHESSI's window;
  RHESSI's precursor light curve was not compared, so part of the apparent lag may come from the precursor's shape
  (a gradual rise would give the same deficit with no delay). The precursor had a soft spectrum (a 10.4 keV blackbody;
  Boggs et al. 2007), and the HRC sees only the hard photons that penetrate the spacecraft; this may also explain the
  lag, but it was not tested.

### 4.3 Pulsating tail

| Window (s) | Counts | Excess over mean background | Z² at 7.5565 s (window) |
|---|---|---|---|
| +1 to +100 | 9,140 | +3,013 | 101.0 (+5 to +100 s) |
| +100 to +200 | 7,621 | +1,432 | 197.3 |
| +200 to +300 | 6,541 | +352 | 40.3 |
| +300 to +400 | 6,279 | +90 | 13.0 |
| +400 to +500 | 6,184 | −5 | 4.5 |

- The background is 62.33 counts per second before the flare and 61.45 after. The excess fades by 400 to 500 s, close
  to the known tail length of about 380 s (t_evap = 382 s in GCN 2936, as cited by check 1).
- **Blind period search.** A Z²₂ search over 2 to 20 s on the events from +5 to +300 s peaks **near 7.56 s, with
  Z² = 298** (median over the search 5.14). The peak is broad, as expected for 295 s of data (resolution about
  P²/T = 0.19 s), and the five highest grid points (7.52 to 7.59 s) all belong to it. The tail recovers the known spin;
  it does not measure it.
- **Control.** The same search on 92 off-flare segments of 295 s gives a maximum Z² of 47.5 (median 28.9). None comes
  close to 298.
- A fold divided by a smooth envelope gives χ² = 401.7 for 15 degrees of freedom, so the falling trend does not
  produce the signal.
- With phase zero at t_ref, the 16-bin profile peaks at phase 0.375 to 0.5. INTEGRAL put the main pulse
  peak 0.25 to 0.5 cycles after the rise (Mereghetti et al. 2005); the two agree, but the comparison is coarse.

### 4.4 Chandra EPHIN (found by check 1, not checked again)

Chandra's particle detector EPHIN also appears to have responded. Its rates in the mission time line update only every
65.6 s. The SCE150 update at +91.4 s reads 119.0, against a median of 0.49 and a maximum of 10.7 elsewhere in the
observation; the next updates read 69.0, 73.4, 37.3 and 3.5. The harder channels SCE1300 and SCE3000 jump only in the
+91.4-s update (1.61 and 1.25, against maxima elsewhere of 0.38 and 0.85). SCE300 and SCP4 also peak there, and they
stay above their maxima elsewhere for the next three updates.

The jump appears in the update tagged +91.4 s, not in the one tagged +25.8 s; the spike falls between the updates
tagged −39.8 s and +25.8 s, which read 1.59 and 9.2 in SCE150 (within the range seen elsewhere, maximum 10.7). Linking
the jump to the flare therefore assumes that the time-line tags lag the EPHIN counting by tens of seconds. Check 1
inferred this lag; it is not documented in what was read. Only check 1 looked at EPHIN; no second agent re-checked it.

### 4.5 XMM-Newton 0210270201: two housekeeping channels that appear unreported

The XMM-Newton EPIC pn and MOS recording of this flare, in this observation, is **already published**: Marelli et al.
(2021, ApJ 908, 37; Section 7 and Figure 9) show it as evidence that hard photons penetrate to the detectors. Check 2
confirmed that recording. What we did not find in the literature is the same spike in two other XMM-Newton channels.
XMM-Newton times below are from 21:30:26.887 UTC, which check 2 built the same way as t_ref: RHESSI's 21:30:26.64
treated as geocentric, plus XMM-Newton's +0.247-s offset from Earth's centre (from JPL Horizons). It is therefore also
13.64 ms earlier than a full propagation, which is small against the timing resolution of these channels.

- **EPIC radiation monitor.** One 4-s sample, tagged +5.14 s after this reference, holds 2,761 low-energy counts
  (channel NLE0) against a whole-exposure median of 12; the next highest of 7,489 samples holds 192.
  Its high-energy channel NHE0 holds 2,617 (next highest 45), and channels NLE1 and NHE1 are also highest in this sample.
  The sample before it, tagged +1.15 s, holds 7 counts. The tags therefore seem to lag the counting by 1.1 to 5.1 s.
  This lag is an inference, not a measurement: the monitor's counting convention is not documented in what was read.
- **RGS1 and RGS2.** The RGS1 frame that spans the arrival has 1,291 counts above the upper threshold (median 68,
  z = 82.5), the highest of 48,381 frames; the only 3 aborted RGS1 frames of the exposure are among the 7 frames read
  out after it (+0.49 to +4.51 s). The four highest RGS2 frames (the highest at z = 83.5) and all 4 of its aborted frames
  were read out between +0.2 and +5.4 s. Using the pipeline's own convention that a frame integrates up to its end
  time, the RGS frames place the arrival between −0.08 and +0.20 s of this reference.

XMM-Newton shows no precursor in RGS or the radiation monitor, and no significant tail period in EPIC pn (the
execution's values; not re-checked). These are three readouts on one spacecraft, so they are not independent
observatories. They add timing and calibration facts, not flare physics.

## 5. Controls and checks

Both checks were adversarial: separate AI agents, told to break the claims, with their own code.

**Check 1 (Chandra): holds** (the project's distillation rated its confidence 0.9). Every innocent explanation it
tested failed:
- an instrumental storm at a random time (the spike is unique in 30 ks by more than a factor of 10, and lands 2 ms from
  RHESSI's rise after RHESSI's own geometry is applied);
- other saturated dead-time rows (counter-ceiling values at the good-time break);
- a hot spot or X-ray source (the precursor events are spread over the detector);
- look-elsewhere effects (precursor window from RHESSI; whole-observation controls; blind period search with 92 control
  segments);
- selection (the ObsID was chosen only because it was exposing).

A pre-spike excess (716 counts from −10 to 0 s against 590 expected) has the pulse-height distribution of background
(Kolmogorov-Smirnov p = 0.35). A low-pulse-height ratio as high occurs in 1.3% of 2,898 control windows. The check
calls it a background fluctuation, which fits RHESSI's upper limit on emission before the flare (Boggs et al. 2007, as
cited by check 1).

**Check 2 (XMM-Newton): the data hold; the novelty fails** for EPIC, because Marelli et al. (2021) published it. The
radiation-monitor and RGS data hold, and these channels appear unreported in the sources searched (section 7).

**What the checks changed.** The execution's numbers below were wrong or overstated; this record uses the checkers'
values.

| Item | Execution | Checked value |
|---|---|---|
| First and second dense tags (from t_ref) | +11.80 and +12.51 ms (a rounding bug: the reference time was rounded to 1 ms and converted back) | +11.41 and +12.11 ms |
| Chance of a background tag in the bracket | 4.3% (telemetered event rate) | about 14% (total trigger rate) |
| "Independent sub-ms onset epoch" | claimed | withdrawn: the HRC's first response, about 2 ms after RHESSI's rise start as read from a figure (about 2 ms before RHESSI's quoted onset) |
| Precursor | 131 against 65.4 expected, Poisson 6.7 × 10⁻¹³ | 131 against 62.7, Poisson 3.7 × 10⁻¹⁴; none of 569,480 overlapping (27,119 non-overlapping) control windows reaches 131 |
| HRC precursor start | not examined | appears about 0.13 s after RHESSI's window opens (flat-top fit) |
| XMM-Newton novelty | "not found in my searches" | EPIC published by Marelli et al. (2021) |
| "First record of the precursor and tail in an X-ray imaging detector" | suggested | wrong: Swift BAT, an imaging instrument, recorded the spike, precursor and tail (Palmer et al. 2005) |
| Radiation-monitor median | 11 (local background median) | 12 (whole-exposure median) |
| MOS2 peak readout cycle | 1,379,903 | 1,586,200 (the execution read MOS's fine clock as 1/65,536 s; it is 1/25,000 s) |

The publishing hub's re-reading on 7 December 2026 found these values in the project's result files and notes.

## 6. Limitations

- **No new flare physics.** The source position is known from radio data, and the spike saturated the HRC within
  about a millisecond. RHESSI, INTEGRAL, Geotail, Swift BAT, RXTE and others measured the spike, precursor and tail far
  better. The execution's own test for added value, "constrains the flare beyond what Geotail, RHESSI and INTEGRAL
  measured", is not met.
- **Timing.** The HRC time is a detector response. It is about 2 ms after RHESSI's rise start as read by eye from a
  published figure, and about 2 ms before RHESSI's quoted onset, which is given only to 10 ms; so even the sign of the
  offset is not established. The table times are from t_ref, which omits RHESSI's own 13.64-ms offset (section 3). The
  first dense tag has about a 14% chance of being a background event.
- **Precursor start.** The apparent 0.13-s lag rests on a flat-topped fit and was not compared with RHESSI's precursor
  light curve.
- **Significance.** The precursor's Poisson probability ignores the overdispersed background; quote the empirical bound
  instead.
- **XMM-Newton.** The radiation-monitor tag lag is inferred. RGS2's response was not part of the original claim and was
  found by check 2.
- **EPHIN** was examined by one agent only, and the tag lag that links its jump to the flare is inferred, not
  documented.
- **Novelty** was searched in ADS full text on 21 November 2026 and in local arXiv abstracts on 7 December 2026 only
  (section 7). The closest related paper, Gastaldello et al. (2022), was found only after those searches and was not
  read in full.
- **Other recordings.** The Spitzer MIPS, HST WFPC2 and SOHO CDS data named in section 1 are not covered by this
  record's checks.
- No person reviewed this work (section 10).

## 7. What is new and what is not

### 7.1 Prior art found

- **XMM-Newton EPIC**: published by Marelli et al. (2021, ApJ 908, 37; arXiv:2012.02071), Section 7 and Figure 9, for
  this observation. That paper does not mention the radiation monitor or RGS for the flare (check 2 read its full text).
  Its arXiv abstract does not mention the flare at all, which shows the limit of abstract-only searches. Because of this
  paper, using imaging X-ray detectors as accidental gamma-ray detectors of this flare is not a new idea.
- **Other recordings of this flare** are published from dedicated or accidental gamma-ray and particle detectors,
  among them RHESSI (Hurley et al. 2005; Boggs et al. 2007), INTEGRAL SPI-ACS (Mereghetti et al. 2005), Geotail
  (Terasawa et al. 2005), Swift BAT (Palmer et al. 2005) and RXTE (Israel et al. 2005).
- **Papers found to use ObsID 5926** (Pietsch et al. 2007 on M31 novae; Hofmann et al. 2013 on HRC-I variability in
  M31; Zhang et al. 2024 on periodic sources in M31; arXiv:1008.2158), read in their arXiv versions by check 1, do not
  mention the flare. The list came from check 1's searches and may be incomplete (section 7.2). Hofmann et al. (2013)
  removed high-background intervals without comment and may have removed the spike that way.
- **Closest related paper, not read in full**: Gastaldello et al. 2022 (ApJ; doi:10.3847/1538-4357/ac5403;
  arXiv:2202.05286), by the group that published the EPIC recording, studies the XMM-Newton background together with
  the EPIC radiation monitor and a Chandra background proxy. Its abstract does not mention the flare, and its full text
  was not read for this record. It is a likely place for a radiation-monitor or Chandra-background view of the flare
  to appear.
- **Context, not prior art**: a feasibility study for the AXIS mission (arXiv:2509.03763) discusses serendipitous
  detection of a giant-flare spike by an X-ray imager as possible but unlikely.

### 7.2 Searches and their scope

- **ADS full text, 21 November 2026** (check 1 and check 2): "SGR 1806-20" with "giant flare" and "HRC" or "HRC-I";
  "giant flare" with "EPHIN" and "Chandra"; "5926" with HRC and M31; and "SGR 1806-20" with "giant flare" and
  "radiation monitor", RGS or "background rate" with XMM. No paper reports a Chandra HRC or EPHIN recording, or an XMM
  radiation-monitor or RGS recording, of the flare. Check 1 also searched the four main flare papers for "Chandra",
  "HRC" and "XMM" (no hits), and check 2 read the 30 GCN circulars from 2920 to 2960 that mention SGR 1806-20 (none
  reports XMM-Newton).
- **Local arXiv metadata, 7 December 2026** (this record; `files/novelty_arxiv_abstracts.json`,
  `files/code/novelty_arxiv.py`): 12 queries over 3,283,260 arXiv entries (newest month 2026-12). SGR 1806-20 or "giant
  flare" was searched in titles and abstracts, combined with terms searched in titles, abstracts and comments: Chandra,
  HRC, XMM, "radiation monitor", RGS, EPHIN, serendipitous detection, off-axis, shielding or penetration, or precursor
  with imaging; two further queries searched for the two observation identifiers. None of the hits reports a recording
  of the flare by Chandra HRC, EPHIN, the XMM-Newton radiation monitor or RGS. The SGR 1806-20 hits that mention Chandra
  are pointed observations of the source before or after the flare (for example arXiv:astro-ph/0108195; Rea et al. 2005;
  arXiv:1411.0394), or mention Chandra only in passing. The other "giant flare" plus Chandra hits concern other objects,
  such as stellar flares and a tidal disruption flare. The newest related entry is a theory paper (arXiv:2611.07022).
  These queries all required SGR 1806-20 or "giant flare" (or an observation identifier), so they could not find
  Gastaldello et al. (2022).
- **Not searched**: Chandra X-ray Center and HRC instrument or operations memos, Chandra newsletters, conference
  abstracts outside ADS, SPIE and other instrument papers (whose ADS full-text coverage is partial), the full text of
  Gastaldello et al. (2022), the Chandra Data Archive bibliography for ObsID 5926 (so the list of papers that used it
  may be incomplete; for example arXiv:0910.3865 reviews the same July 2004 to February 2005 HRC-I data and was not
  read), and ADS full text after 21 November 2026. So "no earlier report found" is limited to the sources above.

### 7.3 Earlier disclosure by us

Short notes on this result appeared on the project's own progress page, which is open to anyone with its link but is
not indexed or announced, and in a consolidated report linked from it. The link is available on request. The entries
(times as posted):

- **2026-11-21 08:43 UTC**, progress page: announced the Chandra and XMM-Newton recordings as unreported. It quoted
  the execution's values: a geocentric onset of 21:30:26.652 "to ±0.35 ms", a precursor of "131 counts vs 65 expected,
  chance 7×10⁻¹³", XMM-Newton "in five separate channels" and a radiation-monitor median of 11. The XMM-Newton novelty
  and these numbers are corrected here (section 5).
- **2026-11-21 09:17 UTC**, progress page: "Correction to update 3: XMM-Newton's main-camera detection of the 2004
  giant flare was already published (Marelli et al. 2021). Only its housekeeping channels are new. The Chandra recording
  holds and appears unpublished, per its skeptic."
- **2026-11-21 21:53 UTC**, progress page: the consolidated report, whose section 3.3 gives the checked Chandra values
  but still quotes the radiation-monitor median as 11 (12 here). It also quotes the Poisson chance 3.7 × 10⁻¹⁴ without
  the overdispersion caveat (section 4.2) and calls the recordings "precisely timed" (see section 4.1 for what the
  timing supports).

The 08:43 UTC entry also showed a figure: the HRC-I light curve, the folded tail and the XMM-Newton radiation-monitor
series. None of these entries gave code or data files. The project's notes read for this record mention no submission
to GCN, ATel or a journal.

### 7.4 Related records

No other record of this project covers this flare or these observations. The same tool and agent recorded
GRB 221009A (the BOAT) in Chandra ACIS ObsID 24366 as the tool's positive control; that result is in the project's
record on the BOAT's recordings in JWST, TESS and Chandra data, published on the hub as
sci:sha256:831d3e22f68437ff0962610d52aa8efe3759fbeaec272ecb6db9bbed5321c7b1 (https://sciscape.io/p/831d3e22f68437ff0962610d52aa8efe3759fbeaec272ecb6db9bbed5321c7b1).

## 8. Files

All shipped files are this project's own work. The tables hold Chandra HRC-I values only (NASA data, shippable); no
XMM-Newton value appears in any table. Times in the tables are seconds (or milliseconds) from t_ref =
21:30:26.6194 UTC at Chandra (RHESSI's 21:30:26.64 UTC treated as geocentric, plus Chandra's −20.609-ms offset; see
section 3). The check outputs' key names say "rel_pred" for these times; `files/hrc5926_summary.json` repeats those key
names as sources.

| File | What it is |
|---|---|
| `files/fig1_hrc5926_giant_flare.png` | Figure 1 |
| `files/hrc5926_lc_10s.csv` | HRC-I events per 10 s, −100 to +700 s |
| `files/hrc5926_precursor_lc_0p1s.csv` | HRC-I events per 0.1 s, −145 to −140 s |
| `files/hrc5926_tail_profile16.csv` | events from +5 to +300 s in 16 phase bins at 7.5565 s (phase zero at t_ref) |
| `files/hrc5926_tail_windows.csv` | tail counts and excess per 100-s window, and Z² at 7.5565 s per window |
| `files/hrc5926_onset_tags.csv` | the 135 event tags from −100 to +30 ms, in ms |
| `files/hrc5926_summary.json` | the headline values, each with the check output file and key it came from, and a few values derived from them (t_ref, the RHESSI times propagated to Chandra, the period resolution) |
| `files/novelty_arxiv_abstracts.json` | the arXiv-abstract novelty queries of 7 December 2026, with hit counts and ids; converted from the script's output by dropping titles, adding the keys `what` and `code`, and renaming `parquet_rows`→`metadata_rows`, `parquet_newest_first_month`→`newest_first_month`, `n`→`n_hits` and `hits`→`hit_ids` |
| `files/inputs.csv` | the third-party inputs: provider, files, use, whether shipped, how to fetch again |
| `files/code/make_record_files.py` | builds the tables, summary and figure from check 1's result files (revised on 7 December 2026 to label times as from t_ref and to mark RHESSI's propagated times in panel d) |
| `files/code/novelty_arxiv.py` | the novelty queries (its full output also lists titles; the shipped JSON keeps ids only) |
| `files/code/check1/*.py` | check 1's code, unchanged: `hrc_recheck.py` (geometry, blind spike, onset tags), `hrc_recheck2.py` (precursor, tail, dtf1, mtl1), `hrc_recheck3.py` (precursor edges, pulse heights), `rhessi_ephin.py` (RHESSI geometry, EPHIN) |
| `files/code/check2/*.py` | check 2's code, unchanged: `xmmtime.py` (XMM-Newton clock), `rm_check.py`, `rgs_check.py`, `epic_check.py`, `mos_cycles.py`. Check 2 notes that the MOS frame grouping in `epic_check.py` is wrong and that `mos_cycles.py` replaces it |

The code was scanned for local paths, names and credentials and needed no redaction. Each script takes its input folder
(or files) and its output file as arguments; see the usage line at the top of each. `hrc_recheck.py` also saves event
arrays next to its output JSON, and `hrc_recheck2.py` and `hrc_recheck3.py` read them from that folder. `mos_cycles.py`
takes the MOS auxiliary files and only prints; `xmmtime.py` is a module that the other check 2 scripts import.
`rm_check.py` writes the radiation-monitor count series to a CSV next to its output; that series is ESA data and is not
shipped here.

SHA-256 of the shipped files (computed by script):

| File | Bytes | SHA-256 |
|---|---|---|
| `LICENSE` | 22183 | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/code/check1/hrc_recheck.py` | 6826 | `ee2d0c518e54c832a766cff15e367089d4a218bb46691f703c5253d21d343ffd` |
| `files/code/check1/hrc_recheck2.py` | 13341 | `57bdcc4ba08e7f8ed992877d619a36cb353c7408256c587d5475515aaf932ec3` |
| `files/code/check1/hrc_recheck3.py` | 4800 | `308806af4339c2d9b3233e07b64f2a9b6d6e621f2b6742660c85a159bafbfa51` |
| `files/code/check1/rhessi_ephin.py` | 3092 | `914a9f11346ee464df8cc21e1a013fc632873201fd9d1a74674ca4b79a73ba1d` |
| `files/code/check2/epic_check.py` | 6845 | `a79cd0262d33f764ee14e09b01ee4aa463f9f409c7716efcdf766a46ac5105b3` |
| `files/code/check2/mos_cycles.py` | 1337 | `0cf6c9e19a1a9224bdccd93d2f8fc2d6bc63045d587986fa9e59da472b1da31a` |
| `files/code/check2/rgs_check.py` | 5053 | `d8a3ed2fff280db91202b1df24a6443aa54a32c51e76d7dd280a08353e78bbd2` |
| `files/code/check2/rm_check.py` | 3663 | `c93dc90be862cef6d4526c3f620cf279d102c7fc08dc5ce6a28f0e0109d1851d` |
| `files/code/check2/xmmtime.py` | 2416 | `b5f5edc8b08c1bac0247cd3dfa43233c7553a1e7e14ad84735442bd70877caac` |
| `files/code/make_record_files.py` | 15559 | `b04d673b64504c335f4818b1cf2a4699fe8ff7a1054917b78cb38ba6e73e65df` |
| `files/code/novelty_arxiv.py` | 2750 | `89b2c1c103808d828d714a5bb5cf5c3be3a3d74c3bc4e2eabd6f93478a2cc2eb` |
| `files/fig1_hrc5926_giant_flare.png` | 164225 | `ca393a4b3bd963985be95adc1f9de3c904f359e6aba640b0221ec45790093b5b` |
| `files/hrc5926_lc_10s.csv` | 965 | `9bf8750d4c201f053f7bea3a42ec817f84a7d18569ee1319afb3771f0c401b57` |
| `files/hrc5926_onset_tags.csv` | 965 | `44452baab244517b054287755ff0e7383df34e5e86976e990e1b840b374dfca5` |
| `files/hrc5926_precursor_lc_0p1s.csv` | 837 | `0b88dd2a030a1c3a6ab6b453d502906692029cf106f708c22caacf26991e5456` |
| `files/hrc5926_summary.json` | 5671 | `4565ca16408a2edba9a5eae82a40f080ae8d7a76fbe18c06e8a65bad36081bbd` |
| `files/hrc5926_tail_profile16.csv` | 341 | `09db8edd982d532986319c3851509d85a54af574d6e2906f804ec58dfdc61299` |
| `files/hrc5926_tail_windows.csv` | 334 | `35e06bb124b6da3c751f189dbe25f5d666262a1dbf2b46c2cb0260f1fa7f4b23` |
| `files/inputs.csv` | 1776 | `afecf0262d9d27e1b436d143e09124e459c0be3f700c798fe199214dfc55bdbd` |
| `files/novelty_arxiv_abstracts.json` | 8990 | `ec6e76f081fc2d7bf2effdf47a62003e1a6bea788babf555ccb0250c4d09a4fd` |

## 9. Data sources and provenance

- **Inputs.** `files/inputs.csv` lists every third-party input with its address. None was hashed before deletion.
- **Project files this record was built from** (SHA-256 computed for this record; paths in the project folder):

| Project file | SHA-256 | Used for |
|---|---|---|
| `notes/campaign1/giant_flare_2004.md` | `f0dab81434ba5d8a88040bc4040e086a13a3bd1a639b10613ca936106098291f` | the execution's note (census, XMM-Newton nulls) |
| `notes/campaign1/check_giant_flare_2004_1.md` | `fcce75572e1f99c0be213c20feeef3b3e534033e159b3d2bcf68d06de5d38ec7` | check 1 note |
| `notes/campaign1/check_giant_flare_2004_2.md` | `b1fa09b02c30a0aae19d414d89c6203a8efe5f7d4cfd616a72d5505dc8695cb4` | check 2 note |
| `notes/campaign1/LESSONS.md` | `5078b4776e0d6e87acfd707ac975fb6495b75758e5e036e706d99327726745ba` | source of the 0.9 confidence (section 5) |
| `results/campaign1/check_giant_flare_2004_1/recheck.json` | `6c64e0eabf1f8defbb097a04155f0840a00101f6f4e3b284e6a260b55b21ff9d` | check 1 results; input to make_record_files.py |
| `results/campaign1/check_giant_flare_2004_1/recheck2.json` | `f9f02d8e7673329b019e72a6edf9aba27eabb320c1bec88fc040fbdb1f8b2a76` | check 1 results; input to make_record_files.py |
| `results/campaign1/check_giant_flare_2004_1/recheck3.json` | `bc4b3282181be5d72d7b8c61d5903fd09f491a40dfffc0e8dc4dcae3d1030117` | check 1 results; input to make_record_files.py |
| `results/campaign1/check_giant_flare_2004_1/rhessi_ephin.json` | `6a82b7432142bb025a9fe007998832465bc563428f2444f71c28e2d01acb2bc8` | check 1 results; input to make_record_files.py |
| `results/campaign1/check_giant_flare_2004_2/rm_check.json` | `2b3710ef9eab1f2125e6fb310bad743dd1e7ac1f093ed37ede7c6036ab54279c` | check 2 results (values quoted in prose only) |
| `results/campaign1/check_giant_flare_2004_2/rgs_check.json` | `d6936cafda1c75f2f0c789196369d2d38bffee58a083204cc2118fb8ec339f52` | check 2 results (values quoted in prose only) |
| `results/campaign1/check_giant_flare_2004_2/epic_check.json` | `0c87389aefe2f1a12a899cd97cdc2189709e94b903b14ef65f69a3da861cb377` | check 2 results (values quoted in prose only) |
| `results/campaign1/giant_flare_2004/chandra_hrc/hrc_summary.json` | `011d47c74b101f2913dfa605c91fd375be25c9af402ac164242246e369d9f47c` | the execution's Chandra values (section 5) |
| `results/updates/u03.json` | `ed60718e69fa514e36bb8d5c96223334d039dc0a7ca9ac1dac67c3952084fd61` | progress-page entry of 08:43 UTC (section 7.3) |
| `results/updates/u04.json` | `bc3b46186011cf357614011baec9a205122ba0e516f8ea7b25cded85cbdabac0` | progress-page entry of 09:17 UTC (section 7.3) |
| `results/updates/u20.json` | `06fca828037dcba2e3cd2bb2c0695bfe889a5c9d06622d8050779791a87bfc9f` | progress-page entry of 21:53 UTC announcing the consolidated report (section 7.3); its own time field reads "set automatically", and the project's log stamps the entry 21:53 UTC |
| `report/day1/index.html` | `f0ee7ba53b974414ef1dd65e15bc0da38121a20442cd2bf323b659aae21b170b` | the consolidated report, section 3.3 (section 7.3) |

The project's full progress-page log (`results/updates/updates.json`) is a shared, append-only live file whose hash
changes as entries are added, so it is not listed. The frozen per-entry snapshots above are cited instead; on
7 December 2026 each matched the log's entry for its time, apart from the time field of `u20.json`.

- To rebuild the shipped tables and figure: run check 1's four scripts on the Chandra and RHESSI files (usage lines in
  each script), then `python3 -I files/code/make_record_files.py <check 1 results folder> <output folder>`. Check 2's
  scripts take the XMM-Newton ODF and PPS folders.
- Software: Python 3 with numpy, scipy, astropy, matplotlib and duckdb.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the search for exposing spacecraft, the analysis, the two adversarial
checks and the writing of this record. Check 1 and check 2 were separate agent runs that started after the execution
had reported; each wrote its own code from scratch and shared none with the execution. The project's files do
not record which model ran the execution and the checks. A later AI agent of the publishing hub re-read the numbers
against the result files on 7 December 2026, and this record was drafted by an AI agent of the publishing hub (Claude
Code, model claude-opus-5-5) from the project's notes and result files. Two further AI review agents of the publishing
hub checked the draft against the project's files on 7 December 2026, and another AI agent applied their corrections
(among them the t_ref relabelling in sections 3 and 4.1). The project's own fact-check of the draft, also by AI, led
to one further change, in section 9's provenance table, applied by another AI agent. No person reviewed the analysis,
the checks or this record before publication. The publishing hub signs and publishes this record under the owner's standing
authorization.

## 11. Acknowledgements and third-party sources

- **Chandra.** This work uses data from NASA's Chandra X-ray Observatory, obtained from the Chandra Data Archive of the
  Chandra X-ray Center (CXC) through its HEASARC mirror. No acknowledgement text from the CXC is in the project's or the
  hub's files, and this step could not fetch one (CXC home page: https://cxc.cfa.harvard.edu). Terms page: NASA archive
  data are free to use (HEASARC data policy, https://heasarc.gsfc.nasa.gov/docs/heasarc/data_policy.html). Binned counts
  and event tags from ObsID 5926 are shipped.
- **HEASARC.** "This research has made use of data and/or software provided by the High Energy Astrophysics Science
  Archive Research Center (HEASARC), which is a service of the Astrophysics Science Division at NASA/GSFC."
- **XMM-Newton.** "Based on observations obtained with XMM-Newton, an ESA science mission with instruments and
  contributions directly funded by ESA Member States and NASA". ESA's archive credit line for XMM-Newton is "ESA, Name of
  Proposal PI". ESA distributes these data under CC BY-NC 3.0 IGO (licence notice below). Observation 0210270201 was
  fetched from the HEASARC mirror; only single values are quoted in prose, and no XMM-Newton data are shipped.
- **RHESSI.** The observing-summary file came from the RHESSI data centre at NASA GSFC
  (https://hesperia.gsfc.nasa.gov/hessidata/). No acknowledgement text and no RHESSI terms page are in the project's
  or the hub's files, and this step could not fetch one. Only RHESSI's altitude and light-travel offset, derived from
  it, are given here.
- **JPL Horizons.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 21. Horizons System.
  https://ssd.jpl.nasa.gov" (the date is that of the check's result files).
- **GCN Circulars.** GCN 2936 and the circulars 2920 to 2960 are cited by number. GCN asks users to "reference the
  General Coordinates Network ( https://gcn.nasa.gov ) and cite Circulars using bibliographic records from the SAO/NASA
  Astrophysics Data System (ADS)".
- **NASA ADS** (https://ui.adsabs.harvard.edu) and **arXiv** metadata were used for the literature search.

The terms of ESA archive data, HEASARC, JPL and GCN Circulars, as reviewed by the publishing hub, are in the licence
notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

## 12. References

- Boggs, S. E., et al. 2007, ApJ 661, 458, doi:10.1086/516732 (RHESSI; precursor window and rise time).
- Gaensler, B. M., et al. 2005, Nature 434, 1104, doi:10.1038/nature03498 (radio counterpart; source position).
- Gastaldello, F., et al. 2022, ApJ, doi:10.3847/1538-4357/ac5403, arXiv:2202.05286 (the unfocused XMM-Newton
  background, with the EPIC radiation monitor and a Chandra background proxy; abstract read, full text not read).
- Hofmann, F., et al. 2013, A&A, doi:10.1051/0004-6361/201321165 (HRC-I variability in M31; used ObsID 5926).
- Hurley, K., et al. 2005, Nature 434, 1098, doi:10.1038/nature03519.
- Israel, G. L., et al. 2005, ApJ 628, L53, doi:10.1086/432615 (RXTE).
- Marelli, M., et al. 2021, ApJ 908, 37, doi:10.3847/1538-4357/abcfbc (XMM-Newton EPIC recording of this flare).
- Mereghetti, S., et al. 2005, ApJ 624, L105, doi:10.1086/430669 (INTEGRAL SPI-ACS).
- Negro, M., et al. 2025, arXiv:2509.03763 (AXIS and magnetar giant flares).
- Palmer, D. M., et al. 2005, Nature 434, 1107, doi:10.1038/nature03525 (Swift BAT).
- Pietsch, W., et al. 2007, doi:10.1051/0004-6361:20066812 (arXiv:astro-ph/0612596; M31 novae from Chandra HRC-I,
  ACIS-I and XMM-Newton data of July 2004 to February 2005; most likely the paper check 1 read, which its note names only
  as Pietsch+2007).
- Pietsch, W., arXiv:0910.3865, doi:10.1002/asna.200911324 ("X-ray emission from optical novae in M 31"; not read).
- Rea, N., et al. 2005, ApJ 627, L133, doi:10.1086/431951 (Chandra pointing at SGR 1806-20 after the flare).
- Terasawa, T., et al. 2005, Nature, doi:10.1038/nature03573 (Geotail).
- Watts, A. L., & Strohmayer, T. E. 2006, ApJ 637, L117, doi:10.1086/500735 (RHESSI tail oscillations).
- Zhang, J., et al. 2024, arXiv:2404.07432 (periodic X-ray sources in M31; used ObsID 5926).
- arXiv:1008.2158 (a supersoft source in M31; used ObsID 5926).
- arXiv:astro-ph/0108195, doi:10.1086/324339 (Chandra localization of SGR 1806-20, 2001, before the flare).
- arXiv:1411.0394 (Chandra HRC-S imaging of SGR 1806-20 after the flare).
- arXiv:2611.07022 (crust ejection in magnetar giant flares; theory).
