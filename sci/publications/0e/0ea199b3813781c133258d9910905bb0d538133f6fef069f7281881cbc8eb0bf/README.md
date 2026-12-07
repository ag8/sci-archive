# Calibrated eclipse ephemerides for 489 of 495 clocks of 250 TESS 2+2 quadruple candidates at four epochs, 2015.0-2019.5: 68 % half-widths < 0.1 duration for both clocks at 2016.5 in 146 of 245 systems

> **What this is.** A catalogue of the project's own eclipse ephemerides for the 250 candidate 2+2 quadruple stars
> ("TGV" systems) of the TESS catalogues of Kostov et al. (K22, K24, K25). Each system has two eclipsing binaries,
> A and B, each with its own eclipse clock. For every clock we give a reference ephemeris, the predicted shift of the
> eclipse times (O-C) at 2015.0, 2016.5, 2018.0 and 2019.5, and calibrated 68.27 % and 95.45 % (1σ- and
> 2σ-equivalent) half-widths. The values come from a joint Gaussian-process (GP) model of both clocks, fitted to TESS
> eclipse times plus ASAS-SN and ZTF season anchors and Gaia DR3 anchors. The project froze the source table by sha256
> as an input of its Gaia DR4 test (pre-registration de487d9a). This record publishes a licence-cleaned copy of that
> table (Section 8 lists the changes), so the shipped file has a different sha256. The frozen file itself is not
> public, because it holds Gaia-derived and catalogue columns; its sha256 is in `files/input_provenance.csv`, and
> `files/build_catalogue.py` derives the shipped table from it. Readers cannot check the shipped values against the
> frozen sha256 directly.
>
> **Main result.** 489 of the 495 clocks have a model (6 have no timing data). At 2016.5, one of the four epochs
> sampled in the Gaia DR4 window (2014.6-2020.0), both clocks have a 68 % half-width below 0.1 eclipse duration in 146
> of the 245 two-clock systems, and in 117 at all four epochs. These are the model's predicted half-widths, not
> achieved timing: 83 of the 146 systems have at least one clock with no timing point before TESS (35: both clocks), so
> their 2016.5 values are extrapolations; and about a third of held-out pre-TESS and Gaia DR3 eclipse times (a fifth
> of all season-block hold-outs) miss by more than 0.1 duration. The errors have heavy tails (Student-t, ν = 1.99, a
> law with no finite variance): the 95.45 % half-width is 3.44 times the 68.27 % one, and 126 systems have both
> 95.45 % half-widths below 0.25 duration at 2016.5 (95 at all four epochs). Held-out Gaia DR3 eclipse times fall
> inside the nominal 68.27 / 95.45 / 99.73 % intervals 70.9 / 95.1 / 99.0 % of the time (103 anchors in 72 systems).
>
> **Main caveats.** This timing model (the project's `wp_ephem2` package) had no adversarial review, only a
> completeness critic, and the final versions of its two input packages were not reviewed again. The Gaia DR3
> hold-out is a consistency check, not an independent validation: the same 103 anchors sit in the calibration set,
> the Gaia-specific error factor was fitted with them, and V1 was not blind: its coverage was computed at every
> calibration iteration while the calibration form and the Gaia error factor (1.81, then 1.76) changed. Refitting the
> calibration without any Gaia anchor leaves the coverage unchanged; dropping the Gaia factor too gives
> 65.0 / 92.2 / 98.1 %. For 115 of the 489 modelled clocks both GP red-noise amplitudes sit at their lower bound, so
> the model there is a linear ephemeris. The injection test is not evidence for the calibration: s = 1.0 was adopted
> so that this test covers (at the fitted s = 0.85, 60.5 % of simulated points fall inside the 68.27 % interval), and
> its red noise comes from the model's own kernel. The outer-orbit table of the package is not included: it is
> indicative only and overconfident. The frozen per-transit DR4 eclipse predictions have not yet been tested on DR4
> photometry.
>
> **Kind of result.** A data product (a calibrated ephemeris catalogue), not a detection or a limit. Nothing here was
> pre-registered as a test; the table is a frozen input of pre-registration de487d9a.

## 1. Question

The project's Gaia DR4 test sorts each star's Gaia transits by the two eclipse clocks of a 2+2 system. It therefore
needs to know, for every transit between 2014.6 and 2020.0, whether pair A or pair B was in eclipse. Most of that
window lies before TESS began observing (July 2018), and 2+2 systems often show eclipse-timing variations from their
outer orbit. How well can the eclipse times of the 495 clocks be predicted inside the Gaia DR4 window, and are the stated
uncertainties honest?

Linear catalogue ephemerides are not good enough there. Extrapolated to BTJD 866 (the middle of the window, 2017.3),
the catalogue ephemerides miss the archival eclipse times by a median of 34.5 min over 194 clocks, and by more than
60 min for 54 (project archival-photometry report, `wp_archphot/REPORT.md`). The project's TESS-only calibrated
ephemerides (`wp_ephem`) gave both clocks a 68 % half-width below 0.1 duration at 2016.5 in only 26 systems.

## 2. Data

- **Targets.** The 250 TGV systems of K22, K24 and K25: 245 with two clocks and 5 with one (K24-TGV-148, K24-TGV-184,
  K24-TGV-198, K25-TGV-212, K25-TGV-215; the other clock has no catalogue period). 495 clocks in all.
- **TESS.** Eclipse times measured by the project from TESS sectors 1-109: 1436 sector light curves, from MAST products
  (SPOC 2-min, TESS-SPOC, QLP, GSFC-eleanor-lite, TGLC) for 224 systems and from TESScut aperture photometry for 26.
  As a check of these times: against 814 K25 eclipse times, our times differ by a median of -0.12 min (robust sigma
  2.29 min) (`wp_ephem/REPORT.md`). The model uses 4510 TESS sector normal points.
- **Archival anchors** (`wp_archphot`). ASAS-SN Sky Patrol (234 of 250 targets) and ZTF DR23 (147 of the 169 targets
  north of dec -31 deg) anchors are one eclipse-time shift per survey season. Gaia DR3 G-band epoch photometry
  (87 sources) gives one shift per clock over the DR3 span of about 1000 d (100 of the 103 anchors used; 3 cover half
  the span), placed at its information-weighted epoch (Section 3). Of 4621 anchors, 2881 are graded good. The model
  uses 2835 anchors (1607 ASAS-SN, 1125 ZTF, 103 Gaia DR3); 642 of them are earlier than TESS. ASAS-SN Sky Patrol
  times are read as geocentric JD: the light curves show no heliocentric correction, and UTC rather than TT is
  assumed, not shown. An empirical +4.17 min correction is added; it was calibrated mainly on g-band times and is also
  applied to V.
- **Gaia DR3 epoch photometry** enters only through the project's own derived eclipse times (103 anchors) and, in the
  flux-level check of Section 5, through G-band depths. No Gaia value is shipped.

## 3. Methods

All model steps were done by the project's `wp_ephem2` package on 2026-11-20 (work log 11:28-12:15 UTC), 12 days
before Gaia DR4 opened (2026-12-02, 11:00 UTC). The table (`wp_ephem2/out/ephem2.csv`) and the calibration
(`calibration.json`) have the sha256 listed for them in the de487d9a manifest (frozen 2026-11-22); we checked this
(`files/input_provenance.csv`). This record's additions (the V1 re-check, the counts marked as this record's own in
Section 5, and the columns `phs_basis`, `secondary_not_in_catalogue`, `found_dip_ge_primary`,
`t0_ref_off_catalogue_primary` and `hw95_*`) were computed on 2026-12-07, after DR4 opened, by
`files/build_catalogue.py`. The eight project files it reads were last modified on 2026-11-20. No DR4 data were read.

