# Gaia DR4 two-clock test of 267 known or candidate 2+2 quadruple stars: the full-list binding result of record is GO, with caveats

> **Status.** This record gives the binding result of the first complete run on the full target list of our pre-registered Gaia DR4 test (pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5). Our earlier records say that this run is the result of record, whatever it says, and that it supersedes every interim output. The binding decision is **GO (full list; deviation R-1; caveats below)**. It is not itself a detection. GO means that the method passed its pre-registered control and calibration tests; under the plan, a GO allows per-target claims. Two literal readings of the plan give UNDECIDED instead, and under either of them no claim would be allowed (Section 2).
>
> **It supersedes** the interim result of the run on the plan's minimal download list (99 of 267 targets), published in the status note sci:sha256:8338056e033326783b39e5087a1039a0154f1f37807c24887ecbd22799ee2217, its Addendum 1 sci:sha256:b87a9c0b39a6567262bf1f94097c144799e9940a398fd583edb43a8c5db8f407 and the first-version record v0.8 sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2. Those records stay as published; read their interim outputs as superseded by this one.
>
> **Short form.** The decision is the same as the interim one (GO), and so are T1, H1a, H1a′, H1b and H3, which rest on data that were already in the minimal list. The categories change, because 262 of 267 targets now have data, against 99 before: CLAIM 11, TENTATIVE 9, NO-CLAIM 242, NO-DATA 5 (interim: 10, 7, 82, 168). A CLAIM is a pre-registered category of this test, not a confirmed discovery; per-target checks are under way and are not part of this record. Section 6 lists the departures from our announced process.

Written 2026-12-07 by the coordinating AI agent of the project's publishing session, from the run's own output files, which it read as the project's delegated reader at about 06:09 to 06:12 UTC on 7 December 2026. Before signing, the analysis session fact-checked this text against the same files, and two independent AI reviewer agents checked its facts and its claims. No person reviewed it.

## 0. The test in brief, and the terms used

A 2+2 quadruple star is two eclipsing binaries in orbit around each other. Seen from Earth, it is usually one unresolved point of light. When pair A is in eclipse, the light centre of the whole system moves away from pair A; when pair B is in eclipse, it moves away from pair B. Gaia DR4 gives a position for each single passage of the star across Gaia's focal plane (epoch astrometry). The test asks whether the positions taken during the eclipses of pair A and during those of pair B, each timed by that pair's own clock (its eclipse ephemeris), are displaced from each other. The displacement Delta = D_A - D_B, in milliarcseconds (mas), points along the line between the two pairs on the sky. A detection says that the two pairs are separate light sources along that line. The method and all thresholds were frozen before DR4 (pre-registration de487d9a).

Terms (plan Sec. 22.2.2 gives the full definitions):

- **R_DSpcvrTC**: the binding go/no-go rule of plan v1.5. It combines the tests below.
- **T1**: the null test. The same fit, run on control stars that should show no displacement, must not find one too often or in a preferred direction. **T5**: a check of each control's DR4 photometry against its eclipse clock; controls that fail it are dropped.
- **K**: targets whose two pairs were resolved by speckle imaging (the pre-registered H4 pairs). The measured Delta must agree with the speckle direction, and its size must lie within [0.6, 1.6] × c_ref of the prediction. Pairs below S/N 5 are not evaluated.
- **T7**: four calibration binaries with a known companion (TOK 383, FIN 381, CHR 80, HDS 1221), fitted with one clock. **TC7**: the same four, run through the frozen two-clock code. **PTC**: the pooled direction test over K and TC7. **S** and **S_x**: sign checks on stars whose brighter component is known (GOE 1, CHR 80 and three H4 targets).
- **c_ref**: the common amplitude scale measured on the calibration binaries (DR4 shift against prediction).
- **AGIS**: Gaia's astrometric solution, which can reject single passages. The AGIS guard (plan Sec. 23.1) and check R1 (Sec. 23.3) test whether such rejections could fake or hide a signal.
- **DataLink**: ESA's service that serves the per-source epoch files.
- **Tiers** A, B, C, N and X: the pre-registered target ranks by expected detectability (P_detect). Tier A is the five best targets; **robust tier A** is a subset that met further frozen criteria.
- **Categories**: CLAIM (detected, every claim condition met), TENTATIVE (detected, with a cap or caveat), NO-CLAIM (no claim) and NO-DATA (no usable input).

