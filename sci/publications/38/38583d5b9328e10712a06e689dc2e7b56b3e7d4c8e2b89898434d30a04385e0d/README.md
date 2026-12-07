# A reconstructed Gaia LSF model gives the eclipse response of blends, r = 1 − (s/S0)²(1 − 6w + 6w²), S0 = 116-132 mas, below about 50 mas; Gaia data reject its near-equal-pair branch beyond 170 mas

> **What this is.** A model and methods record. The project built a physical model of the along-scan (AL) line spread function (LSF) of Gaia's astrometric field (AF) CCDs, and an IPD-like centroider: a maximum-likelihood fit of one LSF with Poisson and read-out noise, like Gaia's image parameter determination (IPD). It asks how the fitted centroid of an unresolved pair moves when one star of the pair fades, for example in an eclipse.
>
> **Main result (a model prediction).** The fitted centroid does not follow the photocentre exactly. To leading order its response is r = 1 − (s/S0)²(1 − 6w + 6w²), plus a first-order term that depends on the field of view (FoV), −fov·C1·(1 − 2w)·s with C1 = 1.02e-3 per mas. Here s is the AL separation and w is the light share of the star whose share grows. S0 is 116-132 mas across three LSF shapes (119-121 mas for the default shape). Near equal light the eclipse signal is therefore slightly amplified: +1.38 % at 20 mas and +5.80 % at 40 mas. Each CCD's centroid of a blend also carries a sub-pixel-phase jitter of rms 1.12e-3 per mas × w(1 − w)s² (0.25 mas at 30 mas) for the default LSF, and 0.06-0.40 mas at 30 mas across LSF shapes. Near G 14 the model's per-CCD precision, 0.124 mas, matches the median formal IPD errors of four stars at G 13.97-14.26 in ESA's Gaia DR4 pre-release sample (0.125-0.142 mas, 1.00-1.03 times the model at each star's G); at G 9.0-11.9 and G 19.0-19.9 the formal errors are 1.2-1.7 times the model.
>
> **Main caveat: Gaia data reject the model's near-equal-pair branch at wide separations.** The LSF is reconstructed and tuned to published plots (Rowell et al. 2021); it is **not** DPAC's calibrated LSF. The module states its own validity for r as AL separations of 0-150 mas, qualitative beyond 130-150 mas. Within the model, the response falls with separation for faint companions (q ≤ 0.3: r 0.41-0.67 at 150 mas and 0.12-0.15 at 250 mas in the shipped table). For near-equal pairs it grows instead (q = 1: r 1.53 at 100 mas, 2.08 at 135 mas) and becomes erratic beyond about 150 mas (r up to 17.6 for q = 1 and 29.2 for q = 0.7 in one field of view, 8.8 and 14.7 averaged over both, beyond 170 mas in the project's full response table). Gaia data reject that branch. In the project's final Gaia DR3 test (round 2b) on eclipsing binaries with known companions, the eclipse amplitude relative to the plain photocentre is 1.00 (68 %: 0.50-1.42) below 100 mas, 0.73 (0.38-1.14) at 100-170 mas and 0.20-0.22 in three bins beyond 170 mas, with wide upper tails (68 % up to 0.96-1.27) because large predicted signals saturate DR3 RUWE. In round 1, the project's calibration response grid, built with this model, over-predicted DR3 by a factor of about 3-15 at 100-350 mas; that round's companion geometry was later corrected and the grid was not refitted, but the round-1 verifier's own simulation supports the factor. In Gaia DR4, the registered check H9 (official run, 7 December 2026) finds no detectable eclipse shift at 170-350 mas: amplitude ratio 0.0 (95 % upper bound 0.027) against pairs below 100 mas. At 100-170 mas the DR3 amplitude does not by itself contradict the model. So the formula is a model result for AL separations of about 50 mas or less. Even there, its few-percent effects have not been tested on real data: the DR3 and DR4 amplitudes below 100 mas are far too coarse.
>
> **Status.** Not a detection and not a limit. No part of it was pre-registered. The model code is a frozen dependency of the project's pre-registered Gaia DR4 test (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5), whose registered check of the response collapse, H9, was run officially on 7 December 2026 (Section 5.3). The record also compares our numbers with one printed approximation in Penoyre (arXiv:2512.05047) (Section 4.5).

Written 2026-12-07 by an AI agent (Claude Code) of the project's publishing hub, from the project's files, which it read without changing them, and revised the same day after two review agents of the hub checked it. No person reviewed this record.

## 1. Question

Gaia measures one AL centroid per CCD by fitting one LSF to a short window of pixels. For two stars closer than the LSF width (about 107 mas full width at half maximum, FWHM), that centroid is not the flux-weighted photocentre. When one star changes brightness, the photocentre moves by a known amount; the question is how far the fitted centroid moves (the response r = d(centroid)/d(photocentre)), and what extra noise a blend adds. The project needed this for its two-clock test of 2+2 quadruple stars in Gaia DR4 epoch astrometry, where eclipses of two pairs move the light centre.

## 2. Data

- **No Gaia archive values go into the model.** Its inputs are physical parameters, the Gaia EDR3 G passband (an ESA file, not shipped) and the published LSF properties of Rowell et al. (2021): FWHM, peak heights and the one-sided diffraction shoulder read from their Fig. 12.
- **Validation inputs (not shipped):** ESA's Gaia DR4 pre-release epoch astrometry of 12 sources (June 2026); Gaia DR3 astrometric excess noise of 17 speckle pairs from Majewski et al. (2025); for the DR3 test, Gaia DR3 RUWE of eclipsing binaries with companions known from speckle or interferometry (WDS, INT4, ORB6 and SOAR measures), in a separate project work package with its own verifiers; and the summary of the official run of the registered DR4 check H9 (Section 5.3). This record uses only the project's own computed values from these inputs.

## 3. Methods

**The LSF.** The monochromatic AL LSF is the row-integrated Fraunhofer pattern of the 1.45 m (AL) pupil with a 1-D wavefront error: a defocus-like term (default 40 nm rms) and a coma-like term (default 50 nm rms). It is summed over the EDR3 G passband for a Planck spectrum, then convolved with a 1-pixel box (58.933 mas), a 1/4-pixel TDI box and charge diffusion (σ = 0.20 px by default). Windows follow Rowell et al. (2021, Table 1): 18 × 12 pixels in 2-D for G < 13, 18 samples for 13 < G < 16 and 12 samples for G > 16. The default LSF has FWHM 1.82 px (107 mas) at ν_eff 1.43 µm⁻¹, and 1.95 and 1.69 px at ν_eff 1.24 and 1.72 µm⁻¹. Its peak heights match Rowell's Fig. 12 to within 0.01 px⁻¹. Three other shapes bracket the uncertainty: `symmetric` (no coma; 40, 0 nm, 0.30 px), `alt` (a second fit; 45, 45 nm, 0.15 px) and `rowell2fov`, which tunes the two FoVs separately (FOV1 40, 35 nm, 0.30 px; FOV2 30, 80 nm, 0.20 px), because Rowell's figure shows FOV2 about 2.5 times more asymmetric than FOV1. The other shapes treat FOV2 as the mirror image of FOV1.

**The centroider.** A maximum-likelihood fit (Poisson plus read-out noise) of one LSF at the source's mean ν_eff, with free location, flux and background (plus AC location in 2-D windows). Blends of two stars are rendered on the window grid at many sub-pixel phases. The response r is the change of the fitted centroid divided by the change of the photocentre when one component loses a fraction κ of its light.

**When it was built.** The model was built, reviewed and revised on 20 November 2026: wave 1, an independent AI review, then wave 2 (09:55-11:00 UTC). This was before the project's DR3 test of the response (21 November) and before Gaia DR4 (2 December). The model file was last changed at 2026-11-20 10:49:02 UTC (file time). It was frozen, byte for byte, in the manifest of the project's pre-registration v1.6, created 2026-11-22T14:51:14Z (group `code/imported_by_twoclock`; manifest sha256 `436c5345595c3a80e5daa1214e85e67e3066c4dd440ae64c1875fdd9ae5c2b04`). These times are the project's file times and the manifest's own stamp. The earliest independent evidence that this exact file existed is its sha256 in the redacted v1.6 manifest published in de487d9a (which also gives the manifest hash), timestamped 2026-12-02T08:58:21Z, before Gaia DR4 opened (2 December 2026, 11:00 UTC). There was no pre-registered rule for the results in this record: they are model outputs plus the checks in Section 5.

**How the pre-registered DR4 test uses it** (plan v1.6, Sec. 6.2, in de487d9a). The headline two-clock fit uses the model's per-FoV harmonic nuisance terms (k ≤ 4, FoV from `transit_id`) and adds the blend jitter to the per-CCD errors. "The LSF response correction is computed and reported; the headline is not corrected." The project's calibration set, which gives the binding DR4 amplitude scale c_ref and the predictions of the registered check H9, uses a response grid built with this model (`wp_calib/calibset/out/lsf_response_grid_calib.npz`: AL separation, AC separation 0, 150, 300 and 500 mas, flux ratio 0.01-5, G 10 and 14, κ 0.1 and 0.3). That grid is also frozen in the v1.6 manifest. After the DR3 result, the plan's simulations drew the true response from the DR3 empirical response, while the fits kept the frozen model-based design (plan Appendix A).

## 4. Results

All numbers are model outputs. Unless stated otherwise, they are for the default LSF, G 12, κ = 0.05, two 5800 K stars, with both FoVs averaged.

### 4.1 Per-CCD precision

The model's photon-limited (Cramér-Rao) AL precision is 0.124 mas per CCD at G 14. In the DR4 pre-release sample, the four sources at G 13.97-14.26 have median `ipd_error_al` of 0.125-0.142 mas (AF CCDs used by AGIS), 1.00-1.03 times the model at their G. These are DPAC's formal IPD errors, so the agreement checks the photon budget and the LSF's sharpness, not the blend response. The agreement holds near G 14 only. For the three sources at G 9.0-11.9 the median `ipd_error_al` is 1.20-1.68 times the model, and for three sources at G 19.0-19.9 it is 1.45-1.71 times the model; two more sources (G 7.2 and 20.5) lie outside the model's table (G 8.5-20.0). Brighter stars also have a floor of about 0.08 mas in `centroid_pos_error_al`, which the photon model does not reproduce. The model's API (`sigma_ccd`) multiplies the photon model by 1.1 and applies a 0.08 mas floor, so it returns 0.136 mas at G 14.

### 4.2 Eclipse response of a blend

- **Formula.** r ≈ 1 − (s/S0)²(1 − 6w + 6w²) − fov·C1·(1 − 2w)·s.
- **S0.** Fitted to the full simulations: 119 mas (default), 116.5 (`alt`), 129.6 (`symmetric`). From the decomposition of the static bias: 121.2, 118.4 and 131.7 mas. S0 changes by less than 1 % over G 9-15.
- **C1.** 1.02e-3 per mas (default), 7.6e-4 (`alt`), 0 (`symmetric`). This term cancels only when the eclipsed CCD transits are balanced between the two FoVs. It dominates for unequal light: at q = 0.1 and 30 mas, r − 1 is −5.90 % in one FoV and −0.30 % in the other.
- **Equal light (q = 1), full fit against formula** (`files/response_model_fovavg.csv`):

| s (mas) | 10 | 20 | 30 | 40 | 50 | 60 | 100 |
|---|---|---|---|---|---|---|---|
| full fit r − 1 (%) | +0.34 | +1.38 | +3.17 | +5.80 | +9.40 | +14.18 | +52.59 |
| formula, S0 = 119 mas (%) | +0.35 | +1.41 | +3.18 | +5.65 | +8.83 | +12.71 | +35.31 |

- **Range of the formula.** It stays within 1 percentage point of the full fit up to 50 mas and departs beyond that. The module states its validity for r and the static bias as AL separations of 0-150 mas, and calls results beyond about 130-150 mas qualitative, because double peaks appear there and the single-LSF fit jumps to one component. (The project's recipe separately flags two-clock separations |Delta| > 75 mas, the limit of its covariance calibration.) Gaia data contradict the model's near-equal-pair branch at wide separations (Section 5.3).
- **Separation at which |r − 1| reaches 5 %** (both FoVs averaged / worst FoV; G 12): q = 0.1: 38 / 27 mas; 0.2: 57 / 39; 0.3: 91 / 60; 0.5: 46 / 39; 0.7: 39 / 37; 1: 37 / 37.
- To first order in κ both clock shifts of a 2+2 system are scaled by the same r, so their difference Delta is scaled, not rotated. For uniform scan angles the fractional bias of |Delta| is about 0.75 (r − 1).

### 4.3 The response depends on the estimator

The same blend gives different responses for different centroiders. At equal light and 40 mas (project check, γ = 44 mas Gaussian width, 58.9 mas pixels):

| estimator | r − 1 at 40 mas | effective S |
|---|---|---|
| exact peak of the blended profile (peak finder) | +26.04 % | √2·γ = 62 mas to leading order |
| least squares with a fixed Gaussian template | +9.74 % | 93.9 / 90.6 / 84.9 mas at 20 / 40 / 60 mas |
| Poisson maximum likelihood with a Gaussian template | +0.48 % | 428 / 410 / 384 mas (almost no amplification) |
| this model: physical LSF, IPD-like maximum likelihood | +5.81 % | S0 = 119 mas |

So the size, and even the presence, of the amplification depend on the LSF shape and the estimator. The physical-LSF number rests entirely on the reconstructed LSF. (The project check averages over the stellar colour combinations of the model grid, so its +5.81 % differs in the last digit from the +5.80 % of the shipped table, which is for two 5800 K stars.)

### 4.4 Static bias and sub-pixel jitter

- **Static bias.** With an asymmetric LSF, a blend's centroid carries an offset that does not depend on the eclipse. Its main term has opposite signs in the two FoVs, about ∓1.0e-3 per mas × w(1 − w)s², and there is a third-moment term in s³. In a plain 5-parameter fit these terms leak into the clock shifts, amplified by 1/κ: with true FoV labels the rms error of |Delta| is 0.5 / 5.3 / 13 % at |Delta| = 1 / 10 / 30 mas (G 12.3, q = 1). Per-FoV harmonic nuisance terms remove most of this. What is left is the response scale: median +0.25 / +0.93 / +1.9 / +4.4 / +9.2 % at |Delta| = 10 / 20 / 30 / 50 / 75 mas, and below 5 % in the worst case for |Delta| ≤ 30 mas (q 0.6-1).
- **A moving Delta.** These numbers are for a constant Delta. On simulations of the lead target TGV-62, whose Delta moves along its outer orbit, the static fit with the project's LSF terms (`lsf='harmonic'`: these harmonic terms plus κ × FoV columns) gives a separation biased by +15.1 % (48 simulations; +12 to +19 % in an earlier study), while the orbit-mode headline is not biased (+0.7 % ± 1.3 %). The bias needs both the κ × FoV columns and a moving Delta. The project's TGV-62 decision rules therefore use fits without the LSF terms (`lsf='none'`) (`twoclock/REPORT.md`; `wp_tgv62/REPORT.md`).
- **Jitter.** The centroid of a blend depends on the sub-pixel phase at which the window samples it. That phase is random from CCD to CCD, so the dependence is a random jitter. At G 12.3 and w = 0.5 (`files/jitter_static_summary.csv`), the rms is 0.028 / 0.112 / 0.252 / 0.709 / 1.701 mas at 10 / 20 / 30 / 50 / 75 mas for the default LSF. That is 1.12e-3 per mas × w(1 − w)s² at small s, more than 99.8 % in the first sub-pixel harmonic. At 30 mas the shapes give: `symmetric` 0.057, `alt` 0.267, `rowell2fov` 0.117 (FOV1) and 0.398 mas (FOV2). The jitter has not been measured on real blends. With the jitter added to the per-CCD errors, the simulated covariance of Delta is calibrated (χ²/2 between 0.7 and 1.9) up to 75 mas; with photon errors alone, χ²/2 is 3.2 at 30 mas and 43 at 50 mas (G 12.3, q = 1).
- **Offset third light breaks it.** 30 % of the light at 80 mas leaves 1.3 mas of error in the harmonic fit at every |Delta|.

### 4.5 A comparison with one printed approximation (Penoyre, arXiv:2512.05047)

Penoyre's paper "The position and resolvability of blended point sources" gives the peak position of two blended Gaussians of width γ, with flux 1 at 0 and flux l at separation r, photocentre x0 = lr/(1 + l) and ρ = r/γ. Its small-separation approximation (appendix, eq. `xm_simple`) is printed as x_m ≈ x0(1 − x0²/(lγ²)). Our series of the exact peak gives instead

x_m = x0 [1 − (1 − l)ρ² / (2(1 + l)²)] + O(ρ⁴).

This form follows from the paper's own intermediate expression for ε when it is substituted into the paper's own relation x_m = (r/2)(1 − 2ε/ρ²); the difference arises in that final substitution step. At equal light (l = 1) it gives zero offset, as the symmetry of two equal Gaussians requires, whereas the printed form gives −1.00 % and −6.25 % at ρ = 0.2 and 0.5. Our numerical check (`files/scripts/penoyre_peak_check.py`, output `files/penoyre_peak_check.csv`) solves for the exact peak. As ρ → 0, (x_m/x0 − 1)/ρ² is −0.240002, −0.111113, 0 and +0.055557 for l = 0.25, 0.5, 1 and 2. The series coefficients are −0.24, −0.111111, 0 and +0.055556; the printed ones are −0.16, −0.222222, −0.25 and −0.222222. At l = 0.5 and ρ = 0.5: exact −2.92 %, series −2.78 %, printed −5.56 %.

Notes: (i) the local arXiv metadata lists the newest version as 2026-03-23/24, and its source still prints the same form. We found no erratum or comment on arXiv. The journal version is RAS Techniques and Instruments 5 (2026), doi:10.1093/rasti/rzaf062; we did not check its text or any erratum. (ii) A peak finder is not Gaia's IPD (Section 4.3). For eclipses, what matters is the response, which is positive at equal light for the peak finder: +26.04 % at 40 mas for γ = 44 mas. (iii) We did not re-derive other expressions in the paper that build on eq. `xm_simple`. (iv) We have not contacted the author. We offer this as a comparison of one printed approximation.

## 5. Controls and checks

### 5.1 Independent review of the model (AI reviewer agent, 20 November 2026)

- **Reproduced.** By perturbation theory written independently of the builder's code, S0 = 121.0 / 131.7 / 118.2 mas (default / symmetric / alt) and the FoV coefficient 9.9e-4 per mas. A separate spline-LSF maximum-likelihood fit reproduces the static bias (q = 0.5, s = 30 mas: −0.3637 against −0.3637 mas) and the response (q = 1, s = 30: 1.0334 against 1.0326). It also reproduces the jitter (0.25 mas rms at 30 mas, about 1.0 at 60), the LSF tuning, and the precision check (observed 0.126-0.142 mas).
- **Problems found.** Three major: the jitter was averaged away in every two-clock simulation; FoV labels inferred from transit timing were wrong for 11-17 % of transits, while `transit_id` bit 15 gives them exactly; and the report was missing. There were also seven minor problems: the FoV first-order term was missing, FOV2 was treated as the mirror of FOV1, an interpolator extrapolated, a chromatic test passed by construction, and others. Wave 2 addressed all of them (`wp_lsf/REPORT.md`, review-response table). The window-class and gate item could not be simulated without DPAC calibration data; it got optional nuisance columns and stays an open issue.
- **Not re-reviewed.** The wave-2 additions (the `rowell2fov` shape, the jitter grid, the covariance calibration, the response correction `correct_delta`) were not re-verified by an independent agent.

### 5.2 Other checks in the work package

- **DR3 excess noise of 17 speckle pairs (Majewski et al. 2025).** Observed over predicted, after removing the eclipses' own photocentre term: 0.68-0.75 for the default LSF, 2.16-2.37 for `symmetric` and 0.63-0.86 for `rowell2fov`. So the asymmetric static term looks real, at about 0.6-0.75 times the default model.
- **Model double-peak onset.** 110 mas AL (q = 1), consistent with DR3 `ipd_frac_multi_peak`: 0 at ρ ≤ 0.14″ except two pairs at 1-2 %, and 47 % for one pair at 0.154″.
- **Pixel-level Poisson Monte Carlo.** No bias beyond the noise-free values (G 12, s = 30, q = 1: −0.2558 against −0.2557 ± 0.004 mas).
- **Checks that pass by construction** are labelled as such in the project report: pure-photocentre recovery, the wave-1 chromatic test, and `correct_delta` with the same LSF.

### 5.3 The Gaia tests at wider separations (separate work packages, with independent AI verifiers)

**Gaia DR3 (21 November 2026).** The project compared Gaia DR3 RUWE of eclipsing binaries whose companions are known from speckle or interferometry with the RUWE predicted from the eclipse-driven photocentre motion. Round 1 held each companion at one position. Round 2 put it at its position at each DR3 transit. The final round 2b applied every fix of the round-2 verifier and emulated the down-weighting of in-eclipse observations by AGIS, Gaia's astrometric solution. The amplitude c is fitted with r = 1, i.e. relative to the plain photocentre, together with a fraction of "inert" companions (about half) that do not behave as modelled. Round 2b (`files/dr3_empirical_amplitude.csv`, model `agis`, background floor 0.5, all grades; median and 68 % range):

| separation (mas) | < 60 | 60-100 | < 100 | 100-170 | 170-220 | 220-350 | > 350 |
|---|---|---|---|---|---|---|---|
| n | 14 | 12 | 26 | 11 | 8 | 14 | 17 |
| c | 0.92 (0.44-1.37) | 1.09 (0.39-1.64) | 1.00 (0.50-1.42) | 0.73 (0.38-1.14) | 0.22 (0.13-1.17) | 0.22 (0.03-1.27) | 0.20 (0.03-0.96) |

- **Beyond about 170 mas the medians fall to about 0.2.** Without the AGIS emulation (closed form) they are 0.20, 0.17 and 0.11. With it, the 68 % upper limits are 0.96-1.27, because large predicted signals saturate DR3 RUWE through down-weighting. So in DR3 the collapse rests on the medians; the collapse claim itself stands on DR4, where the registered check H9 gives E2 CONSISTENT (ratio 0.0, 95 % upper bound 0.027; below). These round-2b numbers are published in the pre-registration de487d9a (plan Sec. 22.3 and App. C), which notes that the AGIS emulation "has not been independently verified". A coefficient typo in the project's DR3 AGIS weight function, found on 7 December, changes no registered decision number; it affects the RR Lyrae part of round 2b (the plan's statement that the emulation 'changes the RR Lyrae RUWE by < 2 %' is wrong: up to +3.2 %), not the eclipsing-binary amplitudes quoted here, which use a separate emulation.
- **Where the over-prediction comes from.** In round 1, the project's calibration response grid, built with this model (Section 3), over-predicted DR3 by a factor of about 3-15 at 100-350 mas (fitted amplitude 0.1-0.3 with the grid response). Its near-equal-pair branch ("r up to 2-18 at 120-600 mas") was not seen. Round 1's companion geometry was later corrected, and the grid was not refitted in rounds 2 or 2b. The round-1 verifier's own 1-D simulation of a single-LSF fit supports the factor: its statement is that "the calibset/wp_lsf grid over-predicts DR3 at 100-350 mas". That simulation gives r = 0.16-0.35 at 170 mas and 0.05-0.27 at 200-300 mas for unequal pairs, but 13-19 for equal pairs at 170-400 mas.
- **The model's two branches.** This record's own table (G 12, two 5800 K stars, 2-D window) shows both. For q ≤ 0.3, r is below 1 beyond about 70 mas and falls to 0.41-0.67 at 150 mas and 0.12-0.15 at 250 mas, like the verifier's simulation and like DR3. For q = 1 it reaches 2.08 at 135 mas and then drops (0.94-0.40 at 175-300 mas); for q = 0.7 it reaches 13.1 at 300 mas. Across the project's full response table (other colours, G and κ), the default LSF gives r up to 17.6 for q = 1 and 29.2 for q = 0.7 in one field of view, 8.8 and 14.7 averaged over both, beyond 170 mas. What Gaia rejects is the amplification of near-equal pairs at wide separations. Round 2b's rule R2 bars it: "No forecast or threshold may use an IPD-grid response above 1 for near-equal pairs beyond 120 mas."
- **At 100-170 mas DR3 does not by itself contradict the model.** The amplitude 0.73 (0.38-1.14) is measured against r = 1 for a mix of light ratios. With the round-1 verifier's q-dependent single-LSF response in place of r = 1 (model `rq`, closed form), it is 0.41 (0.11-1.12). Both ranges include 1.
- **Below 100 mas the test is too coarse** to test the model's few-percent effects: 1.00 (68 %: 0.50-1.42; 95 %: 0.08-1.79). The round-1 verifier adds that r = 1 at 60-100 mas carries a 30-50 % error per system.
- **Verification.** The round-1 verifier confirmed the collapse with its own simulation. A second independent AI verifier checked round 2 (`docs/calib_verify/dr3consistency_v2/REVIEW.md`). It reproduced the fits exactly and found the collapse "unaffected", but found that the background density diverged as the predicted clock term approached the observed RUWE, that one 100-170 mas system (POW 150) was a cross-match error, and several defects in the companion-geometry sampler. Round 2b applied all of these fixes. Round 2's own amplitudes (for example c_eff = 1.11, n 31, below 100 mas, in `wp_calib/dr3consistency/REPORT_v2.md`) are superseded by round 2b and are not used in this record. Round 2b's AGIS emulation was not verified independently.
- **What changed afterwards.** The project's progress update #5 (21 November) reported the collapse "beyond ~0.17″" and that "every forecast that counted on wide companions gets cut". The plan then used the empirical response in its simulations (Section 3).

**Gaia DR4: the registered check H9 (official run, 7 December 2026).** H9 was run with the frozen fitter and evaluator, through a non-frozen wrapper written on 7 December after a copy run of the same frozen code had already given byte-identical outputs; its full report, including the wrapper, is the project's addendum 2 record (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271). Its collapse component E2 compares c_eff, the DR4 eclipse amplitude of calibration pairs relative to the plain photocentre, at 170-350 mas with that below 100 mas. E2 is CONSISTENT with a collapse if the ratio is below 0.5. The official `h9_summary.json` gives E2 CONSISTENT: ratio 0.0 (95 % upper bound 0.027; 17 pairs against 11). So DR4 shows no detectable eclipse shift for 170-350 mas pairs (all 17 have 2-D S/N below 3.7). The sample includes five near-equal pairs (light ratio about 0.65-1, from speckle or WDS magnitudes) for which the frozen predictions, built with this model's calibration grid, give r_eff 1.1-2.2; their measured shifts are at most 0.09 of the photocentre prediction. The ratio of 0.0 is less even than this model gives there for faint companions (r 0.08-0.51 at 175-300 mas along scan for q ≤ 0.3 in the shipped table), although the separations and samples differ. H9's size component E1 gives c_H9 = 0.80 (68 %: 0.71-1.23) below 100 mas, too wide to test the model's few-percent effects.

**The DR4 amplitude scale c_ref.** The published binding scale c_ref = 0.725 (n 7; sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682) is fitted on calibrators up to 170 mas, with predictions that use the calibration-set grid built with this model. In the calibration set's definition, c = 1 means that "photocentre physics and the wp_lsf response are right". So c_ref is a joint DR4 test of the photocentre physics and this model's response, and it came out below 1 (the calibration set's release-format dry run gives 0.91 +- 0.05 at true c = 1, so part of the shortfall is expected from the pipeline). Its cause is open (sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d, which gives an exploratory 0.75-0.80).

### 5.4 The publishing hub's checks (7 December 2026)

A verification agent of the publishing hub re-read every number in the project files and narrowed the claim:

- S0 spans 116-132 mas, not 119-132.
- The jitter of 0.25 mas holds for the default LSF only.
- The amplification depends on the estimator.
- Two provenance slips were corrected.

It also checked the Penoyre comparison numerically, and so did this record's own script (Section 4.5).

Two review agents of the hub then checked the draft against the project files and re-ran its scripts, which reproduced the shipped tables and figure byte for byte. They found that its DR3 numbers came from round 2, which the project had replaced with round 2b; that its claim that the model "already fails at 100-170 mas" was not supported; and that the official H9 run bears on the main caveat. This version uses round 2b, drops that claim, and reports H9 (Section 5.3). They also corrected smaller points: the precision check holds near G 14 only, the 75 mas flag concerns two-clock separations, a moving Delta biases the static fit, and the prior-art search was wider than first stated.

## 6. Limitations

- **Not DPAC's LSF.** The LSF is tuned to published plots. The DPAC paper on Gaia DR4 PSF modelling (Rowell et al. 2026, A&A 708, A174, 'Modelling of drift-scan related effects in Gaia's point spread function') was not used. The asymmetric terms (the FoV static term, the jitter, the FoV response term) scale with the coma-like asymmetry, which is uncertain by a factor of about 1.5-2.
- **Validity.** The formula holds for AL separations of about 50 mas or less. The module states its validity for r as 0-150 mas, qualitative beyond 130-150 mas where double peaks appear; the project flags two-clock separations |Delta| > 75 mas, the limit of its covariance calibration. Beyond about 170 mas Gaia DR3 and DR4 show the eclipse signal collapsing, against the model's near-equal-pair branch. For unequal pairs the module's docstring gives a mechanism (beyond about 130-150 mas the single-LSF fit jumps to one component), and the verifier's simulation also gives a low response; the project's files do not establish why near-equal pairs show no amplification.
- **Untested at small separations.** The few-percent amplification and the jitter have not been measured on real blends.
- **One LSF per FoV.** There is no CCD-to-CCD or time variation, and charge-transfer inefficiency and AL smear are ignored. Window-class and gate switching is not simulated. The 2-D windows use a separable PSF. Double peaks are judged with a 3σ local-maximum proxy. Stars are Planck spectra.
- **Offset third light.** Light offset by more than about 40 mas from the pair breaks the two-clock thresholds.
- **In the pipeline.** In an end-to-end twoclock test on the lead target TGV-62 (the package's earlier part-B setup: 24 simulations, median true |Delta| 19.9 mas), the orbit-mode |Delta| is biased by +4.6 %, and by +3.2 % after this model's response correction; the model's own response scale at |Delta| = 20 mas is +0.93 % (q = 1). So the model explains only part of the pipeline's bias there. The later 48-simulation test of Section 4.4 is a different setup (wp_tgv62's own simulator, release design): there the orbit-mode headline is not biased (+0.7 % ± 1.3 %), and with a moving Delta the static fit with the LSF terms is biased high.

## 7. What is new and what is not

- **Not new.** That the centroid of a blend is not its photocentre is well known. Prior work includes Penoyre (2026, RASTI 5; arXiv:2512.05047, December 2025; peaks of blended Gaussians), Holl et al. (2023, scan-angle-dependent IPD signals from close pairs), Lindegren et al. (2021), Rowell et al. (2021, the LSF calibration this model is tuned to), and Shahaf et al. (2026), who forward-model Gaia windows to recover companions below the LSF width, with constant fluxes. The response formula itself is elementary: it is a third-moment expansion.
- **Not new: variability-induced motion.** The shift of an unresolved pair's light centre when one star varies is the classical variability-induced mover (VIM) effect (Wielen 1996, A&A 314, 679). Gaia DR3 fits VIM solutions, and 160 eclipsing binaries also have one (Gaia Collaboration, Arenou et al. 2023). Recent work simulates VIM in Gaia DR4 epoch astrometry (Sivkova et al. 2026, arXiv:2611.14690; Decin et al. 2026, arXiv:2608.30641), and Makarov & Goldin (2016) measured VIM in Kepler pixel centroids. The project's scan notes that Sivkova et al. model the pure photocentre, with no LSF or IPD blend modelling. We did not check whether the other works treat the centroid response as different from 1.
- **Not found elsewhere** in the project's search: the Gaia-specific numbers from a reconstructed LSF (S0, C1, the jitter scaling), the estimator dependence of the eclipse response, the comparison with eq. `xm_simple`, and the Gaia DR3 and DR4 evidence against such a model's near-equal-pair branch.
- **The search was limited.** On 20 November the project searched arXiv titles and abstracts (one query capped at 200 results), a harvest of the astro-ph.SR, IM, EP and GA listings since 1 October, GitHub, Zenodo and the web, with no full text. On 21 November a 212-query ADS full-text scan (mostly 2023-2026) looked for eclipse-driven photocentre shifts and two-clock astrometry. None of these searches targeted the IPD response of blends. Treat novelty as "not found in a limited search".

Related records:

- Published: the pre-registration de487d9a (the model is a frozen dependency); the full-list result a45851cd; and its addendum d93e33c0.
- Drafted in parallel:
  - `gaia-twoclock-package` (published as sci:sha256:d4603e7861a399311a18f43d69e510e76e8a1f083ca992420cd5f00b90e23201): the package that imports this model.
  - sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271 (addendum 2): the official runs of H9 (Section 5.3), H8, R2 and TK1, the stage-09 outcomes of H4-H7 and the late addenda L1 and L4.
  - `gaia-predr4-nulls-and-limits`: pre-DR4 nulls and limits, using the same round-2b DR3 amplitudes.
  - `gaia-round3-signtest-exploratory` (published as sci:sha256:03435b4f9650b0f634f6907f0a7dc4b652d8d6e2a9e9b30f960fb52e31635e85): an exploratory DR4 sign test whose blend simulations use the project's image model.
  - `gaia-ipd-harmonic-phase-pa` (published as sci:sha256:362c657d35c679fe24cc97e3a2f420daab82afc08c5cdad3ffa72c84417e9f79): an empirical DR3 IPD diagnostic of companion position angles.
  - `gaia-dr3-window-class-rrlyrae` (published as sci:sha256:98e0cd9aa0e2bb3901508fd13b22d5484c2c1d7748eb6ff7a0be2abf8f4ac277): a DR3 systematic at the G = 13 window-class boundary.
  - `gaia-ztf-eclipse-shift-to-neighbour` (published as sci:sha256:1f3f94fc5ab5816e033edc3e340e31b8bc841ac2fce9bdabcc7d642cb28f0b31): a ZTF response, which says nothing about Gaia's.

This record does not repeat their results.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `README.md` | this record | (signed manifest) |
| `LICENSE` | SCI baseline licence | (signed manifest) |
| `files/fig_response_model_vs_dr3.png` | the figure: (a) model response against AL separation, with the module's stated validity limit; (b) Gaia DR3 empirical amplitude by separation (round 2b) | `fb5a00d7eeac56a29805e365152d73e18e85217072198877728cf465470e75b7` |
| `files/response_model_fovavg.csv` | model response r per LSF shape (default, symmetric, alt), flux ratio q and AL separation 0-300 mas: per FoV (`r_fov_plus`, `r_fov_minus`), FoV-averaged, and the leading-order formula; G 12, κ 0.05, two 5800 K stars, component 1 eclipsed. The s = 0 rows have no fitted r (0/0) and print s as -0 | `7f1253489e55e8ccbb7bb6dc8dd79bc52a2e0893bdebeff9b7d6f50c3e2aebe3` |
| `files/jitter_static_summary.csv` | per-CCD sub-pixel jitter rms and static bias per LSF shape (`rowell2fov@fov2` is the FOV2 shape) at G 12.3, w 0.5, s = 10-75 mas, with the small-s jitter coefficient | `fa8b53fba257dc86abe27f901174739487e08ec022c1311c1332fe235d4d4624` |
| `files/dr3_empirical_amplitude.csv` | the project's computed Gaia DR3 eclipse amplitude per separation bin, round 2b: median, 68 % and 95 % ranges and Δln L at c = 0, for quality `all` or `A2` (best geometry). Models: `agis` (the headline, AGIS down-weighting emulated), `closed` (closed form, no emulation), `agis+nbad` (adds the count of down-weighted observations; diagnostic only), `rq` (closed form with the round-1 verifier's q-dependent single-LSF response instead of r = 1); `yfloor` is the background floor on RUWE² (0 = none); `hi` = 1e9 means no upper bound; no identifiers | `6084a5db56f495ddaddecfd723bbd4cadcc1262dd77d3269debead3ba6dab83f` |
| `files/penoyre_peak_check.csv` | exact peak of two blended Gaussians against the printed and series second-order forms, and the peak finder's response | `dd01219a1c8619571dad501d55b989c40fae19ed45e6045b2b10426f720a9581` |
| `files/scripts/penoyre_peak_check.py` | standalone script that writes `penoyre_peak_check.csv` (numpy, scipy) | `816d8520bb0c77aae3cbf593b86349982ac2cd0a9eec37b8e164ceb296fe0964` |
| `files/scripts/make_record_tables.py` | script that builds the three model and DR3 tables and the figure from the project files (arguments: the project folder and an output folder; nothing is written to the project folder) | `b474282e8c39e3fe0228e95fae5720e1a716de210eee41d1daa6fe056777fb2e` |
| `files/lsfmodel/src/lsfmodel.py` | reading copy of the LSF model and API (one table redacted, see below; MIT licence as code under files/) | `6a9bf06a972ad212ea82468f041226a2f3ffca613f44c6becbe6d210b918c1b4` |
| `files/lsfmodel/out/response_grid.npz` | exact copy of the model's static-bias grid, loaded by `static_bias_interp` | `15dbb6d4500f51574d260f7e4e75013c2eb391b23c53d2931b1eca83047b26bc` |
| `files/lsfmodel/out/jitter_grid.npz` | exact copy of the model's jitter and static-bias grid, loaded by `jitter_sigma` and `static_bias` | `39c4e8dcb2d3225e2d634ca1e82b163370127ad0e337495ed3f9f032d15f2faa` |
| `files/lsfmodel/out/model_precision_vs_G.csv` | exact copy of the model's per-CCD precision against G, loaded by `sigma_ccd` | `03a862e148251330469d73b7f368d800fba3ea6f224a46bdecaf46661dfa8a33` |

`files/lsfmodel/src/lsfmodel.py` is a **reading copy** of the project file `wp_lsf/src/lsfmodel.py`:

- **What was redacted.** We replaced the 25-row table `_TEFF_BPRP`, an approximate extract of the Pecaut & Mamajek (2013) Teff to BP-RP table whose reuse terms are not stated, with `None`. We also added a guard to `bprp_of_teff` and a 3-line header. Nothing else differs. The original contains no private paths or names.
- **What a user must supply.** Functions that take stellar temperatures need a Teff to BP-RP table. Building LSF profiles needs ESA's EDR3 passband file at `data/passband/GaiaEDR3_passbands_zeropoints_version2/passband.dat`, next to `src/` (from https://www.cosmos.esa.int/web/gaia/edr3-passbands; not shipped).
- **What runs without them.** These functions ran with only the three shipped data files on a scratch copy: `response_analytic`, `jitter_sigma`, `static_bias`, `static_bias_interp`, `sigma_ccd`, `ccd_sigma_eff`, `harmonic_nuisance_columns`, `twoclock_design` and `fov_from_transit_id`.
- **The `rowell2fov` shortcuts.** For variant `rowell2fov`, the analytic shortcuts (`response_analytic`, `jitter_sigma_analytic`) use the default constants (`C1_FOV2` is empty). Use the tabulated `jitter_sigma` and `static_bias` for that variant.

Project files cited (not shipped; sha256 of the file as read on 2026-12-07):

| project file | sha256 |
|---|---|
| `wp_lsf/src/lsfmodel.py` (original; equals the v1.6 manifest entry) | `9cc8fcd6de8c3af6f48e3306e5c8113224251ca541e78d390b749260f61ce4f9` |
| `wp_lsf/REPORT.md` | `bd8797fd29f31e1a7d660445d3d0943f0946a9fea9acf38149f6b25e506f5ec0` |
| `wp_lsf/review/REVIEW.md` | `c5c36bad41e468a8cb48a676cf9b673a65f87faa08525d253878d1665ea34783` |
| `wp_lsf/out/response_table.csv.gz` (input of the response table; the full-table maxima in Section 5.3) | `9828aee555d8b1b74b780508132d231291ebb0255e6f8ae96e976ffecbac27ad` |
| `wp_lsf/out/jitter_grid.csv` (input of the jitter table) | `2a45f4e11b1358b26a31614fcf048f4787a97c459375f2c46ee2114f09b524f6` |
| `wp_lsf/out/prerelease_ccd_stats.csv` (pre-release per-source medians; Gaia-derived, not shipped) | `54e43627230ca19ca5ffbe8a070a4a3dd9b06904a9c9fe1477ef2a3accea869e` |
| `wp_lsf/out/majewski_ratio_summary.csv` | `96df2bbe495b6d89474baa9b7e3603c5c2951ed31552416b4fce7aa284645719` |
| `wp_lit/out/ipd_bias_formula_check.txt` (estimator comparison) | `73403981fd8923945724f50cc2bca586083242c7f0e4e685c739b6d564212870` |
| `wp_lit/scripts/ipd_bias_formula_check.py` | `81cc4fab39066c13fd647fe93611953fc8708559680d494d73e26c8b530554e1` |
| `wp_lit/review/REVIEW.md` (the review that found the eq. `xm_simple` difference) | `01b9fe228f7987d82f3475868c8babd1d5c34571781ba6e216ff8ad5fcffbde8` |
| `wp_lit/out/prior_art_and_scoop.md` (prior-art scan, 20 November, morning) | `cc230b8c4233e3df1e8c85658cfdd8092cfcc36987c54bceb768c264c876c46c` |
| `wp_lit/out/update_2026-11-20/prior_art_update.md` (prior-art scan, 20 November, afternoon) | `872c834d92343ec5a9e818122d3243e1fc79801a4b3a5d5aa14fbd96dccd115a` |
| `wp_lit/out/update_2026-11-21_ads/prior_art_fulltext.md` (ADS full-text scan, 21 November) | `10269378d7993a47cccaa46e058bb85988166ba2fb3be6f31158a8af674ceac1` |
| `wp_calib/dr3consistency/REPORT.md` (round 1) | `0e3fd3ceba97231c6a2767e6fb9e59d69a53f8a72ccf68c43b839b1f71ba3f30` |
| `wp_calib/dr3consistency/REPORT_v2.md` (round 2, replaced by round 2b) | `fccda7ca1ccb3481025cc35b9e14674800d1638a4e03a685e2f78b084dfdf602` |
| `docs/calib_verify/dr3consistency/REVIEW.md` (verifier of round 1) | `9cbf4cb241a0823fd9f653f620ccf6644cde7cd8ce1cd3c458805cab2adb4dcc` |
| `docs/calib_verify/dr3consistency_v2/REVIEW.md` (verifier of round 2) | `aae8174f2c1a63eca76fb4bb9431d2fad6307f2336203681d44a436ec161e7c3` |
| `prereg/out/v15/calibration/text/DR3_RULES_v15.txt` (round 2b; reproduced in de487d9a, App. C) | `76ffb5d8d2533a66fe2755d0d920f3547454ddc2a5e6726e99cf596d321a4735` |
| `prereg/out/v15/calibration/dr3c/out/c22_fits.csv` (round 2b fits; input of the DR3 table) | `cf216299325849c7320bbc9678c3343415244945781e34cc12f8d18b4f22df8f` |
| `wp_calib/calibset/REPORT.md` (calibration set; definition of c) | `099aadbc4e262e2abaf2960bc1c5ad8328d524da75a2f1fa995e0057f20a9563` |
| `wp_calib/calibset/out/lsf_response_grid_calib.npz` (calibration response grid built with this model; in the v1.6 manifest) | `e8f3d12b7e5b4b779ff9421452c44af4a262606f142f82ad04c615039e153611` |
| `prereg/out/v15/calibration/text/H9_v15.txt` (definition of H9) | `5cfbb09bb83f559d0dc5467517cd4a3f0eed19b4bd0e10c46fc7f11be0b8dcd9` |
| `release/runs/release__secondary_v15/h9/h9_summary.json` (official H9 run, 7 December 2026) | `f3a1a3197590ff1ec4bef7403d182bb3b6ad81f3e41256e72164c4ac5583efcd` |
| `twoclock/REPORT.md` (moving-Delta bias of the static fit) | `924aae3e43bb82733db5c7c4aab8dc9e5c6122f17d553a4f242bd1bd0500a0f3` |
| `wp_tgv62/REPORT.md` (TGV-62 rules use `lsf='none'`) | `2491d6365524ef6acfa81d7c2c049a3af1a8f659620498e220350d894d69e7a6` |
| `docs/updates/make_update_05.py` (progress update #5) | `4da9f5850b09cc49e8e38ad323e2b065842afd70e879c5e77c2bb6e93f17a9d5` |
| `prereg/manifest.json` (v1.6 freeze manifest) | `436c5345595c3a80e5daa1214e85e67e3066c4dd440ae64c1875fdd9ae5c2b04` |

The three data files that `lsfmodel.py` loads at run time (`response_grid.npz`, `jitter_grid.npz`, `model_precision_vs_G.csv`) are not in the v1.6 manifest. Their file times (20 November 2026, 08:36-10:18 UTC) predate the freeze, and the shipped copies are byte-identical to the project files as read today.

## 9. Data sources and provenance

- **Gaia DR4 pre-release epoch astrometry** (ESA, 12 sources, June 2026), from https://www.cosmos.esa.int/web/gaia/dr4-prerelease.
  - Project file: `gaia-dr4-prerelease-epoch-astrometry_2026-06-26.zip`, sha256 `07f0e8d9ac97a29ea376a0c7242de3124d2a08ad72aba0958d6575d94d35fa0b`, file time 2026-11-20 07:45:52 UTC.
  - Used: per-source medians of `ipd_error_al` and `centroid_pos_error_al`, and the FoV and CCD-row bits of `transit_id`. Quoted in prose only, as ranges; no rows or columns are shipped.
  - Re-fetch: from the ESA page above.
- **Gaia EDR3 passbands** (version 2), from https://www.cosmos.esa.int/web/gaia/edr3-passbands.
  - Project file: `pb.zip`, sha256 `d22a1d765a2e3e6815a9cb7e9bf0cf999c4bd1473148c0b031e57e6aac0e3b8f`, file time 2026-11-20 08:23:02 UTC.
  - An input of the model; not shipped.
- **Gaia DR3** (RUWE, astrometric excess noise, `ipd_frac_multi_peak`, observation counts).
  - Used in the project's DR3 consistency and Majewski work packages. Gaia-derived project files, not shipped:
    - `wp_lsf/out/majewski_dr3.csv` (DR3 columns of the 17 speckle pairs), sha256 `51f03ab2adb30ca928fac98ba581196d1989f55eb4a8ed94743df521591f77a7`, file time 2026-11-20 10:18:54 UTC;
    - `wp_calib/dr3consistency/data/calib_systems_snapshot.csv` (DR3 columns of the calibration systems, including `dr3_ruwe`), sha256 `755888e3077a35052a270d58530c31695d9c1050d24e1a5b53cf6c0cb072cfa1`, file time 2026-11-21 09:57:17 UTC;
    - `prereg/out/v15/calibration/dr3c/data/dr3_badobs.csv` (RUWE and observation counts for the AGIS emulation of round 2b), sha256 `017927686735bf4c5a843f4dd96bdc7ca1d62706fe87a04696da96319c33dad0`, file time 2026-11-21 12:56:16 UTC.
  - This record ships only the project's computed amplitudes per separation bin (no identifiers, no archive values).
  - Re-fetch: `gaiadr3.gaia_source` columns `ruwe`, `astrometric_excess_noise`, `ipd_frac_multi_peak`, `astrometric_n_obs_al` and `astrometric_n_bad_obs_al` by `source_id` from the ESA Gaia archive.
- **Gaia DR4 epoch astrometry** (official H9 run, 7 December 2026). Only summary values of the project's `h9_summary.json` (sha256 above) are quoted; no rows are shipped. The fetch is described in the project's addendum 2 record (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271). Re-fetch: the DataLink EPOCH_ASTROMETRY products by DR4 source identifier from the ESA Gaia archive.
- **Companion geometry for the DR3 test and the calibration set:** the Washington Double Star Catalog (WDS), the Fourth Catalog of Interferometric Measurements of Binary Stars (INT4) and the Sixth Catalog of Orbits of Visual Binary Stars (ORB6), all kept at the U.S. Naval Observatory, plus published SOAR speckle measures. They were used in the project's DR3 and calibration-set work packages; no values are shipped.
- **Literature used for tuning or checks** (not shipped):
  - Rowell et al. (2021), LSF plots read from Fig. 12.
  - Majewski et al. (2025, arXiv:2511.07554), speckle list.
  - Penoyre (arXiv:2512.05047, CC BY 4.0), one equation quoted.
- **Gaia licence.** Gaia data are under ESA's CC BY-NC 3.0 IGO terms, outside the CC BY 4.0 grant of this record. The hub licence notice (sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544) states the terms. Every shipped table holds only values computed by the project or by this record.

## 10. Use of AI

AI agents (Claude Code) built and tuned the model, ran the simulations, made the checks and wrote this record. The independent checks were separate AI agents:

- the reviewer of the model (Section 5.1);
- the reviewer of the literature work package, which found the eq. `xm_simple` difference;
- the two verifiers of the DR3 consistency test (rounds 1 and 2);
- the publishing hub's verification agent and its two review agents (Section 5.4).

This record's own script repeated the Penoyre check numerically. No person reviewed the model or this record before publication. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations, among others:

- the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272);
- the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940);
- the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers).

