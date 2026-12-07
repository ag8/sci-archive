# V Pup: Xiao et al.'s (2026) 7.7-Msun black-hole-candidate tertiary mass is not robust to the timing model in Li et al. (2026) eclipse times; minimum masses 4.6-6.7 Msun (one orbit), 2.9-5.1 Msun (two orbits, spread over local optima); whether the tertiary is dark is still open

> **Status.** This is a comment on a published claim. It is a robustness check, not a detection and not a refutation.
> Xiao et al. (2026, ApJ 998, 155) report a tertiary of 7.73 ± 0.14 solar masses (Msun) on a 14-yr orbit around the
> massive eclipsing binary V Pup and call it "a promising stellar-mass black-hole candidate for further follow-up
> study". We refitted the eclipse-timing table of Li et al. (2026, ApJ 1001, 183). We did not re-run Xiao's joint
> timing-plus-astrometry fit or use their timing compilation.
>
> **Main result.** In the Li et al. table the 7.7 Msun mass is not robust. Among the models we tried, a solution like Xiao's
> (eccentricity 0.40, minimum mass 8.0 Msun) appears only when each eclipse time is weighted by its published error.
> With extra scatter per data source, an error floor or a cubic ephemeris term, the minimum tertiary mass M_C,min is
> 5.19-6.66 Msun on all 340 times, and 4.57-6.66 Msun (about 4.6-6.7) once the data-subset fits are included. A model
> with a second, outer orbit (14.2 + 43.5 yr) is strongly preferred (ΔBIC -63) under a white-noise extra-scatter
> likelihood; much of the gain comes from the old photoelectric minima, whose scatter we find to be correlated misfit,
> and the 1946-2025 data cover only about 1.8 cycles of the outer orbit. Its local optima give 2.9-5.1 Msun (a spread
> over local optima, not an uncertainty interval); the best one gives 4.18 Msun.
>
> **What this does not show.** A massive tertiary is still needed in every model (at least 2.9 Msun for sin i = 1).
> Our pre-DR4 evidence on whether it is dark is weak and depends on the model. The probability that it is dark is
> "roughly 10-40 %" (a rough judgement, not a computed posterior, conditional on a single companion, which the
> preferred two-orbit model does not assume). The registered Gaia DR4 test of darkness, H6 (pre-registration
> de487d9a), had no result when this analysis was done. Its registered evaluation ran on 7 December 2026, after the
> plan's deadline, and gave **UNDECIDED** under all five timing models (calibrated S/N 3.4-3.5, between the DARK and
> LUMINOUS thresholds), the verdict the plan expected (Section 4.8).
>
> **Checks.** An independent AI verifier, which wrote its own code, gave the verdict **mixed**. It confirmed the
> dependence of the 7.7 Msun mass on the noise model, the 2025 timing miss of Xiao's ephemeris and the
> proper-motion-anomaly tension (the last only under a single companion). It refuted our lane's claim that the timing
> data support no extra term (no second orbit, only a weak cubic term), and it found several of the lane's ranges too
> narrow and its P(dark) optimistic. Section 5 lists what is robust and what is not.
>
> **Pre-registration.** The reanalysis itself was not pre-registered. Only the DR4 decision rule H6 is registered (Section 4.8).
> The plan's darkscreen appendix mentions "the V Pup rule of wp_longshot/darkcomp"; that lane's draft rule was not
> frozen as a separate test, so H6 is the only registered V Pup rule.
>
> **Licence.** No Gaia, Hipparcos or HGCA values and no rows of the Li et al. timing table are shipped. The residual
> script quotes, with attribution, the published V Pup timing elements of Xiao et al. (2026, Table 3, column ETV+HG23,
> and their Eq. 38 ephemeris) so that the residuals can be recomputed.

## 1. Question

V Pup (HIP 38957, Gaia DR3 5517171678276669696, TIC 269562415) is a 1.45-d eclipsing binary of two B stars. Budding et al.
(2021) give masses of 14.0 ± 0.5 and 7.3 ± 0.3 Msun. Its eclipse times vary. This has been read as the light-travel
time across the orbit of an unseen outer body:
- Qian et al. (2008): a 5.47-yr orbit and a minimum mass of 10.4 Msun, which they took to be a black hole.
- Xiao et al. (2026): they "do not confirm" the 5.47-yr signal. They fit the eclipse timing jointly with Hipparcos and
  Gaia astrometry and find a 14-yr orbit, 7.73 ± 0.14 Msun and an inclination of 87.9 ± 3.3 deg. They also write that
  "a definitive conclusion is not yet possible". They weight each eclipse time by its published error (no
  extra-scatter term). They note that their pre-2010 O-C data scatter more than the later data, and that technical or
  physical causes "could bias or even modulate the observed cyclic signal".
- Maccarone et al. (2009): radio and X-ray observations. The X-ray emission fits mass transfer between the two B stars
  but can still accommodate a black hole accreting their wind.
- Li et al. (2026): they read two periodicities in a different timing compilation (354 rows) as two luminous B-type
  companions whose periods are in a ratio of about 1:3.

We asked two questions. Does the 7.7 Msun mass survive reasonable changes to the timing model? And what does the
pre-DR4 evidence say about whether the tertiary is dark?

## 2. Data

- **Eclipse times.** Table 2 of Li et al. (2026), their machine-readable table (MRT), downloaded on 21 November 2026.
  It has 354 rows of times of minimum (HJD), each with an error and one of 7 source codes (AAVSO, ASAS, TESS, HSH,
  photoelectric/CCD, BRITE, bRing), from 1899 to 2025. The project's loaders read 353 of them. An off-by-one in the
  header skip drops the first row, an 1899 time, which we found while drafting this record. Every fit quoted here
  uses only times from 1940 on: 340 times, from 1946.3 to 2025.1. So the skipped row enters none of them. The table
  is not shipped (Section 9).
- **TESS.** SPOC 2-min light curves of sectors 7, 9, 34, 35 (2019-21) and 88 (2025), from MAST. The verifier measured
  its own times of minimum from them by fitting a symmetrised template. These times are shipped
  (`files/vpup_tess_minima_own.csv`, 309 minima from SAP and PDC flux).
- **Hipparcos.** Hipparcos-2 intermediate astrometric data (van Leeuwen 2007) and Hipparcos-1 Hp epoch photometry
  (ESA 1997) for HIP 38957. They were used for the eclipse-indexed displacement (Section 4.5) and are not shipped.
- **Hipparcos-Gaia Catalog of Accelerations** (HGCA, EDR3 version; Brandt 2021). The row of HIP 38957 was fetched
  through VizieR for the proper-motion-anomaly test (Section 4.4). It is not shipped, and no HGCA value is quoted.
- **Gaia DR3.** In this record, used only for the source identifier and for the parallax in the HGCA test. The lane
  also read DR3 RUWE, excess noise and IPD statistics, and a comparison sample of G 4-5 stars (`bright_ipd.csv`), as
  context; none of these is used or quoted here. No Gaia DR3 value is quoted or shipped. Gaia DR4 data enter only
  through the registered H6 evaluation of V Pup's epoch astrometry (Section 4.8); no DR4 value is shipped, and only
  the project's own H6 fit results are quoted.
