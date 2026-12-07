# Pre-registration frozen before the lane requested Gaia DR4 epoch data: DR4 photometry and XP spectra at 63 Gaia transits within 2 min of catalogued TESS flares on 56 stars, 13 forecast detectable

> **What this is.** A pre-registration. It records the frozen rule of the project's "flaresync" lane: a test, still
> to be run, of whether Gaia Data Release 4 (DR4) catches stellar flares that NASA's TESS satellite saw in progress
> at the moment Gaia observed the star. It holds no DR4 measurement and no result.
>
> **What is frozen.** The rule file `rule.json` (frozen 2 December 2026, 15:57:13 UTC) and three amendments
> (17:05:42 UTC and 18:08:49 UTC on 2 December, 01:37:49 UTC on 3 December). On 4 December a transport departure
> (FS-T1: how the frozen data requests are split into smaller requests), the fetch code and the whole scoring code
> were frozen and sealed (17:37:42 UTC by the file times; logged at 17:38:06 UTC). Section 3.6 lists every frozen file
> with its sha256, so that a later result can be checked against it. All times are the project's own file times and
> stamps; this record is the first external commitment to these hashes.
>
> **The main caveat: a not-pre-registered episode.** At 00:33:26 UTC on 3 December the project recorded this lane as
> *not pre-registered*, because its third amendment could not be frozen under the project's own stopping rule. That
> record said the files frozen so far "are not a pre-registration that any DR4 result can be scored against". About
> one minute later (00:34:22 UTC) the project's main AI session wrote a ruling that settled the open item, overrode
> that stopping rule once and reused the same files. The amendment was then checked and frozen at 01:37:49 UTC, and the
> earlier record was marked superseded. Of the eight needs that record listed for a future pre-registration, two were
> not met at the freeze and two only in part (section 3.5). On 4 December the transport departure FS-T1, which the project's own readiness
> checker called "an amendment in substance", was adopted after the ruling had ended the amendment loop. All of this
> came before this lane requested any DR4 data; no file shows that it read any (section 3.5).
>
> **Second caveat: DR4 catalogue rows of 18 of the lane's stars are on the project's disk.** Another lane of the same
> project (its DR4 engine) downloaded DR4 astrometric-orbit rows and gaia_source rows (mean magnitudes, ruwe, teff and
> similar; no epoch data) that include 18 of the lane's 100 stars: 10 targets, among them the stars of the powered
> transits T41 and T45, and 8 null stars. The rows of 3 of them arrived on 2 December before `rule.json` was frozen;
> the rest arrived on 3 and 4 December, after amendment 3 and before FS-T1 was frozen. No file shows that this lane
> read them (section 3.5).
>
> **Forecast.** 63 in-flare Gaia transits (62 scoring units) of 59 flares on 56 stars; 13 transits (12 units) are
> forecast to be strong enough to detect in Gaia's G band. The positive control, TIC 406277015, is predicted to show a
> G-band excess of 0.316 to 0.528 (relative flux). Five kill tests, an ensemble gate and a stop rule decide the
> outcome. On 7 December 2026 no DR4 request had been made for the lane (section 3.5).

## 1. Question

Gaia scans each star many times. DR4 (released 2 December 2026) publishes, for each scan ("transit"), the per-CCD
photometry and a low-resolution BP/RP ("XP") spectrum from 330 to 1050 nm. TESS recorded the light curves of many
flaring stars at 2-minute cadence in the same years. When a Gaia transit falls inside a flare that TESS recorded, TESS
tells how bright the flare was at that moment, and DR4 can give the flare's colour and spectrum at that moment.

The lane asks:
1. Does DR4 keep the in-flare transits, with fluxes that agree with what TESS predicts (test K1), and the XP spectra
   (test K2)?
2. Does DR4 show the flare itself: the positive control (K3) and, on the transits forecast to be detectable, a
   3-sigma excess in both G and BP on at least 70% of them (gate G_ens)?
3. Do the controls stay quiet: the same stars one day earlier or later (K4) and matched non-flare stars (K5)?
4. If the gates pass: what is the flare-only XP spectrum at a TESS-measured flare phase and energy?

## 2. Data

- **Flares.** The TESS 2-minute flare catalogue of Yang et al. (2023, A&A 669, A15; VizieR J/A+A/669/A15), sectors
  1 to 30. Not shipped (journal catalogue). The rule keeps flares that peak before the end of the DR4 data span
  (BTJD 1869.41).
- **Gaia observation times.** Predicted with the project's model of Gaia's nominal scanning law (own computed; shipped
  in `files/tables/`).
- **TESS light curves.** SPOC 2-minute light curves from the public MAST bucket (the 60 files listed in
  `files/tables/lc_files.csv` for the targets and slides, and 29 for the null transits). Keys and file sha256 are in
  `files/tables/lc_files.csv` and `files/tables/null_tess.csv`.
- **Stars and colours.** TESS Input Catalog (TIC) v8.2 rows from MAST, which carry the Gaia DR2 identifier and Gaia
  DR2 photometry. The TIC columns are removed from the shipped tables. The shipped kappa factors and predicted excesses,
  however, are an exact function of each star's Gaia DR2 colours, so they stay under ESA's terms (section 8).
- **Null-star pool.** The TESS sector 1 to 20 2-minute target lists (20 files) and TIC rows for 8,190 candidates.
- **Passbands.** Gaia EDR3 passbands and zero points: byte copies of the files `passband.dat` and `zeropt.dat` of the
  VizieR catalogue J/A+A/649/A3 (Riello et al. 2021, A&A 649, A3). The TESS response function v2.0 (dated 2020/07/30)
  of the TESS Payload Operations Center at MIT. Not shipped.
- **Gaia DR4 documentation.** 23 pages of ESA's DR4 documentation, fetched on 2 December 2026 between 19:10:21 and
  19:25:10 UTC. Amendment 3 classifies every DR4 flag from these pages. This was the lane's only contact with an ESA
  host. Verbatim quotations of these pages are removed from the shipped copy of amendment 3 (section 8).
- **Gaia DR4 data.** None used by this lane. The rule's six data requests (calls C1 to C6) have not been made. Another
  lane of the project holds DR4 catalogue rows (no epoch data) of 18 of the lane's stars. The frozen texts take every
  datum from the lane's own calls (amendment 2 D2), so these rows enter no test (section 3.5).

## 3. Methods: the frozen rule

`rule.json` and amendments 1 to 3 bind together; where they differ, the later amendment binds. The project's
summary note is not binding. This section summarises them; the files in `files/frozen/` give the full text.

### 3.1 Targets and controls (rule.json)

- **In-flare transits.** Yang et al. flares crossed with predicted Gaia field-of-view transits that fall between the
  flare start minus 2 minutes and the flare end plus 2 minutes: **63 transits of 59 flares on 56 stars**. 17 of them
  are on flares with peak amplitude of at least 0.1, and 19 fall in the rise phase. 7 lie only in the 2-minute pads
  (T03, T06, T11 and T13 before the flare start, which are among the 19 in the rise; T20, T32 and T53 after the flare
  end). 58 of 63 have a usable TESS flux at the transit.
- **Instrumental suspects.** The rule names six transits whose TESS signal may be instrumental (T16, T37, T48, T49,
  T30, T44: TESS quality flags, a momentum-dump gap, or a start that coincides with flares on unrelated stars). They
  stay among the 62 scoring units. For the five of them without a usable TESS flux (all but T37), the frozen upper
  band is the catalogue peak amplitude (`rule.json` tess_measurement.not_ok_policy), and they are not in the powered
  set.
- **Blend.** TIC 327015234 and TIC 327015315 are 30.1" apart and show the same flare in both TESS apertures. Gaia
  resolves them; they count as one unit, so the 63 transits are 62 scoring units.
- **Positive control.** TIC 406277015 (Gaia DR2 6409848126430574592), transit T56, 18.04 minutes after the flare
  peak. TESS measures A_T = 0.188 (0.180 to 0.206) at that moment. The predicted G excess is 0.316 to 0.528 (0.384
  at 9,000 K). It passes if DR4 G shows the transit, the excess is at least 3 sigma_q, and it lies inside
  [0.158026 - 2 sigma, 1.055772 + 2 sigma].
