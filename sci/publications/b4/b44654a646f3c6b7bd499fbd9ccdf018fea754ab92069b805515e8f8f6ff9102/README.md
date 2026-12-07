# No confirmed sub-minute flash in Euclid VIS exposures at L2: the pre-registered primary test disfavours the DWF flash rate (95% limit 0.0796 per deg² per hour, p = 0.021) but does not exclude it

> **What this is.** One record for a four-part program of the project, run 27-29 November 2026. It tests the
> rate of sub-minute optical flashes reported by the Deeper, Wider, Faster (DWF) programme (Goode et al. 2025) in
> single 560.52-s exposures of the Euclid VIS camera (Euclid Data Release 1). Euclid observes from the Sun-Earth L2
> point, far beyond the satellites and debris whose sunlight glints dominate ground-based searches.
>
> **Result.** It is a limit, not a detection. The pre-registered primary test (the 634-observation blind test set)
> gave p = 0.051 under the frozen rules; with the adversarial check's reclassification of two flashes as cosmic rays
> and its corrected completeness it gives p = 0.021 and a 95% upper limit of R(>0.44 Jy ms) < 0.0796 per deg² per
> hour. That is above the pre-registered exclusion level p < 0.01: the DWF rate (0.477) is **disfavoured, not
> excluded**. One low-S/N event stays unresolved.
>
> **Secondary (post-unblinding choice).** Combining all blind samples (1,250 wide observations, the self-calibration
> field and the test set; 172.9 deg² h effective) gives 0.0274 per deg² per hour (p = 0.0029), 17.4 times below the
> DWF central rate and 5.3 times below its 90% lower bound (0.145). The replication samples enter this number only
> under the two-sample reading of a v3 injection control that was made primary after unblinding; read literally,
> only the primary test remains. Treat 0.0274 as secondary.
>
> **Main caveats.** (1) The pre-registered primary test (blind test set alone) gave p = 0.051 under the frozen rules;
> with the check's post-hoc reclassification (n = 3 to 1) and corrected completeness it gives p = 0.021. Both are
> above its exclusion level p < 0.01, so the DWF rate is disfavoured there, not excluded. The p = 0.0029 of all blind
> samples together is a secondary statistic. (2) The limit assumes a flat or red spectrum; a blue flash (spectral
> index +2) is not excluded. (3) The project's adversarial checks lowered the completeness by a factor 0.889 and
> reclassified two of the three first-reported unexplained flashes as cosmic rays; the numbers here are the corrected
> ones. (4) The SCF and W enter the combined numbers only under the two-sample reading of a v3 injection control, made
> primary after unblinding. Read literally, neither is combined, and the result is the primary test alone (limit
> 0.0796).
>
> **Pre-registered.** Three frozen rule sets (v1, v2, v3), each frozen before the data it governs were read; changes
> and choices made after a freeze are listed in Section 3. The first design failed its own pilot criteria and was
> stopped.

## 1. Question

DWF reported sub-minute optical transients in 20-s images: two events with g = 20.55 and 20.25, implying
4.72 × 10⁵ events per day over the whole sky, or 0.477 per deg² per hour (90% range 0.145-1.12; arXiv:2509.07592).
Ground-based searches of this kind are dominated by glints of sunlight from satellites and debris
(arXiv:2509.25947, arXiv:2610.09394; see also arXiv:2011.03497 and arXiv:2310.17322). DWF themselves rejected
electronic artefacts and asteroids, ruled out glints from satellites below 800 km and strongly disfavoured glints from
higher orbits (arXiv:2509.07592). If the DWF events are astronomical and have no counterpart visible to Euclid, a
telescope at L2 should see them at the same rate; if they are local glints, it should not. Question: do Euclid VIS
single exposures contain flashes shorter than one exposure at the DWF rate?

## 2. Data

- **Euclid DR1 VIS single-exposure catalogues and pixels.** The single-exposure source catalogues (one per exposure)
  and the DET quadrant frames (science, noise and flag planes), read from the copy that IRSA serves on AWS
  (`s3://nasa-irsa-euclid-dr1`, anonymous access) between 27 and 29 November 2026. Catalogues were streamed and not
  kept; pixels were read as byte ranges around each candidate. The release listing held 42,092 catalogue files
  (20.454 TB); 6,336 observations with 3-12 long exposures were eligible.
