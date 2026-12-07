# No twin-confirmed point flash in 0.09-deg² boxes at 285 random positions on 2,804 simultaneous Harvard plate pairs (1949-54): 95% limit 0.032 per deg² per h at B fluence ≥ 1,000 Jy s for distant sources, 0.056-0.138 at 20,000-35,786 km altitude; too bright to test VASCO transients

> **What this is.** A short record of one test run by AI agents on 21 November 2026. It uses pairs of photographic
> plates that two Harvard cameras exposed on the same sky in the same minutes (1949-1954), from the DASCH archive. A
> real flash from the sky that lasts less than an exposure should appear on both plates; an emulsion defect appears
> on one.
>
> **Result: a null and an upper limit.** In small boxes (0.09 deg² each, about 23.5 deg² of sky in total) at 285
> random sky positions, 2,804 simultaneous plate pairs give 0 point sources that pass the twin test (seen on both
> plates with consistent brightness, and absent from at least 5 deep plates of other dates). The 95% upper limit is
> about 0.032 flashes per deg² per hour at B-band fluence ≥ 1,000 Jy s (B ≤ 10.4 on a 1-hour plate; R ≤ 9.2 on a
> 50-minute POSS-I plate for a sunlight-coloured flash) and 0.057 at ≥ 398 Jy s (R ≤ 10.2). These hold for sources at
> about lunar distance or farther (with a small caveat on camera sites, Section 5). For near-Earth sources at
> 20,000-35,786 km altitude (about the range a 2026 VASCO paper infers; 35,786 km is geostationary, GEO), the limits
> are 0.056-0.138 and 0.098-0.223.
>
> **Main caveat: this does not test the VASCO population.** The VASCO / POSS-I transient candidates are at R about
> 17-19, 7 to 10 magnitudes fainter than these plates reach. The limit bounds only a VASCO-like population whose
> cumulative counts stay nearly flat towards bright magnitudes (slope below about 0.07-0.09 per magnitude for distant
> sources and 0.01-0.065 for sources at 20,000-35,786 km). We judge such a flat bright tail implausible (Section 4),
> but the data cannot test that, and they say nothing about whether the R 17-19 candidates are real flashes, defects
> or something else.
>
> **Checks.** The project's adversarial check (a separate AI agent) reproduced the null but found the first-filed
> limit (< 0.022, "1949-1957") too strong: it left out a 32% loss of real flashes in the other-epoch test, it did not
> cover near-Earth sources seen from two stations about 25 km apart, and the data end in 1954. All numbers here are the
> corrected ones. The 20,000 km limits are scaled for this record from the check's results (Section 4).
>
> **Not pre-registered.** The test was planned in the project's catalogue of method combinations before the run, but
> no rule was frozen, and the classifier was changed during the run (Section 3).

## 1. Question

