# Signed before Gaia DR4: for each of 6 Gaia DR3 stars at Magellanic Cloud novae, the chance of a DR4 measurement 14 to 1.5 days before eruption is 0.30 to 0.91 (scan law, DR3 detection rate, judgement)

**Status: pre-registration.** We wrote this before Gaia Data Release 4 (DR4) opens. The campaign charter gives
the release time as about 11:00 UTC on 2 December 2026. We used no data from the release itself; a model of
Gaia's observation times used a public pre-release sample (below). This bundle contains no DR4 measurement of any
target. No request went to the Gaia archive of the European Space Agency (ESA) or to a DR4 server for this bundle.
Most Gaia values here are Gaia Data Release 3 (DR3) catalogue values from files already on disk. Section 14 lists
three disclosed exceptions: two public Gaia Science Alerts values, and a scanning-law model. Its attitude after
mid-2017 and its "possibly lost" transit flags were derived in part from ESA's public Gaia DR4 pre-release of June
2026 (epoch astrometry of 12 other stars).

When the bundle is signed, the FreeTSA service adds an independent timestamp (RFC 3161 standard). This timestamp
is the authoritative proof that the predictions, the probabilities and the checks here existed before the release.
The section-B forecasts (section 8) are about the outputs of an analysis rule that we will freeze only on 3 December
2026, after the release. The timestamp does not fix that rule.

This is a contribution to the Sciscape campaign "What will Gaia's new star catalogue show? Predictions signed
before its release on 2 December 2026" (`sci:sha256:404569e9df5db33b9681c056a30018f329e3057fc59031338e0c651275f1444e`).

## Summary

A nova is an explosion on the surface of a white dwarf (a small, dense star) that takes gas from a close
companion star. Our own analysis of public infrared images from the SPHEREx space telescope found an early
brightening (a "precursor") before the nova AT 2026hnf in the Large Magellanic Cloud (LMC), a small galaxy near
the Milky Way. The precursor started 9.6 to 12.8 days before the nova was discovered. It reached about 1.2
magnitudes (mag) above the normal level at 1.3 micrometres. On the magnitude scale a smaller number is brighter,
and 1 mag is a factor of 2.5. That analysis is not yet published in a journal, a preprint or a Sciscape bundle;
section 3 gives its status and caveats, and a standalone paper will follow.

Nobody knows if such precursors are common. DR4 gives the separate brightness measurements ("epochs") of all
Gaia stars from July 2014 to January 2020. Some epochs fall in the two weeks before novae that erupted in that
time. We assume that a precursor has the same size in Gaia's visible G band as in the infrared; no public
optical data of AT 2026hnf cover its precursor.

We used the predicted times when Gaia looked at each sky position (the "scanning law"), published eruption dates
and DR3 values. Our campaign predictions (section 7) need only the DR4 tables:

- P2: for each of 6 Gaia DR3 stars at novae in the LMC and the Small Magellanic Cloud (SMC), the probability that
  DR4 has an epoch 14 to 1.5 days before the eruption is 0.30 to 0.91 (detection model q = r; section 6);
- P7: at most 2 of 118 matched comparison stars show a false precursor-like excess (0.80; subjective);
- P12: the star that later became AT 2026hnf stays at least 3 times as variable as its comparison stars (0.90);
- P13: we think the DR3 mean of LMCN 2016-04a includes its eruption (a blend is the alternative); its normal DR4
  brightness is G 19.9 mag or fainter with subjective probability 0.75;
- P1 and P3: two checks of our sampling model and time axis whose outcome is nearly certain.

Section 8 forecasts what our own analysis pipeline will output when it runs on DR4. These are not campaign
predictions, because the pipeline rule will be frozen only after the release. The number of novae that give a usable
precursor test is 0 or 1 with subjective probability 0.82.

## 1. The question

**Do other novae also become brighter in the weeks before they erupt, like AT 2026hnf?** Before DR4 can answer
this, we must know where DR4 can answer it. This bundle fixes that reach, and the expected false-alarm rate,
before anyone sees the data. A second question is for our own pipeline only (section 8): **did the white dwarf
of the nova YZ Ret already spin once every 37.69 s before its 2020 eruption?**

**Earlier work.** Archival photographic plates show a significant rise in the years before the eruption in 2 of
22 nova eruptions (Collazzi et al. 2009, arXiv:0909.4289). T Pyx rose by 1.1 mag from 18 days before its 2011
eruption and faded back 4 days before it (Schaefer et al. 2013, arXiv:1109.0065). A Sciscape bundle
(`sci:sha256:7e7510809befbd35539dbfb382c67108e14533279037f5ee7151d17531b9958e`) found no precursor alert in the
public ZTF alert stream in the last 30 days before 22 Galactic novae (median 5-sigma limit 20.0 mag), and no
0.5-mag change in the last year of 10 progenitors (95 % upper limit 31 %); faint progenitors limit its reach. For
the spin question, a precedent exists: the 501.42-s white-dwarf spin of V1674 Her was detected in optical data
before its 2021 eruption (Mroz et al., ATel 14720; Drake et al. 2021, arXiv:2110.14058; also arXiv:2207.00181 and
arXiv:2610.42132).

## 2. Why Gaia DR4

- Gaia DR3 published epoch photometry only for about 12 million variable sources, and only to May 2017. DR4 gives
  epoch photometry (one row per transit of the star across the focal plane; G, BP and RP bands) for all sources,
  to January 2020.
- According to the DR4 draft data model, DR4 also gives photometry for each CCD (charge-coupled device, one
  detector chip of the camera): nine astrometric-field CCDs per transit, about 4.4 s each.
- The Magellanic Clouds are at a known distance. Gaia scanned them often, and novae there have DR3 stars at their
  positions at G 18.7-20.6.

## 3. The AT 2026hnf precursor: what we measured, and its status

This is this project's own analysis of public SPHEREx Level-2 images. It is not yet published in a journal, a
preprint or a Sciscape bundle. It was described on this project's public update page on 28 November 2026, and a
standalone paper will follow. The numbers below are those of our analysis notes. The nova itself was reported to
the Transient Name Server in 2026TNSTR1329 (ASAS-SN discovery report) and classified in 2026TNSCR1348 and
2026TNSCR1378.

- **Detections, days -12 to -4.5 before discovery.** Detector D2 (1.1-1.6 um): 50 +- 4 uJy, z 11.5, above all
  298 null positions. Detector D1 (0.75-1.1 um): 108 +- 16 uJy, z 6.8, above all 293 nulls. An independent check
  with its own photometry and nulls found 52.4 +- 2.9 uJy (z 18.1) and 111 +- 16 uJy (z 6.8).
- **Size.** The excess climbs to about 1.2 mag above the quiescent star at 1.3 um, a brightening of about 3 times
  at nearly constant colour.
- **Start.** A linear ramp model gives an onset at day -11.9 (95 %: -12.8 to -11.3); a ramp with a plateau gives
  -11.1 (95 %: -12.0 to -9.6). The data cannot tell the two models apart, so the onset is between day -12.8 and
  -9.6. The main rise of the nova starts at about day -4.
- **Caveats.** (1) The D2 position test formally failed, by 0.1 in delta chi-squared, under its own pre-declared
  criterion. We report this as a deviation, not a pass; the independent check's photometry puts the excess at the
  nova. (2) The D1 detection rests on few exposures: 5 exposures at 3 epochs in our notes, of which two pointings
  (3 + 1 exposures) carry the signal in the independent check. (3) The colour is not settled: two simultaneous
  colours disagree at about 2 sigma. (4) A blend below 1" is not excluded (a near-infrared survey flags the
  quiescent star as extended). (5) No public optical light curve covers days -14 to -4. (6) A TESS light curve of
  the nova LMCN 2020-11a does not robustly exclude a precursor like this one. (7) A close Galactic precedent
  exists: T Pyx rose by 1.1 mag in V from day -18 and faded back by day -4 before its 2011 eruption.

Our two reference shapes use a peak of 1.25 mag at the onset; this rounds the measured "about 1.2 mag". The
section-A predictions do not depend on this analysis being right.

## 4. Hypotheses

- **H_pre.** A fraction f of novae have an AT 2026hnf-like precursor: a brightening of about 1.25 mag at the
  eruption onset that starts 11-12 days before it. Two reference shapes: M1, a linear ramp in flux from day
  -11.9, and M2, a ramp from day -11.1 that is flat from day -7.5 (Figure 1, top). **Assumption:** the precursor
  has the same size in Gaia G as AT 2026hnf showed at 1.3 um. Figure 2 shows how much smaller a precursor each
  nova can still show.
