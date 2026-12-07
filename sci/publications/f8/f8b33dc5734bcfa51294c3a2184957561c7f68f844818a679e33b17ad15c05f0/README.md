# Pre-DR4 companion roles vs Gaia DR4 (exploratory): TGV-14's companion, rated 0.974 as the other eclipsing pair, is not (both pairs share one component); TGV-22's 1.4686-d pair is in the fainter star

> **What this is.** An exploratory record from the project behind the Gaia DR4 two-clock pre-registration (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5). A "2+2" quadruple star is two eclipsing binaries, pair A and pair B, that look like one star. Before DR4 we decided, for several targets, which star plays which role: is a companion seen by speckle imaging the second eclipsing pair (the "A-B" reading) or an extra star, and which of two resolved stars hosts the eclipses? Here we set those pre-DR4 calls beside exploratory Gaia DR4 fits made after the binding result was read. TGV-22 (V432 Vel = HIP 52362 = HDS 1532) is the worked case.
>
> **Main result.** Eight speckle companions were rated before DR4. DR4 contradicts the A-B reading for TGV-14 (rated 0.974: both eclipse clocks shift the light centre the same way along the axis of its 89-mas companion, a robust result, so both pairs sit in one component and the companion is not the other pair; which component hosts them depends on the unverified speckle quadrant) and for TGV-165 (whose single-filter Gemini companion may not be real). It supports the reading robustly only for TGV-152, and weakly for TGV-38 and TGV-80. It cannot decide TGV-149 or TGV-54. For TGV-22, DR4 places the eclipsing pair with the 1.4686-day period (the K22 catalogue lists half that period; Zasche et al. 2022 already give 1.4685700 d) in the fainter speckle component, as predicted. TGV-22 therefore does not contradict the A-B reading; where its other pair sits is open.
>
> **Main caveats.** All DR4 evidence here is exploratory: one set of fits, made after the binding result was read, not registered. The two pre-DR4 probability ranges that were quoted (0.93-0.996 and 0.986-0.998) use different conventions. The values that entered the registered power calculation were lower. With the Gemini values multiplied by the judged reality factors (TGV-22 at its Bayes-factor value, 0.940), two or more contradictions among the eight had a prior chance of 0.24. With every value exactly as used in the power (TGV-22 at 0.3), it was 0.54. With the quoted values it was 0.014. So the fair summary is: the TGV-14 rating was over-confident, and the Gemini values were conditional on the companions being real.
>
> **Kind of result and registration.** A comparison of predictions with exploratory data; no new detection is claimed. The pre-DR4 probabilities and the H4 power of 0.88 are already in the signed plan de487d9a; of the companion-role material, only the factor-by-factor table and the DR4 comparison are new. The plan's stage 09 ran on 7 December 2026, on a copy of the binding run's inputs; its registered outcomes, including H4 and the TGV-22 host test H5d, are reported in a separate record of the project, not here. Six Hipparcos-based host calls, in a file last changed on 21 November 2026, are listed as open predictions. Until now only the file's hash was public, since 2 December 2026, 08:58:21 UTC (de487d9a). The file was fingerprinted through an exploratory late addendum (L3), and no rule for evaluating the host calls was frozen.

Written 7 December 2026 by an AI agent (Claude Code) of the project's publishing session, from the project's files and from the working files of the project's analysis session, which it read and re-computed. No person reviewed this record.

## 1. Question

The nine targets in this record have a companion resolved by speckle imaging at 35-120 mas. Two readings compete. Under the A-B reading the companion is the other eclipsing pair, so the image resolves pair A from pair B. Under the third-star reading the companion is an extra star and the two pairs sit together, unresolved. For pairs that Gaia DR3 already resolves into two sources, the question is simpler: which source hosts the eclipses?

These roles matter for the DR4 test. Our pre-registered secondary test H4 compares the direction of the DR4 shift with the speckle axis and assumes the A-B reading. The DR4 data can now check the roles: when pair A dims, the light centre moves away from A, and when pair B dims it moves away from B. Opposite shifts for the two eclipse clocks mean two pairs at different positions; shifts in the same direction mean that a third light dominates. The question of this record: how did the pre-DR4 role calls fare?

## 2. Data

- **Pre-DR4 project files, all last changed on 21 November 2026, before the Gaia DR4 release of 2 December 2026:** the forecast lane's Bayes-factor tables for the speckle companions and its H4 power table; the TGV-22 work package (TESS light-curve analysis, orbit sampling, host test); and the Hipparcos survey's DR4 prediction file. Their sha256 are in Section 8. Seven of them are bound by sha256 in the manifest of de487d9a; the Hipparcos prediction file is bound through late addendum L3 (Section 4.5).
- **TESS light curves of TGV-22 (TIC 146810480)** from MAST: SPOC 2-min PDCSAP light curves of sectors 36, 99 and 100, and Quick-Look Pipeline (QLP) full-frame light curves of sectors 9, 10 and 90 (the last three only in the independent check).
- **Speckle measurements, cited, not shipped:** Majewski et al. (2025) for TGV-14, -22, -38 and -54 (SOAR HRCam and DSSI); for TGV-22 also the SOAR measurements of 2020 and 2022; Gemini 'Alopeke/Zorro results on ExoFOP-TESS for TGV-80, -152, -149, -165 and -50. The project's compilation of these is in a separate record of the project (an imaging compilation, sci:sha256:fc51d3401607c67382390ce2274702d90e0e7c000dbeaf4833fb35580fef1a72).
- **Hipparcos:** the Hip2 intermediate astrometric data (van Leeuwen 2007) behind the TGV-22 clock-B shift and the host calls; the Hip1 double-star solution of HIP 52362 (quality C).
- **Gaia DR3:** source identifiers, and the DR3 values that the forecast's "DR3 factor" was computed from (RUWE and related quality statistics). No DR3 value is shipped.
- **Gaia DR4:** the per-clock shifts D_A and D_B, with their covariance, from the static two-clock fits of the binding run of our full-list result (sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682), derived from DR4 epoch astrometry of the nine systems in Table 2, and that run's binding S/N and category. No Gaia archive value and no shift vector is shipped; the tables hold identifiers and our own position angles, test statistics and verdicts.
- **Literature values quoted in prose:** the K22 catalogue period of TGV-22's pair B (Kostov et al. 2022); the Zasche, Henzl & Mašek (2022) period; the Kervella et al. (2022) proper-motion anomaly (used, not quoted).

## 3. Methods

### 3.1 Pre-DR4 odds that a companion is the other pair (21 November 2026)

The forecast lane compared the A-B reading (H_AB) with the third-star reading (H_3) by a Bayes factor built from four factors:

- **Separation factor 1/(f5 p_unres):** f5 is the rate of a fifth body (0.2, range 0.1-0.4, after Tokovinin 2014); p_unres is the chance that the A-B pair is unresolved under the generic prior.
- **Δm factor:** two pairs of comparable light against a fifth star that must outshine a whole binary.
- **Timing factor:** the TESS season-timing likelihood of an A-B outer orbit.
- **DR3 factor:** a weight from the DR3 RUWE emulator, modelled for the A-B blend only.