- **Time-slide controls.** 13 transits of the same stars one day before or after the flare (8 stars); 5 of them
  are forecast to be detectable at the slid time.
- **Null stars.** 44 stars without a catalogued flare, matched to the targets in TESS magnitude and colour (random
  seed 20261202); 99 of their predicted transits have TESS coverage (on 17 null stars).
- **Side table.** Ca II infrared-triplet response from RVS epoch spectra for 25 of 29 eligible stars (no kill test;
  no claim about stellar mass ejections).

### 3.2 Prediction and measurement

- **TESS side.** A_T = F/B - 1 at the predicted Gaia time, F from the PDCSAP flux interpolated between the two
  nearest 2-minute cadences, B a clipped linear baseline within 0.25 d that excludes every catalogued flare of the
  star. An envelope covers the 2-minute smearing.
- **Gaia prediction.** P_X = kappa_X(T_fl) x A_T for flare temperatures of 7,000 to 15,000 K, where kappa_X converts
  a TESS-band excess into band X (G, BP, RP) for a blackbody flare on that star. The consistency window is
  [min(0.5 P_lo, 2 P_lo) - 2 sigma, max(2 P_hi, 0.5 P_hi) + 2 sigma].
- **Observed excess.** dX = f/Q - 1, with Q the median flux of the star's quiescent DR4 epochs, and sigma_q from the
  scatter and errors of those epochs.
- **Detectable ("powered").** Binding: tess_ok and 0.5 P_G,lo >= 3 sigma_q, with sigma_q from quiescent DR4 epochs
  only, fixed before any in-flare epoch is looked at. Forecast with a nominal noise model: **13 transits** (T03, T07, T24, T27,
  T28, T29, T35, T41, T45, T46, T50, T56, T60), **12 units** after the blend is collapsed.

### 3.3 Tests (amendment 2 forms)

| test | rule (62 units unless stated) |
|---|---|
| K1 presence | KILL if fewer than half of the units are DR4-present, not rejected, and inside their TESS window (no significance needed). With nothing undecided: PASS iff at least 31 of 62 succeed |
| K2 XP presence | KILL iff the XP spectrum is missing or rejected for at least 32 units |
| K3 positive control | KILL if the positive control fails (3.1). Only a K3 KILL can stop the data requests |
| G_ens | among the powered units, at least 70% with a 3-sigma G and BP excess (9 of 12 if 12 are powered); fewer than 5 powered: reported as underpowered |
| K4 slides | KILL if at least 3 of the slide controls show a 3-sigma positive G excess, or at least 3 of the 5 slid-powered ones show an excess inside their slid window (11 of the 13 controls have a G source) |
| K5 nulls | KILL if the null stars show the effect: (a) a G-and-BP excess rate above 5% (it cannot kill, since no null star has a G source), or (b) more than 10% (and at least 3) of the TESS-covered null transits with a 3-sigma BP excess where TESS shows none |
| stop_not_kill | if at least 13 of 62 units have no DR4 epochs at all, the lane is NOT EVALUABLE (not killed) |

Amendment 2 adds a fail-closed catch-all: data lost to a failed request are "not evaluable" and leave the count; data
that DR4 lacks or rejects are failures; any case the texts do not score one way is UNDECIDED, which never passes and
never kills. Lane verdicts L1 to L7 combine the tests. A PASSED lane allows the claims in `rule.json` claim_wording.

### 3.4 What each amendment changed

- **Amendment 1** (2 December, 17:05:42 UTC). K1 becomes a presence test with no significance requirement; the
  flare-signal tests are K3 and G_ens; every test except K3 is scored once, after call C5; no request is made to
  another project to fetch the lane's stars (decision D1). Four deviations from the lane's brief (DEV-1 to DEV-4)
  approved.
- **Amendment 2** (18:08:49 UTC). Scoring units, data sources fixed by plan, call status, flag classes, datum states,
  the catch-all and the lane verdicts (3.3).
- **Amendment 3** (3 December, 01:37:49 UTC). The data-model amendment, written from the saved documentation only: a
  table of 162 flag rows (99 NONE, 33 REJECTION, 3 VARIABILITY/OUTLIER, 27 UNCLASSIFIED), parameters P1 to P13 (for
  example, the BP datum is the sum of all 60 served BP samples, masked samples included), errata, 12 items the
  documentation does not fix, and 9 known UNDECIDED cases. The wavelength-dependent products (blackbody fits, Balmer
  fraction) are NOT EVALUABLE as pre-registered; any such fit will be labelled post hoc. Every request asks for the
  Gaia data model with no fallback. Its draft went through six revisions (section 3.5).
- **Transport departure FS-T1** (frozen and sealed 4 December, 17:37:42 UTC by the file times; logged 17:38:06 UTC).
  On 3 and 4 December the DR4 server cut multi-id requests at about 300 s and dropped many requests about 10 s after submission (metadata of other lanes). Under the
  frozen transport (25 ids per request, a cap of 8 requests) the first call would likely fail and the lane would end
  INCOMPLETE. FS-T1 sends each frozen call as consecutive sub-calls of K ids (K from 1 to 8, set once from a probe
  time), classes failed requests by elapsed time, replaces the 8-request cap by 3S + 8 (S sub-calls), adds a start
  gate on the drop rate, and states how texts that name "a call" read under sub-calls. It keeps the ids, their order,
  the products and every test. It adds one reading pair (R-H): a sub-call whose reply may mean "no data" is scored
  both as not evaluable and as empty; where the two differ the result is UNDECIDED. FS-T1 lists 33 frozen texts of
  `rule.json` and amendments 1 to 3 that it departs from (its section 12), six of them in amendment 3. The frozen file
  still carries its draft title ("DRAFT; adopted by FS-B1, freeze pending"); its freeze is shown by its `.sha256`
  sibling and the seal files (17:37:42 UTC) and by the progress-log line of 17:38:06 UTC.
- **Decisions of 4 December** (files in `files/decisions/`): D-A to D-F (slot order, run stops, transport, build,
  RVS column map, approval of the positive control at A_T = 0.188 rather than the peak 0.35); FS-B1 to FS-B6 (FS-T1
  values; a fallback probe; foreign rows scored both ways; the whole binding scorer built before any DR4 read by the
  lane); FS-C1 to FS-C4 (the null-transit TESS table built from TESS data only; readings accepted at the seal; freeze and
  seal).

### 3.5 Chronology, the not-pre-registered episode, and blindness

All times UTC. Times come from the files' own `date -u` stamps or from file modification times. All of them are local
file times and stamps written by the project's AI agents. No hash of the frozen files was published or externally
timestamped before this record, which is their first external commitment. (A public progress note of 4 December said
the lane was frozen and sealed, but gave no hash.)