- **H_var.** The quiescent star of AT 2026hnf (Gaia DR3 4757092686006551552) is strongly variable on long time
  scales, as its DR3 numbers show.
- **H_2016.** The Gaia DR3 mean magnitude of LMCN 2016-04a (G 18.73) includes the eruption of April 2016, and the
  quiescent star is near G 20.5-21. A blend is the alternative.
- **H_spin** (section 8 only). The white dwarf of YZ Ret already rotated at about 37.69 s before its 2020 nova
  (the spin seen after the nova, arXiv:2605.22802). V1674 Her is a precedent for a spin seen before a nova
  (section 1).

## 5. Targets and terms

`files/targets.csv` gives 233 targets, controls and nulls: 227 with their exact Gaia DR3 `source_id` and 6
positions of novae with no DR3 star within 1". Two further spin targets, not yet published in a journal, a preprint or a Sciscape bundle, are withheld from this
public bundle; they will be covered by the binding rule, which will be frozen on 3 December. The copied input files are therefore
curated (section 14). No number of a prediction here uses the withheld rows.

| role | n | use |
|---|---|---|
| nova_prog | 5 | LMCN 2016-04a, LMCN 2018-02a, SMCN 2019-07a, LMCN 2019-11a, SMCN 2016-10a: a DR3 star at the nova position (the "progenitor") |
| nova_flag | 2 rows | LMCN 2015-03a, two DR3 sources (src0 G 16.68, src1 G 18.02): a blend, flag only |
| nova_appear | 6 | LMCN 2017-11a, V3665 Oph, V5857 Sgr, V3662 Oph, V569 Vul, V3664 Oph: listed with no DR3 source within 1" (but see V3664 Oph below) |
| nova_nonblind | 1 | LMCN 2019-07a (DR3 4657903650424803712): time-axis check; its -1.8 d point is public (Gaia19eif) |
| matched_nova | 118 | 10 stars per nova (8 for LMCN 2015-03a), G within 0.3 mag, within about 3' |
| hnf / matched_hnf | 1 / 30 | the quiescent star of AT 2026hnf and its matched stars (G +-0.3, BP-RP +-0.15, within 15') |
| aina_cand / matched_aina | 11 / 20 | DR3 sources within 6" of AT 2026aina, and matched stars; the counterpart is "not identified" |
| spin_target | 5 | YZ Ret (DR3 4731746232846281344), V1674 Her and three intermediate polars (SWIFT J0407.9-7913, IGR J14298-6715, SWIFT J1857.6-0748) |
| spin_control | 9 | known short-period systems; GO pool = AR Sco, V1460 Her, LAMOST J0240+1952, CTCV J2056-3014 |
| spin_control_extra / spin_null | 3 / 22 | reported-only controls / constant stars for the spin false-alarm rate |

**Onsets.** The onset t_on of each nova is the published start date of its eruption. The pipeline's desk step
checked these dates against the literature on 2 December 2026 (`files/inputs/onset_brackets.csv`, with an early
and a late bracket end and the last deep limit before the eruption, all with sources). V3662 Oph moved by 17 days
against the older list and now has no window transit. V3664 Oph is listed as an appearance nova, but its accurate
position is 0.18" from Gaia DR3 4110870983327739008 (G 14.02); its class will be decided before the freeze. A
project decision made after 07:21 UTC on 2 December 2026 lists it as nova_prog in the pipeline's target list (file
time 07:34:02); it has no window transit, so no number here changes.

**Terms.** "The pipeline" is this project's automated analysis code for DR4 novae (in our records, the "dr4nova
lane"). Its rule decides which novae are tested and what counts as a detection. "Checker" and "fixer" rounds are
separate agent sessions that adversarially checked and then repaired the pipeline. The "desk step" is its
literature check of the onset dates. A "dress rehearsal" is a pipeline run on synthetic data in the DR4 format.
"GO" is the pipeline's go/no-go check for the spin search. Paths such as `results/dr4nova/...` are in the
project folder, not in this bundle.

## 6. Definitions used by every prediction

- **DR4 time** is `g_obs_time` in the DR4 field-of-view (FoV) epoch photometry: barycentric Julian date in
  Barycentric Coordinate Time (TCB) minus 2455197.5, in days (DR4 draft data model; DR3 called it
  `g_transit_time`).
- **Epoch.** One row of the DR4 FoV epoch photometry (DataLink `RETRIEVAL_TYPE=EPOCH_PHOTOMETRY`; columns
  `source_id`, `transit_id`, `g_obs_time`, `g_flux`, `g_flux_error`) with a finite `g_obs_time` and a finite
  `g_flux` > 0. No flag cut.
- **Window** W = [t_on - 14, t_on - 1.5] d. **Baseline** = epochs before t_on - 60 d. t_on is `t_on_arch` of
  `files/inputs/onset_brackets.csv` (DR4 time).
- **Mapping.** The DR4 source of a DR3 id is the row of the DR4 table `dr3_neighbourhood` with that
  `dr3_source_id` and the smallest `angular_distance`, if that is at most 300 mas. Otherwise the DR3 id is
  "unmapped".
- **dG** = -2.5 log10(g_flux / F0), with F0 the median baseline `g_flux`; **z** = (g_flux - F0) / (1.4826 x the
  median absolute deviation of the baseline `g_flux`). Negative dG is brighter.
- **V** (variability measure) = sqrt(`phot_g_n_obs`) / `phot_g_mean_flux_over_error` in DR4 `gaia_source`; the
  same quantity as sqrt(n) e_FG / FG in DR3.
- **Column renaming.** If DR4 renames a table or a column one-to-one at release (for example `g_obs_time` becomes
  `g_transit_time`), the renamed item is used and no prediction changes. The scoring script takes
  `--rename logical=released`.
- **Detection model q.** A faint star near Gaia's onboard limit (G about 20.7) gives an epoch at only some
  transits. r = DR3 `phot_g_n_obs` / (9 x the number of predicted DR3-span transits that the scanning law does not
  flag as possibly lost) is its DR3 detection rate. For SMCN 2016-10a only the transits before its eruption count
  (section 7.1). The "possibly lost" flags come from an empirical gap model that a related project built partly
  from the same 12-star DR4 pre-release sample as the fitted attitude (section 14). If all losses are whole transits, the
  per-transit detection probability is q = r; if all are single-CCD losses, q = 1. **P2 uses q = r**, because the
  DR3 data suggest whole-transit losses (next item). At 07:47:13 UTC on 2 December 2026 (date -u), after the 07:22
  UTC review and before any DR4 data, q = r replaced the judgement mixture of the earlier version (q = r 0.6,
  q = (1 + r)/2 0.3, q = 1 0.1); section 7.1 gives the mixture values as a disclosed alternative. Section B (P4,
  P6) keeps that mixture: P4 is log-scored, and q = r alone would give N >= 2 a probability of 0 (section 8.1).
- **Evidence for q = r.** Bright isolated stars lose almost no CCD observations: the 8 matched stars of LMCN
  2015-03a (median G 16.72) have r 0.95-1.05; src0 itself has r = 0.91, probably because of its blend with src1
  at 1.47". Matched stars of the same G in the same fields have similar or lower rates (median r 0.39 near SMCN
  2019-07a, 0.71 near SMCN 2016-10a). The low r = 0.214 of LMCN 2019-11a comes from its 1" blend: its matched
  stars (median G 20.19) have r of about 0.74, so its losses are whole transits. With q = r, SMCN 2016-10a reaches
  25 own time slides (section 8.1) in 0-0.5 % of the draws (`files/nown_mc.json`).

## 7. Section A: campaign predictions, scored from the DR4 tables

"Subj." says if the probability is a judgement: **yes** (subjective, with its reasoning), **partly** (computed,
with a judgement in it), **no** (computed only). Full text, derivation and check of each item: `files/predictions.csv`
and `files/predictions.json` (field `section`). `files/code/score_dr4nova.py` computes each score from DR4 files.

