# Signed forecast of 44 eclipse mid-times in 2027 for ten long-period eclipsing binaries: 26 constraining windows on seven systems (1σ 0.22-14.8 min) after timing-jitter inflation; addendum to 5ff315e5

> **What this is.** A signed forecast. SCI record 5ff315e5
> (sci:sha256:5ff315e5587ee6ba2bb8d04e231be5a33a63599998098837ca6835f676780934) fitted ten long-period eclipsing
> binaries found at Gaia DR3 conjunction times in TESS data. The project computed eclipse times through 2027 from
> those fits, but that record says (its section 6) that they "are not part of this record and are not signed as
> predictions", and that its ephemeris errors are underestimates. This record signs them, with error bars widened
> where the observed eclipse-timing scatter demands it. The hub's signature and time stamp fix the table and the
> scoring rules (section 2) before any 2027 eclipse has happened.
>
> **Honest framing.** This is a falsifiable forecast, not a discovery. It completes what the parent deferred. Eight
> of the ten systems already had published eclipse reports before the parent record (its section 7), and 24 of the
> 26 constraining windows fall on those eight. The two systems with no earlier eclipse report found are
> 4575 (HD 341496), whose 2027 times are uncertain by 0.37-0.83 d and so test nothing in practice, and 5605, whose two
> 2027 transits are constraining (1σ 2.69 and 3.04 min) but whose occultations are uncertain by about 11 d. No new
> fit was run: the times are the parent's, and only the errors change.
>
> **The forecast.** 49 predicted eclipses; 44 fall in 2027 (7 January to 20 November) and are scored. 26 windows on
> seven systems are constraining (1σ 0.22-14.8 min, at most 0.3 of the eclipse duration and at most 15 min). 6 on two
> systems are weak (15.5-28.1 min). 12 on three systems cannot test anything in practice (1σ 0.37-11.2 d). Three
> systems have inflated errors: 2153 (β 2.06, jitter floor 5.41 min), 5295 (β 1.87, floor 15.13 min) and 4715 (β 2.00,
> floor 2.35 min, from only two timings).
>
> **Main caveats.** The inflation rests on two to nine TESS timings per system. For 5295 and 4715 one partial transit
> carries the excess. For 4717 and 5560 (HD 57333) the stored residuals about the best fit are exactly zero, so β = 1
> there is untested, and 4717's errors of 13-39 s are the sharpest and least checked in the table. The estimator
> divides χ² by n, not n − 2; the usual choice widens the 2027 errors by up to 38% (section 4). The list holds up to
> three eclipses of each kind per system, not every 2027 eclipse.
>
> **Pre-registration.** This record is the pre-registration of the forecast and of the rules for scoring it. The
> numbers were computed on 13 December 2026 from TESS data up to sector 108 (the latest timing is from
> 1 October 2026).

## 1. The forecast

**Systems.** Labels are the parent's short labels (the first four digits of the Gaia DR3 source_id), as in its
`files/ephemerides_10.csv`. The full identifiers are below and in every shipped table.

| label | Gaia DR3 source_id | TIC | earlier eclipse report (parent section 7) | 2027 windows (scored) |
|---|---|---|---|---|
| 2183 | 2183594912696776192 | 276915851 | SCI 15182ea0; Banyal et al. 2026 | 5 constraining |
| 5560 (HD 57333) | 5560179556629846528 | 59732346 | Banyal et al. 2026 | 3 constraining (occultations), 2 weak (transits) |
| 4715 | 4715404977501055360 | 237908320 | SCI 15182ea0 | 3 constraining |
| 2888 | 2888421895187901568 | 100527598 | SCI 15182ea0; Banyal et al. 2026 | 5 constraining |
| 4717 | 4717010440571565440 | 206621612 | SCI 15182ea0; Banyal et al. 2026 | 5 constraining |
| 4814 | 4814673942433941248 | 200440067 | SCI 15182ea0; Banyal et al. 2026; Wallner 2026 | 5 not testable |
| 5295 | 5295742715181316224 | 341044871 | SCI 15182ea0; Banyal et al. 2026; Wallner 2026 | 4 weak |
| 5605 | 5605163978940355328 | 320339083 | none found | 2 constraining (transits), 4 not testable (occultations) |
| 2153 | 2153287390065108480 | 377160528 | Banyal et al. 2026; Wallner 2026 | 3 constraining |
| 4575 (HD 341496) | 4575900183419417856 | 310929324 | none found | 3 not testable |

