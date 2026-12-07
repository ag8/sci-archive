# TESS upper limits on bright fast optical flashes: R < 3.6e-3 /deg²/day (90%) above 3,510 Jy ms for flashes much shorter than 2 s (20-s data); R < 3.1-3.6 /deg²/day (95%) in 40-s windows at T <= 14

> **Status.** This record reports upper limits (a null result) of the tess project. It is not a detection.
>
> **Main result.** (1) Flashes much shorter than 2 s. A blind search of all 127,750 TESS 20-s target pixel files of
> sectors 56-108 followed up 25,201 bright single-cadence events in raw pixels. 11,182 could be decided, and 95% of
> those were single-read particle hits. Four passed every point-source cut. None of them needs an astrophysical
> origin, but two are only probable glints of unidentified Earth-orbiting objects, so the limit counts them as
> possible signal (N = 2). The 90% upper limit above 2e5 e- (3,510 Jy ms; T about 7.9 if spread over 2 s) is
> **R < 3.6e-3 per deg² per day** on sectors 68-108, with two caveats that belong with this number.
> (a) *Not an independent sector set.* Sectors 68-108 leave out the cut-tuning sectors 56-67 but include sector 108,
> the pilot and development sector on which the raw-pixel follow-up was designed. On the independent set, **sectors
> 68-107, the limit is R < 3.7e-3**. (b) *N = 2 rests on a post-hoc removal.* A third event, S86, passed every
> automated cut and was removed afterwards, at vetting, as a bleed-column particle hit. The project's automated
> bleed-column test flags S86 only after its column limit was widened, post hoc, from 3 to 4 px to fit this one event
> (S86 lies 3.3 columns from its saturated target). Counting S86 (N = 3), the variant that does not depend on that
> decision, gives **R < 4.5e-3** on sectors 68-108 and 4.7e-3 on sectors 68-107. The limit is 3.0e-3 with all
> sectors, and 1.3e-3 to 1.6e-3 if neither glint is counted.
> (2) Flashes that fill 40-s windows of 2-min stamps. Away from stars, at window-averaged T <= 14, the 95% upper
> limit is **R < 3.1-3.6 per deg² per day**. This is the value after the project's internal check; the first value,
> 2.1, used injections wider than the real point-spread function.
>
> **Main caveats.** The limits apply only to very bright flashes. The 20-s cuts were tuned on sectors 56-67, and the
> single-read and quiet-neighbour efficiencies are assumed to be 1. The 20-s survey pipeline (selection,
> decidability, cuts and efficiency) has not been re-run by an independent check agent; only its four surviving
> events, its limit arithmetic and the satellite match were checked. The headline sectors include the pilot sector
> 108 (independent sectors 68-107: 3.7e-3), and N = 2 rests on the post-hoc removal of S86 (N = 3: 4.5e-3); both are
> stated with the headline above. The 40-s limit
> uses only 87 CCD-days with width fits, not the whole 2.16 TB that was searched. The project made no formal
> comparison with ground-based flash limits, so no "first" or "tightest" claim is made.
>
> **What was pre-registered.** Nothing in the 20-s limit. The 40-s search had a decisive test defined in the
> project's idea catalogue before the run (a PSF-shaped, non-stellar-colour 40-s population above the nulls, on 10
> CCD-sectors). It was not run as defined: the colour criterion was not applied (the colour method did not
> validate), 20 CCD-sectors were searched, and the morphology evidence the search used was refuted by the internal
> check. The negative conclusion now rests on the check's 20-s counterpart test, which was not pre-registered. The
> rate limits were not pre-registered. The kill criteria of the trimmed-product model (section 3.3) are stated in its
> task note as restated before any number was computed; no separate timestamp or hash records this.
>
> **Ownership of the 20-s null.** This record owns the 20-s population limit and its four point-source events. The
> trigger-time coincidence check of the same survey is reported, with its table, in the GRB trigger-frame record
> (`tess-grb-trigger-frame-census`), which this record cites. It is summarised in section 4.1 for context only and is
> not a separate result of this record (section 8).

## 1. Question

Does the sky make bright optical flashes that last from milliseconds to tens of seconds often enough for TESS to catch
them? TESS watches a wide field without a break for weeks at a time. Its detectors are read every 2 s, and the reads
are summed on board. For the 2-min stamps and the full-frame images (FFIs), the onboard cosmic-ray mitigation (CRM)
drops the highest and lowest of every 10 reads of each pixel. A flash confined to one 2-s read is therefore deleted
from those products. Only the 20-s target pixel files are not trimmed. This record asks two questions: what rate limit
do the 20-s data set on flashes much shorter than 2 s, and what limit do 40-s windows of the trimmed 2-min stamps set
on longer flashes?

## 2. Data

- **20-s target pixel files** (SPOC), all 127,750 of sectors 56-108, read from the public AWS copy of MAST by byte
  ranges: 255,500 range requests, 66.1 GB. The search used the raw pixel values and SPOC's `TARGET COSMIC RAY`
  extension, which lists the single-cadence outliers SPOC removed.
- **2-min target pixel files and FFIs** of 20 CCD-sectors (sectors 56-105), for the 40-s windows: 268 CCD-days,
  16,626 stamps, 56.8 million good 40-s windows, 2.16 TB streamed. The 20 CCD-sectors were chosen for diversity and
  to include known-event controls (for example the GRB 221221A field and the EP260502a superflare), not at random.
  The run was stopped before all one-day chunks were done, and the 87 CCD-days with width fits are those processed
  after the width fits were added, not a designed subsample.