| id | prediction | p | subj. | DR4 check (pass rule) |
|---|---|---|---|---|
| P2a | LMCN 2016-04a progenitor (DR3 4658221615508659712): >= 1 epoch in W = [2295.977, 2308.477] (1 transit predicted, at -11.50 d) | 0.328 | partly | count epochs in W; pass if >= 1; void if unmapped; unscored if the source has no epoch in the supplied files |
| P2b | LMCN 2018-02a (DR3 4658367060267283072): >= 1 epoch in W = [2963.161, 2975.661] (2 predicted, -11.42, -11.24 d; 0.176 d apart, not a FoV pair) | 0.739 | partly | as P2a |
| P2c | SMCN 2019-07a (DR3 4685624636344633728): >= 1 epoch in W = [3457.281, 3469.781] (a FoV pair at -8.14, -8.06 d) | 0.686 | partly | as P2a |
| P2d | LMCN 2019-11a (DR3 4652135578095561728): >= 1 epoch in W = [3585.340, 3597.840] (a pair at -7.93, -7.85 d) | 0.298 | partly | as P2a |
| P2e | SMCN 2016-10a (DR3 4684584914958474112): >= 1 epoch in W = [2459.211, 2471.711] (a pair at -7.30, -7.23 d) | 0.781 | partly | as P2a |
| P2f | LMCN 2015-03a src0 (DR3 4649971533005216896): >= 1 epoch in W = [1885.121, 1897.621] (1 predicted, -6.36 d) | 0.911 | partly | as P2a |
| P7 | At most 2 of the 118 matched stars have a window epoch with dG <= -0.5 and z >= 5 (simple per-epoch statistic) | 0.80 | yes | request all 118; evaluable = >= 10 baseline and >= 1 window epochs; void if fewer than 40 evaluable; pass if <= 2 such stars |
| P12a | AT 2026hnf: DR4 V >= 3 x the median V of its mapped matched stars (30 listed) | 0.90 | partly | DR4 `gaia_source`; void if fewer than 10 mapped matched stars, or if DR4 defines `phot_g_mean_flux_error` without the CCD flux scatter |
| P12b | AT 2026hnf: DR4 V between 0.15 and 0.50 | 0.80 | partly | as P12a, needs only the AT 2026hnf row |
| P13a | LMCN 2016-04a: G of the median baseline `g_flux` (DR4 time < 2249.977) >= 19.9 | 0.75 | yes | G = -2.5 log10(median) + 25.6874; void if unmapped or < 3 baseline epochs |
| P13b | LMCN 2016-04a: DR4 `phot_g_n_obs` <= 0.6 x the median of its mapped matched stars (10 listed) | 0.85 | partly | DR4 `gaia_source`; void if fewer than 5 mapped matched stars |
| P1 | Sampling check: >= 98 % of the DR4 epochs of the 26 anchor sources (5 progenitors, LMCN 2015-03a src0/src1, LMCN 2019-07a, AT 2026hnf, 5 spin targets, 12 per-CCD controls) lie within 0.005 d of a predicted transit of that anchor (`files/inputs/predicted_transits.csv`) | 0.90 | partly | request all 26; pass if the pooled fraction >= 0.98; void if fewer than 20 anchors have epochs |
| P3 | Non-blind time-axis check: LMCN 2019-07a has an epoch within 0.05 d of DR4 time 3492.545 (t_on - 1.806 d) with G = 19.03 +- 0.30 | 0.95 | partly | G = -2.5 log10(g_flux) + 25.6874; void if unmapped; pass if such an epoch exists |

The P2 rule is one-sided: "UNSCORED if the DR4 source has no epoch in the supplied files" can turn a miss into
UNSCORED but never removes a pass. A reader scoring P2 should treat a supplied DataLink EPOCH_PHOTOMETRY reply with
no epoch in W as a miss (Limitations 11).

P1 and P3 test our own sampling model and time axis. Their outcome is nearly certain and known in part (P3).

### 7.1 How each section-A number was derived

- **P2.** The scanning law gives the transits; it does not say if Gaia detected a faint star at each transit.
  The DR3 detection rates r are 0.21-0.67 for the progenitors and 0.91 for LMCN 2015-03a src0
  (`files/window_counts.csv`). For SMCN 2016-10a, r = 193 / (9 x 32) = 0.670 counts only the 32 DR3-span transits
  before its eruption of 9 October 2016. Its DR3 source does not hold the eruption (its DR3 variability is
  ordinary, although 2 transits fall in the 30 days after the eruption), so the 11 later DR3-span transits cannot
  give a quiescent detection. Its 10 matched stars (median G 20.48) agree: their median rate over all 43 transits
  is 0.71. For one transit p = q. For two window transits (a FoV pair 0.074 d apart, or, for LMCN 2018-02a,
  consecutive transits 0.176 d apart) p is the mean of q (one shared draw) and 1 - (1 - q)^2 (independent draws).
  P2b's two transits are not a FoV pair; we treat them like one (conservative); as independent draws P2b would be
  0.86 (0.90 under the old mixture). With q = r, P2a-f are 0.328, 0.739, 0.686, 0.298, 0.781 and 0.911 (the
  table). **Disclosed alternative:** the q mixture of the earlier version gave 0.496, 0.809, 0.772, 0.497, 0.840
  and 0.933 (stated in the `files/predictions.json` written at 07:11:32 UTC, file time; replaced at 07:47:13 UTC on 2
  December 2026, date -u, after the 07:22 UTC review and before any DR4 data). **Lost flags.** If every predicted DR3-span
  transit counts (no "possibly lost" flags), r falls by 7-17 % (to 0.272, 0.578, 0.493, 0.182, 0.580 and 0.812)
  and P2a-f fall by 0.04-0.10 (to 0.272, 0.700, 0.618, 0.256, 0.702 and 0.812; `files/derived_numbers.json`).
  Mapping is not in p: an unmapped DR3 id makes the item void. P2b-P2d use transit times after 2017.4, which come
  from the fitted attitude (section 14).
- **P2a is less certain than its value shows.** Under H_2016 the 115 DR3 observations of LMCN 2016-04a include
  eruption detections, and 16 of the 39 DR3-span transits in the denominator of r come after the eruption. Its
  quiescent rate is then 115 / (9 x 23) = 0.56 less the eruption share, which DR3 values cannot separate: about
  0.2 (many eruption detections) to 0.5 (a few; our judgement). With q = r (one transit, p = q) P2a would then be about 0.2-0.5.
  We keep 0.328.
- **P7.** Synthetic DR4-like data gave 0 of 118 matched-star false positives (pipeline dress rehearsal) and 0 of
  900 red-noise trials. Real data have outliers that the synthetic data lack (light from neighbours at some scan
  angles, cosmic rays). The matched stars were chosen isolated in DR3. Judgement: about 1 expected; P(<= 2) =
  0.80, P(<= 5) = 0.97. From their own DR3 detection rates, about 60 matched stars are expected to be evaluable
  (`files/derived_numbers.json`); the 20 stars of V3662 Oph and V3664 Oph have no window transit.
- **P12.** DR3: V = 0.305 for AT 2026hnf against a median of 0.0555 for its 30 matched stars (5.5 times;
  `files/inputs/dr3_nobs.csv`). DR4 adds 2.6 years of the same star; variability can change (judgement on the
  probabilities). V measures variability only because DR3 derives `phot_g_mean_flux_error` from the scatter of
  the CCD fluxes; P12 assumes that DR4 does the same.
- **P13.** DR3: V = 1.63 for LMCN 2016-04a (matched stars 0.037) and `phot_g_n_obs` 115 (matched median 336).
  This is what a faint star near the onboard limit gives, seen only at some transits, plus a few very bright
  eruption transits. OGLE saw the quiescent star at I = 20.64, V about 20.9 (ATel 9040). A blend would keep the
  median near G 18.7 (judgement 0.25 for that).
- **P1.** The predicted transits come from the scanning-law code of a related project (not in this bundle; only
  its output `predicted_transits.csv` is). Its report: 4756 of 4756 DR3 epoch-photometry G transits of 87 sources
  matched within 60 s, with the FoV agreeing; 1008 of 1008 pre-release DR4 transits of 12 sources matched within
  1 min, partly in-sample after 2017.4; a refit without 4 of those sources matched all 148 of their later
  transits. 0.005 d (432 s) is far below the 0.074-d FoV spacing. The 0.10 left is judgement: a different time
  definition of `g_obs_time` or a gap-model error.
- **P3.** The public Gaia Science Alerts light curve of Gaia19eif (LMCN 2019-07a) shows G 19.03 at -1.8 d; the
  scanning law puts a transit at -1.806 d. The value is in project notes last modified 1 December 2026 19:42:56
  UTC (file time); the project fetched the Gaia Science Alerts list on 21 November 2026 (file time 10:54:07 UTC).

## 8. Section B: forecasts of our own pipeline's outputs (not campaign predictions)