**Constraining and weak windows (32).** The forecast is the BJD_TDB mid-time with its 1σ error. The geocentric UTC
time is the same instant at Earth's centre, for planning. "Transit" means the companion passes in front, and
"occultation" that it passes behind, as in the parent. β is the project's inflation factor (applied as the jitter
floor; section 3). Times, σ and class are the project's (`files/project/eclipses_2027_rederived.csv`); the 3σ column
is three times σ (`files/forecast_2027.csv`, which also gives the 1σ and 3σ window start and end).

| system | eclipse | cycle | mid-time, geocentric UTC | BJD_TDB | 1σ (min) | 3σ (min) | β | class |
|---|---|---|---|---|---|---|---|---|
| 2183 | occultation | 32 | 2027-01-07 16:12:17 | 2461413.17497 | 1.54 | 4.61 | 1.00 | constraining |
| 2183 | transit | 33 | 2027-01-26 01:21:11 | 2461431.55561 | 0.99 | 2.98 | 1.00 | constraining |
| 2183 | occultation | 33 | 2027-03-09 09:44:22 | 2461473.90448 | 1.55 | 4.66 | 1.00 | constraining |
| 2183 | transit | 34 | 2027-03-27 18:52:21 | 2461492.28512 | 1.02 | 3.07 | 1.00 | constraining |
| 2183 | occultation | 34 | 2027-05-09 03:13:20 | 2461534.63399 | 1.56 | 4.67 | 1.00 | constraining |
| 5560 (HD 57333) | occultation | 33 | 2027-01-10 12:31:58 | 2461416.02544 | 13.18 | 39.53 | 1.00 | constraining |
| 5560 (HD 57333) | transit | 34 | 2027-02-12 04:27:25 | 2461448.68891 | 27.28 | 81.84 | 1.00 | weak |
| 5560 (HD 57333) | occultation | 34 | 2027-03-17 09:47:09 | 2461481.91011 | 13.98 | 41.93 | 1.00 | constraining |
| 5560 (HD 57333) | transit | 35 | 2027-04-19 01:44:25 | 2461514.57356 | 28.07 | 84.22 | 1.00 | weak |
| 5560 (HD 57333) | occultation | 35 | 2027-05-22 07:04:52 | 2461547.79468 | 14.76 | 44.29 | 1.00 | constraining |
| 4715 | transit | 31 | 2027-01-18 08:06:31 | 2461423.83653 | 2.51 | 7.53 | 2.00 | constraining |
| 4715 | transit | 32 | 2027-04-27 15:21:35 | 2461523.13944 | 2.52 | 7.56 | 2.00 | constraining |
| 4715 | transit | 33 | 2027-08-04 22:32:07 | 2461622.44235 | 2.53 | 7.59 | 2.00 | constraining |
| 2888 | transit | 19 | 2027-01-26 03:33:14 | 2461431.65111 | 1.24 | 3.73 | 1.00 | constraining |
| 2888 | occultation | 19 | 2027-04-09 17:13:24 | 2461505.21712 | 1.06 | 3.18 | 1.00 | constraining |
| 2888 | transit | 20 | 2027-05-22 08:11:42 | 2461547.83941 | 1.29 | 3.88 | 1.00 | constraining |
| 2888 | occultation | 20 | 2027-08-03 21:45:42 | 2461621.40543 | 1.11 | 3.32 | 1.00 | constraining |
| 2888 | transit | 21 | 2027-09-15 12:38:52 | 2461664.02769 | 1.33 | 4.00 | 1.00 | constraining |
| 4717 | transit | 20 | 2027-01-12 19:43:27 | 2461418.32082 | 0.22 | 0.65 | 1.00 | constraining |
| 4717 | occultation | 20 | 2027-04-06 20:33:44 | 2461502.35528 | 0.64 | 1.93 | 1.00 | constraining |
| 4717 | transit | 21 | 2027-05-09 03:09:18 | 2461534.63117 | 0.23 | 0.69 | 1.00 | constraining |
| 4717 | occultation | 21 | 2027-08-01 03:53:51 | 2461618.66563 | 0.65 | 1.95 | 1.00 | constraining |
| 4717 | transit | 22 | 2027-09-02 10:30:31 | 2461650.94152 | 0.24 | 0.73 | 1.00 | constraining |
| 5295 | occultation | 13 | 2027-03-10 13:46:21 | 2461475.07624 | 15.66 | 46.98 | 1.87 | weak |
| 5295 | transit | 14 | 2027-04-14 00:46:42 | 2461509.53436 | 15.53 | 46.60 | 1.87 | weak |
| 5295 | occultation | 14 | 2027-08-20 01:09:36 | 2461637.54752 | 15.72 | 47.16 | 1.87 | weak |
| 5295 | transit | 15 | 2027-09-23 12:09:08 | 2461672.00564 | 15.58 | 46.75 | 1.87 | weak |
| 5605 | transit | 11 | 2027-04-06 07:55:46 | 2461501.83197 | 2.69 | 8.06 | 1.00 | constraining |
| 5605 | transit | 12 | 2027-10-28 13:47:23 | 2461707.07572 | 3.04 | 9.11 | 1.00 | constraining |
| 2153 | transit | 10 | 2027-01-16 18:39:15 | 2461422.27686 | 7.02 | 21.06 | 2.06 | constraining |
| 2153 | occultation | 10 | 2027-08-07 06:41:11 | 2461624.7807 | 6.72 | 20.15 | 2.06 | constraining |
| 2153 | transit | 11 | 2027-10-03 20:12:39 | 2461682.34361 | 7.32 | 21.95 | 2.06 | constraining |