- **Samples** (seeded; identifiers in `files/observation_samples.csv`):
  - stage 1: 127 observations, 506 long exposures (pilot of v1, development set of v2);
  - stage 2: 634 observations, 2,526 long exposures (blind test set of v2);
  - W: 1,250 of the 5,575 remaining observations, 4,994 long exposures (v3, drawn with seed 20261128);
  - SCF: the Euclid self-calibration field, 16 visits cut into 302 pseudo-observations of 3-4 consecutive long
    exposures (1,206 long exposures; v3).
  - The other 4,325 eligible observations were never searched.
- **Checks only:** JPL Horizons (Euclid state vector, target -680) and the JPL Small-Body Identification API for known
  asteroids; 34 meteoroid impacts on Euclid from arXiv:2611.16548 (Table 10); the NOAA SWPC list of solar proton
  events.

## 3. Methods

**The prediction.** The fainter DWF event (g = 20.55 in 20 s) has a fluence F0 = 0.4376 Jy ms. Spread over one
560.52-s Euclid long exposure, a flat-spectrum flash of that fluence has a mean I_E of 24.17, where real point
sources have a 7-pixel S/N of about 30. The DWF rate rests on 2 events; the project infers an area-time of
5.61 deg² h from DWF's rate and interval (a flat-prior Gamma(3) posterior reproduces it). The primary
model ("floor") does not extrapolate the rate below the DWF fluence, uses a cumulative fluence slope of 1.5 and a
flat spectrum. Slopes 1.0 and 2.0, spectral indices +2 (blue) and -1 (red), and a "limit" reading that anchors the
DWF rate at g = 23 (the DWF 20-s detection limit) are secondary.

**Test T1 (frozen in v1, kept in v2).** p = P(k ≤ n | N = n + 2, q = E_eff/(E_eff + 5.61)), an exact conditional binomial
test of the Euclid count n against the DWF count 2, where E_eff = N_expected/R0 is the completeness-weighted
area-time. The DWF rate is excluded if p < 0.01. The limit is the Poisson 95% upper limit on n divided by E_eff.

**v1 (frozen 2026-11-27T08:33:22Z; first stage-1 read about 08:37Z).** A catalogue search for "orphan" point
sources present in one exposure and absent from all others of the same observation, with a mover veto. It failed
its own pilot criteria (Section 4.1) and was stopped.

**v2 (frozen 2026-11-27T12:27:48Z; first stage-2 read 14:21:25Z).** The chain that produced every limit here:
- Catalogue cuts: long exposure, 7-pixel S/N ≥ 10, not saturated, inside a point-source morphology envelope,
  absent from every other exposure of the observation, no artefact flags, no saturated star within 15", no
  persistence from the previous exposure, F ≥ F0. Stream S0 keeps candidates whose catalogue cosmic-ray bit is 0;
  stream S1 tests 25 random candidates with the bit set per observation.
- Pixel test in the DET frames: fit by real stars of the same quadrant (reduced χ², residual counts, wing
  fraction) with thresholds frozen from clean persistent stars in development data, and absence (masked for cosmic
  rays) in at least two other long exposures.
- Vetting of every automated pass: difference image (V1), known asteroids (V2), L2 impacts within 200 s (V3),
  persistence and readout smear (V4), and a visual verdict (V5) on a panel, with hidden injected flashes ("salts").
  "Ambiguous" counts as a flash. An unexplained flash is a pass with V1 = transient, no V2-V4 explanation and a
  PSF-like or ambiguous verdict.
- Completeness C(F) = catalogue completeness of real point sources (used as natural injections) × (1 - chance
  loss to the absence test) × pixel-chain acceptance of real-star injections × salt recovery.
- Two changes to the checker-derived pixel test were made on development data and frozen before stage 2.

**v3 (frozen 2026-11-27T16:51:35Z).** A replication with the v2 code unchanged (hash-checked on every run), frozen
before the v2 stage-2 result was unblinded (28 Nov 09:01Z) and before any SCF row, SCF pixel or W file was read.
It added: a separate blinded vetter (a Claude model instance called once per image, never shown the key) with a
false-acceptance rate measured on panels titled with a random ID only (Section 5); the SCF and W samples; a
replication rule (refute the stage-2 residue as a steady population if the expected count k × E_eff(R)/E_eff(stage 2)
is ≥ 3 while none recurs); and claim conditions, which include an impostor budget (false visual acceptances, missed
movers and stellar flares).