For the four companions of Majewski et al. (2025), the quoted value includes the DR3 factor, at f5 = 0.2. For the four Gemini companions, the lane reported P(H_AB | companion real), without the DR3 factor, and then multiplied it by a judged chance that the companion is real (0.85 for TGV-80, 0.95 for TGV-152, 0.90 for TGV-149, 0.50 for TGV-165). The H4 power calculation used these effective values, set TGV-22 to 0.3 because of a timing tension (the TGV-22 work package argued for about 0.6, with pair A in the bright component, undetermined; the plan, line 933, kept 0.3 because TGV-22 rarely reaches S/N 5, so the choice changes the power by less than 0.01), and set TGV-50 (a single uncertain Gemini epoch, no Bayes factor) to 0.475. Every factor is a model value, not a measurement. Table 1 and `files/companion_role_factors_predr4.csv` give them.

### 3.2 TGV-22 before DR4 (21 November 2026)

- **Odd and even eclipses of pair B.** Clock A was removed with an alternating binned-median phase model, then the median depths of odd and even pair-B eclipses were compared per sector (three SPOC 2-min sectors).
- **Light share.** A two-sphere eclipse model with fixed limb darkening, a circular orbit and a cos 2φ ellipsoidal term was fitted to the pair-B eclipses, giving l_B, pair B's share of the TESS-band flux; the same for pair A.
- **Orbit and host.** An OFTI-style sampler fitted the relative orbit of the two speckle components to the two SOAR epochs and the Hip1 1991 measurement, for each choice of the Hip1 quadrant (Q0: as catalogued; Q1: flipped), and compared each with the Hipparcos clock-B shift and the Hipparcos-Gaia proper-motion anomaly.
- **DR4 host test T22-B.** Registered as H5d in de487d9a (plan v1.6, Sec. 8.6). It is evaluated only if clock B has at least 5 in-eclipse transits and the eclipse LRT p is below 10⁻³. It projects pair B's DR4 shift D_B on the axis u from the bright to the faint speckle component: CONFIRMED_B_in_F if s_B ≤ −3, the angle between −D_B and u is at most 35° and 0.35 ≤ m_B ≤ 1.3. The axis comes from an orbit fit to SOAR's quadrant-determined ("q") measurements. The host of pair A (T22-A) is exploratory.

### 3.3 Hipparcos host calls (file last changed 21 November 2026, 04:48 UTC)

The Hipparcos survey's prediction file lists, for resolved pairs, which component should show the eclipses in DR4 epoch photometry; for unresolved pairs it gives a predicted shift direction. The calls come from the project's first Hipparcos survey stage, a fit of clock-indexed shifts to the Hip2 intermediate data. A later, adopted analysis, described in a separate Hipparcos record of the project (sci:sha256:8cd664fe37baa2e9e18507b8cce18007344b62e6b16e07a90c2db7f7b379af5b), supersedes that stage. In that adopted analysis V342 And, QZ Tel, GU CMa and i Boo are family-wise detections, while BR Ind and QW Gem pass only at a false-discovery rate of 5 %.

### 3.4 DR4 comparisons (exploratory, 7 December 2026)

All DR4 analyses were designed and run on 7 December 2026, after the sealed binding result of a45851cd was read. None was registered.

- **Round 2, speckle-axis fit:** the two clock shifts were projected on the speckle axis and divided by the speckle separation, giving (x, y). Under "the companion is one of the pairs", (x, y) = s c (g, g − 1), with sign s = ±1, size c in [0.3, 1.3] and light fraction g in [0, 1]; under "the companion is a third body", (x, y) = (a, a). Δχ² = χ²(pair) − χ²(third), with the covariance of the static fit scaled by the empirical error scale; positive favours the third body.
- **Round 3, per-clock sign test:** Z > 0 means opposite shifts (two pairs at different positions); Z < 0 means same-direction shifts (a dominant third light). Robustness: the worst single-transit deletion, errors scaled by the jackknife, and matched noise with the same selection. The method and its population results are in a separate record of the project on the round-3 sign test (sci:sha256:03435b4f9650b0f634f6907f0a7dc4b652d8d6e2a9e9b30f960fb52e31635e85).
- **TGV-22:** a referee re-ran a copy of the frozen T22-B evaluator on the official fit (round 2; not the registered stage 09).

## 4. Results

### 4.1 What was quoted before DR4, and what was used

**Table 1.** Pre-DR4 probability that the companion is the other eclipsing pair (from `files/companion_role_factors_predr4.csv`).

| system | imaging | quoted P(H_AB), convention | used in the H4 power |
|---|---|---|---|
| TGV-14 | Majewski et al. 2025 | 0.974, with DR3 factor | 0.974 |
| TGV-22 | Majewski et al. 2025 | 0.940, with DR3 factor (work package: about 0.6) | 0.3 |
| TGV-38 | Majewski et al. 2025 | 0.929, with DR3 factor | 0.929 |
| TGV-54 | Majewski et al. 2025 | 0.996, with DR3 factor | 0.996 |
| TGV-80 | Gemini | 0.988, if real, no DR3 factor | 0.840 |
| TGV-152 | Gemini | 0.987, if real, no DR3 factor | 0.938 |
| TGV-149 | Gemini | 0.998, if real, no DR3 factor | 0.898 |
| TGV-165 | Gemini | 0.986, if real, no DR3 factor | 0.493 |
| TGV-50 | Gemini, one uncertain epoch | none | 0.475 |

- The Majewski values are 0.929-0.996 at f5 = 0.2 (0.867-0.991 at f5 = 0.4). The Gemini values of 0.986-0.998 hold only if each companion is real, and leave out the DR3 factor; with it, TGV-152 is 0.883 and TGV-165 is 0.000. The lane left the DR3 factor out for the Gemini companions because it does not separate the two readings, and folded it into P(real). So the two quoted ranges are not on the same footing.
- The H4 power of 0.8806 (expected 3.9 evaluable pairs, at signal scale c = 1) used the effective values in the last column.
- **Already public in de487d9a:** P(H_AB) 0.93-0.996 for the four Majewski companions, TGV-14's 0.974, and the H4 power of 0.88 with TGV-22 at 0.3 and the judged reality factors (plan v1.6 in that record, `files/v1.6/PREREGISTRATION_v1.6.REDACTED.md`, lines 189, 243, 638, 930-933 and 1386; all plan line numbers in this record refer to that file). The forecast tables behind them are bound there by sha256. **New here:** the factor-by-factor table and the DR4 comparison.

### 4.2 The DR4 comparison, system by system