| time | event | source |
|---|---|---|
| 2 Dec 11:10:18-11:13:06 | another lane of the project (its DR4 engine) downloads DR4 `nss_two_body_orbit` rows by source_id range; they include 3 of this lane's 100 stars (2 null stars, 1 target). Catalogue rows, no epoch data | engine fetch log (`files/blindness_check.json`) |
| 2 Dec 15:57:13 | `rule.json` frozen (mode 0444, `.sha256` sibling) | file time; `created_utc` |
| 2 Dec 17:05:42 | `amendment_1.json` frozen | file time; `written_utc` |
| 2 Dec 18:08:49 | `amendment_2.json` frozen | file time; `written_utc` |
| 2 Dec 19:10:21-19:25:10 | 23 DR4 documentation pages fetched; no other ESA request for the lane | amendment 3 `documentation_pages` |
| 2 Dec 19:39:14 to 23:34:36 | amendment 3 draft revisions 1 to 5 (19:39:14, 20:25:33, 21:45:15, 22:38:28, 23:34:36) | amendment 3 `revision` |
| 2 Dec 22:21:02 | main-session rulings 0 to 14 on revision 3, and a convergence rule: after one more revision, one check decides; if it finds a contradiction, one more small revision, "Then freeze, or record the lane as "not pre-registered" (no DR4 read for it)" | decision file 22:21 |
| 3 Dec 00:31:39 | check 8 of revision 5 saved: revision 5 contradicts ruling 2, `"ready": false` | `dma_check_final.json` file time |
| 3 Dec 00:33:26 | **`NOT_PREREGISTERED.md` recorded** under the convergence rule | its own stamp |
| 3 Dec 00:34:22 | **ruling 2'**: replaces ruling 2's integration sentences, overrides the convergence rule once, orders a freeze | decision file 00:34 (file time 00:34:36) |
| 3 Dec 00:40:23 | revision 6 drafted (text-only closures listed in ruling 2') | `drafted_utc` |
| 3 Dec 00:40:40-01:06:50 | enumeration of revision 6: all checks passed; equals revision 5 draw for draw. The enumeration hashes the draft but does not read its text, so this is not evidence that scoring is unchanged | `amendment_3_enumeration.json`; `dma_freeze_verify.json` |
| 3 Dec 01:07-01:34 | adversarial structural diff of revision 6 against revision 5: ok, no blocking item (saved to disk at 01:38:00) | project note section 11.3; `dma_freeze_verify.json` |
| 3 Dec 01:37:49 | **`amendment_3.json` frozen** (mode 0444, `.sha256` sibling) | `written_utc`; file time |
| 3 Dec 01:38:06 | line appended to `NOT_PREREGISTERED.md`: "SUPERSEDED by" the ruling file and `amendment_3.json` | its own stamp; file time |
| 3 Dec 14:16:02 to 4 Dec 02:53:09 | the DR4 engine downloads `nss_two_body_orbit` rows of 15 more of the lane's stars, then `gaia_source` rows of all 18 by IN-lists of their source_ids | engine fetch log (`files/blindness_check.json`) |
| 4 Dec 11:08:16-11:29:48 | read-only readiness audit and adversarial check: frozen files intact; not ready to fetch | `readiness_20261204/README.md` |
| 4 Dec 11:31:15 | decisions D-A to D-F | decision file |
| 4 Dec 14:50:50 | decisions FS-B1 to FS-B6 | decision file |
| 4 Dec 17:04:12 | decisions FS-C1 to FS-C4 | decision file |
| 4 Dec 17:06:57 | null-transit TESS table built (TESS data only) | file time |
| 4 Dec 17:37:42 | **FS-T1 frozen; fetch, probe and scorer code sealed**; pinned copies set read-only (logged at 17:38:06) | seal and `.sha256` file times; change times of the frozen files; project progress log |
| 7 Dec 10:07:06 | record builder: no DR4 request or grant file exists for the lane (below) | `files/blindness_check.json` |
| 7 Dec 10:34:47-10:40:21 | added checks after review: content scan of post-release project files, scratch-area logs, overlap with the DR4 engine tables (below) | `files/blindness_check.json` (`added_checks`) |

**What the episode was.** Amendment 3 had to say how DR4 flags and XP samples are read. Its last open item was the
masked XP samples (samples that the Gaia processing marks as outliers, for example cosmic rays; the documentation
calls them routine). Ruling 2 (22:21 UTC) said to leave them out of the BP sum. Revision 4 did that, and its check
found that routine masks would then block the flare test: in the project's synthetic Monte Carlo the nominal lane
passed in 651 of 2,000 scenarios, and in 0 with routine edge masks. Revision 5 summed all samples instead (1,954 of
2,000), but no ruling allowed that, and check 8 found the contradiction. The convergence rule then allowed only a
freeze or a "not pre-registered" record, and no ruling on the choice existed, so the lane was recorded as not
pre-registered (00:33:26 UTC).

**How the status was lifted.** At 00:34:22 UTC the main session wrote ruling 2' (masked samples are summed like the
others; a sample is usable if and only if its flux is finite; mask lists are information only) and stated: "The 22:21
convergence rule was a cost-control procedure, not a blindness condition." It overrode that rule once, said there
would be no further amendment loop, and allowed only text-only closures at the freeze; anything else would keep the
lane not pre-registered. Revision 6 made only those closures. The verifier's structural diff found no class, bit,
parameter, clause or scoring difference from revision 5. The enumeration, which hashes the draft but does not read
its text, reproduced revision 5 draw for draw; the evidence that scoring is unchanged is the verifier's structural
diff alone. `amendment_3.json` was then frozen. `NOT_PREREGISTERED.md` stays in the project as history.

Ruling 2' reversed what `NOT_PREREGISTERED.md` had said about the earlier frozen files: "They are not a
pre-registration that any DR4 result can be scored against. No result may be described as a pre-registered test of
them", and "Reading DR4 data for them would need a new main-session decision, and its results could not be called
pre-registered under these files." The ruling is that new main-session decision; it reuses `rule.json` and amendments
1 and 2 unchanged. `NOT_PREREGISTERED.md` also listed eight needs of a future pre-registration. Their state at the
freeze, as the files show it:

| need listed in `NOT_PREREGISTERED.md` | state at the freeze |
|---|---|
| 1. a written ruling on masked samples that weighs both risks | met: ruling 2' (check 7's blocked flare test against check 8's spurious-excess risk N3) |
| 2. rules for the documentation gaps (the flux a masked sample is served with; masked samples served non-finite or with null errors) | met as one-way scoring: NF12 and parameters P8 and P12 (a finite served value is summed; a non-finite one is not usable) |
| 3. a stated reason for the null-error rule (check 8 N4) | not met: amendment 3 records that N4 "is not among the closures the main session listed and is left as written" |
| 4. the checks saved on disk before the freeze | met: check 7 saved at 00:35:19, check 8 at 00:31:39 |
| 5. the known UNDECIDED cases listed in the frozen file | met: `known_undecided_cases_at_freeze` |
| 6. a clean adversarial check under the convergence rule's freeze condition | met only through check 8's conditional statement ("If the main session adopts (b) by its own written ruling ... I found no remaining case that gives a different PASS or KILL beyond the known UNDECIDED cases listed") and the structural diff of revision 6 against revision 5; there was no new full check of the frozen text |
| 7. blindness: freeze before any DR4 data of the lane's stars is read and before any C1 request or grant; a new data window | freeze before any request or grant by the lane: met. A new data window: not yet granted. DR4 catalogue rows of 18 of the stars were downloaded by another lane of the project (below) |
| 8. sample wavelengths fixed before the freeze, if SED fits are to count | not met: the fits are NOT EVALUABLE as pre-registered and any fit is post hoc (ruling 6) |

**What a reader should weigh.**
- The override was made by the same AI session that set the convergence rule, about one minute after the
  not-pre-registered record, and with knowledge of the synthetic pass rates of both choices. It used no DR4 data.
- Ruling 2' accepts a known risk, stated in the amendment: masked samples include cosmic rays, saturated samples,
  hot columns and crowding outliers, and summing them can create a spurious BP excess. In an assumed variant of check
  8 (one masked sample on 10% of all XP epochs, half of them a false hit), the lane was KILLED in 859 of 2,000
  scenarios (K5 KILL 823). With masks on 20% of epochs and every summed mask a false hit, it was KILLED in 2,000 of
  2,000. These rates are assumptions, not measurements. The null stars are scored the same way, so they measure this
  risk. The opposite risk is stated too (NF12): if DR4 serves masked samples as non-finite values, ruling 2' gains
  nothing over ruling 2 as written (with one such sample on 10% of all XP epochs the lane PASSED in 640 of 2,000).
- On 4 December the main session adopted the transport departure FS-T1 after ruling 2' had said "There will be no
  further amendment loop". Its reason (decision D-C): ruling 2' ended the loop on the scientific rule, not on
  transport against a server that changed. The readiness checker judged FS-T1 "an amendment in substance" because it
  re-reads call status, the positive-control cases and the stop rule under sub-calls. FS-T1 and its R-H reading were
  frozen before any DR4 request by the lane.

**Integrity checks made for this record (7 December 2026, read only).**
- `rule.json` and amendments 1 to 3 match their `.sha256` siblings and are mode 0444, with the file times above.
- `amendment_3.json` equals the revision-6 draft except for the two stated changes (`written_utc` added, "FROZEN. "
  before the status text).
- The first 10,478 bytes of today's `NOT_PREREGISTERED.md` have the sha256 that the project recorded for it at
  00:33 UTC (`cc2ec89822b582128862658ed7a885bc11714449cbc1a49d39a8e9ec7f61b876`); the only later change is the
  appended "SUPERSEDED" line.