- **2-s camera quaternions** (TESS engineering data at MAST), for the trimmed-product model (section 3.3).
- For vetting only (nothing shipped): public two-line element sets of Earth-orbiting objects, JPL Horizons vectors of
  TESS, Gaia DR3 sources near the events, and high-energy and FRB trigger lists (section 10).

## 3. Methods

### 3.1 Sub-2-s flashes in the 20-s data

The search ran on 2026-11-20. For each 20-s file it read the cosmic-ray table and the aperture, formed connected
events per cadence, and fitted every compact sky event. The flagged charge was fitted with the SPOC pixel response
function (flag-level PRF test). Isolated, clean-cadence sky events with fitted charge Qf >= 1e5 e- that passed this
test went to a raw-pixel follow-up. There, each event was compared with the stamp's own target star, injected at the
event position:

- a two-sided ring test (the light in the 5x5 minus 3x3 ring must match a point source);
- a shape test (the PRF must fit better than a round Gaussian; charge deposits prefer the Gaussian);
- a width window and a centring test;
- an "extreme-read" test, R_read = (excess in the sum of the six 20-s cadences minus the trimmed 120-s value) /
  (excess in the 20-s sum). R_read > 0.7 means the light sat in one 2-s read (the record writes R_read to keep it
  apart from the rate R);
- quiet neighbouring frames.

An event is *decidable* when its expected ring signal is at least 12 sigma and the ring lies inside the stamp.

The cut levels were set as quantiles of 14,036 decidable injections of real star images, per charge bin, and chosen
on the development sectors 56-67 so that none of their 2,090 decidable events survived. On those sectors the cuts kept
93.7% of decidable injections. The notes give no freeze time for the cuts, so leaving out the tuning sectors (the
headline uses sectors 68-108) is a mitigation, not a pre-registration. Sector 108 is not fully independent of the
design either: it was the pilot sector, the raw-pixel follow-up was developed on its events, and the per-camera
default PSF broadening (used when a stamp has no usable star) comes from that development run. The independent
variant without it (sectors 68-107, 3.7e-3) is given with the headline and in section 4.1.

The efficiency at charge Q is the product of three injection-measured parts: the flag-level selection (22,000
injections in 5 sectors), the decidable fraction, and the pass fraction of decidable star injections. At Q = 2e5 e-
these are 0.988, 0.497 and 0.897, so 0.44 in total. The single-read and quiet-neighbour steps are assumed to keep every
real flash. The exposure counts interior sky pixels times clean cadences, minus an isolation dead time (median 0.18).
The 90% limit is mu90(N) / (exposure x efficiency), with mu90 = 5.32 for N = 2, 2.30 for N = 0 and 6.68 for N = 3.

The survey also checked 2,771 trigger-sector pairs (1,881 high-energy events and 890 FRB bursts) for coincident 20-s
events. That step is reported in the GRB trigger-frame record (section 8).

### 3.2 40-s windows in the 2-min stamps

The 2-min stamps and the FFIs are sums of the same CRM-trimmed 20-s groups. On the 600-s cycle their exact differences
give 40-, 80- and 120-s windows. The search ran on 2026-11-21 over 20 CCD-sectors. It used a matched filter, then
vetoes for quality, storm times, common mode, edges, shape, jitter dipoles, isolation, quiet surroundings and noise
episodes. The same cuts were run on the sign-flipped images as a null. A width fit placed each survivor in an
"optical locus" defined by injections. Width fits exist only for the last 87 of the 268 CCD-days (the "v2" chunks),
so only those enter the limits. The limits count every positive survivor in the locus at z >= 8, with no background
subtracted, and use a Poisson 95% upper count.

### 3.3 Why the trimmed products cannot carry sub-2-s flashes

A separate task built a per-read forward model of CRM: the six 20-s sums of a pixel, plus the 2-s camera quaternions
(pointing jitter), predict the trimmed 120-s value. Its kill criteria (core residuals above about 3 times the noise
for T < 9, or one-read flashes not recoverable at useful fluence) are stated in the task note as restated before any
number was computed; no separate timestamp or hash records this. The model also gives the imprint that a one-read
flash leaves in a trimmed product.

### 3.4 What was fixed in advance, and what was not

- 20-s survey: no pre-registration. The cuts were tuned on sectors 56-67; the headline limit uses only sectors
  68-108, which still include the pilot sector 108 (section 3.1); the independent set is sectors 68-107. The removal
  of S86 at vetting, and the widening of the automated bleed-column test from 3 to 4 px that reproduces it, came
  after the cuts (section 4.1).
- 40-s survey: the decisive test was defined in the project's idea catalogue before the run: "decisive if a
  PSF-shaped, non-stellar-colour 40-s population survives above the null", on 10 CCD-sectors (about 8,000 stamps)
  with a colour step. The catalogue file was last modified at 09:24 UTC on 2026-11-21 and the run started at 09:36
  UTC. It was not run as defined: the colour step was not applied (the colour method did not validate), 20
  CCD-sectors (16,626 stamps) were searched, and only 87 CCD-days could enter the morphology test. The morphology
  evidence the search used was then refuted by the internal check (section 5), and the negative conclusion now rests
  on the check's 20-s counterpart test, which was not pre-registered. The rate limits are a side product and were
  not pre-registered.
- Trimmed-product model: kill criteria as stated in its task note (section 3.3); outcomes in section 4.3.