## 1. The binding decision

From the binding file `prereg_eval/BINDING.txt` (sha256 `9da34852bf586f0720c65c40b736fc521692525c554ccf80a380679164ae2957`, written 2026-12-07T06:08:11Z by the frozen evaluator, stage 08_prereg), lines 2-3, verbatim:

```
  DECISION (binding, prereg v1.5 Sec. 6.6 / 22.2, rule R_DSpcvrTC): GO
  INPUT CHECKS (v1.4.2): 4 problem(s): READ THEM BEFORE ACTING ON THE DECISION
```

The components of rule R_DSpcvrTC, from the same file (v1.5 block) and from `prereg_eval/gonogo_v15/go_nogo_v15.json`:

- T1, the null test on the control stars: PASS. 83 controls, 7 dropped by T5, 76 converged, 2 outliers. Scan-frame Rayleigh p of the outlier directions: 0.878. Sky Rayleigh p of the outlier directions: not computed (the frozen code computes it only for 3 or more outliers; see Section 2).
- Pooled K and T7: CONFIRMED, 6 of 6. S: VERIFIED (SAME 2, OPPOSITE 0). c_ref 0.725 (n 7).
- K: INCONCLUSIVE (2 of 2). T7: PASS. No decisive FAIL.
- The two-clock path (addendum TC): PTC CONFIRMED (5 of 5); S_x VERIFIED (two-clock path SAME 1); TC7 AGREE 3, DISAGREE 0, INCONCLUSIVE 1.
- The older, non-binding rules give CONDITIONAL, as they did for the interim run: the stage 04 orchestrator, the v1.0 rules (decide_v3 agrees) and the v1.4.2 rule. They are reported, not binding.
- Freeze check of the frozen tree: 0 deviations before and 0 after; deviation-log rows 3 (R-1 to R-3). 25 of 25 variant fits ran OK.

**What this GO does not certify.** Under the plan, a GO certifies that the pipeline does not manufacture detections (T1), and that the direction, the sign and one common amplitude scale of the displacements agree with external truth on the controls (plan Sec. 22.2.1). In this run, those checks rest on few members:

- K rests on 2 evaluated pairs: K24-TGV-152 (AGREE, ratio 0.92) and K22-TGV-80 (AGREE, ratio 0.56). The ratio 0.56 lies inside the window scaled by c_ref ([0.6, 1.6] × 0.725), but below 0.6. Three other K members were not evaluated.
- S rests on two calibration stars, GOE 1 and CHR 80. The three H4-sign members (K22-TGV-14, K22-TGV-22, K22-TGV-38) were not evaluated. The sign check through the two-clock code path rests on CHR 80 alone.
- No orbit control gave PASS or FAIL (input-check problem (b), Section 3).
- The plan's own caveats, to be stated with the decision (Sec. 22.2.7): the two-clock-path controls do not exercise every part of the claim path. Among the parts they skip are the batch command line and id map, the ephemeris module, the orbit and drift modes, and the step Delta = D_A - D_B with its LSF correction. The plan's simulations show that an error confined to those parts can pass the controls; for example, a reversed sign of Delta alone can pass the sign checks (Sec. 22.2.5).

## 2. Which run gives the result

The plan (Sec. 10) runs the frozen plan as written beside the declared deviation R-1 (the byte-preserving split of the downloaded epoch-astrometry files) and keeps the frozen-plan result primary unless the frozen chain produces no output. The test of "no output" used here is our published operationalisation, not frozen plan text: the frozen-plan run's result is primary if and only if its `BINDING.txt` holds a decision line (pre-registration record de487d9a, README:60; v0.8 record, S1.2).