- **Spectra.** The ESO archive holds 7 FEROS spectra (2023-25) and 1 UVES spectrum (2017) of V Pup. They were only
  inspected by eye. The He I profiles are broad and blended, with no obvious narrow stationary component. No
  quantitative limit was derived, and no result here depends on them.

## 3. Methods

**Timing model.** We fitted the times of minimum relative to the reference ephemeris of Xiao et al. (their Eq. 38:
Min I = BJD 2445367.621616 + 1.454492 E). The model has a quadratic ephemeris, an offset for secondary minima and
one or two light-travel-time orbits (the standard Keplerian light-time form). The noise model was one of these:
- (a) the published errors only;
- (b) the published errors plus a fitted extra scatter ("jitter") for each of the 7 data sources;
- (c) a common error floor of 2 or 5 min.

The fits were also repeated with a cubic ephemeris term, and on subsets of the data: without the 2025 TESS sector;
only data before 2024; only data from 2004 on; without the photoelectric minima; primary minima only; and with the
photoelectric minima replaced by cluster means.

The minimum tertiary mass M_C,min comes from the mass function (a sin i)^3 / P^2 for sin i = 1 and an eclipsing pair of
M_AB = 21.3 Msun (Budding et al. 2021). `files/vpup_timing_models.csv` also gives it for M_AB = 22.6 Msun (the
comparison masses 14.86 + 7.76 Msun of Andersen et al. 1983, as listed by Budding et al. 2021). Xiao et al. find an
inclination near 90 deg (87.9 ± 3.3), so their true mass is directly comparable to M_C,min. If the inclination were lower, the
true mass would be higher than M_C,min.

**Who fitted what.**
- The analysis lane (an AI agent, 21 November 2026) used least squares and an MCMC (emcee) with the jitter
  marginalised.
- The verifier (a separate AI agent, the same day) wrote independent code. Its code computes a profile likelihood
  over a grid of period, eccentricity and phase, profiles the per-source jitter at each point, then refines the
  best points from several starts.
- The two-orbit fits are the verifier's, run from several starting outer periods. With published errors all 12
  planned starts ran (outer periods 25-60 yr). With jitter, 12 starts were also planned (outer periods 25-60 yr), but
  the run ended after 4 (three at 25 yr, one at 35 yr): its log has no later line, it wrote no output file, and no
  reason is recorded. Each start is an outer period and an outer orbital phase, with the outer eccentricity starting
  at 0.2. The preferred two-orbit solution came from one start; it is the best of four local optima, not a proven
  global optimum.
- Models are compared by BIC with n = 340.

**Other tests.** Each is described with its result in Section 4.
- The TESS 2025 check: our own minima against Xiao's published model.
- The proper-motion anomaly: HGCA against a photocentre orbit scaled from the timing orbit.
- The Hipparcos eclipse-indexed light fraction: a regression of along-scan residuals on the eclipse depth times the
  projected companion offset.

**What was frozen and when.** None of this reanalysis was pre-registered. The lane's work and the verifier's review
are dated 21 November 2026 in their progress logs, before Gaia DR4 data were available. H6 was written in plan v1.4
(Sec. 8.7) and amended before the freeze in v1.5 (App. K S7, drawing on this verifier's review): the reporting ranges
were widened, and LUMINOUS now means light from a body other than the eclipsing pair, attributed to the tertiary only
under the position-angle and drift conditions of Section 4.8. The rule and the evaluator are unchanged. Plan v1.6 was
frozen on 22 November 2026 (manifest 2026-11-22T14:51:14Z). Its public timestamp is 2026-12-02T08:58:21Z
(sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5), before Gaia DR4 opened at
T0 = 2026-12-02 11:00 UTC. The only earlier public DR4 data, the epoch astrometry of 12 sources in a prerelease, did
not include V Pup (none of the 12 is in any registered sample; plan Sec. 3).

## 4. Results

### 4.1 The tertiary mass depends on the timing model

Selected fits to the 340 times from 1946-2025. `files/vpup_timing_models.csv` holds 24 of the verifier's fits (the
best optimum of each run, the second modes of the bimodal runs and all two-orbit optima) plus the lane's MCMC summary.
lnL values are comparable only between fits with the same noise model. Not listed there: normal points + cubic term
(5.40 Msun); the pre-2024 published-error fit (7.01 Msun at 13.99 yr) and its second optimum (4.09 Msun at 21.61 yr);
and a second published-error optimum on all 340 times (4.38 Msun at 21.35 yr, lnL -3941.6, against -3618.6 for the
best; it is the 21.3-yr row of `files/vpup_oc_predictions.csv`). The two 21-yr published-error optima fit far worse
than the best published-error fit to the same data.

| model | P (yr) | e | a sin i (au) | M_C,min (Msun) |
|---|---|---|---|---|
| one orbit, published errors only (Xiao-like) | 14.11 | 0.40 | 4.92 | **8.01** |
| one orbit, published errors + cubic term | 13.89 | 0.11 | 3.48 | 5.38 |
| one orbit, per-source jitter, mode A (lnL 1896.1) | 16.00 | 0.10 | 3.99 | 5.65 |
| one orbit, per-source jitter, mode B (lnL 1893.4) | 14.14 | 0.12 | 3.42 | 5.19 |
| one orbit, jitter + cubic term (lnL 1913.2) | 14.15 | 0.16 | 3.44 | 5.23 |
| one orbit, 2-min / 5-min error floor | 14.23 / 14.26 | 0.28 / 0.14 | 4.25 / 3.78 | 6.66 / 5.80 |
| one orbit, jitter, photoelectric minima as normal points | 11.31 | 0.32 | 2.97 | 5.24 |
| one orbit, jitter, data subsets (8 further fits) | 11.15-16.68 | 0.04-0.32 | 2.97-4.35 | 4.57-6.05 |
| **two orbits, jitter (best of 4 optima, lnL 1942.4)** | **14.19 + 43.53** | 0.26 / 0.63 | 2.83 / 2.27 | **4.18** |
| two orbits, jitter (other 3 local optima) | 14.2-15.8 + 20.1-21.1 | | | 2.90-4.55 |
| two orbits, published errors (4 optima) | 14.0-14.6 + 20.5-44.9 | | | 3.82-5.13 |
| Xiao et al. 2026 (published, joint with astrometry; true mass) | 14.03 | 0.46 | | 7.73 ± 0.14 |

![M_C,min by timing model](files/vpup_mcmin_by_model.png)

- The high-eccentricity, high-mass solution appears only with the published errors. Under the jitter likelihood it is
  worse than the best single-orbit jitter fit by ΔlnL = 59 with all its parameters fixed, or 30 with the linear terms
  refitted (verifier; the lane found 52).
- Adding only a cubic term to the published-error fit already drops the mass to 5.38 Msun. So the cause is model
  misspecification as much as the weighting of the data.
- The old photoelectric minima need about 20 min of extra scatter in single-orbit fits. Inside each observing cluster
  they agree to 0.4-1.5 min, but between clusters they wander by ±20 min within about 2 years. That scatter is therefore
  correlated misfit, not white noise.