## 4. Results

### 4.1 Sub-2-s regime: the funnel, the four events and the limit

From 4.998e9 flagged pixel-cadences the search built 8.86e8 events, 1.35e8 compact sky events and 779,212 isolated
clean-cadence events with Qf >= 1e5 e-. The flag-level PRF test passed 25,249 (3.2%); 25,201 were followed up in raw
pixels (the rest failed in processing). Of these, 11,182 were decidable, 4,604 passed the two-sided ring test, and
**4 passed every point-source cut**. Three of the four (S86, S102, S103) also passed the single-read test with quiet
neighbours; S101 did not. 95% of the decidable events had R_read > 0.7, so the bright population is almost entirely
single-read charge. The negative controls passed none (0 of 368 decidable events with a bad flag-level fit; 0 of 312
mid-charge events at 5e4-1e5 e-). `files/fast20_followup_by_charge.csv` gives the funnel by charge (column notes in
section 9).

The four events (`files/fast20_events.csv`):

| event | charge (e-) | fluence (Jy ms) | R_read | what it is | in the limit? |
|---|---|---|---|---|---|
| S103, cam 3 CCD 4 | 8.1e5 | 14,208 | 1.02 | single-read, point-source-shaped, no counterpart in the FFI (S/N 0.7); the sight line crosses the sunlit geostationary belt about 122,000 km from TESS; no catalogued object within 3 px (the loaded catalogue held about 73% of near-geostationary objects). Probable glint, unidentified. | yes |
| S102, cam 3 CCD 4 | 2.26e5 | 3,971 | 0.88 | one of at least 13 periodic glints (about every 130-140 s) that a moving object left along one line in the FFIs; the flash lies on that line to 0.6 px. About 12% of its light is outside the brightest read. No object in 1,868 element sets fits the track (a re-run with 2,228 found no other candidate). | yes |
| S101, cam 4 CCD 4 | 3.46e5 | 6,074 | 0.65 | not single-read: a flash of a few seconds (FFI S/N 116). Probable glint of the derelict weather satellite GOES 8 (NORAD 23051): 1.83 px at -3 s with elements from 44 days after the flash (1.65 px in the check's recomputation with the same convention), or 0.89 px at -4 s once light time and aberration are included. Chance probability about 0.004-0.02, or 0.006-0.03 after scaling for catalogue completeness. The runner-up, FY-2B AKM, was not excluded by the screening; with the mirror elements the later check put it at 26.5 px. | no |
| S86, cam 1 CCD 2 | 1.36e5 | 2,385 | 0.97 | particle hit 1-3 px from the end of the bleed column of the saturated T = 3.3 target. A skeptic agent showed it passed the shape cut only because the fit failed; with a converged fit it prefers a round Gaussian (dchi -23 to -28, against +3.4 to +13.8 for real stars injected at the same pixels). | no (removed at vetting) |

All four were rejected as astrophysical by 3 of 3 skeptic agents. The three events of S101-S103 fell in stray-light
cadences within about half a day (0.05-0.52 d) of a data-gap edge near perigee. Their sight lines cross the sunlit
geostationary belt at 121,194 to 124,061 km from TESS; a check with JPL Horizons vectors reproduced these ranges. In
the project's sight-line check, reproduced by an independent agent, 3 of the 4 point-source-like survey events cross
the belt, against 4 of the 11,182 decidable survey events. Over all 12,211 decidable followed-up events, including the
trigger and control samples, the check finds the same 4 crossings, and 3 of 5 point-source-like events. That is why
they are read as glints.

S102 and S103 remain unidentified, so the limit counts them (N = 2). The GOES 8 identification does not change the
limit: S101 was never one of the two.

Three events passed every automated cut, including the single-read test: S86, S102 and S103. S86 was removed
afterwards, at vetting, as a bleed-column artefact; a skeptic agent later showed that with a converged fit it fails
the shape cut. The removal is well founded but was made after the cuts, so N = 2 rests on a post-hoc decision. The
project's later automated bleed-column test (part of its event-passport tool) at first required the event to lie
within 3 columns of a saturated star, that is, on or beside its bleed column. S86 lies 3.3 columns and 10 rows from its T = 3.3 target, so the
limit was widened to 4 px to catch it. The tool's notes disclose the change as fitted to this one case (null rate
still 0 of 80 random positions), and the tool's internal check lists it among the criteria loosened after the
outcomes were known. Counting S86 (N = 3) is the variant that does not depend on this decision:
4.5e-3 per deg² per day on sectors 68-108, 4.7e-3 on the independent sectors 68-107 and 3.8e-3 on all sectors.

**The limit** (`files/fast20_limits.csv`, `files/fig1_flash_limits.png` panel a), for flashes much shorter than 2 s:

| variant | exposure (deg² day) | N | 90% limit above 2e5 e- (3,510 Jy ms), per deg² per day |
|---|---|---|---|
| **sectors 68-108, tuning sectors 56-67 left out (headline)** | 3,348 | 2 | **3.6e-3** (about 149 per day over the whole sky) |
| **sectors 68-107, pilot sector 108 also left out (independent set)** | 3,254 | 2 | **3.7e-3** |
| all sectors 56-108 | 3,994 | 2 | 3.0e-3 |
| sectors 68-108, neither glint counted | 3,348 | 0 | 1.6e-3 |
| all sectors, neither glint counted | 3,994 | 0 | 1.3e-3 |
| **sectors 68-108, S86 also counted (no post-hoc removal)** | 3,348 | 3 | **4.5e-3** |
| sectors 68-107, S86 also counted | 3,254 | 3 | 4.7e-3 |
| all sectors, S86 also counted | 3,994 | 3 | 3.8e-3 |