**Blinding.** In every blind sample the visual verdicts were written and hashed before the salt key was opened: stage 2
on 28 Nov (verdicts logged 09:00:01Z, key read 09:00:05Z), SCF on 28 Nov (09:16:52Z, 09:17:00Z), W on 29 Nov
(02:34:40Z, 02:34:58Z).

**Decided after the freezes.** Each item says whether it makes the result stronger or weaker.
- v1: the pixel-vetting injection model was changed after a debug run on 45 stage-1 observations, and v1's analysis
  code was not hash-frozen (Section 5). It made the vetting more permissive; v1 sets no limit.
- The v1 check's result that the cosmic-ray floor can be removed used a rule set after inspecting 2 of its 8
  observations (Section 4.1). It only motivated v2 and enters no limit.
- v3: the eye-factor convention for W and for the replication rule (full-backstop salt recovery in every sample) was
  written on 28 November (19:58:49Z), after the v3 freeze but before any W pass, verdict or key was read. It lowers
  E_eff (weaker).
- The two-sample reading of the v3 injection control was made primary after unblinding (Section 5). It lets the SCF
  and W enter the combination (stronger).
- The check reclassified two stage-2 passes as cosmic rays after unblinding, so n went from 3 to 1 (Section 4.2;
  stronger).
- The ×0.889 completeness correction and the SCF salt factor with the smear veto (16/20) come from the checks (weaker).
- The headline combination uses the blind samples only. The combined limit declared in v3 also includes the
  non-blind stage-1 development set: 0.0257 with it, 0.0274 without (`files/combined_limits.csv`; weaker).

## 4. Results

All rates are R(>0.44 Jy ms) per deg² per hour, 95% upper limits, primary model. "Corrected" means after the
project's adversarial checks (Section 5). Per-sample values are in `files/arm_summary.csv`, combinations in
`files/combined_limits.csv`.

### 4.1 v1: the frozen design failed

