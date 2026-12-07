# A Gaia DR2-DR3 proper-motion model of 234 candidate 2+2 quadruples fits each of 11 DR3 NSS solutions (scale 1.07 +- 0.07); in 106 RUWE <= 1.4 targets its priors predict 9.2-9.7 changes, 2 seen

> **What this is.** An exploratory analysis of Gaia DR2 and DR3 data, done on 21 November 2026, before Gaia DR4. We predicted the change in Gaia proper motion between DR2 and DR3 for the targets of our 2+2 quadruple project from the project's outer-orbit priors, and compared it with what Gaia measured.
>
> **Main results.** (1) For each of the 11 Gaia DR3 non-single-star (NSS) solutions on targets whose DR2-to-DR3 change is significant, the forward model agrees within 3 sigma (residual chi2 below a 2-degree-of-freedom 3-sigma cut). Jointly, however, the scatter exceeds the errors (chi2 24.8 for 10 degrees of freedom, p = 0.006; 41 for 10, p = 1e-5, in the verifier's re-implementation), and TGV-196's amplitude ratio (0.57 +- 0.13) is 3.3 sigma below 1. The fitted amplitude scale is 1.083 +- 0.033 (formal); with the error inflated for the scatter, the verifier's re-implementation gives 1.072 +- 0.066, and we quote 1.07 +- 0.07. The verifier rated this check plausible. (2) 17 of 234 targets show a significant change. Field stars of the same RUWE predict 17.2-19.4, so the targets show no excess beyond what RUWE already says. (3) In the 106 targets with RUWE <= 1.4, the priors predict 9.2-9.7 significant changes and 2 are seen (Poisson-binomial P 0.0008 and 0.0005 for the two noise models; split chosen after looking; 2 events). The data cannot tell whether the cause is the orbit size, the wobble factor cw (light and mass ratios), or orbital phase and period (forecast lane). (4) For TGV-119, the forecast prior built on the project's unvalidated narrow-grid light-travel-time (LTTE) solution predicts a DR2-to-DR3 change of 0.44 (0.27-0.67) mas/yr; 0.017 +- 0.039 mas/yr is seen (log10 Bayes factor -3.1 to -3.4 against no change). The data mainly lower the wobble factor cw (0.24 to 0.13). The A-B separation in 2016, |Delta(2016)|, moves only from 8.5 to 7.8 mas, and the 5.5-yr orbit, whose period is a single grid point that these data cannot test, survives with the lower cw (forecast lane). The likely cause is the mass fraction q_B = 1/3 implied by the LTTE amplitude ratio (verifier).
>
> **Main caveats.** The NSS check is not independent, because the NSS solutions use DR3 data too. The RUWE <= 1.4 split was chosen after looking, by the verifier, and the deficit rests on 2 events. The priors are not conditioned on the RUWE that an outer-orbit acceleration would itself raise, so selecting low-RUWE targets may account for part of the deficit. Matching on RUWE removes real signal as well as noise, because RUWE itself grows with photocentre motion; "no excess" means no excess over field stars of equal RUWE, not "no astrometric signal". The second noise model (the forecast lane's re-run) was not checked by an independent verifier.
>
> **Kind of result.** A methods check, a null (no target excess) and a limit on the priors. No detection is claimed.
>
> **Pre-registration.** None for this DR2/DR3 analysis. Several of its numbers were already stated as background in our DR4 pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5 (Sec. 2, Sec. 8.8 and Sec. 11); see Section 7. H7 in de487d9a is the registered DR4 test of these priors. Its registered run on 7 December 2026 ended NOT_EVALUATED: the frozen check asks the DR4 archive for the column astrometric_params_solved, which DR4 renamed to astrometric_params. A corrected run, H7-fix (that one column name), declared as a deviation, had not run when this record was written, so this record states no DR4 outcome of H7; the registered H7 status is reported in the project's addendum 2 record (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271). This record uses only Gaia DR2 and DR3 values.

Written on 7 December 2026 by an AI agent (Claude Code) of the project's publishing hub, from the project's analysis reports, the independent verifier's review and its output files. No person reviewed it.

## 1. Question

A 2+2 quadruple is two eclipsing binaries, pair A and pair B, on a wide outer orbit about each other. The project's DR4 forecast gives each target a prior on that outer orbit and on the light ratio of the two pairs. When the outer orbit is short enough, the light centre (photocentre) of the system accelerates. Gaia DR2 and DR3 fit a straight-line motion over different, overlapping observing windows, so an accelerating photocentre gives different proper motions in the two releases.

We asked three things. Does a forward model of that change reproduce Gaia's own DR3 orbit and acceleration solutions? Do the targets show more significant changes than ordinary stars? Do the project's outer-orbit priors predict the right number of significant changes?

## 2. Data

- **Targets.** The 261 targets of the project's frozen target list as read on 21 November 2026: known or candidate 2+2 quadruples, mostly TESS candidates from the catalogues of Kostov et al. (2022, ApJS 259, 66; 2024, MNRAS 527, 3995; 2025, arXiv:2510.27470), plus literature systems. (The final list in de487d9a has 267 targets.) 234 have a usable DR2-to-DR3 change. Of the rest, 15 have no DR3 proper motion, 10 have only a 2-parameter DR2 solution, and 2 (K25-TGV-223 and K25-TGV-224) have no DR2 counterpart within 3 arcsec.
- **Gaia DR2 and DR3.** DR3 `gaia_source`, DR3 `dr2_neighbourhood` (to find each DR2 counterpart) and DR2 `gaia_source` for the targets; DR3 `nss_acceleration_astro` and `nss_two_body_orbit` for the NSS check. All target matches are within 41 mas.
- **Field stars.** For each target, a DR3 cone of 0.5 degree radius (|G - G_target| < 1, RUWE < 1.4, 5- or 6-parameter solutions) and a DR2 cone of the same radius (|G - G_target| < 1.3), matched locally: 171,470 field pairs. For the RUWE-matched null, the verifier drew a random sample from the whole DR3 catalogue (`random_index` < 5,000,000, G 9-15, 5- or 6-parameter solutions, DR2 counterpart via `dr2_neighbourhood`). The TAP service truncated it at 50,000 rows, and the truncated sample has no stars south of dec -65 deg, where 15 of the 261 targets lie (recomputed).
- **Not used here.** The lane also compared 4 Hipparcos targets with Hipparcos-Gaia proper-motion anomaly catalogues (Kervella et al. 2022; Brandt 2021). That part is not reported in this record. The project's estimate of pair light ratios from Gaia DR3 eclipse colours, made the same morning, is not part of this record either. No Gaia DR4 value is used.

Section 9 gives the queries, fetch times and checksums.

## 3. Methods

**Forward model (lane `wp_pma`).** For each target, 3000 draws from the project's unchanged forecast prior builder give an outer orbit, a light ratio and a mass ratio. The photocentre moves as cw x Delta(t), where Delta(t) is the A-B separation and cw = l_B - q_B (1 - f3) (l_B: light fraction of pair B; q_B: its mass fraction; f3: third light). Eclipses add a shift kappa_c x D_c for each pair c (kappa_c: the flux lost in eclipse). Each release is emulated by a 5-parameter fit over its own window, using predicted Gaia transit times. The predicted DR2-to-DR3 change is the difference of the two fitted proper motions.

**How the priors use DR3.** The prior builder weights its draws by a DR3 emulator likelihood (using RUWE and the number of bad observations) that depends only on the A-B separation at 2016.0, |Delta(2016.0)|. The priors therefore already use DR3 RUWE; the lane notes that this weight and the DR3 proper motions are not independent. They are not conditioned on the RUWE that an outer-orbit acceleration would itself raise.

**Noise.** The observed change is mu_DR2 - mu_DR3 minus the local median of the field stars. The error is the DR2 and DR3 formal errors times an error scale k(G), about 1.0-1.6, set by the field. The field distribution has heavy tails, modelled as a mixture with an outlier fraction of 0.076 at 3.14 times the core width. A change is called significant when its empirical p-value against the field stars, p_emp, is below 0.0027 (chi2 above 73.1).

**NSS check.** For the 12 targets with a DR3 acceleration or orbital solution, the lane predicted the DR2-to-DR3 change from the NSS solution itself, through the same window operator, and compared it with the observed change. The amplitude scale is observed/predicted; the residual chi2 has 2 degrees of freedom and a 3-sigma cut of 11.8.

**Population check.** Each target's prior predictive probability of a significant change, p_sig, is the fraction of its draws (with field noise added) that pass the threshold. Their sum is the predicted number of significant changes; the Poisson-binomial distribution of the p_sig gives its probability.

**RUWE-matched null (verifier).** The lane's field stars all have RUWE < 1.4, but 123 of the 229 compared targets have RUWE > 1.4. The verifier measured, in the random field sample, the fraction of stars above the same threshold as a function of RUWE, and predicted the number of targets above it from their RUWE alone, in three ways: per target with RUWE within a factor 1.5; in five RUWE bins; and per target with RUWE within a factor 1.5 and |dG| < 1.

**Second noise model (forecast lane).** Later on 21 November the project's forecast lane re-ran the population check with a per-target noise mixture fitted to the verifier's RUWE-matched field stars (RUWE within a factor 1.5, |dG| < 1). We quote both.

**Bayes factor.** For each target, log10 BF = log10 [mean over draws of L(data | prediction) / L(data | no change)], with the heavy-tailed noise. It compares the whole prior predictive (orbit, mass and light ratios, orientation and phase) with no change.

**When the methods were fixed.** Nothing here was pre-registered. The proper-motion lane ran from 02:32 to 03:23 UTC on 21 November 2026 and its verifier from 03:25 to 03:42 UTC; the forecast lane's re-run of the population check was written at 05:51 UTC. All of this was before Gaia DR4 (released 2 December 2026). The RUWE <= 1.4 split, the RUWE-matched null and the second noise model were all chosen after the lane's first results were known.

**This record.** `files/build_record_tables.py` recomputes the numbers below from the project's output files (Section 9 lists which). Numbers marked "verifier", "lane" or "forecast lane" come from those reports and were not recomputed here.

## 4. Results

### 4.1 The forward model matches each DR3 NSS solution within 3 sigma, with more scatter than the errors allow (not an independent test)

Of the 12 targets with a DR3 NSS solution, 11 have a significant DR2-to-DR3 change (6 acceleration and 5 orbital solutions); for the 12th, K25-TGV-248, the observed change is not significant. For each of the 11 the residual chi2 is below the 11.8 cut; the largest is 11.0 (K24-TGV-196, whose ratio of 0.57 +- 0.13 is 3.3 sigma below 1; recomputed).

- Weighted amplitude scale (observed/predicted): **1.083 +- 0.033** (formal), with chi2 24.8 for 10 degrees of freedom, p = 0.006 (recomputed). Jointly, the scatter therefore exceeds the errors. The individual ratios run from 0.57 to 1.44.
- The verifier re-implemented the operator in 2-D and got 1.072 +- 0.066 once the error is inflated for its chi2 of 41 for 10 degrees of freedom (p = 1e-5, computed here); acceleration solutions alone give 1.061 +- 0.076 and orbital solutions 1.19 +- 0.20. A scale of 1 is therefore about 1.1 sigma away, and no correction is applied. We quote **1.07 +- 0.07**, as the verifier recommends and as de487d9a states.
- The verifier rated this claim plausible, not confirmed.
- The median direction offset is 3.75 degrees. Two orbital solutions are off by -31 degrees (K22-TGV-29) and -41 degrees (K24-TGV-116). The verifier notes that the orbital cases pass partly because the prediction errors ignore the correlations of the NSS parameters.
- The verifier found that 1-D approximations of the scan geometry fail badly (chi2 170-184 for 10 degrees of freedom), so the agreement depends on the real 2-D scan geometry.

This checks the window operator, the predicted transits and the noise calibration on known photocentre paths. It does not test the 2+2 model, and it is not independent physics: the NSS solutions are fitted to the same DR3 data.

![Figure 1](files/fig_pm_forward_model.png)

Figure 1. (a) Observed/predicted amplitude for the 11 DR3 NSS solutions in the scale fit, with 1-sigma errors; the vertical line and band are the weighted scale and its formal error only (with the scatter, the verifier gets 1.072 +- 0.066); the two orbital solutions with large direction offsets are marked. (b) Number of targets with a significant DR2-to-DR3 change, by RUWE stratum: predicted by the outer-orbit priors (lane noise model), predicted by field stars of similar RUWE (verifier), and observed. The hatched prior bar at RUWE > 1.4 is not a valid test, because the lane's noise model was calibrated on RUWE < 1.4 field stars.

### 4.2 No excess of significant changes beyond what RUWE predicts

17 of the 234 targets have p_emp < 0.0027 and 27 have p_emp < 0.01 (recomputed). Against the lane's field (RUWE < 1.4), 0.6 would be expected above 0.0027, which led the lane to call the targets "strongly enriched". That reading is wrong:

- In the verifier's random field, the fraction of stars above the threshold is 0.3 % for RUWE <= 1.4, 14.5 % for 1.4-2, 22.2 % for 2-4, 14.4 % for 4-10 and 8.3 % above 10 (recomputed).
- Field stars matched in RUWE predict **17.2** significant targets (per-target RUWE window, 229 targets), **19.4** (five RUWE bins, 234 targets) or **18.0** (matched in G and RUWE, 218 targets with at least 20 field stars); **17** are seen (all recomputed). So there is no excess over field stars of equal RUWE.
- RUWE alone ranks the significant targets about as well as the priors: area under the ROC curve 0.70 against 0.65 (recomputed). With 17 significant targets the difference is not significant: a bootstrap over targets gives 0.05 +- 0.07, and 22 % of resamples give a difference of 0 or less (recomputed).

Because RUWE itself responds to photocentre motion, matching on it removes real signal as well as noise. This null says that the targets' DR2-to-DR3 changes are typical of stars with the same RUWE. It does not say that the targets have no astrometric signal.

### 4.3 The outer-orbit priors over-predict significant changes where the test is clean

The lane's noise model is valid only for RUWE <= 1.4. In that stratum (Figure 1b):

| RUWE stratum | targets | seen | predicted by priors, lane noise | P | predicted by priors, RUWE-matched noise | P | noise alone |
|---|---|---|---|---|---|---|---|
| <= 1.4 | 106 | 2 | 9.22 | P(<= 2) = 0.0008 | 9.68 | P(<= 2) = 0.0005 | 0.65 (verifier window); 0.47 (forecast lane) |
| > 1.4 | 123 | 15 | 9.02 | P(>= 15) = 0.014 | 26.1 | - | 16.6 (verifier window); 18.0 (forecast lane) |

All numbers in the table are recomputed from the project's per-target files (`files/population_targets.csv`).

- In RUWE <= 1.4 targets the priors predict 9.2-9.7 significant DR2-to-DR3 changes and 2 are seen; with 2 events the size of the over-prediction is very uncertain. The verifier found that LTTE-origin draws predict 5.5 with 1 seen and generic draws 3.5 with 1 seen. Targets it names as predicted but not seen include TGV-170, TGV-119, TGV-206, TGV-53 and TGV-37.
- The cause cannot be identified from these data. The forecast lane finds that the DR2-DR3 data cannot tell whether the over-prediction comes from the orbit size |Delta|, the wobble factor cw (light and mass ratios), or orbital phase and period.
- Selection by RUWE may account for part of it. The priors use DR3 RUWE only through |Delta(2016.0)| (Section 3) and are not conditioned on the RUWE that an outer-orbit acceleration would itself raise. In the field, significant changes come mostly with RUWE > 1.4 (0.3 % of stars above the threshold at RUWE <= 1.4 against 14.5 % at 1.4-2; Section 4.2). RUWE <= 1.4 targets are therefore selected against acceleration, and priors that ignore this would show a deficit at low RUWE and an excess at high RUWE even if they were otherwise right.
- For RUWE > 1.4 neither noise model is clean. The lane's model (RUWE < 1.4 field) under-predicts the noise; the RUWE-matched model over-predicts it, because high-RUWE field stars include real accelerating binaries.
- The lane's headline agreement over all targets (18.2 predicted, 17 seen) may be two errors that cancel (the verifier's reading); priors not conditioned on RUWE would also give a deficit at low RUWE and an excess at high RUWE.
- The split at RUWE 1.4 was made by the verifier after seeing the data. It is the natural split (the lane's noise model was built on RUWE < 1.4 stars), but the P-values are post hoc and rest on 2 events.

### 4.4 TGV-119: the prior built on its narrow-grid LTTE solution over-predicts the change

TGV-119 (Gaia DR3 416537374463489664; tier B) had an outer-orbit prior built entirely from the project's own LTTE eclipse-timing solution. In that solution P_out is 2015.62 d (5.52 yr) in every quantile; e has median 0.85 (16th percentile 0.60), at the edge of the eccentricity grid; the orbit is flagged not validated; and the ratio of the two LTTE amplitudes is exactly 2.

- Predicted DR2-to-DR3 change: 0.44 (68 %: 0.27-0.67) mas/yr. Observed: 0.017 +- 0.039 mas/yr after the field offset (0.108 mas/yr without it, per the verifier).
- log10 BF = -3.44 with the lane's noise and -3.07 with the RUWE-matched noise (recomputed); about 1/2800 to 1/1200. The verifier built the prior again from the orbit table and found that none of 20,000 draws gives a change below 0.1 mas/yr.
- The data mainly lower the wobble factor cw, from 0.24 to 0.13 (0.10-0.17).
- Reweighting the draws by the DR2-DR3 likelihood keeps the 5.5-yr LTTE orbit; |Delta(2016)| changes only from 8.5 (7.1-10.4) to 7.8 (6.1-10.0) mas (forecast lane). Every draw has the same period, so these data cannot test that period.
- Probable cause (verifier): the mass fraction q_B = 1/3 follows from the amplitude ratio of 2, while the light fraction l_B is about 0.55, so the lighter pair would be the brighter one; cw near 0 would fit.

What the Bayes factor rejects is the prior predictive as a whole (the orbit, the q_B = 1/3 implied by the amplitude ratio, and the distribution of cw and orientation); it cannot single out the orbit, because every draw has the same period and the same q_B = 1/3, and the eccentricity takes only two grid values (0.60 and 0.85). The prior rests on an unvalidated narrow-grid solution, so the result is not surprising. TGV-119 is listed as a CLAIM in the full-list result a45851cd and rated doubtful in d93e33c0. This record does not assess what the DR2-to-DR3 result means for that two-clock result.

## 5. Controls and checks

**Independent AI verifier.** A separate AI agent checked the proper-motion lane the same morning, trying to break each claim.

- Verdicts on the lane's nine claims: 2 confirmed, 6 plausible, 1 refuted. The two confirmed claims are the TGV-119 result (Section 4.4) and the Hipparcos-Gaia values (not reported here). The NSS check was rated plausible. The population claims (targets enriched; priors match the count) were refuted.
- It pulled the DR3 and DR2 data for the 261 targets fresh from the Gaia TAP service: the raw DR2-to-DR3 differences match the lane exactly, the DR2 identifiers agree for 234 of 234, and the recomputed chi2 matches to 1e-13. It re-implemented the window operator, which reproduces the lane's NSS predictions and its per-draw predictions for TGV-119 (to about 1e-14) and TGV-35. It **refuted** the lane's population claims with the RUWE-matched null, and it found the over-prediction in RUWE <= 1.4 targets (Section 4.3).
- It also overturned single-target claims of the lane report. TGV-35's change (lane: S/N 5.4) is typical for stars of its RUWE (RUWE-matched P = 0.23); de487d9a already says so. None of the five targets the lane flagged as changing more than predicted passes 3 sigma against RUWE-matched noise (P = 0.012-0.10).

**Not independently checked.** The forecast lane's re-run with RUWE-matched noise was written after the verifier finished, and no independent verifier checked it. This covers 9.68 predicted (P = 0.0005), 26.1, 18.0 and 0.47 in Section 4.3, TGV-119's log10 BF of -3.07, and the forecast-lane statements in Sections 4.3 and 4.4. This record only re-summed its per-target values.

**This record's recomputation.** Every number marked "recomputed" above comes from `files/build_record_tables.py`, run on the project's files; its output is `files/summary_numbers.json`. All lane and verifier numbers that we recomputed agree with the reports. We did not re-run the forward model itself or re-fetch any Gaia data.

**Lane report not shipped.** The lane report still states the refuted claims (enrichment, calibrated priors, the five "inconsistent" targets). This record uses the verifier's corrected numbers and does not ship the report.

## 6. Limitations

- The NSS check uses DR3 data on both sides. It validates the operator and the noise model, not the physics of the 2+2 model. Jointly the NSS residuals scatter more than their errors, so the formal scale error is too small; we quote 1.07 +- 0.07.
- The over-prediction rests on 2 significant changes in 106 targets and on a split chosen after looking. Its size depends on the noise model (9.2 or 9.7 predicted), and its cause cannot be identified from these data.
- The priors already use DR3 RUWE through an emulator weight on |Delta(2016.0)| (the lane notes this is not independent of the DR3 proper motions). They are not conditioned on the RUWE that an outer-orbit acceleration would itself raise. Because field stars with a significant change mostly have RUWE > 1.4, selecting RUWE <= 1.4 targets may account for part of the deficit.
- The noise model was calibrated on RUWE < 1.4 field stars. For RUWE > 1.4 neither model is clean, so the high-RUWE stratum tests nothing in either direction.
- RUWE matching removes signal as well as noise (Section 4.2). The verifier's RUWE-matched field sample has no stars south of dec -65 deg (Section 2).
- The model uses one along-scan measurement per transit with equal weights and the mean kappa per transit; per the verifier, it does not model Gaia's rejection of in-eclipse transits in the astrometric solution. 15 targets have posteriors with an effective sample size below 30.
- The second noise model was not checked by an independent verifier (Section 5).

## 7. What is new and what is not

- **The method is not new.** Changes in Gaia and Hipparcos-Gaia proper motions have long been used to detect companions: Kervella et al. (2019, A&A 623, A72; 2022, A&A 657, A7) and Brandt's Hipparcos-Gaia Catalog of Accelerations (2018, ApJS 239, 31; 2021, ApJS 254, 42). Gaia-only DR2-to-DR3 proper-motion anomalies (Dodd et al. 2023, arXiv:2310.05653) and forward models of each release's fit on Gaia scanning-law epochs (htof, G. M. Brandt et al. 2021, doi:10.3847/1538-3881/ac12d0; G23H, Thompson et al. 2026, arXiv:2602.00235) are published.
- **Already public.** The pre-registration de487d9a states (Sec. 8.8 unless noted): the DR2-DR3 data disfavour TGV-119's narrow-grid LTTE orbit (log10 BF -3.4); in RUWE <= 1.4 targets the priors predicted 9.2-9.7 changes and 2 were seen (P 0.0005-0.0008); the NSS validation scale is 1.07 +- 0.07; (Sec. 2, under H5) TGV-35's change is ordinary for its RUWE; and (Sec. 11) the DR2-DR3 calibration factor 4.6 is itself uncertain (2 observed events). On TGV-119 this record is narrower: what the data reject is the prior built on that orbit, mainly through cw and q_B, and not the orbit's period, which these data cannot test (Section 4.4).
- **New here.** The per-target NSS table with its joint scatter, the RUWE-matched no-excess result with its three variants, the per-target population table, the caveats on the cause of the over-prediction, and the TGV-119 details.
- **Novelty check.** A quick search of local arXiv metadata (titles and abstracts) found no paper that applies a DR2-to-DR3 forward model to 2+2 quadruple candidates. This is not a full literature search, and we make no novelty claim.

## 8. Files

All shipped files are our own: identifiers and values computed by the project's code or by this record's scripts. No Gaia archive column is shipped (no magnitudes, RUWE values, proper motions or their differences, or NSS parameters).

| file | what it is | sha256 |
|---|---|---|
| `files/build_record_tables.py` | Script that writes the two tables and summary_numbers.json | `eda6ad835ef09afa8fcaaf474b56b866fbca2b4be72522fa2f230d72b26d4ff3` |
| `files/fig_pm_forward_model.png` | Figure 1 | `4b10c872641442148a53d6c620fbc3ca7f2baf9aa8f12abcd4558c75be9b1b29` |
| `files/make_figure.py` | Script that draws Figure 1 | `4d4c0e39c929f57bce0a46bcc785d7640ef9c253a487cf9be60e6ae7c5433ba9` |
| `files/nss_validation.csv` | Per-target NSS check (12 rows): identifiers and own statistics | `732d80f05a7c9a4ff00a2cb31df2829bcf240d86588f7314691e4eaeb7e84eba` |
| `files/population_targets.csv` | Per-target significance verdict and own predicted probabilities (229 rows) | `46597d1bc5f0c4fa622817bce89ddeaf44e60815c9352a7428a4b20bb851a841` |
| `files/summary_numbers.json` | Every number this record recomputes | `931df2beeb0a972a5b49d7137545167af13da8274a2761c283ccbb6bb7f1706f` |

Columns:

- `nss_validation.csv`: `scale_obs_over_pred` and `scale_err` (amplitude ratio and its error), `angle_obs_minus_pred_deg`, `chi2_resid` (2 degrees of freedom), the lane's `verdict`, and `in_scale_fit` (False for K25-TGV-248).
- `population_targets.csv` (229 targets with a prior): `ruwe_le_1p4` (stratum flag only), `significant_change` (p_emp < 0.0027), `p_sig_prior_lane_noise` (priors, lane noise), `p_sig_prior_matched_noise` (priors, forecast lane's RUWE-matched noise), `p_sig_ruwe_window_null` (verifier, field stars with RUWE within a factor 1.5), `p_sig_noise_alone_matched` (forecast lane), the two log10 Bayes factors against no change, and the lane's flag (see Section 5 for the flags the verifier overturned; `HIP_` parts refer to the Hipparcos-Gaia check, which this record does not report).
- `summary_numbers.json`: every recomputed number quoted above, including the p-values of the NSS scale fit, the AUC bootstrap and the declination coverage of the verifier's field sample.
- `build_record_tables.py` (run as `python3 -I build_record_tables.py <project folder> <out folder>`) and `make_figure.py` (run as `python3 -I make_figure.py <files folder>`): this record's own code; they contain no local paths.

## 9. Data sources and provenance

**Gaia DR2 and DR3 (ESA; CC BY-NC 3.0 IGO).** Values were read from the project's caches; none is shipped. Re-fetch from the Gaia archive TAP service (https://gea.esac.esa.int/tap-server/tap) with the queries below.

- Target tables (project cache, tag `all`): `SELECT * FROM gaiadr3.gaia_source WHERE source_id IN (<5326 ids>)`, fetched 2026-11-20T11:24:00Z; `SELECT * FROM gaiadr3.dr2_neighbourhood WHERE dr3_source_id IN (<5326 ids>)`, 2026-11-20T11:29:59Z; `SELECT * FROM gaiadr2.gaia_source WHERE source_id IN (<5377 ids>)`, 2026-11-20T11:34:42Z; `SELECT * FROM gaiadr3.nss_two_body_orbit WHERE source_id IN (<5326 ids>)`, 2026-11-20T11:27:04Z; `SELECT * FROM gaiadr3.nss_acceleration_astro WHERE source_id IN (<5326 ids>)`, 2026-11-20T11:27:16Z. The lane also read the same tables from the project's smaller top-up caches.
- DR2 rows for 11 targets and 3-arcsec DR2 cones for 2 targets: 2026-11-21T02:34:09Z to 02:34:30Z (provenance file with per-file sha256, 9 entries).
- Field cones (per target, DR3: `gaia_source` within 0.5 deg, G within 1 mag of the target, RUWE < 1.4, `astrometric_params_solved` > 3; DR2: `gaia_source` within 0.5 deg, G within 1.3 mag, `pmra` not null): 2026-11-21T02:40:50Z to 02:53:41Z (provenance file with per-file sha256, 1563 entries).
- Verifier pulls (2026-11-21, about 03:28-03:29Z): the 261 targets joined DR3 `gaia_source` - `dr2_neighbourhood` - DR2 `gaia_source` (265 rows); and the random field sample `... WHERE g3.random_index < 5000000 AND g3.phot_g_mean_mag BETWEEN 9.0 AND 15.0 AND g3.astrometric_params_solved > 3 AND g2.pmra IS NOT NULL` on the same join (truncated at 50,000 rows; no stars south of dec -65 deg).

Checksums of the Gaia input caches (project-relative paths; computed by us):

| project file (Gaia data; not shipped) | sha256 |
|---|---|
| `wp_archive/data/tables/all/gaiadr3__gaia_source.csv` | `5a27500b89a049eff21b7b338a79382d66cb76f62b4867ad7525deaee3d04ad6` |
| `wp_archive/data/tables/all/gaiadr3__dr2_neighbourhood.csv` | `08d12af2ebc32dcea87f398682f132242a8c1e33046d3b258022c968fbe03ac4` |
| `wp_archive/data/tables/all/gaiadr2__gaia_source.csv` | `ada890c6af7796dd38fe0a0def22839595c67253c9cf476f6c6f68aaf9b5e73a` |
| `wp_archive/data/tables/all/gaiadr3__nss_two_body_orbit.csv` | `a37570b80421cc075716e601346b56c9c4fd110f39a33636081df20c3f395e78` |
| `wp_archive/data/tables/all/gaiadr3__nss_acceleration_astro.csv` | `8284843dead4d3b3b92b40d6b9f47bf059dc783f333b01fa4eab842de1da7275` |
| `wp_archive/data/tables/pma_dr2/provenance.jsonl` | `977424416f5b182752416fadd2302d1214e1206a64518c96f2021dc60cbaf644` |
| `wp_archive/data/tables/pma_field/provenance.jsonl` | `1e544c764edda835152f87d68e097e6c8738bb0e2ae85e4137d6abc874c81d99` |
| `docs/explore_verify/pma/out/tap_targets_dr3_dr2.csv` | `aa5b61446fd3365c5f1c10f207bc06c0d9cdaca61097835c51b893af31069703` |
| `docs/explore_verify/pma/out/tap_ruwefield_5000000.csv` | `31a0b4ac26c34f68e1407471abe06c9930af7270838b60ba9087f6fc3264d9d3` |

**Project files this record reads** (sha256 as in the project's results folder on 7 December 2026, computed by us):

| project file | sha256 |
|---|---|
| `wp_pma/REPORT.md` | `831bf14dd42b6905d0cb79fc5869a8acc829be684d108bf21ecd8f3ac3b8f810` |
| `docs/explore_verify/pma/REVIEW.md` | `ddc9ef17e3ffb2396079ac04ac67575d1e724e87af964eae0944038104e1ab52` |
| `docs/explore_verify/pma/progress/pma.txt` | `65f3a6956f82e3d143940f660cfc48ec8d8fe3c6aafbce2d9ac693a16f31f61f` |
| `wp_pma/out/nss_check.csv` | `7506d7d7ef5978d8d7e7c77e41fa1ba02afc65a55a16300735e5079f1fc1adbf` |
| `wp_pma/out/pma_constraints.csv` | `e100740b1e0efa8abe9d82c454b420793839e9b7060551bef2421275128ecba1` |
| `wp_pma/out/dpm_observed.csv` | `a685cd918bd9b637e1ea0e7dbfe266d01aed95a91c601d81402b590214b31c50` |
| `wp_pma/out/field_noise_mixture.csv` | `e32bc42dbb5f579f58308ebb4462a4a8257beeba22781d51cd88935cc9c06ee0` |
| `wp_pma/out/field_k_vs_G.csv` | `14e1aeedb9f639f640ecbb1c4b988584b28d8d3cf19faaec92467db367d0498d` |
| `docs/explore_verify/pma/out/v_population_ruwe.csv` | `354c29751262f3c1fe0b94c15cae8039b15206ab7498a08e4facf9f3a6d98cbb` |
| `docs/explore_verify/pma/out/v_ruwe_null_chi2.csv` | `a2d1fa98d0f1973e8e13fe68665dac58b2780234eff4c7e2662b7a221b3e1e08` |
| `wp_forecast/out/v2/addons/pma/popcheck.csv` | `2932cd54dced11cc89e7161d190416cb7f3159c87309f68799bbb53a2454b0d8` |
| `wp_forecast/out/v2/addons/addons_summary.json` | `0d03532d0b93552085a1a7c03b7c03ded172248eceb5cd398e6e2cbf4021a02a` |
| `wp_forecast/out/v2/addons/report_section.txt` | `c058d0b331618819b84880315d6dac8c42497ed824cea89ea107923a3989c27c` |
| `wp_ephem2/out/outer_orbits.csv` | `556bc23aa2cef7486fc63ae50e9a1b5db2f963f86ed191d254d4b381deed9872` |

**Project code behind these results** (not shipped: it contains local paths; sha256 as in the project):

| project file | sha256 |
|---|---|
| `wp_pma/run_all.sh` | `cfd8e3c326f73beabcdc75a2c3fca8a0a4a3e08e4e1913b8d1028d98345b95a3` |
| `wp_pma/src/fetch_pma.py` | `8924ec758328549b464e9c5a753cf201bbecb64b4eb1525d55bd5325f925e2f5` |
| `wp_pma/src/kappa_supp.py` | `1f0f261b4eb079b343e3f62ee203e123c18f6385dc31f6fc59232da9174ba5dc` |
| `wp_pma/src/pma_obs.py` | `7cbc18b46142bd654c48342a49172fddeb48b40989524c9158e2c16eba1c1208` |
| `wp_pma/src/pma_model.py` | `29e8cda8e6dbd13d4821f81861d1b1e293bd9b86e868bbfeb4b89a6bd288817e` |
| `wp_pma/src/pma_nss.py` | `750e0744824aaabc0d59c24c8507ac2fe8c488f0a0e7f6df2baa8f8cf5bda95c` |
| `wp_pma/src/pma_run.py` | `f282791ce34867fbc105b16e90f24030ec1fc374ed8c119556384b458ecfdcd9` |
| `wp_pma/src/pma_population.py` | `ce0a5fcb6ed092249e7bc3ac1c9b2b006e1d916d1222b43a88f8804e1e5115bb` |
| `wp_pma/src/pma_assemble.py` | `d9517667d84477391c122d265d0c7393cf4c8bd943ae9796629727643bdb41d6` |
| `docs/explore_verify/pma/src/v_tap.py` | `6517677650727e06c9898c1cc29f8471877be33b0b662c77b35578e3434b404d` |
| `docs/explore_verify/pma/src/v_obs.py` | `8e29a52df443ee8129e4e35db1ce2e2787f3d792e691a3751acbbc24df35da11` |
| `docs/explore_verify/pma/src/v_nss.py` | `165b835c558d1896dc94812fa49c6d07f1b12e585acc600a761037746a304212` |
| `docs/explore_verify/pma/src/v_ruwe_null.py` | `3d76928579358807b8072bf26484bbaacdcc73cf2585c40a033ba98222554bc6` |
| `docs/explore_verify/pma/src/v_tgv119.py` | `ddb4397532b68e84e5741ebeed6176356da035c2fdb581c05331db1da417a07c` |
| `wp_forecast/scripts/v2_build_priors.py` | `4d21d481b18db0c3e7a109d712ea9078b82d7fd5f4f375c791cef0c23fe5d5be` |
| `wp_forecast/scripts/v2_ao_pma.py` | `a872e5a369833df3aabdc4e7aa8940844d55aea8e073a6f13eb77336ca29ccfc` |
| `wp_forecast/scripts/v2_ao_pma2.py` | `1f06ba6032571d76a4fa97bcfcbe5f698bab99288ef359e616904fdc61a8b20c` |
| `wp_forecast/scripts/v2_ao_tgv119.py` | `de63c2ba574d9c84fff3a50637bc6a8a4202e9d0c272f0151ea643627d33fc67` |

**Other sources.** The eclipse term kappa and TGV-119's LTTE solution come from the project's own eclipse ephemerides, which use TESS eclipse times (TESS data at MAST); none is shipped.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the analysis lane, the forecast lane's re-run, the checks and the writing. The verifier was a separate AI agent that re-implemented the lane's window operator and fetched Gaia data independently. The forecast lane's re-run with a second noise model was not checked by an independent verifier. This record was written by another AI agent of the project's publishing hub, which recomputed the quoted numbers from the project's files; it did not re-run the analysis. No person reviewed the analysis or this record before publication. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

**Gaia.** This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR2 summary paper (Gaia Collaboration, Brown et al. 2018, A&A 616, A1, doi:10.1051/0004-6361/201833051); and the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

**TESS.** This work uses data from the TESS mission, which are public at the Mikulski Archive for Space Telescopes (MAST). NASA's Science Mission Directorate funds the TESS mission. No TESS data are shipped.

**Related records.** Pre-registration de487d9a (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5); full-list result a45851cd (sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682); its addendum d93e33c0 (sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d).