Solano, Villarroel and Rodrigo (2022) list 5,399 point sources that appear on one first Palomar Sky Survey (POSS-I)
red plate of the 1950s and are missing from later catalogues such as Gaia and Pan-STARRS ("set R"). Their R
magnitudes peak at about 18.5, with 80% between 17 and 19 (as read by the project from the paper's Fig. 10 caption).
VASCO papers propose that some are sub-second glints from objects near GEO (arXiv:2106.11780). arXiv:2609.05105 infers
characteristic altitudes of about 20,000-25,000 km from one estimate and about 20,000-35,000 km from another
(extending into geosynchronous orbit), and flash durations of about 320 ms; it assumes 20,000-35,786 km for its size
estimates, the range used for the near-Earth limits here. Critics argue that emulsion defects can explain them and
that the reported correlations are not significant (Watters et al. 2026, arXiv:2601.21946; reply arXiv:2602.15171). A
single POSS-I plate cannot tell a flash from a defect. A second plate exposed at the same time can.

Question: on simultaneous Harvard plate pairs from the POSS-I era, how often does a point source appear on both plates
but on no plate of another date, and what limit does that set on the rate of short point flashes?

## 2. Data

- **DASCH Data Release 7** (Digital Access to a Sky Century @ Harvard; Grindlay et al. 2012, the principal DASCH
  citation; arXiv:2501.12977; acknowledgement in Section 11), read through its public
  API on 21 November 2026: exposure lists (`queryexps`) and per-plate photometry around each position (`platephot`).
- **Positions:** 285 random positions, uniform on the sphere (seed 20261121); 261 have at least one pair.
- **Pairs:** plates whose exposures overlap by at least 80% of each plate's exposure, both scanned and photometrically
  calibrated, local limit B ≥ 11, mid-times between 1949-01-01 and the launch of Sputnik (1957-10-04 19:28 UT), at most
  60 pairs per position. Result: 2,804 pairs, 1,480 distinct plates, 5,282 plate × position boxes.
- **Epochs:** 1949-01-02 to 1954-06-02. No scanned, calibrated pair was found after mid-1954 at these positions. 91% of
  the exposure at ≥ 1,000 Jy s is from 1949-1951 (deg² h by year, before the other-epoch correction: 1949 35.1,
  1950 48.3, 1951 39.7, 1952 8.5, 1953 2.7, 1954 1.1; `files/exposure_by_subset.csv`).
- **Cameras:** mostly Harvard meteor and patrol cameras. The most common pair types are ai/fa (972), ai/ka (158), bi/rb
  (141), kg/kg (132), ai/kc (124), ka/kf (123), ac/rh (115) and ai/kd (114). Median local limit B 12.39, median
  exposure 60 min, median astrometric match radius 87". Images are 1-3' wide.
- **Analysis box:** 0.30 × 0.30 deg (0.09 deg²) per plate and position, after a 60" edge trim. Only these boxes were
  searched, not the whole plates: about 23.5 deg² of sky over the 261 positions with pairs.
- **Asteroid ephemerides** from JPL Horizons (positive control, Section 5).

## 3. Methods

**Fluence scale.** A flash of fluence F (Jy s, B band) on a plate exposed T minutes registers like a star of
B = -2.5 log10(F / (4063 Jy × 60 T)). The R magnitude on a 50-min POSS-I plate assumes solar colours (B - R = 1.01).
So 1,000 Jy s is B 10.41 on a 1-hour plate and R 9.20 on POSS-I; 398 Jy s is B 11.41 and R 10.20.

**The twin test (classifier "v2", catalogue-free).** Every well-detected source on plate A of a pair (whether or not
DASCH matched it to a catalogue star) is a candidate only if:
1. plate B has a detection within the pair's match radius whose magnitude agrees within 1 mag, either as a steady
   source or with the flash scaling m_B = m_A + 2.5 log10(T_B / T_A); and
2. it is absent from all of at least 5 other-epoch plates of the same position (more than 0.5 d away) that are deep
   enough (limit ≥ m_ref + 0.5, with m_ref the fainter of the two pair magnitudes). Absent means nothing brighter
   than m_ref + 1 within max(match radius, the FWHM of plate A, the FWHM of the other-epoch plate).

Sources that pass are `twin_unique`. The other verdicts are `twin_static` and `twin_recurrent` (seen on other dates),
`twin_absent` (one emulsion only), `twin_mag_inconsistent`, `twin_shallow` (twin not deep enough) and `twin_untestable`
(too few deep other-epoch plates). Each pair is classified in both directions (A→B and B→A).

**Exposure and limit.** Sky-time is counted once per position (the union of pair overlaps), times the box area, the
measured blending completeness, and the detection probability on both plates. That probability comes from a
star-recovery control (15,399 catalogue stars; 0.87 recovered overall). With 0 events, the 95% Poisson upper limit is
2.996 / E. The adversarial check then folded in the measured loss of real flashes in the other-epoch test
(Section 5).

**Plan and changes during the run.** The project's catalogue of method combinations planned this test (its "S9") before
the run: 50 random positions, 1949-1957 pairs, the limit compared with the VASCO rate. No rule or threshold was frozen.
The plan built on an earlier project pilot that ran a twin veto on DASCH plates (the plan cites that pilot's
single-plate defect rate of 2.1-6.1 per plate per deg²). An earlier agent wrote v1 and the survey runner and tested
them at 2 positions before this run. The run used 285 positions; the number was set by an API-time budget (as many as
fit in about 2.3 h), not by the results. These changes were made after seeing survey or control data, each after a
wrong result:
- The first classifier ("v1") kept only sources that DASCH had not matched to a catalogue star. On real asteroids it
  kept 7 of 48 detected on both plates, because DASCH matches transients on 1-3' images to stars 7-60" away. v2 ignores
  the catalogue.
- v1 required a twin detection to be at least 0.3 mag above the twin plate's limit, and so rejected a real asteroid
  (Juno) whose twin detection was 0.07 mag above it. v2 lets any twin detection confirm and requires a twin at least
  1 mag deeper to refute.
- A star-pair blend (plates ai43148 and fa12577, 1951-03-05) first came out `twin_unique`; its centroid fell just
  outside the other-epoch search radius. The radius was raised to at least one image FWHM, and the asteroid control
  was re-run afterwards. The survey then had 0 `twin_unique`.
- A magnitude-consistency rule was added after a mis-calibrated plate (ax04567) produced spurious "unique" sources
  against faint stars on its deep twin.
- Plates whose time is a date only were dropped after a fake "pair" in the 1925-1948 control sample (Section 5).

Each change except the v1 depth rule removed a false positive. Each can also remove real flashes; the asteroid
control and the check's injection test measure part of that loss.

## 4. Results

**The null.** 27,268 classified source rows (each pair counted in both directions): `twin_shallow` 10,797,
`twin_static` 10,155, `twin_untestable` 4,556, `twin_absent` 915, `twin_mag_inconsistent` 840, `twin_recurrent` 5,
**`twin_unique` 0**. 95.3% of pairs have at least 5 deep other-epoch plates. The 5 recurrent rows are 3 sources; the
check inspected all three by hand: two are stars seen on other plates, and the third is most likely a deblending split
of a 9-mag star about 120" away. All 11 "confirmations" of the superseded v1 classifier are explained by v2
(inconsistent magnitudes, stars missing from the catalogue, or a same-series pair with identical times that is
probably not simultaneous).

**Upper limits** (95%, point flashes per deg² per hour; `files/limits.csv`):

| B fluence | B on 1-h plate | R on 50-min POSS-I | as first filed (superseded) | corrected, distant source | corrected, source at GEO altitude (35,786 km) | corrected, source at 20,000 km (scaled) |
|---|---|---|---|---|---|---|
| ≥ 398 Jy s | 11.41 | 10.20 | 0.038 | **0.057** (E = 52.6 deg² h) | **0.098-0.171** (E = 17.5-30.4) | **0.108-0.223** (E = 13.5-27.8) |
| ≥ 1,000 Jy s | 10.41 | 9.20 | 0.022 | **0.032** (E = 92.6 deg² h) | **0.056-0.093** (E = 32.3-53.9) | **0.063-0.138** (E = 21.7-47.6) |

- "Distant" holds at about lunar distance and beyond, apart from the possible cross-site pairs (Section 5): at
  384,400 km the parallax cut keeps 98.6-99.9% of the exposure. At 100,000 km it keeps 75-86%, so the limits there
  are about 0.037-0.040 (≥ 1,000 Jy s) and 0.068-0.075 (≥ 398 Jy s) (scaled for this record; it assumes the
  other-epoch loss does not depend on which pairs the parallax cut keeps).
- The 20,000 km values are scaled the same way: the check's exposure fraction at 20,000 km
  (`files/parallax_exposure_check.csv`) applied to the corrected limit. At 35,786 km this scaling reproduces the
  check's direct GEO values to within 3% (`files/limits.csv`). From 20,000 km down to 2,000 km the check's exposure
  falls by a further 0.3-14%, depending on scenario and fluence.
- The GEO and 20,000 km ranges span three assumptions about which camera pairs were two-station pairs (Section 5).
- A cross-check of the corrected distant limit, from the asteroid-control factor times the ratio of other-epoch pass
  rates, gives 0.032 at ≥ 1,000 Jy s and 0.054 at ≥ 398 Jy s (the pass-rate ratio comes from the check's emulation of
  the control's plate sets and is an estimate, so this is not an independent confirmation).

**Comparison with VASCO** (`files/vasco_comparison.csv`, recomputed for this record with the corrected limits). The
project took set R (5,399) and the larger "set V" (107,875, as described by Watters et al. 2026) over 645 POSS-I red
plates × 36 deg² × 50 min = 19,350 deg² h. This gives mean rates of 0.279 (set R) and 5.57 (set V) per deg² per
hour at R about 17-19.

| | set R rate / limit | slope α* below which a set-R-like tail is excluded | set V rate / limit | α* for set V |
|---|---|---|---|---|
| distant source | 4.9-8.6 | 0.070-0.087 per mag | 98-172 | 0.20-0.21 |
| source at 20,000-35,786 km | 1.25-5.0 | 0.010-0.065 per mag | 25-100 | 0.14-0.19 |

α* is the cumulative slope (N(<R) ∝ 10^(α R)) that would bring the whole VASCO rate, placed at R 20 (the POSS-I red
plate limit, so the cumulative count there is complete), down to the limit at R 9.2-10.2. Populations flatter than α*
are excluded. The project's first comparison placed the whole rate at R 18.5 or 17 instead. That counts every
candidate as brighter than the anchor, although the candidates peak at R 18.5 with 80% at R 17-19, so it overstates
the bright-end rate and the excluded slopes (for distant sources it gives α* 0.083-0.120; those rows remain in the
CSV).

Put plainly, a set-R-like population is excluded only if flashes brighter than R 9.2-10.2 occur at a rate of at least
12% (distant sources, ≥ 1,000 Jy s) to 80% (20,000 km, "fixed25" scenario, ≥ 398 Jy s) of the candidates' own rate.
We judge that implausible. If the glints come from flat, mirror-like facets at a fixed distance, a glint's brightness
scales roughly with facet area, so glints 6.8-9.8 magnitudes brighter than the candidates need facets roughly 23-91
times larger in linear size, and such glints would have to be at least 12-80% as common as the candidates. This is a
judgement; the data cannot test it. For scale only: a slope of 0.6 per mag, the value for
sources spread uniformly in space (not what a thin shell of reflectors at one distance would follow), predicts
9.3 × 10⁻⁸ to 3.7 × 10⁻⁷ set-R events per deg² per hour at the twin depth, 5 to 6 orders of magnitude below these
limits. A different POSS-I plate count (932 or 937 plates) would lower the VASCO rates by up to 1.45 times. That
changes no conclusion for distant sources, but in the least favourable near-Earth case (20,000 km, "fixed25",
≥ 398 Jy s; rate / limit 1.25) the set-R rate would fall below the limit and no slope would be excluded. The
superseded comparison (model efficiency: ratios 7.4-12.6 for set R, α* 0.10-0.14 with the R 18.5 and 17 anchors) used
the first-filed limits.

![Twin-plate limits against the VASCO rate](files/flash_limits.png)

## 5. Controls and checks

**Positive control: real asteroids.** 66 cases of 19 distinct bright asteroids, placed on survey pairs from JPL
Horizons ephemerides and run through v2 with up to 10 other-epoch plates each (`files/asteroid_control.csv`). Of 54
cases bright enough on both plates (assuming B = V + 0.8), 26 come out `twin_unique` (48%; binomial 95% interval
34-62%, too narrow because the cases come from only 19 asteroids). No other `twin_unique` source appeared in those 66
boxes. The model efficiency for the same cases is 0.59. Asteroids are steady for an hour and far away; they test the
twin logic for distant sources, not a flash's fluence scaling, shutter or reciprocity behaviour, and, having almost
no parallax between stations (about 0.03"), not sources near Earth.

**Adversarial check** (separate AI agent, own code, no DASCH calls; it used the project's packed DASCH inputs). Its
verdict on the claim as first filed: "holds = false as stated". It found:
- **Reproduction.** The same 27,268 rows; E(≥ 1,000 Jy s) 135.5 deg² h against the filed 135.8.
- **Looser re-run of the test** (≥ 3 deep plates, |Δm| ≤ 1.5, reference magnitude padded by 0.5): 6 co-located rows.
  Four, at three positions, are explained by hand (a dense-field star, a mis-calibrated plate plus a blend, the known
  non-simultaneous pair). The other two, on one pair of plates from Harvard's Boyden station (rb17022/am28246,
  1951-12-21), are not explained: the check notes only that they have 3-4 deep other-epoch plates and fluences of
  about 220-233 Jy s, below the 398 Jy s anchor, so they do not enter the limits. At the record's settings there is no
  twin-confirmed source.
- **Other-epoch loss (main correction).** Random test positions in every pair box show that a real flash fails the
  other-epoch test 32% of the time at ≥ 1,000 Jy s (pass fraction 0.678), mostly because some unrelated detection lies
  within the 100-440" search radius on one of the median 29 deep plates. The asteroid control used at most 10 plates
  (pass 0.799 in the same emulation), so it understated the loss. Folding the loss into E gives 92.6 deg² h and
  0.032 (was 135.5 and 0.022); at ≥ 398 Jy s, 52.6 deg² h and 0.057. The check's logic reproduced the project's
  other-epoch counts exactly on 2,329 of 2,329 rows.
- **Parallax.** 2,404 pairs combine two plates of the camera series that Harvard ran in New Mexico (ai, fa, ka-kh);
  2,192 of them (78% of all pairs) pair two different series. The Harvard Meteor Program ran these cameras as
  double-station pairs at Dona Ana and Soledad Canyon from 1948 (Lovell, *Meteor Astronomy*, 1954). Assuming the
  two optical axes meet 80 km up (as Lovell describes for the earlier Massachusetts AI/FA pair), the ai/fa pointings
  imply a baseline of about 25 km. For the pairs treated as two-station in the "fixed25" scenario, a source at GEO
  altitude then shifts by a median 136" between the plates, more than the median 87" match radius, and is classed as
  one-emulsion on both. Three scenarios bracket which pairs are two-station: "documented" (only pairs named in the
  literature), "inferred" (each pair's own inferred baseline) and "fixed25" (every New Mexico pair of two different
  cameras) (`files/parallax_exposure_check.csv`, `files/pairs.csv`).
- **Camera sites.** The station of some cameras is inferred from plate-centre altitudes and is uncertain. The check's
  per-plate altitude test puts one plate of 141 pairs in Massachusetts and the other in New Mexico. 111 of these pair
  two series that the check's own series-level site map places together in New Mexico (mostly fa/ai, kg/kg and ka/fa),
  and by that map only 21 pairs span the two states. All three scenarios treat these pairs as at most about 25 km
  apart. If any truly span two sites, they test only very distant sources, and the lunar-distance limits would lose up
  to these pairs' share of the exposure (141 of 2,804 pairs; the exposure share was not computed).
- **Parallax-tolerant pairing** (single-plate sources on both plates up to 600" apart, against a time-slide null): no
  excess (2 of 146 against 0.017 per row expected, after removing one mis-calibrated plate). One pairing, plates kd00454
  and ai42111 on 1949-08-23, 417" apart, is at chance level and is not a candidate; it is recorded for future
  multi-station work.
- **Dates.** 1949-1954, not 1949-1957.

**Traps found during the run** (Section 3): DASCH catalogue matching hides transients; star blends on 1-3' images move
centroids by about one FWHM; some plates are mis-calibrated by magnitudes. In a 1925-1948 control sample (26 positions,
586 pairs), the only `twin_unique` event came from two plates of one telescope that carry the same date-only time, so
the simultaneity was fake.

## 6. Limitations

- **The depth gap.** The VASCO candidates are 7 to 10 magnitudes fainter than the twin depth. Any statement about
  them needs an extrapolation, and the data exclude only implausibly flat bright tails.
- **Distance.** The 0.032 and 0.057 limits hold for sources at about lunar distance and beyond (see the camera-site
  caveat in Section 5). For near-Earth sources they weaken (20,000 km and GEO values in Section 4; 2,000-100,000 km in
  `files/parallax_exposure_check.csv`, without the other-epoch correction). The 20,000 km values are scaled by this
  record, not computed directly by the check.
- **Not folded into the limits:**
  - timestamp hygiene: dropping on-the-hour times and same-series pairs (388 pairs) raises the limit by about 12%;
  - rotating shutters on the meteor cameras (600-1,800 rpm): a flash shorter than about 0.03-0.1 s is recorded only
    when the shutter is open, so millisecond flashes may be missed at an unknown rate (no bias for ~0.3 s glints);
  - reciprocity failure: not quantified. The check argues that a 1 ms-1 s flash records at least as efficiently as a
    star of equal fluence, which would make the limits conservative; the analysis notes call the sign uncertain; and
    the analysis code's docstring says the opposite of the check (short flashes record fainter, so the limits would be
    optimistic);
  - the asteroid control's small number of distinct asteroids;
  - solar colours and the B-band zero point used for the fluence scale.
- **Era.** The exposure is 91% from 1949-1951. A population that varied with time could escape.
- **Not pre-registered**, and the classifier was refined during the run (Section 3).

## 7. What is new and what is not

- **Not new: the method.** Simultaneous plates from separate cameras or observatories have long been used to separate
  real optical flashes from emulsion defects, for example in searches of plates exposed during gamma-ray bursts
  (Greiner et al. 1995, IAU Colloq. 151) and in plate-based flash-rate limits (Schaefer 1988, PASP). Harvard plates
  themselves have long been searched for optical transients, for example in gamma-ray-burst error boxes (Gorosabel &
  Castro-Tirado 1998, astro-ph/9802237 and astro-ph/9806312, on 8,004 and 3,995 Harvard plates); Watters et al. 2026
  review that literature.
- **VASCO context.** Yang and Villarroel (arXiv:2608.26371) note that a multi-observatory parallax test is not
  feasible for the 1950 and 1952 multiple-transient events because no simultaneous second-site plate of comparable
  depth exists. Busko (arXiv:2603.20407) compares Hamburg plates taken about 30 min apart (sequential, not
  simultaneous). Cann (arXiv:2604.16470) uses DASCH DR7 limiting magnitudes only. Hayes (arXiv:2604.04810) recovers
  63.9% of set R with an independent pipeline.
- **Not checked as "first".** The project's check (21 November 2026) found no published random-sky flash-rate limit
  for 1949-1957 vetted by simultaneous independent emulsions, but its literature search covered the older plate
  literature poorly. This drafting step searched a local copy of arXiv metadata (current to 3 December 2026) on
  7 December 2026 and found no paper with a DASCH simultaneous-pair flash limit. Modern bright-flash surveys were not
  compared. We make no claim to be first or strongest.
- **Related project work.** A separate project search of Euclid VIS images for sub-minute flashes from L2 (not yet
  published) covers a different era and a fluence about six orders of magnitude lower; the two are not comparable.
- **Earlier public statement superseded.** The project's public progress page (update of 21 November 2026) said:
  "Twin plates, 1949–1957: 285 sky positions and 2,804 simultaneous plate pairs show no flash seen on both plates,
  setting a new limit." It gives no number. Its dates are the uncorrected ones (the data span 1949-1954), and whether
  the limit is new was not established (see above).

## 8. Files

<!-- FILES_TABLE_START -->
| file | what it is | sha256 |
|---|---|---|
| `files/limits.csv` | Upper limits at the two anchor fluences: as first filed, the check's reproduction, corrected for the other-epoch loss, at GEO altitude for three baseline scenarios (the check's direct values), and at 20,000 km, 35,786 km (a check of the scaling against the direct GEO values), 100,000 km and 384,400 km (scaled by this record). With the B and R equivalents, exposure E and source file. | `ac603b04153ff8fe7b3ba18d0cd9eff4324fe02727ba665ad418762a1f8738e6` |
| `files/vasco_comparison.csv` | The VASCO comparison recomputed with the corrected limits (distant, GEO and 20,000 km): rate / limit, the excluded slope alpha* with the whole rate placed at R 20 (headline) or at R 18.5 and 17 (the project's first convention, which overstates the bright-end rate), and the prediction for a slope of 0.6 per mag, for set R and set V; the superseded rows reproduce the project's first comparison. | `de532f42ec48bcde5a9b5b04ede62486ad29e48d39ebfcfe3341358f3368f52e` |
| `files/survey_counts.csv` | Survey sizes, the v2 verdict counts, the asteroid-control counts, pair counts by camera geometry, the check's re-run counts and other single numbers quoted in the README. | `a399d61843cc039a79e752b6b5e5c3e439ab1cf520bc18df761983975e495a6c` |
| `files/exposure_by_subset.csv` | Exposure and limits (without the other-epoch loss) by year and for the timestamp-hygiene and site subsets, from the check. | `eed93af253f43606b5fab06acee86072fbd206d76dfe654662325258ca0345f6` |
| `files/exposure_curve_as_filed.csv` | The project's exposure and 95% limit against fluence, as first filed (no other-epoch loss, distant sources). Superseded at the two anchor fluences by limits.csv; byte-identical to the project's file. | `a7f98237c8c86a8c81cd48ba09212610fd5ae2e9b5b09a354aa552e1dc8f93ab` |
| `files/parallax_exposure_check.csv` | The check's exposure and 95% limit against source altitude (2,000 km to infinity) for the three baseline scenarios, without the other-epoch loss; byte-identical to the check's file. | `4279dcf23a97c96d4765201b20e6d2726e991d9fe1cff5d8bbf73875b60a3067` |
| `files/pairs.csv` | The 2,804 simultaneous pairs: position id, DASCH plate ids and series, the pair's astrometric match radius (computed by the project from many star separations), and the perpendicular station baseline in km under the three scenarios (computed by the check from plate-centre pointings). | `dcc404e292d97680f13a5efc8abcb96fcc8d8736078cb78f8cc29cd8e4f8ff23` |
| `files/positions.csv` | The 285 random positions searched (seed 20261121), with the number of pairs and of classified source rows at each. | `30d5bb0895066cc4eb774d7f35a3729d7e4ed2b4c8fdaf6a0e3568fc2625a813` |
| `files/asteroid_control.csv` | The 66 asteroid positive-control cases: asteroid number, plate ids, v2 verdicts at the asteroid, other-epoch plate counts, detectability (B = V + 0.8) and whether the twin test found it. No ephemeris or magnitude values. | `c5ffee978445a6e32c341f2999e0acc25feddb885517640bf059584c3e2e4adf` |
| `files/flash_limits.png` | The figure: corrected limits (distant, and 20,000-35,786 km), the superseded curve, and the VASCO set-R rate with flat and 0.6-per-mag extrapolations from R 20. | `700e8aaff05fa99851c0c235b575539e6e9edfc4a53f2cb12a2c50ba1baa025c` |
| `files/provenance_inputs.csv` | Every project file the build script read, with sha256, size and role (paths relative to the project folder). | `6d3da592d4e92cfeff0c5815f366bc8fa6490698f235ca6ebfdd230de1e4d798` |
| `files/code/build_record_files.py` | The script that wrote all files above from the project's result files (python3 with numpy, pandas and matplotlib). | `08a67bc9a2dbb12ee85da970e1fdee5b6cd635da2ba46870abf923719db961b8` |
| `LICENSE` | The SCI baseline licence. | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
<!-- FILES_TABLE_END -->

The tables hold plate identifiers, the project's random positions and values computed by the project or by
`build_record_files.py`. Some computed values derive from DASCH data: the match radii (from many star separations on
the two plates), the station baselines (from plate-centre pointings), and the verdicts and counts. No DASCH magnitude,
plate limit, plate time or exposure time is shipped, nor any per-pair value that is a direct transform of one (for this
reason the pairs' fluence thresholds, computed from DASCH plate limits and exposure times, were removed from
`pairs.csv` during review). No JPL ephemeris value is shipped. The build script takes the project folder as an
argument and contains no local path. "Stack" in the tables means the analysis agent and "check" the adversarial-check
agent.

**Project code, not shipped.** The analysis and check scripts contain local paths, so they are not shipped. Their
sha256 in the project, for later comparison:

<!-- CODE_HASHES_START -->
| project file | role | sha256 |
|---|---|---|
| `code/stacks/twinplate/twinplate.py` | stack: DASCH client, pair finder, v1 and v2 classifiers | `fb0da1500b7f8abcf45504f950af319cbe441c92dfa2e6373c09d58c503b1cea` |
| `code/stacks/twinplate/run_survey.py` | stack: random-position survey runner | `5399d5497a6e7ad20d5ad93da11ba0154993a68d6c6599b84fb06600f9e013d2` |
| `code/stacks/twinplate/run_epochunique.py` | stack: offline v2 classification of the survey | `525f0f58f999a1722e8e96f21d97570c1dc00047a5856f6f76e2cfabfea650ec` |
| `code/stacks/twinplate/analyze.py` | stack: exposure, limits, star-recovery control, first VASCO comparison | `9bee430661abcaa27943bbb87d970eeda6733a2e531e837a1240df733a7875be` |
| `code/stacks/twinplate/posctrl_asteroids.py` | stack: asteroid positive control (v1) | `9751893b60a4ab1aa979af3bedd7ded83ed160a755d001c314cf02a3e19d6e2f` |
| `code/stacks/twinplate/posctrl_asteroids_eu.py` | stack: asteroid positive control (v2) | `fecadbe50b9586f4618d48134917aef89a836797e5f6d0bb166c42e0a03ada38` |
| `code/stacks/check_twinplate/sites.py` | check: camera sites and station baselines | `87c6384e26ba9ae2d5e1aa14a4436fc7b2b00fd9c976dfd88321635478fa3236` |
| `code/stacks/check_twinplate/exposure.py` | check: independent exposure | `5697a7f0b078d6ed04e1ae122c45fcba120901623323111f121a92ef1b612436` |
| `code/stacks/check_twinplate/parallax.py` | check: exposure against source distance | `b720e3222a458e1dc3a35f9d53f36ef9a71edefcc186751ac46fb5aecd68ac6c` |
| `code/stacks/check_twinplate/reclassify.py` | check: independent re-run of the twin test | `43c1a3c731a0c7d8b4381dbd475bde05131a2ad426ebb976c4c69890192fa905` |
| `code/stacks/check_twinplate/inject2.py` | check: other-epoch loss from random positions | `400599196977bacf684ba6338f27c5b1fc2b8612127bfd062426e386a4a01581` |
| `code/stacks/check_twinplate/oe_exposure.py` | check: corrected exposure and limits | `a09ed1a37a847d0bd2eee5f402ed1ecfb87c79092931f3d5a9cb39de71b7d67e` |
| `code/stacks/check_twinplate/validate_oe.py` | check: validation of the other-epoch logic | `c5b5cf4225fd41d7f3f5fdb9eef044f402174ea85e59102ed2037cedf17fc33c` |
| `code/stacks/check_twinplate/subsets.py` | check: exposure by year and subset | `cbca347ff548a2ae96e0ed01cb2b77bfc48fbc42c63ead2f70a612e44dcefdcb` |
| `notes/stacks/twinplate.md` | analysis notes (contain local paths; not shipped) | `ba70d8a528ee9d1ee78d665cdebb867b84f730936f8f890b0373956c73a248e8` |
| `notes/stacks/check_twinplate.md` | check notes (contain local paths; not shipped) | `e39caa31aec0c8672d0a53b2b500c78647e0a78e07bed6063da4e8a8ca88c09e` |
<!-- CODE_HASHES_END -->

## 9. Data sources and provenance

- **DASCH DR7** (Harvard College Observatory plates), public API `api.starglass.cfa.harvard.edu/public/dasch/dr7`,
  endpoints `queryexps` and `platephot`, fetched on 21 November 2026 (the survey log was last written at 11:47 UTC).
  DASCH's terms are not recorded in the project files, so no DASCH table is shipped. The project packed its inputs as
  files (not shipped): the photometry cache, sha256
  `051ed649331080de9ff02ca63f703735a260e5ba09221a070d83c4fdffe88fd2`, and the exposure lists, sha256
  `d625a70237543a8046f17b124e9d716b74c1e106069b10fcc98b577c1f80543d`; the 1925-1948 control sample's exposure lists
  are a third file, sha256 `c7c82fb9aa4884ecce6869f661781e70e898289fcbe7383819117eb42c123d82`. To re-fetch: for
  each position in `files/positions.csv`, call `queryexps` for 1949-01-01 to 1957-10-04 19:28 UT and `platephot` for
  each plate of `files/pairs.csv` centred on the position (the box is about 0.34 deg wide).
- **JPL Horizons:** ephemerides of the control asteroids, fetched 21 November 2026; only asteroid numbers are shipped.
- **Published values quoted:** the VASCO counts and plate geometry (Solano et al. 2022; Villarroel et al. 2021;
  Watters et al. 2026), and camera and station facts from Lovell (1954, archive.org OCR text) and SAO Special
  Report 173 (NASA NTRS 19650018936).
- The project files read by the build script are listed with their sha256 in `files/provenance_inputs.csv` (paths
  relative to the project folder).
- Left out: an exploratory comparison with a TESS sub-2-s flash limit from another part of the project (not checked
  here) and an exploratory test of a nuclear-fallout hypothesis (it used a list of nuclear tests whose terms were not
  checked). Neither is part of this record's claim.

## 10. Use of AI

AI agents (Claude Code) planned and ran the survey, wrote the classifiers and the positive controls, and filed the
first result. A separate AI agent ran the adversarial check with its own code and corrected the limit. Before drafting,
the publishing hub's AI review re-read the files and asked for the corrected framing. An AI agent wrote this record and
recomputed the VASCO comparison. Two AI reviewers of the publishing hub then checked the draft; their changes were
applied, including the 20,000 km limits, the R 20 normalisation of the VASCO comparison and the removal of the pair
fluence thresholds from `pairs.csv`. No person reviewed the analysis or this record before publication; the project
files show no human review. The publishing hub signs and publishes this record under the owner's standing
authorization.

## 11. Acknowledgements and third-party sources

- **DASCH.** "This work has made use of data provided by Digital Access to a Sky Century @ Harvard (DASCH), which has
  been partially supported by NSF grants AST-0407380, AST-0909073, and AST-1313370. Work on DASCH Data Release 7
  received support from the Smithsonian American Women’s History Initiative Pool." (DASCH's suggested acknowledgement,
  quoted verbatim from https://dasch.cfa.harvard.edu/citing/, read 2026-12-07.) The principal DASCH citation, as that
  page gives it, is Grindlay et al. (2012), *Opening the 100-Year Window for Time-Domain Astronomy* (ADS bibcode
  2012IAUS..285...29G; doi:10.1017/S1743921312000166; arXiv:1211.1051). The page notes that no publication yet
  describes Data Release 7 in particular; this record also cites the DASCH overview by Williams 2025
  (arXiv:2501.12977) and the DASCH photometry papers (Laycock et al., arXiv:0811.2005; Tang et al. 2013,
  doi:10.1086/671760). DASCH is the digitised plate collection of the Harvard College Observatory. No DASCH
  photometry, plate limits, plate times or exposure times are shipped; the tables hold DASCH plate identifiers and
  values the project computed from DASCH data, which stay under DASCH's terms (see the hub licence notice cited in
  `sci.json`).
- **JPL Horizons.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 21. Horizons System.
  https://ssd.jpl.nasa.gov" (JPL's requested form; JPL states no data licence: https://ssd.jpl.nasa.gov/about/).
- **Published papers** whose single values are quoted: Solano, Villarroel & Rodrigo 2022 (MNRAS,
  doi:10.1093/mnras/stac1552); Villarroel et al. 2021 (Sci. Rep., doi:10.1038/s41598-021-92162-7); Watters et al.
  2026 (arXiv:2601.21946); Villarroel et al. 2026 (arXiv:2609.05105); Lovell, *Meteor Astronomy* (Oxford, 1954).