**Windows that cannot test anything in practice (12).** These errors are days wide, set mostly by the Gaia orbit:
4814 and 4575 were seen in one transit each, and no occultation of 5605 has ever been seen. Its Gaia orbit allows
two values of ω, so both branches are listed. They are listed for completeness; section 2 says how they are scored.

| system | eclipse | cycle | mid-time, geocentric UTC | BJD_TDB | 1σ (d) | 3σ (d) |
|---|---|---|---|---|---|---|
| 4814 | transit | 19 | 2027-02-09 11:00:54 | 2461445.96002 | 2.63 | 7.88 |
| 4814 | occultation | 19 | 2027-03-28 09:54:48 | 2461492.91225 | 3.54 | 10.62 |
| 4814 | transit | 20 | 2027-06-08 07:16:42 | 2461564.80172 | 2.76 | 8.29 |
| 4814 | occultation | 20 | 2027-07-25 06:23:34 | 2461611.76612 | 3.63 | 10.88 |
| 4814 | transit | 21 | 2027-10-05 03:22:53 | 2461683.64342 | 2.90 | 8.71 |
| 5605 | occultation | 10 | 2027-03-04 00:41:29 | 2461468.5321 | 11.19 | 33.58 |
| 5605 | occultation (other omega branch) | 11 | 2027-04-28 20:22:51 | 2461524.34943 | 11.02 | 33.07 |
| 5605 | occultation | 11 | 2027-09-25 06:38:28 | 2461673.7759 | 11.19 | 33.57 |
| 5605 | occultation (other omega branch) | 12 | 2027-11-20 02:10:22 | 2461729.59298 | 11.02 | 33.07 |
| 4575 (HD 341496) | occultation | 3 | 2027-01-30 03:13:13 | 2461435.63185 | 0.79 | 2.38 |
| 4575 (HD 341496) | transit | 4 | 2027-05-10 16:22:55 | 2461536.18655 | 0.37 | 1.10 |
| 4575 (HD 341496) | occultation | 4 | 2027-10-20 14:20:06 | 2461699.0963 | 0.83 | 2.50 |

**Per-system timing scatter.** From the 41 TESS timings of the parent's fits (`files/project/oc_residuals.csv`,
`files/project/per_system_inflation.csv`). T14 and depth are the parent's model values (`files/forecast_2027.csv`).
Depths of the occultations of 4814, 4575 and 5605 rest on an assumed companion temperature (parent section 4.1);
4715 has no occultation.

| system | n timings (T/O) | χ²/n | β | σ_jit (min) | O−C rms / max (min) | T14 T / O (h) | depth T / O (%) | timing scatter |
|---|---|---|---|---|---|---|---|---|
| 2183 | 9 (5/4) | 0.918 | 1.00 | 0.00 | 1.51 / 2.85 | 8.5 / 4.5 | 18.69 / 4.07 | consistent with formal errors |
| 5560 (HD 57333) | 3 (1/2) | 0.0031 | 1.00 | 0.00 | 0.22 / 0.37 | 20.7 / 19.7 | 0.83 / 0.14 | not tested: residuals about the best fit are zero |
| 4715 | 2 (2/0) | 3.99 | 2.00 | 2.35 | 2.72 / 3.84 | 4.6 / none | 9.65 / none | inflated; the excess is one partial transit |
| 2888 | 6 (2/4) | 0.424 | 1.00 | 0.00 | 1.10 / 2.36 | 12.1 / 6.5 | 40.24 / 32.66 | consistent with formal errors |
| 4717 | 3 (2/1) | 0.089 | 1.00 | 0.00 | 0.07 / 0.11 | 9.2 / 8.0 | 37.58 / 9.50 | not tested: residuals about the best fit are zero |
| 4814 | 1 (1/0) | — | — | — | — | 11.8 / 16.9 | 12.11 / 1.73 | single transit: not measurable |
| 5295 | 5 (3/2) | 3.5 | 1.87 | 15.13 | 18.14 / 40.47 | 27.2 / 27.0 | 4.96 / 4.09 | inflated; 93% of the chi-square is one partial transit |
| 5605 | 3 (3/0) | 0.463 | 1.00 | 0.00 | 2.13 / 3.44 | 10.2 / 12.5 | 9.98 / 1.06 | transits consistent; occultation never seen |
| 2153 | 8 (3/5) | 4.25 | 2.06 | 5.41 | 6.77 / 15.05 | 26.1 / 60.1 | 6.17 / 9.88 | inflated; excess spread over several eclipses |
| 4575 (HD 341496) | 1 (1/0) | — | — | — | — | 56.8 / 82.1 | 2.17 / 2.63 | single transit: not measurable |