ESA's DR4 pre-release page asks users to follow the Gaia credit and citation instructions at https://gea.esac.esa.int/archive/documentation/GDR3/Miscellaneous/sec_credit_and_citation_instructions/. The EDR3 passbands are described by Riello et al. (2021, A&A 649, A3, doi:10.1051/0004-6361/202039587).

This research has made use of the Washington Double Star Catalog maintained at the U.S. Naval Observatory (WDS: Mason et al. 2001, AJ 122, 3466, doi:10.1086/323920).

INT4 and ORB6 are also maintained at the U.S. Naval Observatory; the published records give no acknowledgement text for them, and their terms are not established by this record. The SOAR speckle measures come from published SOAR speckle tables (AJ 158, 48; AJ 160, 7; AJ 162, 41; AJ 164, 58; AJ 166, 139; and a 2026 AJ machine-readable table). No values from any of these catalogues are shipped.

References for the model:

- Rowell et al. 2021, A&A 649, A11, doi:10.1051/0004-6361/202039448: the LSF properties the model is tuned to;
- Lindegren et al. 2021, A&A 649, A2, doi:10.1051/0004-6361/202039709: the ν_eff(BP-RP) relation;
- Rowell et al. 2026, A&A 708, A174, doi:10.1051/0004-6361/202558618: the DPAC paper on Gaia DR4 PSF modelling ('Modelling of drift-scan related effects in Gaia's point spread function'), not used here.

The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.