These items forecast what our pipeline will output when it runs on DR4 data. Its rule will be frozen on 3
December 2026, after the release and after a check of the released DR4 data model, before the pipeline reads any DR4
epoch. Readers cannot verify that order. Changes from the draft are possible, so a stranger cannot score these
items from the DR4 tables and this bundle alone. The draft rule and the pipeline's analysis code (curated as
described in section 13; two scanning-law wrapper modules are hashed but not copied) are in
`files/draft_snapshot/` as transparency material only. The pipeline fetches DR4 data only in a
granted time window on 3 December or later, and the project's own checks rate "not run" as likely. If the
pipeline does not run on DR4 data, all section-B items are void (the scoring script reports them as UNSCORED). We will report their outcomes with the frozen
rule, which lists every change from the draft with its reason.

| id | forecast | number | subj. | pipeline output (rule) |
|---|---|---|---|---|
| P4 | Size N of the set of nova_prog novae that the pipeline can test | N=0: 0.318, N=1: 0.505, N=2: 0.107, N>=3: 0.021, analysis stopped: 0.05 (mean N 0.78) | yes | `summary.json` `precursor.prog.N`; "analysis stopped" if the time-axis check fails; log score |
| P6 | At least one nova in N gets the verdict "detected" | 0.14 | yes | `precursor.prog.k` >= 1; not passed if the analysis stops |
| P8 | GO: the pipeline recovers >= 3 of the 4 short-period controls | 0.52 | yes | `controls_go.json` `go`; NO-GO if DR4 has no per-CCD photometry for them |
| P9 | If GO passes and YZ Ret is not detected: its 90 % amplitude limit is 0.015-0.035 (fractional semi-amplitude in per-CCD G flux, 37.6159-37.7667 s) | 0.80 | partly | `spin_results.csv` YZ Ret `amp_limit_90`; void under NO-GO or if YZ Ret is detected |
| P10 | The pipeline claims a pre-nova spin of YZ Ret (all criteria and GO) | 0.07 | yes | `detected` = True and `go` = true; not passed under NO-GO |
| P11 | The pipeline reports a periodic status for AT 2026hnf in 0.05-10 d | 0.08 | yes | `hnf_aina.json` `period.status` starts with "periodic" |

The scoring script uses pipeline outputs only if `summary.json` says `"draft": false`; that flag also gates P11,
because `hnf_aina.json` carries no draft flag.

### 8.1 How each section-B number was derived

- **P4.** Only SMCN 2019-07a, LMCN 2019-11a and SMCN 2016-10a can enter N. LMCN 2016-04a and LMCN 2018-02a have
  their window transits before the reference-shape onsets (Figure 2: M1 would need 3.2 and 2.7 mag there; M2
  cannot reach them). LMCN 2015-03a has 5 baseline transits (fewer than 10). For each nova, P(in N) = P(window
  epoch and >= 25 own time slides) x P(eruption recovered) x P(own-variability completeness >= 0.8) x P(DR4
  mapping). `files/code/nown_mc.py` gives the first factor: it runs the pipeline's own-slide function on the
  predicted transits, thinned with q (200 draws, independent and pair-correlated; `files/nown_mc.json`). On all
  predicted transits the three novae have 65, 72 and 26 own slides; without the transits flagged as possibly lost
  (flags from a gap model built partly from the pre-release sample; section 14) they have 59, 66 and 24. The rule needs 25, so SMCN 2016-10a enters N only if almost no transit is lost. With
  q = r it never does (median 17-18 own slides); with q = (1 + r)/2 it does in 12 % of the draws (median 22); with
  q = 1 it always does. The other factors are judgement (`files/derived_numbers.json`). The "var" factor also
  stands for the pipeline's other completeness tests (injections into the matched stars, and one injection into
  the progenitor's own light curve at t_on); for SMCN 2019-07a, M1 passes the -0.5 mag cut by only 0.07 mag
  (section 8.2). P(in N) = 0.623, 0.107 and 0.092. The product is multiplied by 0.95, the chance
  that the time-axis check passes; if it fails, the precursor analysis stops. We take 0.95 equal to P3; the
  pipeline's check uses dG relative to the baseline median, not the absolute G of P3, so the two can differ. N is 0 or 1 with probability
  0.95 for q = r, 0.74 for q = (1 + r)/2 and 0.30 for q = 1; the mixture gives 0.82. Section B keeps the q mixture
  although P2 uses q = r: P4 is log-scored, and with q = r alone only SMCN 2019-07a can enter N, so N >= 2 would get
  probability 0 (q = r alone: N=0 0.425, N=1 0.525, analysis stopped 0.05). In each case the analysis
  stops with probability 0.05. SMCN 2019-07a keeps 2 window transits at all three onsets of its bracket; a new onset outside the
  bracket can change N. If N = 1 and k = 0, the 90 % upper limit on f is 0.90; if N = 2 and k = 0, it is 0.68.
- **P6.** Prior f = 0.15 (judgement: one case, AT 2026hnf, from our own analysis, not yet published in a journal,
  a preprint or a Sciscape bundle; T Pyx had a similar optical rise before its 2011 eruption, arXiv:1109.0065; old
  plates show a rise in the years before 2 of 22 nova eruptions, arXiv:0909.4289). The ZTF Sciscape bundle of
  section 1 found no precursor alert before 22 Galactic novae; its faint progenitors limit its reach, so we kept
  f. With f = 0.05, P6 would be 0.055 (`files/derived_numbers.json`). A precursor makes the star 0.6-1.1 mag brighter in the window, so a window epoch is then
  nearly certain (0.95). P(in N | precursor) = 0.77, 0.13 and 0.09 for the three novae; P(detected | precursor,
  in N) = 0.9. P6 = 0.95 x [1 - product of (1 - f x 0.9 x P(in N | precursor))] + 0.017 x E[N], where 0.017 per
  nova is the upper end of the dwarf-nova false-detection rate (0-1.7 %) in the pipeline checker's simulations.
  OGLE saw the SMCN 2016-10a progenitor at its quiescent level (I = 20.84) 3.05 days before the eruption
  (`files/inputs/onset_brackets.csv`), which already argues against an AT 2026hnf-like precursor there. We did
  not lower its factor for this; doing so would lower P6 by 0.01 at most.
- **P8.** Pipeline rehearsals with synthetic flicker: 2 of 4 controls recovered at 2-10 % flicker, 3 of 4 at
  1-3 %. Validation (2 cases x 20 trials per control): AR Sco 10 % 40/40, LAMOST J0240 2 % 40/40, V1460 Her 1 %
  36/40, CTCV J2056 1.5 % 33/40, flicker only 0/160 (`files/inputs/validation/validate_spin_go.log`). The real
  pulse amplitudes and flicker per CCD in G are unknown. Judgement per control: AR Sco 0.90, LAMOST 0.75, V1460
  Her 0.50, CTCV 0.50, each x 0.95 for the per-CCD data being there; P(>= 3 of 4) = 0.52. Conditional: if the
  controls' per-CCD flicker is at most 3 % rms, P(GO) >= 0.75; if it is 3-10 %, P(GO) <= 0.3.
- **P9.** Validation on YZ Ret's 84 predicted transits (`files/inputs/validation/validate_spin_yzret.log`): 0 of
  40 detected with no signal and 0 of 120 with flicker only; 5 of 40 at 1 %; 40 of 40 at 3 % (also with 5 %
  flicker). The 50 % point is between 1 % and 3 % (about 1.5-2 %, by interpolation). Rehearsal 90 % limits: 2 %
  (white noise) and 3 % (9.3 % flicker).
- **P10.** Judgement on the pre-nova pulse semi-amplitude in G: P(>= 3 %) = 0.08, P(1.5-3 %) = 0.07, otherwise
  below 1.5 % (optical spin pulses of fast-rotating white dwarfs in accreting binaries are mostly well below a few
  per cent). Detection given the amplitude: 0.95, 0.5, 0.02 (from P9). So P(all criteria pass) = 0.13, and with
  P(GO) = 0.52, P10 = 0.07.
- **P11.** AT 2026hnf is strongly variable in DR3 (V = 0.305; matched stars 0.055). The pipeline checker found 0
  false periodic claims in 140 aperiodic red-noise light curves, and recovered a 0.205-d test orbit of 8-30 %
  amplitude in 0 of 87 trials under 30 % red noise (30 of 30 without it). So a claim needs a large periodic
  signal, such as deep eclipses (judgement 0.08). The 0.205 d is an injected test period, not a measured one.

### 8.2 Sensitivity statement (not a prediction; replaces the withdrawn P5)