The frozen-plan run on the full list (`release_frozenplan_fl`) holds no decision line. Its summary `FROZEN_PLAN_RESULT.txt` (sha256 `3da5435e38bdb8fa9020336740522eac1d9ad92430ba8d171fa9afb4c99f1196`), in full, verbatim:

```
FROZEN-PLAN RUN release/runs/release_frozenplan_fl (prereg v1.6 Sec. 6.1 + RUNBOOK V1 as written, on the fetcher's per-source copies; no split)
  02_ingest: done attempt 1 wall 3.3 s {'n_astrometry_files': 402, 'n_astrometry_ok': 0, 'astrometry_status_counts': {'check:timesys': 398, 'check:timesys,low_usable_fraction': 4}, 'stop_reasons': []}
  03_retime: done attempt 1 wall 36.1 s 
  04_controls: incomplete attempt 1 wall 40.9 s 
  05_targets: done attempt 1 wall 16.2 s {'n_runnable': 267, 'n_fitted': 0}
  06_tgv62: failed attempt 1 wall 1.3 s 
  07_report: done attempt 1 wall 3.2 s 
  08_prereg: incomplete attempt 2 wall 0.3 s 
  BINDING: no BINDING decision line (no decision from the frozen plan)
Under v1.6 Sec. 10: if there is NO decision line, the frozen chain produced no output and the split run is reported as the result (with the deviation row); if there IS one, it is the primary result and the split run is reported beside it (HUMAN, P-H2a).
```

The frozen ingest accepted 0 of 402 epoch-astrometry files (the time-system check), as in the interim frozen-plan runs. No target was fitted, and all 4 TGV-62 runs failed with "no epoch astrometry". By the published test, **the full-list R-1 run is the reported result, marked "deviation"**.

**Two literal plan readings give UNDECIDED (no claims), never NO-GO.** They are reported beside the GO, as in the interim records, and no reading is chosen here:

- Plan Sec. 22.2.3 calls a missing binding input file UNDECIDED. Read literally, the frozen-plan run's decision would be UNDECIDED, and it would be primary (v0.8 record, S1.3).
- T1 criterion (d): with 2 outliers, the frozen code does not compute the sky Rayleigh test of the outlier directions (it does so only for 3 or more), records no value (`outlier_rayleigh_p_sky` null in `go_nogo_prereg.json`) and writes no reason (`insufficient_reasons` empty). Pre-DR4 plan texts say a non-finite value makes T1 INSUFFICIENT, never PASS; read literally, the decision would then be UNDECIDED. This is caveat (j) of Addendum 1 to the status note; the full-list T1 numbers are the same as the interim ones.

A third reading is the non-binding CONDITIONAL of the older rules (Section 1). Under it, the stage 07 diagnostic puts all 11 binding CLAIMs in TENTATIVE, and H1a would be at most "tentatively supported".

## 3. The four input-check problems (caveats that go with every quote of the decision)

`BINDING.txt` names four problems and asks that they be read before acting on the decision:

- **(a) ERROR, AGIS guard:** 7 targets have a singular-design headline fit that the no-flag refit did not resolve; they are NOT EVALUABLE under plan Sec. 23.1. Their Gaia DR3 ids: 3356826458648806784, 1826512362539645696, 2925879645017239552, 3015122880664449024, 5259511504953856640, 5405090039933541248, 5929449162474134400. In the table they are NO-CLAIM, with no fit.
- **(b) WARNING, orbit-control veto:** it was evaluated for 2 of the 4 decisive orbit controls. NSSORB-TIC282005870 and LIT-V482Per are INCONCLUSIVE; NSSORB-TIC204698586 and NSSORB-TIC167800999 were dropped by T5.
- **(c) WARNING, AGIS report:** 14 targets have no Sec. 23.3 AGIS report, because no headline residuals file was written for them. None of the 14 is a detection. They are the 7 AGIS-guard targets of (a) and 7 targets whose clock-B fit failed (K25-TGV-232, K24-TGV-118, K22-TGV-94, K25-TGV-201, K22-TGV-30, K22-TGV-25, Z24-J1716+2736). All 20 detections have the AGIS report. The plan marks this report decision-neutral.
- **(d) ERROR, float-id scan:** the scan found 50 float-formatted 16-19 digit values in 40 CSV columns of the run. An example is `static_delta_ra_err` 2.36e+16 in the H4 batch input, an error value and not a source id. Check 5 of the final checks therefore formally failed: the d10 checks and the X-REP job ended with exit code 1. The pinned extraction of the scan found 0 such values in any id column, both in the run and in the other folders. So check 5 was judged passed in substance, as at the interim: no identifier was corrupted.