- **Timing model** (`src/ephem2_gp.py`). For each system, one GP over the O-C of both clocks:
  y = a_c + b_c E + cs_c[secondary] + o_survey + s_c g(t) + h_c(t) + noise.
  g is a shared Matern-3/2 term with s_A = +1 and s_B = -ρ (ρ > 0 is imposed, so ρ is not evidence of
  anti-correlation); h_c is independent red noise per clock; TESS gets a jitter term per clock. The linear terms and
  the ASAS-SN and ZTF offsets (priors N(0, 1.5) and N(0, 1.0) min) are marginalised. Hyper-parameters maximise the
  marginal likelihood with weak log-normal priors on the length scales and on ρ, within box bounds (amplitudes
  0.05-3000 min). Student-t (ν = 4) weights from leave-one-out residuals guard against outliers; 58 of 7345 points
  were rejected outright by a robust pre-screen.
- **Reference ephemeris** per clock: period P and epoch T0_ref from the project's TESS fit (`wp_ephem`). O-C values are
  relative to T0_ref + E P.
- **Secondary eclipses.** 348 clocks use the secondary phase fitted on TESS; 10 a candidate secondary found by the
  project's TESS full-phase search; 43 a phase set by a catalogue-based rule of `wp_archphot`, left blank in the table
  (29 by the near-circular rule: 26 catalogue phases within 0.02 of 0.5 and 3 phases of 0.5 assumed for a catalogue
  secondary listed without a phase; 8 listed values kept because the TESS fold was unclear (3) or unusable (5);
  2 K22 clocks mirrored by the K22 convention prior; 4 catalogue phases, or their mirror, chosen by an early- or
  all-sector TESS fold); 94 have no secondary.
- **Gaia DR3 anchors** are placed at the information-weighted epoch of their in-eclipse transits, and their errors are
  multiplied by 1.76, a factor fitted on season-block hold-outs.
- **Calibration** (`scripts/calibrate.py`). 2152 held-out points (V2: each season block that contains an anchor
  inside the DR4 window, held out with all its points) fix the error law:
  residual ~ Student-t(ν) × sqrt(s² sd_GP² + (k d)² + err²). Maximum likelihood gives ν = 1.99 and s = 0.85; the
  package adopts s = 1.0 because s = 0.85 under-covers in its injection test. The timing error of every prediction is
  then Student-t with ν = 1.99 and the GP predictive sd as scale. The frozen interval factors are the Student-t
  quantiles at 0.84134 and 0.97725, so the nominal intervals are the 68.27 / 95.45 / 99.73 % (1σ-, 2σ-,
  3σ-equivalent) intervals; we write "68 %" for the first.
