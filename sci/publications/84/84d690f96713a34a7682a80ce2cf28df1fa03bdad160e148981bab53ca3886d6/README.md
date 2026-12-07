# A forward model finds about half of 477 Gaia DR3 eclipsing binaries with astrometric outer orbits aligned before selection (0.38-0.43 among catalogued ones); Tokovinin's estimator gives 0.27 on them

> **What this is.** An exploratory analysis of Gaia DR3, done on 21 November 2026 (before Gaia DR4), and a comment on a published result. Tokovinin (2026, ApJ 998, 151; arXiv:2601.05006) found that "only 22% show mutual alignment within 20°, while the rest are aligned randomly", in 371 triple stars with an inner eclipsing binary and a known outer orbit. He obtained this number by counting the catalogued systems.
>
> **Main result.** For 477 Gaia DR3 eclipsing binaries (EBs) with a Gaia astrometric outer orbit, a forward model that includes Gaia's orientation-dependent orbit selection and each orbit's correlated Thiele-Innes errors gives an aligned (near-coplanar) fraction f_al = 0.49 (68 % interval 0.44-0.54, statistical only; verifier's code; the analysis code gives 0.487 [0.436, 0.534]) for a 10-degree Rayleigh core, 0.43-0.45 at the best-fitting 4-5 degree core, and 0.49 (0.44-0.53) under Tokovinin's "within 20 degrees" definition, with a systematic uncertainty of about +-0.1. f_al is the aligned fraction before Gaia's orientation-dependent selection. Counting, including Tokovinin's 22 % and our 0.27, measures the catalogued sample, in which aligned (edge-on) outer orbits are under-represented; among the catalogued systems the fit implies roughly 0.43 (10-degree core) or 0.38 (best width), computed approximately for this record (Section 4.3). His counting estimator, applied by us to the same 477 systems, gives 0.27 +- 0.04. The aligned core is narrow (Rayleigh width 4-10 degrees preferred).
>
> **Main caveats.** The value depends on the assumed shape of the aligned component. In 16 simulations at a true 0.45 the fit returned 0.39 on average, and its 68 % intervals contained the truth in only 8, so the quoted intervals are too narrow; the verifier's overall statement is "f_al ~ 0.5 +- 0.1". A control on non-eclipsing variable stars FAILED: it gave a spurious f_al of 0.09 (0.04-0.05 after matching to the EBs, where the test has little power). Subsets of the sample (split at fixed values) range from 0.35 to 0.59; the significance split is also a test of the noise model. A broad shoulder of moderately misaligned systems cannot be excluded. We did not model Tokovinin's sample, and its overlap with ours was not checked.
>
> **Kind of result.** An estimate with a methods correction. The excess of edge-on outer orbits is a detection but is not new, and earlier work had already found compact eclipsing triples often nearly coplanar (Section 7). Triples shaped by Kozai cycles with tidal friction (KCTF) are not detected, and DR3 gives no useful limit on them.
>
> **Pre-registration.** None for this DR3 analysis. Its numbers appeared as background in our DR4 pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5 (plan App. K, K.0 and S5), which registers an exploratory DR4 repeat (S5). After DR4's release, the project's coordinating AI agent chose (2 December 2026, 15:39:50 UTC; decision log COORD (t)) the frozen reading, without DR4's supplementary NSS tables, for the S5 S_orb DPAC-orbit arm, and decision COORD (x) set that arm NOT EVALUATED, as published in sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2. So the registered S5 repeat will not be evaluated on DPAC's own DR4 orbits. The S5 lane had not run as of the project's inventory of 7 December 2026; whether its own-fit route will run is not stated in the files read for this record: COORD (x) rules only on the DPAC-orbit arm, the plan's other S_orb route (the lane's own joint fits M3, plan S5.1) is not ruled on in the decision log, and 63d50686 lists the lane as NOT RUN, needing post-release DataLink data, with a deadline of T0+14 days (16 December 2026). This record uses no DR4 data.

Written on 7 December 2026 by an AI agent (Claude Code) of the project's publishing hub, from the project's analysis report, the independent verifier's review and their output files, and, for some provenance details (Sections 2, 3, 6 and 9), the agents' session logs (not shipped; Section 8). No person reviewed it.

## 1. Question

In a hierarchical triple, an inner binary is orbited by a third star. Are the inner and outer orbits aligned (coplanar), as gas-driven formation would favour, or randomly oriented, as dynamical capture would give? When the inner binary eclipses, its orbit is seen nearly edge-on. If the outer orbit is aligned with it, the outer orbit is also seen nearly edge-on, so |cos i_out| is near 0. Gaia DR3 gives astrometric orbits, and hence i_out, for hundreds of such outer orbits.

Tokovinin (2026, Sect. 3.5) counted the excess of edge-on outer orbits (|cos i_out| < 0.3) over a uniform distribution in 371 such systems and found 22 +- 4 % aligned. The paper notes that eclipsing inner orbits may be inclined away from 90 degrees and that measurement errors affect the outer inclinations: "These effects broaden the observed distribution, so its width is an upper limit of the true mutual alignment." Its simulations found "a qualitative match to the observed histogram shape" for mutual inclinations between 10 and 20 degrees, but "do not account for the histogram broadening by measurement errors". Its Section 4.2 states that "in 3/4 of such hierarchies, even in compact ones, the relative orbit alignment is random", and sets this against earlier work that found compact eclipsing triples "often aligned within a few degrees (T. Borkovits et al. 2016; T. Borkovits 2022)".

Our question: what aligned fraction does a forward model give once Gaia's orbit selection and each orbit's errors are modelled, and is the difference from counting caused by the method or by the sample?

## 2. Data

- **Sample.** Gaia DR3 sources in the eclipsing-binary table `vari_eclipsing_binary` that also have a two-body orbit in `nss_two_body_orbit` with Thiele-Innes constants (an astrometric orbit), and whose orbital period exceeds 10 times the eclipse period. This gives 477 systems: 455 `Orbital`, 20 `AstroSpectroSB1`, 1 `OrbitalAlternative` and 1 `OrbitalTargetedSearch` solutions. Median outer period 611 d; median eclipse period 0.517 d; 10th, 50th and 90th percentiles of G 10.54, 12.98 and 14.52 mag. Their source identifiers are in `files/sample_dr3_source_ids.csv`.
- **Controls for the selection function.** 42,129 DR3 astrometric orbits (`Orbital` and `AstroSpectroSB1`, period > 20 d) of a random subset of sources, selected by `gaia_source.random_index`, with their Thiele-Innes correlation vectors (`corr_vec`). The cut was `random_index < 452500000`, about a quarter of all sources. The run that made the file was started with the argument 4, not the query script's default of 6 (a sixth), as the lane agent's session log records (Section 9). Consistently, the table contains 124 of the 475 sample EBs that have such a solution (26 %), and the verifier treated it as a 25 % sample. The 124 sample EBs are removed, leaving 42,005 orbits. After matching, their orientations define the selection function (Section 3).
- **Controls for the edge-on count.** A second table of 56,199 DR3 astrometric orbits without `corr_vec` (56,045 after removing the 154 sample EBs), used for the model-free edge-on comparison (Section 4.1) and the counting estimator on controls.
- Each control orbit is weighted to the EB distribution in cells of G (1 mag), log period (0.25 dex) and log significance (0.2 dex).

Section 9 gives the queries, fetch times and checksums. No Gaia DR4 data are used.

## 3. Methods

**Inclination from Thiele-Innes constants.** For the 2x2 matrix of the constants (A, B, F, G), the two singular values s1 >= s2 give the photocentre semi-major axis a0 = s1 and |cos i_out| = s2/s1.

**Counting estimator (Tokovinin 2026).** f = (N1 - 0.6 N2)/N, with N1 and N2 the numbers of systems with |cos i_out| < 0.3 and > 0.5. It is the excess below 0.3 over a uniform distribution, among the catalogued systems. It assumes that the non-aligned systems are uniform in |cos i_out| and that the aligned ones lie below 0.3.

**Forward model.** The probability of system j's observed |cos i_out| bin o_j is

P(o_j) = sum_t T(t) S(t) K_j(t, o_j) / sum_t T(t) S(t),

where t runs over 10 bins of the true |cos i_out|.

- T(t) is the distribution of true |cos i_out| of the EB triples before Gaia's selection: the mixture f_al T_al + f_k T_kctf + (1 - f_al - f_k) T_iso. So f_al is the aligned fraction before selection. T_iso is isotropic. T_al draws the mutual inclination from a Rayleigh distribution of width sigma (10 degrees by default) about an eclipsing inner orbit, whose |cos i_in| is uniform below (R1+R2)/a, with (R1+R2)/a uniform in 0.15-0.45, and a random node. T_kctf puts the mutual inclination near 40 or 140 degrees (60/40), after Fabrycky and Tremaine (2007). Other aligned shapes tried: Rayleigh 4-30 degrees, a uniform cap within 20 degrees ("cap20", the closest analogue of Tokovinin's definition) and a uniform 20-35 degree shoulder in place of KCTF.
- S(t) is the selection function: the relative chance that an orbit of true |cos i_out| = t gets a DR3 orbital solution (it also absorbs any non-isotropy of the controls). It is fitted by maximum likelihood to the EB-matched controls with T = T_iso. For the full sample it runs from 0.73 (edge-on) to 1.55 (face-on), relative to its mean: face-on orbits are about twice as likely to be in the catalogue.
- K_j(t, o) is system j's own noise kernel: the chance of observing bin o when the true value is in bin t. It is simulated from the system's a0, its four Thiele-Innes errors and their correlations from `corr_vec` (median |r| about 0.7, per the analysis report).
- f_al and f_k get a flat prior on the simplex (grid 0.01). Values are the median and the 16th-84th percentiles (68 %) of the marginal posterior. dlnL_al and dlnL_k are the gains in maximum log-likelihood over the best fit with f_al = 0 or f_k = 0.

**What the forward model changes, compared with counting.** (1a) Baseline: the matched controls, which have no alignment, give the counting estimator a value of -0.08 (`files/counting_estimator_this_sample.csv`), because Gaia's orbits favour face-on orientations; counting therefore starts from a negative baseline. This is a genuine bias of counting. (1b) Reference population: the forward model's f_al describes the EB triples before Gaia's selection, while counting describes the catalogued ones, in which edge-on (aligned) outer orbits are under-represented. Part of the difference is this change of reference population, not a bias (Section 4.3 gives the share among catalogued systems that the fit implies). (2) Noise: each orbit's errors move it across the 0.3 boundary. Pure-noise Thiele-Innes orbits tend to look edge-on, and measurement scatter moves truly aligned systems above 0.3. The kernels model both, system by system, with the error correlations. (3) Shape: the model fits the whole |cos i_out| distribution with an explicit aligned component, so aligned systems observed above 0.3 count as aligned. On the most precise orbits, where errors matter least, counting itself moves towards the forward-model value (Section 4.2). The separate contributions of baseline, noise and shape to the gap were not decomposed.

**How the method was fixed, and when.** The analysis lane (an AI agent) started at 07:17 UTC on 21 November 2026 and had read Tokovinin's 22 % by 07:22 UTC. Its first model (one selection weight on the observed |cos i_out|, independent simulated histograms per template, no error correlations) gave f_al = 0.52 [0.48, 0.57] for a 10-degree core at 07:36 UTC (the value its progress log reports). That script fitted 5, 10 and 20 degree cores side by side and used the 10-degree core for its control check, so 10 degrees was its reference width before any fit existed. The forward model kept that width. Before the forward model, the analysts had also seen EB fits from that first model with 5, 10 and 20 degree cores (medians 0.44-0.66 over two variants) and under robustness variants (0.46-0.55, per the analysis report). A restarted agent audited the first model from 08:21 UTC. It found KCTF signals in isotropic control orbits (Section 5.1), so it was replaced by the forward model above (script `truesel.py`). The first six forward-model runs (four control-half splits, one without error correlations, one with errors scaled by 1.2) were launched at 08:35:10 UTC and wrote their outputs, EB fits included, between 08:36:02 and 08:37:24 UTC; the lane logged at 08:37:24 UTC that they passed the control null tests and gave EB f_al 0.45-0.47. The subset, simulation, whole-half-null and width runs followed. The EB result was therefore not blind: the analysts knew Tokovinin's value and the first model's values. The change of model was driven by failures on controls, and it moved f_al little (0.52 to 0.49). Nothing was pre-registered for DR3.

The file `truesel.py` has sha256 `8be7b1e4fa43b4ed88519bc19ab8e12a562d739530a88f64949a43cdf1520f1e`, the value listed for it in the frozen-file manifest of pre-registration de487d9a (group `inputs/lane_base_texts_v15`). It was last changed at 08:37:18 UTC, when five of the six first runs had already written their outputs, EB fits included. The lane's four control-half split fits and held-out nulls (Tables 4.3 and 5.1) therefore come from an earlier version (sha256 `0bbf95c76d0c19823cc4566ccdfdc6a44b0ca83dd39bfe9a65ff9a0117b67a02`, 6,996 bytes). That version is not in the project folder, but its full text survives in the lane agent's session log (not shipped). The change at 08:37:18 UTC only wrapped the script's loop over the control splits in a function `main()` with an `if __name__ == '__main__'` guard, so that later scripts could import the file. The computation is unchanged, and applying that edit to the earlier text gives the hashed file byte for byte. The runs launched from 08:37:24 UTC on (fit with all controls, subsets, simulations, whole-half nulls, width scan) import the hashed version. The verifier's separate code gives consistent split fits (0.481-0.489) and clean held-out nulls.

**Independent check.** A second AI agent (the verifier), from 08:53 to 09:53 UTC on 21 November, re-implemented the model in its own code (`files/code/verifier/vmodel.py`). It wrote that code after reading the lane's scripts (`truesel.py` and its helper modules, 08:54-08:59 UTC, as its session log records), but did not import them; it used different binning, draws and seeds, and re-ran the counts, fits, nulls, width scan and subsets. A fresh verifier agent took over its runs at 09:36 UTC and completed the check. It used the lane's cached Gaia tables.

## 4. Results

### 4.1 Edge-on excess (model-free; not new)

228 of the 477 EBs (47.8 %) have |cos i_out| < 0.3, against 25.4 % of the matched controls; the excess is 0.224 +- 0.023 (bootstrap). Face-on orbits (|cos i_out| > 0.8) are 10.3 % against 21.1 %. The verifier recounted these exactly and found the control fraction at 0.251-0.255 under six matching schemes, including no matching. Among orbits whose simulated error of cos i_out is below 0.1 (the verifier's own error simulation), 98 of 207 EBs lie below 0.2, against 0.213 of the controls. Figure 1 (`files/fig1_abscos_histogram.png`) shows the two distributions. Tokovinin (2026) published this excess before us; Bashi and Tokovinin (2024) reported "strong evidence of mutual orbit alignment" from the Gaia DR3 outer inclinations of compact-triple candidates selected by radial-velocity and astrometric amplitudes (not by eclipses).

### 4.2 Counting estimator on our sample

| sample | N | N1 (< 0.3) | N2 (> 0.5) | f (counting) |
|---|---|---|---|---|
| all | 477 | 228 | 166 | 0.269 +- 0.036 |
| P_out < 1000 d | 427 | 214 | 138 | 0.307 +- 0.038 |
| P_out >= 1000 d | 50 | 14 | 28 | -0.056 +- 0.098 |

Tokovinin's estimator on our sample gives 0.27 +- 0.04, close to his 0.22 +- 0.04 on his sample, and it shows his trend with outer period. On the 205 EBs whose simulated error of the signed cos i_out is below 0.1 (the lane's error simulation, error correlations ignored; the verifier's gives 207), the same estimator gives 0.468 +- 0.059, while matched controls with the same cut give 0.026. More subsets are in `files/counting_estimator_this_sample.csv` (Section 8 defines its rows).

### 4.3 Forward model: aligned fraction

| fit (aligned shape, second component KCTF) | lane f_al [68 %] | verifier f_al [68 %] |
|---|---|---|
| Rayleigh 10 deg, selection from all controls | 0.487 [0.436, 0.534], dlnL_al 37.0 | 0.491 [0.441, 0.537], dlnL_al 37.7 |
| Rayleigh 10 deg, finer binning (20 true / 40 observed bins) | - | 0.485 [0.436, 0.532] |
| Rayleigh 10 deg, selection from one control half (4 lane splits, earlier code version; 3 verifier splits, 2 of them refitted with 20/40 bins: 5 fits) | 0.453-0.480 | 0.481-0.489 |
| best width (Rayleigh 4-5 deg) | 0.431 (Rayleigh 5) | 0.435 (Rayleigh 4), 0.441 (Rayleigh 5); second run 0.438, 0.445 |
| uniform cap within 20 deg (Tokovinin's definition) | 0.478 [0.428, 0.524] | 0.488 [0.438, 0.535] |

dlnL_al = 37 is the log-likelihood gain of the aligned component over none; the lane quotes it as about 8 sigma. Isotropy alone is rejected by a log-likelihood difference of 63-64 (both codes). Under Tokovinin's own definition the forward model gives 0.48-0.49: 1.8 times the counting value on the same data (0.27). His 0.22 comes from a different sample, with 113 of 371 systems at P_out > 1000 d (his Table 4), against 50 of 477 here, so a ratio against 0.22 would mix method and sample. All fits are in `files/forward_model_fits_477.csv`; Figure 2 (`files/fig2_aligned_fraction_vs_width.png`) shows them against the width.

**Which population.** f_al is the aligned fraction before Gaia's orientation-dependent selection. Counting, including Tokovinin's 22 % and our 0.27, measures the catalogued sample, in which aligned (edge-on) outer orbits are under-represented (S runs from 0.73 edge-on to 1.55 face-on). For a like-for-like comparison, this record computed the aligned share among catalogued systems that each fit implies, g = f_al A / (f_al A + f_k K + (1 - f_al - f_k) I), where A, K and I are the sums over t of T_al S, T_kctf S and T_iso S (`files/catalogued_aligned_fraction.csv`, made by `files/code/catalogued_aligned_fraction.py`). At the fitted medians, g is 0.429 (lane) and 0.433 (verifier) for the 10-degree core, 0.377 at the best 4-degree core and 0.431 for cap20 (verifier). Mapping the f_al percentiles with f_k held at its median gives roughly 0.38-0.48 for the 10-degree core and 0.33-0.42 at 4 degrees. These values are approximate: no posterior of g was computed, and they assume that S is pure selection (S also absorbs any non-isotropy of the controls). So the change of reference population accounts for about 0.06 of the gap between 0.49 and 0.27; the rest comes from the counting baseline, noise and shape (Section 3), which were not separated.

**The value to quote.** f_al = 0.49 [0.44, 0.54] (verifier; lane 0.487 [0.436, 0.534]) for the default 10-degree core, before selection, with statistical intervals only; 0.43-0.45 at the best width; about +-0.1 systematic (Section 4.6). Among catalogued systems the fit implies roughly 0.38-0.43. The mock bias of about -0.06 (Section 5.3) would raise f_al, and the variable-star control (Section 5.2) suggests a spurious contribution of up to 0.04-0.09 that would lower it. The verifier's summary is "f_al ~ 0.5 +- 0.1 stands", for "DR3 NSS-detectable compact EB triples (P_out <~ 3 yr), not for close-binary triples in general".

### 4.4 Width of the aligned core

Log-likelihood relative to the best width (verifier, `v7_dr3_width.json`): Rayleigh 4 deg 0 (best); 5 deg -0.19; 7 deg -0.85; 10 deg -2.17; 15 deg -5.01; 20 deg -8.46; 30 deg -14.21; cap20 -2.72. The lane, which tried only Rayleigh 5, 10, 20 and 30 deg and cap20, finds Rayleigh 5 deg best of those, 10 deg -1.65, 20 deg -7.99, 30 deg -13.54 and cap20 -2.17. A Rayleigh width of 4-10 deg corresponds to a median mutual inclination of 5-12 deg (verifier). Only pure Rayleigh shapes are constrained this way. With wider templates f_al rises (0.55 at 15 deg, 0.64 at 20 deg, 0.91 at 30 deg), but those shapes fit worse. Tokovinin (2026) noted that the observed width is an upper limit on the true alignment, and his simulations without errors matched mutual inclinations between 10 and 20 degrees; the fit quantifies that limit once errors are modelled.

### 4.5 KCTF: not detected

With the 10-degree core, f_k = 0.069 [0.014, 0.154] and dlnL_k = 0.00 (verifier; lane 0.075 [0.016, 0.164], dlnL_k 0.01). At the best width, f_k = 0.139 [0.052, 0.238], dlnL_k 0.75. In the lane's simulations of 477 systems, a true f_k = 0.2 gives a median dlnL_k of only 1.48, so DR3 cannot limit f_k below about 0.25. A uniform 20-35 degree shoulder in place of the KCTF template fits as well (log-likelihood -2.17 relative to the best width, the same as with KCTF), so |cos i_out| alone cannot tell KCTF from a moderately misaligned shoulder. Tokovinin (2026) also excluded, for his sample, a concentration of mutual inclinations near 39 degrees. Borkovits et al. (2016) reported from Kepler eclipse timing "a peak near I_m ≃ 40°" in mutual inclination, which they took as "strong confirmation of the operation of Kozai-Lidov cycles with tidal friction" (ADS abstract). The Gaia DR4 paper on multiple systems (Gaia Collaboration, Ségransan et al. 2026, arXiv:2612.06171) reports for 730 robust two-Keplerian astrometric solutions, with companions from stars down to giant planets, that at period ratios above 30 "a clear peak near 45 deg and a tentative one near 135 deg may be related to the von Zeipel-Lidov-Kozai effect". 474 of our 477 systems have P_out/P_in of 30 or more (computed for this record), yet DR3 gives no KCTF limit for them.

### 4.6 Subsets

| split (f_al lane / verifier) | first part | second part | difference (verifier) |
|---|---|---|---|
| outer period < 700 d / >= 700 d | 0.530 / 0.532 (N 299) | 0.374 / 0.376 (N 178) | 0.157 +- 0.101 (1.55 sigma) |
| eclipse period >= 1.5 d / < 1.5 d | 0.573 / 0.583 (N 92) | 0.427 / 0.428 (N 385) | 0.155 +- 0.106 (1.46 sigma) |
| significance > 20 / <= 20 | 0.582 / 0.589 (N 220) | 0.359 / 0.359 (N 257) | 0.230 +- 0.096 (2.39 sigma) |
| deeper / shallower eclipse (lane: split at depth 0.187; verifier: at the median) | 0.560 / 0.561 (N 237 / 238) | 0.351 / 0.362 (N 238 / 237) | 0.199 +- 0.100 (1.99 sigma) |

None of the differences reaches 3 sigma. The outer-period trend has the sign Tokovinin (2026) reports. The depth split may come from the crude model of the inner inclination (shallow eclipses mean grazing inner orbits). The significance split, the largest, also tests the noise model: if the kernels were exact, f_al would depend on orbit significance only through correlated properties such as outer period. The project's registered text (de487d9a K.0, T1) takes the significance and depth splits (0.58 vs 0.36; 0.56 vs 0.35) as the basis of a +-0.1 systematic, and we adopt that systematic. Values with intervals are in `files/subset_fits.csv` and `files/subset_differences.csv`.

## 5. Controls and checks

### 5.1 Null tests on isotropic controls (truth f_al = f_k = 0)

| model and test | N | f_al (median) | f_k (median) | dlnL_k |
|---|---|---|---|---|
| first model, 10 held-out EB-matched control sets | 1,500 | - | 0.188-0.365 | 5.6-29.5 |
| forward model, held-out EB-matched controls (lane, 4 sets; earlier code version, Section 3) | 1,500 | 0.000-0.016 | 0.010-0.057 | 0.00-0.22 |
| forward model, held-out EB-matched controls (verifier, 3 splits, 5 fits) | 1,500 | 0.000-0.011 | 0.010-0.068 | 0.00-0.67 |
| forward model, whole control half (lane, 2 sets; the second without error correlations) | 21,008; 21,129 | 0.000 | 0.009; 0.022 | 0.23; 1.35 |
| forward model, whole control half (verifier, 3 splits, 5 runs) | 20,665-20,815 | 0.000 | 0.004-0.023 | 0.00-1.43 |

Outcome: passed. The first model would have reported a false KCTF signal; the forward model has no false-alarm floor up to about 21,000 isotropic orbits. The verifier notes that these nulls test the noise model only: the controls have no aligned component, so they cannot reveal a wrong shape of the aligned component (Section 6). Details: `files/null_tests.csv`.

### 5.2 Variable-star control

Non-eclipsing control orbits flagged as photometrically variable in DR3 (truth f_al = 0), fitted with a selection function from the non-variable controls (verifier, two binnings): f_al = 0.090-0.094 unweighted (N 2,750; dlnL_al 6.9-7.9) and 0.044-0.051 after EB matching (effective N 986; dlnL_al 0.5-0.9). Outcome: FAILED for the unweighted variable-star sample (a spurious alignment signal at dlnL_al 6.9-7.9); inconclusive after EB matching, where the effective sample is small. Variability, or something correlated with it, produces a spurious alignment signal of this size, which may also affect the EBs.

### 5.3 Simulations of the 477 systems

The lane simulated 16 data sets for each of five truths, with the systems' own kernels (`files/mocks_n477.csv`; summary computed for this record in `files/mock_recovery_summary.csv`):

| truth (f_al, f_k) | mean fitted f_al | bias | 68 % intervals containing the truth | same, intervals widened by 0.011 | median dlnL_k |
|---|---|---|---|---|---|
| (0, 0) | 0.017 | +0.017 | 15 of 16 | 16 of 16 | 0.00 |
| (0.45, 0) | 0.391 +- 0.013 | -0.059 | 8 of 16 | 11 of 16 | 0.00 |
| (0.45, 0.1) | 0.415 | -0.035 | 12 of 16 | 14 of 16 | 0.65 |
| (0.45, 0.2) | 0.426 | -0.024 | 13 of 16 | 13 of 16 | 1.48 |
| (0.3, 0.3) | 0.283 | -0.017 | 11 of 16 | 12 of 16 | 3.13 |

The fit is biased low at f_al = 0.45, so the true value is probably above the quoted one. At (0.45, 0) the 68 % intervals contain the truth in only half the simulations (11 of 16 when each interval is widened by 0.011, just over the 0.01 grid step), so they are too narrow. Outcome: the simulations show a bias and under-coverage; these are caveats, not a pass.

### 5.4 The verifier's verdicts and what they changed

The verifier confirmed: the edge-on excess (not new); the first model's false KCTF signal; the forward model's clean nulls up to about 21,000 orbits (noise-model nulls only); f_al = 0.49 [0.44, 0.53] (the lane's value) "with caveats"; the narrow core and the cap20 value of 0.49 against Tokovinin's 0.22; the non-detection of KCTF; the weakness of the subset trends. It refuted the lane's forecast of DR4 power for KCTF (Section 6) and its DR4 sample-size forecast.

Changes made because of the verifier:

- **Mock bias.** The lane's own simulations give -0.06 +- 0.013 at f_al = 0.45 (with f_k = 0), not the -0.04 the lane quoted.
- **Template dependence.** f_al is 0.44 at the best width, not only 0.49.
- **Systematic.** Variable stars give 0.04-0.09 (Section 5.2).
- **Method, not data.** The verifier applied Tokovinin's estimator to our sample (0.27 +- 0.04), which shows that, on the same systems, the gap comes from the method, including the choice of reference population (Section 4.3).
- **Cause of the first model's false signal.** The lane blamed its single selection weight on the observed |cos i_out|. The verifier found that the same observed-|cos i_out| selection passes the null (held-out dlnL_k 0, 1.45, 0) when the templates share one simulated kernel and include the error correlations. With independent simulated histograms per template and no correlations, it fails (dlnL_k 24, 5, 23). The cause is Monte Carlo noise in the per-template histograms (dlnL_k fell from 24 to 9 when the draws went from 60 to 600), plus the missing correlations. The practical conclusion is unchanged: the first model must not be used.

### 5.5 Corrections to background text of pre-registration de487d9a

The plan of de487d9a (App. K) carries this analysis as background. Three statements there are corrected here; no registered rule changes.

- App. K, K.0, T1 says "mocks show a -0.04 +- 0.01 bias at f_al = 0.45", and S5.2 says "mock bias -0.04". The lane's simulations give -0.059 +- 0.013 for a truth with no KCTF (-0.035 at f_k = 0.1; Section 5.3).
- K.0 ("WHY v2") attributes the first model's false KCTF signal to "one selection weight on the OBSERVED |cos i_out|". The cause was Monte Carlo noise in per-template histograms plus missing error correlations (Section 5.4).
- The S5 header says "The DR3 aligned-fraction result is already published (Tokovinin 2026 at 5.4 sigma; Bashi+2024; Czavalinga+2023 are credited)". What Tokovinin (2026) published is the edge-on excess and a counting estimate of 22 +- 4 %. The forward-model value given here (0.43-0.49 before selection) is not in that paper; it was published only as background in de487d9a's own App. K.0 (Section 7).

The DR4 rule S5.3 (TR2) of that plan already includes the verifier's later finding that a fixed 10-degree aligned template creates false KCTF signals when the true core is broader or has a 20-35 degree shoulder (in DR4-like simulations at N = 5,000 a true Rayleigh-20 core gave dlnL_k 21-26 with no KCTF present). S5.3 registers a width-profiled statistic and a misspecification null instead.

After DR4's release, the project's coordinating AI agent (which sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2 identifies as the coordinating agent of the publishing hub's session) chose, on 2 December 2026 at 15:39:50 UTC (decision log COORD (t)), the frozen reading without DR4's supplementary NSS tables for the S5 S_orb DPAC-orbit arm, and decision COORD (x) set that arm NOT EVALUATED, as published in 63d50686 (its Sentence G and the paragraph after it). So the registered S5 repeat will not be evaluated on DPAC's own DR4 orbits. 63d50686 also lists the S5 triples lane as NOT RUN. Nothing in this record should be read as saying that a DR4 repeat will test this result.

## 6. Limitations

- **Reference population.** f_al describes EB triples before Gaia's orientation-dependent selection; counting describes the catalogued ones. The share among catalogued systems that the fit implies (roughly 0.38-0.43) was computed for this record at the fitted values only, assuming that S is pure selection (Section 4.3). The separate contributions of baseline, noise and shape to the rest of the gap were not decomposed.
- **Shape of the aligned component.** f_al depends on it (0.43 to 0.49 over the preferred widths; higher for broader shapes that fit worse). DR3 constrains only pure Rayleigh widths and cannot exclude a shoulder or tail of moderately misaligned systems.
- **Noise model and systematic.** The significance split (0.58 vs 0.36, 2.39 sigma) also tests the noise model; with exact kernels f_al would depend on significance only through correlated properties. We adopt the +-0.1 systematic of the project's registered text (Section 4.6).
- **Inner-orbit model.** The eclipse condition is modelled crudely, with (R1+R2)/a uniform in 0.15-0.45; the depth split (Section 4.6) may reflect this. A different eclipse-geometry prior was tried only in the verifier's DR4-like simulations, where it changed nothing.
- **Selection function and eclipse-driven orbits.** S(t) comes from non-eclipsing orbits matched in G, period and significance. It assumes that Gaia's orientation-dependent selection is the same for EB hosts. Eclipses and blended neighbours move the light centre (Czavalinga et al. 2023b modelled such jumps in the Gaia orbits of four triply eclipsing triples) and can produce or distort DR3 orbit solutions. For a blended neighbour the shift lies along one fixed sky axis, and motion confined to one axis fits as an edge-on orbit, which would count as aligned. The 477 orbits were not screened for this; the variable-star control (Section 5.2), which failed, is the only related check, and it suggests an effect of up to 0.04-0.09.
- **Bias and coverage.** The fit is biased low by about 0.06 at f_al = 0.45, and its 68 % intervals are too narrow (8 of 16 simulations; Section 5.3).
- **Code version.** The lane's four control-half split fits ran an earlier version of `truesel.py` that is not in the project folder. Its text survives in the lane agent's session log, and it differs from the hashed version only by a wrapper that makes the script importable; the computation is the same (Section 3). The verifier's separate code gives consistent values.
- **Control table.** The `random_index` cut of the controls with correlations (`random_index < 452500000`) is recorded only in the lane agent's session log, not in the project folder (Sections 2 and 9). The fits use the table as it is.
- **Sample and scope.** The 477 systems are DR3 EBs with a Gaia astrometric orbit (median outer period 611 d). Tokovinin's 371 systems come from the Multiple Star Catalogue (MSC), with visual or astrometric outer orbits; most were found by matching eclipsing-binary catalogues with Gaia orbits (Czavalinga et al. 2023a). A DR3 selection function does not apply to the visual orbits, and a larger share of his systems has P_out > 1000 d (113 of 371 against 50 of 477). Their overlap with ours was not checked. The result applies to compact EB triples that Gaia DR3 can detect, not to all close-binary triples.
- **Coplanar in either sense.** |cos i_out| cannot tell prograde from retrograde alignment.
- **KCTF.** Not constrained by DR3. The verifier showed that the lane's DR4 power forecast held only for a fixed, correctly specified template; with the width profiled, DR4 at a realistic 3,000-6,000 systems would give at best about a 3-sigma hint for f_k = 0.2.
- **Review.** AI agents did and checked this work; no person reviewed it, and it is not peer reviewed.

## 7. What is new and what is not

- **Not new.**
  - The excess of edge-on outer orbits in EB triples (Tokovinin 2026, at 5.4 sigma in 371 systems).
  - Evidence of mutual alignment from Gaia DR3 outer inclinations of compact-triple candidates selected without eclipses (Bashi and Tokovinin 2024, who report "strong evidence of mutual orbit alignment").
  - That many compact eclipsing triples are nearly coplanar. Tokovinin (2026, Sect. 4.2) writes that "The compact eclipsing triples have a preferentially flat architecture and are often aligned within a few degrees (T. Borkovits et al. 2016; T. Borkovits 2022)", and calls his Sect. 3.5 result "at odds with this view". For DR3-detectable compact EB triples, our forward-model value sides with the earlier view. Borkovits et al. (2016) also report a peak near 40 degrees that they attribute to KCTF (Section 4.5), which DR3 neither detects nor excludes. In a recent study of eight triply eclipsing triples, "all of the triples are nearly coplanar, with mutual inclination angles of <=2.5deg" (Borkovits et al. 2026); that sample is selected by triple eclipses.
  - Building such samples by matching eclipsing binaries to Gaia DR3 orbits (Czavalinga et al. 2023a).
  - The dependence on outer period (Tokovinin 2026).
  - That errors broaden the observed distribution, so that its width is an upper limit on the true alignment (Tokovinin 2026).
  - A population-level method for mutual inclinations from astrometric orbits: Delisle (2026) proposes "a hierarchical Bayesian framework" to recover the mutual-inclination distribution of three-body systems with astrometric orbital solutions (a different observable, aimed at Gaia DR4), tested on simulations.
  - In Gaia DR4, 730 robust two-Keplerian solutions show that "alignment is strongly favored" and that compact systems (period ratio < 30) "are more closely aligned" (Gaia Collaboration, Ségransan et al. 2026), for a different population.
- **New, to our knowledge.** A forward model for |cos i_out| of EB triples with selection on the true inclination and per-system correlated Thiele-Innes errors. It passes noise-model nulls on up to about 21,000 isotropic control orbits, fails a null on the 2,750 variability-flagged control orbits, and cannot test the shape of the aligned component. With it, the aligned fraction of these 477 systems is 0.43-0.49 before selection, against 0.27 from counting on the same systems (roughly 0.38-0.43 among the catalogued systems, Section 4.3), and the aligned core is narrow (Rayleigh 4-10 degrees), which quantifies Tokovinin's upper limit on the width. His estimator itself behaves as described: on our sample it gives 0.27 +- 0.04, close to his 0.22 +- 0.04. What this analysis questions is reading the counting value as the fraction of aligned systems. In our 477 DR3 systems, once selection and errors are modelled, about half are aligned (before selection). We did not model his 371 systems, whose outer orbits are visual or astrometric orbits from the MSC and which have a larger share with P_out > 1000 d (113 of 371 against 50 of 477); whether his value would change by the same amount is not tested. Nothing here concerns the paper's main sample of 278 resolved triples.
- **Prior-art search.** The lane logged 17 ADS queries and the verifier 4 (its log; its review says 3), all on 21 November 2026. On 7 December 2026 the publishing hub searched a local copy of arXiv's metadata (titles and abstracts; its newest entries are dated 3-4 December 2026) for astro-ph papers that first appeared or were updated from 1 November 2026, with two queries: (mutual inclination, coplanar, orbit alignment, mutual alignment or aligned) together with (triple, tertiary, three-body, hierarchical, two-Keplerian or outer orbit), 7 hits; and (eclipsing with Gaia and inclination or triple), Thiele-Innes, (Kozai with triple) or author Tokovinin, 8 hits. Two are relevant and cited above: Delisle (2026), whose arXiv version is dated 17 November 2026, before the lane's search, which missed it; and the Gaia DR4 paper (December 2026). The others concern single systems or other topics. ADS was not searched again, so journal-only papers after 21 November may be missed.
- **Already in our records.** The DR3 numbers (f_al 0.49 [0.44, 0.53], the lane's value; the null tests, the subset and KCTF values) appeared as background in de487d9a, App. K (K.0, S5). Its S5 header says "The DR3 aligned-fraction result is already published"; that sentence refers to the edge-on excess and its counting estimate, and the forward-model value, which differs from the published 22 %, was published only in de487d9a's own App. K.0 (Section 5.5). This record adds the comparison with Tokovinin's estimator, the share among catalogued systems, the width profile, the verifier's checks and corrections, and the tables.

## 8. Files

All files under `files/` were made for this record from the project's output files, or copied from them as stated. sha256 values were computed by script.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | SCI baseline licence (exact copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/sample_dr3_source_ids.csv` | Gaia DR3 source identifiers of the 477 EBs (identifiers only) | `21c8aa3857d474807cbf435b6dba7c1d261a83423849c1550093ba1a6fe31445` |
| `files/abscos_histogram_eb_vs_controls.csv` | counts of the 477 EBs and of the reweighted matched controls in 10 bins of the absolute cosine of i_out (aggregates; Figure 1) | `8cbeec8ac1539bcf22f9d1db177c20419b852433aab9b2f1da078c70c2d2bf12` |
| `files/counting_estimator_this_sample.csv` | Tokovinin's counting estimator on our sample and subsets (N, N1, N2, f, sigma, z), and for three rows the matched controls' value (reweighted; all, sig_cos<0.1, sig_cos<0.2). sig_cos is the simulated error of the signed cos i_out (the cut used in Section 4.2); sig_abscos is the simulated error of the folded absolute cos i_out, a different cut not used in the text. Both from the lane, without error correlations | `ea0e70c5aed18eb76f85ad10170479ce18c7adbc5b64f48b92ab929b8d513827` |
| `files/forward_model_fits_477.csv` | every forward-model fit of the 477 EBs from both codes: template, f_al and second-component percentiles, dlnL values (Figure 2) | `4a821f007c21823f377ebe02232ac82520e055f85bf918f046ce377f05917eb6` |
| `files/catalogued_aligned_fraction.csv` | aligned share among catalogued systems implied by the fits, in seven rows: the lane's 10-degree fit, with the stored templates of each of its four split runs, and the verifier's 10-degree, 4-degree and cap20 fits, at the fitted medians and at the f_al percentiles with f_k at its median; approximate (Section 4.3) | `c51d689e696768495fd97240fd8cfcb58bff44b0446dba2ea4e4b4d4cf67f920` |
| `files/subset_fits.csv` | forward-model fits of the sample subsets, both codes | `f897a625dc6cf8d45b0b9e52d855fc441e79453289258000449d5e5bcd6ff96d` |
| `files/subset_differences.csv` | differences of f_al between the parts of each split (verifier) | `3040de9791cf4c0fb5890ff25b2f7ac40b44cc0d859de1d00f5220aa82de81cb` |
| `files/null_tests.csv` | fits of isotropic and variability-flagged control orbits, first model and forward model, both codes | `0bbc13da6af09b1a5d8c138d2b0c4309d144abc4d80f32747c17957942e9147c` |
| `files/mocks_n477.csv` | the lane's 80 simulated data sets of 477 systems and their fits (copied unchanged from the project's out/truesel_mocks.csv) | `68703e7d69bc04801b770ab3ac08a8cfd360a80ed6794e3c884f9311b06e17d0` |
| `files/mock_recovery_summary.csv` | bias and 68 % coverage per simulated truth, computed for this record from mocks_n477.csv. f_al_68_coverage_strict counts fa_lo <= truth <= fa_hi; f_al_68_coverage_tol0011 widens each interval by 0.011 on both sides. Section 5.3 uses both | `e27e3efe7fe4c825c948e9c2737362f39f3b73b9fe3481ed6ad9d853c78e1928` |
| `files/fig1_abscos_histogram.png` | Figure 1, made by files/code/make_figures.py | `5f87082562b1cb13f2fd88de9771bf8ef306cf0823137de9201556dcbf7f1daf` |
| `files/fig2_aligned_fraction_vs_width.png` | Figure 2, made by files/code/make_figures.py | `7b74ad41cdeb9d12f028b8df4788e6b5559f17408259e7fe9dc4b8a7fe7734d3` |
| `files/code/make_figures.py` | makes the two figures from the CSV files above (written for this record) | `05e94130ef96f207b3e83ffc7f5fb588fc59c4809dfaa3c21ef683f3caf32360` |
| `files/code/catalogued_aligned_fraction.py` | computes files/catalogued_aligned_fraction.csv from the project's fit outputs (written for this record; uses only the template function of the verifier's vmodel.py, no Gaia data) | `effff7de981fce7fdc589c7db85d490c9bf1157e701b033415963e23792011d1` |
| `files/code/verifier/vmodel.py` | the verifier's separate forward model (kernels, templates, selection fit, mixture fit); paths redacted | `c62b469b4baf1801fb67d9797acd2b617baf1404ebadf6f940e26d5d4cb5533d` |
| `files/code/verifier/v1_counts.py` | verifier: edge-on counts, matching variants, counting estimator, precise subsample, bootstrap; paths redacted | `95893bfc2915c676f80e27d08d57f891b2e635d36ac8d315b2888912a7bcb0e3` |
| `files/code/verifier/v2_nulls.py` | verifier: EB fit, held-out and whole-half nulls, variable-star null; paths redacted | `a1684e76d1ee1813cdfb3f28da01b762496739a815188b68213902460d234449` |
| `files/code/verifier/v7_dr3_width.py` | verifier: width scan, cap20, shoulder alternative; paths redacted | `3a1d8fdbc565378372dba3851e94374e0967d42bd088e937e5b6b07032558fbe` |
| `files/code/verifier/v10_subsets.py` | verifier: subset fits and second width scan; paths redacted | `1b9588910af1d14f4843b2e235bca6142f3202fbb4233d394151d0e20ac0f01a` |

**Redaction of `files/code/verifier/`.** These five files are the verifier's scripts, copied with only these changes: absolute local paths were replaced by relative ones (the data folder by `data`, the script folder by `.`, and the output folder by `.` or the bare output file name). Nothing else was changed. They read the Gaia tables of Section 9, which are not shipped. The sha256 of the originals as they are in the project:

| verifier script (project folder `docs/galaxy_verify/triples/scripts/`) | sha256 of the original |
|---|---|
| `vmodel.py` | `1a688ec37cf5ab5d33b264e1060b6c70415488a4d52a56ef9108f2f1a3d0dd60` |
| `v1_counts.py` | `1587106ab973c33fc4b8a8079bf64ea18a9ebb36c6849060208cf75f303b38a4` |
| `v2_nulls.py` | `db10d1f736d7bbe355dcc89645bcbc54aefad0a0f93e2fb330454d2b61ea9a1e` |
| `v7_dr3_width.py` | `44122466fa979cb179d75f08ecc00af45c8dc69ada769fa8a71aa21c814e96d0` |
| `v10_subsets.py` | `5edef7fdbc048013a089520f244670db342756236bb2612c8577d2e7873202d2` |

**Project files cited but not shipped** (they hold absolute paths, agent and account details, or Gaia archive values). sha256 of each as read on 7 December 2026:

| project file | what it is | sha256 |
|---|---|---|
| `wp_galaxy/triples/REPORT.md` | the analysis lane's report | `f21bfbdff8ec0670a91581ef0363bdca2366a2e85dd343e2670d662bcf7d8563` |
| `docs/galaxy_verify/triples/REVIEW.md` | the verifier's review with claim-by-claim verdicts | `523729f22b47b0828be1f847bccbb834c7c0d7f7a00eddc6134c0f62babff5bf` |
| `wp_galaxy/triples/out/audit_summary.json` | lane: forward-model fits, splits, subsets, nulls, first-model nulls | `82aa0f3634cb23d4697ee7061de565a5e99223f7f7d4e0abb8a5b23f0283e594` |
| `wp_galaxy/triples/out/dr3_iout_summary.json` | lane: counts, counting estimator, histograms | `20679e1065dce41667d7fd301ed62b1b5165ddb7a20937218acae6644d9e2ff4` |
| `wp_galaxy/triples/out/truesel_width.json` | lane: width scan | `d90f18bd4770b1a15c3888ae2fde464d5b060f2c422d6ceed621151e7918c2d4` |
| `wp_galaxy/triples/out/truesel_subsets.json` | lane: subset fits | `fb0701a5017b62770ef9ad850e5c223f8d70e449dc02c5d0ca2545eccfd383f3` |
| `wp_galaxy/triples/out/truesel_corr_s0.json` | lane: control-half split run 0 (earlier code version; its templates are used in Section 4.3) | `ea2b4ac6a17afe05d2beac8ff607b421ffa1e5dfe6c1db1b5514c7a00a360323` |
| `wp_galaxy/triples/out/truesel_corr_s1.json` | lane: control-half split run 1 (as above) | `25d97d354b5f28e9ae5c1f0d51d324ed0d392de097dde8024d459ba4387be764` |
| `wp_galaxy/triples/out/truesel_corr_s2.json` | lane: control-half split run 2 (as above) | `04add6c9e3abb929e26c5adfc0c6407cdd122e2d556aa2e70bf2fa12793fdc40` |
| `wp_galaxy/triples/out/truesel_corr_s3.json` | lane: control-half split run 3 (as above) | `76e532a069860623b58b8b77fe6e120f36fa685195eb1034204339d0a06d71bb` |
| `wp_galaxy/triples/out/truesel_mocks.csv` | lane: simulations (shipped unchanged as files/mocks_n477.csv) | `68703e7d69bc04801b770ab3ac08a8cfd360a80ed6794e3c884f9311b06e17d0` |
| `wp_galaxy/triples/out/prereg_triples_v2.txt` | lane text cited verbatim in de487d9a App. K.0 | `00825a9141e3644d54d77456a9e47372d4676ace6fff84602968ffe006b43a5c` |
| `wp_galaxy/triples/progress/triples.txt` | lane: progress log (run times quoted in Section 3) | `1014b58c89e755c39cd674529d274a3ce4437ffb039041f0024e10c1fa3d6415` |
| `docs/galaxy_verify/triples/v1_counts.json` | verifier: counts and counting estimator | `8b9d4caee7541af6a2e4b54756dc55de9b19cb16ba383ef745d2ff98241e1673` |
| `docs/galaxy_verify/triples/v2_nulls_A.json` | verifier: EB fit and nulls, 10/25 bins | `1d959ee3f4c9588e4a97f050cdd9494527e20f6979f776ee62a8059564dd7f30` |
| `docs/galaxy_verify/triples/v2_nulls_B.json` | verifier: EB fit and nulls, 20/40 bins | `cfbe5a772d2451a33a36785764a8c37937b24f8994ab43a5731143c3dd1b9ea4` |
| `docs/galaxy_verify/triples/v7_dr3_width.json` | verifier: width scan | `8196e6ed1bdb8d8e35657fa554e9fe369e41a9be6447ba7de506c4bb1cce9360` |
| `docs/galaxy_verify/triples/v10_subsets.json` | verifier: subsets and second width scan | `a58f160cd7ba66f1e8f10fbe565ae29ddb15ca3a2f67a5785a96ebe4b40136b1` |
| `wp_galaxy/triples/scripts/truesel.py` | lane: forward model (listed in the de487d9a manifest) | `8be7b1e4fa43b4ed88519bc19ab8e12a562d739530a88f64949a43cdf1520f1e` |
| `wp_galaxy/triples/scripts/truesel_subsets.py` | lane: subsets and simulations | `447f1c5ff739adc74644c05c5b1c27fb75c039f28254061fb68869eba9ab6e48` |
| `wp_galaxy/triples/scripts/truesel_width.py` | lane: width scan | `5bf057f344f311d7297538022f99636a3d2f9ada7ee51c540ac448d83e86066a` |
| `wp_galaxy/triples/scripts/truesel_bignull.py` | lane: whole-half nulls | `7a2c0c579e7c1e2315569ffa228dedb1a03dbe01b13c4e5518665e543eaca95c` |
| `wp_galaxy/triples/scripts/dr3_iout.py` | lane: inclinations, counts, counting estimator | `d862cefe54cd3df9f9fb8460e5641313e117636714027f0fd69cd24e937385fa` |
| `wp_galaxy/triples/src/mixfit.py` | lane: templates and first model | `f613f79a7f358150898876fd1be19268e8867e58fc025b7cf0a371d808543174` |
| `wp_galaxy/triples/src/mixfit_corr.py` | lane: correlation matrices from corr_vec | `14c5cce8c09b56482de3c1423d3ba587aa91ef4aaad025b01570274849dceaac` |
| `wp_galaxy/triples/src/tri.py` | lane: geometry helpers | `7733c08c38a10170e22325b73af99df55f03ec20377b5d70ffabc2b47ce7f8b6` |
| `wp_galaxy/triples/scripts/tap_eb_nss.py` | lane: Gaia archive query script for the EB sample (its asynchronous job failed; Section 9) | `f5197b2c6e6278f3f1498eef938fdfc892cdd5f856b4c42d78be7bc0d3bd9e72` |
| `wp_galaxy/triples/scripts/tap_control_corr.py` | lane: Gaia archive query for the controls with correlations | `bc67c35d5f589a06f0db655fbde81c3df3a8b18c26f4c5038bfb24dd9e500880` |
| `wp_galaxy/triples/data/dr3_eb_x_nss_orbit.csv` | Gaia DR3 rows: EBs with NSS two-body orbits (CC BY-NC; not shipped) | `2cc1f7e5cfb361f8c017fb6a81169b5c2cebd7050cf31e94198f774b1f266764` |
| `wp_galaxy/triples/data/dr3_nss_orbits_control_corr.csv` | Gaia DR3 rows: control orbits with corr_vec (CC BY-NC; not shipped) | `d8e02f0af6041cca6cf76c7ae7f5da242c35dbcfc6ac9a6163677c7880b5ccdf` |
| `wp_galaxy/triples/data/dr3_nss_astro_orbits_control.csv` | Gaia DR3 rows: control orbits without corr_vec (CC BY-NC; not shipped) | `025f34cd25feb654b1390b49a76fa895bd32b7a5b49b116490561bd4bf442f43` |
| `docs/notes/unpublished_results_inventory_20261207.md` | the project's inventory of unpublished results (section 27 is this result) | `0b298a51731736515cdaf1ad64712d6c5aca93cef8b5e2b45e365c829c97fde4` |

**Agent session logs cited but not shipped.** Some provenance details come from the session logs of the two analysis agents and of the verifier, which are kept outside the project folder and hold agent and account details: the earlier text of `truesel.py` and the 08:37:18 UTC edit to it (Sections 3 and 6), the argument 4 of the run that made the controls with correlations (Sections 2, 6 and 9), the synchronous queries for the EB sample and the controls without correlations (Section 9), and the verifier's reading of the lane's scripts at 08:54-08:59 UTC (Section 3). They are not shipped and have no checksums here.

## 9. Data sources and provenance

All inputs come from the ESA Gaia archive (TAP service at gea.esac.esa.int), Gaia DR3, and are under CC BY-NC 3.0 IGO. None is shipped.

- **EB sample** (`wp_galaxy/triples/data/dr3_eb_x_nss_orbit.csv`, 3,581 rows, file time 2026-11-21 07:25:34 UTC). The script `wp_galaxy/triples/scripts/tap_eb_nss.py` submits an asynchronous job with `SELECT n.*, <eclipse columns>, <source columns> FROM gaiadr3.vari_eclipsing_binary AS e JOIN gaiadr3.nss_two_body_orbit AS n ON n.source_id = e.source_id JOIN gaiadr3.gaia_source AS g ON g.source_id = e.source_id`, with eclipse columns from `e` (frequency, model type, global ranking, eclipse depths, durations and phases) and source columns from `g` (position, parallax, proper motion, G, BP-RP, RUWE and others). Its log records that this job failed ("Job is not active"), and the lane's log at 07:25:40 UTC says "sync queries instead". The file was fetched at 07:25:24 UTC by a synchronous query (maxrec 100000). That query is not in the project folder, but the first lane agent's session log preserves it: `SELECT <orbit columns>, <eclipse columns>, <source columns> FROM gaiadr3.vari_eclipsing_binary AS e JOIN gaiadr3.nss_two_body_orbit AS n ON n.source_id = e.source_id JOIN gaiadr3.gaia_source AS g ON g.source_id = e.source_id WHERE n.nss_solution_type <> 'EclipsingBinary'`. It uses the script's eclipse and source columns and lists 30 orbit columns explicitly: `n.source_id, n.nss_solution_type, n.period, n.period_error, n.eccentricity, n.eccentricity_error, n.t_periastron`, the Thiele-Innes constants A, B, F, G with their errors, C and H, then `n.semi_amplitude_primary, n.semi_amplitude_secondary, n.mass_ratio, n.inclination, n.arg_periastron, n.significance, n.goodness_of_fit, n.efficiency, n.flags, n.parallax AS nss_parallax, n.parallax_error AS nss_parallax_error, n.corr_vec, n.bit_index`. Two of these columns are renamed. The `WHERE` clause drops DR3's EclipsingBinary solutions, which carry no Thiele-Innes constants, so it does not change the 477 systems, but it determines the 3,581 rows. Cuts applied afterwards: `a_thiele_innes` not null, and `period > 10 / frequency`.
- **Controls with correlations** (`wp_galaxy/triples/data/dr3_nss_orbits_control_corr.csv`, 42,129 rows, file time 2026-11-21 08:25:02 UTC). Query in `wp_galaxy/triples/scripts/tap_control_corr.py`: `SELECT n.source_id, n.nss_solution_type, n.period, n.eccentricity, n.significance, n.a_thiele_innes, n.a_thiele_innes_error, n.b_thiele_innes, n.b_thiele_innes_error, n.f_thiele_innes, n.f_thiele_innes_error, n.g_thiele_innes, n.g_thiele_innes_error, n.corr_vec, g.phot_g_mean_mag, g.parallax, g.ruwe, g.phot_variable_flag FROM gaiadr3.nss_two_body_orbit AS n JOIN gaiadr3.gaia_source AS g ON g.source_id = n.source_id WHERE n.nss_solution_type IN ('Orbital', 'AstroSpectroSB1') AND g.random_index < {int(1.81e9 // mod)} AND n.period > 20`, where `mod` is the script's first command-line argument (default 6, which gives 301666666). The run that made the file (launched 08:23:04 UTC) used the argument 4, so the cut was `g.random_index < 452500000`, about a quarter of the sources. This is recorded in the lane agent's session log, not in the project folder. A first run at 08:21:42 UTC used the default 6 with an earlier `MOD(n.source_id, 6) = 1` clause in place of the random_index clause, and it returned no rows.
- **Controls without correlations** (`wp_galaxy/triples/data/dr3_nss_astro_orbits_control.csv`, 56,199 rows, file time 2026-11-21 07:27:39 UTC). Its query is not in the project folder; the first lane agent's session log preserves it (07:26:56 UTC, synchronous, maxrec 400000): `SELECT n.source_id, n.nss_solution_type, n.period, n.period_error, n.eccentricity, n.significance, n.goodness_of_fit, n.a_thiele_innes, n.a_thiele_innes_error, n.b_thiele_innes, n.b_thiele_innes_error, n.f_thiele_innes, n.f_thiele_innes_error, n.g_thiele_innes, n.g_thiele_innes_error, g.phot_g_mean_mag, g.bp_rp, g.parallax, g.ruwe, g.phot_variable_flag FROM gaiadr3.nss_two_body_orbit AS n JOIN gaiadr3.gaia_source AS g ON g.source_id = n.source_id WHERE n.a_thiele_innes IS NOT NULL AND g.random_index < 600000000` (about a third of all sources). It holds DR3 astrometric orbital solutions (`Orbital`, `AstroSpectroSB1`, `OrbitalAlternative`, `OrbitalAlternativeValidated`, `OrbitalTargetedSearch`, `OrbitalTargetedSearchValidated`) with Thiele-Innes constants and errors, period, eccentricity, significance, G, BP-RP, parallax, RUWE and the variability flag.
- **To re-fetch:** run the queries above on the Gaia archive (for the controls with correlations, use the argument 4, i.e. `g.random_index < 452500000`; another cut gives another random subset). The sha256 of the three files as the project holds them are listed in Section 8.
- **Literature:** Tokovinin (2026), read from the arXiv version (arXiv:2601.05006v1); journal reference and DOI from the project's ADS metadata. Bashi and Tokovinin (2024) and Borkovits et al. (2016): the project's ADS queries of 21 November; Borkovits et al. (2016) and Borkovits (2022): also Tokovinin's reference list. Czavalinga et al. (2023b): the project's published correction sci:sha256:699bbb2270be50ca7903e2e3348fc223c2e147bce424bb3de84b2ac2262a0755 (its overlap table). Delisle (2026), Gaia Collaboration, Ségransan et al. (2026) and Borkovits et al. (2026): local arXiv metadata, read on 7 December 2026.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the analysis lane (a first agent, then a second agent that audited and fixed it), the independent verification by separate AI agents with their own code (one, then a replacement that adopted its runs), and the writing of this record by an AI agent of the publishing hub, which computed the record's tables, figures and checksums from the project's files, computed the share among catalogued systems (Section 4.3) and ran the 7 December prior-art search. The verifier is the project's adversarial check; Section 5.4 lists what it changed. No person reviewed the analysis or this record before publication. The publishing hub signs and publishes the record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272) and the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

Literature, with the short quotations used above:

- Tokovinin, A. 2026, "Mutual Orbit Alignment in Resolved Triple Systems", ApJ 998, 151, doi:10.3847/1538-4357/ae3682, arXiv:2601.05006.
- Bashi, D. and Tokovinin, A. 2024, "Searching for compact hierarchical triple system candidates in astrometric binaries and accelerated solutions", A&A 692, A247, doi:10.1051/0004-6361/202452637.
- Borkovits, T., Hajdu, T., Sztakovics, J., et al. 2016, "A comprehensive study of the Kepler triples via eclipse timing", MNRAS 455, 4136, doi:10.1093/mnras/stv2530.
- Borkovits, T. 2022, "Eclipsing Binaries in Dynamically Interacting Close, Multiple Systems", Galaxies 10, 9, doi:10.3390/galaxies10010009.
- Borkovits, T., Rappaport, S. A., Torres, G., Tokovinin, A., et al. 2026, "Eight new, triply eclipsing triple star systems", A&A 716, A23, doi:10.1051/0004-6361/202662981, arXiv:2610.31200.
- Czavalinga, D. R. et al. 2023a, "New compact hierarchical triple system candidates identified using Gaia DR3", A&A 670, A75, doi:10.1051/0004-6361/202245300.
- Czavalinga, D. R. et al. 2023b, "Four New Compact Triply Eclipsing Triples found with Gaia and TESS", MNRAS 526, 2830, doi:10.1093/mnras/stad2759, arXiv:2309.01639.
- Delisle, J.-B. 2026, "Unveiling the mutual inclination distribution in astrometric surveys", A&A 715, L26, doi:10.1051/0004-6361/202662649, arXiv:2611.22454.
- Gaia Collaboration, Ségransan, D., et al. 2026, "Gaia Data Release 4 : Exploring the brown-dwarf desert and the architectures of multiple systems from stellar companions down to giant planets", accepted for A&A, arXiv:2612.06171.
- Fabrycky, D. and Tremaine, S. 2007, ApJ 669, 1298, doi:10.1086/521702.