- Pins inside the frozen files: amendments 1 and 2 pin 2 files each, amendment 3 pins 36 (files and saved
  documentation pages); all match. `rule.json` pins 60 files; 58 match. The other 2 are files of the project's dr4nova
  lane (`dl_client.py`, `parse_dr4.py`) that that lane changed after the pin (their current file times are
  3 December). Byte copies with the pinned hashes are in the lane's `pinned/` folder (all 4 copies verify), and the
  sealed fetcher uses those.
- The fetch seal (23 files) and the probe seal (4 files) verify.
- **Blindness of the lane.** At 7 December 2026, 10:07:06 UTC the lane's results folder held no `raw/`,
  `calls_log.csv`, `GRANT.json`, `PROBE_GRANT.json`, `probe/` or `score/`. The fetcher writes every DR4 reply to
  `raw/` and logs every request in `calls_log.csv`, and it refuses to run without `GRANT.json`. So the lane itself
  made no DR4 request up to that check.
- **DR4 epoch data of the lane's stars elsewhere in the project.** None of the lane's 100 Gaia DR2 identifiers
  appears in the 40 fetch logs of the project's other lanes, nor in the names of 44,328 other files and folders of the
  project's results. That log search is weak: 16 of the 40 logs contain no 15-to-19-digit number at all, and the
  dr4nova lane's DR4 fetch log records the requested ids only as a sha256 of the id list (no request URL in it carries
  an id). Two further checks could have found a read. (1) A content scan of every file of the project's results
  folder outside the lane's own folder written after DR4's release (2 December, 11:00 UTC): 3,743 files, 468,592,792
  bytes, searched for the 100 ids as decimal text and as 8-byte big- and little-endian integers, including inside 6
  gzip files, 216 zip or npz members and the integer and string columns of 600 parquet files. No file holds any of the
  ids. Paths whose names contain "aside" or "sealed" were not opened. (2) The 17 request logs in the project's scratch
  area: none holds any of the ids. So no file of the project shows a DR4 epoch request or epoch read for a flaresync
  star up to 7 December. This cannot exclude a read outside the project's files; the decision records state at each
  step that no DR4 epoch was read.
- **DR4 catalogue rows of 18 of the lane's stars.** The project's DR4 engine lane downloaded, on DR4 release day and
  after, the DR4 `nss_two_body_orbit` table (astrometric orbit solutions; bulk queries by source_id range) and the
  `gaia_source` rows of those stars (by IN-lists that name their source_ids; the query selects mean G, BP and RP
  magnitudes, bp_rp, ruwe, parallax, radial velocity, teff, logg, mh, distance and phot_variable_flag). Reading only
  the source_id column of these tables and the chunk times of the engine's fetch log, 18 of the lane's 100 Gaia DR2
  ids are present in both: 10 targets (TIC 82239365, 129740457, 166874846, 235930066, 284343957, 327015234,
  327305518, 357032575, 397188848, 417735733; powered transits T41 on TIC 284343957 and T45 on TIC 327015234) and
  8 null stars. The orbit rows of 3 of them (Gaia DR2 417016967686459520 and 460879407098302976, null stars, and
  490988777109694336, the target TIC 82239365) arrived on 2 December between 11:10:18 and 11:13:06 UTC, before
  `rule.json` was frozen. The others arrived from 3 December 14:16:02 UTC to 4 December 02:53:09 UTC: after
  amendment 3 was frozen, before FS-T1 was frozen and the code sealed. `files/blindness_check.json` (`added_checks`)
  lists every id with its fetch times. These are catalogue values, not epoch data, and no file shows that this lane
  read them: the sealed fetcher names the engine only as a process-name pattern in its check for other running
  archive fetchers, the lane's run grant names it only as a scheduling dependency (decision D-A), no file of the lane's code or frozen texts names the engine's tables or data folder, and
  amendment 2 D2 takes every datum from the lane's own calls. Matching was by DR2 id; DR2 to DR4 renumbering was not
  checked, so the overlap is at least 18. The record builder's first check could not see this, because it searched
  only fetch logs and file names under the results folder.
- **Forward risks.** Decision D-A places the engine's next re-entry before the lane's slot, and the engine's fetcher
  by default also pulls DR4 `ap_xp` and `nss_masses` rows of the same orbit-solution stars, so more DR4 catalogue
  rows of these stars will probably be on disk before the lane fetches. Separately, another project of the same owner
  plans a DR4 release-day bulk download of epoch photometry for its own id sets, and two of those sets hold the
  source_id 416013251008903424, which is the lane's Gaia DR2 id for TIC 202601061, the star of the powered transit T28. On 7 December that download had not run (its run
  folders hold DR3 runs only, and its request ledger holds 110 listing requests, the last at 08:06:15 UTC).
  Amendment 1 (decision D1) and amendment 2 (D2: "C0 supplies nothing") forbid this lane from reading DR4 data
  obtained under another project's account. The result record must re-check both paths.

### 3.6 sha256 of the frozen files as they are in the project

A later result can be checked against these. Computed by the record builder with Python's hashlib on
7 December 2026; paths are relative to the project root. `files/project_sha256.txt` lists 139 project files of
the lane in `sha256sum` format (all frozen, sealed and pinned files, the tables and inputs, the checks, drafts and
decision records). The file time is the modification time; files frozen on 4 December (FS-T1, the null-transit
table) were set read-only and given their `.sha256` siblings at 17:37:42 UTC.