Notes on the table:
- **2153.** Eight timings of seven eclipses: one occultation (cycle 6) was measured separately in sectors 83 and 84,
  and the two mid-times differ by 9.6 min. The excess comes from three eclipses: the sector 55 occultation
  (O−C −7.80 ± 2.25 min), the sector 76 transit (+15.05 ± 4.59 min) and the sector 26 occultation (+4.57 ± 1.68
  min). They give 36%, 32% and 22% of χ².
- **5295.** The sector 10 transit (cycle −4, QLP), partial according to the parent, has O−C +40.47 min with a formal
  error of 10.04 min. It contributes 16.25 of the χ² sum of 17.50 (93%). Without it, the other four timings give
  χ²/n = 0.31 and there would be no inflation. The forecast keeps the inflation. If that point reflects real timing
  wander (for example apsidal motion), a 15-min floor treated as random jitter may still be too small.
- **4715.** The excess is the sector 96 transit, of which only the egress was observed (24% covered, parent section
  4.2): O−C +3.84 ± 1.36 min, 99.9% of χ². The first transit's stored mid-time equals the model time. With two
  timings and a two-parameter ephemeris the scatter is not measured, so the floor of 2.35 min could be too small or
  too large.
- **4717 and 5560.** Every stored residual about the best fit is exactly zero, and for 5560 the stored mid-times
  equal the fitted model times. The O−C values in the table are only the offsets between the best-fit and median
  ephemerides. So these timings carry no scatter information; β = 1 is an assumption, as the project's note says
  ("jitter un-validated"). 4717's 2027 errors (0.22-0.65 min) are formal errors only, from a chain whose tails
  were flagged as not converged (parent section 6). A miss there would most likely point to unmodelled timing noise
  rather than a wrong orbit.
- **2888, 2183, 5605.** χ²/n of 0.42, 0.92 and 0.46 over 6, 9 and 3 timings: no inflation. 2888's chain tails were
  also flagged as not converged, but its timing scatter is consistent with the formal errors. One of 2888's six
  stored residuals about the best fit (the sector 107 occultation) is also exactly zero; without it, χ²/n is 0.47.

**Rows not scored.** Five listed eclipses fall before 2027 and are not part of the forecast: the 2183 transit of
26 November, the 4814 occultation of 29 November, the 5560 transit of 8 December and the 4717 occultation of
11 December 2026 (already past when this record was drafted), and the 2888 occultation of 14 December 2026, which
may come before the hub's signature. They remain in `files/forecast_2027.csv` with scored = "no (before 2027)".

## 2. How to score this forecast

These rules are fixed by this record before any 2027 eclipse. They do not depend on who observes or with what.

1. **Which events.** The 44 rows of `files/forecast_2027.csv` with scored = "yes" (that column marks the rows in
   2027; `window_class` decides how each is scored). The headline score uses only the 26 constraining windows. The 6
   weak windows are scored the same way and reported separately. The 12 un-validatable windows get no hit or miss; a
   measured mid-time for one of them is reported as information. Eclipses not in the table are not part of this
   forecast.
2. **What counts as a measurement.** A mid-time t_obs in BJD_TDB with a 1σ error σ_obs, fitted to photometry
   (TESS or any other) that covers both ingress and egress of that eclipse. The fit may use the parent's eclipse
   shape (`files/ephemerides_10.csv` of 5ff315e5) with only the mid-time free, or any stated model. Events with only
   partial coverage may be reported, but are not scored. If several qualifying measurements of the same eclipse
   exist, the window is scored once, on their inverse-variance weighted mean (error 1/sqrt(Σ σ_obs⁻²)); each
   measurement's own z is also reported.