- Single-orbit fits are bimodal (16.0 and 14.1 yr; ΔlnL 2.7). The lane's MCMC interval, P = 15.8 [15.5, 16.1] yr,
  misses the 14.1-yr mode. Its M_C,min was reported as 5.74 [5.54, 5.90] Msun. From the stored chain we get 5.78
  [5.59, 5.94] Msun (M_AB 21.3). We did not trace the small difference, and it does not matter here.

### 4.2 A second, outer orbit is strongly preferred

With jitter, adding a second light-travel-time orbit raises lnL from 1896.1 to 1942.4 for 5 more parameters, so
ΔBIC = -63.5. The cubic term alone gives ΔBIC = -28.4 against the single orbit. In the best two-orbit model:
- the inner orbit has P = 14.19 yr, e = 0.26, M_C,min = 4.18 Msun;
- the outer orbit has P = 43.5 yr, e = 0.63, a sin i = 2.27 au;
- the photoelectric jitter falls from 21 to 3.8 min;
- the period ratio is 3.07, close to the 1:3 that Li et al. (2026) report.

The other two-orbit optima give 2.90-5.13 Msun. Four of them (two with extra scatter, two with published errors
only, including the 5.13 Msun optimum at the top of that range) sit at the fit's bound on outer eccentricity (0.9).
The 2.90 Msun optimum is worse than the best by ΔlnL 13.0. So 2.9-5.1 Msun is the spread over local optima, not an
uncertainty interval; the best two-orbit value is 4.18 Msun. The search with extra scatter is incomplete: 4 of its 12
planned starts ran (Section 3).

The ΔBIC uses a white-noise extra-scatter likelihood. Much of the gain comes from the old photoelectric minima (their
jitter falls from 21 to 3.8 min), whose scatter is correlated misfit (Section 4.1).

The lane's claim 9 (in its claims list) said that quick refits do not support the two-orbit reading of Li et al.
(second terms at 3.6 or 8.6 yr, ΔBIC +16 to +18) and that a cubic term is weak; it rated this low-confidence, and its
report called the long-period test unfinished. The verifier summarised the claim as "no extra timing term is needed"
and refuted it: the lane's test held the jitters at their single-orbit values and left the outer eccentricity
unbounded, and its own log showed a 41.6-yr term at ΔBIC -5.4. The outer orbit is a fit result, not a detection of a
fourth body: the 1946-2025 baseline covers only about 1.8 cycles of a 43.5-yr orbit.

### 4.3 TESS 2025 eclipses against Xiao's published ephemeris

Our TESS minima agree with Li et al.'s TESS times to within 80 s per sector. Relative to Xiao's published model,
sector 88 (2025) is 6.6 min later than the mean of the 2019-21 sectors. This offset does not depend on the time
convention. Mean residuals from Xiao's model (SAP flux, `files/vpup_tess_sector_residuals.csv`):