Caveats (a)-(l) of the status note and its Addendum 1, and the known-issue lines of the v0.8 record, still apply where they concern the method, the frozen code or the controls. Where they quote interim numbers, the numbers here replace them.

## 4. Categories of the 267 targets

From `BINDING.txt`: `categories: {'NO-CLAIM': 242, 'CLAIM': 11, 'TENTATIVE': 9, 'NO-DATA': 5}  (11 differ from stage 07: binding wins)`. The 11 differences are all CLAIM in the binding evaluation and TENTATIVE in the stage 07 diagnostic; the binding category wins.

The 242 NO-CLAIM targets are 228 with a fit and 14 without one: the 7 NOT EVALUABLE targets of problem (a) and the 7 clock-B failures of problem (c). The 5 NO-DATA targets (K24-TGV-148, K24-TGV-184, K25-TGV-215, K24-TGV-198, K25-TGV-212) all have the reason "batch error: no ephemeris": the eclipsing component named is not in the ephemeris list.

The 20 CLAIM and TENTATIVE targets come from the detection table of `report/release_report.md` (sha256 `33c3f6e0fb25e0631118c96693cc65a657e8d50ab49f6ebd95158cde2ed4985e`), columns rank to R1. Delta is the headline photocentre shift in mas; R1 is the AGIS check:

| rank | target | tier | category | S/N | Delta (ra, dec) mas | R1 |
|---|---|---|---|---|---|---|
| 1 | K26-GSC02693-00926 | A | CLAIM | 13.7 | (13.86, -1.87) | passed |
| 3 | Z25-CzeV1254 | A | TENTATIVE | 10.9 | (-3.55, -8.35) | passed |
| 4 | K22-TGV-62 | A | CLAIM | 5.8 | (-3.64, -11.11) | passed |
| 5 | K22-TGV-35 | A | TENTATIVE | 21.9 | (21.83, -10.87) | passed |
| 6 | K24-TGV-115 | B | CLAIM | 9.5 | (3.48, -1.81) | passed |
| 7 | K24-TGV-119 | B | CLAIM | 6.3 | (-5.98, 3.73) | passed |
| 8 | K22-TGV-80 | B | TENTATIVE | 8.8 | (1.23, 19.78) | failed |
| 10 | K24-TGV-152 | B | CLAIM | 13.2 | (-18.73, 53.02) | passed |
| 13 | K25-TGV-231 | B | TENTATIVE | 6.5 | (23.70, 18.81) | passed |
| 14 | K25-TGV-244 | B | TENTATIVE | 5.0 | (6.49, 81.09) | passed |
| 16 | Z23-V2894Cyg | B | TENTATIVE | 10.0 | (11.44, 4.22) | passed |
| 17 | K24-TGV-166 | B | CLAIM | 17.9 | (25.31, 12.86) | passed |
| 20 | K25-TGV-210 | B | CLAIM | 10.0 | (0.19, -73.97) | passed |
| 23 | K26-J2333+6150 | B | CLAIM | 5.1 | (-11.01, 5.58) | passed |
| 24 | K24-TGV-133 | B | CLAIM | 5.8 | (60.00, 28.76) | passed |
| 25 | K22-TGV-53 | C | CLAIM | 12.6 | (-2.38, 11.92) | passed |
| 39 | K24-TGV-98 | C | CLAIM | 5.1 | (-5.21, 2.22) | passed |
| 43 | K25-TGV-239 | C | TENTATIVE | 8.2 | (-1.15, -79.48) | passed |
| 89 | K22-TGV-74 | C | TENTATIVE | 18.7 | (-9.26, -15.96) | failed |
| 128 | K22-TGV-51 | C | TENTATIVE | 47.8 | (10.63, 11.56) | passed |