3. **The score.** z = (t_obs − t_pred) / sqrt(σ_pred² + σ_obs²), with t_pred = `bjd_tdb` and σ_pred = `sigma_min`
   (the project's primary inflated error).
   - **Hit:** |z| ≤ 3.
   - **Miss:** |z| > 3.
   - **Miss (absent):** no eclipse is seen in data that cover the whole 3σ window widened by half the eclipse
     duration (T14/2) on each side, and that would have detected the predicted depth at a signal-to-noise ratio of at
     least 10.
   - **Not scored:** no data, only partial coverage, or data too noisy for rule 3's "absent" test.
4. **Verdicts.** A system's forecast fails if any of its scored windows misses (a miss in a weak window is reported
   separately). The headline is the number of the seven systems with at least one miss among their constraining
   windows. Misses are counted by system, not by window, because the windows of one system share one ephemeris: their
   errors are correlated, and one wrong ephemeris can miss several windows at once. If the errors are honest and
   Gaussian, the chance that one or more systems fail is at most 6.8% when all 26 constraining windows are scored (at
   most 1 − 0.9973^k when k are scored), and the chance that two or more systems fail is at most 0.20%. These bounds
   hold whatever the correlation (Šidák's inequality), and 0.070 misses are expected among the 26
   (`files/forecast_summary.json`). So one failed system is weak evidence that the errors of that system are too
   small, and two or more failed systems are strong evidence that the method's errors are too small. A scoring report
   should also give the fraction of scored windows with |z| ≤ 1 and ≤ 2. Honest errors give about 68% and 95%, but
   with correlated windows on seven systems these fractions are noisy and are not a verdict.
5. **Sensitivity.** Each scoring report also gives z with `sigma_min_conservative` (the project's variant that also
   widens the ephemeris spread by β; it differs only for 4715, 5295 and 2153). A window that misses with the primary
   error but not with this one is a miss for the headline, noted as such.
6. **Time system.** Only BJD_TDB is scored. `geo_utc` is the BJD_TDB instant converted to UTC minus the project's
   light-travel term `ltt_min` (−4.51 to +4.56 min across the table).
7. **No later changes.** The table and these rules are fixed by the hub's signature. Any later re-derivation (for
   example with Gaia DR4 or new TESS data) is a separate record. It may cite this one, and it does not change how
   this one is scored.

## 3. Methods (the project's, in short)

- **Inputs.** The parent's joint TESS + Gaia DR3 fits (1,500 posterior draws per system; two ω branches for 5605),
  the parent's list of 49 predicted eclipses, and the 41 per-eclipse TESS mid-times with formal errors (40 fitted
  eclipses; one occultation of 2153 measured in two sectors). No fit was re-run and no light curve was re-measured.
- **White error, unchanged.** For each listed eclipse, t = T0 + cycle × P (+ the occultation offset from e and ω),
  propagated through the draws; σ_white is half the 16-84% spread. This is the parent's σ.
- **Timing scatter.** O−C of each timing about the posterior-median ephemeris; χ²/n = mean((O−C/σ_formal)²);
  β = sqrt(max(1, χ²/n)); jitter floor σ_jit such that mean(O−C² / (σ_formal² + σ_jit²)) = 1, or 0 if χ²/n ≤ 1.
  β and σ_jit describe the same excess; only σ_jit is applied.
- **Forecast error.** σ = sqrt(σ_white² + σ_jit²). Conservative variant: sqrt((β σ_white)² + σ_jit²).
- **Not testable.** Systems with a single transit and no occultation, and eclipses with σ_white ≥ 300 min, keep
  σ_white unchanged (no inflation is invented) and are classed "un-validatable".
- **Class.** Constraining if σ ≤ 0.3 T14 and σ ≤ 15 min; otherwise weak.
- The script is `files/code/rederive_redacted.py` (the project's `rederive.py` with its absolute project path
  replaced by the project root).

## 4. Checks

- **Reproduction.** We ran a copy of the project's script on the project's files, with only its output folder
  changed. Both CSV files it writes are byte-identical to the project's. The script does not write
  `oc_residuals.csv` (the method note says it does); it writes per-system O−C files. Joined and sorted by source_id,
  with the columns `oc_min` and `oc_med_min` renamed, these hold the same 41 rows as `oc_residuals.csv`; 14 numbers
  differ in their last printed digit (at most 4 × 10⁻¹⁶ min), so the files are not byte-identical. The
  re-propagated σ_white equals the parent's `sigma_min` on all 49 rows (no difference above 10⁻⁶ min). The parent's
  2027 list has the same sha256 as listed in the parent record (`e9cff7d7…`).