| sector (year) | 7 (2019) | 9 (2019) | 34 (2021) | 35 (2021) | 88 (2025) |
|---|---|---|---|---|---|
| residual, min (Xiao's BJD convention) | -0.16 ± 0.05 | +0.59 ± 0.13 | +1.00 ± 0.07 | +0.96 ± 0.07 | **+7.17 ± 0.13** |
| residual, min (reference epoch read as HJD(UTC)) | -1.32 ± 0.05 | -0.57 ± 0.13 | -0.16 ± 0.07 | -0.20 ± 0.07 | +6.02 ± 0.13 |

- Xiao et al. give their reference ephemeris in BJD. In that convention the 2019-21 sectors fit within about 1 min
  and sector 88 is +7.2 ± 0.1 min late. If the reference epoch is read as HJD(UTC), like the Li et al. times, every
  residual is 1.15 min smaller (sector 88: +6.0 min).
- The miss does not single out Xiao's elements. Jitter fits that leave out the post-2023 data also miss sector 88,
  by -6 to -8 min. Sector 88 shows how uncertain any extrapolation of this system's timing is.
- The lane's own first TESS minima were biased by -330 to -470 s by its method. They are not used here.

### 4.4 Hipparcos-Gaia proper-motion anomaly (conditional on a single companion)

The verifier modelled the photocentre orbit as s times the eclipsing pair's reflex orbit. A dark tertiary has s = 1.
It fitted the HGCA anomaly (4 data points; χ² = 40.2 with no orbit), minimising over inclination and node:

| timing solution | dark χ²_min at the Gaia DR3 parallax | parallax a dark tertiary needs (mas) | median s at the Gaia DR3 parallax | log10 BF (s = 0.6 vs 1); HGCA errors ×1.5 |
|---|---|---|---|---|
| jitter, 16.0 yr | 17.0 | 1.00 | 0.37 | 3.24; 1.58 |
| jitter, 14.1 yr | 17.0 | 1.52 | 0.55 | 3.63; 1.80 |
| jitter + cubic | 20.8 | 1.44 | 0.52 | 4.08; 2.00 |
| published errors, 14.1 yr | 14.2 | 1.58 | 0.57 | 3.39; 1.70 |
| no photoelectric data, 16.7 yr | 25.0 | 1.26 | 0.43 | 5.50; 2.68 |
| lane MCMC best | 26.7 | 0.82 | 0.31 | 4.76; 2.27 |
| Xiao et al. published | 5.7 | 1.84 | 0.67 | 1.34; 0.78 |

For the refitted timing orbits, a dark tertiary predicts a larger anomaly than is seen unless the parallax is about
0.8-1.6 mas. That is far below the parallax of about 3.1 mas implied by the photometric distance of Budding et al.
(320 ± 10 pc), and below the Gaia and Hipparcos parallaxes. For Xiao's own solution the tension is mild (χ²_min 5.7).
(The lane had quoted χ² = 15 at Xiao's published orientation; minimised over orientation it is 5.7.) The inference
assumes one companion. The preferred 43.5-yr outer orbit would add about 1 mas/yr to the anomaly and could undo it.

### 4.5 Hipparcos eclipse-indexed light fraction

If the tertiary gives light, the photocentre shifts toward it during eclipses by D = l ρ. Here l is the tertiary's
light fraction and ρ the projected separation, which was taken from Xiao's orbit.
- The verifier's refit of 102 matched Hipparcos transits gives l_Hp = 0.027 ± 0.021 (0.023-0.032 across acceleration
  models). The lane's first fit gave 0.026 ± 0.022.
- The free two-dimensional displacement, which assumes no orbit, is (0.0 ± 1.46, -1.84 ± 1.26) mas (east, north).
- A single 7.7 Msun main-sequence star would have l_Hp = 0.11-0.14. That is 4.1-5.2 sigma from the measurement under
  white noise.
- The noise is not white. A cyclic phase-shift null gives z_rms 1.67 against a white-noise median of 0.90 (p = 0.04).
  A scan of timing offsets peaks at z = 3.0-3.2 at -0.06 of the period (look-elsewhere p = 0.018), and l runs from
  -0.026 to +0.068 across the offsets.
- With this empirical inflation, the exclusion of a single 7.7 Msun main-sequence star is **about 2.2-3.3 sigma**
  (about 2 sigma against the timing-shift peak), not the 3.9-4.9 sigma first reported. Two 3.9 Msun stars (l_Hp 0.095)
  are disfavoured at about 1.7-2.0 sigma.

The bound is tied to Xiao's orbit. A luminous companion on another orbit, as in the Li et al. quadruple, would not
appear in a regressor built on that orbit. Now that the timing mass is lower, a lower-mass main-sequence tertiary
would also have a smaller expected l. We did not recompute the bound for the refitted orbits.

### 4.6 How likely is a dark tertiary?

The lane combined the proper-motion anomaly, the Hipparcos displacement and the timing orbit in a joint posterior.
Under a single companion it favoured a luminous B star (free-l posterior l = 0.089 [0.052, 0.120]) and estimated
P(dark) at 5-15 %. The verifier judged this optimistic:
- The +0.8 to +1.3 dex Bayes factor holds only for the best-fitting alternative, a single near-ZAMS B star chosen
  after the fact.
- Against a free light fraction, luminous beats dark by only -0.02 to +0.52 dex across the lane's noise variants
  (about 0 with the HGCA errors ×1.5).
- The two inputs point in opposite directions. The Hipparcos displacement alone favours dark (free light fraction:
  -0.77 dex); the proper-motion anomaly alone favours luminous (+1.86 dex).
- Re-runs with three seeds showed Monte Carlo noise of about 0.1 dex, with effective sample sizes of only 25-55.

**We quote P(dark) as roughly 10-40 %, conditional on a single companion.** This is the verifier's rough judgement,
not a computed posterior. The preferred two-orbit model does not assume a single companion and could change it
(Section 4.4). This matches the amended H6 text of the pre-registration (App. K S7.2).

### 4.7 Model O-C values for 2026-27 (not signed; the 2026.8 epoch was already past when they were computed)

- **Eclipse timing.** Table `files/vpup_oc_predictions.csv` gives model O-C values, in minutes relative to Xiao's
  reference ephemeris, at 2025.1, 2026.8 and 2027.5. At 2026.8 the single-orbit jitter models give 6.1-32.3 min
  (the verifier's acceptable set; the fits to pre-2024 data only are left out because they miss the 2025 eclipses).
  Xiao's published elements give 2.1 min, and the published-error refit 0.3 min. At 2027.5 the ranges overlap: the
  fit without photoelectric data gives -7.0 min, and Xiao's elements 4.4 min.
  - These values were written to project files on 21 November 2026 and were not signed or registered. The 2026.8
    epoch (19 October 2026 as the verifier's code defines it) was already past when they were written, so they are
    not forecasts; no eclipse time after 2025.1 was used. Only 2027.5 (2 July 2027) lies in the future at
    publication, and there the models overlap.
  - The preferred two-orbit model was not propagated, so the range is incomplete.
  - A new eclipse time can rule out some models but not all of them.
- **Interferometry.** The ESO archive has no VLTI data on V Pup. For the single-orbit jitter timing solutions, the
  tertiary should be 12-39 mas from the binary over 2026.5-2028.5, at a model-dependent position angle (4-47 mas for
  Xiao's orbit). A near-ZAMS 6.3 Msun companion (the lane's mass for its preferred MCMC timing solution) would have
  an H-band flux ratio of about 0.11 (ΔH 2.4 mag), easy for VLTI. A dark one gives no signal. One snapshot would test
  a luminous companion. The preferred two-orbit model was not propagated; a lower-mass (about 4 Msun) main-sequence
  tertiary would have a smaller flux ratio than the 0.11 quoted.

### 4.8 The registered Gaia DR4 test H6: UNDECIDED

H6 is a secondary, non-binding test of pre-registration de487d9a (plan Sec. 8.7, amended by App. K S7). It fits V Pup's
DR4 epoch astrometry with a free eclipse-indexed displacement D(t) = D0 + D1 (t - t_ref). The fit includes a Keplerian
photocentre orbit and an acceleration nuisance for a second companion, and its covariance is calibrated on 200
signal-subtracted eclipse-phase scrambles.
- **LUMINOUS** if the calibrated S/N of D0 ≥ 5.
- **DARK** if S/N < 3 and UL95(|D0|) ≤ 0.9 mas (l < 0.03 at ρ ≥ 30 mas). This excludes a near-ZAMS companion of
  ≳ 4 Msun; it does not prove a black hole.
- **UNDECIDED** otherwise, or if there are fewer than 8 transits at κ > 0.05, or if the fit fails.
- The verdict must be the same under all five timing models (P_out / e = 16.00 / 0.10; 14.14 / 0.12; cubic 14.15 /
  0.15; two-orbit inner 14.19 / 0.26; photoelectric normal points 11.30 / 0.32). Otherwise it is UNDECIDED. These are
  the values as frozen in the plan. Section 4.1 quotes the verifier's later fits of the same models, which differ in
  the last digit (for example cubic e 0.16, normal points 11.31 yr).
- Under App. K S7, LUMINOUS means light from a body other than the eclipsing pair. It is attributed to the tertiary
  only if PA(D0) lies in 180-280 deg at J2017.3 and the drift D1 fits the tertiary's motion.

**Registered simulations** (40 per cell, on V Pup's 90 predicted usable DR4 transits):
- At 0.1 mas per transit, a dark tertiary is called DARK in 45 % of cases and never LUMINOUS, and l = 0.09 is called
  LUMINOUS in 88 %.
- At 0.3 mas per transit or worse the verdict is UNDECIDED in at least 92 % of cases.
- The plan expects 0.3-0.8 mas per transit for a star as bright as V Pup, so the expected verdict is **UNDECIDED**.
- The simulations used tertiary masses of 4-7 Msun and included no luminous fourth body; the plan states this as a
  limitation (App. K S7.4). The preferred two-orbit model implies a fourth body.

**Status.** H6 was evaluated on 7 December 2026; the verdict is UNDECIDED.
- The first results record (v0.8, sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2) lists H6
  as NOT RUN yet, because V Pup's DR4 epoch astrometry was not in that run's ingest.
- The plan requires the verdicts of App. K S7, including NOT_EVALUATED with its reason, by T0 + 72 h (2026-12-05
  11:00 UTC; App. K S0.6). No H6 verdict was reported by that deadline: the first results record, published before
  it, listed H6 only as NOT RUN yet. The deadline was therefore missed for H6.
- The project's inventory of 7 December 2026 recorded that V Pup's DR4 epoch astrometry was not yet on disk.
- Stage 09 then ran on a copy of the release run (the binding run was not touched). It started at 10:00:02 UTC on
  7 December 2026 and fetched V Pup's DR4 epoch astrometry at 10:22:01 UTC. The frozen reader could not read the
  fetcher's copies of the secondary epoch-astrometry files (the H6 evaluator exited 1 at 10:38:46 UTC), so the files
  were split byte-preserving, as declared before DR4 in deviation R-1 (logged 2026-12-01 23:08:33 UTC), and stage 09
  was re-run with `--force`. The frozen H6 evaluator (hashes below) wrote its output at 10:40:37 UTC. The stage ended
  at 10:53:55 UTC with "09 --force rc 0", the binding outputs unchanged and 0 deviations from the frozen manifest.
- **Verdict** (stage 09 `SECONDARY.txt`, verbatim): `H6 V Pup: UNDECIDED`. It is UNDECIDED under each of the five
  timing models, as the plan expected for a star this bright. It came about 48 h after the T0 + 72 h deadline and
  before the T0 + 14 d completion deadline (2026-12-16 11:00 UTC). The project's addendum 2 record (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271)
  first published this verdict with the other registered stage-09 outcomes.
- Decision quantities, per timing model: 82 DR4 transits, 25 of them in eclipse (κ > 0.05; at least 8 needed);
  calibrated S/N(D0) 3.40-3.46, below the LUMINOUS threshold of 5 and not below the DARK limit of 3; UL95(|D0|)
  7.2-7.3 mas, far above the 0.9 mas that DARK needs.
- Reported beside the verdict, not part of it (Sec. 8.7): |D0| 4.7 mas at PA 206 ± 18 deg, inside the 180-280 deg
  window; light-fraction band 0.07-0.16; photocentre-orbit a0 1.0-6.4 mas across the models (not diagnostic,
  App. K S7.2); drift D1 about (+0.17 to +0.19, +0.02 to +0.03) mas/yr (east, north; the evaluator writes no
  uncertainty for it). At S/N 3.4 these are not evidence of light from the tertiary, and DR4 does not decide
  whether it is dark.
- Output files (project copies, sha256): `SECONDARY.txt`
  b06c6115be045496f379e6d487048e580bf7c04239c7fc91afbac3cc7132f0b4; `h6.json`
  0dc7b649586979e70d4cc53708821e61feb00c4f989224583ada6c8e4f7fba58.

**Frozen H6 files**, sha256 computed by us on 7 December 2026 from the project's copies. All six equal the values in
the published deposit's manifest (`files/v1.6/manifest.REDACTED.json` of de487d9a), so the H6 result above can be
checked against them:

| file (project-relative) | sha256 |
|---|---|
| prereg/scripts/v14_h6_vpup.py | e513c9d58b08266295d1747470b53ab5742eda6c1d93ceef17bb77c8733b48e0 |
| prereg/scripts/v14_singleclock.py | e6ff9a2130d5d70acb80b110e8d7c9b6301a2703340fbc41431d088403fb96c3 |
| prereg/scripts/v14_secondary.py | a316411d370e3038d019889c858f7d2d4a90c42ced63393a438b279398752173 |
| prereg/out/v14/secondary_tests_frozen.json | f7972161c314477a10a108ec641279f8cfa7a0884c820d17122b998fb2525b6f |
| prereg/out/v14/h6/h6_operating.json | 1b843e65c38480c5c604493e116956539ed3977d8f14adb2e155d6ca7afa8596 |
| prereg/out/v14/h6/h6_sims.csv | 9572e508190f83adb5585210011a37a66cc4f265a4cfd17361872da99258de64 |

## 5. Controls and checks: what is robust and what is not

Two independent AI verifiers reviewed this work, each writing its own code: one for the V Pup lane (overall verdict
**mixed**) and an earlier one for the Hipparcos light-fraction lane.

| statement | verifier's verdict | what this record quotes |
|---|---|---|
| Xiao's 7.7 Msun depends on the timing noise model | confirmed | M_C,min about 4.6-6.7 Msun (one orbit; 4.57-6.66 recomputed, the verifier wrote about 4.5-6.7), 2.9-5.1 (two orbits, spread over local optima; best 4.18) |
| Xiao's published ephemeris misses the 2025 TESS eclipses | confirmed | 6.6 min later than the 2019-21 eclipses (+7.2 ± 0.1 min in Xiao's BJD convention, +6.0 if read as HJD(UTC)); fits that omit post-2023 data miss them too |
| HGCA anomaly is smaller than a dark tertiary predicts | confirmed, conditional | holds only for a single companion, and only mildly for Xiao's orbit |
| V Pup lane claim 9: the timing data support no second orbit and only a weak cubic term (the verifier's summary: "no extra timing term is needed") | refuted | a second orbit is preferred, ΔBIC -63.5 (white-noise extra-scatter likelihood) |
| V Pup lane: M_C,min 5.2-6.1 Msun | too narrow | about 4.6-6.7 (one orbit), 2.9-5.1 (two orbits); the verifier recommended quoting about 3-6.7 |
| V Pup lane: P = 15.8 [15.5, 16.1] yr | too narrow | bimodal; the best-supported models sit at 14.2 yr |
| Hipparcos lane: excludes a 7.7 Msun main-sequence star at 3.9-4.9 sigma | overstated (Hipparcos verifier) | about 2.2-3.3 sigma, along Xiao's orbit |
| V Pup lane: P(dark) 5-15 % | optimistic | roughly 10-40 % (rough judgement, single companion) |
| V Pup lane: luminous favoured by +0.8 to +1.3 dex | best case, alternative chosen after the fact | -0.02 to +0.52 dex against a free light fraction |
| V Pup lane: companion at 19-30 mas, PA about 40 deg, in 2026.5-2028.5 | true only for the 16-yr solutions | 12-39 mas, model-dependent PA |

Other confirmations by the verifier:
- the ESO archive has no VLTI or adaptive-optics data on V Pup;
- the quoted Budding et al. (2021) text is verbatim;
- the HGCA row, fetched again, is identical.

The acceleration and proper-motion predictions for DR4 were not recomputed and share the same model dependence.

## 6. Limitations

- **Timing compilation.** We used the timing compilation of Li et al. (2026), not the one Xiao et al. used (Budding
  et al. 2021, TESS, BRITE and the O-C gateway). We did not re-run Xiao's joint timing-plus-astrometry fit. Our claim
  is narrower: in the Li et al. compilation (354 rows), the high-mass solution appears only with the published
  errors, and the mass drops under every alternative noise or model choice we tried.
- **Assumptions behind M_C,min.** All M_C,min values assume sin i = 1 and M_AB = 21.3 Msun. A lower inclination raises
  the mass. M_AB = 22.6 raises it by about 4 %.
- **Which model is right.** The two-orbit model is preferred by BIC, but the 1946-2025 baseline covers only about
  1.8 cycles of its outer orbit. Four of its optima sit at a parameter bound, and the search with extra scatter ran
  only 4 of 12 planned starts. Correlated misfit in the old photoelectric data may also be absorbed by it. The
  verifier did not test a short (Qian-like) second orbit.
- **Single-companion assumption.** The proper-motion and Hipparcos tests assume one companion. The Hipparcos
  light-fraction bound also uses Xiao's orbit geometry and was tested against a 7.7 Msun star, a mass we find not
  robust; it was not recomputed for the refitted orbits. Neither test has been redone for the two-orbit model.
- **Full text of Li et al.** We did not read it (access was blocked). We used only their timing table and abstract,
  and did not test their claim that both companions are luminous B stars.
- **Spectra.** They give no quantitative limit.
- **Loader bug.** The project's loaders skip the first row of the timing table (Section 2). This does not affect any
  quoted fit.

## 7. What is new and what is not

**Not new:**
- the timing data (Li et al. 2026);
- the 14-yr orbit and the 7.73 Msun mass (Xiao et al. 2026);
- a two-period timing structure with a period ratio of about 1:3 (Li et al. 2026);
- a luminous B-type reading of the tertiary (Li et al. 2026);
- Xiao et al.'s own caveat that the older timings scatter more and could bias the cyclic signal;
- the earlier black-hole proposal (Qian et al. 2008);
- radio and X-ray limits on accretion onto a black hole in V Pup (Maccarone et al. 2009);
- third light in TESS light-curve fits (Budding et al. 2021, L3 = 0.162 ± 0.004 in the TESS band, with a caveat about
  background light).

**New here, as far as we know:**
- that the 7.7 Msun mass depends on how the published timing errors are treated, and the mass range across noise
  models;
- the 2025 TESS miss of Xiao's published ephemeris (Li et al. used the same sector-88 times and we could not read
  their full text; we do not know whether Xiao et al. fitted sector 88);
- the Hipparcos eclipse-indexed light-fraction bound;
- the dark-versus-luminous comparison of the Hipparcos-Gaia proper-motion anomaly for the refitted timing orbits
  (conditional on one companion).

**Prior-art check.** It was limited: about 6 ADS queries and arXiv by the lane on 21 November 2026, and a search of
the local arXiv metadata copy (titles and abstracts) for "V Pup", "V Puppis" and "HD 65818" on 7 December 2026, which
found no V Pup paper on arXiv after Xiao et al. (Li et al. 2026 is not on arXiv). Full texts were not searched beyond
Xiao et al.

**Earlier records of this project.** The ranges in Sections 4.1-4.6 (M_C,min, P(dark), the two-orbit model) were
already stated briefly, as context for H6, in the pre-registration de487d9a. This record gives the analysis behind them.
Correction 1 to that pre-registration (sci:sha256:699bbb2270be50ca7903e2e3348fc223c2e147bce424bb3de84b2ac2262a0755)
lists Xiao et al. (2026) among related works and changes no registered rule, H6 included. The first results record
(v0.8, sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2) gives the earlier H6 status.
The project's addendum 2 record (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271) first published the registered H6 verdict that Section 4.8 reports.

## 8. Files

<!-- files-table-start -->
| file | what it is | sha256 |
|---|---|---|
| `files/vpup_timing_models.csv` | our timing-model fits (25 rows) | b39288c9de686336234ac7f76d3e19f6b6ffe7d1f99f1e8ce3c5f7bd15184670 |
| `files/vpup_oc_predictions.csv` | model O-C values (min) at 2025.1, 2026.8 and 2027.5 by model (12 rows; not forecasts, Section 4.7) | cff9f1929fd4b44774aea4a8d506e901292f1de19c7aacfc10da517465e5ef87 |
| `files/vpup_tess_minima_own.csv` | our times of minimum from TESS SPOC 2-min light curves (309 rows) | cf1e772fd647bef27fe1d8dda1accdb57b787ea3a01767564194c4ef5e634e89 |
| `files/vpup_tess_sector_residuals.csv` | per-sector residuals from Xiao et al.'s published model (20 rows) | 7fcf8b38c37777eeaa506d082bebf24aeb95508f4abd6323c58d07ab7bdee270 |
| `files/tess_residuals_xiao.py` | script that makes the residual table from the minima | 491b5e15ab09587b0d8a9a4998bf4905e333e66014a80133a89ec59b2bcc8734 |
| `files/vpup_mcmin_by_model.png` | figure of Section 4.1 | 076ebfa8987c92347f0663e0afaaef5ec71d485f999a611f458eaf5098d18a55 |
<!-- files-table-end -->

**Columns.**
- `vpup_timing_models.csv`:
  - `model_id` (S = single orbit, T = two orbits with jitter, TF = two orbits with published errors, LANE-MCMC = the
    lane's posterior median);
  - `fitted_by`, `data` (selection of the 1940-2025 times), `noise_model`, `extra_terms`, `n_timings`, `n_params`;
  - `lnL` (comparable only within one noise model);
  - `P_yr`, `e`, `asini_au` (the inner or only orbit);
  - `M_C_min_Msun_MAB21p3` and `M_C_min_Msun_MAB22p6` (sin i = 1);
  - `P2_yr`, `e2`, `asini2_au` (outer orbit), `note`.
  - Values are rounded from the fit outputs. S7's count is blank because the normal points replace individual times.
- `vpup_oc_predictions.csv`: `model`, `P_yr`, `lnL`, `oc_<epoch>_min` (O-C in minutes, relative to Min I = 2445367.621616 +
  1.454492 E, primary minimum; the fits use the HJD(UTC) times of the Li et al. table, so a new eclipse time should be
  compared in HJD(UTC)) and `source`. The 'pre2023' rows miss the 2025 data and are shown only
  for comparison. The Xiao row is the value of their published model; read in their BJD convention, it is about
  1.15 min smaller in HJD(UTC). The values at 2026.8 are not forecasts (Section 4.7).
- `vpup_tess_minima_own.csv`: `sector`, `flux` (SAP or PDC), `cycle_E` (cycle relative to the reference ephemeris;
  .5 = secondary), `bjd_tdb_min`, `err_d` (days), `rms_flux`. It holds our own measurements only; no light-curve
  points are included.
- `vpup_tess_sector_residuals.csv`: per sector and flux type, the mean residual (min) and its standard error, in both
  time conventions, plus the primary-only and secondary-only means.

**How they were made.** The tables were extracted by a build script from the project's outputs listed below. It also
counted rows of the timing table and recomputed each M_C,min from (a sin i, P) as a check. The residual table and the
figure come from the shipped minima and the shipped model table. The build script (which holds local paths) and the figure script were
run from a temporary working folder that is not kept, and neither is shipped; their sha256 values are
0bfe85e086641f1f79c90391b1458a23b1c2ab200a4842c4670004e03c31a276 (build script) and
4119d6ead0a3dd7494709761af4736b116c9d3f3f61135cafd22e3e8a386b0cd (figure script).
`tess_residuals_xiao.py` holds no paths or names (it reads and writes files next to itself), so it needed no
redaction. It quotes, with attribution, the published V Pup timing elements of Xiao et al. (2026, Table 3, column
ETV+HG23, and their Eq. 38 ephemeris) so that the residuals can be recomputed; no Gaia, Hipparcos or HGCA values and
no rows of the Li et al. timing table are shipped. The project's own fitting code is not shipped. It reads unshipped
third-party tables and holds local paths. Its sha256 values are listed instead.

**Project files behind the numbers** (not shipped; sha256 computed by us on 7 December 2026; paths relative to the
project folder):

| file | sha256 |
|---|---|
| wp_longshot2/vpup/REPORT.md (lane report) | 08575156ec2bcb44ca0c4504feff87e79bb44ad8c07de19e0d53531fffb5433a |
| docs/longshot2_verify/vpup-deep/REVIEW.md (verifier review) | 8445bd4dc93611865ac7e8fe53723227540e94dfa649d98c8d725e0b1cc452e9 |
| wp_longshot/darkcomp/REPORT.md (Hipparcos light-fraction lane) | 98163e34e90a9e379863551729afc15a39474467f84ab6917d2fc1982d302ac3 |
| docs/longshot_verify/dark-companion/REVIEW.md (its verifier) | ab7b728b87d02e9f7c1968c1707dcefedc93908ada3d99fe3a6e5de15878fae3 |
| docs/longshot2_verify/vpup-deep/scripts/etv_profile.py | 8fbed13a9dc81b2867648fc9c7a7c8bb3a857776b9e392446f48de8c8acef755 |
| docs/longshot2_verify/vpup-deep/scripts/etv_alt.py | 053cc13c3c4246127b72d0fabaf79809d453a2c04c69a62efda0bb31b03ac683 |
| docs/longshot2_verify/vpup-deep/scripts/pred_check.py | 2c0907e16db6a63c461cf5b8eeb7e4d5d65f8a83966b40ad7c68c3a433c6bc8b |
| docs/longshot2_verify/vpup-deep/scripts/hgca_check.py | 604cd4366c7056f00660dfc4cd5cc4994e3716d784713f43b66154c2a41a8334 |
| docs/longshot2_verify/vpup-deep/scripts/tess_template_minima.py | 042efb7886093151f2f9039360f84f65ad79e738774cefd703f2b1d2e9cac114 |
| docs/longshot_verify/dark-companion/vpup_hip_verify.py | f8de422f8f28a2b58d351d1eeda751a48b82afa01ff1a20388b6db1da8f25f0a |
| wp_longshot2/vpup/scripts/etv_fit.py | 53501bf05f4d6d3558a05e86a9b19804f88243e89d029b80fdaa0ee19cd7f945 |
| wp_longshot2/vpup/scripts/joint.py | b716505bcaf9ced5fc13e8b330374db8289f094f9323b89e92da9939cc91f09d |
| docs/longshot2_verify/vpup-deep/out/etv_alt_a.json | bd13df3f9df756773f4438a9d2f25a7843259745480b11a0fe6145440ccdfa9b |
| docs/longshot2_verify/vpup-deep/out/etv_alt_c.json | e11e5bfdd9cfad004fa26c32cccb3a4f417fbbce54c4ee8d5cb99af192c1c1fa |
| docs/longshot2_verify/vpup-deep/logs/etv_alt_b.log | 496e500387d6ba3cd0deb8e1b14048f7149c2a50625cae809bc8c2605aac2868 |
| docs/longshot2_verify/vpup-deep/logs/pred_check.log | f17206428d8037f28820e91af65f1e59a9c7a4efa1312eb06b45e44391b09480 |
| docs/longshot2_verify/vpup-deep/logs/hgca_check.log | 74a564250d80cbc8d774092b263ef7a14d0231c4760b46e956c32d02a343de9e |
| docs/longshot2_verify/vpup-deep/out/tess_minima_verify.csv | b5e72670561e92f9971fd792b8e85f84e553c5d0d1db451aa08d40bd8f5f6bca |
| docs/longshot_verify/dark-companion/out/vpup_hip_verify.json | 4c379855f7075143f8a0607cf90d70d218fd5883b60808022e37e0fc46e6704e |
| wp_longshot2/vpup/out/future_preds_mc_gplx.json | ba17ed3b3da8253e7b37114322cfc46cd089a9b906ae21cab1459d71708c1b1f |
| wp_longshot2/vpup/out/etv1_post1940_phys.npy | 9f7225b8b2578fad81f50f5a4ddbbecff1b619e2b3436b17f4f7bd3216fefb92 |
| wp_longshot2/vpup/out/etv1_post1940_best.json | 48f128b14b9ec527d26ee9ad0cbab54f2baee9de3550574b37d15bf340eff62c |
| docs/longshot2_verify/vpup-deep/out/etvprof_post1940_jit_refined.json | 8ac3ed2bda837d3db119bb025cfda74d7b7ff32b5744543cf28a8d67a90fc670 |
| docs/longshot2_verify/vpup-deep/out/etvprof_post1940_formal_refined.json | b77e8d17a5ba5820a4a04fec9b9f8b1e91b01181b3679677391eef69e780e162 |
| docs/longshot2_verify/vpup-deep/out/etvprof_pre2023_jit_refined.json | 8ccccd47d7bc4294c9086a93e4d7ec75cad0695c9b10d3d80343a265eedc929b |
| docs/longshot2_verify/vpup-deep/out/etvprof_pre2023_formal_refined.json | 7da0308cc413c4acc36ae1d4fa2da08999f83502b30ee4ba442aa1cbbfd7daf2 |
| docs/longshot2_verify/vpup-deep/out/etvprof_noS88_jit_refined.json | 53929cff669b57ffb50146ff8d3a54a83a15913b3dd8983969f7e076a42a2e89 |
| docs/longshot2_verify/vpup-deep/out/etvprof_post2004_jit_refined.json | d127c8ccfbea137db57e2b216d76dec627213a383856070a265fef02c91951cb |
| docs/longshot2_verify/vpup-deep/out/etvprof_noPE_jit_refined.json | ec9241ebf8eac2e1736ec23bf81d936dbd3b84faaec9bd0a5e48181ed63cd356 |
| docs/longshot2_verify/vpup-deep/out/etvprof_prim_jit_refined.json | 4838ef311334df86184866ef3d7d4470aaa6613c9a7bbf4776841eaf1ebb1540 |
| docs/longshot2_verify/vpup-deep/progress/vpup-deep-verify.txt (verifier progress log; companion separations, free-light-fraction range) | 683d346342927cebb7109cf86339840a6b2dcd8e08afc2b3614dc8b935056087 |
| wp_longshot2/vpup/progress/vpup-deep.txt (lane progress log; time of the O-C values) | 30d421e6cdea689ca7f40ebff161670ac4eb982e3dc7985a875a6c4592af44ec |
| wp_longshot2/vpup/logs/joint_mc_gplx.log | ff39ed28986c60c77bb75ea75178f05ac0f30ca508e9bd4e03ca1b61a923cf54 |
| wp_longshot2/vpup/logs/joint_mc_cplx.log | 5fb6ab32a53865ffa30b44640b394cf929f4f5ad2d6cfcd6828ab8f58f92efca |
| wp_longshot2/vpup/logs/joint_mc_gplx_d167.log | f4c518120ce53a5f5973a7636a504522fd091f40fadd365d755e90e45c2f6266 |
| wp_longshot2/vpup/logs/joint_mc_gplx_pma15.log | 063d10035b4390425ef8387b213877b43dfe3addda50a251d3bd629dcd27607a |
| wp_longshot2/vpup/data/gaia/bright_ipd.csv (Gaia DR3 comparison sample read by the lane; not used here) | cb102bf1476aa231a10ad96961fd98cd2df4dfa72fad2d42941d6234e8f7ec58 |

## 9. Data sources and provenance

None of these third-party inputs is shipped. Each is listed with its checksum, computed by us on 7 December 2026.

| input | provider and terms | fetched | sha256 | how to fetch it again |
|---|---|---|---|---|
| Li et al. (2026) Table 2, eclipse times (MRT `apjae4de8t2_mrt.txt`, 354 rows) | AAS/IOP journal table; no open licence established, so not shipped | 21 Nov 2026 (lane log) | d750550568d9f3a2a8bb93226b6f1a8fbad8668d9cb5ac1679acabdc39d273be | machine-readable Table 2 of doi:10.3847/1538-4357/ae4de8 |
| Hipparcos-2 intermediate astrometric data, HIP 38957 (`H038957.d`) | ESA; CC BY-NC 3.0 IGO | 21 Nov 2026 | 28e9d2097286a13f3e727093f3737e78333e3f4d6e16e6aa5a27a69e18262f4c | ESA Hipparcos-2 residual records, ResRec_JavaTool_2014.zip, https://www.cosmos.esa.int/web/hipparcos/interactive-data-access |
| Hipparcos-1 Hp epoch photometry, HIP 38957 (`hep_038957.txt`) | ESA, via CDS (VizieR I/239); CC BY-NC 3.0 IGO | 21 Nov 2026 | d7fc69789363ffee9561b6cc34925ada6128c655282a848a9c8de1cccec54199 | VizieR I/239, file hep.gz, record of HIP 38957 |
| HGCA (EDR3) row of HIP 38957 | Brandt (2021) journal catalogue via VizieR J/ApJS/254/42; terms not established, so not shipped | VizieR response dated 2026-11-21T03:03:53 | 9af1ba72410fec844fc44d40cce5dfe779583711f342438b2f444ce994095655 | VizieR J/ApJS/254/42/catalog, all columns, Gaia = 5517171678276669696 (the row of HIP 38957) |
| TESS SPOC 2-min light curves, TIC 269562415, sectors 7, 9, 34, 35, 88 | MAST (NASA); CC0 per MAST | 21 Nov 2026 (verifier log) | not kept (downloads were deleted after use) | MAST, TESS SPOC light curves for TIC 269562415 |
| Gaia DR3 source 5517171678276669696 (parallax for the HGCA test) | ESA; CC BY-NC 3.0 IGO | 21 Nov 2026 | 7620ceabe5888a5270ca3a0aafb0efe5b14a6906d3942c99dc1eb4ad7ec526f7 (the lane's one-row extract) | Gaia archive, gaiadr3.gaia_source, source_id = 5517171678276669696 |
| Gaia DR4 epoch astrometry of source 5517171678276669696 (DataLink product EPOCH_ASTROMETRY, data structure DATAMODEL_GAIA; input of the registered H6 evaluation, Section 4.8) | ESA; CC BY-NC 3.0 IGO | 7 Dec 2026, 10:22:01 UTC (stage 09 fetch log) | 6efe389162637a063258e1dc9113f13dc8d6888ad6f5f9139afe3387affa2039 (the file as fetched); the H6 evaluator read its byte-preserving per-source split (deviation R-1), 99a51c771d2f963b3e415d8eb8872e406f87def57099e2adff2b03b539e92fb5 | Gaia archive DataLink service (https://gea.esac.esa.int/data-server/data), RETRIEVAL_TYPE=EPOCH_ASTROMETRY, DATA_STRUCTURE=DATAMODEL_GAIA, RELEASE=Gaia DR4, ID=5517171678276669696 (V Pup's DR4 source id equals its DR3 id) |
| FEROS and UVES spectra (inspected only) | ESO Science Archive; https://archive.eso.org/cms/eso-data-access-policy.html | 21 Nov 2026 | not kept | ESO archive, target V Pup |
| Literature metadata and the text of Xiao et al. | NASA ADS; arXiv (2512.20087) | 21 Nov 2026 | not shipped | ADS, arXiv |

## 10. Use of AI

AI agents (Claude Code) did all of this work:
- the analysis: two lanes, on 21 November 2026;
- the adversarial checks: two separate verifier agents, each of which wrote its own code and recomputed the main
  numbers;
- the pre-registered H6 rule;
- this record. An AI agent drafted it on 7 December 2026 from the project's files and recomputed the shipped tables,
  the TESS residuals, the ΔBIC values and the checksums. Two further AI agents reviewed the draft (one for facts, one
  for claims), and an AI agent applied their findings after checking each against the project's files. On 7 December
  2026 an independent AI checker then fact-checked the revised draft against the project's files; an AI agent applied
  its corrections (among them the H6 verdict of Section 4.8), and further AI agents checked the result and repaired
  what they found.

No person reviewed this record before publication. No person is named in it except the authors of the cited papers.
The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work uses data from the TESS mission, which are public at the Mikulski Archive for Space Telescopes (MAST).
NASA's Science Mission Directorate funds the TESS mission. TESS: Ricker et al. (2015), doi:10.1117/1.JATIS.1.1.014003.

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium).
Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the
Gaia Multilateral Agreement. ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al.
2016, A&A 595, A1, doi:10.1051/0004-6361/201629272) and the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et
al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940). For the Gaia DR4 epoch astrometry behind the H6 verdict
(Section 4.8): the Gaia DR4 summary paper (Gaia Collaboration 2026, "Gaia Data Release 4: Content and properties";
https://www.cosmos.esa.int/web/gaia/dr4-papers).

Hipparcos: Credit: ESA. Hipparcos-2 data: van Leeuwen (2007), A&A 474, 653, doi:10.1051/0004-6361:20078357. Hp
epoch photometry: ESA (1997), The Hipparcos and Tycho Catalogues, ESA SP-1200.

"This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23".

HGCA: Brandt (2021), ApJS 254, 42, doi:10.3847/1538-4365/abf93c.

The eclipse times compiled by Li et al. (2026) include data from AAVSO, ASAS, BRITE and bRing (see the notes to
their Table 2).

ESO Science Archive: spectra were inspected only; terms at https://archive.eso.org/cms/eso-data-access-policy.html.

The providers' terms are summarised in the hub licence notice
sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. Gaia and Hipparcos data stay under
ESA's CC BY-NC 3.0 IGO terms and are not covered by this record's CC BY 4.0 grant. This record ships none of them.

**References.**
- Andersen, J., Clausen, J. V., Gimenez, A., & Nordstroem, B. 1983, A&A 128, 17 (cited through Budding et al. 2021).
- Budding, E., et al. 2021, MNRAS 502, 6032, doi:10.1093/mnras/stab381.
- Maccarone, T. J., Fender, R. P., Knigge, C., & Tzioumis, A. K. 2009, MNRAS 393, 1070,
  doi:10.1111/j.1365-2966.2008.14291.x.
- Li, F.-X., Qian, S.-B., Fernández Lajús, E., et al. 2026, ApJ 1001, 183, doi:10.3847/1538-4357/ae4de8.
- Qian, S.-B., Liao, W.-P., & Fernández Lajús, E. 2008, ApJ 687, 466, doi:10.1086/591515.
- Xiao, G.-Y., Feng, F., Wang, S., et al. 2026, ApJ 998, 155, doi:10.3847/1538-4357/ae314c (arXiv:2512.20087).
