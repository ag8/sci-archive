# POST HOC, NOT OF RECORD: Why the measured Gaia DR4 two-clock response sits below 1 stays unexplained; in-eclipse processing not supported, depth scale and brightness undecided

> **What this is.** POST HOC, NOT OF RECORD. A desk study for the gaia project's registered Gaia DR4 two-clock test (pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5). It used held files and held code only: no network, non-target calibrators only, and no fit or number about any registered target. **The question.** Every held measurement of the two-clock amplitude response c sits below 1: the published c_ref 0.725 and c_H9 0.80, and, on non-target calibrators, 0.600 for the two-clock-path set and 0.920 for E1 (power study sci:sha256:f76813ff5079e4c27e9247cc8bada875f41c76370a3727910ff224f98f2498a0). Yet the adopted physical response is 1.0 below 100 mas. Why? The plan was reviewed, fixed and hashed before any response statistic was computed. A fresh checker with its own code hashed its own answer before it opened the study's outputs.
>
> - **Answer: UNEXPLAINED [measured; check: 80 of 80 items match].** None of the three tested causes brings the deficit to 1.
>   - C1, the DR3 eclipse-model depth scale: **CANNOT TELL**. The depth scale is too poorly fixed to say whether it explains the deficit.
>   - C2, suppression of in-eclipse transits by processing: **NOT SUPPORTED (does not act)**. A refit without the deep in-eclipse transits gives about the same response (0.719 against 0.723).
>   - C3, brightness: **CANNOT TELL**. The faint part reaches 1, but the faint and bright parts are not resolved from each other.
> - **The shared deficit.** On the two-clock path (non-target calibrators, compared with 1), the uncorrected response is U = 0.723 (95 %: 0.626 to 0.799).
> - **Referencing [code; inferred].** A code reading of what each route divides by gives 0.725 / 0.91 = 0.797 beside c_H9 0.80, so the gap between c_ref and c_H9 looks like referencing. Both published samples include registered targets, so this is not a target-free comparison. It is not a test.
> - **Key limitation.** The two-clock path is compared with 1. A held pool of c = 1 mock fits on that path exists but was not applied, so a shortfall of the two-clock-path pipeline at c = 1 is not separated from the depth-scale and in-eclipse causes.
> - **What it cannot say.** Whether such a pipeline shortfall is the cause; whether the depth scale, measured on a set that shares fewer than 5 calibrators with the two-clock-path set, applies to that set; how magnitude acts at 100 to 170 mas, where each magnitude part has fewer than 5 calibrators and a response of 1 is not established; the window-class split (not estimated); anything about any registered target.
>
> **No registered word, category, verdict, CLAIM or the registered binding decision changes.** Paper v2's sentence on the scale is not changed by this record; a paper addendum comes separately. AI agents did all of the work; no person reviewed it.

## 1. Why this was asked

The power study (f76813ff) measured, on non-target calibrators only, a two-clock-path response of 0.600 (95 %: 0.485 to 0.760) and an E1 response of 0.920 (95 %: 0.680 to 1.240) [measured there]. The published values are c_ref = 0.725 (68 %: 0.654 to 0.804), c_H9 = 0.80 (68 %: 0.71 to 1.23; 95 %: 0.17 to 1.35) and k_pipe = 0.96 (sd 0.067); both published samples include registered targets. The adopted physical response is 1.0 (range 0.7 to 1.3), stated below 100 mas [code]. So the physical response model predicts little suppression below 100 mas, while the measured values sit below 1.

Paper v2 (sci:sha256:6137b2704b3d61c22e53582862ac5e6d57fd0a517c914b3d67c3f463c9f6dc2d) reports two-clock separations raw. Its sentence "Exploratory checks put the amplitude scale at about 0.75 to 0.80, so the separations are probably 1.25 to 1.35 times the raw values" (paper v2, files/paper/main.tex) draws on these measurements. Part B of the paired rerun record (sci:sha256:6a954f6df21622088b1eb0b7f509090318ca9acc13f45a3a4ce719028d4707c8) found calibration in the registered sense feasible only with new data, and after the power study the hub treats the calibration line as closed. This study asks a different question: not how precise the scale is, but why it sits below 1. It is not a calibration and has no precision bar.