- **Degrees of freedom.** The project's χ²/n divides by n, but the ephemeris was fitted to the same timings.
  Dividing by n − 2 (T0 and P) gives β 2.38 and σ_jit 6.63 min for 2153, β 2.42 and σ_jit 21.17 min for 5295, β 1.09
  for 2183 and β 1.18 for 5605 (`files/dof_sensitivity.json`, from `files/code/dof_sensitivity.py`). The 2027 errors
  would become 7.74-8.27 min for 2153 (now 6.72-7.32), 21.46-21.60 min for 5295 (now 15.53-15.72), 1.10-1.62 min for
  2183 (now 0.99-1.56) and 3.19-3.49 min for 5605 (now 2.69-3.04). For 4715 (two timings) n − 2 = 0, so the excess
  is undefined. No window changes class. The forecast keeps the project's values; scorers can use these as a further
  sensitivity.
- **Corrections to the project's notes.** We checked the project's statements against its files.
  - The method note says the re-derived O−C matches the stored O−C to "≲0.03 min in every case". It differs by up to
    1.21 min (2888), 0.37 min (5560), 0.27 min (2153), 0.26 min (5295) and 0.25 min (5605). The inflation uses the
    re-derived values.
  - The note calls dividing χ² by n "simple/conservative". It is simple, but not conservative: it gives a smaller
    excess than n − 2 (above).
  - The note says that 5295's 40-min point "does not dominate χ²" because of its 10-min formal error. It supplies 93%
    of the χ² sum. What is true is that the 10-min error keeps its term at 16 rather than several hundred, so the
    reduced χ² is 3.5, not the 8-fold excess its 18-min O−C rms suggests.
  - For 4715 the per-system file's note reads "n=2 and O-C~0: jitter floor unvalidated (too few/degenerate); beta=1
    is a lower limit". This is the script's generic note for fewer than three timings. The 2027 errors of 4715 do
    include the inflation (β 2.00, σ_jit 2.35 min).
  - The note says that both systems without an earlier eclipse report are "un-validatable". That is true of
    HD 341496 and of 5605's occultations, but 5605's two 2027 transits are constraining.

## 5. Limitations

- **Not every 2027 eclipse.** The project's list holds up to three eclipses of each kind per system, from
  26 November 2026 to 20 November 2027. For example, 2183 (P = 60.7 d) has about six transits in 2027, and two are
  listed. Other eclipses can be computed from the parent's ephemerides, but they are not part of this forecast.
- **A shortcut, not a re-fit.** The jitter floor is added after the fit. A fit with per-eclipse errors inflated to
  σ_jit would be more rigorous, and it was not done.
- **Few timings.** Two to nine per system. For 5295 and 4715 one partial transit carries the excess; for 4717 and
  5560 the scatter is untested; for 4814 and 4575 it cannot be measured.
- **The estimator.** Dividing by n rather than n − 2 makes the inflation smaller (section 4).
- **Unconverged chains.** The parent flagged the MCMC tails of 2888 and 4717 as not converged; their σ_white comes
  from those draws.
- **Physics not modelled.** Apsidal motion or light-travel effects from a third body would show as timing drifts. A
  miss could be real physics, not a bad error bar.
- **Gaia DR3 priors; DR4 not used.** The fits use Gaia DR3 orbits as priors. Gaia DR4 (2 December 2026) was not
  used; the parent says it may change every ephemeris. A DR4-based re-derivation would be a separate record and
  would not change how this forecast is scored (section 2, rule 7).
- **Other parent caveats carry over.** QLP dilution is unverified for 2183 and 5605 (parent section 6), which affects
  depths more than times. The occultation depths of 4814, 4575 and 5605 rest on an assumed companion temperature.
- **No observing plan.** This record does not commit anyone to observe and does not assess visibility from the ground
  or TESS coverage in 2027.

## 6. What is new and what is not

- **Not new:** the systems, their eclipses and their ephemerides. Eight of the ten were reported as eclipsing before
  the parent record: six in SCI record 15182ea0, seven in Banyal et al. (Zenodo, 26 November 2026) and three in
  Wallner (Zenodo, 30 November 2026) (parent section 7). The parent published our ephemerides on 7 December 2026. The
  2027 times follow from them.
- **New:** the signed 2027 forecast with honest error bars, and the scoring rules fixed in advance. Only for 5605,
  with no earlier eclipse report found, is the forecast also the first constraining test of a system that others have
  not reported. Its two 2027 transits test the 205.24-d ephemeris fitted to its three TESS transits
  (9.98% deep, 10.2 h).
  The parent's search engine called 5605 "photometry-dependent" because an FFI cross-check failed; a skeptic agent
  judged it real (parent section 4.1).