- **Grades.** good if the 68 % half-width is below 0.1 eclipse duration at all four epochs, ok below 0.25, else poor.
  Duration is the 10 %-level width of the TESS primary-eclipse model.

## 4. Results

**Precision** (`files/catalogue_summary.json`, recomputed from the frozen table):

| quantity | value |
|---|---|
| clocks with a GP model / failed (no timing data) | 489 / 6 (K22-TGV-25 B, K22-TGV-30 B, K22-TGV-94 B, K24-TGV-118 B, K25-TGV-201 B, K25-TGV-232 B) |
| grades good / ok / poor / failed | 298 / 98 / 93 / 6 |
| median 68 % half-width at 2016.5 | clock A 10.3 min (0.046 duration), clock B 12.3 min (0.051 duration) |
| two-clock systems with both clocks 68 % < 0.1 duration | 146 of 245 at 2016.5; 117 at all four epochs |
| two-clock systems with both clocks 68 % < 0.2 duration | 183 at 2016.5; 167 at all four epochs |
| two-clock systems with both clocks 95.45 % < 0.25 duration | 126 at 2016.5; 95 at all four epochs |
| 95.45 % / 68.27 % half-width | 3.44 (Student-t, ν = 1.99); 99.73 % / 68.27 %: 14.7 |
| clocks with no anchor earlier than TESS | 233 of 495 (227 of the 489 modelled); their data start at BTJD 1325 (TESS, July 2018), so their predictions for 2015.0-2018.0 are extrapolations |
| of the 146 systems: with at least one clock that has no timing point before TESS | 83 (35: both clocks); 118 of their 292 clocks; 76 of the 292 have no anchor at all (TESS only) |
| GP clocks with both red-noise amplitudes at the 0.05-min lower bound (a linear ephemeris) | 115 of 489 (good 103, ok 7, poor 5); 90 of the 292 clocks of the 146 systems |

For a strict 95 % interval the factor is 3.27, and 129 systems (100 at all four epochs) have both half-widths below
0.25 duration.

**Coverage of held-out eclipse times** (`files/holdout_coverage.csv`; fraction inside the calibrated nominal 68.27 /
95.45 / 99.73 % intervals):

| test | n | inside 68.27 / 95.45 / 99.73 % | median abs. residual | held-out residual > 0.1 duration | independent of the calibration? |
|---|---|---|---|---|---|
| V2 season blocks (calibration set) | 2152 | 76.1 / 96.3 / 98.9 | 8.2 min | 20.6 % | no: fitted on it |
| V3 all pre-TESS data held out | 630 | 74.3 / 96.3 / 98.9 | 15.9 min | 33.8 % | no: all 630 points are also in V2 |
| V1 Gaia DR3 anchors held out (frozen) | 103 | 70.9 / 95.1 / 99.0 | 13.1 min | 35.9 % | no: the 103 anchors are in V2, and the Gaia factor 1.76 was fitted with them |
| V1, calibration refitted without any Gaia anchor (this record) | 103 | 70.9 / 95.1 / 99.0 | 13.1 min | 35.9 % | partly: the Gaia factor 1.76 is kept |
| V1, refitted without Gaia and without the Gaia factor (this record) | 103 | 65.0 / 92.2 / 98.1 | 13.1 min | 35.9 % | closer: no Gaia anchor in the error-law fit and no Gaia factor (same result with s = 1 or the refitted s = 0.87); but V1 coverage was computed at every calibration iteration (superseded snapshots `gp_v1`, `gp_v2`), and the Gaia anchor-epoch fix followed the earlier fitter's V1 failure (Section 5) |
| injection, DR4 epochs (simulated) | 960 | 66.9 / 94.2 / 99.6 | 12.5 min | 33.5 % | no: s = 1.0 was adopted so that it covers (Section 5) |

On held-out Gaia DR3 and pre-TESS times, 35.9 % and 33.8 % of the actual residuals exceed 0.1 eclipse duration. These
predictions were made without the held-out points, so they are less constrained than the catalogue values, which use
all the data; still, "below 0.1 duration" is a 68 % half-width, not a typical error.

Without the Gaia anchors the refit gives ν = 2.03 and s = 0.87 from 2049 points, close to the maximum-likelihood
values on the full V2 set (ν 1.99, s 0.85). So the error law itself does not lean on the Gaia anchors; the
Gaia-specific error factor does. With it the Gaia hold-out is at nominal coverage; without it all three intervals
are slightly too narrow (65.0 / 92.2 / 98.1 %). The V1 sample is small: 103 anchors in 102 clocks of 72 systems, with
30, 5 and 1 outside the three intervals. The binomial uncertainty at nominal coverage is about ±4.6 and ±2.1
percentage points at 68.27 and 95.45 %, and the 99.73 % figure rests on one anchor.

![Precision of the catalogue at 2016.5 and coverage of held-out eclipse times](files/fig_precision_coverage.png)