For SMCN 2019-07a, an M2-like precursor gives a noise-free window dG of -1.110 and -1.128 at its two predicted
window transits; M1 gives -0.566 and -0.575, just past the -0.5 cut (`files/template_window_dG.csv`). The
pipeline's simulations detected a constant star plus M2 in 300 of 300 trials for SMCN 2019-07a and LMCN 2019-11a
(`files/inputs/validation/validate_precursor.json`). The pipeline checker's round-1 check (its own statistic, a
constant star, the predicted sampling, 200 trials; project notes, not in this bundle) gave completeness 0.99 (M1)
and 1.0 (M2) for SMCN 2019-07a. These numbers ignore the censoring by the onboard detection limit.

## 9. Nulls and false-positive expectations

- **Precursor rule on non-precursor stars.** Pipeline simulations on the predicted sampling: red-noise
  progenitors (12.6 %) 0 of 900 "detected"; dwarf-nova progenitors without a precursor 2 of 300 (SMCN 2019-07a),
  0 of 300 (LMCN 2019-11a), 0 of 300 (SMCN 2016-10a). The pipeline checker found 0-0.7 % per nova for rarer,
  shorter outbursts, 0.3-1.7 % for 5-day outbursts every 150 d, and up to 1.7 % for SMCN 2016-10a if the
  own-slide minimum were 20.
- **Matched stars (P7).** About 1 candidate expected from real-data outliers with the simple statistic.
- **Spin.** For YZ Ret: white noise 0 of 40, flicker only 0 of 120; for the GO controls, flicker only 0 of 160.
- **AT 2026hnf period.** 0 of 140 false periodic claims on seven aperiodic red-noise models (pipeline checker).

## 10. What is not predicted

- **The fraction f itself.** N is too small for a useful limit. We give P(k >= 1) only (P6).
- **Appearance novae** (no DR3 star). By a project decision made no later than 05:04:46 UTC on 2 December 2026,
  they give detections only and no limit. Their test is still being revised (section 13). V3662 Oph and V3664 Oph
  have no window transit; at t_on, V3665 Oph and V5857 Sgr have window transits only before the reference-shape
  onsets.
- **AT 2026aina.** The counterpart is "not identified" (no sub-arcsecond position is published;
  `files/inputs/aina_counterpart_status.json`), so no claim is made for it.
- **The other spin targets** (V1674 Her, SWIFT J0407.9-7913, IGR J14298-6715, SWIFT J1857.6-0748). Their period
  windows are in `files/inputs/spin_windows.csv`; we did not compute their sensitivity, so we give no number.
- **XP epoch colours.** No number.

## 11. Limitations

1. Section-B items depend on a rule that will be frozen after the release. Only the draft rule (section 13) was fixed before
   it, and the pipeline may not run on DR4 at all.
2. The precursor shapes come from one nova, AT 2026hnf, in our own analysis (section 3; not yet published in a
   journal, a preprint or a Sciscape bundle), and assume
   the same size in Gaia G as at 1.3 um.
3. The detection model q is uncertain. P2 uses q = r, which the DR3 data favour (section 6); with the earlier q
   mixture P2a-f would be 0.02 to 0.20 higher. P4 and P6 keep the mixture (judgement weights); with q = r, SMCN
   2016-10a almost never enters N.
4. P2a: under H_2016 the DR3 detection rate of LMCN 2016-04a includes eruption detections, and P2a could be
   0.2-0.5 instead of 0.328 (section 7.1).
5. The scanning-law code is not in this bundle; only its output is. After 2017.4 it uses an attitude fitted to
   ESA's public pre-release DR4 astrometry of 12 other stars, and its possibly-lost flags come from a gap model
   built partly from the same sample (section 14).
6. We tested the scoring script only on synthetic DR4-format files.
7. Most probabilities include judgement; the tables say which.
8. DR4 may change its data model beyond one-to-one renames. Then some checks need a reader.
9. Reviews before signing were made by AI agents run by the same operator with the same model: this is not
   external peer review.
10. The onset dates come from the literature; a later revision outside a nova's bracket can change its window.
11. The P2 rule is one-sided: "UNSCORED if the DR4 source has no epoch in the supplied files" can turn a miss into
    UNSCORED but never removes a pass. The scoring script is unchanged and reports UNSCORED when a supplied reply
    has no epoch at all. A reader scoring P2 should treat a supplied DataLink EPOCH_PHOTOMETRY reply with no epoch
    in W as a miss.

## 12. Figures

- `files/fig1_sampling.png`: top, the two reference shapes; bottom, the transits that the scanning law predicts
  for each nova from 20 days before to 5 days after its onset, with the precursor window and the onset bracket.
- `files/fig2_reach.png`: the smallest peak precursor that makes one predicted window transit 0.5 mag brighter
  than normal, for both reference shapes, without noise.

## 13. Draft rule and code: snapshot (DRAFT, not the binding rule)

The pipeline rule is not frozen yet. `files/draft_snapshot/` holds a copy of the draft rule (`rule_draft.json`,
from `results/dr4nova/rule_draft.json`) and of the pipeline's analysis code (`code/`: all 26
pipeline modules of `code/dr4nova/`, including `analyze.py`, `dm_map.py`, `precursor.py`, `sim.py` and `period.py`,
and the mock DR4 server `tests/dr4mock.py` that `rehearsal.py` imports). It is labelled **DRAFT** and is
transparency material only. `files/draft_snapshot/code_sha256.txt` gives the sha256 of every original file at the
snapshot, the sha256 of each curated copy, and what changed.

- **Snapshot time.** The first sha256 read of the original files was at 07:09:50 UTC on 2 December 2026 (date -u).
  The copies were made after it. A second read at 07:11:32 UTC gave identical values.
- **Fix-round state at the snapshot** (pipeline progress-log stamps, UTC): fixer round 3 was done at 07:00:40 (it
  fixed the two blocking items of check round 3, both in the appearance test); check round 4 started at 07:01:25
  and was running. Its verdict was not known at the snapshot.
- **Curated copies.** 19 of the 28 copied files differ from their originals, in three ways only. Every mention of
  the two withheld spin targets is removed (names, DR3 ids, periods, and a count that includes them; the C2 id
  count "8-9 ids" in `rule_draft.json` still includes them). Private paths in comments, usage lines and defaults
  are replaced by placeholders or by the same path relative to the file. Since 07:50:21 UTC (file times of the
  edited copies), the name of a related project and the internal name of this project are replaced by "a related
  project" and "this project" in comments, docstrings, messages and rule notes. Three internal search labels of
  the project intermediate polars in `build_targets.py` are replaced by "internal search". Since 08:13:14 UTC (date
  -u), the two User-Agent strings (`dl_client.py`, `dr3q.py`) no longer contain the internal project name; they
  identify the client to a server and change no analysis. Code tokens that contain that name (one helper-function
  name and its parameter, and one path constant, all in `gates.py`) are unchanged. Five mentions of the related
  project's short name were missed and remain unchanged, two of them wrapped across a line: `dl_client.py`:53-54,
  `dm_check.py`:10-11, 17 and 140, and `dm_map.py`:16. Three comments that mark the withheld rows
  (`build_targets.py`:60, `make_rule.py`:385, `validate_spin.py`:100) still call the two withheld spin targets
  "undisclosed"; section 5 gives their status. These copies were not edited again. No other text or code is
  changed.
- **Not copied.** `predict_transits.py` imports two small modules of this project, `scanlaw.py` and `timecal.py`,
  which wrap the scanning-law code of a related project. They contain timing values derived from the pre-release
  DR4 sample, so they stay out of this bundle; `code_sha256.txt` lists their sha256.

**The binding rule will be frozen on 3 December 2026, after the DR4 data-model check and before the pipeline's
first DR4 epoch read. Every change from this snapshot will be listed with its reason at that time.**