Above 5e5 e- (8,775 Jy ms) the headline-variant limit is 2.6e-3 (efficiency 0.62). Above 1e5 e- (1,755 Jy ms) it is
8.8e-3, because only 18% of flashes that faint are kept. The table file gives every variant, including those without
stray-light cadences. This record recomputed the exposures from the project's per-stamp tables. They match the
project's values to rounding error, and so do the limits (`files/record_numbers.json`). The sector 68-107 and N = 3
variants are this record's own computation from the same tables.

The 3.0e-3 value appeared earlier in the project's public progress reports. It includes the tuning sectors, which have
no survivors by construction. The project's internal referee (an AI agent) pointed this out, and the value without
the tuning sectors is the headline here.

**Trigger coincidences** (reported in full, with its table, in the GRB trigger-frame record; summarised here for
context). Of the 2,771 trigger-sector pairs, 833 had 20-s stamps in the time window and 119 had sky pixels inside the
error region. In those regions there were 4,086 flagged events, against about 4,000 expected (3,999.9) from the
sector rates: no excess. The median per-trigger 90% detection fluence was 31 Jy ms (22-88). But the stamps covered a
median of only 0.09% of each trigger region (at most 1.5%), so this is a check of tiny areas, not a limit on flashes
at the triggers. The 31 Jy ms is a detection fluence at the flag level; point-source decisions need about 1e5 e-
(1,755 Jy ms). The most significant coincidence, at GRB 240315A (chance probability 2.0e-4 per trigger, 0.024 after
119 triggers), is single-read but not point-source-shaped: it is a charge deposit or a near-field glint, not a point
source. The only coincident event that passed the point-source cuts (GRB 260510A) was below the calibrated charge
range and had a chance probability of 0.996. Three CHIME FRB regions were covered over only 0.8-1.5% of their area,
with no event.

### 4.2 Flashes that fill 40-120-s windows

At z >= 8, away from stars, in the 87 CCD-days with width fits, the 40-s windows hold 12 positive and 0 negative
survivors inside the optical locus. The 95% upper count is 19.4, and the effective exposure at T <= 14 is 9.20
deg² day (efficiency 0.84). The first rate limit was 2.1 per deg² per day.

The internal check measured the width of 1,000 real stars in the candidates' own stamps with the same estimator:
median 0.624 px, against 0.85 px (mean) for the injections that defined the locus. Real starlight passes the
point-source cut and the locus less often than those wide injections: 0.538 against 0.796 at z = 8. The limits are
therefore too low by a factor 1.48 (z = 8). Using the pipeline's own in-locus fraction (0.96) against the real-star
value (0.566) gives 1.70. Applying 1.48-1.70 (`files/blind40_limits_corrected.csv`, figure panel b):

| window | survivors in locus, z >= 8 (pos / neg) | effective exposure at T <= 14 (deg² day) | first limit | corrected 95% limit (per deg² per day) |
|---|---|---|---|---|
| 40 s | 12 / 0 | 9.20 | 2.1 | **3.1-3.6** |
| 80 s | 27 / 0 | 18.58 | 2.0 | 3.0-3.4 |
| 120 s | 48 / 1 | 41.97 | 1.45 | 2.2-2.5 |

These limits are on the flux averaged over the window. A flash of 3-19 s needs more fluence to reach them, because
CRM removes part of it: x1.10 at 10 s, x1.47 at 5 s and x2.4 at 3 s (averaged over flash phase). Flashes shorter
than 2 s are not usefully constrained. In the project's CRM model, light survives only when such a flash straddles
two reads (44% of 1-s flashes, 4.4% of 0.1-s flashes), and then only about a quarter of it; otherwise the flash is
deleted at any fluence. The phase-averaged factors for them (x7.1 at 1 s, x69 at 0.1 s) hide this. The limits are at
95% confidence, not 90% as in section 4.1.

### 4.3 What the bright isolated "flashes" in TESS data are

Positive, isolated, single-window events dominate the trimmed products. At z >= 8 after all cuts, off-star in the 87
CCD-days with width fits, the 40-s survey found 359 positive events and 0 negative ones. The sign-flip null cannot
tell whether these are light: a particle deposit that survives CRM is also positive, isolated and confined to one
window.

The internal check used the 20-s data, which hold the same reads without CRM, wherever a candidate's stamp also had
20-s data (2,864 candidates, about 18-19% of the final off-star candidates). Its statistic R20 is the 20-s
counterpart ratio: about 1 for light lasting at least 20 s, 1.6 or more for a one-read deposit.

- Of 1,170 positive candidates at z >= 8 (all window lengths), 1,166 sit in a single 20-s cadence (R20 > 1.4) and
  1,165 are in SPOC's cosmic-ray table. All 65 of the 359 40-s events that have 20-s data are such deposits.
- None of the 1,663 deposits with per-cadence S/N >= 30 matches a real star of the same S/N in both width and chi².
- The weaker positive excess at z 5-6 is not light either. If it were, 16.5 / 24.7 / 44.8 light-like events would be
  expected in the 20-s subset (40 / 80 / 120 s); 5 / 9 / 18 were seen (combined P = 2.3e-11). It is not shown to be
  charge either: it is consistent with charge plus a statistical fluctuation.

