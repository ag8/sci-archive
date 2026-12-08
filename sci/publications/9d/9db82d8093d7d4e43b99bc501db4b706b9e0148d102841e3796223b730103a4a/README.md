# EXPLORATORY Gaia DR4 X2, X4, X7: 4 of 25 pass the frozen two-clock rule; post hoc 1 robust (ASASSN-V J113426.06-632004.8, raw 37.5 mas), 3 fragile; unconfirmed outside Gaia; X2, X7 limits uncalibrated

> **What this is.** The first report of the outputs of three exploratory runners of the project's Gaia DR4 two-clock
> analysis, X2, X4 and X7, labelled "EXPLORATORY (not confirmatory)" as in every entry of the project's output file.
> They ran in the project's stage 09 on 7 December 2026, on a copy of the release run's inputs. The pre-registration
> (de487d9a, Sec. 8.10) listed them before DR4 as exploratory, non-confirmatory items. None was pre-registered as a
> test, and none of their thresholds may be quoted as a test. Four published records (a6fa2ef8, 72c16f98, 22930c6b,
> 11a38612) say that these outputs are not reported there; 22930c6b says the X7 outcome "will be reported
> separately". This record reports them, late against the plan's first-version deadline (Section 3.1). It was
> updated on 8 December 2026 with the project's post hoc checks (Sections 4.2 and 4.3).
>
> **Main results.**
> - **X4** (frozen two-clock fits of the 25 secondary two-clock systems, which the pre-registration calls hunt
>   candidates): **4 of the 25 pass the frozen detection rule**; 23 were fitted, and 2 have failed clock-B
>   ephemerides and no fit. The four: ASASSN-V J113426.06-632004.8 (Gaia DR3 5333635837267771264, S/N 22.71,
>   |Delta| 37.47 mas), TIC 384707815 (8.69), V674 Pup (6.78) and EPIC 212302722 = Gaia DR3 3604289756839555712
>   (6.58), the headline new 2+2 candidate of 72c16f98. 72c16f98's other new candidate, Gaia DR3
>   4597062243198259968, is not detected (S/N 2.07).
> - **One robust, three fragile** (the project's post hoc deep dive of 7 December; Section 4.2). A partial
>   independent recomputation (static fit, orbit model at the stored best grid point, calibrated covariance from the
>   stored parts, and the rule) and a bit-identical frozen-code refit reproduce all four. **J113426** keeps its signal in every data
>   split tried, and its two per-clock shifts point in opposite directions, as two light centres in two places would
>   give; it passes the rule only through the orbit mode's version of the wobble check. **TIC 384707815** (Delta
>   changes with time, drift flag; per-clock shifts not opposite), **V674 Pup** (Delta vanishes when each clock is
>   fitted on separate data; drift and gate/window flags) and **EPIC 212302722** (below) are fragile. Three of the four (all but
>   EPIC 212302722) are published 2+2 candidates (Zasche, Henzl and Mašek 2022), none with a published resolution
>   of the two pairs. **Nothing is claimed beyond Gaia until resolved imaging.** The project's post hoc prediction for
>   J113426: a speckle companion about 0.45 mag fainter at PA about 283 deg (about 103 deg and about 0.6 mag fainter
>   under the Multiple Star Catalog's opposite light split), at about 37 ± 6 mas on the raw scale (larger if the
>   project's amplitude scale applies).
> - **EPIC 212302722 is the weakest of the four.** About 69 % of its clock-A in-eclipse information sits on CCD
>   observations that Gaia's own solution (AGIS) rejected; its 4 deepest clock-A transits outside an early window that
>   AGIS rejects for every source were rejected whole; and R1, the AGIS robustness fit that the plan registers for the
>   binding analysis's claims (not for X4), was not carried out for it. A post hoc static fit on AGIS-accepted CCDs
>   alone keeps a signal, but post hoc fits of each half of the mission alone (formal S/N 5.9 and 2.6) give Delta at
>   very different angles; the frozen time-split test does not flag it (p = 0.10).
> - **X2** (single-clock fits of the hosts of two TESS objects of interest): TOI-319.01 S/N 0.31, 95 % limit
>   55.05 mas; TOI-2203.01 S/N 1.44, 95 % limit 84.66 mas. TOI-2203.01's fitted shift D, (+36.76, -8.44) mas with
>   errors of 21-27 mas per axis, agrees with X4's Delta of J113426 to 0.37 mas; the project's post hoc check
>   (7 December) found chance, not a processing error, and the D is noise (Section 4.3).
> - **X7** (single-clock fits of three "strictly dark" watch-list eclipsing binaries): S/N 0.41-0.60, 95 % limits
>   2.92-3.48 mas.
> - **X3** searched 0 sources (its stage-09 step only exercises the search code); it is not a result.
>
> **Main caveats.** **The X2 and X7 errors are the formal fit errors multiplied by 1.2, with no scramble
> calibration.** That calibration can only enlarge errors, so their limits are optimistic and their S/N values are
> upper bounds. In X4, "detected" is the frozen rule's label in an exploratory run, not the outcome of a registered
> test. A detection says that the light centres that follow the two eclipse clocks are offset from each other; it
> does not show that a system is bound, and the flags leave open instrumental causes. Sizes are raw: the amplitude
> scale is not calibrated. The project's post hoc deep dive covered the four X4 detections and two near-threshold
> systems; apart from the TOI-2203.01 recheck (rerun, swap and drop-one-transit tests, chance estimate) and the
> auditor's rerun of the X2 fits (Section 4.3), no adversarial check of the X2 and X7 outputs or of the other X4 rows
> has been reported.
>
> **Kind of result.** Exploratory: four detections under a frozen rule (one robust in post hoc checks, three
> fragile), upper limits and nulls.

Written on 7 December 2026, and updated on 8 December 2026, by AI agents (Claude Code) of the publishing hub, from
the project's output files, logs, code, answers and post hoc reports. Paths below are relative to the project's root
folder.

**Terms.** *Clock*: the eclipse timetable of one eclipsing binary. *kappa*: the fraction of light lost at a given
time. *D*: the shift of the light centre per unit kappa. In a two-clock system, *Delta* = D_A - D_B is the sky vector
from pair A's light centre to pair B's. *S/N*: signal-to-noise ratio of a shift vector against zero. *AGIS*: Gaia's
astrometric solution. *AF CCD*: one astrometric-field CCD observation. *mas*: milliarcsecond. *t_ref*: the epoch, in
years from J2017.5, at which an orbit-mode Delta is given. *UWE*: unit-weight error (square root of chi-square per
degree of freedom) of the out-of-eclipse residuals, the quantity of the wobble check (limit 1.2). *Plan l.N*: line N
of the project's pre-registration text (`prereg/PREREGISTRATION.md`, frozen in de487d9a).

## 1. Question

Stage 09 of the project's release plan runs the registered secondary tests and a list of exploratory runners. What
did the exploratory runners X2, X4 and X7 find in Gaia DR4 epoch astrometry, and how should the published records
that point to them read their outputs?

## 2. Data

- **Gaia DR4 epoch astrometry and epoch photometry** of 33 sources, fetched by stage 09 from the Gaia archive
  (schema `gaiadr4`, DataLink retrieval types `EPOCH_ASTROMETRY` and `EPOCH_PHOTOMETRY`) on 7 December 2026, from
  10:00:03 to 10:38:39 UTC (start and exit lines of the stage's fetch log, exit 0); the fetch summary was last
  written at 10:38:38 UTC. DR3 identifiers were mapped to DR4 through `gaiadr4.dr3_neighbourhood`. Three of the 33
  DR4 identifiers differ from the DR3 ones; two of them are used here (KIC 3832716 and the host of TOI-319.01). In the
  project's map, 4 of the 33 DR3 sources have two DR4 candidates: KIC 3832716 (Section 4.1), V994 Her (X4), the X7
  target DR3 4476037933179174144, and KIC 7622486 (DR3 2078033034695576832, the target of the registered test H5b,
  which this record does not report). For KIC 3832716 the X4 row may be a fit to one of two DR4 sources (Section
  4.1). V994 Her has a bright companion about an arcsecond away, and the frozen target table's verifier note rates
  contamination of its DR4 data by that companion as plausible, with a size that needs the project's image model; so
  its X4 row (limit 16.38 mas) may describe a blend, or one of two DR4 sources, rather than the two eclipsing
  pairs alone. This record did not check whether the V994 Her and X7 fits are affected. V0545 Hya's match is the only one
  of the 33 flagged "nearest" rather than "probable_match". The epoch-astrometry files were split with the project's
  byte-preserving splitter (declared deviation R-1; integrity check "ok" in the operations log).
- **Gaia DR3 values inside the inputs.** The Kepler prior of the X4 orbit mode uses each system's DR3 parallax, read
  from the X4 input table (`--targets-master`, `wp_newtargets/secondary/out/supp_all_master_format.csv`; `cli.py`). Gaia DR3 `vari_eclipsing_binary` periods set
  clock A of the six VIM and EB x NSS systems and enter the ephemerides of the three X7 systems. DR3 timing anchors
  enter the other ephemerides.
- **Eclipse ephemerides (the clocks)** come from the project's frozen modules (`ephem_v14.py`; module header). For
  the secondary systems this is a timing model fitted before DR4 to TESS light curves and ASAS-SN, ZTF and Gaia DR3
  timing anchors (plus Kepler 2009-2013 quarter anchors for KIC 4247791 and KIC 3832716), for 30 of the 31
  secondary systems, and the Gaia DR3 eclipsing-binary model with an uncalibrated 5-minute timing floor for DR3
  4476037933179174144. The starting ephemerides, per the `ephem_source` column of the X4 input table: TESS
  box-least-squares (BLS) periods for the 16 bright-catalogue systems; DR3 eclipsing-binary periods for clock A and
  TESS for clock B for the six VIM and EB x NSS systems; Kepler for the two KIC systems; the project's literature ephemerides plus TESS for
  V994 Her; for X2, the periods and epochs of the ExoFOP TOI table (through the transit-clock lane's target list),
  refined on TESS; for X7, Gaia DR3 `vari_eclipsing_binary` plus TESS for two systems, and for DR3
  4476037933179174144, which has no TESS light curve, the DR3 eclipsing-binary model alone (Mowlavi et al. 2023),
  although the `ephem_source` column says "+ TESS" for all three (that column is not shipped; this record quotes it
  and does not alter it). The fits read kappa from these ephemerides;
  X4 also uses the DR4 epoch photometry (`kappa_source` "photometry+ephemeris" in every fitted row).
- **Systems.**
  - X4: the 25 secondary two-clock systems of `wp_newtargets/out/targets_secondary.csv`: 16 from the bright-catalogue
    hunt (tier A in 72c16f98), the 6 VIM and EB x NSS hunt systems of 72c16f98, KIC 4247791 (Kepler and catalogue
    lanes), KIC 3832716 (Kepler lane) and V994 Her (Hipparcos lane). V994 Her is also a control of the binding run
    (LIT-V994Her, a non-decisive control of test family T4, fitted there separately; 63d50686 lists it as dropped by
    the T5 rule); the X4 row is a second, exploratory DR4 fit with the secondary ephemerides.
  - X2: the hosts of TOI-319.01 (Gaia DR3 6526627531298399360 = DR4 6526627531293499136) and TOI-2203.01 (Gaia DR3
    6461805720199585664). The transit-clock lane's report lists their ExoFOP status as "APC, 'retired as BEB due to
    chromaticity'" and "APC/SB2".
  - X7: Gaia DR3 3448175740107527808, 4476037933179174144 and 4503315407915781120, the three "strictly dark"
    eclipsing binaries with useful DR4 power of 22930c6b (Sec. 4.2 there) and of the pre-registration's X7 row.
- Names come from the project's target table. Its names and lanes were read by script; for the text, the verifier
  notes of TOI-319.01 (Section 4.3) and V994 Her (above), the analysis notes of the two TOI rows (Section 3.3) and
  the ephemeris columns of the X7 rows (above) were also read.

## 3. Methods

### 3.1 Status, freeze and reporting

The pre-registration (de487d9a; timestamped 2026-12-02 08:58:21 UTC, before DR4 opened at 11:00 UTC that day, its
T0) lists the runners in Sec. 8.10: "Nothing about them is confirmatory: no threshold below may be quoted as a test,
and their results are labelled exploratory wherever they appear" (plan l.1014). The code was frozen earlier, in the
project's manifest, whose own creation stamp is 2026-11-22 14:51:14 UTC; the manifest's sha256 is published in
de487d9a. For this record, the sha256 of 32 frozen files was computed and compared with the manifest: the runner
scripts, the ephemeris modules, the target inputs and all 24 modules of the twoclock package. All match
(`files/project_files_sha256.csv`). Other frozen modules that these load (for example the wp_ephem2 timing model
and the wp_lsf image model) are covered by the project's own freeze check after stage 09 (10:53:55 UTC), which
reported "4368 frozen files, 0 deviation(s)". So the code, the rules and the system lists were fixed before the DR4 data; what is reported
as interesting here was chosen after the data were seen.

Stage 09 ran on a copy of the release run's inputs (`release/runs/release_s09copy`), from 10:00:02 to 10:53:55 UTC;
the operations log reports the 10 checked binding outputs "unchanged" ("binding10: unchanged"). The plan names the binding run's folder for the stage-09
outputs (plan l.1044: `release/runs/release/secondary_eval/`; plan l.1014: `<run>/secondary_eval/exploratory/X*/`).
Running on a copy kept every write out of the binding run, as a6fa2ef8 discloses. In the copy run the per-runner
folders `secondary_eval/exploratory/X1` to `X7` hold no result (only an empty file under X3); the X2 and X7 results
are in `exploratory.json`, and its X4 entry points to the fit step's batch file.

The plan counts the per-step JSON files of stage 09 among the outputs "Reported regardless of outcome, within T0 +
72 h for a first version and T0 + 14 d for completion" (plan l.1046 and l.1058, item 7), with "No selective
reporting" (plan l.1060). Stage 09 ran only on 7 December, after the first-version deadline (5 December, 11:00 UTC)
had passed, so that deadline was missed. This record is the report of X2, X4 and X7, within the completion deadline
of 16 December 2026, 11:00 UTC. The registered secondary tests of the same stage are reported in a6fa2ef8 and are
not repeated here.

### 3.2 X4: frozen two-clock fits

Stage step `fits_secondary` ran the frozen `twoclock batch` with its release defaults on the 25 systems (300 phase
scrambles, 200 ephemeris Monte Carlo draws, all null tests; the default observation selection `own`). The model
writes each along-scan position as the frozen astrometric model (by default five parameters plus a constrained colour
term, with per-field-of-view image nuisance terms) plus kappa_A (D_A . u) + kappa_B (D_B . u). Delta = D_A - D_B =
R_B - R_A (`model.py`), the vector from pair A to pair B, independent of the light ratio. The headline mode is
`orbit` for all 23 fitted systems: Delta follows a Keplerian orbit with a prior and is reported at t_ref, the
kappa^2-weighted mean epoch of the in-eclipse observations (`outer.py`).

- **S/N** is the square root of the Wald chi-square of Delta against zero with the calibrated covariance
  C_cal = (s^2 C_formal + C_ephemMC) x f^2, plus, for a headline with S/N >= 3, an LSF-response systematic
  covariance C_LSF, after which S/N and the rule are re-evaluated and a detection must pass both before and after
  (`calibrate` and the LSF response step in `pipeline.py`). Here s = max(1, spread of the signal-subtracted phase
  scrambles) is the empirical error scale, C_ephemMC the ephemeris Monte Carlo covariance and
  f the pre-declared systematic inflation of the orbit and drift modes (`COV_INFLATION`): 1.2, raised to 1.6 when the
  orbit period median is below 3 yr and to 1.8 when |Delta| exceeds 30 mas. In this batch 13 fitted rows have
  f = 1.2, 6 have 1.6 and 4 have 1.8 (ASASSN-V J113426.06-632004.8 among them; the other three detections have 1.2).
- **Detection rule** (`DETECTION_RULE` in `pipeline.py`, frozen): calibrated S/N >= 5; scramble p <= 0.01 from at
  least 100 usable scrambles; full calibration; a well-conditioned covariance; the out-of-eclipse wobble gate passed
  (or the wobble modelled); and not dominated by a single transit. Non-detections get a 95 % upper limit on |Delta|
  (Bayesian, uniform prior).
- **How the project reads the output** (`twoclock/REPORT.md`): "Only the CSV `detected` column (DETECTION_RULE)
  counts. Check `flags` first". Blocking flags: none occurred in these 25 rows. Flags "to inspect" that occur here:
  - `agis_rejection_correlated_with_eclipses`: Gaia's solution (AGIS) rejected a larger fraction of AF CCD
    observations inside the model eclipses than outside (one-sided Fisher exact test, p < 0.01; `selection.py`).
    The code's comment gives the reason it matters: an in-eclipse observation that is displaced by a real eclipse
    shift can look like an outlier to Gaia's single-star model. The plan makes this flag "a reported diagnostic only":
    "Its Fisher test treats AF CCDs as independent while AGIS rejects whole transits", so its p is overstated, and it
    "fires on 15-22 % of nulls" (plan l.607). The plan's treatment of eclipse-correlated censoring for binding
    claims is the R1 robustness fit and the "R1 censored" label (plan l.2456-2464); nothing registers it for X4, and
    stage 09 did not carry it out. The fit itself uses the project's own selection (`own`: all finite AF CCDs, outliers rejected against the full two-clock model),
    so AGIS's rejections do not censor it; the flag does not say whether the in-eclipse displacement is astrometric
    or instrumental.
  - `delta_drift_time_split`: separate Deltas before and after the kappa^2-weighted median epoch of the in-eclipse
    observations, estimated in one fit, differ between the halves (Wald test with the calibrated error scale, p < 0.01;
    `nulltests.time_split`). Orbital motion of the two pairs or a time-dependent systematic can both do this; the
    flag does not say which. It "does not downgrade an orbit-headline detection, because a time-dependent Δ is the
    expected physics" (plan l.606).
  - `gate_or_window_offset_correlated_with_eclipses`: Gaia's on-board gate and window-class states are correlated
    with eclipses, and the per-state residual offsets are significant (p < 0.01), so a calibration-state offset could
    mimic an eclipse shift (`selection.py`). The plan's R2 refit, registered for the binding analysis's claims, can
    clear it (plan l.466); it is not registered for X4 and was not carried out for it.
  - `orbit_prior_dominated`: the orbit-mode posterior of Delta is mostly the Kepler prior, so its limit is
    prior-informed (`pipeline.py` comment).
  - `independent_photocentre_orbit_fitted` and `clock_failed:B` (no fit).
  - Names starting `info_` are diagnostics only.

### 3.3 X2 and X7: single-clock fits

The runner (`v14_secondary.py`, internal runners `transitclock` and `darkpop`) reads each source's DR4 epoch
astrometry, averages the AF CCDs of each transit, and fits by weighted least squares the five astrometric
parameters, acceleration terms and one shift vector D for the single clock (`v14_singleclock.py`, shipped as
`files/v14_singleclock.py`). kappa is the ephemeris module's predicted G-band deficit. A jitter term is fitted, and
transits beyond 5 sigma are clipped. The covariance of D is multiplied by 1.2^2. The module's scramble calibration
is not called by this runner; each result carries the note "formal x 1.2 only (no scramble calibration):
exploratory". That calibration would multiply the covariance by s^2 with s = max(1, robust spread of the scrambles)
(module docstring and `scramble_scale`), so it can only enlarge the errors: calibrated 95 % limits would be equal or
larger and S/N values equal or smaller. In X4 the corresponding empirical scale ranged from 1 to 2.99. S/N =
sqrt(D^T C^-1 D). The 95 % limit is the 95th percentile of |D| over 20,000 draws from a normal distribution with mean
D and covariance C (fixed seed). D is one constant vector: there is no image (LSF) response term and no orbit model.
The runner computes none of the twoclock diagnostics (AGIS censoring, time split, gate/window), so X2 and X7 carry no
flags. The pre-registration's X2 row reads "D with acceleration terms; formal × 1.2" and "**No host call is made**"
(plan l.1019); the code has no term for the scan-angle-dependent static blend bias that 11a38612 (Part F)
describes. The same plan row, and the runner's own name for X2 in `exploratory.json`, call these "static-bias-aware
single-clock fits", and the target table describes a "static-blend-bias-aware fit with per-FoV harmonic nuisance";
the code makes no such correction (its design has only the five astrometric parameters, acceleration terms and D),
so the label does not describe what the code does. For X7 the row says "D = 0 for a dark companion".

## 4. Results

All values are from `release/runs/release_s09copy/secondary/science/batch_summary.csv` and the per-system output
JSON files (X4), and from `release/runs/release_s09copy/secondary_eval/exploratory.json` (X2, X7), copied to `files/`
by script. Where this record computed a number itself, it says so.

### 4.1 X4: two-clock fits of the 25 systems

Rows: 4 detections, 18 upper limits, 3 unconstrained: EPIC 212651213 and TIC 425158713, whose clock-B ephemerides
failed (as the pre-registration's X4 row noted before DR4), and KIC 4247791 (its clock B is in eclipse at only one
DR4 transit).

**The four detections** (headline orbit mode; Delta = (Delta_ra*, Delta_dec) at t_ref, 1-sigma calibrated errors;
the correlations are in `files/x4_twoclock_fits.csv`):

| system | Gaia DR3 id | S/N | \|Delta\| (mas) | PA (deg) | Delta_ra* (mas) | Delta_dec (mas) | t_ref (yr) | flags other than info_ |
|---|---|---|---|---|---|---|---|---|
| ASASSN-V J113426.06-632004.8 | 5333635837267771264 | 22.71 | 37.47 | 103.4 | +36.46 ± 6.63 | -8.66 ± 2.34 | 0.66 | none |
| TIC 384707815 | 5776243796328018176 | 8.69 | 3.75 | 326.3 | -2.08 ± 0.42 | +3.12 ± 0.44 | -0.21 | `delta_drift_time_split` (time-split p 5.4e-13) |
| V674 Pup | 5598183798093913728 | 6.78 | 1.90 | 217.5 | -1.15 ± 0.22 | -1.50 ± 0.25 | -0.50 | `delta_drift_time_split` (p 7.3e-18); `gate_or_window_offset_correlated_with_eclipses` (p 1.0e-8) |
| EPIC 212302722 | 3604289756839555712 | 6.58 | 13.35 | 165.4 | +3.37 ± 1.95 | -12.92 ± 1.96 | 0.27 | `agis_rejection_correlated_with_eclipses` (Fisher p 3.2e-6 as computed; 2.0e-4 without the early window) |

The frozen target table adds the labels "WDS 17103-7940" and "WDS 07456-3110" to the names of TIC 384707815 and
V674 Pup (they are kept in the `name` column of `files/x4_twoclock_fits.csv`). They are Multiple Star Catalog system
codes written in WDS style, not WDS entries (Section 4.2).

- **EPIC 212302722** (72c16f98's headline new candidate: a detached eclipsing binary plus a second, 0.546-d signal
  that 72c16f98 did not show to be an eclipse). Read in the frozen model, Delta puts the light centre that follows
  clock B 13.35 mas from the one that follows clock A, at PA 165.4 deg (raw size). The static mode gives S/N 5.52 and
  passes the rule's criteria in that mode; the drift mode gives 4.16. The time-split test does not flag it
  (p = 0.10). **This detection is fragile:**
  - *AGIS censoring.* AGIS rejected 53 of the 383 in-eclipse AF CCD observations and 0 of the 96 out-of-eclipse ones
    (the in-eclipse mask covers 383 of 479 AF CCDs, so the out-of-eclipse reference is small); Fisher p 3.2e-6. The
    project's own selection kept 48 AF CCD observations that AGIS had rejected (474 used in all). This record's
    computation from the per-CCD residuals file, following the plan's censoring report (plan l.2464), reproduces the
    project's post-hoc check: 69.4 % of clock A's in-eclipse information (sum of kappa_A^2 / sigma^2) sits on
    AGIS-rejected CCDs, and 67.6 % on rejected CCDs outside the early window described next, which is what R1's input
    would drop; for clock B the shares are 11.5 % and 11.5 %.
  - *Whole transits.* Of its 44 in-eclipse transits, 6 were rejected whole. Two fall before Julian year 2014.69, in
    the early Ecliptic Pole Scanning Law phase that DR4 AGIS uses for no source (plan l.2456). The other 4 are its 4
    deepest clock-A transits outside that window (by model kappa_A). Without the 18 window CCDs (all rejected), the
    CCD-level Fisher p is 2.0e-4 (this record's computation; the project gives 2e-4), and even that treats CCDs as
    independent.
  - *R1 not carried out.* The plan's treatment for binding claims, R1 with the "R1 censored" label when R1's input
    removes 30 % or more of a clock's in-eclipse information (plan l.2458-2464), is not registered for X4 and was not
    carried out for it. Here it would remove about 68 % of clock A's, so an R1 failure could only earn "R1 censored"
    (the project's reading).
  - *Other diagnostics.* Its unsubtracted phase-scramble p is 0.90, against 0.0034, 0.0033 and 0.023 for the other
    three detections. The project's report treats the unsubtracted p as a diagnostic contaminated by the real signal
    (`twoclock/REPORT.md`), so this is not a failed criterion, but it sets EPIC 212302722 apart. Its clock-B scramble
    exclusion was relaxed to the 20 % floor (allowed fraction 0.203). The batch's diagnostic comparison of the
    LSF-robust static fit with a plain fit gives Hausman p 9.2e-6 (not part of the rule; the Hausman p of every row
    is in `files/x4_twoclock_fits.csv`).
  - *Photometry.* In the run's own photometric check, the DR4 epoch photometry of this source matches both pre-DR4
    clock models (status "confirmed"; amplitude 0.979 ± 0.008 of the model for clock A and 1.06 ± 0.06 for clock B;
    per-system output JSON). This places the 0.546-d variability in the light Gaia measured for this source at the
    predicted times; it does not show that it is an eclipse.
  - *Reading.* The detection says that the light centres following the two clocks are offset by 13.35 mas (raw).
    Converting this to a separation needs the uncalibrated amplitude scale, and assumes that each clock's light comes
    from one point source, which is not shown for clock B. Such an offset is what a 2+2 system would give, and also
    what an unrelated close pair would give. A real large displacement and an eclipse-locked artefact would both
    produce the censoring pattern above. The project rates the detection "plausible but fragile": the lowest of the
    four, the only AGIS-flagged one, and the only one without a named pre-data forecast.
- **ASASSN-V J113426.06-632004.8** (a catalogued doubly eclipsing system, tier A in 72c16f98; listed by Zasche et al.
  2022 and Rowan et al. 2023 per that record) is the strongest detection, with no warning flag: AGIS rejected 3.3 %
  of its in-eclipse and 3.6 % of its out-of-eclipse AF CCDs, and the time-split test gives p 0.43. Its static mode
  (S/N 43.66) fails the wobble gate; the orbit mode models the wobble and passes. X2's fitted D for the TOI-2203.01
  host, a different star, happens to agree with this Delta to 0.37 mas; the project's post hoc check found chance,
  not a processing error (Section 4.3). The project's post hoc robustness checks of this detection are in Section 4.2.
- **TIC 384707815 and V674 Pup** pass with Delta of only 3.75 and 1.90 mas, and both carry `delta_drift_time_split`.
  - For **V674 Pup**, Delta fitted before and after the split epoch is (-2.28, -3.37) and (-0.44, +0.74) mas: they
    differ by 4.50 mas (this record's arithmetic), more than twice the headline |Delta| of 1.90 mas, while the orbit
    mode's period posterior has median 70 yr (16th-84th percentile 33-169 yr; per-system output JSON). The project
    calls this change hard to explain as orbital motion, which points to a time-dependent systematic. V674 Pup also
    carries the gate/window flag (p 1.0e-8); the R2 refit, registered only for the binding analysis's claims, was
    not carried out for it.
  - For **TIC 384707815** the orbit period posterior has median 8.2 yr (16th-84th percentile 6.6-9.8 yr), so its
    drift is plausibly orbital, although the project's post hoc deep dive finds that its per-clock shifts are not
    those of two light centres (Section 4.2). Its LSF-robust and plain static fits differ strongly (Hausman p 0 as
    written in the batch).
  - The plan keeps orbit-headline detections despite the drift flag (plan l.606).
  - TIC 384707815's two clocks were not localised at pixel level in 72c16f98 (one of the two tier-A systems not
    tested there); V674 Pup's were found on the target.
  - For three of the four detections (TIC 384707815, V674 Pup, EPIC 212302722) the clock-B scramble exclusion was
    relaxed (allowed fraction 0.203: when less than 20 % of the phase circle survives the exclusion, the 20 %
    quantile becomes the threshold; `twoclock/REPORT.md`); ASASSN-V J113426.06-632004.8's was not.
  - Their "WDS"-style labels in the frozen target table are Multiple Star Catalog codes, not WDS entries; neither
    system has a WDS entry or a published resolution of its two pairs, and the catalogue's only position angles for
    them belong to wide companions several arcseconds away (the project's context reader; Section 4.2). The same
    style of label on two non-detections, TIC 307495225 and TIC 396181925, was not checked.

**Non-detections.** The 18 upper limits on |Delta| range from 0.64 to 142.0 mas (`files/x4_twoclock_fits.csv`).

- 72c16f98's other new candidate, **CSS J174406.9+290002 = Gaia DR3 4597062243198259968**: S/N 2.07, 95 % limit
  14.06 mas. Its plausible third candidate, **TIC 425158713 = Gaia DR3 3245247778139738880**, has no fit (clock B
  failed). Its watch list: ASASSN-V J001654.91+700803.1 (DR3 530940837774317952) S/N 2.13, limit 0.87 mas, with
  `delta_drift_time_split`; ZTF J223954.10+482146.0 (DR3 1986902109372015872) S/N 1.78, limit 4.52 mas, with
  `independent_photocentre_orbit_fitted`; TIC 463484080
  (DR3 5355309444833383936) S/N 0.22, limit 3.23 mas, with `orbit_prior_dominated`. A non-detection does not argue
  against a 2+2 system; the two pairs may simply be too close.
- Three systems pass the rule's criteria in the static mode but not in the orbit headline mode, which alone counts:
  ASASSN-V J045614.35+593245.5 (headline S/N 4.99, static 7.04), ASAS J073054-1840.7 (4.41; static 9.15; it also
  carries `delta_drift_time_split` and `agis_rejection_correlated_with_eclipses`) and ASASSN-V J162738.80-432923.7
  (3.00; static 5.77).
- Five rows carry `orbit_prior_dominated`. The four with limits (ZTF-V24 #56, V398 Nor, TIC 463484080, KIC 3832716)
  are prior-informed; KIC 4247791 is unconstrained.
- **KIC 3832716**'s limit of 0.64 mas cannot be read as a measured separation of its two pairs. They are about
  0.46-0.63 arcsec apart in Kepler pixel data (fe177d1c), where the image (LSF) model is outside its validated range,
  which ends at about 150 mas (11a38612, Part F; 38583d5b). The project's DR3-to-DR4 map lists two DR4 candidates for
  its DR3 source 2100231624699938304, and fe177d1c reports a second DR4 source within 1 arcsec. DR4 may therefore list
  the two pairs as separate sources: the X4 row is a fit to one of them, so its limit does not constrain the
  separation of the two pairs.
- `agis_rejection_correlated_with_eclipses` occurs in 4 rows (EPIC 212302722, ASAS J073054-1840.7, TIC 307495225,
  EPIC 219217635); `delta_drift_time_split` in 5 (TIC 384707815, V674 Pup, ASAS J073054-1840.7, LZ Lib,
  ASASSN-V J001654.91+700803.1); `gate_or_window_offset_correlated_with_eclipses` in 2 (V674 Pup, V0718 Car);
  `independent_photocentre_orbit_fitted` in 3 (TIC 307495225, ZTF J223954.10+482146.0, KIC 3832716).

**Against the pre-DR4 forecasts.** The pre-registration's X4 row names five systems with indicative forecasts
("forecast P", from a DR3 transfer curve with 12 mocks each; the row does not define P further; plan l.1021): TIC
307495225 0.83, V674 Pup 0.67, ASAS J073054-1840.7 0.58, ASASSN-V J113426 0.50 and TIC 384707815 0.42. Their sum is
3.00 (this record's arithmetic). Three of the five are detected (V674 Pup, ASASSN-V J113426.06-632004.8, TIC
384707815); TIC 307495225 (S/N 2.65) and ASAS J073054-1840.7 (S/N 4.41) are not. EPIC 212302722 has no such forecast.
This is a consistency observation, not a test.

### 4.2 X4: post hoc robustness and literature context (the project's deep dive)

After stage 09, the project ran a deep dive on the X4 detections with three AI agents, an
auditor, a skeptic and a context reader. Their reports (7 December 2026; received by the hub at about 00:01 UTC on
8 December) are hashed in `files/project_files_sha256.csv`. **Everything in this section is exploratory and post
hoc:** the checks were chosen after the outputs were seen, none is a registered test, and none changes the frozen
rule's labels. The skeptic's subset fits run the frozen code in the static mode with formal errors, so their S/N
values are formal, not calibrated: for J113426 the full-data static fit gives Delta (36.29, -8.65) mas at formal
S/N 53.83, against the calibrated headline S/N of 22.71. The numbers below are from the three reports, except where
Section 5 says that this record checked them.

**Audit.** The auditor's own code (numpy, scipy and astropy, without the twoclock package) recomputed the stored fits
of the four detections and of the two systems nearest the threshold, ASASSN-V J045614.35+593245.5 (S/N 4.99) and
CzeV2647 (4.93). Every recomputed value matches, and the detection rule applied to the recomputed parts gives the
same labels. A refit with the frozen code and the stage-09 command reproduces all 98 batch columns of the six rows
exactly. The grid-averaged orbit Delta, the ephemeris Monte Carlo, the scrambles, the error scale and the LSF
systematic term (C_LSF, Section 3.2) were not recomputed independently; only the refit confirms them. The auditor
also found that per-source epoch files (it names both astrometry and photometry) were rewritten at 10:38:54 UTC,
between the two passes of the fit step, and noted that the stage log does not say what rewrote them. The operations
log records the byte-preserving split of the epoch-astrometry files at that point (Sections 2 and 5); this record
takes the astrometry rewrite to be that split and did not check the photometry files' times. For the six audited
systems the rewritten files hold the same cell values as the archive downloads.

**ASASSN-V J113426.06-632004.8: the signal survives every split and check tried** (one soft concern, the wobble
check, below).
- *Splits.* Dropping each half-year season gives |Delta| 34.5-39.0 mas at PA 101.8-105.9 deg. Each half of the
  mission alone gives 39.2 and 35.4 mas. Dropping the 1, 3, 5 or 10 deepest transits gives 36.4-38.2 mas.
  AGIS-accepted CCDs alone give 37.2 mas (a post hoc static fit, not the plan's R1 fit). Fitting each clock on data
  with the other clock's eclipses removed gives per-clock shifts whose difference is still 34.9 mas, at PA 105 deg.
  Clock A's primary and secondary eclipses give the same D_A.
- *Two-place signature.* D_A and D_B point in opposite directions to within 2.3 deg (68 % range -1.5 to 5.7 deg),
  with a sideways component of -0.6 ± 1.0 mas. Two light centres in two places give this; a static neighbour or blend
  would push both shifts the same way, and the nearest catalogued neighbour, a faint star a few arcseconds away,
  falls outside Gaia's window at every scan angle; DR4 lists no acceleration or orbit solution for this source, only
  a resolved pair with that neighbour (the skeptic). The implied light shares, from the static per-clock shifts and
  assuming no off-axis third light, are about 0.40 for pair A (1.72 d) and 0.60 for pair B (5.01 d); in the orbit
  headline the share is degenerate with a static offset and is not determined (posterior 16/50/84 % 0.55/0.85/0.95
  for pair B's share). The Multiple Star Catalog's estimated magnitudes give the opposite split; no resolved
  photometry settles it (the context reader), and the prediction below gives the angle for each split.
- *Excess noise.* The fitted eclipse shifts alone predict about 0.68 mas rms per transit, enough to account for this
  source's DR4 astrometric excess noise without any further wobble.
- *Photometry.* The run's photometric check finds both eclipse trains in the source's DR4 epoch photometry, at 1.13
  and 1.17 times the model amplitude (S/N 119 and 66; status `scale_mismatch`; per-system output JSON). The skeptic
  notes that kappa is tied to the measured photometry, so a 15 % amplitude error would change |Delta| by about 15 %
  and would not remove it.
- *Image shape (weak evidence).* The angle of the DR4 image-shape (IPD) harmonic for this source lies within 1 deg of
  Delta's PA. The skeptic rates this as weak evidence: 7 of the 11 X4 non-detections that have large IPD harmonic
  amplitudes and a fitted Delta also lie within 14 deg of their own Delta's PA. The source's IPD harmonic amplitude is also below what
  the project's L5 image model predicts, unless bright-star images have a high baseline (the skeptic).
- *Soft concern.* In the static and drift modes the out-of-eclipse wobble check fails (UWE 1.44 against the limit
  1.2); the detection passes only through the orbit mode's version of the check (UWE 0.96 after the orbit model;
  values checked in the per-system output JSON). The out-of-eclipse residuals look clean (rms z 0.95 per CCD and
  0.89 per transit, with no structure in time or scan angle).
- *Scale (the context reader's estimate).* The frozen target table carries an older TIC distance for this system; a
  newer Gaia-based distance (Bailer-Jones et al. 2021) is about half of it. The X4 fit uses neither: its Kepler prior
  takes the DR3 parallax (`cli.py`, as in Section 2) and a total mass of 4 solar masses (`pipeline.py`); per-system
  output JSON. At the newer
  distance, the raw 37.5 mas is about 71 au (more on the plan's amplitude scale; see the prediction below), and
  Kepler's law with the Multiple Star Catalog's estimated masses for the two
  pairs (late-B and A-type stars) gives an outer period of about 207 yr, close to the fit's own orbit period median
  of 213 yr. The auditor noted that the orbit fit implies a total mass of about 13.5 solar masses, well above the
  prior's 4; that mainly says that 4 solar masses is low for two pairs of late-B and A-type stars. The orbit and static
  fits give the same Delta, so the measured offset does not rest on the prior; the detection label rests on the orbit
  mode, whose wobble check it passes (Soft concern above).
- *Not established.* The physical scale, the outer orbit, the exact separation (the skeptic gives about ± 15 % from
  the photometric amplitude (kappa) scale and a -1.4 mas LSF correction, and the amplitude scale is not calibrated;
  Section 6), and any
  confirmation from outside Gaia.

**The three fragile detections** (the skeptic's checks, with findings of the auditor and the context reader where
named):
- **TIC 384707815: time-variable, not two-place geometry.** Time-split p 5e-13; dropping the 2017.5-2018 season takes
  the formal static S/N from 9.35 to 2.6. The static fit gives |Delta| 1.7 mas, against 3.7 mas in the orbit mode.
  D_A and -D_B are 60 deg apart (sideways component 1.15 ± 0.11 mas), and clock B's primary and secondary eclipses
  disagree by 1.4 mas (about 6 sigma). Its orbit period median of 8.2 yr would let Delta change within DR4's span, so
  orbital motion remains one reading of the drift, but the per-clock geometry is not that of two light centres. The
  Multiple Star Catalog places its 1.457-d pair on a neighbour far outside Gaia's measurement window, but the run's
  photometric check finds that clock in the target's own DR4 epoch photometry (1.13 ± 0.04 times the model
  amplitude, S/N 31), so those eclipses are on the target (the context reader's argument).
- **V674 Pup: most likely a gating or wobble artefact.** Time-split p 7e-18 (formal S/N 14 from the first half
  alone, 1.2 from the second). Fitting each clock on separate data makes Delta vanish, (-0.27, -0.06) mas. D_A and
  D_B are closer to parallel than opposite, clock B's primary and secondary eclipses disagree at about 3.5 sigma, and
  the gate/window offsets track the eclipses (p 1e-8). An unrefereed 2025 master's thesis (Richterková 2025,
  Masaryk University) reports eclipse-timing evidence that the two pairs orbit each other; the context reader finds
  that its preliminary light-travel-time fits, which cover less than one outer cycle, would imply a projected
  separation several times larger than the fitted 1.90 mas, so either those fits or this Delta is off.
- **EPIC 212302722: the clock-A shift looks real, Delta does not.** The signal survives dropping seasons or the
  deepest transits and a fit on AGIS-accepted CCDs alone (12.5 mas, formal static S/N 9.96, against 9.97 on all
  data), so AGIS censoring alone does not remove it. But fitted independently, the two halves of the mission give
  Delta at PA 289 and 170 deg (formal static S/N 5.9 and 2.6; first-half errors about 14 and 9 mas per axis), while
  the pipeline's own time-split test, which splits within one fit at the kappa^2-weighted median epoch, does not flag
  it (p = 0.10; Section 4.1); D_A and D_B are 62 deg from
  opposite (8.1 ± 1.2 mas sideways); clock A's primary and secondary eclipses disagree by 3.9 mas in RA (about
  4.4 sigma); the scan-angle sectors disagree (p down to 8e-7); and one window-class-2 transit sits about 1.3 mas off
  (offset p about 4e-22; not flagged, because the eclipse contingency test gives p 0.13; dropping it changes the
  static S/N in the auditor's leave-one-transit-out fit only from 10.09 to 9.70 (the stored full-data formal static
  value is 9.97); the auditor's finding). Delta is driven by D_B, which follows the shallow 0.546-d signal: at its
  depth of about 16.5 ppt the fitted D_B means a light-centre motion of only about 0.15 mas, against gate/window
  offsets of up to about 1.3 mas (the skeptic). The clock-A shift (about 4.8 mas in the static fit) is close in size, within about 1 mas, to the
  shift of Gaia DR3's variability-induced-mover solution for this star, but about 30 deg away in angle (if the two
  sign conventions match, which the context reader did not check).

**Literature context** (the context reader). Three of the four detections, J113426, TIC 384707815 and V674 Pup, are
published 2+2 candidates in Zasche, Henzl and Mašek (2022, A&A 664, A96; arXiv:2205.03934), and all three are in the
Multiple Star Catalog (MSC; Tokovinin 2018, ApJS 235, 6; arXiv:1712.04750; its December 2023 version on VizieR was
read). None of the four has a WDS entry (a WDS copy of 19 October 2026 on a VizieR mirror was searched), a speckle or
adaptive-optics resolution, or a refereed outer orbit (for V674 Pup there are only an unrefereed thesis's preliminary
light-travel-time fits). The labels "WDS 17103-7940" and "WDS 07456-3110" in the
frozen target table are MSC system codes written in WDS style. For J113426 the MSC links the two pairs only as an
unresolved astrometric binary inferred from Gaia's RUWE statistic, with no period or separation, so nothing published
measures a separation or angle to compare with Delta; the MSC's only position angles for these systems belong to wide
companions several arcseconds away. EPIC 212302722 is published only as a single eclipsing binary in K2 catalogues;
its second clock and the 2+2 reading are this project's own (72c16f98). The context reader could not reach the MSC
website or SIMBAD, did not use ADS, and did not open Kolář et al. (2025, MNRAS 538, 1160), a paper it had
identified, so a newer MSC version or other literature may say more; "no refereed outer orbit" and "no resolution"
above therefore have a known, unchecked source.

**Testable prediction (the skeptic's, post hoc).** If J113426's two pairs are the two light centres that Delta joins,
speckle imaging (for example with SOAR's HRCam or Gemini-South's Zorro) should find a companion about 0.45 mag
fainter (as the fitted light shares give, assuming no third light) at PA about 283 deg (pair A, 1.72 d, seen from the
brighter pair B); under the Multiple Star Catalog's opposite light split the fainter component would be pair B at
about 103 deg, about 0.6 mag fainter, and speckle's 180 deg ambiguity makes both angles worth checking. The
separation is about 37 ± 6 mas on the raw scale; with the project's amplitude scale (binding c_ref 0.725, H9's c
0.80, neither calibrated for this system) it would be about 47-52 mas, and H9's 95 % interval for c allows about 28
to 220 mas. Finding a companion there would support the two-place reading; a non-detection down to about 20 mas at
that brightness difference would refute it. The prediction was written after the data were seen; it is recorded
here so that it can be tested.

### 4.3 X2: transit-clock hosts

| host of | Gaia DR3 id | transits | D_ra* (mas) | D_dec (mas) | \|D\| (mas) | S/N | 95 % limit on \|D\| (mas) |
|---|---|---|---|---|---|---|---|
| TOI-319.01 | 6526627531298399360 | 168 | -5.67 ± 21.87 | -5.15 ± 20.87 | 7.66 | 0.31 | 55.05 |
| TOI-2203.01 | 6461805720199585664 | 113 | +36.76 ± 26.60 | -8.44 ± 21.44 | 37.72 | 1.44 | 84.66 |

Errors are formal x 1.2, **with no scramble calibration**, so the S/N values are upper bounds and the limits are
optimistic (Section 3.3).

**TOI-2203.01: a chance match, and its D is noise (the project's post hoc check of 7 December).** Its fitted D
agrees with X4's Delta for ASASSN-V J113426.06-632004.8 (Section 4.1) to 0.37 mas (this record's computation),
although its errors are 21-27 mas per axis; the first draft of this record withheld D until the project had checked
this. A fresh re-run of the X2 fit reproduces the stored D exactly (113 transits, the same covariance; the deep
dive's auditor also reproduced the X2 fits with the frozen code), swapping in the other star's data or ephemeris
gives different numbers, the X4 fits ran earlier in a separate process and the X4 runner only reads their finished
batch summary, after X2, and the two stars are 60.5 deg apart on the sky and share no epoch or value. The D is
noise: its S/N of 1.44 rests on two transits, and dropping either one moves D to (51.8, 9.5) or (-192.2, 115.3) mas.
Taken alone, the match is unlikely: if TOI-2203.01's true D is zero, the chance that its fitted D lands within
0.4 mas of any of the 23 X4 vectors is 0.27 % (0.61 % for either X2 host), before counting the other comparisons the
project's checkers scanned, which the recheck could not count. Close pairs near zero are common in these outputs:
the chance that any of the five single-clock vectors lies within 0.4 mas of some X4 vector is 65 %, almost all of it
from the three X7 vectors (27-32 % each), whose small errors sit among the many near-zero X4 vectors; for
TOI-319.01 it is 0.34 %. So the 65 % does not make a match like TOI-2203.01's common; the
finding of no processing error rests on the rerun, swap and code-path checks. The outputs also hold a second pair at
0.30 mas, X7's 4476037933179174144 against X4's V398 Nor (this
record recomputed the 0.30 mas). The check found one latent weakness, harmless here: the runner takes the first
source in an epoch-astrometry file without checking its identifier (`v14_secondary.py` l.784), and this file holds
one source.

**Comparison with 11a38612's estimate "TOI-319 stays at S/N >= 10".** The two S/N values are different quantities,
and the S/N >= 10 estimate was not registered:

- The plan lists "forecasts for the 6 single-clock secondary systems" as "Not done in v1.4" (plan l.1735); TOI-319.01
  and TOI-2203.01 are two of them. The frozen target table carries only a verifier note, "TOI-319 keeps S/N >= 10".
  11a38612 (Part F) published the pre-DR4 estimate: 14.9 with the lane's code and 18.4 with the verifier's, under DR3
  excess noise per CCD.
- That estimate is a **host-discrimination S/N**: the square root of sum_k w_k a_k^2 / sigma_k^2 with a_k = depth x
  LSF response x (companion separation projected on the scan), i.e. how far apart the predictions of "the primary
  hosts the transit" and "the imaged companion hosts it" are, in units of the noise (`hypo_snr.py`; verifier
  `v_hri_snr.py`). X2's S/N is that of the fitted shift D against zero, and no host call is made.
- If the primary is the host, a small D is expected. The lane's code gives the S/N of D under each hypothesis; its
  report lists, for TOI-319.01 under the lane's noise model, 30.5 if the companion is the host and 2.7 if the primary
  is. The companion is at 120 mas, position angle 76.3 deg, in the SOAR TESS survey catalogue of Ziegler et al. (2021),
  as listed in the lane's companion table, which the lane read from VizieR.
- **For scale (post hoc).** From the X2 covariance of TOI-319.01, a shift of the full 120 mas along the companion's
  position angle would have S/N 5.34, and S/N 10 would need about 225 mas (this record's computation; the project's
  own arithmetic gives the same, 5.3 and about 225 mas, at a noise of about 23 mas along that angle). The shift
  expected if the companion hosts the transit is smaller than the full separation, because it is scaled by the
  image response and the light shares; for faint companions the response falls with separation (38583d5b). So DR4,
  in this uncalibrated X2 fit, did not reach the precision that the S/N >= 10 estimate assumed. X2 is not a miss of a
  registered forecast, and whether its limit (55.05 mas, uncalibrated) excludes the companion-host case is not
  decided: that depends on the image response at about 120 mas and on the static blend bias, neither of which X2
  models.

### 4.4 X7: dark-companion watch list

| Gaia DR3 id | transits | D_ra* (mas) | D_dec (mas) | \|D\| (mas) | S/N | 95 % limit on \|D\| (mas) |
|---|---|---|---|---|---|---|
| 3448175740107527808 | 75 | +0.89 ± 1.50 | +0.03 ± 0.75 | 0.89 | 0.60 | 3.48 |
| 4476037933179174144 | 105 | -0.62 ± 1.25 | +0.15 ± 0.79 | 0.63 | 0.50 | 2.92 |
| 4503315407915781120 | 134 | +0.25 ± 1.09 | +0.49 ± 1.31 | 0.55 | 0.41 | 3.15 |

Errors are formal x 1.2, **with no scramble calibration** (limits optimistic, Section 3.3). All three D are
consistent with zero. A dark companion gives D = 0, but so does a luminous one whose light-weighted shift is below a
few mas. These fits make no dark-or-luminous call, and none was registered for X7. "Strictly dark" is the label of
the pre-DR4 screen; 22930c6b reports that the registered darkness screen expects the watch target
4476037933179174144 to be luminous. X7 cannot test that, for two reasons. The darkness test needs the companion's
orbit and light fraction. And for a luminous companion the shift follows the orbit, D(t) = l rho(t) (22930c6b,
Sec. 4.2), while X7 fits one constant D; for an orbit shorter than the DR4 time span a constant fit can average the
shift towards zero.

### 4.5 The other runners

- **X3** (blind 2+2 census): its log reads "0 sources to search (0 done)", exit 0. Its stage-09 step only exercises
  the search code on the photometry the copy run delivered; it is not a census run (as 22930c6b already says).
- **X1** was not run ("missing inputs": its parameter file), **X5** was not run ("DR4 did not resolve it in this run
  (or no data)"; fe177d1c already reports this) and **X6** was not run ("missing inputs"; per its note, the runner has
  no DR3-to-DR4 identifier map). fe177d1c notes that X5's reason reflects missing rows in the run's DR4 source table:
  the run's id map and resolved-pair table list a second DR4 source within 1 arcsec of KIC 3832716.

## 5. Controls and checks

- **Frozen code.** The sha256 of the 32 frozen files read or hashed for this record equals their manifest entries
  (`files/project_files_sha256.csv`); the project's freeze check after stage 09 covered all 4368 frozen files and
  found 0 deviations.
- **The rule's own controls** (phase scrambles, ephemeris Monte Carlo, wobble gate, single-transit guard) are part of
  the X4 detections, and the diagnostic flags are reported with them (Section 4.1). No blocking flag occurred. For
  TIC 384707815, V674 Pup and EPIC 212302722 the clock-B scramble exclusion was relaxed (allowed fraction at the 20 %
  floor). The robustness fits R1 (AGIS selection) and R2 (gate offsets), which the plan registers for the binding
  analysis's claims, are not registered for X4 and were not carried out for it.
- **Mode cross-check.** Of the four detections, two (TIC 384707815, EPIC 212302722) also pass in the static mode, and
  two (ASASSN-V J113426.06-632004.8, V674 Pup) fail the static mode only on the wobble gate, which the orbit mode
  models.
- **First pass of the fit step.** The first pass of `fits_secondary` (10:38:39 to 10:38:44 UTC) could not parse the
  epoch-astrometry files and wrote no fit (log: "wrote 0 fits + 25 error rows"). The project then stopped stage 09 at
  the fits marker (10:38:48 UTC), split the files with its byte-preserving splitter, moved that pass's outputs aside
  (they were not read for this record) and started the step again (10:38:56 to 10:40:31 UTC); that second pass wrote
  the 25 rows used here.
- **The project's post hoc checks.** After the run, the project's AI agents (two readers and two checkers) checked
  EPIC 212302722's censoring and the TOI-2203.01 coincidence and sent their answers to the publishing hub
  (7 December, received by 23:26 UTC). The project then rechecked the coincidence (Section 4.3; received after
  23:48 UTC) and ran a deep dive on the X4 detections (Section 4.2; received at about 00:01 UTC on 8 December). This
  record recomputed the EPIC 212302722 numbers from the per-CCD residuals file, the coincidence distance and the
  second 0.30 mas pair from the output files, and the J113426 wobble-check values, photometric amplitudes and
  Kepler-prior inputs of Section 4.2 from the per-system output JSON; they agree. It did not repeat the re-run, the
  swap tests, the chance probabilities, the subset fits, the audit's recomputation or the literature reading.
- **What the hub checked.** It read the code behind each reported quantity and flag, rebuilt the tables from the
  project's files by script (`files/build_tables.py`), recomputed the sha256 of the files it used, checked the
  statements of the related records against those files, and ran an arXiv metadata check (Section 7). Two
  independent AI review agents of the publishing hub then checked the draft against the project's files, and their
  findings were applied (Section 10); the analysis project's own fact-check of the draft was applied the same way
  (Section 10). It did not re-fit anything.
- **Not done.** The project's deep dive (Section 4.2) covers the four X4 detections and two near-threshold systems;
  apart from the TOI-2203.01 recheck and the reruns that reproduced the X2 fits (Section 4.3), no independent or
  adversarial check of the X2 and X7 outputs or of the other X4 rows has been reported (a6fa2ef8 says the same for
  stage 09 as a whole). There was no
  injection test on these particular systems, and this record did not read Gaia DR4 catalogue tables (resolved
  pairs, orbits). The deep dive's skeptic read them for J113426 and reports no DR4 acceleration or orbit solution for
  it, only a resolved pair with the faint neighbour a few arcseconds away (Section 4.2).

## 6. Limitations

- **Exploratory.** The runners were listed before DR4, but their results were not registered tests. With 23 X4 fits,
  the rule's scramble criterion filtered little: 16 of the 23 fitted rows have scramble p <= 0.01, among them 12
  non-detections with calibrated S/N from 0.68 to 4.99; 14 of the 16 sit at the floor of 1/301 set by 300 scrambles
  (11 of those 14 are non-detections; `files/x4_twoclock_fits.csv`, `p_scramble_snr`). The project's report says the
  scramble p is anti-conservative
  ("p must not be quoted as a false-alarm probability") and that "The S/N >= 5 criterion keeps the full rule clean
  (0/220)" in its null validation, while its 40 independent nulls "bound the false-positive rate of the full rule only
  to about < 7% (95%) per target" (`twoclock/REPORT.md`). How often S/N >= 5 occurs by chance in these particular
  systems was not estimated for this run. Three of the four detections carry a warning flag. For EPIC 212302722,
  post hoc fits of each half of the mission alone give Delta at very different angles (formal S/N 5.9 and 2.6; the
  frozen time-split test does not flag it), and about 69 % of its clock-A in-eclipse information sits on
  AGIS-rejected CCDs (a post hoc fit without them keeps the signal; Section 4.2). The project's post hoc deep dive
  finds three of the four fragile (Section 4.2).
- **Post hoc.** The robustness checks, literature reading and imaging prediction of Section 4.2 and the TOI-2203.01
  recheck of Section 4.3 were made after the outputs were seen and are not registered tests. The hub took their
  numbers from the project's reports and repeated only those named in Section 5. Nothing here has been confirmed
  outside Gaia.
- **X2 and X7 errors are not calibrated** (formal x 1.2, no scrambles); calibration could only widen them. X7 fits a
  constant D and no orbit; X2 has no LSF response or static-bias term, although the plan's X2 row (plan l.1019) and
  the runner's own name for X2 in `exploratory.json` label the fits as making such a correction (Section 3.3).
- **Sizes are raw.** The project's amplitude scale is not calibrated (a6fa2ef8, H9: c = 0.80, 95 % interval 0.17 to
  1.35; the binding scale c_ref = 0.725 stands), so |Delta| and |D| are not converted to true separations. The
  orbit-mode Delta also depends on a Kepler prior that uses the DR3 parallax.
- **Flags.** `agis_rejection_correlated_with_eclipses`, `delta_drift_time_split` and
  `gate_or_window_offset_correlated_with_eclipses` each leave an instrumental reading open for the detections that
  carry them. The robustness fits for the AGIS and gate/window flags (R1, R2), which the plan registers for the
  binding analysis's claims, were not carried out for X4; no registered fit addresses the drift flag, which the plan
  does not count against an orbit-headline detection (plan l.606). Four limits are prior-informed
  (`orbit_prior_dominated`).
- **Wide pairs.** For KIC 3832716, whose two pairs are about half an arcsecond apart, the Delta of one DR4 source may
  not describe the two pairs (Section 4.1). V994 Her and the X7 target DR3 4476037933179174144 also have two DR4
  candidates in the project's map, and V994 Her has a bright companion about an arcsecond away; whether their fits are
  affected was not checked (Section 2). For the four detections no resolution of the two pairs from each other is
  published (Section 4.2).
- **Ephemerides.** Each fit depends on the project's pre-DR4 clocks; for DR3 4476037933179174144, which has no TESS
  light curve, the clock is the Gaia DR3 eclipsing-binary model (Mowlavi et al. 2023) alone, with an uncalibrated
  5-minute timing floor.
- **Late.** The plan's first-version deadline for these outputs was missed (Section 3.1).

## 7. What is new and what is not

**New:** the X2, X4 and X7 outputs, which no earlier record reports: the four X4 detections with their flags,
including the first DR4 two-clock S/N of the new candidate EPIC 212302722 and its censoring pattern; the
non-detection of 4597062243198259968; the X2 results for the two transit hosts; and the X7 limits for the three
watch-list systems. Also new, and post hoc: the project's deep dive of the four detections (Section 4.2), which finds
that J113426's 37.5 mas raw offset survives every split and check tried, with one soft concern (the wobble check; no
published work separates its two pairs), and a testable prediction for it.

**Prior work checked.** A search of a local copy of arXiv's metadata (title, abstract, comments and journal
reference of 3,283,260 papers; newest entries dated 3-4 December 2026) for 27 identifiers and names of 10 of the
systems reported here (the four X4 detections, CSS J174406.9+290002, the two X2 hosts and the three X7 sources; the
other 20 X4 systems were not searched) found 0 papers for each (`files/literature_check_arxiv.csv`,
`files/literature_check_arxiv.py`; 7 December 2026, 23:46 UTC; the script file was saved again at 23:55 UTC, after
the output was written at 23:47 UTC; its 27 search terms equal the output rows in order, and re-running it on
8 December on the same 3,283,260-paper copy gave a byte-identical output file). A metadata search misses names that
appear only in tables or full texts: ASASSN-V J113426.06-632004.8, for example, is in the catalogues of Zasche et al. 2022 and Rowan et al. 2023 (72c16f98) but has
no metadata hit. The project's context reader (post hoc, Section 4.2) read the literature for the four detections
directly: three are published 2+2 candidates (Zasche, Henzl and Mašek 2022) and are listed in the Multiple Star
Catalog, and none has a WDS entry, a speckle or adaptive-optics resolution or a refereed outer orbit. Full texts
beyond those it lists (it identified but did not open Kolář et al. 2025, MNRAS 538, 1160), SIMBAD and papers after
the copy's newest entries were not checked, so whether other teams have analysed these systems with Gaia DR4 epoch
astrometry is not settled.

**Not new:** the systems and their pre-DR4 vetting (72c16f98, 22930c6b, 11a38612); the 2+2 candidacy of J113426,
TIC 384707815 and V674 Pup (Zasche, Henzl and Mašek 2022) and their Multiple Star Catalog entries; the runners, their
code and the
detection rule (de487d9a; the twoclock package in d4603e78); the stage-09 statuses (a6fa2ef8); X3's 0 sources
(22930c6b); the X5 status (fe177d1c).

**Pointers this record closes.**
- a6fa2ef8 (Sections 4.8 and 9): "X2, X3, X4 and X7 ran; their results are not reported here."
- 72c16f98 (Sections 3 and 8): "reports nothing from X4". Its Section 8 says that 25 systems were fitted, "among them
  the six VIM and EB x NSS systems of this record". In the batch, five of the six have a fit; TIC 425158713 has none,
  because its clock-B ephemeris failed (as 72c16f98's own Section 7 recalls from the pre-registration).
- 22930c6b (Sections 4.2 and 6): X7's "outcome will be reported separately, not here."
- 11a38612 (status box, Part F and Section 6): the X2 output "is not part of this record, was not reviewed for it,
  and may supersede this forecast." Section 4.3 finds that X2's S/N and the estimate's S/N are different quantities,
  that the estimate was not registered, and that X2 did not reach the assumed precision; it makes no host call.
- c298c631 (Section 6): KIC 3832716's X5 "is reported with the project's stage-09 results". X5 was not run
  (Section 4.5).

**Consistency with other records.** The registered H5a (fe177d1c) uses the clock-A shift D_A from the static block of
this same two-clock fit of KIC 4247791 (`v14_secondary.py`); X4's headline orbit-mode Delta for KIC 4247791 is a
different quantity and is unconstrained. 63d50686 listed X1-X7 as not yet run, which was true when it was written.
EPIC 212302722's Delta (13.35 mas) is far below the resolution of the K2 pixel and centroid tests in 72c16f98
(0.56 ± 0.96 arcsec) and fe177d1c (errors 109.2 and 72.8 mas per axis), so it does not conflict with their "same
star, no detected offset" results. c298c631's ZTF census includes 8 of the 25 X4 systems: 6 are ZTF non-detections
(including KIC 3832716) and 2 were not analysed there (CSS J174406.9+290002 and ZTF-V24 #56); none of the four X4
detections is among them, so there is no conflict.

## 8. Files

| file | what it is | sha256 |
|---|---|---|
| `files/x4_twoclock_fits.csv` | X4: one row per system (25), sorted by S/N: Gaia DR3 and DR4 ids, name (verbatim from the frozen target table; the "WDS"-style labels of the two detections that carry one are Multiple Star Catalog codes, Section 4.2), lane, in-eclipse transit counts, headline mode, t_ref, constraint, detected, S/N, \|Delta\| and PA, Delta components with calibrated errors and correlation, 95 % limit, calibration status, error scale, scramble p (signal-subtracted and unsubtracted), clock-A and clock-B scramble allowed fractions, orbit period median, static and drift S/N, time-split, AGIS-censoring, gate/window and LSF Hausman p-values, flags | `163b38249a273387352bf8bab07f522768f9c534d6e0d4741587de5ea3ca507f` |
| `files/x2_x7_singleclock_fits.csv` | X2 and X7: one row per source (5): ids, name, transits used, D components with formal x 1.2 errors and correlation, \|D\|, PA and its error, S/N, 95 % limit, the runner's note (the TOI-2203.01 host's D, blank in the first draft, is now given; Section 4.3) | `605c75dd5d1b5fab6e918e2310ba39abf8bc20986084a725c5278fc2888ef39f` |
| `files/project_files_sha256.csv` | the 67 project files read or hashed for this record (paths relative to the project root), their role, their sha256 as computed on 7 December 2026 (four rows, data rows 47-50: the project's post hoc recheck and deep-dive reports, on 8 December; the other 63 rows were recomputed then and are unchanged; in the fact-check round of 8 December and its review the shipped script recomputed every row again, unchanged, and the target table's role text now names the columns read), and for frozen files the manifest sha256 and whether it matches (all 32 frozen files match) | `ba5de55ff4642c6faf85bf650263b0ec40dc8ea0c1ab4c3b99cb37aed2da7ead` |
| `files/build_tables.py` | builds the three tables from the project's files: `python3 -I build_tables.py <project_root> <out_dir>`; it copies identifiers, names, lane labels and computed values only (since 8 December it no longer blanks the TOI-2203.01 D, and it no longer loads the target table's unused `group` column). No local path, user or machine name is in it, so nothing was redacted | `5c3a554a17de9e9884fdc2417273142fc2ae547a1767dd7ee9b459dbb39a99df` |
| `files/v14_singleclock.py` | the project's single-clock fitter used by X2 and X7, byte-identical to the frozen file (its sha256 equals the manifest entry). It holds no local path, user or machine name, so nothing was redacted (its `@` characters are matrix products) | `e6ff9a2130d5d70acb80b110e8d7c9b6301a2703340fbc41431d088403fb96c3` |
| `files/literature_check_arxiv.py` | the arXiv metadata search of Section 7: `python3 -I literature_check_arxiv.py <arxiv_metadata.parquet> <out.csv>` | `fed8da1d1b405cf4cf9851371f42d147292f0eef4c430aaa45554a2580c17268` |
| `files/literature_check_arxiv.csv` | its output: each identifier or name, number of papers and their arXiv ids (all 0) | `6d1fbb1bdc8af7a4b5a3169d262710453141ee955d5d1343088a5bd0a0519012` |
| `files/sciscape/agents.json` | the AI tool and model per role, with the basis for each | `de1804b39d6ddf4b4fae8b93e454273b4805accc9e49f1f19c90b35fbf2d725a` |
| `LICENSE` | SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

The stage-09 script `prereg/scripts/v14_secondary.py` (sha256 `a316411d370e3038d019889c858f7d2d4a90c42ced63393a438b279398752173`),
the four ephemeris modules (`ephem_v14.py`, `secondary_ephem.py`, `dr3eb_ephem.py` and `ephem_all.py`) and the twoclock
package are not shipped: the script, the ephemeris modules and the twoclock command-line module hold local paths. They
are identified by sha256 against the pre-registration's frozen manifest in `files/project_files_sha256.csv`; the
twoclock package is documented in d4603e78.

## 9. Data sources and provenance

- **Gaia DR4** (ESA; CC BY-NC 3.0 IGO): epoch astrometry and epoch photometry of the 33 sources listed in
  `release/runs/release_s09copy/secondary/fetch_ids_dr3.txt`, fetched by the project's release-day fetch tool on
  7 December 2026 (Section 2). To re-fetch: map the DR3 identifiers with `gaiadr4.dr3_neighbourhood`, then request
  DataLink `EPOCH_ASTROMETRY` and `EPOCH_PHOTOMETRY` (data structure `DATAMODEL_GAIA`) for the DR4 identifiers in
  `files/x4_twoclock_fits.csv` and `files/x2_x7_singleclock_fits.csv`. No Gaia archive column, per-epoch value or
  catalogue value is shipped. The tables hold identifiers, names and values computed by the project's frozen code:
  S/N, fitted shift vectors with their errors, limits, test p-values, error scales, scramble fractions, orbit period
  medians and flags. The batch columns `g_mag`, `n_obs`, `esn`, `chi2_dof` and `oot_uwe` and the per-clock static D
  vectors are left out. The per-CCD residuals file of EPIC 212302722 (Gaia per-epoch values) was read to compute the
  shares in Section 4.1 and is not shipped.
- **Gaia DR3** (ESA; CC BY-NC 3.0 IGO): source identifiers; parallaxes (the Kepler prior of the X4 orbit mode, taken
  from the X4 input table); `vari_eclipsing_binary` periods (clock A of the six VIM and EB x NSS systems, and
  the X7 ephemerides) and, for 4476037933179174144, the full DR3 eclipsing-binary model (Mowlavi et al. 2023, A&A
  674, A16); timing anchors inside the project's ephemerides. No DR3 value is shipped.
- **ExoFOP TOI table** (via the transit-clock lane's target list): periods and epochs of TOI-319.01 and TOI-2203.01,
  refined on TESS inside the project's ephemerides; their ExoFOP status entries are quoted in prose from the lane's
  report (Section 2). No value is shipped.
- **VizieR, Ziegler et al. (2021), catalogue J/AJ/162/192** (SOAR TESS survey II; read by the lane from a VizieR
  mirror on 21 November 2026, per its metadata file): the separation (120 mas) and position angle (76.3 deg) of
  TOI-319.01's companion, quoted in prose in Section 4.3. To re-fetch: VizieR catalogue J/AJ/162/192
  (doi:10.26093/cds/vizier.51620192). No value is shipped.
- **TESS** (MAST), **ASAS-SN**, **ZTF** (IRSA) and **Kepler** (MAST): only inside the project's pre-DR4 ephemerides;
  no value is used directly or shipped.
- **Names** of the systems come from the project's target table, which takes them from the published catalogues and
  surveys named in 72c16f98. Its labels "WDS 17103-7940" and "WDS 07456-3110" are Multiple Star Catalog codes
  (Section 4.2).
- **Literature and catalogues read by the project's context reader (post hoc, 7 December 2026; Section 4.2):**
  Zasche, Henzl and Mašek (2022; doi:10.1051/0004-6361/202243723, arXiv:2205.03934); the Multiple Star Catalog
  (Tokovinin 2018, doi:10.3847/1538-4365/aaa1a5, arXiv:1712.04750; VizieR J/ApJS/235/6, December 2023 version); the
  WDS (a copy on a VizieR mirror, searched with no match for the four detections); the Tycho Double Star Catalogue
  (I/276) and VSX (B/vsx) on the same mirror; Bailer-Jones et al. (2021, doi:10.3847/1538-3881/abd806) distances;
  Rowan et al. (2023, doi:10.1093/mnras/stad021, arXiv:2210.06486); the Gaia DR3 eclipsing-binary catalogue (Mowlavi
  et al. 2023, doi:10.1051/0004-6361/202245330, arXiv:2211.00929); K2 eclipsing-binary catalogues; an unrefereed
  2025 master's thesis on V674 Pup (A. Richterková 2025, "Study of multiple stellar systems", Mgr. (master's)
  thesis, Masaryk University, https://astro.physics.muni.cz/download/documents/mgr/dprichterkova.pdf; its Masaryk
  University record handle, https://is.muni.cz/th/npg5a/, is attested only through a citation in J. Kolář's 2025 PhD
  thesis at Masaryk University and was not opened); and J. Kolář's 2025 PhD thesis (Masaryk University,
  https://astro.physics.muni.cz/download/documents/phd/diskolar.pdf). Its full
  source list, including the K2 catalogues of Barros et al. 2016 and Kruse et al. 2019 and the KELT table of
  Oelkers et al. 2018, is in its report (`docs/explore/stage09_x4_coord_20261207/deepdive_reports/context_report.txt`,
  not shipped). It identified Kolář et al. (2025,
  MNRAS 538, 1160; doi:10.1093/mnras/staf364, from a web search by a review agent of the publishing hub; not in the
  local arXiv metadata copy) but did not open it. These sources enter this record only in words, as the context reader's own
  order-of-magnitude estimates (au, yr) and as one rounded magnitude difference (about 0.6 mag, Section 4.2) derived
  from the Multiple Star Catalog's estimated magnitudes; no catalogue value is quoted or shipped.
- The sha256 of every project file read or hashed (as it is in the project, computed on 7 December 2026; the four
  post hoc reports on 8 December) is in
  `files/project_files_sha256.csv`: for example `exploratory.json`
  `8dbeb76b4366ac4d5ab939c9b5258824b27ed4102ce0eb6adafd622cf0df1588`, `batch_summary.csv`
  `2ec5bdd4ac0f4148eb5d7bdf634c3bc50eb470eff048ed5b10d556ae07193941`, and the runner code `v14_secondary.py`
  `a316411d370e3038d019889c858f7d2d4a90c42ced63393a438b279398752173` and `v14_singleclock.py`
  `e6ff9a2130d5d70acb80b110e8d7c9b6301a2703340fbc41431d088403fb96c3`.
- The project's answers to the publishing hub for this record (7 December 2026, received by 23:26 UTC) supplied the
  EPIC 212302722 and TOI-2203.01 items, the plan line numbers and the reporting points. Every number taken from them
  was recomputed from the project's files; the project's ratings and readings are attributed to it in the text. Two
  later messages, the TOI-2203.01 recheck (received after 23:48 UTC on 7 December) and the X4 deep dive (received at
  about 00:01 UTC on 8 December), point to the project's reports `docs/explore/hubchecks_20261207/toi2203_recheck_report.txt`
  and `docs/explore/stage09_x4_coord_20261207/deepdive_reports/{audit,skeptic,context}_report.txt`, whose sha256 are
  in `files/project_files_sha256.csv`. The numbers of Sections 4.2 and 4.3 were checked against those reports, and
  some against the project's output files (Section 5). The project's fact-check of this draft (8 December 2026;
  `docs/explore/hubchecks_20261207/stage09_factcheck_20261208.txt`, sha256
  `5df5ca3d95ed0b0598add8043c1cf4517eaec49fd40121fb9d8bd3f229cdce7c`, not shipped and not in
  `files/project_files_sha256.csv`) supplied the findings of the last change-log entry; the hub checked them against the
  project's files they cite (the DR3-to-DR4 map, the target table, the ephemeris module headers, plan lines, the
  skeptic's and auditor's outputs, the operations log, the chance table and the shipped tables) before applying
  them, and reports the fact-check's web answer about the thesis record handle only as an unverified citation. The skeptic's and context reader's reports also hold Gaia DR3
  and DR4 catalogue values (distances, RUWE, excess noise, image-shape parameters, solution parameters); none is
  quoted here: Section 4.2 gives only differences, comparisons in words and the project's own computed values.

## 10. Use of AI

AI agents (Claude Code) did the analysis, the checks and the writing. The analysis project's AI agents wrote the
runner code and froze it before DR4, and ran stage 09 on 7 December 2026. The files record two human acts in this
chain: the project lead's pre-DR4 approval of deviation row R-1 (the byte-preserving split used in the second pass
of the fit step), as de487d9a discloses, and the project owner's instruction of 7 December to proceed with the
remaining registered analyses, recorded in a6fa2ef8; the runs themselves were started by AI agents. After the run,
the project's AI agents (two readers and two checkers) checked the EPIC 212302722 and TOI-2203.01 items and sent the
answers this record uses; a further project agent rechecked the TOI-2203.01 coincidence, and three project agents (an
auditor, a skeptic and a context reader) ran the post hoc deep dive of Section 4.2. An AI agent of the
publishing hub drafted this record: it read the code and outputs, built the tables by script and computed the
hashes. Two independent AI review agents of the publishing hub then checked the draft against the project's files
(numbers, hashes, code claims, quotes of the cited records, licence and privacy, and consistency with the project's
answers). A further hub agent applied their findings after checking each against the files: it recomputed the
EPIC 212302722 censoring shares, transit list and window-free Fisher p from the per-CCD residuals file, the
0.37 mas coincidence and the X2 S/N of a 120 mas shift, ran the arXiv metadata check, and rebuilt the tables and
hashes. On 8 December an AI agent of the publishing hub applied the project's recheck and deep dive (Sections 4.2
and 4.3), checked the numbers it used against the project's reports and output files, released the TOI-2203.01 D and
rebuilt the tables and hashes. AI review agents of the publishing hub then checked that update against the
project's reports and files, and a further hub agent applied their findings after checking each. Later on
8 December the analysis project's own fact-check agents (three range checkers, a question-answerer, a web answerer
for the V674 Pup thesis record and a verifier) checked the draft against the project's files and reported no
blocking finding, 14 findings to fix and 25 minor ones; an AI agent of the publishing hub applied all 39, using the
project's files to check and complete them (Section 12); an AI review of that round by the publishing hub found
further points, which a hub agent applied after checking each against the files. The deep dive is the project's own adversarial check of
the four X4 detections (its audit also recomputed the two near-threshold rows); apart from the TOI-2203.01 recheck
and reruns that reproduced the X2 fits (Section 4.3), no independent or adversarial check of the X2 and X7 outputs
or of the other 17 fitted X4 rows has been reported. The model per role is in `files/sciscape/agents.json`: every
agent named here ran claude-opus-5-5, except the project's fact-check agents, whose model is not stated in their
output and was not checked. For the project's agents of 7 December
(stage 09, the post hoc checks and the deep dive) the basis is the hub's check of the project's session records for
that day, in which every model field is claude-opus-5-5; for the hub's own agents it is the hub's session records
of 7 and 8 December, in which every model field is claude-opus-5-5; the runner code was written by claude-opus-5-5
agents as de487d9a states. No person reviewed the record before publication. The publishing hub signs and publishes it under
the owner's standing authorization. No person who works on the project is named in this record.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
processed by the Gaia Data Processing and Analysis Consortium (DPAC,
https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1,
doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1,
doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia
Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The
providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

The project's ephemerides used these data; nothing from them is shipped here.

- **TESS and MAST.** This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555. TESS: Ricker et al. 2015, JATIS 1, 014003, doi:10.1117/1.JATIS.1.1.014003.
- **Kepler and MAST.** The Kepler quarter anchors of two ephemerides come from NASA's Kepler mission. The project's
  record fe177d1c acknowledges these data as follows: "This record uses data from NASA's Kepler and K2 missions,
  obtained from the Mikulski Archive for Space Telescopes (MAST). MAST terms: 'Most data hosted at MAST are in the
  public domain. Per NASA policy, they are licensed under CC0' (https://archive.stsci.edu/publishing/data-use)."
- **ZTF.** Based on observations obtained with the Samuel Oschin Telescope 48-inch and the 60-inch Telescope at the
  Palomar Observatory as part of the Zwicky Transient Facility project. This research has made use of the NASA/IPAC
  Infrared Science Archive, which is funded by the National Aeronautics and Space Administration and operated by the
  California Institute of Technology (terms: https://irsa.ipac.caltech.edu/data_use_terms.html). ZTF: Bellm et al.
  2019, PASP 131, 018002, doi:10.1088/1538-3873/aaecbe.
- **ASAS-SN.** ASAS-SN asks that its light curves be credited by citing Shappee et al. 2014 (ApJ 788, 48,
  doi:10.1088/0004-637X/788/1/48) and Kochanek et al. 2017 (PASP 129, 104502, doi:10.1088/1538-3873/aa80d9), as
  quoted in the project's record sci:sha256:65a6d1bac1fc2fd74bf4243ae2506ffffcfd231468e454b8690019b7d39b8774.
- **NASA Exoplanet Archive and ExoFOP.** NASA Exoplanet Archive (https://exoplanetarchive.ipac.caltech.edu) and
  ExoFOP (https://exofop.ipac.caltech.edu/tess/): "This research has made use of the NASA Exoplanet Archive, which is
  operated by the California Institute of Technology, under contract with the National Aeronautics and Space
  Administration under the Exoplanet Exploration Program." The archive asks users to cite Christiansen et al. (2025,
  PSJ; doi:10.3847/PSJ/ade3c2). ExoFOP's DOI is 10.26134/ExoFOP5. ExoFOP's terms pages were not checked for this
  record. This record ships only TOI names from them; the TOI periods and epochs enter only the project's
  ephemerides, and two status entries are quoted in prose from the lane's report.
- **VizieR.** This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23.
  Catalogues used: Ziegler et al. (2021), SOAR TESS survey II, VizieR J/AJ/162/192 (doi:10.26093/cds/vizier.51620192);
  the Multiple Star Catalog (MSC, J/ApJS/235/6), the WDS (B/wds), the Tycho Double Star Catalogue (I/276) and VSX
  (B/vsx), read by the project's context reader.
- **Washington Double Star Catalog.** The project's context reader searched a copy of the WDS on a VizieR mirror and
  found no entry for the four X4 detections; the "WDS"-style labels of two of them in the project's target table are
  Multiple Star Catalog codes, not WDS designations. This research has made use of the Washington Double Star
  Catalog maintained at the U.S. Naval Observatory. (WDS: Mason et al. 2001, AJ 122, 3466, doi:10.1086/323920.) No
  WDS value is shipped.
- **Multiple Star Catalog.** The project's context reader read the Multiple Star Catalog (Tokovinin 2018, ApJS 235,
  6, doi:10.3847/1538-4365/aaa1a5) through VizieR (J/ApJS/235/6). Only one rounded difference of its estimated
  magnitudes (about 0.6 mag, Section 4.2) is given; no catalogue value is quoted or shipped.
- **VSX.** This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO,
  Cambridge, Massachusetts, USA. The project's context reader read it through a VizieR mirror (B/vsx); no value from
  it is quoted or shipped.
- **Tycho Double Star Catalogue.** Read by the project's context reader through a VizieR mirror (I/276); no value from
  it is quoted or shipped.
- **Gaia DR3 eclipsing-binary catalogue.** Mowlavi et al. 2023, A&A 674, A16 (doi:10.1051/0004-6361/202245330,
  arXiv:2211.00929): the clock of one X7 system (DR3 4476037933179174144) and the source of the DR3 periods of clock A
  of the six VIM and EB x NSS systems.

## 12. Change log

- v1 (draft), 7 December 2026: first version, written from the project's files and its answers; two independent AI
  review agents of the publishing hub checked it, and a hub agent applied their findings after checking each against
  the project's files (arXiv metadata check at 23:46 UTC). The TOI-2203.01 D was withheld pending the project's check.
- v1 (draft, post hoc update), 8 December 2026, about 01:06-01:13 UTC (file times): the project's TOI-2203.01
  recheck and X4 deep dive applied. The TOI-2203.01 D is released in `files/build_tables.py`, `files/x2_x7_singleclock_fits.csv` and the X2
  table, and every "withheld/pending" caveat is replaced by the check's result (chance; the D is noise; Section 4.3).
  New Section 4.2 (the deep dive: audit, robustness of J113426, the three fragile detections, literature context,
  and the skeptic's post hoc speckle prediction); Sections 4.3-4.5 renumbered. The title, status box and abstract now
  say 4 of 25 detected (23 fitted), one robust and three fragile, and no claim beyond Gaia until resolved imaging. The
  "WDS" labels of TIC 384707815 and V674 Pup are described as Multiple Star Catalog codes (Sections 4.1, 4.2, 8, 9
  and 11; the WDS citation reason changed); citations of Zasche, Henzl and Mašek (2022), the Multiple Star Catalog
  (Tokovinin 2018) and Bailer-Jones et al. (2021) added. `files/sciscape/agents.json`: the model of the stage-09 run
  and of the hub's review agents is now claude-opus-5-5, and roles for the project's post hoc checks, its deep dive
  and this update were added. `files/project_files_sha256.csv` gains the four post hoc reports (67 rows; the other 63
  hashes are unchanged). Changed hashes are in Section 8.
- v1 (draft, review of the update), 8 December 2026, from about 02:06 UTC: AI review agents of the publishing hub
  checked the update, and a hub agent applied their findings after checking each against the project's reports, code
  and files. Section 4.3 now gives the recheck's chance for the TOI-2203.01 match itself (0.27 %) before the 65 % for
  close pairs in general, and says that the X4 fits ran in a separate process before X2. The abstract and Section 6
  give EPIC 212302722's fragility as the disagreeing mission halves, with the 69 % share of clock-A information on
  AGIS-rejected CCDs as a caveat (a fit without them keeps the signal). The title labels the robust/fragile split as
  post hoc and the X2 and X7 limits as uncalibrated. Section 3.2 now includes the LSF-response systematic covariance
  of the headline. The status box and Sections 5 and 10 note the re-runs of the X2 fits. Section 4.2: light-split
  and image-model caveats for J113426, "late-B and A-type" instead of "B-type", the DR4 catalogue note of Section 5,
  attributions to the auditor and context reader, and only the epoch-astrometry files as rewritten at 10:38:54 UTC.
  Richterková (2025) is cited by name (README and `sci.json`); UWE is defined; the VizieR acknowledgement lists the
  MSC and the WDS; "7-8 December" for the recheck is now 7 December (also in `files/build_tables.py` and the role
  column of `files/project_files_sha256.csv`, whose hashes are unchanged); `files/sciscape/agents.json` gains the
  role of this round. Changed hashes are in Section 8.
- v1 (draft, fact-check round), 8 December 2026, from 04:00 UTC: the analysis project's fact-check of the draft
  (no blocking finding, 14 to fix, 25 minor) applied by an AI agent of the publishing hub after checking them against
  the project's files they cite. Status box: the independent part of the audit is described as partial; R1 and R2 are described
  as registered for the binding analysis's claims, not for X4 (also Sections 3.2, 4.1, 5 and 6, where no registered
  fit addresses the drift flag); EPIC 212302722's halves are labelled post hoc fits with formal S/N 5.9 and 2.6,
  against the frozen time-split test's p 0.10 (also Sections 4.2 and 6 and the abstract); the J113426 speckle
  prediction now pairs PA 283 deg with the fitted light split and 103 deg with the Multiple Star Catalog's, and gives
  the separation as raw, with the plan-scale 47-52 mas (also the title, "raw 37.5 mas", and the abstract). Section 2:
  4 of the 33 DR3 sources have two DR4 candidates (adding V994 Her, with its bright companion, the X7 target DR3
  4476037933179174144 and KIC 7622486), and DR3 4476037933179174144 has no TESS light curve. Sections 3.3 and 6: the
  plan's and runner's label for X2 claims a static-bias correction that the code does not make. Section 4.2: light shares assume no third light and are
  not determined in the orbit headline; 39.2 (not 39.3) mas; the auditor's 10.09 against the stored 9.97; the
  skeptic's 0.15 against 1.3 mas point; the auditor's rewrite finding as reported; Kolář et al. (2025) named as
  identified but not opened. Section 4.3: the 65 % look-elsewhere chance is split into its X7 and X2 parts. Section 6:
  scramble counts restated. Section 7: the arXiv search covered 10 of the 30 systems; the script's later save time
  noted and the search re-run with identical output. Sections 9 and 11: the Tycho Double Star Catalogue, VSX (with its
  acknowledgement), Rowan et al. (2023), Mowlavi et al. (2023; also cited in `sci.json`) and the thesis record handle
  (attested only through a citation) added; Section 9 also gives the fact-check file's path and sha256. Section 8: the
  ephemeris modules are listed as not shipped.
  `files/build_tables.py` no longer loads the unused `group` column and names the target-table columns read; the
  rebuilt `files/project_files_sha256.csv` differs only in that row's role text. Smaller wording fixes in Sections 2,
  3.1, 4.1, 4.2, 5, 7, 10 and 11, and one earlier change-log entry's section list corrected. `files/sciscape/agents.json`
  gains this round's role. Changed hashes are in Section 8.
- v1 (draft, review of the fact-check round), 8 December 2026, from about 06:10 UTC: an AI review of the fact-check
  round by the publishing hub, applied by a hub agent after checking each point against the project's files and code.
  V994 Her's bright companion is described as about an arcsecond away (Sections 2 and 6); the status box pairs PA
  103 deg with the Multiple Star Catalog's light split; Section 3.2 says that the time-split halves are estimated in
  one fit; Section 4.2's scale bullet calls 37.5 mas raw; Section 4.3 no longer repeats the X2 chances; Section 8's
  row for `files/project_files_sha256.csv` no longer says that a hash was carried over (the shipped script
  reproduces every row); Section 9 gives the DOI of Kolář et al. (2025) and the URL of J. Kolář's PhD thesis;
  Section 10 and `files/sciscape/agents.json` give the basis for the hub's own agents, and agents.json gains this
  round's role; the abstract again calls the earlier S/N estimate unregistered (two phrases shortened to fit). No
  table changed. Changed hashes are in Section 8.