Project decisions made no later than 05:04:46 UTC on 2 December 2026 (the start stamp of fixer round 2 in the
pipeline's progress log; some project files label them with an estimated "05:06 UTC"): the GO check gates only
the spin analysis (`go.scope = "spin_only"`); GO needs at least 3 of 4 controls; the minimum number of own time
slides stays 25 (the decision text says this puts SMCN 2016-10a outside N, on its 24 own slides without the
possibly lost transits; on all predicted transits it has 26, section 8.1); appearance novae give detections only
and no limit; the rule will be frozen on 3 December before the first DR4 epoch read, after the DR4 data-model check.

Fix-round state when this text was written (pipeline progress-log stamps, UTC, 2 December 2026): check round 1
from 02:17:13 to 03:11:00; fixer round 1 from 03:12:05 to 04:27:58; check round 2 from 04:28:36 to 05:01:24
(2 blocking items in the appearance test and 15 nonblocking items); fixer round 2 from 05:04:46 to 06:02:31;
check round 3 from 06:03:10 to 06:20:40 ("not ready": 2 blocking items, both in the appearance test, and 15
nonblocking items); fixer round 3 from 06:21:33 to 07:00:40; check round 4 started at 07:01:25. The section-A
predictions do not use the appearance test.

## 14. Data provenance

Every input comes from a file of this project that existed before this bundle. "Copy" means a byte copy.
"Curated" means that rows naming the two withheld spin targets (and their two null stars) were removed, and for
`targets.csv` that internal project code names in the note column were replaced by plain words. Times are file
modification times (`date -u -r`).

| bundle file | source (project folder) | bundle sha256 | source sha256 | source modified (UTC, 2 Dec 2026) |
|---|---|---|---|---|
| `files/inputs/targets.csv` | `results/dr4nova/targets.csv` (curated: 4 rows withheld; notes) | `b8fe4fd095d927e6644124889c938be8c96b07b2feaf1bc62aee5da2f51c0480` | `7d3a0e0adc4358000d84e6f86478f830d80a3ae235877df55d8e772b19284716` | 00:33:10 |
| `files/inputs/predicted_transits.csv` | `results/dr4nova/predicted_transits.csv` (curated: 198 rows withheld) | `6274eb76a508478b8d3dff15d350399a6833be95b5511bb5f485ac4d9e98802a` | `4709c4b13e4bd8be3b2016d3468206819d9ebe813db25213193049a80db6709a` | 00:37:49 |
| `files/inputs/spin_windows.csv` | `results/dr4nova/spin_windows.csv` (curated: 2 rows withheld) | `872ba9a29fdac5de7e61c3e66376e872afdb68f48eb0f7cd4168af2d12515f2e` | `f123915374eef65cca049a30fea4fc33edbec236c41af1e137c226098e421681` | 00:27:44 |
| `files/inputs/dr3_query_log.csv` | `results/dr4nova/dr3_query_log.csv` (curated: 16 of 157 rows withheld: 14 cone queries centred within 1 deg of the two withheld targets and 2 look-ups of their DR3 ids) | `9e36bde5ae52f8169316c4bfb26f8383f631701c016333314db8a22e57ea636f` | `e2138a7054b584491fa9f0c374ae3a02f4a2eca894c24645ba98e6a86c02d465` | 00:33:10 |
| `files/inputs/onset_brackets.csv` | `results/dr4nova/onset_brackets.csv` (copy) | same | `7599b8c4f89880fbc521d17fe6cd43f3c8a15c460b26b15acab9a2021c12de89` | 05:31:20 |
| `files/inputs/window_coverage_desk_onsets.csv` | `results/dr4nova/lit/desk/window_coverage_desk_onsets.csv` (copy) | same | `e2cd2e7d20d42ce1bbdb5031ad73436cde34905899ff807927e5cf8227759c85` | 05:31:38 |
| `files/inputs/aina_counterpart_status.json` | `results/dr4nova/aina_counterpart.json` (curated: status, reason, positions and sources verbatim; the estimated decision-time label replaced by the verified one) | `4961d7d7fcd46c63c9f4ced886d529c94df2d617fd3086c6fbaeebb6dcb0d0da` | `39fbd1fbaf34833576b5dc84d236fc3a11bf4929231611d379b23091b044b3e1` | 05:32:16 |
| `files/inputs/validation/validate_spin_yzret.log` | `results/dr4nova/validation/` (copy) | same | `3a2bd00f87fab5d0e7f45e7eccf679441c52448fc4514600716b4ee4f5f1f3b8` | 03:32:46 |
| `files/inputs/validation/validate_spin_go.log` | `results/dr4nova/validation/` (copy) | same | `a8ca859c9580df44b1738fe6b5e4912b4824365fdc7595c7c37218abeb9ffa5c` | 03:37:06 |
| `files/inputs/validation/validate_precursor.json` | `results/dr4nova/validation/` (copy) | same | `03459551429d556e5d7fbf26fb09aacfd87bc43a863a7a323ec47c170e417496` | 04:09:08 |

- **Gaia DR3 numbers** (`files/inputs/dr3_nobs.csv`, sha256
  `74d09f7db10ed8bb4546d3fbe794b33be8ff932afe2868fdc2d18aff75ea17fb`): `Gmag`, `FG`, `e_FG`, `o_Gmag`
  (= `phot_g_n_obs`), `NAL`, `VarFlag` of the Gaia DR3 main table (VizieR I/355/gaiadr3, CfA mirror) for the 227
  DR3 ids of `files/targets.csv`. `files/code/extract_dr3_nobs.py` extracts them from the pipeline's cached
  replies to VizieR queries made between 00:13:06 and 00:33:10 UTC on 2 December 2026; it reproduces this file
  byte for byte from the cache and the curated `targets.csv`. `files/inputs/dr3_query_log.csv` lists each query
  URL and reply sha256.
- **Scanning law.** `predicted_transits.csv` is the output of the pipeline's `predict_transits.py`, which calls the
  scanning-law code of a related project, read only. That code (not in this bundle) uses ESA's commanded scan
  law up to 2017-05-28. After that it uses an attitude fitted to ESA's public Gaia DR4 pre-release of epoch
  astrometry of 12 other stars (June 2026; release tag "Gaia DR4_RC3";
  https://www.cosmos.esa.int/web/gaia/dr4-prerelease; URL and content as saved by a related project on 20 November
  2026; we did not request the URL on 2 December 2026). That pre-release came before the DR4 release of 2 December, and no value from it is in this
  bundle. The fit is partly in-sample; a refit without 4 of the 12 stars matched all 148 of
  their later transits within 1 min. P2b-P2d, P3 and the SMCN 2019-07a and LMCN 2019-11a parts of P4 use this
  fitted attitude. The flags that mark a predicted transit as possibly lost come from an empirical gap model that
  the related project built partly from the same 12-star sample. They set the denominator of the DR3 detection rate r of
  all six P2 items (section 6), the own-slide counts without lost transits (59, 66 and 24; section 8.1) and the
  open circles of Figure 1. Counting every predicted transit instead lowers r by 7-17 % and P2a-f by 0.04-0.10
  (section 7.1). The window counts here, at t_on and at both bracket ends, agree with the desk step's
  independent recount (`files/inputs/window_coverage_desk_onsets.csv`) for all 13 novae.
- **Gaia Science Alerts.** Two public alert values are used: the Gaia19eif point (G 19.03 at -1.8 d) in P3, and the
  Gaia "last non-detection" of AT 2019owg (2019-08-15 17:26:52 UT) as the early bracket end of V569 Vul. The
  Gaia19eif value is in project notes last modified 1 December 2026 19:42:56 UTC (file time); the project fetched
  the Gaia Science Alerts list on 21 November 2026 (file time 10:54:07 UTC) and wrote its per-alert light-curve
  summary, which includes Gaia19eif, at 12:06:11 UTC that day (file time). The second
  comes from the TNS page of AT 2019owg, which the desk step fetched at 05:16:30 UTC on 2 December 2026. The
  scanning law predicts no transit of that position between 2019-08-09 and 2019-08-24, so that bracket end is
  unverified. No section-A item uses V569 Vul.
- **Onsets** come from ATels, CBETs, CBAT TOCP, TNS, ASAS-SN, OGLE and published papers, as listed per nova in
  `files/inputs/onset_brackets.csv`. The onset source of all 8 Magellanic Cloud novae there includes the nova
  censuses of Shafter (2026): the LMC (arXiv:2607.23849) and the SMC (arXiv:2611.11664).
- **DR4 column names** are those of the DR4 draft data model, as mapped in the pipeline's `code/dr4nova/dm_map.py`
  (in the draft snapshot). That data model is "Gaia DR4: preliminary catalogue data model" (ESA Gaia CU9, issue D,
  20 May 2026, marked as a draft). A related project's notes record it as linked from the same pre-release page;
  URL and content as saved by a related project on 20 November 2026; we did not request the URL on 2 December 2026.

## 15. How to score the predictions after the release

1. Get the DR4 FoV epoch photometry (DataLink `RETRIEVAL_TYPE=EPOCH_PHOTOMETRY`) for the mapped DR4 sources of all
   ids in `files/targets.csv` with roles nova_prog, nova_flag, nova_nonblind, matched_nova, hnf and the P1 anchors,
   and the DR4 TAP tables `dr3_neighbourhood` (for the DR3 ids) and `gaia_source` (for the mapped ids), as CSV
   (FORMAT=csv, or VOTable with astropy installed). Without astropy the script stops on a binary VOTable, and it
   stops if `--fov` is given but no epoch is read; it never scores such a file as empty.
2. Run, from `files/code/`:

   ```sh
   python3 -I score_dr4nova.py --fov EPOCH_FILES... --map dr3_neighbourhood.csv \
       --gaia-source gaia_source.csv --out scores.json
   ```

   This computes every section-A item (P1-P3, P7, P12, P13) from the DR4 files alone, with the void rules above.
   Binary items get the Brier score and the log score. Section-B items need `--lane-results PIPELINE_OUTPUT_DIR`
   (and `--no-ccd-photometry` if DR4 has no per-CCD photometry for the controls); the script refuses outputs whose
   `summary.json` does not say `"draft": false`. P4 gets the log score of the observed N or "analysis stopped".
3. If a column is renamed one-to-one at release, add `--rename logical=released`. It applies to the epoch files
   and to the `dr3_neighbourhood` and `gaia_source` CSVs alike; nothing else changes.
4. One void rule needs a reader: P12a and P12b are void if the DR4 documentation defines
   `phot_g_mean_flux_error` without the scatter of the CCD fluxes.

**Test.** We ran the script only on the pipeline's synthetic DR4-draft mock files (dress rehearsal 3), on
hand-made output folders for the stop, missing-output, NO-GO, no-CCD and draft cases, on a binary VOTable and an
empty epoch file, and on renamed copies of the mock files (`files/mock_test/`, with the sha256 of each mock
input). The mock data contain injected signals, so these scores mean nothing about DR4. After the P2 and scorer
changes of the third revision, the test was re-run (`files/mock_test/how_run.txt`): every outcome is unchanged;
only the P2 probabilities and their scores changed. A new edge case checks that a mapped id with no epochs gives
UNSCORED.

**Reproduce the numbers** (tested with Python 3.12.3, numpy 1.26.4, pandas 2.1.4, matplotlib 3.6.3). The first
`derive_predictions.py` call also reads `files/nown_mc.json`, which the bundle ships; in a copy without that file it
stops with FileNotFoundError. The later calls use the `nown_mc.json` that `nown_mc.py` writes.

```sh
cd files/code
python3 -I derive_predictions.py     # window tables and r (nown_mc.py reads r from window_counts.csv)
python3 -I nown_mc.py ../draft_snapshot/code   # own-slide Monte Carlo (needs the pipeline module precursor.py)
python3 -I derive_predictions.py     # forecast numbers with the new nown_mc.json
python3 -I write_predictions.py      # predictions.csv / predictions.json
python3 -I make_targets_table.py     # targets.csv
python3 -I make_figures.py           # fig1_sampling.png, fig2_reach.png
```

`files/nown_mc.json` records the sha256 of the `precursor.py` used: `fadbbc32...6426`, the byte copy in
`files/draft_snapshot/code/`. A run with the same input and the pipeline's own `precursor.py` (the same version)
gave an identical `nown_mc.json`. An earlier version (`8e2b50b2...6ef1`) gave identical results for SMCN 2019-07a
and LMCN 2019-11a, whose r did not change.

## 16. Files

| file | content |
|---|---|
| `files/predictions.csv`, `files/predictions.json` | P1-P13 (P5 withdrawn): section, statement, probability, kind, subjective flag, derivation, DR4 check; definitions |
| `files/targets.csv` | 233 targets, controls and nulls: exact Gaia DR3 source_id, role, position, DR3 G |
| `files/window_counts.csv` | per nova: t_on, window in DR4 time, predicted window transits at t_on and both bracket ends, baseline and post-onset counts, DR3 detection rate r |
| `files/window_transits.csv` | each predicted transit from -60 to +30 d around each onset: DR4 time, UTC, FoV, scan angle, lost flag, window flags |
| `files/template_window_dG.csv` | noise-free M1/M2 dG at each predicted window transit |
| `files/nown_mc.json` | own-slide Monte Carlo per nova and detection model |
| `files/derived_numbers.json` | intermediate numbers and the judgement factors of P2, P4, P6, P8, P10 |
| `files/code/` | `derive_predictions.py`, `write_predictions.py`, `nown_mc.py`, `make_targets_table.py`, `make_figures.py`, `extract_dr3_nobs.py`, `score_dr4nova.py`, `make_mock_gaia_source.py` |
| `files/inputs/` | copies and curated copies of the project inputs (section 14) |
| `files/mock_test/` | scoring-script test on synthetic mock data only |
| `files/draft_snapshot/` | DRAFT rule and pipeline code at 07:09-07:11 UTC, with `code_sha256.txt` (section 13) |
| `files/fig1_sampling.png`, `files/fig2_reach.png` | figures |
| `files/sciscape/agents.json` | the research tool and model used |

## 17. Times

All times are UTC on 2 December 2026 and come from `date -u`, file modification times, or progress-log stamps.
The bundle build started at 05:39:05 (progress-log stamp). The inputs were first copied at 05:45:00, the DR3
numbers first extracted at 05:45:17, the spin windows first copied at 05:53:14, and the curated AT 2026aina
status file was written at 05:56:55. An early review read the version of 06:02 UTC. A first revision started at
06:25:39; the curated input copies were written at 06:29:27 (`targets.csv` again at 06:30:15). A last check before
signing ran from 06:41:12 to 06:58:56 (progress-log stamps). A second revision started at 06:59:43 (date -u): the
curated DR3 query log was rewritten at 07:01:17, the scoring script last changed at 07:02:50, the draft snapshot
was taken between 07:09:50 and 07:11:32, and the predictions were written at 07:11:32 (file times). A delta
review read the version of 07:22 UTC. A third revision started at 07:42:22 (progress-log stamp); its changes and
times are in section 18. A check from 07:59 to 08:10 (progress-log stamps) led to the text fixes listed last in
section 18. The last edit of this text was made after 08:15:03 (date -u read just before it). The FreeTSA timestamp added at signing is
the authoritative time of the whole bundle; it must be before the DR4 release on 2 December 2026 for these
predictions to count.

## 18. Changes after the 06:02 UTC early review

- Title and abstract now lead with the section-A predictions; the N forecast is no longer the headline.
- P4, P6 and P8-P11 moved to section B, "Forecasts of our own pipeline's outputs (not campaign predictions)". The
  claim that anyone can score them with the same frozen rule is removed.
- P5 withdrawn; replaced by a sensitivity statement (section 8.2).
- The detection model now weights three values of q (section 6). P2 changed from 0.33/0.74/0.69/0.30/0.62/0.91
  to 0.50/0.81/0.77/0.50/0.73/0.93 (P2e changed again later; see the next list). P2 is void if the DR3 id is
  unmapped.
- n_own is now simulated on all predicted transits (`nown_mc.py`); SMCN 2016-10a can enter N. P4 changed from
  N=0 0.46 / N=1 0.45 / N=2 0.036 to 0.32 / 0.51 / 0.10 (N>=3 0.02, stop 0.05). P6 changed from 0.07 to 0.13 (the
  window epoch is near-certain if a precursor is present). Both changed again later (next list).
- P1: 26 anchors (was 28; the two withheld spin targets removed), void below 20 anchors with epochs (was: at
  least 5). P7 needs 40 evaluable stars. P3 and P13a are void if the DR3 id is unmapped; P13a is also void with
  fewer than 3 baseline epochs. P12b needs only AT 2026hnf; P13b needs 5 mapped matched stars.
- Scoring script: all section-B items need `"draft": false` in `summary.json` (the P11 guard bug is fixed);
  defined outcomes for a stopped analysis, NO-GO and missing per-CCD photometry; void results for unmapped ids.
- Disclosed: the fitted post-2017.4 scanning-law attitude and its pre-release DR4 data; the Gaia Science Alerts
  values; the AT 2026hnf precursor as our own analysis (not yet published in a journal, a preprint or a Sciscape
  bundle) with its caveats and the G-band assumption.
  The TESS statement about LMCN 2020-11a is corrected.
- Shipped the DR3 query log and the desk recount; the scanning-law code is not shipped and is described as such.
- Added the Terms paragraph, a Limitations section and plain-language definitions; captions say "predicted
  transits".
- Two spin targets withheld (section 5); target count 233.

**Changes after the last check before signing** (an adversarial check of the revised bundle, 06:41-06:59 UTC,
progress-log stamps):

- The DR3 query log copy no longer holds 9 isolation queries near the two withheld targets (16 of 157 rows are now
  withheld; section 14).
- SMCN 2016-10a: r now counts only the DR3-span transits before its eruption (0.499 -> 0.670; section 7.1). P2e
  changed from 0.727 to 0.840. P4 changed from N=0 0.322 / N=1 0.513 / N=2 0.097 / N>=3 0.017 to 0.318 / 0.505 /
  0.107 / 0.021 (stop 0.05; mean N 0.76 -> 0.78); P(N <= 1) from 0.84 to 0.82; P6 from 0.13 to 0.14. The matched
  stars keep the whole DR3 span in the P7 count of evaluable stars (60).
- Abstract: the statement about DR4 data now says that we used no data from this release, and it discloses the
  pre-release positions used by the scanning-law model; P13 is stated as our belief with an unconditional
  probability.
- Scoring script: it stops on a binary VOTable without astropy and on an epoch input with no epoch, instead of
  scoring empty data; `--rename` also applies to the `dr3_neighbourhood` and `gaia_source` CSVs; P4 and P6 are
  "analysis stopped" only when `summary.json` says that the time-axis check failed, and UNSCORED when the output
  is incomplete in another way.
- Added the evidence that favours q near r (section 6, Limitations 3), the P2a caveat (section 7.1, Limitations
  4), the Gaia Science Alerts file times, the OGLE limit of SMCN 2016-10a (P6), and corrected the source of the
  0.99/1.0 completeness (section 8.2) and the D1 exposure count (section 3).
- Added the DRAFT snapshot of the rule and the pipeline code with its sha256 list (section 13).
- 07:20:38 UTC (main session, after the final check): sci.json abstract, "We used no data from this release" now begins "Apart from the scanning-law fit below"; README section 8.1, P(in N) of SMCN 2016-10a written as 0.092 (0.0925 in `files/derived_numbers.json`), as in `files/predictions.json`.

**Changes after the 07:22 UTC delta review.** The reviewers of the 06:02 UTC early review were four AI agents
(Claude Code), and those of the 07:22 UTC delta review were three; all were run by a separate session on the same
machine for the same operator. This is not external peer review. Times are from date -u or file times (UTC, 2
December 2026).

- 07:46:43 (file time of `files/derived_numbers.json`) and 07:47:13 (date -u, `files/predictions.json`): P2 now
  uses q = r (main-session decision): P2a-f 0.496/0.809/0.772/0.497/0.840/0.933 -> 0.328/0.739/0.686/0.298/0.781/
  0.911. `files/predictions.json` and `files/predictions.csv` were rewritten with text-only changes at 07:55:38
  (file time). The mixture values stay as a disclosed alternative (sections 6 and 7.1). Title and abstract now give 0.30
  to 0.91, read per star. P4 and P6 do not use the P2 values; they keep the mixture (section 8.1). No figure shows
  P2. The wrong statement "about 9 % missing even for a bright star" is replaced by the matched-star evidence
  (section 6).
- Same times: the P2 derivations say that P2b's two transits are 0.176 d apart, not a FoV pair (independent draws
  would give 0.86; 0.90 under the old mixture), and give r and P2 with every predicted transit counted.
  `files/derived_numbers.json` writes null instead of NaN and adds these numbers and P6 for f = 0.05.