**How to use the table.** For clock c, the predicted time of primary eclipse in cycle E near epoch Y is
T0_ref + E P + oc_mean_min_Y / 1440 (days, BTJD = BJD_TDB - 2457000). Its uncertainty is Student-t with ν = 1.99
and scale hw68_min_Y / 1.3231; `hw68_*` and `hw95_*` give the 68.27 % and 95.45 % half-widths directly, in minutes
and in eclipse durations. Because ν = 1.99 is below 2, this error law has no finite variance: hw68 is not a Gaussian
sigma, and the 99.73 % half-width is about 14.7 times hw68. The table gives values only at the four epochs.
Interpolating between them is an approximation that we did not test. Secondary eclipses fall near
T0_ref + (E + phs) P plus the O-C; the model's fitted secondary-minus-primary offset is not in the table. "Primary"
means the eclipse at T0_ref. For 24 clocks (4 good, 3 ok, 15 poor, 2 failed) T0_ref lies more than 0.15 cycle from
the catalogue's primary (column `t0_ref_off_catalogue_primary`); there the clock's primary may be the catalogue's
secondary or the reference may have drifted. A good grade does not rule this out; check the column before relying on
"primary".

**TGV-62** (the lead target of the DR4 test). Both clocks are graded ok. Over the DR4 window the GP agrees with the
project's dedicated eccentric light-travel-time model of this system to 2.6 min (clock A) and 3.8 min (clock B) on
average, at most 7.8 and 10.9 min (`wp_ephem2/REPORT.md`). Both models fit the same timing data, so their agreement is
not an independent check. With the Gaia DR3 anchors held out, clock B misses its DR3 time by -37.7 min (calibrated
|z| 1.5), against a 2016.5 68 % half-width of 9.6 min; the project's dedicated model shows the same tension.

## 5. Controls and checks

- **Recount.** Every count taken from the package report is recomputed by `files/build_catalogue.py` from the frozen
  table and matches. The T0_ref-offset, `phs_basis`, strict-95 %, pre-TESS-anchor (per headline system) and
  lower-bound counts are this record's own. The completeness critic of 2026-11-20 had also recomputed 146 and 117.
- **Reproduction of the frozen V1 coverage.** Our re-check code reproduces the frozen V1 numbers exactly before
  refitting (`catalogue_summary.json`, `recheck_reproduces_frozen_V1`).
- **V1 was not blind.** Its coverage was computed at every calibration iteration while the calibration form and the
  Gaia error factor changed. A superseded snapshot (`out/gp_v1/calibration.json`) used a different error law, with a
  tail factor of 5 and a Gaia error factor of 1.81, and already reports V1 coverage; a second (`out/gp_v2/`) used
  Student-t with ν = 1.90 and the same Gaia error factor 1.76, and gave V1 69.9 / 95.1 / 99.0 %; the final
  calibration has ν = 1.99 and a Gaia factor of 1.76. The code comment that adopts s = 1.0 cites the V1 and V3
  coverage. The Gaia anchor-epoch fix was introduced after the package's earlier parametric fitter failed on V1
  (22-27 % of held-out Gaia anchors beyond 3 sigma).
- **Flux-level check on Gaia DR3 G transits** (package report and `validation_dr3_summary.csv`; not shipped). Over
  4639 DR3 transits of 85 systems, 624 show a real deep eclipse in G. With the Gaia anchors held out of the timing fit,
  the model predicts less than 1 % flux loss for 7.4 % of these (5.9 % with all data; the TESS-only ephemerides 11.5 %).
  The per-system median correlation of predicted and observed loss is 0.87 (0.94 with all data). False alarms are about
  the same as for TESS-only timing: of the transits that are flat in G (observed loss below the larger of 0.5 % and
  twice its error), the model predicts more than 3 % loss for 2.1 % with Gaia held out, 2.2 % with all data and
  2.2 % for the TESS-only ephemerides (0.4 % for the archival-photometry labels). This check holds the Gaia times out
  of the fit, but the G/TESS depth ratios of 63 clocks come from the same DR3 photometry, so it is not fully
  independent either. Of the 56 remaining misses with all data, 21 are depth errors, 19 eclipses that
  are not modelled, 7 timing, 9 other.
- **Survey offsets.** Stacked over systems, the ASAS-SN residual after the +4.17 min correction is -0.07 ± 0.35 min
  (180 systems) and ZTF -0.12 ± 0.28 min (98 systems). These are in-sample checks on the anchors the model was fitted
  to, not independent confirmations of the correction.
- **Injection test** (`scripts/injection.py`). 120 systems with their real sampling get simulated O-C curves: an
  eccentric shared light-travel-time orbit, Matern-3/2 red noise per clock, quadratics in 30 % of clocks, survey
  offsets, scaled noise and 6 % Student-t outliers. The package report says the test does not pass by construction
  because the model class differs from the truth. The completeness critic lists this test as passing by construction
  (GP-generated). The red noise is drawn from the model's own Matern-3/2 kernel (`scripts/injection.py`), and s = 1.0
  was adopted so that this test covers (package report). Its coverage (66.9 / 94.2 / 99.6 %) is therefore not
  evidence that the calibration is right.