Notes that go with this table:

- **A CLAIM is a pre-registered category, not a confirmed discovery.** Under either literal reading of Section 2 the decision would be UNDECIDED, and no claim would be allowed; under the non-binding CONDITIONAL, all 11 CLAIMs would be TENTATIVE. Per-target checks by the analysis team are under way and are not part of this record.
- **AGIS flag.** 7 of the 11 CLAIMs carry the diagnostic flag `agis_rejection_correlated_with_eclipses`: K22-TGV-62, K24-TGV-115, K24-TGV-119, K24-TGV-152, K24-TGV-166, K26-J2333+6150 and K22-TGV-53. Check R1 passed for each.
- **Variant fits.** The run's 25 variant fits are the R1 AGIS refit of all 20 rows, the S1 reml_full fit of 3 (K22-TGV-35, K25-TGV-231, K26-J2333+6150) and the H2 fixed fit of 2 (Z25-CzeV1254, K22-TGV-62). By each variant fit's own detection flag, 4 of the 20 rows are not detected in at least one of them: K24-TGV-119 (CLAIM; R1 refit S/N 3.13, which still passes the registered R1 rule), K26-J2333+6150 (CLAIM; S1 reml_full S/N 3.74), K22-TGV-80 and K22-TGV-74 (TENTATIVE; R1 refit S/N 0.77 and 0.15, which fail R1). The crosser R2 refit is marked "not applicable" for all 20 rows. A variant is never the headline (plan P:1056); the categories stand by the plan's rules.
- **Directions near north-south.** Four detections lie within 5 deg of north-south: K25-TGV-210, K25-TGV-239 and K25-TGV-244, at 74 to 81 mas, and K22-TGV-80, at 20 mas. One check is under way: whether these directions come from Gaia's scanning pattern rather than from the sky.
- **Adverse results of note.** The tier-A target K22-TGV-14 (P_detect 1.00) is not detected (S/N 2.31; NO-CLAIM). None of the 70 tier-X targets is detected, including the 10 with P_detect from 0.30 to 0.85; the highest of these is K26-J0004+6326 (P_detect 0.85, S/N 2.33).

The file `files/categories_267_fulllist.csv` gives 14 columns of the binding vetting table for all 267 targets, copied verbatim (source `prereg_eval/vetting_prereg.csv`, sha256 `b94c0d75a2fd19b409c6a870d13b3fe7dbc38001ab67dffaed23e9119ab57af7`). An empty cell means that the source cell is empty. Its columns:

| column | meaning |
|---|---|
| `prereg_rank` | the pre-registered rank of the target |
| `sys_id` | the project's target name |
| `dr3_source_id` | the Gaia DR3 source identifier |
| `tier` | the pre-registered tier (A, B, C, N, X) |
| `robust_tier_A` | True for the robust tier-A subset |
| `detected` | the binding detection flag (empty: no input) |
| `snr` | the binding S/N of Delta (empty: no fit) |
| `delta_ra`, `delta_dec` | the headline Delta in mas (empty: no fit) |
| `rho_ul95` | the 95 % upper limit on the size of Delta, in mas, where the evaluator gives one |
| `R1_agis` | the outcome of check R1, as the evaluator writes it |
| `agis_guard` | the AGIS-guard outcome, for the 7 targets it applied to |
| `category` | the binding category |
| `H1b_verdict` | a per-row diagnostic of the frozen evaluator, filled for 31 rows (19 confirmed, 11 undetermined, 1 contradicted: K24-TGV-165, NO-CLAIM). Hypothesis H1b is registered only for the detected tier-A targets (Section 5), and TGV-62's registered H1b test is F4 and C_b of H3. The other rows are not H1b results. |

## 5. H1, H2 and H3