So, where 20-s data exist, nearly all bright isolated "flashes" in the 40-120-s stamp windows are particle charge that
leaked through CRM, as the 20-s survey found directly.

The trimmed-product model of section 3.3 passed its closure test: core residuals at 0.98-1.12 times the noise floor
(worst core pixel 1.21) for 13 unsaturated stars with T 6.8-8.1 (selection T <= 9.0), against 2.6-10.4 without the
jitter terms. The check reproduced this with independent code, but narrowed it (section 5). The model also shows
that, away from bright-star cores, a one-read flash leaves at most about 0.23 standard deviations per pixel in a
trimmed product, at any fluence, because CRM caps the imprint at the local read spread. This comes from a Monte Carlo of one target and was not re-checked.
Such flashes are effectively unrecoverable from 2-min and FFI data. On the cores of unsaturated stars with T up to
about 8.1, a one-read flash of at least 0.1 of the star's per-read flux can be recovered as a yes/no signal. But in a
blind search there, 75 of 83 survivors in a 20-s truth set were in SPOC's cosmic-ray tables, 8 had no 20-s counterpart
and none was an optical flash. That search was not separately checked.

Pre-registered outcomes of the model (from its task note): closure PASS; cosmic-ray imprint PASS; one-read flash
recovery FAILS the kill criterion away from bright-star cores. The task's verdict was KILL as a flash channel.

### 4.4 Context: ground-based rates (arithmetic only, not a formal comparison)

- **Deeper, Wider, Faster (DWF; Goode et al. 2025).** The project's Euclid flash work derived the DWF central rate:
  0.477 per deg² per hour at 0.4376 Jy ms (g = 20.55 in 20 s). The 20-s threshold here is 8,021 times higher in
  fluence. For a flat spectrum and a cumulative fluence distribution N(>F) ~ F^-1.5, the DWF rate extrapolates to
  1.6e-5 per deg² per day at 3,510 Jy ms, 226 times below the headline limit. With slope 1.0 it gives 1.4e-3, still
  below. The extrapolation reaches the limit only for slopes flatter than about 0.90. This applies only if DWF-like
  events are much shorter than 2 s. DWF reported sub-minute transients in 20-s images, so their durations are not
  known to be that short, and for longer flashes the 20-s limit does not apply. Even for a flat distribution, only
  the part of such a population much shorter than 2 s would be tested. This is this record's arithmetic, not a test,
  and it was not checked by a separate agent.
- **Tomo-e Gozen glints (arXiv:2509.25947).** An unchecked note in the project's literature mining extrapolates
  Tomo-e's sub-second glint rate with slope 1.5 to about 7e-4 per deg² per day at 3.5e3 Jy ms, below the 20-s limit,
  so the two are consistent. Glints are a foreground, not an astrophysical population.
- The project's Euclid record (draft `tess-euclid-flash-limits`) tests the DWF rate directly at 0.44 Jy ms, about
  four orders of magnitude fainter than the 20-s threshold here. The two records do not overlap.

## 5. Controls and checks

- **Reproduction for this record.** The exposures (3,994.37 and 3,348.39 deg² day), the stamp count and every limit
  variant were recomputed from the project's per-stamp exposure tables and efficiency table. They match the project's
  files to rounding error (`files/record_numbers.json`, block `checks_against_project_files`). The sector 68-107 and
  N = 3 variants (block `fast20_variants`) have no project value to compare with.
- **Negative controls (20-s).** Events with a bad flag-level fit passed 0 of 368 decidable; mid-charge events passed
  0 of 312.
- **Skeptic verdicts (20-s).** Each of the four events was examined by three skeptic agents (instrument, astrophysics,
  novelty); all rejected it as astrophysical. One found that the S86 event passed only because of a failed fit, and
  that the shape threshold near bleed columns may be biased (about 1 in 4 injections of real stars next to the bleed
  column gave a spurious shape value).
- **Satellite identification.** A screening task matched the three glint-like events against 1,868 public element
  sets (later 2,228): GOES 8 for S101, nothing for S102 and S103. A later check reproduced the GOES 8 match with
  independent code (same catalogue, so not an independent identification) and found a convention error of about
  0.8 px. The S102 track fit fails for every candidate object.
- **Internal check of the 40-s survey** (`check_blind40`, a separate AI agent with its own code). Verdict: "the 40-s
  conclusion HOLDS, but it is now supported by a different test than the one blind40 used". It refuted the search's
  morphology evidence: with the real point-spread function, the sharp-edge statistic drops from p = 2e-25 to 1.5e-3,
  and real light piles at the sharp edge at least as strongly. It found the rate limits optimistic by x1.5-1.7
  (applied here), and a sign hole in the jitter-dipole veto that lets false candidates through (33 off-star final
  candidates, 27 positive and 6 negative); the hole does not hide light. It also replaced the morphology argument
  with the 20-s counterpart test of section 4.3.
- **Internal check of the trimmed-product model** (`check_untrim`). Verdict: "HOLDS for typical pointing; FAILS in
  high-jitter windows (narrowed)". Over 30 stars in 9 sectors the core residual is 0.98-1.11 times the floor, with the
  worst pixel up to about 1.5, when the 2-min pointing rms is below about 2 arcsec (roughly 90-97% of cadences). Above
  that it rises to 1.3-1.9 times (worst pixel 2.4).
- **Project referee (an AI agent) on the 20-s limit.** It found that the first limit counted the tuning sectors and
  did not state N = 2. Fixed here as in the project's revision.