| project file | role | mode | file time (UTC) | sha256 |
|---|---|---|---|---|
| `results/flaresync/rule.json` | frozen rule | 444 | 2026-12-02 15:57:13 | `e286b652da0a0c09eebf0780a274c3e7594724dab657999bbd7a5d1915b8064c` |
| `results/flaresync/amendment_1.json` | amendment 1 (frozen) | 444 | 2026-12-02 17:05:42 | `51b9df08ea57751d5c5209da7f28fab6dd38c3f988320901d43014edd25ea49b` |
| `results/flaresync/amendment_2.json` | amendment 2 (frozen) | 444 | 2026-12-02 18:08:49 | `82e6010b0834c0033fb1a33bb81257f011fe0fff4fc09a5f297415b99cbf3116` |
| `results/flaresync/amendment_3.json` | amendment 3 (frozen) | 444 | 2026-12-03 01:37:49 | `e3b86b4c1c83484339ebea3d5b6b6cb1656e4005829f796a59c0afc41b4d8bfb` |
| `results/flaresync/transport_fs_t1.md` | transport departure FS-T1 (frozen) | 444 | 2026-12-04 17:13:54 | `2d507a99f3fc62055f7305733742f8386a484bec92506506d9bd11d40190dbbf` |
| `results/flaresync/null_tess/null_tess.csv` | null-transit TESS table (frozen) | 444 | 2026-12-04 17:06:57 | `693ab9fc45e5f19dca4b3c1ee4e21dd30ae3eb9a680f3776cd9bd414e1758b21` |
| `results/flaresync/null_tess/BUILD.md` | its build record (frozen) | 444 | 2026-12-04 17:37:26 | `c5bc2b0ccbafc6ce20bcc30c2b81c52189736b78be71a0857702d5b1ee4dfa8a` |
| `code/flaresync/fetch/REVIEWED.sha256` | seal of the fetcher and the whole scorer (23 files) | 444 | 2026-12-04 17:37:42 | `cf46b0c16e381fd72ea617fe276e666355bb87ad50bc5d2a03aa9431b11eb6c4` |
| `code/flaresync/probe/REVIEWED.sha256` | seal of the probe tool (4 files) | 444 | 2026-12-04 17:37:42 | `16855090443dc933a43e4f83f3e14f8cc47d64ab771f97253b4b552f6c697a2b` |
| `code/flaresync/fetch/fs_fetch.py` | fetcher (sealed) | 444 | 2026-12-04 17:14:07 | `de71fe46bf1acc99520a49b628179e7dc898c4195bbe65e5aa73b34efcc45344` |
| `code/flaresync/fetch/score_lane.py` | scorer entry point (sealed) | 444 | 2026-12-04 17:08:21 | `21f4af286dfc3adb60ec4d76b2405b69129ea26b9c854bc58a84c7d7d4eb8d95` |
| `code/flaresync/fetch/score_k3.py` | K3, G_ens, stop rule (sealed) | 444 | 2026-12-04 15:20:19 | `bb8287e5e59a45ef18bdfac81f4d6e29fb3502aca3932cc69b2c2968a73a8e1b` |
| `code/flaresync/fetch/score_k1245.py` | K1, K2, K4, K5 (sealed) | 444 | 2026-12-04 16:24:40 | `1f9a77b15d97944466747844e97ed440e3cd279530910402264b94b0c75739a3` |
| `code/flaresync/fetch/score_datum.py` | datum states (sealed) | 444 | 2026-12-04 15:20:19 | `09c2aec9ff883ec5a122dee99c4b24547e8ec53b9380aa17a1dd88476e47e0b2` |
| `code/flaresync/fetch/score_catchall.py` | catch-all and lane verdict (sealed) | 444 | 2026-12-04 15:09:04 | `7fda124632cd59332db2b81f8795a269b4341440d2eb640dc4aaa7dce338a3a1` |
| `code/flaresync/fetch/score_flags.py` | flag classes from the bit table (sealed) | 444 | 2026-12-04 12:05:31 | `7ce357d3957b4a33807b0faabf13221b7883717fc1f807890b744a3b3c33e3ab` |
| `code/flaresync/fetch/score_frozen.py` | frozen-input checks (sealed) | 444 | 2026-12-04 12:05:31 | `c995d314505333930b809739febbb89994331e76dcea7e4f13d73d93c454cf7b` |
| `code/flaresync/fetch/score_nulltess.py` | null-transit TESS measurement (sealed) | 444 | 2026-12-04 15:14:04 | `86e6924b0a0759b1717f70f671f7061b8dade36be39e204d4a28fda630922bec` |
| `results/flaresync/pinned/PINNED_SHA256SUMS` | list of the 4 pinned dr4nova copies | 444 | 2026-12-04 11:33:21 | `cc519c212d0cd1abebe3d80cb094ee5f04c3d3ab7d673cae2d6094d8233dcd4c` |
| `results/flaresync/pinned/dl_client.py` | pinned copy (= rule.json pin) | 444 | 2026-12-04 11:33:21 | `3e4e4fb7fcddcf35a84842fce3f7ad4882fd5ee0f6c9802de8cef5cc824c3811` |
| `results/flaresync/pinned/parse_dr4.py` | pinned copy (= rule.json pin) | 444 | 2026-12-04 11:33:21 | `b680318b1a918075266b3d543ab6c43fe69286b3cb521db78f21c88eb3f3f177` |
| `results/flaresync/pinned/gates.py` | pinned copy (= rule.json pin) | 444 | 2026-12-04 11:33:21 | `0c63de6ae6ab3e312bb31e888fea738ca9db63b86ae26b6e1af515d4e0d0d457` |
| `results/flaresync/pinned/dm_map.py` | pinned copy (= rule.json pin) | 444 | 2026-12-04 11:33:21 | `c0c2622f09bdbb6622a1252b78afda28ca5f26d4e6c8b41995e049da1a0b3ac4` |
| `code/flaresync/prereg/build_targets.py` | target builder (pinned in rule.json) | 444 | 2026-12-02 15:44:20 | `08a7fb6f3aac8a148445a810bdce29f13a0bdce26f1804a8e401f2f03cfe331a` |
| `code/flaresync/prereg/tess_excess.py` | TESS measurement (pinned in rule.json) | 444 | 2026-12-02 15:47:21 | `11234f8ef965e2b99456ee350dc19ab1c784a41ec00a343a94c38bd5584429ee` |
| `code/flaresync/prereg/predict.py` | predictions (pinned in rule.json) | 444 | 2026-12-02 15:53:11 | `0481320f4a2270fe26c54a02e2882b1e17c51ce732742b1f644866caeda7aa08` |
| `code/flaresync/prereg/nulls.py` | null draw (pinned in rule.json) | 444 | 2026-12-02 15:48:57 | `dc750c4b70468a7ff92807c247acd3a82f5263214f12dec46762d1cfc4231a3d` |
| `code/flaresync/prereg/fs_common.py` | shared code (pinned in rule.json) | 444 | 2026-12-02 15:43:42 | `dc981b7478da28f794085489959b1211472533fef2b737a92de98d0e7db973e5` |
| `code/flaresync/prereg/make_rule.py` | rule writer (pinned in rule.json) | 444 | 2026-12-02 15:56:51 | `909a7f58bffe3e6ca4a6b01732d0053c2b3268faf1db4528fb8a7d2ac4d990a2` |
| `code/flaresync/amend3/freeze_amendment_3.py` | amendment 3 freeze script | 444 | 2026-12-03 01:37:38 | `7655a2bb12a472670c67346b230ed55c6c957675d83e9b1190d72e333928ac70` |
| `results/flaresync/amendment_3_draft.json` | revision 6 draft (frozen text minus two changes) | 664 | 2026-12-03 00:40:23 | `dd121fc63dbdac89fd7abe1764eab8b713664edc12731e3e867cd86dd471bcfd` |
| `results/flaresync/amendment_3_enumeration.json` | enumeration of revision 6 | 664 | 2026-12-03 01:07:09 | `15c7f15ec7c92767956ec0fb6b1a76a15ea060ac58a1889d3f242d508d4602ac` |
| `results/flaresync/dma_check7_rev4.json` | check 7 (of revision 4) | 664 | 2026-12-03 00:35:19 | `dbf83aa19ff0d80d308ef685156fb594f15aaf1c8c28578a857142038b16bfae` |
| `results/flaresync/dma_check_final.json` | check 8 (of revision 5) | 664 | 2026-12-03 00:31:39 | `238725e8282347c4214888c2dc1dc3c62f5c93dc6bbd5db4151e811c10209465` |
| `results/flaresync/dma_freeze_verify.json` | structural diff of revision 6 | 664 | 2026-12-03 01:38:00 | `cf0e59d532f7e2b0ac29fbbcfa01a75708fe9e0920cb8ccf424b9a0a779ee13c` |
| `results/flaresync/NOT_PREREGISTERED.md` | not-pre-registered record, with its superseded line | 664 | 2026-12-03 01:38:06 | `13262b8180460d384383b87f9d26011846a35ec0229c35769249bd32c544ae1b` |
| `results/flaresync/main_decisions_dma_20261202T2221Z.md` | rulings 0-14 and convergence rule | 664 | 2026-12-02 22:21:25 | `b75e37ce25ce5bb1d12fde7cc89df193f5d4641769cb3907223a582d2cff8fd5` |
| `results/flaresync/main_decisions_dma_20261203T0034Z.md` | ruling 2', override, freeze instructions | 664 | 2026-12-03 00:34:36 | `28ba6a2bb8ce9ba26c90251218906867435ae82627fa58ba4545b858da5bfdaf` |
| `results/flaresync/main_decisions_fetch_20261204T1131Z.md` | decisions D-A to D-F | 444 | 2026-12-04 11:31:15 | `7dcf9b939213bbdb6c635e690287a8c5b57220ab7e9126180c7241f2b08fbbbf` |
| `results/flaresync/main_decisions_fetch2_20261204T1451Z.md` | decisions FS-B1 to FS-B6 | 444 | 2026-12-04 14:51:13 | `87dca37272d0d8fc9e9c7b0d8d98440fa80a20e389a7d493541d608ddd19a44d` |
| `results/flaresync/main_decisions_fetch3_20261204T1704Z.md` | decisions FS-C1 to FS-C4 | 444 | 2026-12-04 17:04:17 | `ebf9ebcd2924055a58e9f4fd0941c449e6911bb9d2beaa8221203d1422c15d10` |

## 4. Results

There is no result yet. This record fixes the forecast and the rules. In numbers:

- 62 scoring units; K1 needs 31 successes (with nothing undecided), K2 kills at 32 failures, G_ens needs 9 of 12 if
  12 units are powered.
- Powered forecast: 13 transits, 12 units. All 13 are on stars of the first data request (C1), which is the only
  source of G for the targets (amendment 2 D2); the other 31 target stars are scored in BP from XP.
- Data requests: 6 planned calls, 100 unique stars (56 targets, 44 nulls), 150 star requests, each call sent in
  sub-calls under FS-T1.