- **H1a:** `supported (k_det 4, k_claim 2)`. The rule needs a GO and at least 2 of the 5 tier-A targets in CLAIM. The result rests on exactly that minimum: K26-GSC02693-00926, which is not robust tier A, and K22-TGV-62, which is not a blind target (v0.8 record, S5.7).
- **H1a′** (robust tier A: Z25-CzeV1254, K22-TGV-62, K22-TGV-35): `tentatively supported (k_det 3, k_claim 1)`, as in the interim run.
- **H1b:** none contradicted. The four H1b targets (K26-GSC02693-00926, Z25-CzeV1254, K22-TGV-62, K22-TGV-35) are all "confirmed", with the same values as in the interim run.
- Under the literal T1 (d) reading, H1a and H1a′ would be "not evaluable".
- **H2:** 14 targets are listed. Two are evaluated and consistent: CzeV1254, and TGV-62 (model-conditional). The other 12 are not evaluated, because the target was not detected.
- **H3 (TGV-62, TIC 321471064):** `not falsified; C_b True`. No falsifier fired and none is undecided (F1-F5, F6a and F7 false; F6b "quadratic_disfavoured"). The primary confirmation C_b (orbit O0) is true; the secondary one (S0) is false. The consistency checks E are not falsifiers; one of them, E2 (|D_A| under S0, 8.18 mas), falls just outside its 95 % interval (8.265 to 11.987 mas). `h3_prereg.json` (sha256 `8c55a9e24a9484e893ccee7c23893f8c0f31e403af89cbb797e4d7c5c7ec0262`) is byte-identical to the interim one. H3 stays model-conditional, and TGV-62 is not a blind target (v0.8 record, S5.7).
- **The H3 red flag of plan Sec. 23.4:** `not raised`. This comes from the direct read by `check_h3_redflag.py` (sha256 prefix `ebb654f6`, run without `--paper`, exit 0), run on the run folder by the delegated reader before it read `BINDING.txt`. Its lines: decision GO, H3 not falsified, TGV-62 headline Delta PA 198.1 deg, 4.4 deg from the predicted 193.7 deg. The flag needs a GO, H3 falsified and an offset of more than 150 deg, so its trigger is not met. The script was run with the system Python 3.12.3, not the project's pinned interpreter; it uses only the standard library and writes nothing. In the interim run, no file recorded this direct read (v0.8 record, S5.1); here it was made.

## 6. How the full list was downloaded, and the departures from our announced process

None of these changes a frozen file or a binding output: the freeze check is 0 deviations before and after. The coordinating AI agent made every process ruling before the last round, under a standing delegation from the project lead. The lead decided the departures of the last round.

- **Round 1.** The full-list re-download of the epoch products began at 01:51 UTC on 4 December 2026. On 5 December it was stopped under the near-stall stop rule, after three hours with no delivery (159 of 372 photometry calls had failed).
- **Round 2.** On 6 December, after a gate test passed (08:20 to 08:38 UTC; 81 of 81 first calls delivered), the second attempt was launched at 10:34 UTC and delivered every remaining product. Then its fetcher process died in a general protection fault inside the Python interpreter (kernel log, 12:30:44 UTC), as the check step began. That left no check lines and an input-check error. That the fault was the fetcher's is an inference: the kernel line names the interpreter, not the job, and the job itself ended with exit code 0. The analysis session re-ran the check step alone, read-only, three times on the same download folder. Each run was clean: 402 of 402 delivered for both products, 0 missing, 0 unreadable. So the crash was read as an intermittent fault of the interpreter, not an error in the check code. Faults of the same class had stopped the fetcher twice on 2 December, and the re-runs after them ran clean.
- **The gate test.** Our process required a short DataLink "gate test" to pass in an announced window before any re-run. Before round 3, in window 1 on 6 December from 15:20 to 16:04 UTC, a second gate test ran and failed: of 81 first calls, 58 delivered and 23 failed. After that, ESA's DataLink service returned HTTP 503 at each of the 10 probes taken between 18:17 UTC on 6 December and 05:17 UTC on 7 December, so no further test could start. On 7 December, from 01:54 to 02:02 UTC, the coordinating AI agent declared a narrow departure. It would have allowed a launch with no gate test, but only if a code read showed that the re-run made no DataLink request. The code read found that the fetcher always sends short DataLink probes at start, so the departure was void by its own test.
- **The lead's decision (7 December, before the launch at 05:34:55 UTC and before the result existed).** The AI analysis session offered to launch the last round at once and to cut the process down; the project lead accepted. The gate test was lifted, and the process kept three safeguards only: the frozen plan (manifest at 0 deviations), the sealed result until its read, and no leaks. Also lifted: the hold point before the reset step, the addendum 4a gate and the read paperwork. The run-wrapper hold was replaced by a state check after the job (all seven stages 02-08 freshly written after the reset). The playbook steps before stage 02 ran as written: the manifest check (0 deviations), the link-list detection and its gate (OK), the R-1 split of the full-list epoch astrometry, and the epoch-photometry rule check (exit code 0, no photometry split).
- **Round 3.** The third attempt ran from 05:34:55 to 05:36:04 UTC on 7 December, with nothing left to fetch. Its four start-up DataLink probes got HTTP 503 and its data-server login failed; the fetcher carries on after both, as written, and used neither. Its input checks passed, 8 of 8. The X-REP job, which runs stages 02-08 and their final checks, then ran from 05:52:30 to 06:08:38 UTC on the frozen tree. `BINDING.txt` was written at 06:08:11 UTC. The coordinating AI agent then read the sealed result.