- **Adversarial review.** None for this package. The TESS timing input (`wp_ephem`) and the archival anchors
  (`wp_archphot`) each had an AI reviewer agent on their first version. The second versions used here carry the fixes
  and regenerated all outputs (including the ASAS-SN time convention and the adopted secondary phases), but were not
  reviewed again as packages. Targeted AI checks on 2026-12-07 re-derived the TESS eclipse-time correlation counts
  from the wave-2 tables and confirmed the ASAS-SN geocentric reading, with the corrections in Section 2. An AI
  check of the project's results inventory (2026-12-07) found the V1 overlap with the calibration set and the V1
  visibility across calibration iterations; the re-check above and this section are our answer to it.
- **DR4.** A project progress page written after the DR4 release (update #367, 7 December 2026, 06:36 UTC) reports an
  informal first look at DR4 G photometry. Its analysis files exist only in a session scratch folder, outside the
  project archive. They measured each DR4 eclipse time against the catalogue linear ephemeris and scored 'direction'
  as agreement between the sign of that offset and the sign of this table's predicted offset from the same ephemeris
  (good- and ok-grade clocks with offsets above 3 sigma). The page itself does not say which prediction the shifts
  were measured against or how their direction was scored, and neither the page nor the analysis was reviewed, so we
  quote no number from it. The frozen per-transit predictions (`kappa_dr4`) remain untested.

## 6. Limitations

- One global calibration (one ν, one scale) for all clocks and surveys. It is slightly conservative in the core on
  real data and too light beyond 99.73 % (1.1 % of calibration points outside instead of 0.27 %).
- The Gaia DR3 hold-out is not an independent test (Sections 4 and 5). The real independent test, the frozen
  per-transit DR4 eclipse probabilities (`wp_ephem2/out/kappa_dr4/`, frozen in de487d9a), has not been run.
- 233 clocks (227 of the 489 modelled) have no anchor before TESS; their values before TESS (2015.0-2018.0) are
  extrapolations, checked only through the pre-TESS hold-out of systems that have such data.
- For 115 of the 489 modelled clocks, both GP red-noise amplitudes sit at their 0.05-min lower bound, so the model is a
  linear ephemeris and its uncertainty is the linear-parameter uncertainty scaled by the global Student-t. An outer
  orbit longer than the data would not show. In the pre-TESS hold-out, the same regime covers 75.0 / 94.4 / 99.2 %
  (124 points).
- K22-TGV-50 B: the shipped `phs` comes from a TESS fit that the archival fold contradicts. In the early TESS sectors,
  the ones closest to the Gaia window, the secondary was on the other side of phase 0.5 (apsidal motion, not
  modelled). Do not use `phs` for this clock inside the DR4 window.
- Not modelled: apsidal motion, A/B correlation of errors beyond the GP shared term, out-of-eclipse variability.
- The outer-orbit table of the package (`out/outer_orbits.csv`) and the parametric fit columns are left out: their
  posteriors are overconfident on hold-outs, several sit at grid edges, and they come from an older data version.
  `gp_rho` is the GP's shared-term ratio with ρ > 0 imposed; it says nothing about outer-orbit masses or inclinations.
- 32 clocks use or have a secondary eclipse that the catalogues do not list (`secondary_not_in_catalogue`). These are
  unvetted candidates. In 3 the found dip is at least as deep as the primary (K22-TGV-32 B, K22-TGV-44 B,
  K24-TGV-180 B), which may mean a blend with the other clock, swapped eclipses or a period alias.
- The secondary-phase column `phs` is relative to our T0_ref. It is not a statement about the catalogues' phase
  convention, which a separate record in preparation treats.
- A re-run with the frozen modules on 2026-12-07 (read-only, by an AI fact-check agent) reproduces the GP
  hyper-parameters and likelihoods of all 250 systems exactly. It also reproduces the table's O-C means and 68 %
  half-widths at the four epochs to 0.0005 min, and all 2885 held-out predictions (103 V1, 2152 V2, 630 V3) to
  0.005 min (scripts and logs with sha256 in Section 9). The GP module (`src/ephem2_gp.py`) was last edited at 11:56 UTC
  on 2026-11-20, while the final fit batch (started 11:55 UTC) was running. That batch had loaded the module before
  the edit (its worker processes are forked at start). The edit itself is not recorded, but the re-run above shows
  that it changes no output.
- Not included: the GP ephemerides of the 58 literature and secondary systems built by the project's `wp_newtargets`
  package; they had no review of their own.

## 7. What is new and what is not

The K22, K24 and K25 catalogues give linear TESS ephemerides for these systems. Published outer orbits exist for a
few of them: the project's files list Kolar et al. (2026) for K22-TGV-1 and K22-TGV-3 and Zasche et al. (2023,
arXiv:2306.10849) for K22-TGV-64. Other work combines TESS with survey photometry to time doubly eclipsing systems and
fit their outer orbits (e.g. Zasche et al. 2022, arXiv:2205.03934, a catalogue of TESS multiply eclipsing candidates,
not an outer-orbit study; 2023, arXiv:2306.10849; 2025, arXiv:2608.22935); we did not check which other systems of our
250 these papers cover. What this catalogue adds is a joint two-clock timing model with archival anchors, and
heavy-tailed uncertainties checked for consistency on hold-outs that overlap the calibration set, at four epochs of
the Gaia DR4 window. The project's prior-art scans covered the two-clock astrometry method, not ephemeris catalogues.
We did not search the literature systematically for other refined ephemerides of these systems (for example TESS
eclipsing-binary catalogues or single-system papers), so novelty is not established. GP eclipse-event predictions
for 8 of these systems are already public in de487d9a (`files/v1.6/addendum_A1/ephem_A1_events.csv`).