- Null-transit TESS table: 99 rows. 81 have a measured A_T (68 of them on PDCSAP flux with tess_ok true, 13 on SAP
  flux with tess_ok false), 18 have no baseline (TIC 183593568 in sector 3, SPOC quality flag 128), 0 are missing.
- The project's synthetic Monte Carlo of the frozen rules (not data; 2,000 nominal scenarios): lane PASSED 1,954,
  KILLED 46. This shows only that the fail-closed rules do not block a clean result.

## 5. Controls and checks

- **Before the freezes.** A checker reviewed `rule.json`; its blocking items led to amendments 1 and 2. Its ten
  non-blocking items were not adopted (amendment 1; decision D-F: "the checker's items 1-10 stay unadopted"); the ones
  that bear on the outcome are listed in section 6. The enumeration code of amendments 2 and 3 scores their explicit
  clauses and checks them against the catch-all completions over synthetic grids and a Monte Carlo; every case matched
  exactly one clause. Each draft revision of amendment 3 was checked by a separate agent (the checks of revisions 4
  and 5 are on disk; that of revision 3 is only named in the amendment; those of revisions 1 and 2 were relayed by the
  workflow and not saved). The check of revision 5 found the contradiction that led to the episode (3.5). The
  structural diff of revision 6 against revision 5 found no scoring difference; its five non-blocking notes were text
  only.
- **Readiness audit (4 December).** Audit verdict: not ready to fetch; its adversarial checker: "sound with fixes". No
  fetcher existed, the frozen transport would likely fail, and the pinned client stopped the run where the frozen
  texts say not to. These led to D-A to D-F and FS-T1. The checker also judged FS-T1 "an amendment in substance".
- **Fetch and scorer build.** Three build rounds with reviews ended clean (the first two after fixes and a
  re-verification with no must-fix item). The last test runs before the seal passed 136 fetcher tests, 170 scorer
  tests and 26 probe tests, on synthetic data and a local mock server only. A reviewer recomputed all 99 rows of the
  null-transit TESS table offline and found 0 differences.
- **Known UNDECIDED cases (amendment 3).** Nine cases score UNDECIDED. Two would stop the lane from passing whatever
  the flares do: a routine undocumented flag bit on every C1 epoch (lane UNDECIDED in 2,000 of 2,000 synthetic
  scenarios), and a routine partial BP spectrum (1 to 59 finite samples) on every XP epoch (UNDECIDED 1,972, KILLED
  28 of 2,000).
- **This record.** The integrity and blindness checks of section 3.5, made by the record builder. Two AI review
  agents then checked the draft record; their findings led to the added blindness checks, the DR4 engine disclosure,
  further masked catalogue values (section 8) and the caveats added to sections 3.5, 6 and 7.

## 6. Limitations

- **Low power.** Only 12 units are forecast powered; G_ens then needs 9 successes.
- **Checker items not adopted.** The rule checker's ten non-blocking items were not adopted. Two bear directly on the
  outcome. (1) Four powered transits may fail even if DR4 behaves perfectly: T03 lies at the flare onset, so its
  lower TESS bound may not hold; the T24 star has rotational modulation, so its flare-only excess is probably about
  half the frozen A_T; and for T41 and T46 the host star is uncertain (TESS crowding). This pushes G_ens towards a
  false kill. (2) The Gaia excess is measured against Q, a median over the whole DR4 time span, while A_T uses a local
  TESS baseline, so spotted stars carry a rotational offset into the comparison. The checker also called T16 and T37
  almost certainly instrumental; they stay among the scoring units.
- **DR4 catalogue rows of 18 of the lane's stars are on the project's disk**, downloaded by another lane, 3 of them
  before `rule.json` was frozen, and more are likely before the lane's fetch (3.5). They hold no epoch data and enter
  no test. No file shows that the lane's agents read them, but nothing technical prevented it.
- **Chronology is self-attested.** All times are local file times and stamps written by the project's AI agents. The
  structural diff that is the only evidence that revision 6 changes no scoring (`dma_freeze_verify.json`) was written
  11 seconds after the freeze, is writable (mode 0664) and is pinned by no frozen file; its sha256 appears only in a
  writable project note.
- **Identifiers.** Stars are requested by Gaia DR2 identifier, sent as they are. DR4 may renumber some; an
  identifier with no row counts as DR4 lacking the star, and stop_not_kill makes the lane not evaluable if 13 or more
  units have no epochs. DR2 to DR3 changes for these stars were not checked.
- **Undecided cases and two-way readings.** Besides the nine known cases, the scorer scores several readings both
  ways (FS-T1 R-H, the clip pass, the stop-rule scope, foreign rows S3, the TESS state of null transits, the lane
  composition, undefined K1/K4 windows). Where they differ the test is UNDECIDED.
- **Spectral fits are not pre-registered.** The XP sample wavelengths were not read before the freeze, so any
  blackbody or Balmer fit will be post hoc.
- **Masked-sample risk** (3.5), measured only by the nulls, and its opposite (NF12): if masked samples are served
  non-finite, the summing rule gains nothing.
- **The fetch may not happen soon.** The lane takes a data slot only after other lanes and projects; FS-T1 allows one
  window with no resume. A lane whose call C5 is never made ends INCOMPLETE.
- **Writable files.** Some files the freeze relies on are writable (mode 0664) in the project. The two decision
  files of 2 and 3 December, three check files and the five superseded drafts are pinned by sha256 inside
  `amendment_3.json`, and all matched on 7 December. The amendment-3 builder and enumeration scripts are not pinned in
  a frozen file; `bit_table.py` and `enumerate_amendment_3.py` still match the sha256 recorded in the enumeration
  output, and all have file times before the freeze. Their current sha256 are in `files/project_sha256.txt`. The
  verifier's structural diff `dma_freeze_verify.json` (written at 01:38:00, after the freeze, mode 0664) is pinned by
  no frozen file.
- **Licence of the kappa columns.** The shipped kappa factors and predicted excesses exactly encode each star's Gaia
  DR2 colours; they stay under ESA's terms and are not offered under CC BY 4.0 (section 8).
- **Redacted copies.** The shipped `rule.json`, amendment 3, seven tables and five decision records are redacted
  copies (section 8). Their sha256 differ from the originals; the originals' sha256 are in section 3.6 and in
  `files/project_sha256.txt`.
- **No person reviewed** the rule, the checks or this record.

## 7. What is new and what is not