## 7. Files and hashes

In this record:

| file | what it is |
|---|---|
| `README.md` | this record |
| `files/categories_267_fulllist.csv` | 14 columns of the binding vetting table, 267 rows, verbatim |
| `LICENSE` | the SCI baseline licence |

Run outputs cited (not shipped; sha256 of the file as read on 2026-12-07):

| file in the run folder | sha256 |
|---|---|
| `prereg_eval/BINDING.txt` | `9da34852bf586f0720c65c40b736fc521692525c554ccf80a380679164ae2957` |
| `prereg_eval/binding_summary.json` | `ff8048e287a6cf331a51c051cbb4930bc0ef086cc1131d8772b5410dea1e5dc5` |
| `prereg_eval/go_nogo_prereg.json` | `a95d37e69334515b95663b11997b91afbfd0147935cb6dd7f5b1e93916d615c9` |
| `prereg_eval/gonogo_v15/go_nogo_v15.json` | `5c72c094c6e8dcbad8c85cae009cf5da90ef1fe5886dcb8a7ed06afca4701dde` |
| `prereg_eval/h1_prereg.json` | `196c9f2b1051b24a24425ad544ab2a0e2ffbdd2395715718eecd306891a154a1` |
| `prereg_eval/h2_prereg.csv` | `91933860536a514b04ff4b39e18768708c73f7c1acea2b1d8f5ea75fd319e7bd` |
| `prereg_eval/h3_prereg.json` | `8c55a9e24a9484e893ccee7c23893f8c0f31e403af89cbb797e4d7c5c7ec0262` |
| `prereg_eval/vetting_prereg.csv` | `b94c0d75a2fd19b409c6a870d13b3fe7dbc38001ab67dffaed23e9119ab57af7` |
| `report/release_report.md` | `33c3f6e0fb25e0631118c96693cc65a657e8d50ab49f6ebd95158cde2ed4985e` |
| frozen-plan run `FROZEN_PLAN_RESULT.txt` | `3da5435e38bdb8fa9020336740522eac1d9ad92430ba8d171fa9afb4c99f1196` |

No Gaia archive column is shipped (Gaia data are under CC BY-NC 3.0 IGO). The table holds identifiers and values computed by this project's frozen code. This record makes no new claim of novelty; related work is in the pre-registration record and the v0.8 record.

## 8. Use of AI

AI agents (Claude Code) ran the analysis, operated the download, coordinated the process, made the process rulings under the lead's standing delegation, read the sealed result and wrote this record. Two AI reviewer agents and the analysis session checked it; no person reviewed it before publication. The project lead made the decision of Section 6 to lift the gate test and simplify the process, on an offer by the AI analysis session. No person is named in this record.

## Acknowledgements

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.