**Table 2.** Exploratory DR4 readings (from `files/companion_roles_dr4_exploratory.csv`; S/N is the binding run's).

| system | used P(H_AB) | binding S/N | round-2 axis fit (Δχ²) | round-3 sign test Z (worst single deletion) | reading |
|---|---|---|---|---|---|
| TGV-14 | 0.974 | 2.31 | third body (+32.7) | −5.46 (−3.78) | **contradicted** |
| TGV-165 | 0.493 | 0.59 | third body (+660.1) | −7.98 (−5.28) | **contradicted**; companion's reality open |
| TGV-50 | 0.475 | 0.25 | third body (+167.2) | −6.08 (−4.20) | **contradicted** (not among the eight) |
| TGV-152 | 0.938 | 13.18 | one of the pairs (−703.7) | 19.50 (14.85) | **supported**, robust |
| TGV-80 | 0.840 | 8.85 | one of the pairs (−167.6) | 5.47; 1.66 with jackknife-scaled errors | weakly consistent |
| TGV-38 | 0.929 | 2.73 | one of the pairs (−27.0) | 4.54 (2.52) | weakly consistent |
| TGV-149 | 0.898 | 3.49 | one of the pairs (−92.6) | 3.78; selected noise reaches it with p 0.567 | undecided |
| TGV-54 | 0.996 | 0.80 | inconclusive (−1.6) | 1.04 | cannot judge |
| TGV-22 | 0.3 | 3.65 | one of the pairs (−46.9) | 2.35; selected noise p 0.334 | not contradicted (Section 4.4) |

- **TGV-14** was one of the five tier-A targets of the binding test, and the only one among these nine: before DR4 it was detected in all A-B mocks (P(detect) 1.00) and in none of 20 mocks under the third-star reading. So its tier-A rating rested entirely on the A-B reading. DR4 did not detect it (S/N 2.31). Both clock shifts point the same way, D_A at PA 162.6° and D_B at PA 186.2°, along the axis of the companion that Majewski et al. (2025) measured at PA 185° (toward it if the catalogued quadrant is right). So both pairs sit in one component, and the 89-mas companion is not the other pair. Which component hosts them depends on the speckle quadrant, which is not verified: if the quadrant is right, the companion is a third star; if it is flipped, the companion hosts both pairs and the brighter star is the extra light. Our addendum d93e33c0 reported the same shifts and called the companion a third star, with the host open for the same reason.
- **TGV-165:** the clock shifts point to PA 318.2° and 336.6°, 46-64° away from the axis of the 120-mas Gemini companion, and the same way. The A-B reading is contradicted; the main evidence is the robust same-direction sign (Z −7.98). The companion was seen in one filter only, with an uncertain fit, so whether it is real stays open. At 120 mas it also sits in the LSF regime, at the edge of the range beyond which the forecast's mocks had shown the pipeline breaking down. The round-2 Δχ² of +660 mainly reflects that the projected shifts (0.04 and 0.02 of the separation) are far too small for a pair 120 mas apart: the pair model sits at its lower size bound (c = 0.3). It does not show that the shifts point at the companion.
- **TGV-50** (in the power calculation, but not one of the eight with a Bayes factor): both shifts point the same way along the axis of its 69-mas companion (PA 14.0° and 12.5°; toward it if the catalogued quadrant is right).
- **TGV-152:** a binding CLAIM with robust opposite shifts; the addendum d93e33c0 found its DR4 axis 3.6° from the Gemini axis, with a size ratio of 0.92. This is the one robust support.
- **TGV-80:** the opposite-shift call is not robust once errors are scaled by the jackknife. Its DR4 shift agrees with the speckle axis, but its size is 0.56 of the predicted one. It therefore passes the size window scaled by c_ref ([0.6, 1.6] × c_ref) used for the binding K family (a45851cd), but not the fixed window [0.6, 1.6]. In the interim binding run, the frozen H4 evaluator's fixed-window verdict scored it DISAGREE and gave INCONCLUSIVE, 1 of 2 (status note sci:sha256:8338056e033326783b39e5087a1039a0154f1f37807c24887ecbd22799ee2217).
- **TGV-38, TGV-149, TGV-54:** weak, within the reach of selected noise, or no signal. The plan's "speckle consistency" diagnostic (plan line 638) has no entry, because none of the four Majewski targets reached S/N 5.

### 4.3 How surprising are two contradictions?

We computed Poisson-binomial chances that companions are not the other pair (`files/recompute.py`):

- The four Majewski values expect 0.16 such companions; one or more has a chance of 0.153.
- Two or more among the eight named companions (TGV-14, -22, -38, -54, -80, -152, -149, -165):
  - 0.014 with the quoted values;
  - 0.241 with the Gemini values multiplied by the judged reality factors and TGV-22 at its Bayes-factor value of 0.940;
  - 0.544 with the values used in the H4 power (TGV-22 at 0.3).
- Including TGV-50 (0.475 in the power), three or more contradictions among the nine had a prior chance of 0.36 with the values used in the power (0.15 with TGV-22 at 0.940).
- DR4 contradicts two of the eight (TGV-14 and TGV-165), and TGV-50 as well. Against the values that were actually used, that is not surprising. It does not show that the Bayes-factor approach fails. It does show that the TGV-14 rating of 0.974 was over-confident (the forecast itself had noted that TGV-14, a hot-star system, may sit at the high end of the fifth-body rate, f5 = 0.4, which gives 0.95), and that the Gemini values of 0.986-0.998 were conditional on the companions being real.
- The H4 power rested mostly on TGV-14 and TGV-165, which were evaluable in every A-B mock (forecast report). DR4 shows both as same-direction cases and detected neither, so the binding run scored 2 pairs (TGV-80 and TGV-152) against 3.9 expected.

![Pre-DR4 probabilities and DR4 readings](files/fig1_companion_roles.png)

**Figure 1.** For each system, the pre-DR4 probability that the speckle companion is the other eclipsing pair: the value quoted before DR4 (open circle) and the value used in the H4 power calculation (diamond). Right: the exploratory DR4 reading. TGV-50 had no quoted value.

### 4.4 TGV-22 as the worked case

**(a) The period of pair B.** The K22 catalogue lists pair B at 0.734297 d, with the note "heavily-blended eclipses". The true period is twice that, 1.46857 d (the eclipse fit uses 1.46857266 d). This is not new: Zasche, Henzl & Mašek (2022) list the star (V0432 Vel) with 1.4685700 d. Their nominal primary and secondary depths differ far more than TESS shows, so what they anticipate is the period, not the measured depth contrast. **Labels differ:** the 1.4686-d pair is "pair B" in K22 and in this project, but "pair A" in Zasche et al. (2022); our pair A (0.545 d) is their pair B. The Gaia DR3 eclipsing-binary solution also has about twice the K22 period, but that is not independent evidence that the eclipses alternate, because a two-Gaussian model reports twice the single-eclipse spacing for any two-eclipse binary. The K22 catalogue period is therefore half the true one.

What we add is a direct light-curve check:

- In the three SPOC 2-min sectors (36, 99, 100), the odd eclipses are deeper than the even ones by 0.0034-0.0047 of the total flux (2.4-3.3 % of the eclipse depth). Per sector that is 5.6-8.0σ: 5.8-8.0σ with SD/√n errors and 5.6-7.7σ with SD/√(n−1). The work package's SD is the population SD (no n−1 correction), so SD/√(n−1) is the unbiased choice. With the larger error of a median it is 4.6-6.4σ (SD/√n) or 4.5-6.1σ (SD/√(n−1)). The three sectors combine to about 11σ by inverse-variance weighting (11.5 with SD/√n, 11.1 with SD/√(n−1)), and to about 9σ with the median's larger error (9.2 and 8.8).
- An independent re-derivation with separate code (template fit of each eclipse with a local baseline) covers six sectors from 2019 to 2026: three SPOC 2-min and three QLP full-frame sectors. **The same parity is deeper in all six**, by 0.0025-0.0035 of the total flux with clock A modelled (6.1-23.4σ per sector) and by 0.0023-0.0045 with clock-A eclipses masked (1.6-4.1σ per sector; about 7σ combined). With clock A modelled, the template-fit depths scatter less from eclipse to eclipse than the work package's median depths, so those z values are large; the masked values are the conservative ones. Eclipses far from any clock-A eclipse give the same sign. Figure 2 shows all three versions.

![TGV-22 odd minus even eclipse depths](files/fig2_tgv22_oddeven.png)

**Figure 2.** TGV-22, pair B: odd minus even eclipse depth per TESS sector, in units of 10⁻³ of the total flux, with ±1σ errors. Diamonds: the work package (median depths, clock A modelled; errors SD/√n). Circles and squares: the independent check, with clock A modelled or its eclipses masked.

**(b) Light shares.**

- The two-sphere fit gives **l_B = 0.283 in the TESS band** (0.282-0.285 across three limb-darkening choices; the independent fit gives 0.2834 and 0.2850), with inclination 89.8-90.0°.
- The sum of the two eclipse depths, 0.279 in the phase-folded fit and 0.281-0.283 per sector from the median depths, is a lower limit that needs no model. The formal error is below 0.005; the real uncertainty is the model systematic of about ±0.02-0.03 that the work package states.
- The value of about 0.25 in Gaia's G band is a colour extrapolation, not a fit.
- Pair A's fit is poor (χ² 6836 for 492 degrees of freedom; its ellipsoidal amplitude sits at the bound of 0.03) and gives l_A ≈ 0.05. Colour and luminosity arguments back that value.
- So in the TESS band about two-thirds of the light (1 − 0.283 − l_A ≈ 0.66) comes from **non-eclipsing light with F0-F2 colours**. It may be one evolved star or a pair of F dwarfs.

**(c) Which component hosts pair B.**

- *Before DR4.* SOAR resolved TGV-22 in 2020 and 2022 (88 and 99 mas, PA about 130°; Δm_I 0.90, so the fainter component carries about 30 % of the light; Tokovinin et al. 2021; Mason et al. 2023). The light shares point to pair B as the fainter component F, and the bright component as the non-eclipsing light, with or without pair A. Hipparcos 1990-93 epoch astrometry shows a clock-B shift of 83-166 mas at PA 290-332° (3.5-4.5σ locally, about 3-3.5σ after trials; the verifier rates the orientation as only plausible, because it needs the quality-C Hip1 quadrant to be right, or no quadrant flip between 1991 and the SOAR epochs). A second verifier, of the Hipparcos survey, calls the shift marginal: it passes under that verifier's R null (Bonferroni p 0.019-0.028) and not under its sign-flip null S. Under quadrant Q0 the orbit is P = 39 (31-55) yr, e = 0.90 (0.82-0.94); quadrant Q1 (P = 124 (77-306) yr, e = 0.44) fits the positions equally well (ln Bayes factor 0.24). The proper-motion anomaly favours Q0 only if it comes from this orbit: with the photocentre factor left free, the odds are e^1.40, about 4. The work package put P(pair B in F) at about 0.9 without the anomaly, and above 0.999 with it under these assumptions.
- *DR4 (exploratory).* Pair B's shift D_B is significant (z about 24) and points to PA 312.0°. The referee's run of a copy of the frozen T22-B evaluator on the official fit gives s_B = −13.3, an angle of 4.0° from the axis and m_B = 0.66: **CONFIRMED_B_in_F**. The run's output does not record the eligibility inputs. However, the evaluator reads them from the fit file, and the official fit meets the gate: 29 clock-B in-eclipse transits, and an eclipse LRT p reported as 0 (LRT 1989 on 8 degrees of freedom). m_B = 0.66 is below the frozen prediction of 0.70-0.80 but inside its systematics range of 0.63-0.85. Because the axis comes from SOAR's quadrant-determined ("q") measurements, TGV-22's speckle quadrant is not open as TGV-14's is (the Hip1 quadrant choice moves the axis by less than 6°, plan line 955); the result rests on that flag. Our addendum d93e33c0 already reported this verdict as unofficial. It is not the registered H5d outcome. That outcome comes from stage 09, which the project ran on 7 December 2026 on a copy of the binding run's inputs and which is reported in a separate record of the project. Its H5d output has the same s_B, angle and m_B as this run.
- *What stays open.* Pair A's shift is not significant (z 2.5), and the round-3 sign test is undecided (Z 2.35). The same unofficial run's exploratory T22-A output reads "A_in_Br(H1*)", but that criterion rests on Δ = D_A − D_B, and D_A alone is not significant; we therefore treat pair A's location as open. DR4 does not test l_B, the non-eclipsing light, or the orbit's period and eccentricity. The static DR4 separation, 74.4 mas at PA 116.5°, matches the Q0 orbit's 74 mas only if the signal scale c is about 1, and the four DR4 time bins (64-81 mas at PA 129-135°) fit both orbit branches (an independent fit gives c = 0.99 ± 0.04 for Q0 and 0.85 ± 0.04 for Q1).
- *Bearing on Section 4.2.* The non-eclipsing light sits in the bright speckle component, and the companion carries pair B. So TGV-22 does not contradict the A-B reading; it would contradict it only if pair A turned out to share the faint component with pair B.
- The exploratory D_B (PA 312.0°) lies in the half-plane predicted for row 13 of late addendum L3 (centred on 310°). This is a lane fit, not L3's evaluator, and L3-13 is reported only, not counted.

### 4.5 Hipparcos host calls: open predictions

The prediction file (`wp_longshot2/hipsurvey/out/dr4_predictions.csv`, 39 rows, last changed 2026-11-21 04:48:07 UTC, sha256 `5f9519c1e1bad5104d8a4786684e4723bc7c8b9d0af3c3476a28e5c5792eddf0`) holds 26 rows for resolved pairs, 10 directions for unresolved pairs, 2 blind vectors and 1 TGV-22 row.

- **It was fingerprinted before DR4, through an exploratory late addendum.** Its sha256 is recorded in L3's `build_L3.json` (sha256 `a104586891db3449a2dba5dea5e32f5aa932be8b41357a163dc49ee147980522`). The redacted copy of `build_L3.json` in the late-addenda deposit of de487d9a shows the same entry. `build_L3.json` is listed in the late-addenda `SHA256SUMS` (sha256 `4f09d3c49b9aa227e62b49e7be4678ab0bc00b836f191a10d617ee47e8dd3e61`), which the README of de487d9a binds. de487d9a was signed on 2 December 2026 with an RFC 3161 timestamp of 08:58:21 UTC, about two hours before DR4 was released. Plan v1.6 Sec. 8.10 (line 1041) names the file as exploratory, without a runner. Until now only the hash was public, not the rows. L3 and the other late addenda are exploratory: they were written by 25 November, their 29 November freeze check was missed (it was made on 1 December at 07:05 UTC and found them unchanged), and no deposit before the plan's deadline is known, so de487d9a reports them as exploratory. Its signed timestamp (2 December 2026, 08:58:21 UTC) is their only public time. The fingerprint shows that the host calls existed before DR4; it does not make them a registered test. No rule for evaluating the host calls was frozen, so any evaluation of them will be designed after DR4.
- **The direction rows are late addendum L3**, which de487d9a publishes in full and reports as exploratory. They are not a separate claim here. L3's outcome will be reported when its evaluator runs.
- **Of the 26 resolved rows, 19 already say "already supported by Gaia DR3 classification".** Six of the rest are the host calls of Table 3. The seventh, V948 Cen, is a near-equal pair (ΔHp 0.04) whose eclipses are predicted in the brighter component. A fold of its brighter component's DR4 G photometry by a project checker agrees (of 78 DR4 transits, 7 of the 8 that are more than 0.1 mag fainter than normal fall at phase 0.60-0.70 of 0.975131 d). That is not a host test, because the fainter component's DR4 data are not on disk.

**Table 3.** The six host calls (`files/hipparcos_host_calls_open.csv`; identifiers and our calls only). A "new pair test" is a host that Gaia DR3 classification has not already settled: two DR3 sources, neither classified as eclipsing.

| star | predicted eclipsing component | status |
|---|---|---|
| V342 And | fainter (Gaia DR3 386917424557512448) | new pair test; the project's DR3 host call, from flux scatter only, points to the other star |
| QZ Tel | fainter (Gaia DR3 6651627641004390912) | new pair test, but not without prior support: the project's DR3 host call, from flux scatter, already points to this component, and DR3 flags it as variable |
| BR Ind | fainter (Gaia DR3 6464757874561155328) | new pair test; agrees with Zasche et al. 2017 (AJ 153, 36) |
| QW Gem | brighter (Gaia DR3 888443882447477760) | not new: DR3 already classifies this component as an eclipsing binary |
| GU CMa | brighter | one DR3 source; testable only if DR4 resolves the pair |
| i Boo | fainter | one DR3 source; testable only if DR4 resolves the pair; host B is literature knowledge, and the listed id may be the wrong component |

- None of these stars has DR4 epoch photometry or astrometry on disk, so **none is evaluated**. Testing them needs a new fetch of about 9 identifiers.
- The verifier of that (superseded) survey stage made the same host call in all six cases, and all six pass its R and Rf nulls (only i Boo and QZ Tel also pass its sign-flip null S).
- V342 And, QZ Tel and BR Ind are pair tests that DR3 classification has not made. QZ Tel's host is already indicated by the project's DR3 host call and BR Ind's by Zasche et al. (2017), so V342 And, where the project's DR3 call points the other way, is the only call without prior support.

## 5. Controls and checks

- **Adversarial checks (7 December 2026).** Read-only AI checkers re-examined items 30, 42 and 43 of the project's inventory of unpublished results. Their main corrections, all applied here:
  - TGV-22's period is not new (Zasche et al. 2022), and the record must give the label mapping;
  - "about 10σ in each sector" was overstated (5.6-8.0σ per sector, about 11σ combined);
  - the Gaia DR3 period is not independent evidence of alternation;
  - l_B = 0.283 is a TESS-band value;
  - "about 70 % from a non-eclipsing F0-F2 star" was over-specific;
  - the orbit numbers hold only for quadrant Q0;
  - the > 0.999 host probability depends on assumptions about the proper-motion anomaly;
  - the T22-B verdict is unofficial;
  - the two quoted P(H_AB) ranges use different conventions, and lower effective values entered the power;
  - TGV-22 does not contradict the A-B reading;
  - the chance of two or more contradictions must use the effective values;
  - the H4 power rested mostly on TGV-14 and TGV-165, and DR4 detected neither;
  - the Hipparcos prediction file is fingerprinted in de487d9a, not "timestamped by file only";
  - its direction rows belong to L3;
  - only three of the six host calls are new pair tests;
  - none can be evaluated from the data on disk.
- **Re-runs and independent code.**
  - A copy of the work package's odd/even script, re-run to a separate folder, reproduced its output bit for bit.
  - The odd/even difference was re-derived with independent code, with three more sectors and two ways of handling clock A.
  - l_B was re-fitted independently: 0.2834 and 0.2850 for two limb-darkening choices. The χ² profile against l_B reproduces the work package's: l_B = 0.30 is worse by Δχ² of 2600-3300.
- **Earlier verifier reviews (pre-DR4).**
  - The Hipparcos verifier confirmed TGV-22's clock-B shift (about 3-3.5σ after trials) and rated its orientation only plausible. A second verifier, of the Hipparcos survey, calls the shift marginal: it passes under its R null (Bonferroni p 0.019-0.028) and not under its sign-flip null S.
  - The speckle verifier softened TGV-22's "about 4σ" timing tension to about 2-2.6σ, and called the H4 power "mostly an assumption" (0.39-0.42 at P(AB) = 0.5).
  - The verifier of that (superseded) Hipparcos survey stage rated the host calls the survey's strongest product, and named BR Ind, V342 And and QZ Tel as good DR4 tests.
- **Selection.** The round-3 referee showed that selecting targets on a large DR4 shift makes noise look like two pairs: noise selected the same way would give about 19 two-pair calls among the 39 targets at S/N 3 or more, against 29 observed. Table 2 therefore gives the robustness columns, and TGV-149's call is listed as undecided.
- **Adverse results.**
  - The tier-A target TGV-14 was not detected in the binding run.
  - The fixed-window H4 calibration was INCONCLUSIVE (1 of 2).
  - The plan's speckle-consistency diagnostic is empty.

## 6. Limitations

- All DR4 statements are exploratory. They come from one set of fits by the same AI team, made after the binding result was read. They are not registered tests, and other fits could change the weaker readings.
- The speckle quadrants are not verified; for TGV-14 either reading puts both pairs in one component.
- Low-S/N "two-pair" calls are favoured by selection on the DR4 shift.
- The Bayes-factor ingredients are modelled (fifth-body rate, luminosity model, separation priors, DR3 emulator), and P(real) for the Gemini companions is a judgement.
- TGV-22: l_B carries a model systematic of about ±0.02-0.03; l_A comes from a poor fit. The orbit numbers assume quadrant Q0, and the host probability above 0.999 assumes that the proper-motion anomaly comes from the resolved orbit.
- The registered H4 and H5d outcomes are not reported here (Section 4.4(c) notes only that stage 09's H5d output has the same numbers as the unofficial run). The project's stage 09 ran on 7 December 2026, on a copy of the binding run's inputs; its registered outcomes are reported in a separate record of the project.
- The Hipparcos host calls are untested, and no rule for evaluating them was frozen. They come from a superseded survey stage.
- The independent odd/even and l_B checks, the round-2 and round-3 tables and the V948 Cen fold (a checker's script; its result is quoted from `docs/notes/g3_checks_20261207.md`) are working files of the project's analysis session, outside the project folder. Their sha256 are in Section 8. They are not archived and may not be kept. This record ships summary tables of them.
- No person reviewed the analysis or this record.

## 7. What is new and what is not

**Not new:**

- TGV-22's 1.4686-d period: Zasche, Henzl & Mašek (2022). The Gaia DR3 eclipsing-binary solution also has about twice the K22 value.
- The one-sentence TGV-22 interpretation (K22's P_B half the true 1.46857-d period; l_B ≈ 0.25 in G; a non-eclipsing F0-F2 bright component): the plan of de487d9a, line 959 (H5d). This record narrows the last point to non-eclipsing light with F0-F2 colours (one evolved star or a pair of F dwarfs) and gives the TESS-band value 0.283.
- P(H_AB) 0.93-0.996, TGV-14's 0.974 and the H4 power of 0.88: the plan text of de487d9a.
- That TGV-14's companion is not pair B (reported there as a third star, with the host open), and the unofficial T22-B verdict CONFIRMED_B_in_F: our addendum d93e33c0.
- The same-direction (third-light) calls for TGV-14, TGV-50 and TGV-165 also appear in a separate record of the project on the round-3 sign test (sci:sha256:03435b4f9650b0f634f6907f0a7dc4b652d8d6e2a9e9b30f960fb52e31635e85).
- BR Ind's fainter-pair host: Zasche et al. (2017). QZ Tel's fainter host: already indicated by the project's DR3 host call.
- QW Gem's brighter eclipsing component: Gaia DR3.

**New here:**

- The factor-by-factor table of the pre-DR4 odds.
- The side-by-side comparison of those odds with the DR4 readings, including the correction of the quoted conventions and the prior chance of two or more contradictions.
- A direct light-curve confirmation that TGV-22's pair-B eclipses alternate in depth in six TESS sectors over 2019-2026.
- The fits and checks behind TGV-22's TESS-band light shares (0.283 for pair B; the G-band value of about 0.25 is in de487d9a), and where its components sit as far as DR4 can tell.
- The rows of the six Hipparcos host calls, public until now only as a hash.

We did not run a literature search beyond the project's checks: the Zasche et al. (2022) entry was found in the project's copy of that VizieR table, and a note that the Multiple Star Catalog also lists 1.4686 d is unverified.

## 8. Files

Shipped (sha256 computed by script):

| file | what it is | sha256 |
|---|---|---|
| `files/companion_role_factors_predr4.csv` | Table 1 in full: per system, Gaia DR3 id, imaging source, judged P(real), the four Bayes-factor ingredients, Bayes factors with and without the DR3 factor, P(H_AB) at f5 = 0.1, 0.2 and 0.4 with and without the DR3 factor, the quoted value and its convention, and the value used in the H4 power | `1985580410a3152794fa3e5ef719c102b588b36732eb15bb1c3ed73a607cf244` |
| `files/companion_roles_dr4_exploratory.csv` | Table 2 in full: Gaia source id (the same in DR3 and DR4 for these nine), binding category and S/N, round-2 verdict and Δχ², round-3 zA, zB, Z, worst single-deletion Z, jackknife-scaled Z, selected-noise p (0 means no matched-noise draw reached the observed Z; empty where not computed), round-3 class, position angles of D_A and D_B, and our reading | `3956a26ceef041251679a8303dc824146cc1a72a0be5d4883d19eac5b9f3be96` |
| `files/hipparcos_host_calls_open.csv` | Table 3 in full: star, HIP number, number of DR3 sources, DR3 ids, predicted eclipsing component and its id, verifier agreement, status, note | `5436d6030b02b61aafbee44130b57e075693d233dd74b2ddd1bc9f6cc97faa46` |
| `files/tgv22_oddeven_tess.csv` | TGV-22 pair B, work package: per SPOC sector, numbers and median depths of even and odd eclipses and their scatter (fractions of the total flux) | `05490a1762f41218c4a70e2ecceb164939e808bdebc6bf398b49a3d000a5fc80` |
| `files/tgv22_oddeven_independent.csv` | TGV-22 pair B, independent check: per sector (6) and clock-A handling (2), counts, mean depths, difference, its error, z, permutation p, difference over depth, and the same difference for eclipses far from clock A | `37ebcf683b1769e5467558d8379d3000cddada953938318eb4383ddd0d2043d1` |
| `files/tgv22_light_share_fits.csv` | TGV-22 two-sphere eclipse fits: limb darkening, light share, inclination, R/a, radius and surface-brightness ratios, ellipsoidal amplitude, χ² (work package: pair B with three limb-darkening choices, pair A with two; checker: pair B with two) | `01a3d76f765687f2ca51900cd1897258c6ea10445957c8698870475088357142` |
| `files/recompute.py` | recomputes the significance values of Section 4.4, the effective Gemini values and the Poisson-binomial chances of Section 4.3, and draws both figures, from the shipped tables only (Python 3, numpy, matplotlib) | `d6e2635cb5d4300bb581637278a2a88887da4a751be6553c7e56818d55c2ef9b` |
| `files/fig1_companion_roles.png` | Figure 1 | `71a180f92617003d52c154616de2ccea28ba0ef40bdb27047809046c0dd28809` |
| `files/fig2_tgv22_oddeven.png` | Figure 2 | `6860fde8505a0366fa546ef4e4bce20f171845688d89df1b7cff1f1c1c1c5c40` |
| `LICENSE` | the SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

The tables were built from the source files below by a script of the publishing session, which is not shipped; it only copies and rounds the project's own values, or computes position angles from the fitted shift vectors. After review, a second script changed only text cells: the `reading` of TGV-14 and TGV-50, and the `status` and `note` of four host-call rows.

Project files used (not shipped; sha256 as read on 7 December 2026; "de487d9a" marks files whose sha256 is in the manifest of that record):

| file | what it is | sha256 | bound in |
|---|---|---|---|
| `wp_forecast/out/v2/final_adds/speckle_evidence.csv` | Bayes factors, Majewski companions | `f11fb47e54ccfc34165cdc3aa7920d36028348fa853c588b4d2b9239ced389e1` | de487d9a |
| `wp_forecast/out/v2/addons/speckle_evidence_gemini.csv` | Bayes factors, Gemini companions | `a4469b4c372d6483644fa109f182e921ef84801e5368893e7f0d3c2fa740546b` | de487d9a |
| `wp_forecast/out/v2/addons/h4_power.csv` | H4 power table | `f2e5b0a73a7a761068e3b8982cf6ff2c677f86e8e94645d62580480f511c0b0f` | de487d9a |
| `wp_forecast/out/v2/addons/h4_per_system.csv` | H4 per-system inputs | `f745dbd40d67f2d76274d5229b0f9a5cc731f6a9f95f3d0d930d9ce61399d24d` | de487d9a |
| `wp_forecast/out/v2/final_adds/report_section.txt` | forecast report (speckle companions) | `094869faa6c0252b9fd0559bf6436b6a0b5b70a56e9311c6875c1f910e978e0e` | |
| `wp_forecast/out/v2/addons/report_section.txt` | forecast report (Gemini companions, H4 power) | `c058d0b331618819b84880315d6dac8c42497ed824cea89ea107923a3989c27c` | |
| `wp_tgv22/out/tgv22_architecture.json` | TGV-22 architecture summary | `da2653bb98682eef08709814e91439a99ca805e47e34a02b98bec46cb972a3d3` | de487d9a |
| `wp_tgv22/out/orbit_pma_summary_sig3.0.json` | TGV-22 orbit posterior | `e723de0211aa698e2e883821ec5d99cf58a8078dd3428178be4e5c26047a7a31` | de487d9a |
| `wp_tgv22/src/tgv22_test.py` | T22-B / T22-A evaluator (H5d) | `1a461dc669664cef790bdf1e8f8f5606cf1f207f90215ad807fe5102219385f0` | de487d9a |
| `wp_tgv22/out/tess_oddeven.json` | odd/even depths | `39d8e9b2e609de60d8ef25cb8a4009d22aae2ff8cd9e3ace37717131fae862b5` | |
| `wp_tgv22/out/tess_ebfit_B_ld0.30_0.25.json` | pair-B eclipse fit (adopted) | `17e5f22f3b2d7f707a6be047388853090d4f86416b90cfb1e8bf3acf32869b44` | |
| `wp_tgv22/out/tess_ebfit_B_ld0.20_0.30.json` | pair-B eclipse fit | `e4b181baa971c1405de57e4760f40aa70c27bc027b61f2cdb2d02c09ae446c21` | |
| `wp_tgv22/out/tess_ebfit_B_ld0.40_0.20.json` | pair-B eclipse fit | `8f6b32a750d4622908ee396e43c98a8d9b95c94cb7378ac48ed55858aead91ee` | |
| `wp_tgv22/out/tess_ebfit_A_ld0.30_0.25.json` | pair-A eclipse fit | `69a9594edcd61c3e8092f552d7f28a6bf3f61c94ac017ab1e22e9d5b08cbe055` | |
| `wp_tgv22/out/tess_ebfit_A_ld0.45_0.20.json` | pair-A eclipse fit | `7b2099685f55cc5a481d95ee556d8ce44698190f541a17443e1db2b2ee9322dc` | |
| `wp_tgv22/REPORT.md` | TGV-22 work-package report | `4c4f92f7bf566e53a0c02caeea8f853d50c1fe01124744d5a30551cf5ae185f2` | |
| `wp_longshot2/hipsurvey/out/dr4_predictions.csv` | Hipparcos DR4 predictions | `5f9519c1e1bad5104d8a4786684e4723bc7c8b9d0af3c3476a28e5c5792eddf0` | de487d9a, via L3 |
| `prereg/out/v16/addenda_late/L3_hipparcos_dr4/build_L3.json` | L3 build record | `a104586891db3449a2dba5dea5e32f5aa932be8b41357a163dc49ee147980522` | de487d9a |
| `prereg/out/v16/addenda_late/SHA256SUMS` | late-addenda checksum list | `4f09d3c49b9aa227e62b49e7be4678ab0bc00b836f191a10d617ee47e8dd3e61` | de487d9a |
| `docs/longshot2_verify/hipparcos-survey/REVIEW.md` | Hipparcos-survey verifier review | `623f1507fb4496a5bf6ba89f3b7b7082ca80c42c4c2597041bffc2dc4b1173b8` | |
| `docs/longshot2_verify/hipparcos-survey/out/host_check_verifier.csv` | verifier host check | `3719283520fb5fb70d2bf0326b4b4165ccadaa43223bee4f573326242c238c41` | |
| `docs/longshot2_verify/hipparcos-survey/out/gaia_dr3_components_verifier.csv` | verifier's DR3 component list (QZ Tel's variable flag, QW Gem's classification) | `78960dcb0c26fde5747f1b1c119a42fdab96ebaa89d3d4182f9b72e2823ad6f3` | |
| `docs/sig_verify/hip2/out/vgrid_g1_merged.csv` | the project's DR3 host calls (V342 And and QZ Tel, from flux scatter) | `c7595e69f51f8814c04d63b20ad341463a5c743213d930236edd2bd7fe36b247` | |
| `docs/longshot_verify/hipparcos-iad/REVIEW.md` | Hipparcos verifier review (TGV-22) | `b3806a7109c66ba46787cb6c833bbbcd7f52608bc4f886abf0d9d6c420c712e8` | |
| `docs/explore_verify/speckle/REVIEW.md` | speckle verifier review | `4d54474f4bc661068d89b59058611494df4ce144658431519488507b9a882edb` | |
| `docs/notes/unpublished_results_inventory_20261207.md` | inventory, items 30, 42, 43 | `0b298a51731736515cdaf1ad64712d6c5aca93cef8b5e2b45e365c829c97fde4` | |
| `docs/notes/g3_checks_20261207.md` | adversarial checks of those items | `d970363892a31aa55a7f6657d8749529321519c8967a664d136f948c06371ed5` | |

Working files of the analysis session (not in the project folder; not shipped; sha256 as read on 7 December 2026):

| file | what it is | sha256 |
|---|---|---|
| round-2 `speckle_pair_vs_third.csv` | speckle-axis fit, pair vs third body | `9fc44b1f19a48e8ba466dde9e530a0352216a7ea0da95a1ca92cdd0b4b4c1d92` |
| round-2 `a06_h5d_tgv22.json` | unofficial T22-B / T22-A run, TGV-22 | `1a3fb31a3a2143c8f63ffa15d2b21edfd3fa6e612b4934c689941803487e958e` |
| round-3 `verdicts.csv` | per-clock sign test | `515ce80cdb0846ac186feb34f60dcd7a50aef84ff6dba2f0e41bac452ee85431` |
| round-3 `robust_merge.csv` | robustness classes | `4ee37304a3409c4cec6dc13816b2391571ef23d8434191ea5535b975487152ee` |
| round-3 `synthesis.md` | round-3 synthesis (selection: about 19 noise two-pair calls against 29 observed) | `bc77be84f2d3938a33b2740e200edafb67c0a0ae20d55f0ed5e6983162d31ff9` |
| round-3 `t01_candidates_geometry.csv` | DR4 geometry (TGV-22 D vectors) | `2f567fde52a93f2c9c55fe46a376bab760e10ad37d5ccfba53f3b818815fea2e` |
| round-3 `t03_timebins.csv` | DR4 time-binned separations | `4cf9b77e95357b7b8a4114b396b821cfa8285def5e761ef20af370e2c0a36b61` |
| check `oddeven_indep.json` | independent odd/even | `297d5109e07163a6c58577d8f5229e529bf6c049c06fd93d8b1d8e3d2abb02de` |
| check `lb_fit2_ld0.30_0.25.json` | independent l_B fit | `1015147432657bbda62c8da3c79db9c45e5b3f2fa43dbe35e574435e7071c600` |
| check `lb_fit2_ld0.20_0.30.json` | independent l_B fit | `377e9c9a894c15c0d2f59ab8851907246fc650b276a3d080a96ed528ab075961` |
| check `v948.py` | V948 Cen DR4 G fold (checker's script; result as stated in the adversarial-check note) | `b81cf031d24153ee488660b2f1f5c02b288d24c99d69c31932949ed46b5c6b7f` |

## 9. Data sources and provenance

- **TESS** (MAST): SPOC 2-min light curves of TIC 146810480, sectors 36, 99 and 100, and QLP full-frame light curves, sectors 9, 10 and 90, from the project's MAST download cache. Re-fetch from MAST by TIC id. TESS-derived values (depths, fits) are shipped.
- **Gaia DR3 and DR4** (ESA, CC BY-NC 3.0 IGO). DR3: source identifiers only; the DR3 inputs of the forecast's DR3 factor are in the project's DR3 cache. DR4: the epoch astrometry and photometry of the binding run of a45851cd, fetched through ESA's DataLink service (EPOCH_ASTROMETRY and EPOCH_PHOTOMETRY), with the run's provenance given in that record. We ship identifiers and our own fitted angles, statistics and verdicts only; no Gaia row or column. Re-fetch through the Gaia archive DataLink service with the source ids in Table 2.
- **Hipparcos** (ESA, CC BY-NC 3.0 IGO): Hip2 intermediate astrometric data, and the Hip1 double-star measurement of HIP 52362 as listed in the USNO INT4 and WDS catalogues, from the project's caches. No Hipparcos catalogue or IAD values are shipped; `files/hipparcos_host_calls_open.csv` holds only HIP numbers, Gaia DR3 identifiers and our own calls derived from the data.
- **Speckle and imaging:** Majewski et al. (2025); the SOAR speckle series (the 2020 and 2022 tables read from VizieR, J/AJ/162/41 and J/AJ/166/139); ExoFOP-TESS Gemini results. Single values are quoted in prose; nothing is shipped. The project's compilation is in a separate record of the project (sci:sha256:fc51d3401607c67382390ce2274702d90e0e7c000dbeaf4833fb35580fef1a72).
- **Journal catalogues, cited:** Kostov et al. (2022) (K22 period of TGV-22, from the project's target master table); Zasche, Henzl & Mašek (2022), VizieR J/A+A/664/A96, row 56 (project copy); Zasche et al. (2017) for BR Ind; Kervella et al. (2022) proper-motion anomaly (used in the pre-DR4 orbit analysis; not quoted).

## 10. Use of AI

AI agents (Claude Code) did all of the work behind this record: the pre-DR4 forecast, light-curve and Hipparcos analyses, the DR4 exploratory fits, the checks, and the writing. Independent AI agents served as the pre-DR4 verifiers, the round-2 and round-3 referees, and the read-only adversarial checkers of 7 December 2026; Section 5 lists what they changed. An AI agent of the publishing session drafted this record from the files named in Section 8 and recomputed the numbers in Sections 4.3 and 4.4 with `files/recompute.py`. No person reviewed the analysis or this record. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

- **Hipparcos:** Credit: ESA. Hipparcos data are distributed by ESA under CC BY-NC 3.0 IGO (https://www.cosmos.esa.int/web/esdc/terms-and-conditions). References: ESA 1997, ESA SP-1200; van Leeuwen 2007, A&A 474, 653 (doi:10.1051/0004-6361:20078357).
- **TESS and MAST:** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555." It uses the SPOC 2-min PDCSAP light curves (Jenkins et al. 2016) and the QLP high-level science products (doi:10.17909/t9-r086-e880; Huang et al. 2020, arXiv:2011.06459; Kunimoto et al. 2021, arXiv:2110.05542). As MAST asks: "We acknowledge the use of TESS High Level Science Products (HLSP) produced by the Quick-Look Pipeline (QLP) at the TESS Science Office at MIT, which are publicly available from the Mikulski Archive for Space Telescopes (MAST). Funding for the TESS mission is provided by NASA's Science Mission directorate." TESS: Ricker et al. 2015, doi:10.1117/1.JATIS.1.1.014003.
- **ExoFOP:** "This research has made use of the Exoplanet Follow-up Observation Program website, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program." (Wording as in Kostov et al. 2022. ExoFOP's current DOI is 10.26134/ExoFOP5. ExoFOP asks users of uploaded data to cite it and to contact the contributing observers. IPAC's DOI page for ExoFOP gives its own acknowledgement text. The NASA Exoplanet Archive and ExoFOP are described by Christiansen et al. 2025, arXiv:2506.03299.) Terms are on the ExoFOP site (https://exofop.ipac.caltech.edu/tess/). The Gemini 'Alopeke and Zorro speckle results were obtained and uploaded by the observing teams; we credit them and ship none of their values.
- **VizieR:** "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS 143, 23". Used for Zasche, Henzl & Mašek (2022) (J/A+A/664/A96) and for the SOAR 2020 and 2022 speckle tables (J/AJ/162/41, J/AJ/166/139).
- **Speckle:** Majewski et al. 2025 (arXiv:2511.07554); Tokovinin et al. 2021, "Speckle Interferometry at SOAR in 2020" (AJ 162, 41; doi:10.3847/1538-3881/ac00bd); Mason et al. 2023, "Speckle Interferometry at SOAR in 2022" (AJ 166, 139; doi:10.3847/1538-3881/acedaf). These are the sources of the TGV-22 measurements of 2020 and 2022 and of the Majewski companions. Majewski et al. 2025 is under CC BY 4.0 (as the hub licence notice lists). The project read the SOAR 2020 and 2022 measurements from VizieR copies of the papers' tables (J/AJ/162/41, doi:10.26093/cds/vizier.51620041; J/AJ/166/139, doi:10.26093/cds/vizier.51660139). Their headers point to the VizieR licence page (https://cds.unistra.fr/vizier-org/licences_vizier.html). The project holds no copy of the papers themselves. We ship no speckle values.
- **USNO catalogues:** "This research has made use of the Washington Double Star Catalog maintained at the U.S. Naval Observatory." (WDS: Mason et al. 2001, AJ 122, 3466; INT4 is also kept at the U.S. Naval Observatory.) The project read the Hip1 1991 measurement of HDS 1532 through them. Their terms are not established by this record, and no values are shipped.
- **Literature:** Kostov et al. 2022, ApJS 259, 66 (doi:10.3847/1538-4365/ac5458); Kostov et al. 2024 (arXiv:2309.14200); Zasche, Henzl & Mašek 2022, A&A 664, A96 (doi:10.1051/0004-6361/202243723); Zasche et al. 2017, AJ 153, 36 (doi:10.3847/1538-3881/153/1/36); Kervella et al. 2022, A&A 657, A7 (doi:10.1051/0004-6361/202142146); Tokovinin 2014, AJ 147, 87 (doi:10.1088/0004-6256/147/4/87; the fifth-body rate, from its multiplicity fractions, as used in the forecast).