## 2. Design

**Desk only [code].** Held tables and held code; no network. The frozen fit and photometry code was called unchanged from its frozen place. The registered estimator was used through a byte copy, checked against its registered sha256 at load (the checker's own copy has the same sha256). Every input is hashed into an input list, which the code hash list binds; the PLAN names the code hash list's sha256 (5581a305f32ec79277622f24a1159a6cf0d716345fa735a406a8c86f263936f8). The frozen code and data tree of de487d9a is published in the code release (index sci:sha256:2245243339831900787c141e25fb7cacdcf2ae2182f65a35ab1773f08d937c47); this record did not check the estimator copy against the release files. The hub approved the study as desk only and waived the acknowledgement step: the PLAN was to be hashed before any response statistic instead.

**Non-target sets only [code].** Every study set is built from non-target rows. Before the first response statistic, the run asserts that no study set holds a registered target and stops if one does. The check passed.

**Estimator [code].** Every response number is the profile maximum of the per-calibrator registered log-likelihood curves, summed over the set (grid 0 to 3, step 0.001). The 95 % interval is the 2.5 to 97.5 percentile range over 2000 bootstrap resamples of the set's calibrators (seed 7301; the depth-scale set, seed 7302). Ratios of two responses of the same calibrators use the same resamples. Limitation (review A2): over small sets a percentile bootstrap is coarse and tends to be narrow.

**Frames.** The two-clock path (C1, C2) uses the registered two-clock referencing and is compared with 1 directly (Section 9, Q2). The calibration path (C3) uses the frame of c_H9 and the power study, divided by k_pipe = 0.96, with each 95 % bound widened in quadrature in ln c by 1.96 x 0.067 / 0.96.

**Causes (fixed in the PLAN).**
- **C1, depth scale.** The DR3 eclipse model's kappa may be deeper or shallower than the DR4 G-band dips by a factor a; every fit uses model kappa, so the fitted response is c_true x a. a is the regression amplitude of the measured per-transit DR4 photometric kappa on the DR3-model kappa, using the held two-clock package's photometry check unchanged. It is measured over S_PH, the non-target calibrators with held DR4 epoch photometry, a DR3 eclipse model and a testable check. U is the response of S_TC, the non-target two-clock-path set; K = U / a_med; F = 1 / a_med. This is a transfer: the depth scale is assumed to be a property of the models against DR4 photometry, not of a calibrator's astrometry.
- **C2, in-eclipse processing.** Deep in-eclipse transits may be suppressed by processing. Each S_TC calibrator is refitted with the frozen two-clock fit, on all transits (which must reproduce the stored rows, or the run stops), on out-of-eclipse plus shallow transits, and on out-of-eclipse plus deep transits. Classes by DR3-model kappa: out at most 0.02; shallow above 0.02 and below half the model maximum; deep at least half the maximum. U is the response from the stored rows; K is the shallow-part response; F = K / U. The deep part and R2 = deep / shallow are reported only.
- **C3, magnitude.** The power study's slope set (usable, non-target, below 170 mas; calibration path), restricted to calibrators with a finite frozen G, is split at G = 8.5. U is the bright part, K the faint part, F = faint / bright. The window-class split (G < 13 against G >= 13) is not estimated, because one side has fewer than 5 calibrators. The separation slope is quoted from the power study, not re-tested.

**Word rule (same for C1, C2, C3) [code].**
- **CANNOT TELL** if any of: a set or part has fewer than 5 calibrators or is not printable; a required input that does not stop the run is missing; U or K sits on a grid edge in more than 25 % of resamples (or its point value does); U, K or F is undefined in more than 5 % of resamples; K's 95 % interval is wider than 1.0; F's 95 % interval has upper over lower above 3, or a lower end at or below 0; or there is no deficit (U's 95 % interval reaches 1).
- Otherwise, "acts" means F's 95 % interval lies above 1 and U's point value lies below K's 95 % interval; "reaches 1" means K's 95 % interval includes 1.
- **SUPPORTED** if it acts and reaches 1. **NOT SUPPORTED** if K's interval excludes 1 (descriptors: acts partly, overshoots, does not act). **CANNOT TELL** if it does not act but K's interval reaches 1.
- **Overall word.** EXPLAINED if at least one cause is SUPPORTED; PARTLY EXPLAINED if none is, but one is NOT SUPPORTED with "acts partly"; otherwise UNEXPLAINED, which is a result.
- Three word-bearing tests (C1, C2, C3). Words are descriptive, not significance claims; nothing adjusts for the number of tests.

**Nested-set rule and equal-set clause [code].** An aggregate over a set is printed only if (i) the set equals one already printed on the same fit path (the equal-set clause), or (ii) it differs from every printed or published set of its family by 0 or by 5 or more calibrators, with the same check on remainders. One family holds every response aggregate on every fit path; the depth-scale set S_PH has its own family (Section 9, Q3). A set that fails is not printed and its test is CANNOT TELL.

**The review and the freeze.**
- The plan agent drafted the PLAN, the code and the synthetic tests, and ran reader dry passes on the real files that showed names, row counts, set counts and membership outcomes, but no response value.
- A fresh reviewer (22:34 to 22:53 UTC) returned **FIX NEEDED, with 8 required findings (3 design, 5 mechanical) and 17 advisory ones**. In substance:
  - R1 (design): a referencing word would have been printed from a withheld aggregate. The one-footing check is now not estimated and not a test (Section 3).
  - R2 (design): the PLAN wrongly said no c = 1 mock reference was held for the two-clock path. Corrected; the freeze agent chose to keep E = 1, and the hub kept it (Section 9, Q2).
  - R3 (design): the nested-set rule ran per fit path. It now runs as one family across paths (Section 9, Q3). This led to the equal-set clause (Q4).
  - R4: a status partition printed beside the depth-scale set size could give a class under 5 by subtraction. It is no longer printed.
  - R5: the two-clock-path seed set is now built with the power study's own filter.
  - R6: the other published calibration sets were added as seeds.
  - R7: the limit of E = 1 at 100 to 170 mas is now stated, and each magnitude part's count there is printed as a class.
  - R8: every entry script now refuses to run unless bytecode writing is off.
- The freeze agent applied every required and advisory finding (one moot) before the hash. The PLAN lists each change with the membership counts seen; no response value was seen before the hash.
- **Magnitude edge.** The edge 8.5 was fixed from counts only, before the hash: at the code's edge G = 9, the bright part differed from the power study's printed E1 set by fewer than 5 calibrators, so it failed the nested-set rule; edges 9.5 to 12 leave the faint part with fewer than 5. 8.5 is the nearest half magnitude below 9 at which both parts pass.

**Order** (UTC, 20 December 2026; from the files; the hub checked the PLAN hash and the run times):
- 22:02: reader dry pass. 22:28:45 to 22:32:46: final synthetic run of the build. 22:33:57: file time of the reviewed PLAN draft.
- 22:34 to 22:53: review.
- Freeze: 23:12:40 to 23:16:09 synthetic dry run on the final code; 23:12:45 reader dry pass; 23:16:18 gate test of real mode; 23:16:45 file time of the build notes; 23:17:04 code and input hash lists; 23:17:20 PLAN file time (sha256 3c21eb08c07daffedc2bd0c741c796c65e733baa87d2c27cc93f709aa0ef73a5); 23:17:26 freeze record, with the hash on the first line of the run log.
- Run: 23:18:42 run agent starts, hashes verified. 23:18:46 run start; the hash, digest, integrity and target checks all pass; then the line "first response statistic follows". 23:18:47 C1. 23:18:49 to 23:19:37 C2 refits, all stored rows reproduced. 23:19:38 C2, C3 and the overall word; run end, status DONE. One batch job, exit 0.
- 23:21:27: the run agent's redaction (Section 9, Q5). 23:21:55: output scan and the folder's hash list.
- Check: 23:22 checker starts. 23:31:10 its own answer is hashed. 23:31:12 it first opens a study output. 23:34:10 file time of the check report; 23:34:21 its log line and hash list.

## 3. Referencing recap (code reading; not a test)

**What each route divides by [code].**
- c_ref: relpipe/gonogo_v15.py c_ref_estimate, its own C.4 profile code on a grid equal to calest.CGRID, on the binding calibration fits (calib_release_eval.fit_system). The fit design carries the frozen per-transit IPD response (calcore.design_cal), so the fitted amplitude is compared with p_h: it divides by p_h (grid frame). Sample: amplitude or decisive class, rho0 at most 170 mas.
- c_H9: relpipe/h9_eval.py build_table divides p_h by r_med_h, the median per-transit IPD response (eff frame); calest.estimate_c; then e1_amplitude divides by k_pipe = 0.96 and widens the bounds in quadrature in ln c. Sample: E1, rho0 below 100 mas.
- Two-clock path: relpipe/gonogo_v15.py tc_pred uses p_h x r_eff_h x geff_norm against the two-clock-path amplitude of tc_calib_v15.tc_fit_one (the two-clock model has no IPD response). The stored fitted rows include registered targets; the study sets use non-target rows only.
- Power study, non-target E1 and two-clock-path set: eff frame (p_h / r_med_h; p_h x geff_norm, no r_eff).
- Every response fit of every route uses the DR3-model kappa (calcore.kappa_dr3).

**Inferred comparison [inferred].** Published c_ref 0.725 divided by 0.91 (the grid-referenced c = 1 mock recovery quoted in the H9 configuration) gives 0.797, beside c_H9 0.80 (the eff estimate divided by 0.96). So the gap between c_ref and c_H9 looks like referencing. Both published samples include registered targets, so this is not a target-only or target-free comparison and is not read as one.

**The one-footing check: NOT ESTIMATED [measured, membership only].** Putting the calibration-path response of S_TC beside its two-clock-path response would print, or reveal through a word, a calibration-path aggregate over S_TC. S_TC differs from the published c_ref sample by fewer than 5 calibrators, so the nested-set rule withholds it. This was known before the hash; the run only re-checked it. How much of the spread between route values the referencing alone explains rests on the code reading above; the fit-path difference on one set is not measured.

## 4. C1: the DR3 eclipse-model depth scale

| item | value [measured] |
|---|---|
| candidates (non-target, held DR4 epoch photometry, DR3 eclipse model) | 12 |
| S_PH (testable photometry check) | 8 to 12 |
| S_PH and S_TC share | fewer than 5 |
| S_TC | 5 or more; printable through the equal-set clause |
| depth scale a, median over S_PH | 0.853 (95 %: 0.067 to 0.924) |
| U (S_TC, uncorrected) | 0.723 (95 %: 0.626 to 0.799) |
| K = U / a_med | 0.848 (95 %: 0.702 to 10.175) |
| F = 1 / a_med | 1.173 (95 %: 1.082 to 14.853) |
| **C1 word** | **CANNOT TELL** (K's interval wider than 1.0; F's interval wider than a factor 3) |

The point value of a would move U only part of the way to 1. Its interval reaches nearly 0, so K's upper end runs far above 1; and fewer than 5 of the depth-scale calibrators are in S_TC (the checker's note N5) [inferred]. A two-clock-path pipeline shortfall at c = 1 is not separated from C1.

## 5. C2: in-eclipse processing

| item | value [measured] |
|---|---|
| S_TC calibrators with 3 or more shallow, and with 3 or more deep, in-eclipse transits | 5 or more each |
| both part fits usable | all S_TC calibrators |
| part fits whose signal-free fake clock differs from the full fit's (the unchanged code redraws it on the selection) | fewer than 5 |
| full refits reproducing the stored rows | all |
| U (stored rows) | 0.723 (95 %: 0.626 to 0.799) |
| K, shallow part | 0.719 (95 %: 0.362 to 0.886) |
| deep part (reported only) | 0.764 (95 %: 0.656 to 0.853) |
| F = shallow / full | 0.994 (95 %: 0.523 to 1.169) |
| R2 = deep / shallow (reported only) | 1.063 (95 %: 0.882 to 1.940) |
| **C2 word** | **NOT SUPPORTED (does not act)** |

Dropping the deep in-eclipse transits leaves the response about where it was (0.719 against 0.723), and the deep-to-shallow ratio R2 has an interval that includes 1. Limits [inferred]: a suppression that is the same at every depth is not seen by this split, and a two-clock-path pipeline shortfall at c = 1 is not separated from C2.

S_TC differs from the published c_ref sample by fewer than 5 calibrators, so the two-clock-path U beside c_ref 0.725 is not a target-only or target-free comparison and is not read as one. S_TC is the same set as the power study's two-clock-path set (0.600); the two numbers differ in frame and estimator and are not compared here.

## 6. C3: magnitude split

| item | value [measured] |
|---|---|
| slope set with a finite frozen G; bright part (G < 8.5); faint part (G >= 8.5) | 5 or more each; both parts printable |
| slope-set calibrators without a finite frozen G (excluded) | fewer than 5 |
| calibrators at rho0 100 to 170 mas | fewer than 5 in each part |
| window class (G < 13 against G >= 13) | not estimated: fewer than 5 on one side |
| eff frame: U, bright part | 0.728 (95 %: 0.634 to 0.873) |
| eff frame: K, faint part | 1.166 (95 %: 0.649 to 1.338) |
| divided by k_pipe, bounds widened: U | 0.758 (95 %: 0.624 to 0.952) |
| divided by k_pipe, bounds widened: K | 1.215 (95 %: 0.665 to 1.475) |
| F = faint / bright | 1.602 (95 %: 0.867 to 1.979) |
| **C3 word** | **CANNOT TELL** (the correction does not act, but K's interval reaches 1) |

The faint part's interval includes 1 and the bright part's sits below it, but F's interval reaches below 1, so the split does not resolve a magnitude effect. The deciding bound nearest its threshold is U's upper end, 0.952, 0.048 below 1 (the checker's report).

**E = 1 at 100 to 170 mas [inferred].** k_pipe comes from mocks below 100 mas and the adopted response 1.0 is stated below 100 mas; at 100 to 170 mas the eff frame expects a value below 1 where the IPD response is below 1. Each part has fewer than 5 calibrators there. If the parts differ in that mix, the bright and faint contrast mixes separation with magnitude.

**Separation (quoted from the power study, not re-tested).** Slope c1 = -0.160 per 50 mas (95 %: -0.420 to 0.100), p 0.2177: no trend detected at p < 0.05.

## 7. Overall word

**UNEXPLAINED [measured].** No cause is SUPPORTED, and C2, the one NOT SUPPORTED word, does not act.

**Without the equal-set clause: UNEXPLAINED.** S_TC is printable only through that clause. Without it, C1 and C2 would be CANNOT TELL before any statistic, and the word would rest on C3 alone; it is UNEXPLAINED either way. The run prints both words, as the PLAN fixed.

## 8. The independent check

**Blind first.** A fresh agent, the checker, wrote its own code from the PLAN text, copied the registered estimator itself and called the frozen modules; it did not read or import the study's code before its answer was hashed. It reran its own C2 refits. It hashed its own answer at 23:31:10 UTC and first opened a study output at 23:31:12 (the outputs, then the run log, the hash list and the study code). It never opened the build notes, the review folder or the study's scratch folders.

**After the hash.** By the PLAN, two of the 6 process and integrity items, the run-log order and the disclosure audit, are checked only after the answer hash. A third, the input digests, was also finished after it: the two-clock folder digest and the per-calibrator DR4 file digest were recomputed after the hash, from the definition the study states, when the checker had already begun opening the study's outputs (from 23:31:12). Its digest script has a file time of 23:31:56 UTC; its other code files are dated before the hash. The explanation of the two C1 bound differences below was also worked out after the hash.

**Verdict: HOLDS WITH NOTES [measured].**
- 80 of 80 items MATCH, 0 DIFFER: sets and counts (14), the target assertion, published-set integrity (3), nested-set printability under both readings of the equal-set clause (6), the C2 reproduction, point values (14; largest difference 0.0005), 95 % bounds (28; largest difference 0.010, on C1's K upper end, 10.175 against 10.165), words (7) and process and integrity items (6).
- No deciding bound lies within 0.03 of its threshold. Every word is the same, the overall word included under both readings of the clause.
- Its own answer file rounded two values differently (C2's F 0.995 for 0.9945; C3's K lower end 0.666 for 0.6655); both match within tolerance. The two C1 K bound differences come from the order of the a values fed to the seeded resampler and from the study treating resamples with a_med at or below 0 as undefined (well under 5 % of resamples); with the study's order and rule, the checker's code gives the study's numbers exactly.

**Notes, in substance.**
- N1, the redaction (Section 9, Q5). The checker did not open the unredacted copy, so "nothing else was changed" is not checked.
- N2. Transits with no finite mean time fall into the out class in the study's code, against the PLAN's definition (out: kappa at most 0.02); the checker left them out of both parts. The part results are the same to 3 decimals either way. No effect.
- N3 (exploratory, not a test). The PLAN fixes seeds but not the row order fed to the resampler. Over 50 random row orders some bounds move by more than the 0.03 tolerance: C1's K and F upper ends by several units, C2's F lower end over 0.49 to 0.59, C3's K and F lower ends by up to about 0.06. Every word stays the same. A future check should fix the row order or widen the bound tolerance.
- N4. The published c_ref and c_H9 samples include registered targets; U 0.723 beside c_ref 0.725 is not a target-only or target-free comparison.
- N5. What the words say: no tested cause brings the non-target deficit to 1. C1 cannot tell because a is poorly fixed and fewer than 5 of its calibrators are in S_TC; C2 finds no depth-dependent suppression; C3 finds the faint part reaching 1 but the contrast unresolved.
- N6. File naming: the answer and its hash sit in files named differently from the PLAN's names; both exist and hold the same hash.

## 9. Hub rulings and design choices

- **Q1, referencing.** The one-footing check stays NOT ESTIMATED, not a test, because S_TC differs from the published c_ref sample by fewer than 5 calibrators. The code-reading recap stays, with the inferred comparison 0.725 / 0.91 = 0.797 beside c_H9 0.80, labelled inferred, and with the note that both published samples include registered targets.
- **Q2, the two-clock-path reference.** A held pool of c = 1 mock fits on the two-clock path exists (paired renders of the binding systems, some of them registered targets). The freeze agent read the pool's summary paragraph in a report of the binding two-clock run, through a digit-only mask, and copied no value. E = 1 is kept for that path and no pool value is used. Hence the lead limitation: a two-clock-path pipeline shortfall at c = 1 is not separated from the depth-scale and in-eclipse causes.
- **Q3, families.** One nested-set family holds every response aggregate across fit paths, as in the power study. The depth-scale set has its own family: a is a ratio of photometric depths, not a response, and no aggregate of it is printed elsewhere.
- **Q4, the equal-set clause.** A set equal to one already printed on the same fit path stays printable; it creates no new set relation and adds no disclosure. It was added at the freeze because of R3. Without it, C1 and C2 would be CANNOT TELL before any statistic; the overall word is UNEXPLAINED either way.
- **Q5, the redaction.** One run-log line written by the bound code gave an exact refit count, from which the exact S_TC size follows. After the run, the run agent replaced it with a marker, logged the change, and wrote the folder's hash list after the edit. To judge it, it read only the two-clock-path count fields of one published-test output file (logged as exploratory; no response value). The run agent states that the cause output file is byte-identical to the run's own output (sha256 7ead65959d63aa3d0d7d716220023073972824027425455b156f7438b7293d91). The checker did not see the unredacted copy, so that nothing else changed is not independently verified. The code fix waits for any future study.
- **The review.** FIX NEEDED with 8 required (3 design, 5 mechanical) and 17 advisory findings, all applied before the hash and listed in the PLAN with the counts seen; no response value was seen before the hash.
- **The magnitude edge.** 8.5 was fixed from counts only, before the hash, because the code's edge at 9 failed the nested-set rule.
- **Magnitude parts at 100 to 170 mas.** Each part has fewer than 5 calibrators there, where E = 1 is not established.
- **Disclosure.** Set sizes are written "5 or more", as the outputs write them, and every class under 5, zero included, "fewer than 5". The depth-scale counts are written as the outputs write them (12 candidates; 8 to 12 testable), so the untestable remainder is only known to be fewer than 5. No exact refit count or set size is written. No count here can be combined, with each other or with the cited records, to recover a class under 5.

## 10. Process notes

- **Console-only slip.** While the freeze agent read a report of the binding two-clock run through a digit-only mask, a few short system labels showed on its console. Nothing was written to any file.
- **Reviewer slip.** One reviewer console check, at about 22:43 UTC, wrote a bytecode file into the study's code folder; the reviewer removed it before 22:47, and no code file changed (disclosed in the review; it shows finding R8 in practice).
- **Build notes.** Last changed at 23:16:45 UTC (file time), before the PLAN hash. The PLAN hash does not bind them; the folder's hash list fixes their content from 23:21:55.
- **Hash lists.** The folder's hash list verifies 25 of 25, and the checker's 13 of 13.
- **The drafting agent.** It read only the 11 files marked as opened in the CSV and the README, sci.json and summary JSON files of the cited records. It hashed every other file by name without opening it: the PLAN draft, the checker's own answer, the checker's code, the reviewer's tests and the study's code folder, whose file names it listed. It ran no gaia code.
- **The pre-publication check.** A second hub agent re-derived every number, word, clock time and hash of this record from the 11 files marked as opened in the CSV (not from the drafting agent's prose), re-hashed all 40 files against the CSV (by name, from non-recursive listings of the five folders), re-ran every quote of the summary by script, and fixed the record where it was wrong or imprecise (change log). It opened no other study file and ran no gaia code.

## 11. Files

| file | what it is | sha256 |
|---|---|---|
| `files/respcause_summary.json` | every number used here, with its source path, that file's sha256 and a quote checked by script; the hub's statements and rulings; the drafting agent's own checks and the pre-publication re-derivation | 70ab89ddaa9a59a7bb5e82d506e33d2bbdb5d1ab3334005335bc9dbd99853a9d |
| `files/project_files_sha256.csv` | the 40 files of the study folder (the checker's folder, the review folder and its tests, and the code folder included): path, sha256, bytes, file time, role, whether opened (hash only, none shipped) | 2594721f5650e144d9814a14ab08cd7676afcfffe36c927ad1540287fdd998d0 |
| `files/sciscape/agents.json` | the AI agents and their basis | e83aab32d05831ecc68874f6e23f5e994b9ae52aeb16510dee4c4d7d9dfd7970 |
| `LICENSE` | SCI baseline licence | 8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478 |

The PLAN, the outputs, the check, the review, logs, diffs and scripts are not shipped. This record has no figure.

**Use of AI.** AI agents (Claude Code) did all of this work; no person reviewed it.

**Licence.** Gaia data are ESA/Gaia/DPAC, CC BY-NC 3.0 IGO, outside this record's CC BY 4.0 grant (hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544). No source id, star name, pair designation, target label, per-calibrator or per-epoch value is shipped.

**Acknowledgements.** This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. ESA asks for these citations: Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272; Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940; Gaia Collaboration 2026, "Gaia Data Release 4. Content and Properties", https://arxiv.org/abs/2612.06191.

**Change log.** 20 December 2026: first version, by the hub's drafting agent (an AI agent; no person), from the files named as opened in the CSV and the cited records. The summary and the CSV were built by script.

Pre-publication check, 20 December 2026 (the hub's checking agent, an AI agent; no person; every number, word, clock time and hash re-derived from the files, no number changed):
- Section 8: added that the two input digests of the process items were recomputed after the checker's answer hash, when it had begun opening the study's outputs, and that its digest script is dated 23:31:56 UTC (the summary had this; the README did not).
- Section 9, Q2: said the freeze agent read "only" the pool's summary paragraph. The files say it read that paragraph, through a digit-only mask; they do not say it read nothing else. Reworded (also in the summary).
- Section 6: the nearest deciding bound is from the checker's report (its word items), not from one of its notes.
- Section 3: the two-clock route now carries the outputs' statement that the stored fitted rows include registered targets.
- Section 2: the grid-edge condition of the word rule now includes "or its point value does", as the PLAN states it.
- Sections 2 and 10: the build-notes and check-report times are now labelled as file times.
- Hub, before publication: the paper v2 scale sentence was checked against paper v2's own main.tex and is now quoted from it, in the README and sci.json.
- Summary: five quotes trimmed so that they no longer carry the dry-pass size category, internal file or scratch folder names, or hub-addition labels; each still occurs in its source.
- CSV: the role line of the cause output now gives its byte identity with the run copy as the run agent's statement, as Section 9 does.
- agents.json and Section 10: the pre-publication checking agent added.