Related records: the pre-registration sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5
froze these ephemerides, and its published Correction 1
(sci:sha256:699bbb2270be50ca7903e2e3348fc223c2e147bce424bb3de84b2ac2262a0755) corrects its novelty statements; the
interim status note sci:sha256:8338056e033326783b39e5087a1039a0154f1f37807c24887ecbd22799ee2217 and the
first-version record sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2 report earlier
outputs of the same frozen DR4 pipeline; the full-list result
sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682 used them (its 5 NO-DATA targets, "no
ephemeris", are the 5 single-clock systems above, and the 7 targets of its problem (c) whose clock-B fit failed
include the 6 failed clocks of this table; the seventh, Z24-J1716+2736, is not a TGV system), and so does its
addendum sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d. Separate records in
preparation describe the program that reads these ephemerides through the project's ephemeris module, a ZTF-only
two-clock census of other systems, and the catalogues' secondary-phase convention.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/tgv_ephemerides.csv` | The catalogue: one row per clock (495). Identifiers and the project's own fitted values only. | `1729653bb4f7cf861d1906369c60bce063344e09a13fc54c7d24dfafa09b9913` |
| `files/catalogue_summary.json` | Every count and median of Section 4, the blanking counts, the V1 sample size and the re-check fit, as computed by the build script. | `2bbf456b3a04ee5c2a6e77a59743f0e7a3aadc7f031476e04eba8d6078f593a1` |
| `files/holdout_coverage.csv` | Coverage of held-out eclipse times (columns `pit68`, `pit95`, `pit997` are the fractions inside the 68.27, 95.45 and 99.73 % intervals) and the fraction of residuals above 0.1 duration: the frozen sets, the injection test and this record's V1 re-check. | `3b1d663d9350acc6dfd9748d037a85d8012ce10050437259cd92445a85def675` |
| `files/fig_precision_coverage.png` | The figure above. | `420a15429cb85eaad09a25c2f3957e8be5a25c567316122d70b9a1255c26f5df` |
| `files/input_provenance.csv` | The project files behind this record, with sha256 and whether each matches the de487d9a manifest; the raw catalogue files; the Gaia DR3 DataLink responses with their request times. | `ad36b4c2691868342bff2327cd31ea9684219804171d0a4b4437c288e880b0d9` |
| `files/build_catalogue.py` | Builds the first three files from the project's files (paths are arguments). Written for this record; nothing redacted. | `dc6c3305db59eabd97d14b74d25ded9ceb11c87f7cbf9d2f70e22ab3b8699793` |
| `files/make_figure.py` | Makes the figure from the shipped tables. Written for this record. | `07ac24697401ec974f1781938f7471782935ce462fc045df4d75671f05431e70` |
| `files/hash_inputs.py` | Makes `input_provenance.csv`. Written for this record. | `5725406e7d967e09bcd410ccb392ed8fb5eabe476f3b5b979bd42787f49acb48` |

**Columns of `tgv_ephemerides.csv`.**

- `source_id` (Gaia DR3 source identifier), `sys_id` (catalogue and TGV number), `tic` (TESS Input Catalog number),
  `clock` (A or B, as in the catalogue).
- `P` [d], `T0_ref` [BTJD]: reference ephemeris from the project's TESS fit. `P_basis` says where P comes from; for 4
  clocks whose ephemeris was not refined on TESS the period is the catalogue value and is left blank. `Emid`: cycle
  number at BTJD 1500 (used to centre the linear term).
- `phs`: secondary phase relative to T0_ref. `phs_basis`: own TESS fit, own TESS full-phase search, none, or one of the
  catalogue-based rules of Section 3; in the last case (43 clocks) the value is left blank and the text names the
  rule. "Own TESS fit (differs from the archival-photometry fold)" marks 28 clocks whose TESS-fitted phase disagrees
  with the phase `wp_archphot` adopted (see the package reports; K22-TGV-50 B in Section 6). "By the K22 convention
  prior" means the phase was set by the assumption that K22 lists 1 - phase, not by a TESS fold.
  `secondary_not_in_catalogue`, `found_dip_ge_primary`: see Section 6. `t0_ref_off_catalogue_primary`: see Section 4.
- `prim_depth_tess`, `sec_depth_tess` (fractional TESS depths), `dur_min` (10 %-level primary duration, min).
- `model` (GP or failed), `grade` (Section 3), `flags` (`no_pre_TESS_anchor`, `secondary_phase_from_archphot`,
  `failed`), `quality_wp_ephem` (grade of the TESS-only ephemeris).
- `n_points`, `n_tess`, `n_anchor`, `n_anchor_pre_tess`, `n_gaia_anchor`, `n_asassn`, `n_ztf`; `t_first`, `t_last`
  [BTJD]: timing data used.