- **Prior work (from the rule's own claim wording).** Howard et al. 2020 (EvryFlare III) measured two-band (Evryscope
  g' and TESS) 2-minute blackbody temperatures of 42 superflares on 27 K5 to M5 dwarfs. Distefano et al. 2026 detected
  flares in Gaia DR3 photometry and fitted blackbody temperatures for some of them, without external timing. Chen et
  al. 2026 and Zhou et al. 2026 combine TESS with Gaia data or with X-ray data for flares.
- **Prior work found by the project's rule checker (not in the rule).** Single flares already have flare-only optical
  spectra at TESS-measured phases: EV Lac (Ichihara et al. 2025, arXiv:2507.03242; TESS with simultaneous ground
  spectroscopy at about 50 s cadence and blackbody temperatures through the decay) and CR Dra (Jackman et al. 2024,
  arXiv:2402.13885; TESS with Swift near-UV grism and ground spectroscopy). Two-band blackbody temperatures exist for
  209 flares on 69 F to K stars (CoRoT; Rabello Soares et al. 2022, AJ, doi:10.3847/1538-3881/ac90cb). The checker
  called the rule's internal claim wording overstated ("The new part is the Gaia XP sample, not the concept"); that
  item was not adopted, so the frozen claim wording is unchanged.
- **The DR4 flare catalogue.** DR4 itself includes a catalogue of stellar magnetic activity built from DR4 epoch
  photometry, with 89,355 flaring stars (Distefano et al. 2026, "Gaia Data Release 4: A galactic census of stellar
  magnetic activity", arXiv:2612.02744, doi:10.1051/0004-6361/202663209). It is the closest neighbour of this test.
  Whether it lists any of the lane's stars was not checked, and should not be checked before the lane's fetch.
- **What would be new if the gates pass:** flare-only 330 to 1050 nm Gaia XP spectra at TESS-measured phases and
  energies, for a sample of flares on up to 56 stars (down to about 1e32 erg in the rule's wording); 9-CCD sub-light
  curves at 4.4 s spacing; a Ca II triplet side table. The new part is the Gaia XP sample, not the concept of a flare spectrum at a
  TESS-measured phase. The rule forbids claiming a first census of temperature against phase, a direct test of the
  9,000 K blackbody, first Gaia flare temperatures, a Balmer fraction for small flares, or any mass-ejection claim.
- **Novelty check.** Not done in full. A keyword search of local arXiv metadata (updated to 4 December 2026) for
  abstracts mentioning flares, Gaia and XP, BP/RP, epoch spectra or DR4, together with TESS or "simultaneous", found no
  paper on Gaia epoch spectra of TESS-timed flares. Its TESS-or-"simultaneous" filter missed the DR4 flare catalogue
  above, whose abstract names neither. The rule requires a dated literature recheck before any "first" claim.

## 8. Files

The tables keep identifiers (TIC, Gaia DR2 source_id, the project's transit, star and call labels) and the project's
own computed values only. `files/REDACTIONS.json` lists, for each shipped file, its source in the project, the
source's sha256, and every removed column, key or text. Removed: Yang et al. 2023 catalogue values (flare times,
amplitudes, energies, temperatures) and their close derivatives (flare phase and minutes from peak, which with the
transit time give the catalogue peak time back); TIC values (TESS magnitude, effective temperature, colours, distance,
positions, proper motions and other catalogue columns); Gaia DR2 photometry carried by the TIC.

For the 5 transits without a usable TESS flux (T16, T30, T44, T48, T49), the frozen upper band is the catalogue peak
amplitude (`rule.json` tess_measurement.not_ok_policy), so their A_hi_use and upper predicted excesses (PG_hi,
PBP_hi, PRP_hi) would give the catalogue value back; those cells are removed, in the tables and in the rule copy, and so
is the PG_hi of the 4 stars whose largest PG_hi is one of them. In the rule copy, the positive control's catalogue
flare row, the phase and minutes from peak of its two transits, the TESS magnitudes and catalogue start time in the
blend note, and the catalogue peak amplitude in two prose fields are removed too. Single values kept in prose: the
positive control's transit time relative to the flare peak (18.04 minutes here, "+18.0 min" in the rule), the slide
controls' offsets from the slid flare peak, the blend pair's 30.1" separation, the instrumental-suspect notes, and the
catalogue peak amplitude 0.35 of the positive control's flare quoted in this README (licence rule 3).

In amendment 3, the 526 quote fields (177 distinct quotations) of ESA's DR4 documentation are each replaced by the
sha256 of their UTF-8 bytes; the page URL, the saved page's sha256 and the fetch time stay. In the decision records,
workflow run and agent identifiers, a journal key and a local cache path are masked. The predicted Gaia times, rows and
scan angles are the project's own scanning-law predictions.

**The kappa columns encode Gaia DR2 colours.** The kappa factors (kG, kBP, kRP at 7, 9 and 15 kK) are computed from
the Gaia EDR3 passbands and the stars' Gaia DR2 colours that the TIC carries, and the map is exact and invertible:
kappa_X = R_X(T_fl) x 10^(0.4 (X - T)), with R_X the same for every star, so with the public TIC Tmag they give back
each star's Gaia DR2 G, BP and RP. Through A_T the predicted excesses (PG, PBP, PRP) carry the same information, and
sigma_nom_G encodes Gaia DR2 G for stars with G > 13 (kG_9k_vega_sens is the same for every star). These columns are
shipped because the frozen consistency windows need them, but they stay under ESA's Gaia terms (CC BY-NC 3.0 IGO)
and are not offered under this record's CC BY 4.0 grant (hub licence notice, item 4). No code is shipped: the sealed
code holds local paths; its sha256 are listed in section 3.6 and in `files/project_sha256.txt`.

| file | content | rows | sha256 |
|---|---|---|---|
| `files/frozen/rule.redacted.json` | redacted copy of `rule.json` |  | `8dfb5b7bd702a513dbcfffabbe5d23eff2b0071d24ef4ab07fd2481367beb81b` |
| `files/frozen/amendment_1.json` | amendment 1, byte-identical (same sha256 as the project file) |  | `51b9df08ea57751d5c5209da7f28fab6dd38c3f988320901d43014edd25ea49b` |
| `files/frozen/amendment_2.json` | amendment 2, byte-identical (same sha256 as the project file) |  | `82e6010b0834c0033fb1a33bb81257f011fe0fff4fc09a5f297415b99cbf3116` |
| `files/frozen/amendment_3.redacted.json` | redacted copy of `amendment_3.json` (documentation quotes replaced by their sha256) |  | `062a128a44741c303922ec10b8a7d323e84a64c5fc01f81cfe8ddf7b85c51ed3` |
| `files/decisions/NOT_PREREGISTERED.redacted.md` | the not-pre-registered record of 3 December 00:33:26 UTC, with its superseded line of 01:38:06 UTC |  | `f177bd8128e7e1ba1b0e1adc9d656607624a10314ca038c0c2c74eda6bedc92d` |
| `files/decisions/main_decisions_dma_20261202T2221Z.redacted.md` | rulings 0 to 14 and the convergence rule (2 December 22:21 UTC) |  | `06b08ed26a08c33db71a6e9026c872b6c512696dbc7a8ac5609ea0d271188356` |
| `files/decisions/main_decisions_dma_20261203T0034Z.md` | ruling 2', the one-time override and the freeze instructions (3 December 00:34 UTC), byte-identical (same sha256 as the project file) |  | `28ba6a2bb8ce9ba26c90251218906867435ae82627fa58ba4545b858da5bfdaf` |
| `files/decisions/main_decisions_fetch_20261204T1131Z.redacted.md` | decisions D-A to D-F (4 December 11:31 UTC) |  | `b4888f97d03f561202c7c1920238c16c2a9c11c96701b8198f45e9ea34cc1680` |
| `files/decisions/main_decisions_fetch2_20261204T1451Z.redacted.md` | decisions FS-B1 to FS-B6 (4 December 14:51 UTC) |  | `444f43ef195c14b014b0bee8882b4b395135ca0d4cb096802fe48a35be6e21ee` |
| `files/decisions/main_decisions_fetch3_20261204T1704Z.redacted.md` | decisions FS-C1 to FS-C4 (4 December 17:04 UTC) |  | `482dbd6b5c20b4f5c182f278f9f57cfd50431527a1a65aa35bedcb4b9b17d299` |
| `files/tables/predictions_targets.redacted.csv` | in-flare transits: identifiers, predicted Gaia times, rows and scan geometry, TESS A_T, kappa factors, predicted G/BP/RP excesses, powered forecast (20 cells of 5 transits masked) | 63 | `2bbe1e6eaa59f43ff0e9ce341563681a5cb9c492fd752ecd3227ab392f41c30a` |
| `files/tables/predictions_slide.redacted.csv` | time-slide controls: slid times, TESS A_T, predicted excesses | 13 | `9a3fe8b2200f6c76a8cd9a1e1f2a21347a428adccdab70db43fc9c0d3d1f39d4` |
| `files/tables/targets_stars.redacted.csv` | target stars: TIC, Gaia DR2 source_id, counts, blend flag | 56 | `bb4fd7c509749958b5f12b32e9ef2d8581db777602c3ed6966a985c4f6bbf5f8` |
| `files/tables/null_stars.redacted.csv` | null stars: TIC, Gaia DR2 source_id, matched target, match metric | 44 | `af03617e1f454c7232cf5c7992ff31f9caf06c17b145210bd7e814d79ef7e74e` |
| `files/tables/null_transits.csv` | predicted TESS-covered null transits (byte-identical) (same sha256 as the project file) | 99 | `bec9d3c3f7e47be55aba2175c5433fdc47030a7ae3279175dd4ccfb89a08ab98` |
| `files/tables/null_draw_log.csv` | log of the seeded null draw (byte-identical) (same sha256 as the project file) | 46 | `836791549184fa681fe9d98fbcc96f58174c68f8e5d9baf84f62a17cffd3ac46` |
| `files/tables/null_tess.csv` | TESS A_T of the null transits, built from TESS data only before any DR4 request by the lane (byte-identical; frozen) (same sha256 as the project file) | 99 | `693ab9fc45e5f19dca4b3c1ee4e21dd30ae3eb9a680f3776cd9bd414e1758b21` |
| `files/tables/star_kappa.redacted.csv` | kappa factors per star (7, 9, 15 kK) | 100 | `1ebf4005a41a7250b8a364538383b1aca2a4f5067c98cf29c8606b66124c9205` |
| `files/tables/target_priority.redacted.csv` | priority order of the 56 target stars; the first 25 form call C1 (PG_hi of 4 stars masked) | 56 | `d0eb1b8e324b3c905511306f08cd13ac426e1d8f795ef9f1f31f981719aa8aca` |
| `files/tables/rvs_selection.redacted.csv` | RVS side-table eligibility | 29 | `c3dfee4977af873bff615c4c3f1d7504e0cd7f55386c1d38b64ec8a4fce3f454` |
| `files/tables/fetch_plan.csv` | calls C1 to C6 with their ids in frozen order (byte-identical) (same sha256 as the project file) | 150 | `7bf212dcf0f9c14e644942bfc313f9606adfd115bba5e2a2f4816038b13b13b4` |
| `files/tables/tess_excess.csv` | TESS measurement at every target and slide time (byte-identical) (same sha256 as the project file) | 76 | `44d9166170bdd6e76eaaf0a1831dd85924c874672ec595b1782a485be59dd9ac` |
| `files/tables/lc_files.csv` | TESS light-curve keys in the public MAST bucket and their sha256 (byte-identical) (same sha256 as the project file) | 60 | `e991c01ee30e1c67e5e3762eb5d993a301d00f424f26d316fedf6689473e669d` |
| `files/REDACTIONS.json` | for each shipped file: its project source, the source sha256, and every removal or mask |  | `64a9c467ffdf3d9e151f811217a42daf5914d9af9e8480661b1d9cf4268dac32` |
| `files/project_sha256.txt` | sha256 of the lane's project files (sha256sum format) |  | `227681a6edb117ff6cadd785d703a1b8b705b549ea990a803e88da4b0ee2119e` |
| `files/blindness_check.json` | the read-only blindness checks of 7 December, with the added checks and the DR4 engine overlap (section 3.5) |  | `c84a81dcf48e3bd83d034274755c2ea3a2a3a9f681e592ba3b5b94b9de4f92d5` |

## 9. Data sources and provenance

| source | used for | shipped | how to get it again |
|---|---|---|---|
| Yang et al. 2023 TESS flare catalogue (A&A 669, A15) | flare times, amplitudes, energies | no (journal catalogue) | VizieR J/A+A/669/A15; the project's copy `results/flaresync/from_r7_scratch/y23.parquet`, sha256 in `files/project_sha256.txt` |
| TESS SPOC 2-minute light curves (MAST, public AWS bucket, read anonymously) | A_T at every transit | own measurements only; keys and file sha256 | `files/tables/lc_files.csv`, `files/tables/null_tess.csv` |
| TESS sector 1 to 20 2-minute target lists | null-star pool | no | https://tess.mit.edu/public/target_lists/2m/ (files `all_targets_S001_v1.csv` to `all_targets_S020_v1.csv`); sha256 of the project's gzipped copies (`all_targets_SNNN_v1.csv.gz`) in `files/project_sha256.txt` (`prereg/inputs/tl/`) |
| TIC v8.2 (MAST) | identifiers, magnitudes and colours for kappa and the null match | identifiers only | MAST catalogue query by TIC id; the project's extract `prereg/inputs/null_shortlist_tic_v8.csv`, sha256 in `files/project_sha256.txt` |
| Gaia EDR3 passbands and zero points (Riello et al. 2021, A&A 649, A3) | kappa | no (VizieR catalogue; ESA data) | VizieR J/A+A/649/A3, files `passband.dat` and `zeropt.dat` (the project's copies `gaia_edr3_passband.dat` and `gaia_edr3_zeropt.dat` are byte-identical to them); sha256 in `files/project_sha256.txt` (`prereg/inputs/`) |
| TESS response function v2.0 (TESS Payload Operations Center, MIT; dated 2020/07/30) | kappa | no | the TESS mission's published instrument response function; sha256 of the project's copy in `files/project_sha256.txt` (`prereg/inputs/`) |
| ESA Gaia DR4 documentation (23 pages, 2 December 2026, 19:10:21 to 19:25:10 UTC) | flag classes and parameters of amendment 3 | URLs, page sha256 and fetch times only | URLs and sha256 in `files/frozen/amendment_3.redacted.json` (`documentation_pages`) |
| Gaia DR4 epoch data | none yet | none | not requested |
| Gaia DR4 catalogue rows held by another lane of the project (`nss_two_body_orbit`, `gaia_source`) | not used by this lane; only their source_id column was read, by this record's overlap check (section 3.5) | ids and fetch times only (`files/blindness_check.json`) | ESA Gaia archive TAP; queries in the project's `code/gaia_dr4/engine/fetch_dr4.py` |

A progress note on the project's public progress page mentioned the freeze on 4 December 2026 (project log entry at
23:06 UTC); this record is the first full description of the rule.

## 10. Use of AI

AI agents (Claude Code) did all of this work. The project's main AI session wrote the rule and its amendments through
workflow agents, made every ruling and decision named here (including ruling 2' and the override), and froze and
sealed the files, under the project lead's standing delegation. Separate AI agents of the same kind made the checks:
the rule checker, the checks of the amendment-3 drafts, the enumerations, the structural diff, the readiness audit and
its adversarial check, and the reviewers and re-verifiers of the fetch and scorer build. These are internal checks by
agents launched within the project, not independent replication or peer review. An AI record builder wrote this
record, redacted the shipped copies and made the checks of section 3.5. Two further AI agents reviewed the draft
record, and an AI agent applied their findings and made the added checks of section 3.5. The files show no review by a
person, and no person reviewed this record before publication. The publishing hub signs and publishes it under the
owner's standing authorization.

## Acknowledgements and third-party sources

- **Gaia.** This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement.
  The Gaia values used here are Gaia DR2 identifiers and photometry carried by the TIC, and the Gaia EDR3 passbands
  and zero points (Riello et al. 2021, A&A 649, A3, doi:10.1051/0004-6361/202039587).
  ESA asks for citation of the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1,
  doi:10.1051/0004-6361/201629272) and of the Gaia DR2 paper (Gaia Collaboration 2018, A&A 616, A1). The Gaia DR4
  documentation is ESA's text (https://gea.esac.esa.int/archive/documentation/GDR4/index.html). Gaia data are
  distributed under CC BY-NC 3.0 IGO; the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544 gives the terms. No Gaia archive column
  is shipped here, but the shipped kappa factors and predicted excesses exactly encode the stars' Gaia DR2 colours;
  they stay under ESA's terms and are not offered under CC BY 4.0 (section 8).
- **TESS and MAST.** This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555.
- **VizieR and the flare catalogue.** "This research has made use of the VizieR catalogue access tool, CDS,
  Strasbourg, France (DOI : 10.26093/cds/vizier). The original description of the VizieR service was published in
  2000, A&AS; 143, 23". The flare catalogue is Yang et al. 2023, A&A 669, A15 (VizieR J/A+A/669/A15); its values are
  not shipped. The Gaia EDR3 passbands and zero points are the VizieR catalogue J/A+A/649/A3 (Riello et al. 2021,
  A&A 649, A3); they are not shipped.
- **TESS Input Catalog (TIC) v8.2.** Served by MAST, whose terms page says: "Most data hosted at MAST are in the
  public domain. Per NASA policy, they are licensed under CC0" (https://archive.stsci.edu/publishing/data-use). The
  Gaia DR2 values that the TIC carries keep ESA's terms; only TIC and Gaia DR2 identifiers are shipped as TIC columns
  (the kappa columns encode the Gaia DR2 colours; section 8).
- **TESS target lists and response function.** The sector 1 to 20 2-minute target lists from https://tess.mit.edu
  (not shipped). The TESS response function (version 2.0, dated 2020/07/30) is the file published by the TESS Payload
  Operations Center at MIT, as its header states; it is not shipped.