- 07:47:13 (file time): `files/code/score_dr4nova.py`: a mapped DR3 id whose DR4 source has no epoch in the
  supplied files is now UNSCORED for P2a-f, not a miss.
- 07:48:50 (file time): `files/inputs/targets.csv` notes: the AT 2026hnf counterpart and the three project
  intermediate polars no longer say "unpublished". The polars are "identified by this project and described on its
  public update page (Nov 2026); not yet published in a journal, a preprint or a Sciscape bundle".
- 07:50:04-07:50:21 (file times of the 10 copies) and 07:50:38 (date -u, `code_sha256.txt`): project-name wording
  in 10 curated draft-snapshot copies, with the copy sha256 and the change category in `code_sha256.txt` (section
  13). Three internal search labels of the project intermediate polars in `build_targets.py` are replaced by
  "internal search". The original sha256 list is unchanged.
- From 07:53:21 (date -u): "unpublished" claims about the AT 2026hnf analysis replaced (summary, section 3 with
  the 28 November update page, P6, Limitations 2, this change list); the source of the pre-release sample named and
  cited (sections 14 and sci.json); disclosure that the possibly-lost flags come from the same sample; prior art
  (section 1, P6, H_spin, TNS reports of AT 2026hnf); "will be frozen" in section 5; the snapshot described as the
  pipeline's analysis code without the two scanning-law wrappers; the P1, P3 and P13a rule changes added above;
  sci.json title, abstract ("before the data are released", provenance sentence, per-star P2), Figure 1
  caption (source of the open-circle flags) and citations; the section-14 description of the withheld query-log
  rows (14 cone queries and 2 id look-ups); the onset sources (Shafter 2026); the mock-test re-run (section 15);
  the status paragraph at the top (the provenance sentence of the abstract and the possibly-lost flags); section
  13: the C2 id count "8-9 ids" in `rule_draft.json` still includes the withheld targets, and 19 (was 16) of the
  28 copies are curated; the section-17 times.