- For Y in 2015.0, 2016.5, 2018.0, 2019.5: `oc_mean_min_Y` (mean predicted O-C, min), `hw68_min_Y`, `hw68_dur_Y`
  (68.27 % half-width in min and in durations; the frozen `sigma_t_*` columns renamed), `hw95_min_Y`, `hw95_dur_Y`
  (95.45 % half-width = 68.27 % half-width × 3.437, from the frozen Student-t quantiles 0.97725 and 0.84134).
- GP hyper-parameters: `gp_sg` and `gp_sh` (amplitudes of the shared and per-clock terms, min; lower bound 0.05),
  `gp_ell` and `gp_ellh` (their length scales, d), `gp_rho` (shared-term ratio, bounded 0.25-4), `gp_jitA`, `gp_jitB`
  (TESS jitter, min).
- Validation: `val_gaia_n`, `val_gaia_zcal_maxabs`, `val_gaia_res_min` (Gaia DR3 anchors of this clock held out:
  number, largest calibrated |z|, residual in min); `val_block_n`, `val_block_frac_pit_out95`,
  `val_block_med_abs_res_min` (season-block hold-outs).
- `blanked_catalogue_values`: cells left blank because they equal a catalogue value or are set by a catalogue-based
  rule.

Changes from the frozen `ephem2.csv`: the three G/TESS depth-ratio columns (derived from Gaia DR3 photometry) and the
two parametric outer-orbit columns are dropped; the `G_ratio_population_prior` flag is removed with them; the
`sec_source` column is replaced by `phs_basis` (reworded); cells are left blank (P 4, T0_ref 1, the two depths 1 each,
all catalogue-valued; phs 43: 40 equal to a catalogue phase, its mirror or the phase of the K25 secondary time, and
3 are the 0.5 assumed by the near-circular rule); the columns `P_basis`, `phs_basis`, `secondary_not_in_catalogue`,
`found_dip_ge_primary`, `t0_ref_off_catalogue_primary`, `hw95_*` and `blanked_catalogue_values` are added. Every other
value is copied unchanged (apart from one '-0' written as '0' in `Emid`).

The project's own code (`wp_ephem2/src`, `scripts`) is not shipped: it reads private absolute paths. Its sha256 are in
`files/input_provenance.csv`; the three `src` modules match the de487d9a manifest.

## 9. Data sources and provenance

- Project inputs: `files/input_provenance.csv` lists each project file read, with sha256. The frozen table, the
  calibration, the injection summary, the three model modules and the parsed catalogue table match the per-file
  entries of the de487d9a manifest.
- Gaia DR3 epoch photometry (CC BY-NC 3.0 IGO; not shipped): fetched by the project through the Gaia archive's DataLink
  service with astroquery on 2026-11-20, requests between 08:20 and 08:51 UTC, for 87 sources (`DATAMODEL_STANDARD`
  and `DATAMODEL_GAIA`). The nine DataLink responses and their sha256 are in `files/input_provenance.csv`. To re-fetch,
  request EPOCH_PHOTOMETRY through DataLink for the DR3 `source_id` values in the table.
- Kostov et al. catalogues (not shipped; K22 and K25 from the journals' machine-readable tables, K24 from VizieR
  J/MNRAS/527/3995 via its CfA mirror), parsed into the project's `data/catalogs/targets_master.csv` (sha256 in
  `files/input_provenance.csv`):
  - K22 machine-readable Table 1 (`apjsac5458t1_mrt.txt` per its header), saved by the project on 2026-11-20 (file
    time 07:54 UTC); sha256 01ba0b1a760858954a37bee02eb26ba6bb5ce36c37f5088cafbcad167523aef0. Re-fetch from the
    journal's online table for doi:10.3847/1538-4365/ac5458.
  - K24 tables `targets` and `bincomp` of VizieR J/MNRAS/527/3995, from the CfA mirror, query time
    2026-11-20T07:57:37; requests
    `https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=J/MNRAS/527/3995/targets&-out.all&-out.max=unlimited` and
    the same with `bincomp`; sha256 21df482df16e02fdd0ff7c36cd2fde4b572411a64a6550caaa6ae0180b9ebc91 (targets) and
    d4ae3e297776369609509dacec3174f16626e438ec823bd98644dc9bd0593f34 (bincomp).
  - K25 machine-readable Table 2 (`ajae1b8at2_mrt.txt` per its header), saved by the project on 2026-11-20 (file time
    07:54 UTC); sha256 d83846c5b5730e781cfd25bee44d4cbc1673e8dfea79eba9401abbb5fec25dfb. Re-fetch from the journal's
    online table for doi:10.3847/1538-3881/ae1b8a.
- TESS light curves (public at MAST), ASAS-SN Sky Patrol and ZTF DR23 light curves: not shipped; re-fetchable by TIC
  number and position.