- **Not compared:** Banyal et al. give their own ephemerides for seven of the ten. For 2153 their P and e differ from
  ours by 1.9-2.8σ (parent section 4.4). We did not compute 2027 times from their ephemerides, so we do not know
  whether the 2027 eclipses of 2153 would separate the two solutions.

## 7. Files

In this record (sha256 written by script):

| file | what it is | sha256 |
|---|---|---|
| `files/forecast_2027.csv` | the signed forecast: all 49 rows, with label, identifiers, eclipse, cycle, scored, class, BJD_TDB, geocentric UTC, σ, 3σ, 1σ and 3σ window start/end, σ_white, β, σ_jit, conservative σ, T14 and depth | `92eb40bab74fcd18138af00f2bacd8eff2f26feab67b7e6ccdd86ed30500f502` |
| `files/forecast_summary.json` | counts by class, the scored date range, the chance of a constraining miss if the errors are honest (by window and, as upper bounds, by system), and the five unscored rows | `ad82857115265f65568ccd38b3836030b4b5ff4a8bbac7443066a6e1ea1029d6` |
| `files/code/make_forecast.py` | builds the two files above and the README tables from the project's two CSV files (standard library only; paths as arguments) | `653b2afeead10a9354bf25c5e9271d48c27c2c7a731519a436529a12823cdf17` |
| `files/dof_sensitivity.json` | the n − 2 sensitivity of section 4 | `340977be41b091ed6f1d5ab4ab7645a9d5d508b81d967106b5481dce779ed889` |
| `files/code/dof_sensitivity.py` | computes it from `oc_residuals.csv` and `eclipses_2027_rederived.csv` (standard library only; paths as arguments) | `3301b38ddb2b4b00e10ef14b555bfd75b06ebe39d582438a1e01e3ddea65e287` |
| `files/project/eclipses_2027_rederived.csv` | the project's 49 predicted eclipses with white, inflated and conservative σ and class (unchanged copy) | `78d1c9933060a963b8348cc44eee2b1b30e89b7d5098524188b1debc0a1eadbf` |
| `files/project/per_system_inflation.csv` | the project's per-system χ²/n, β, σ_jit and O−C rms/max (unchanged copy; see section 4 on its 4715 note) | `773c22ab750420873d31cc9c5cb6340775ac39af48e8f656e05717d46461db82` |
| `files/project/oc_residuals.csv` | the project's 41 TESS timings: mid-time (BTJD), formal error, O−C about the stored best fit and about the posterior median, sector and light-curve product (unchanged copy) | `9f18657b8a3145668ad2fbb17f7c3bdd798bfa2b7d40f75ad46a35bfe0f23081` |
| `files/code/rederive_redacted.py` | the project's `rederive.py`, with one line changed: the absolute project path is replaced by the project root | `ca4f15287987280a6b53a2a64a27756bf86d5ae903a024a4feeb800ec140a445` |
| `files/project_files_sha256.csv` | every project file read for this record: relative path, sha256, bytes, role and whether shipped | `9e637aaa45833aab83cc1a6ec39cb7e0ffd6ded03c60397c522a58904feeb6cb` |
| `files/sciscape/agents.json` | the AI agents behind the analysis and this record, with the basis of each model statement | `9949157a0caae8b6faf3c5a693027ace612efd9b0559e52c2476675915c1996c` |

To rebuild: `python3 -I -B files/code/make_forecast.py files/project/eclipses_2027_rederived.csv
files/project/per_system_inflation.csv OUTDIR` and `python3 -I -B files/code/dof_sensitivity.py
files/project/oc_residuals.csv files/project/eclipses_2027_rederived.csv OUTDIR/dof_sensitivity.json`. The
re-derivation itself (`rederive_redacted.py`) needs the project's fit files, which are not shipped.

Not shipped: the project's note, its method note, the parent's 2027 list, the per-eclipse event table and the fit
files (posterior draws). They are listed by path and sha256 in `files/project_files_sha256.csv` (computed on
13 December 2026).

## 8. Data sources and provenance