- **Not done.** The 20-s survey pipeline (selection, decidability, cuts and efficiency) has not been re-run by an
  independent check agent; only its four surviving events (skeptics), its limit arithmetic (the referee and this
  record) and the satellite match were checked. The 40-s search and the trimmed-product model each had a separate
  check agent with its own code; the 20-s survey did not. The single-read and quiet-neighbour efficiencies were not
  measured.

## 6. Limitations

- **Very bright flashes only.** The 20-s limit starts at 3,510 Jy ms (T about 7.9 over 2 s). At 1e5 e- only 18% of
  flashes are kept, and fainter ones were not followed up.
- **Flashes much shorter than 2 s.** The 20-s limit needs the light in one 2-s read. Longer flashes spread over reads
  and fail the single-read test.
- **Tuned cuts.** The cuts were tuned on sectors 56-67 with no recorded freeze time. Leaving those sectors out of
  the headline reduces, but does not remove, this concern. The headline sectors 68-108 include the pilot sector 108,
  on which the follow-up was developed, so they are not independent; on the independent sectors 68-107 the limit is
  3.7e-3 (3,254 deg² day).
- **A post-cut decision.** S86 passed every automated cut and was removed at vetting. The removal is well founded,
  but it was made after the cuts, and the automated bleed-column test reproduces it only after a post-hoc widening
  of its column limit from 3 to 4 px, fitted to this event. Counting S86 (N = 3) gives 4.5e-3 (4.7e-3 on sectors
  68-107). The same skeptic found that the shape threshold may be biased next to bleed columns.
- **Assumed efficiencies.** The single-read and quiet-neighbour efficiencies are taken as 1. Decidability needs
  Q >~ 1e5 e- and fails near bright stars, near stamp edges and in strong scattered light. The efficiency uses
  injections of the stamps' own target stars, shifted by whole pixels, which may be slightly optimistic.
- **Two unidentified glints.** S102 and S103 are glints by geometry and morphology, not by a catalogue match. The
  loaded element sets held about 73% of near-geostationary objects and about 30% of objects in transfer and highly
  elliptical orbits (GTO/HEO; completeness estimated against GCAT), so "unidentified" is not evidence of an
  uncatalogued object.
- **The 40-s limit is small in exposure.** It uses 87 of the 268 CCD-days searched (9.2 deg² day effective at 40 s),
  off-star and at z >= 8 only. It is a limit on window-averaged flux. The z 5-6 residual is not light but is not shown
  to be charge. One 40-s event with a coincident sub-threshold Fermi GBM excess is not significant after the
  look-elsewhere correction (P about 0.23); an unvalidated direction check put the excess in the opposite hemisphere.
  It has no 20-s data.
- **Trimmed-product model.** It fails when the pointing rms exceeds about 2 arcsec (3-9% of 2-min blocks in the
  sectors tested, 13-15% in sector 94). The off-core figure of 0.23 standard deviations per pixel comes from one
  target.
- **No ground comparison.** The project did not compare these limits with DWF, Tomo-e Gozen, Evryscope, W-FAST or
  others beyond the arithmetic of section 4.4.

**Not in this record.** The GRB 221221A "triple flash" analysis and its sector-59 survey are held by the project until
they are checked. An hour-scale 200-s transient search is a different question and is left out. FRB optical limits
from FFIs are a separate result.

## 7. What is new and what is not

- **Known before.** CRM removes short transients from trimmed TESS products (Tingay & Yang 2019; the TESS Instrument
  Handbook, section 9.2). Jayaraman et al. (2024) corrected GRB prompt flashes for CRM with a model. Huber et al.
  (2022) linked the 20-s versus 2-min precision difference to cosmic-ray rejection. The Handbook already suggested
  modelling the CRM-jitter coupling from quaternions, and CRM was studied before launch (Berta-Thompson, Levine &
  Sullivan 2015) and in simulations (Lund et al. 2017). The trimmed-product model is therefore a tool, not a discovery.
- **Earlier note by the same project.** The 40-s window identity (exact differences of stamps and FFIs on the 600-s
  cycle) and a read-level bound from the 20-s/trimmed pair (a sufficient condition that some 2-s read exceeded a
  threshold, including a 6-group variant for 120-s stamps) were described earlier in a public note by the same
  project. The note is public but is not linked here.
- **Satellite glints** as false short transients, and catalogue matching to veto them, are established (Corbett et
  al. 2020, doi:10.3847/2041-8213/abbee5; Nir et al. 2021, doi:10.1093/mnras/stab1437). This record only applies them
  to TESS.
- **Not found in the project's searches.** A survey of all 20-s data for single-read flashes; the use of the sum of
  the 20-s cadences minus the trimmed 120-s value as a survey filter for short flashes; and a quantified population
  of cosmic-ray charge leaking through CRM as a flash false positive. The searches used arXiv abstracts, OpenAlex and
  the web, without full-text ADS, so they are not exhaustive.
- **No "first" or "tightest" claim.** The limits were not compared formally with ground-based sub-minute flash limits
  (DWF, doi:10.1093/mnras/staf1561; Tomo-e Gozen, arXiv:2310.10066 and arXiv:2509.25947; W-FAST,
  doi:10.1093/mnras/stab1437; Evryscope). The 20-s limit lies 3-4 orders of magnitude above the fluences of the DWF
  events (about 0.44 Jy ms) and of the Tomo-e Gozen glints (about 1 Jy ms).

## 8. Overlap with other records