- Regeneration check of Section 6 (project files of the 2026-12-07 fact-check, not shipped; the scripts import the
  frozen `wp_ephem2/src` modules and read the package outputs), under
  `docs/notes/g2_factcheck_20261207/evidence/g2chk.QGmk/`:
  - `code/regen_gp.py` (refits all 250 systems): 49e4a4828a3fca5a66f330368efcff630fac61a17b4544b0930d51bc624c4b65;
    its log `regen_all.log` (250 lines, each "max rel diff 0"):
    492feca911d1529fef6328f6c885feeea8238ae7c0519604df45bf074935c217.
  - `code/regen_pred.py` (O-C means and half-widths of the 489 GP clocks, and the 103 V1 predictions):
    630262253a613f021d6e2f4dd46faec4b6ef87c81d63232e1bf9106366d84e7d; its log `regen_pred.log`:
    0a59e7093f98bda62687d2ffbc050f313dfef11d9c8963c50d97c440bfb22564.
  - `code/regen_v23b.py` (the 2152 V2 and 630 V3 hold-out predictions):
    13b9dc98fe289220239cef95c6d6950c4f33989ffdcad9d2ea4ba66becc1d3af; its log `regen_v23b.log`:
    29805a485021ec3d7f2b773b08a4ab84e439f97aaf8a395c7b43f183c2f27af6.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the TESS eclipse timing and the archival anchors (two work-package
agents, each checked by a separate AI reviewer agent before its final wave-2 revision, which was not re-reviewed), the
GP model, calibration and tests (a further work-package agent; no adversarial review), a completeness critic (an AI
agent that recomputed the headline counts), an AI check of the results inventory, and this record (a drafting agent
that recounted the table, ran the V1 re-check, made the figure and wrote the text; two AI review agents then checked
the draft, one of them recomputing the V1 re-check, and a further AI agent applied their findings and the additions
of this version). Targeted AI checks of two input packages (Section 5) and an independent AI fact-check of this draft
followed on 2026-12-07; the fact-check agent also re-ran the frozen modules (Section 6), and a further AI agent
applied its fixes. No person reviewed this record before publication. The publishing hub signs and publishes it under
the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work uses data from the TESS mission, public at the Mikulski Archive for Space Telescopes (MAST). NASA's Science
Mission Directorate funds the TESS mission. The light curves include MAST high-level science products (QLP,
TESS-SPOC, GSFC-eleanor-lite, TGLC); their terms and requested citations are on their MAST high-level science product
pages. MAST's data-use terms are at https://archive.stsci.edu/publishing/data-use.

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
processed by the Gaia Data Processing and Analysis Consortium (DPAC,
https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1,
doi:10.1051/0004-6361/201629272) and the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674,
A1, doi:10.1051/0004-6361/202243940). Gaia data are under CC BY-NC 3.0 IGO
(https://www.cosmos.esa.int/web/gaia-users/license); this record ships no Gaia archive value, only DR3 source
identifiers and values the project computed. The providers' terms are in the hub licence notice
sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

The ZTF values are based on observations obtained with the Samuel Oschin Telescope 48-inch and the 60-inch Telescope
at the Palomar Observatory as part of the Zwicky Transient Facility project (Bellm et al. 2019, PASP 131, 018002,
doi:10.1088/1538-3873/aaecbe; Masci et al. 2019, PASP 131, 018003, doi:10.1088/1538-3873/aae8ac). This research has
made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics and Space
Administration and operated by the California Institute of Technology. IRSA's terms:
https://irsa.ipac.caltech.edu/data_use_terms.html. ZTF asks users of its public data releases to give the full
acknowledgement, including its funders and partners, stated with each release at IRSA; we did not verify its current
wording, so it is not reproduced here.

ASAS-SN: the All-Sky Automated Survey for Supernovae, light curves from ASAS-SN Sky Patrol
(https://asas-sn.ifa.hawaii.edu/skypatrol). No earlier record gives its acknowledgement text; we cite Shappee et al.
2014 (ApJ 788, 48, doi:10.1088/0004-637X/788/1/48), Kochanek et al. 2017 (PASP 129, 104502,
doi:10.1088/1538-3873/aa80d9) and Hart et al. 2023 (arXiv:2304.03791). No ASAS-SN data are shipped.

This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier).
The original description of the VizieR service was published in 2000, A&AS 143, 23. (We used its CfA mirror, for the
K24 tables.)

Catalogues: Kostov et al. 2022, ApJS 259, 66 (doi:10.3847/1538-4365/ac5458); Kostov et al. 2024, MNRAS 527, 3995
(doi:10.1093/mnras/stad2947); Kostov et al. 2025, arXiv:2510.27470 (the journal table used is from its AJ 171
version, doi:10.3847/1538-3881/ae1b8a; we keep the project's label K25). Their tables keep their publishers' terms; no
row or column of them is shipped. Outer orbits and related timing work mentioned in Section 7: Kolar et al. 2026,
MNRAS 547, stag417, doi:10.1093/mnras/stag417 ("Study of doubly eclipsing quadruples - I. Methodology and results
for 10 Northern sky systems");
Zasche et al. 2022, A&A 664, A96 (arXiv:2205.03934); Zasche et al. 2023, arXiv:2306.10849
(doi:10.1051/0004-6361/202346848); Zasche et al. 2025, A&A 702, A234 (arXiv:2608.22935).