The 127-observation pilot (29.96 deg² h) left 6,361,016 catalogue survivors, 107,691 of them at F ≥ F0. Most are
cosmic-ray hits (v1 deliberately did not cut on the catalogue's cosmic-ray bit) or deblending fragments of
persistent sources. The frozen mover veto removed 95.7% of simulated flashes, so completeness was 0.033, and the
pilot failed its criterion S1b. All 22 that passed v1's pixel vetting among 400 survivors drawn at random were
cosmic-ray hits (only 1 of them at F ≥ F0). The adversarial check then showed, with a rule set after inspecting 2 of
its 8 observations, that at the DWF fluence the floor can be removed: in 8 observations, 0 of 1,198 candidates with
the cosmic-ray bit unset passed a pixel test calibrated on clean stars (0 of 1,185 in the other 6 observations). That
led to v2. v1 sets no useful limit.

### 4.2 v2 stage 2, the pre-registered primary test (blind)

634 observations, E = 149.4 deg² h. 54,157 S0 candidates gave 53 automated passes; S1 had 0 passes in 15,850 tested.

| | as filed | after the check |
|---|---|---|
| unexplained flashes n | 3 | 1 |
| E_eff (deg² h) | 67.0 | 59.6 |
| DWF flashes expected | 31.9 | 28.4 |
| T1 p | 0.051 | 0.021 (0.017-0.029 over the completeness variants) |
| 95% upper limit | 0.116 | 0.0796 |

Verdict: the DWF floor rate is not excluded at the pre-registered p < 0.01; it is disfavoured. With the frozen count
n = 3 and the corrected completeness, p = 0.062 (computed for this record from the shipped E_eff). The remaining
event, 2605362 (observation 5925, exposure 0, quadrant 59; RA 49.32615, Dec -41.12155), has S/N 11 on the bright
bulge of NGC 1291, 48" from its nucleus, below the calibrated S/N range of the pixel test. Its fit cannot tell a
point source from a cosmic ray, and the check judges a cosmic ray most likely, but by the frozen rules it counts.
A post-hoc restriction to S/N ≥ 20 gives n = 0 and p = 0.009; that is not the frozen rule. Three other passes
(2004855, 2510205, 2778643) are explained only by the frozen readout-smear flag, which also fired on 3 of 20 salts;
without that flag the analysis agent counted n = 6 and p = 0.12. The check's PSF fits give χ² 5.9-36.8 for these
three, at the 93rd-97th percentile of injections that pass the frozen test (median about 1-1.5).

**Which verdicts make n = 1.** The check's numberless blind re-inspection called 2004855 and 2778643 "ambiguous" and
2510205 a cosmic ray. It also called pass 2091258 "ambiguous" (V1 transient, no smear flag; the analysis agent called
it a cosmic ray). The corrected n = 1 keeps the analysis agent's verdict for 2091258 and takes the check's for 2117658
and 2762110. It equals the count from the check's eye-free criterion (ePSF χ² < 3: only 2605362). With the check's
blind verdicts and the frozen V1-V4, n = 2: stage 2 p = 0.0395, limit 0.1057; all blind samples p = 0.0057, limit
0.0364 (computed for this record from the shipped E_eff values).

### 4.3 SCF (v3 stage 1, blind)

16 visits, E = 65.5 deg² h. 19,006 S0 candidates gave 18 automated passes, all cosmic rays; S1 had 0 passes in
7,550 tested; 20 of 20 salts were recovered by the blinded vetter. n = 0. As filed, E_eff 35.1 deg² h, p = 0.019,
limit 0.0855. Corrected (smear-veto loss in the salt factor, 16/20 instead of 20/20, and the ×0.889 completeness
factor): E_eff 24.9 deg² h, p = 0.034, limit 0.120.

### 4.4 W (v3 stage 2, blind)

1,250 observations, E = 294.5 deg² h. 104,483 S0 candidates gave 102 automated passes: 97 cosmic rays, 2 movers,
2 variable sources and 1 ambiguous case explained by its difference image. S1 had 0 passes in 31,250 tested. n = 0.
As filed, E_eff 99.8 deg² h, p = 0.0028, limit 0.0300. Corrected: E_eff 88.4 deg² h, p = 0.0036, limit 0.0339
(14.1 times below the DWF rate). The T1 of W alone is descriptive in v3.

### 4.5 All blind samples together (secondary statistic)

| samples | n | completeness | E_eff (deg² h) | DWF expected | T1 p | 95% limit |
|---|---|---|---|---|---|---|
| SCF + W + stage 2 | 1 | corrected | 172.9 | 82.5 | 0.0029 | **0.0274** |
| SCF + W + stage 2 | 3 (as filed) | corrected | 172.9 | 82.5 | 0.0093 | 0.0448 |
| SCF + W + stage 2 | 3 (as filed) | as frozen | 193.8 | 92.4 | 0.0075 | 0.0400 |
| SCF + stage 2 (W left out) | 1 | corrected | 84.5 | 40.3 | 0.011 | 0.0561 |

Rows use the W check's recomputation; the W analysis agent filed E_eff 194.85 and p = 0.0074 for row 3. The last row leaves W
out but keeps the SCF, which also fails the one-sample reading; it is for comparison only. Read consistently, the
one-sample reading leaves only the v2 blind test set (Section 4.2). Combinations that add the non-blind stage-1
development set are in the file. Figure: `files/flash_rate_limits.png`.

### 4.6 Other models

- **Blue spectrum (index +2).** The expected number drops about 3.3-fold, and no reading reaches p < 0.01. The
  pre-registered primary test (stage 2, corrected) gives p = 0.14 and the SCF (corrected) 0.18. W alone gives 0.025
  and SCF + W 0.016. The blind samples with n = 3 and completeness as frozen give 0.064, and all four samples
  (including the non-blind development set) with n = 1 and completeness as frozen give 0.019
  (`files/model_sensitivity_as_filed.csv`). No blue value was computed for the headline combination (blind,
  corrected, n = 1).
- **Slopes 1.0 and 2.0, red spectrum:** little change (stage 2 corrected: p = 0.023 and 0.020 for slopes 1.0 and
  2.0; W alone (as filed): 0.0029 and 0.0028).
- **The fainter "limit" reading** of the DWF rate predicts too few events to test (W alone, slope 1.0: 4.9 expected,
  p = 0.12; slope 1.5: 1.6 expected, p = 0.39).

### 4.7 The replication rule and the claim conditions

- **Claim of a glint-free flash population:** impossible; the strict replication count is 0, and the rule would
  have needed at least 22-28 survivors given the impostor budget.
- **Refutation of the stage-2 residue:** with the as-filed k = 3 the expected recurrence is 5.7 and none was seen,
  so the rule says "refute", but only on the two-sample reading of the injection control. With the corrected
  k = 1 it is 1.9 (< 3): inconclusive. The check calls the substantive verdict inconclusive.

## 5. Controls and checks

Each analysis was checked by a separate AI agent with its own code (catalogue parsing, pixel reader, PSF fits,
statistics), and the record follows the checks.

**What the checks changed:**
- v1 check: confirmed the stop of the frozen design, but showed that its physical conclusion ("the cosmic-ray floor
  is 4-5 orders of magnitude above DWF") rested on an extrapolation; at the DWF fluence the floor is removable. It
  also found one deviation: v1's pixel-vetting injection model was changed after a debug run on 45 stage-1
  observations, and v1's analysis code was not hash-frozen; the change made vetting more permissive and v1 sets no
  limit.
- v2 stage-2 check: (a) 2117658 and 2762110, two of the three "unexplained" flashes, are cosmic rays (point-spread
  fits with χ² 21.7 and 19.4 against about 1.2 for stars; a blind re-inspection, made after the checker had already
  seen the analysis agent's stamps of these objects; they sit at the pass pile-up just above the frozen S/N bin
  edges). The analysis agent's own first blind calls had been "cosmic ray" before it revised them to "ambiguous".
  n went from 3 to 1. (b) Completeness was too high: the fluence measured in the exposure must itself pass F0
  (factor 0.929), and the frozen thresholds reject real point sources above S/N about 100 (factor 0.959). Together
  ×0.889 on E_eff. p went from 0.051 to 0.021.
- SCF check: all 18 passes are non-stellar in an independent PSF fit; the salt factor must include the smear veto
  (16/20); the ×0.889 factor applies. Limit 0.0855 to 0.120, p 0.019 to 0.034.
- W check: n_W = 0 confirmed by an eye-free PSF fit (every pass above the 79th percentile of matched injections; the
  only stellar-shaped pass, W594743, brightens a faint persistent source, most likely a stellar flare), by a blind
  re-inspection without numbers, and by a track fit showing that W880102 is most likely an uncatalogued slow mover
  (about 2.0-2.3" per hour; chance alignment 4 × 10⁻⁴). The numberless blind re-inspection itself left W880102
  "ambiguous", so n_W = 0 rests on the track fit. Counted as a flash, it would make n = 2 in the blind combination
  (limit 0.0364, p = 0.0057, computed for this record). The corrected W limit is 0.0339.

**What the checks verified:** the freeze times against the agents' tool-call logs; the hashes of all frozen files
(6 of the 35 v3 files changed after the freeze: README text, resource-governance scripts and the logged flare-rate
replacement; for four of them, undoing the logged edits gives back the frozen hash exactly); the catalogue cuts
(8,748 of 8,754 and 6,948 of 6,950 candidates matched one-to-one in two independent 8-observation reproductions);
the pixel statistics; the exposure; and T1.

**Controls and their outcomes:**
- Clean-star acceptance of the frozen shape test: 0.962 (stage 2), 0.971 (SCF), 0.964 (W), all inside the frozen
  window [0.92, 0.985].
- Known asteroids appear as trails at their predicted positions (positive control passed in v2 and W).
- Blinded vetter false-acceptance rate on 300 near-miss candidates that fail the shape test: 3.0% (95% upper 5.2%).
  The target (95% upper limit ≤ 1%, i.e. 0 of 300) **failed**, and the vetter was not re-tuned. The rate was measured
  on panels titled with a random ID only. The SCF and W verdicts were made on panels that print the fluence and fit
  statistics (the vetter quoted χ² in 88 of 102 W reasons), so the rate does not strictly apply to them.
- SCF mover tracker: **failed** its null test (false-mover rate 0.50 against 0.05); its flags were not used.
- Injection control "A_clean within 2 binomial sigma of 0.839": ambiguous wording. One-sample, SCF (+2.44 σ) and W
  (-2.31 σ) fail; two-sample, both pass. The combined limits use the two-sample reading, which was made primary only
  after unblinding. Read consistently, the one-sample reading fails both the SCF and W, and the v3 rule then combines
  neither; the result would rest on the v2 blind test set alone (Section 4.2: limit 0.0796, p = 0.021). The W check
  favours the two-sample reading: a sample with the same true completeness fails the one-sample reading 54% of the
  time, and a Fisher test of W against the development sample gives p = 0.51.

**Blinding problems found by the checks:** panel titles printed the fluence and fit statistics; salts were drawn
until they passed the shape test, so salt recovery is optimistic. The checks' eye-free PSF fits support the same
counts, so the result does not rest on these leaks; the checkers' numberless blind tests left a few passes
"ambiguous" (Section 4.2 and the W check above).

## 6. Limitations

- **A limit, conditional on a flat or red spectrum.** A blue population at the DWF rate is not excluded.
- **The frozen primary test did not reach its exclusion level** (p = 0.051 under the frozen rules, 0.021 after the
  checks). The strong numbers come from the combination, a secondary statistic that counts the SCF and W only under
  the two-sample reading of an injection control (Section 5).
- **Only flashes without a visible persistent counterpart are counted.** The absence test requires less than 0.2 of
  the flash flux in at least two other long exposures, and the frozen vetting explains passes judged "static or
  variable source" (e.g. W594743, most likely a stellar flare). The limit therefore does not test DWF-like events
  that are flares on stars visible to Euclid.
- **One unresolved event** (2605362) remains in the count; it sits below the calibrated S/N range.
- **Above about 6-12 F0 the chain loses completeness**, because the frozen shape thresholds reject bright point
  sources; the corrections include this only as an average factor.
- **Not quantified:** a flash blended with a galaxy at catalogue level; persistence for the first exposure of each
  observation (checked by hand only for 2605362).
- **Catalogue cosmic-ray bit on real transients.** S0 keeps only candidates whose catalogue cosmic-ray bit is 0. The
  completeness assumes a real flash gets that bit as often as a persistent point source (21-26% at F0-2F0). The only
  real transients the project measured, its Euclid VIS stellar flares, have the bit set in 3 of 7 and many COSMIC
  flag-plane pixels. The SCF check judged this no excess, but on 7 events. This search uses the flag plane only to
  mask other exposures and to place injections.
- **Stellar flares are the main astrophysical impostor.** Their rate was measured in the project's separate
  record on Euclid VIS stellar flares: 95% upper 0.016 per deg² per hour as first filed, 0.026 (range
  0.023-0.039) after its check. It matters only for a claim, which none of the counts allows.
- **The smear flag decides three stage-2 passes** (Section 4.2); the check's PSF fits put all three at the 93rd-97th
  percentile of passing injections, but its blind eye called two of them ambiguous.
- 4,325 eligible observations were not searched; the project judged the full stage-3 run not reliably feasible
  before its data-transfer deadline.

## 7. What is new and what is not

- The project's checkers searched ADS full text, an arXiv mirror and GCN on 27-28 November 2026 and found no
  earlier census of flashes in Euclid single exposures.
- This drafting step searched a local copy of arXiv metadata (current to 3 December 2026) on 7 December 2026 and found
  one later ground-based limit not seen by the project: a two-station search (arXiv:2612.04041) sets 0.028 per deg²
  per hour for events brighter than V about 17.5 lasting at least 60 s, a much brighter threshold than F0 here. The
  review of this record added two earlier studies of the glint foreground from the same metadata: sub-second glints
  from geosynchronous satellites (arXiv:2011.03497) and the rate of satellite glints in ZTF and LSST
  (arXiv:2310.17322).
- Context: LSST pairs show a large population of faint sub-minute glints, mostly from orbiting debris
  (arXiv:2610.09394); a glint-free L2 limit well below the DWF rate fits that reading but does not prove it.
- Not new: the Euclid DR1 pipeline's own stack-based cosmic-ray pass, which marks single-exposure excesses in the
  flag planes but not in the catalogues (arXiv:2611.15890). We used it as a fact, not a finding.

## 8. Files

<!-- FILES_TABLE_START -->
| file | what it is | sha256 |
|---|---|---|
| `files/arm_summary.csv` | One row per sample (v1 pilot, v2 development set, v2 blind test set, SCF, W): sizes, cut flow, automated passes, unexplained counts as filed and after the checks, completeness, effective exposure, expected DWF flashes (E_eff x 0.4767), T1 p, 95% limits and their ratio to the DWF rate. | `e2fb3e66141e8f15083b8e479639b93f30c0b0c734f6791fbe384182bb4621a2` |
| `files/combined_limits.csv` | Combinations of samples as computed by the W check (primary model): stage-2 count k, completeness as frozen or corrected, blind-only flag, n, E_eff, expected DWF flashes, T1 p, 95% limit. | `24b869a7de092606fb2da06d03b8ac62f349a08263d0792b9b244f57aa3b5dc4` |
| `files/model_sensitivity_as_filed.csv` | All declared models (fluence slopes, spectral indices, 'limit' reading) for W, SCF + W, the blind three-sample combination SCF + W + v2 stage 2 (k = 3) and the four-sample combination with the development set (k = 1), and for v2 stage 2, with completeness as frozen. | `06ad0200ba4f897db9194e5b5155a953c61947d2fda67ea09b1a45dcbfc2793e` |
| `files/automated_passes.csv` | Every automated pixel pass of the blind samples (53 v2 stage 2, 18 SCF, 102 W): Euclid identifiers, frozen pixel statistics, difference-image class, smear flag, the analysis agent's verdict and explanation, the checks' independent PSF-fit chi-square and blind verdict, and whether it counts after the checks. No fluence, position or time. The SCF check made no blind eye test, so checker_blind_eye is empty for the 18 SCF rows. | `7000d028cd1e42c0e8522ad8e4e03895b4e98b6b06b187cb1ca8ec0e6932038e` |
| `files/observation_samples.csv` | Euclid observation identifiers of each sample, and the SCF pseudo-observation blocks (visit, block, long-exposure dither indices). | `453d36609b01fb35827e4a0e45c058da883a24eec50df533fe11e77eeb4a7f14` |
| `files/provenance_inputs.csv` | Every project file the build script read, plus the listings and vetting inputs named in Section 9, with sha256 and role (paths relative to the project folder). | `f45b92d8f87d18fd17f44fb8bcb69eab661658a95d318c34ae4c004d92417dbd` |
| `files/flash_rate_limits.png` | The figure: 95% limits per sample and combined, as filed and after the checks, against the DWF rate. | `65ea333c9ec092af3e343b2a7354367898f29b2920758d6e905b1a32f64441d9` |
| `files/code/build_record_files.py` | The script that wrote all files above from the project's result files (python3 with pandas and matplotlib). | `9aa4fd3679a703bf9e7da6e24ca586153e72b8cd0f78771d47733585c5e60a7d` |
| `LICENSE` | The SCI baseline licence. | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
<!-- FILES_TABLE_END -->

In the tables, "lane" means the analysis agent and "checker" the adversarial-check agent. The build script reads only
the project's result files, listed with their sha256 in `provenance_inputs.csv`
(paths relative to the project folder; the files themselves are not public). It writes no Euclid catalogue column,
sky position, time stamp or pixel. It contains no local path; the project folder is a command-line argument.

## 9. Data sources and provenance

- **Euclid DR1 (ESA).** Restricted: no Euclid row, column, image or close derivative is shipped. The tables keep
  Euclid identifiers (observation, exposure, quadrant) and values computed by the project's code, such as fit
  statistics, completeness and limits. To re-fetch: the single-exposure catalogues are under
  `dr1/catalogs/VIS_CAL_CATALOG/<observation>/` and the DET frames under `dr1/VIS_QUAD/<observation>/` in
  `s3://nasa-irsa-euclid-dr1`; the observation lists are in `files/observation_samples.csv`. The project did not keep
  the files or their sha256 (they were streamed); it kept the release listings, whose sha256 are in
  `provenance_inputs.csv`.
- **Single values quoted in prose:** the position of 2605362 and its offset from the nucleus of NGC 1291
  (Section 4.2), from the project's measurements.
- **JPL Horizons and Small-Body Identification API:** queried 27-29 November 2026 for Euclid's state vector and
  known asteroids near each automated pass; no JPL output is shipped.
- **L2 meteoroid impacts:** the 34 impacts of arXiv:2611.16548 Table 10, transcribed by the project; not shipped.
- **NOAA SWPC solar proton event list:** fetched 28 November 2026 at 19:55Z from
  ngdc.noaa.gov/stp/space-weather/interplanetary-data/solar-proton-events/ (page "SEP page code.html"); a copy and
  the derived proton periods are listed in `provenance_inputs.csv`; not shipped. It entered only a claim test that was
  moot.
- **Pre-registrations** (not shipped: two of them contain local paths, and editing them would break their
  registered hashes; sha256 from the project's files):
  v1 `4ff6004a3bd66e15fe1bb6636c22d2d093ae94a56fa5b385d20fda1924a521b2`,
  v2 `6e5b4a5f6496a2ae6f7ea63636fe160dbbb5c6c8ff2dfd76de16aedb90a6b3ad`,
  v3 `26c285cba1795fbdcf78cd30f99ddd5d5e36bbe441763e94d8fe9be8f6e03179`.

## 10. Use of AI

AI agents (Claude Code) designed the pre-registrations, ran the analyses, made the visual verdicts of the v1 and v2
samples, ran the adversarial checks and wrote this record. Each check was done by a separate AI agent with its own
code. The SCF and W verdicts and the false-acceptance calibration came from a separate Claude model instance called
once per image with a fixed instruction and no access to the key. No person looked at the
candidate images or reviewed the analysis or this record before publication (confirmed by the project). The publishing hub signs and
publishes this record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

- **Euclid (ESA).** This work uses Euclid Data Release 1 data of the European Space Agency mission Euclid, served by
  IRSA. ESA's acknowledgement (https://www.cosmos.esa.int/web/euclid/dr1-data-credits, read 2026-12-07): "This work
  has made use of the Euclid DR1 data from the Euclid mission of the European Space Agency (ESA), 2026,
  https://doi.org/10.57780/esa-d079c51." ESA's DR1 release page dates "DR1-Foundation" to 12 November 2026 and the full DR1 to 16 June 2027, so the Euclid data used here are from DR1-Foundation; they are cited with the DOI that ESA's DR1 credits page gives. The Euclid Consortium's acknowledgement document could not be read on
  2026-12-07. Licence: ESA's Euclid data-credit pages (https://www.cosmos.esa.int/web/euclid/dr1-data-credits and
  https://cosmos.esa.int/web/euclid/data-credits-acknowledgements, read 2026-12-07) put Euclid DR1 under CC BY-NC
  3.0 IGO: the data are "open and free for non-commercial use" provided credit is given. This includes the copy that
  IRSA serves, which this work read; IRSA states no licence of its own for it (IRSA pages read 2026-12-07). ESA
  archive terms: https://www.cosmos.esa.int/web/esdc/terms-and-conditions (the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544 gives the same CC BY-NC 3.0 IGO for
  data in the ESA Space Science Archives). The Euclid data stay under ESA's terms and are not covered by this
  record's licence. Release papers: arXiv:2611.15890 (VIS processing) and arXiv:2611.16548 (spacecraft performance
  at L2).
- **IRSA.** "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National
  Aeronautics and Space Administration and operated by the California Institute of Technology."
  (https://irsa.ipac.caltech.edu/ack.html, read 2026-12-07.) IRSA also asks for each dataset's DOI and primary
  reference; its Euclid page lists DOIs for Q1 products only, so the ESA DR1 DOI and the release papers above are
  given. Terms: https://irsa.ipac.caltech.edu/data_use_terms.html
- **JPL Horizons and Small-Body Identification API.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026
  November 27-29. Horizons System and Small-Body Identification API. https://ssd.jpl.nasa.gov" (JPL's requested form;
  JPL states no data licence: https://ssd.jpl.nasa.gov/about/).
- **NOAA Space Weather Prediction Center:** list "Solar Proton Events Affecting the Earth Environment, 1976 -
  Present". Source page: ngdc.noaa.gov/stp/space-weather/interplanetary-data/solar-proton-events/ (fetched 28
  November 2026, 19:55Z). The list carries no acknowledgement request. Terms: the SWPC footer "Disclaimer" links to
  https://www.weather.gov/disclaimer (read 2026-12-07): "The information on National Weather Service (NWS) Web pages
  are in the public domain, unless specifically noted otherwise," and it "may be used without charge for any lawful
  purpose so long as you do not:" "claim it is your own", "use it in a manner that implies an endorsement or
  affiliation with NOAA/NWS", or "modify its content and then present it as official government material." No credit
  line is required. Nothing from the list is shipped.
- **DWF.** Goode et al. 2025, MNRAS, doi:10.1093/mnras/staf1561 (arXiv:2509.07592, CC BY 4.0); single values quoted.