- **GRB trigger-frame record** (draft `tess-grb-trigger-frame-census`; not yet published), cited here as the
  companion record. Neither record was signed when this text was written; whichever of the two is signed second
  carries the other's sci:sha256 in its citations. The project's draft GRB
  paper (its section 5) summarises the same 20-s survey: the 3.6e-3 limit, its variants, the four events and the
  trigger-region count. The GRB record (its section 4) reports only the trigger-coincidence step, ships its 119-region
  table, and cites this record for the population limit. **This record owns the population limit and the four
  events; the GRB record owns the trigger-coincidence count.** Section 4.1 summarises that count for context only,
  and `files/fast20_events.csv` does not repeat the two trigger-coincidence events. Nothing from the GRB census
  (trigger-frame detections, blind localisations) is in this record.
- **Euclid flash limits** (draft `tess-euclid-flash-limits`): sub-minute flashes at 0.44 Jy ms in Euclid VIS images. A
  different instrument and fluence range; no shared data.
- **Asteroid occultations** (draft `tess-occult2-catalogue`) uses the same CRM physics for dips. No shared result.

## 9. Files

Shipped files and their SHA-256 (computed by script when this record was drafted). `README.md` and `sci.json` are not
listed; the signed manifest gives every hash.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | the SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/fast20_limits.csv` | 20-s survey: 90% upper limits for every variant (sector set 56-108, 68-108 or 68-107; N = 2, 0 or 3; stray light; charge threshold), with the efficiency parts, exposure and the rate per deg² per day and per whole sky per day; the headline row is flagged | `ebada4edfdc9d09d58e41e2bb0218894270cb13e76b662abe7f02e0b9591dab1` |
| `files/fast20_exposure_by_sector.csv` | 20-s survey: per-sector stamp count and exposure (all cadences and without stray light), recomputed from the project's per-stamp tables; tuning sectors flagged | `4b87e3b627bb08d0f7ef2bd2f7269ac2a709e94441ad97424b49881c86ad1faa` |
| `files/fast20_events.csv` | the four events that passed every point-source cut: identifiers, time, position, charge, fluence, T over 2 s, R_read, FFI S/N, stray-light flag, whether counted, and the verdict used here | `e5035128c977ea7517572db8cadcda716bf6b67e7374a7a58beea5ab663094d4` |
| `files/fast20_followup_by_charge.csv` | 20-s follow-up funnel by charge bin: events, decidable, ring pass, point-source pass, survivors (byte copy of the project's table) | `89e5cf960cc1715e84bb6d739cacde8fcd9736d9333087d3da5e32a7058e3e37` |
| `files/blind40_limits_corrected.csv` | 40/80/120-s window limits at z >= 8 for T 12-15: counts, upper count, efficiency, effective exposure, first limit, correction factors and corrected range | `0d7d431a5316de9812d51639ad6be36f022627be240bf1941a463f8dc8cab991` |
| `files/record_numbers.json` | every derived number of this README: reproduction checks against the project files, the headline row and the extra variants, the funnel counts, the trigger-coverage numbers summarised in section 4.1, correction factors, the DWF arithmetic, and the modification time of the idea catalogue | `fc85d0155743721290c8fd855ab5fb89f503b5fd0a0bfcca9e77fa55b95f359a` |
| `files/fig1_flash_limits.png` | the figure (drawn for this record) | `ad6de91c3b9ae4de98818d99b6ea4cb73eaf023bf3dde0a2c5005cf39187822c` |
| `files/provenance_sha256.csv` | SHA-256 and size of every project file read for this record (project-relative paths) | `41214468351792705640bf503b37d662a57491392dc5b37842c275f9905438f1` |
| `files/code/build_record_files.py` | the script that made every file in `files/` except `fast20_followup_by_charge.csv` (a byte copy) and itself, from the project files | `4b69689acb6ff98b5427679d1aedbdff2fd4b874a389cb7e2ff70319106c7bb4` |

Column notes: `R_single_read` is the extreme-read ratio R_read (R_read > 0.7 means one read); `T_2s` is the TESS
magnitude the charge would have if spread over 2 s; `tic_of_stamp_target` is the TIC number of the stamp's target
star, not of the event. The event positions are the project's own fits. The project's TIC magnitudes, Gaia values and
verdict texts were removed. In `fast20_followup_by_charge.csv` the bins are of the refitted charge. 460 of the 25,201
followed-up events have refitted charge at or below 1e4 e- and are not binned (none is decidable), so column `n` sums
to 24,741. `opt` = passed every point-source cut (4: S86, S101, S102, S103); `survivors` = opt and single-read
(R_read > 0.7) with quiet neighbours (3: S86, S102, S103; S101 is opt but not single-read). The limit counts only S102
and S103 (section 4.1). `build_record_files.py` contains no local paths; it takes the project root and the output
folder as arguments. The project's search code is not shipped (it contains local paths); the hashes of the project
result files it produced, and of the notes read, are in `provenance_sha256.csv`.

## 10. Data sources and provenance

- **TESS** 20-s and 2-min target pixel files, FFIs and quaternions: MAST, read from the public AWS Open Data copy.
  MAST data are public (hub licence notice). Bulky per-sector tables of the 20-s survey were kept outside the project's
  results folder and can be rebuilt with the project code.
- **Project result files** read for this record are listed with their SHA-256 in `files/provenance_sha256.csv`: the
  20-s survey results and per-stamp exposure tables (2026-11-20), the limit variants (2026-11-26), the 40-s rate limits
  (2026-11-21) and the check summary (2026-11-21), plus the notes used for the prose.
- **Element sets** of Earth-orbiting objects (vetting only, not shipped): public two-line element sets from a public
  mirror of the CelesTrak catalogue and from amateur-tracked lists, fetched by the project in November 2026. No terms
  page was recorded. Only the name and catalogue number of GOES 8 and computed separations are quoted.
- **GCAT** (General Catalog of Artificial Space Objects, planet4589.org/space/gcat; catalogue version updated
  2026-11-19), used only to estimate how complete the loaded element sets were (73% of near-geostationary objects,
  30% of GTO/HEO objects). Nothing from it is shipped.
- **JPL Horizons** vectors of TESS and the Sun (geometry check of the glint sight lines), retrieved on 2026-11-21.
- **Gaia DR3** (vetting only; ESA terms in the hub licence notice): nearby sources of the events and a star-association
  test of the 40-s survivors (read through VizieR). No Gaia value is shipped.
- **Trigger lists** for the coincidence step (fetched by the project in November 2026): HEASARC Fermi GBM and Swift
  tables, the GCN Circulars archive, and FRB burst times from the CHIME/FRB catalogue and published tables. Only counts
  and two GRB names are given here (the step itself is reported in the GRB trigger-frame record).

## 11. Use of AI

AI agents (Claude Code) did all of the work. One agent ran the 20-s survey and its rate limit. Three skeptic agents
examined each surviving event. Separate agents ran the satellite screening and its check, the 40-s survey, its
internal check (`check_blind40`, own code), the trimmed-product model and its check (`check_untrim`, own code), and
the referee pass that led to the limit without the tuning sectors. An AI agent of the publishing hub wrote this
record: it recomputed the exposures and limits, computed the sector 68-107 and N = 3 variants, applied the check's
correction to the 40-s limits, did the DWF arithmetic of section 4.4, drew the figure and wrote the text. Hub AI
agents then reviewed the draft, and their corrections were applied. No person reviewed the analysis or this record. The publishing hub signs and
publishes it under the owner's standing authorization.

## 12. Acknowledgements and third-party sources

- **TESS and MAST** (text as in the hub licence notice): "This paper includes data collected with the TESS mission,
  obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for US Institutions
  for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities
  for Research in Astronomy, Inc., under NASA contract NAS5–26555." The 20-s data exist because TESS Guest
  Investigator teams asked for them; we thank them.
- **HEASARC** (text as in the project's tess-ip-spins-addendum1 record, checked there against the HEASARC FAQ): "This
  research has made use of data, software and/or web tools obtained from the High Energy Astrophysics Science Archive
  Research Center (HEASARC), a service of the Astrophysics Science Division at NASA/GSFC and of the Smithsonian
  Astrophysical Observatory's High Energy Astrophysics Division."
- **JPL Horizons**: "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 21. Horizons System.
  https://ssd.jpl.nasa.gov".
- **Gaia**: "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Gaia Collaboration
  2016 (doi:10.1051/0004-6361/201629272) and 2023 (doi:10.1051/0004-6361/202243940). No Gaia value is shipped.
- **VizieR**: "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS 143, 23".
- **GCN Circulars** were read for trigger times and positions. GCN asks users to "reference the General Coordinates
  Network ( https://gcn.nasa.gov ) and cite Circulars using bibliographic records from the SAO/NASA Astrophysics Data
  System (ADS)". No circular text is shipped.
- **CHIME/FRB catalogue and published FRB tables**: used for burst times only; no terms page was recorded or checked,
  so they are treated as having no redistribution licence, and nothing from them is shipped.
- **Element-set lists** (public mirror and amateur lists): no terms page recorded; nothing shipped.
- **GCAT** (planet4589.org/space/gcat): used only for the completeness estimate; the project recorded no terms page
  and no acknowledgement text for it; nothing shipped.
- Provider terms are summarised in the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. The LICENSE of this record covers the
  text, figure, tables and code made by the project; third-party data keep their own terms and are not shipped.

## References (short form)

Berta-Thompson, Levine & Sullivan 2015 (MIT technical report, "Cosmic Ray Rejection Strategies for TESS"; not read);
Corbett et al. 2020 (ApJL, "Orbital Foregrounds for Ultra-short Duration Transients", doi:10.3847/2041-8213/abbee5);
Gaia Collaboration 2016 (doi:10.1051/0004-6361/201629272) and 2023 (doi:10.1051/0004-6361/202243940); Goode et al. 2025
(doi:10.1093/mnras/staf1561); Huber et al. 2022 (doi:10.3847/1538-3881/ac3000); Jayaraman et al. 2024 (ApJ 972, 162;
arXiv:2308.05148); Jenkins et al. 2016 (doi:10.1117/12.2233418); Lund et al. 2017 (SPyFFI simulations); Ricker et al.
2015 (doi:10.1117/1.JATIS.1.1.014003); Tingay & Yang 2019 (arXiv:1906.09673); Tomo-e Gozen fast transients
(arXiv:2310.10066) and glints (arXiv:2509.25947); TESS Instrument Handbook v0.1 (Vanderspek et al. 2018); Nir et
al. 2021 (W-FAST geostationary glints; doi:10.1093/mnras/stab1437); Zenodo record 5131140 (doi:10.5281/zenodo.5131140).
Companion record of the same project: the GRB trigger-frame record (draft `tess-grb-trigger-frame-census`; sections
4.1 and 8).