- **Gaia DR3.** The parent's fits use Gaia DR3 non-single-star orbits as priors on P, e, ω and a/R1, and Gaia DR3
  primary radii and masses (parent section 3). Gaia data are CC BY-NC 3.0 IGO. As in the parent's section 9, no Gaia
  row, column or per-star value is shipped: the shipped tables hold Gaia DR3 and TIC identifiers and the project's own
  computed values only. The predicted times, errors, durations and depths come from the project's own fits. The fit
  files, which hold the Gaia priors, are not shipped. To re-fetch the Gaia inputs, send the parent's queries to the
  ESA Gaia TAP service (https://gea.esac.esa.int/tap-server/tap/sync), for example
  `SELECT * FROM gaiadr3.nss_two_body_orbit WHERE source_id IN (...)` with the ten source_ids in
  `files/forecast_2027.csv` (parent section 9).
- **TESS.** The 41 mid-times were measured by the project from TESS-SPOC and QLP light curves and its own FFI
  photometry (light-curve product in the `kind` column of `files/project/oc_residuals.csv`), all from MAST. Only the
  project's own measured times, errors and residuals are shipped, with TESS sector numbers.
- **TIC.** TIC identifiers come from TIC v8.2 at MAST.
- **No VSX, SIMBAD or VizieR values** are used or shipped.
- **Licence check of the shipped project files.** `oc_residuals.csv` holds identifiers, cycle numbers, our TESS
  mid-times, formal errors, residuals, sectors and product names. `eclipses_2027_rederived.csv` holds identifiers and
  our predicted times, errors, durations and depths. `per_system_inflation.csv` holds identifiers and our statistics.
  None holds a catalogue value.
- **Provenance.** The sha256 of every project file read are in `files/project_files_sha256.csv`. None of the files
  read is sealed or set aside.

## 9. Use of AI

- **Who did the work.** AI agents (Claude Code) did the fits (for the parent), the re-derivation of the errors, the
  reproduction, the checks and the writing of this record (`files/sciscape/agents.json`).
- **Checks.** The publishing hub's drafting agent re-ran the project's script and checked its statements (section 4).
  A separate adversarial check agent of the hub then recomputed, with its own code, β and σ_jit for 2153, 5295 and
  4715 from the shipped O−C residuals and formal errors, the 2027 σ of five systems from the parent's posterior draws,
  and the README tables against `files/forecast_2027.csv`; all agree (section 11 lists what it changed). Both are AI
  agents, not independent of the tools used for the analysis.
- **No person reviewed** the analysis or this record before publication.
- **Publication.** The publishing hub signs and publishes this record under the owner's standing authorization.

## 10. Acknowledgements and third-party sources

- **Gaia.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement."
  - Credit: ESA/Gaia/DPAC (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272;
    Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940). Non-single stars:
    Gaia Collaboration, Arenou et al. 2023, A&A 674, A34 (doi:10.1051/0004-6361/202243782).
  - Gaia data are under CC BY-NC 3.0 IGO. The hub licence notice
    sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544 gives the terms.
- **TESS and MAST.** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555."
  - Most MAST data are in the public domain and licensed under CC0 by NASA policy
    (https://archive.stsci.edu/publishing/data-use).
  - TESS: Ricker et al. (2015). SPOC: Jenkins et al. (2016). TESS-SPOC: Caldwell et al. (2020;
    doi:10.17909/t9-wpz1-8s54). QLP: Huang et al. (2020), https://archive.stsci.edu/hlsp/qlp. TIC: Stassun et al.
    (2019).
- **Earlier reports of these eclipses (cited, nothing copied).** SCI record
  sci:sha256:15182ea0df76962dbd29956ed9725ed2b31bc880db0b7632b68c08ee4c0e1a06; Banyal, Surya, Navaneeth & Banerjee
  (2026), Zenodo doi:10.5281/zenodo.24547891; Wallner (2026), Zenodo doi:10.5281/zenodo.24677051.
- **Software.** numpy and pandas (the project's script); the Python standard library (our two scripts). The parent's
  fits used batman (Kreidberg 2015), emcee (Foreman-Mackey et al. 2013) and astropy.

## 11. Change log

- 13 December 2026, from 01:50 UTC (draft, adversarial check): an AI check agent of the publishing hub recomputed β and σ_jit (2153, 5295, 4715), five systems' 2027 σ from the posterior draws and the README tables against the CSV with its own code (all agree), then changed: section 4 no longer calls `oc_residuals.csv` byte-identical to the script's per-system O−C files (same rows; 14 numbers differ in the last digit; the script does not write it); scoring rule 4 counts misses by system, since windows of one system are correlated, with Šidák bounds (any system at most 6.8%, two or more at most 0.20%; new keys in `files/forecast_summary.json` from an updated `make_forecast.py`, forecast table unchanged byte for byte), and the abstract says so; rule 1 explains the `scored` column and rule 2 how repeat measurements of one eclipse are combined; notes on 4715 under n − 2 and on 2888's zero residual; the Gaia DR4 and 5605 sentences reworded so they claim less; an agent added to `files/sciscape/agents.json`. Changed hashes are in section 7.