- 07:55:58 (file time): `files/targets.csv` regenerated by `make_targets_table.py` from the reworded notes of
  `files/inputs/targets.csv`.
- 07:57:35 (file time of `code_sha256.txt` before the next change): wording of the `code_sha256.txt` header
  (section 13).

**Changes after the 08:10 UTC check** (an adversarial check of the revision above, 07:59-08:10 UTC, progress-log
stamps). Times are from date -u or file times (UTC, 2 December 2026).

- 08:13:14 (date -u): the two User-Agent strings in the snapshot copies `dl_client.py` and `dr3q.py` no longer
  contain the internal project name; new copy sha256 values and change categories in `code_sha256.txt`, whose
  header now also gives the 07:50:04-07:50:21 file times and names the remaining code tokens correctly (one
  helper-function name and its parameter, and one path constant; not "one process-name pattern"). The original
  sha256 list is unchanged.
- 08:13:41 (date -u): `files/mock_test/how_run.txt`: the mock re-run is dated by the file times of its outputs
  (before 07:54:59), not by the time the note was written (07:55:10).
- From 08:14:20 (date -u): README section 13 (the internal search labels, the User-Agent strings, the edit times
  of the copies), this change list (07:50 entry and the entries above), "partly" for the gap model in sections 6
  and 14 and Limitations 5, the draft DR4 data model named in section 14 and in the sci.json citation of the
  pre-release page, the V3664 Oph decision in section 5, and the `nown_mc.json` note in section 15.

**Changes in v4 (after the 08:18 UTC final check)** (a delta check by three AI agents, run by a separate session on
the same machine for the same operator; main-session decisions). Text only; no probability or prediction statement
changed, and no file in `files/draft_snapshot/code/` changed. Each time is the date -u read just before the edit
(UTC, 2 December 2026).

- 08:35:56: the two withheld spin targets are no longer called "not yet disclosed" or "undisclosed" (sections 5, 13
  and this change list, and the header of `files/draft_snapshot/code_sha256.txt`, whose sha256 values are
  unchanged).
- 08:36:02: section 13 lists the five remaining mentions of the related project's short name and the three snapshot
  comments that still say "undisclosed".
- 08:36:08: title (README and sci.json) again ends "(scan law, DR3 detection rate, judgement)" (200 code points).
- 08:36:12: the pre-release page (section 14, twice, and its sci.json citation): URL and content as saved by a
  related project on 20 November 2026 (file time of its saved copy); we did not request the URL on 2 December 2026.
- 08:36:18: section 8 (section-B items void, reported as UNSCORED), caveat 7 of section 3 (T Pyx, as in section 1),
  section 8.1 ("built partly from" for the gap model).
- 08:36:24: the one-sided P2 rule, below the section-A table and as Limitations 11; the scoring script is unchanged.
- 08:36:35: `files/code/write_predictions.py`: the P2a, P2e and P2f derivations name the pre-release sample (ESA's
  public Gaia DR4 pre-release epoch astrometry of 12 sources). Re-run at 08:36:47; `files/predictions.json` and
  `files/predictions.csv` (file time 08:36:48) differ from v3 only in these three derivation texts.
- 08:36:53: this change list: the 07:55:38 text-only rewrite of the prediction files.
- 08:37:09: this list.

## Credit

Prepared with Claude Code (an AI coding agent; model recorded in `files/sciscape/agents.json`) for the bundle's
publisher. The pipeline work it draws on (target lists, scanning-law predictions, the draft rule, the checks and
fixes, and the desk onsets) was done by earlier agent sessions of the same project.
