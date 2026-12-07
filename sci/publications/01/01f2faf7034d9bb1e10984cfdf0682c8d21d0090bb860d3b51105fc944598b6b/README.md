# K22 TESS 2+2 catalogue secondary phases are mirrored: all 39 eccentric A/B binaries decided by the main TESS fold had the secondary at 1 − listed phase (K24: 18 of 39; K25 phase column: 15 of 16)

> **What this is.** A note for users of the three TESS catalogues of 2+2 quadruple-star candidates by Kostov et al.
> It does not come from the catalogue authors. The catalogues are K22 (2022, ApJS 259, 66), K24 (2024, MNRAS 527,
> 3995) and K25 (arXiv:2510.27470, 2025; AJ 171, 29, 2026). Each candidate consists of two eclipsing binaries, A and B;
> three K22 candidates also list a third binary, C, which we did not test. The catalogues list each binary's period,
> epoch of primary eclipse T0 and "secondary phase" φ, with no further definition of φ. We folded TESS light curves
> on T0 and looked for the secondary eclipse at φ and at 1 − φ. We call a listed phase "mirrored" when the secondary
> lies at 1 − φ, that is, when φ = (T0 − T_sec)/P mod 1 instead of the usual (T_sec − T0)/P mod 1 (T_sec: time of
> secondary eclipse).
>
> **Main result.** K22 lists 44 A/B binaries with φ more than 0.02 from 0.5 ("eccentric"). In all 39 that our main
> fold decides, the secondary is at 1 − φ, not at φ, in the sectors that decided it. In one of them, K22-TGV-50 B, the
> secondary crossed phase 0.5 between early and late sectors and is at φ in the late sectors, consistent with apsidal
> motion. A check we set up after seeing the data, on the project's ephemeris fits (the ephemeris-fit fold check), puts
> 2 of the other 5 at 1 − φ as well; 3 remain undetermined. K24 has no single convention: 18 of its 39 decided binaries
> are at 1 − φ and 21 at φ, sometimes within one system (the ephemeris-fit fold check adds 1 and 5). In K25 the phase
> column equals 1 − (T_sec − T0)/P for all 22 eccentric binaries, where T_sec is K25's own listed secondary-eclipse
> time; TESS agrees with the listed times in 15 of 16 decided cases (17 of 19 with the ephemeris-fit fold check). For
> users: place a K22 secondary at T0 + (1 − φ) P, check K24 entry by entry (the shipped table), and use K25's
> secondary-eclipse times rather than its phase column.
>
> **Main caveats.** All folds use one cache of TESS light curves. The main fold's decision rule was written after the
> project's builder and reviewer agents had seen the effect. We searched only the project's files for an earlier
> report of it.
>
> **Kind of result.** Detection of an undocumented secondary-phase convention, opposite to the usual one, in K22 (and
> in K25's phase column), and of mixed conventions in K24. Exploratory; nothing here was pre-registered. It is a
> by-product of preparing eclipse ephemerides for the project's Gaia DR4 test (pre-registration de487d9a) and tests none
> of that test's hypotheses.

## 1. Question

Where is the secondary eclipse of each eccentric binary listed in K22, K24 and K25: at the listed phase φ after the
primary eclipse, or at 1 − φ? The answer matters to anyone who predicts eclipse times from these catalogues, models
the light curves, or reads e cos ω from the phase. To first order e cos ω is proportional to φ − 0.5, so a mirrored
phase keeps the size of e cos ω and flips its sign.

## 2. Data

- **Catalogues.** K22 (97 systems), K24 (101 systems) and K25 (52 systems): 250 candidates; with 17 other quadruples
  they make up the 267 targets of the project. A/B binaries with a listed secondary eclipse (a listed secondary
  depth): 129 in K22, 145 in K24 and 71 in K25. Of these, 85, 88 and 48 lie within 0.02 of phase 0.5 and were not
  tested; 44, 49 and 22 are eccentric and are the subject of this record. 8 K24 binaries (TGV-113 A, 123 A, 136 B,
  142 B, 148 B, 172 A, 184 A, 198 B) and 1 K25 binary (TGV-215 B, no listed period) have a listed secondary depth but
  no phase; they were not tested. K22 and K24 give φ only. K25 gives both a phase column and T_sec.
- **Binaries left out of the parsed table.** The project's parsed catalogue table holds binaries A and B only. K22 also
  lists a third eclipsing binary, C, for TGV-95, TGV-96 and TGV-97, so K22 lists 132 binaries with a secondary and 45
  eccentric ones in all. The C binaries were not tested; TGV-97 C is eccentric. (We read this from the K22
  machine-readable table for this record; it is not in the build script's counts.)
- **Phases without depths.** K24 lists a secondary phase but no secondary depth for 3 binaries (TGV-113 B, TGV-123 B,
  TGV-142 A). In each of these systems the secondary depth is listed on the other binary, which has no phase; the raw
  VizieR table shows the same. TGV-113 B and TGV-142 A have phases more than 0.02 from 0.5 and were not tested.
- **TESS light curves.** One light curve per sector from MAST: SPOC 2-min, TESS-SPOC, QLP, GSFC-eleanor-lite and TGLC
  products, plus simple-aperture light curves that the project made from TESScut cut-outs where MAST had none of
  these. The folds of the 115 eccentric binaries rest on 449 sector light curves of 89 systems, sectors 1 to 109
  (QLP 285, TESS-SPOC 49, SPOC 45, TESScut aperture photometry 44, GSFC-eleanor-lite 19, TGLC 7).

## 3. Methods

**Main fold** (the project's archival-photometry work package, script `tess_phase.py`, run on 2026-11-20). For each
binary, every TESS sector is folded on the listed T0 with the project's refined period (when that fit is graded good
or ok and within 0.2 % of the listed period; else the listed period). The other binary's eclipses are masked, each
sector is normalised and re-centred on its own primary minimum, and sectors without a detected primary are dropped.
Sectors spanning less than 1.2 fold periods are also dropped, so long-period binaries rarely get a usable fold: 10 of
the 13 eccentric binaries without one have fold periods above 22 d (all 4 in K22), against 1 of the 102 with one.
The stacked loss profile is the median over sectors. The script measures the flux loss L_ref in a window around the
reference phase and L_mir around 1 − reference phase (window half-width the larger of 0.6 eclipse durations and one
bin), plus the deepest dip anywhere outside the primary (full-phase search). The reference phase is φ for K22 and
K24, and (T_sec − T0)/P for K25. Decision:

- "mirrored" if L_mir > 2 L_ref + max(2 ppt, 3 × noise);
- "as listed" if L_ref > 2 L_mir + max(2 ppt, 3 × noise);
- otherwise, if the full-phase search finds a dip with S/N ≥ 7 inside exactly one of the two windows, that one;
- otherwise undecided.

This is done separately for early sectors (before BTJD 2500, closest to the Gaia window), late sectors and all
sectors. The adopted verdict is the early-sector one if decisive, else the all-sector one.

**When the rule was set.** The builder agent wrote the main fold and its rule in its second-round work on 2026-11-20,
after both its own first-round output and the project's reviewer agents had shown the effect (Section 5). Its report
gives 10:20 to 11:20 UTC for that round; the script was last modified at 10:24 UTC and its outputs were written at
11:00 UTC (file times). The rule was not pre-registered, and its author knew of the effect.

**Reviewer fold.** A first reviewer agent's independent script (`check_phase_mirror_tess_all.py`; that agent was
stopped partway through its review) folds each sector on the listed T0 and the listed period, re-centres on the deepest
bin within 0.15 phase of the primary, and compares the median-over-sectors losses at the reference phase and at its
mirror: "mirrored" if L_mir > 2 L_ref + 2 ppt, "as listed" if the reverse, else unclear. It uses the same light-curve
cache. It does not mask the other binary's eclipses, and its rule has no floor on L_ref, so negative losses at both
phases can still give a verdict.

**Ephemeris-fit fold check.** The project's ephemeris work package checks each of its fitted models against the TESS
data (`validate_fold.py`) and records the observed flux deficit at the catalogue phase and at its mirror, relative to
the fit's own epoch, within ±0.15 primary-eclipse durations of each position. For this record we compare those two
deficits with the same factor-of-2 and 2 ppt thresholds, with negative deficits set to zero (a descriptive check we
chose after seeing the data; column `ephem_fold_verdict`). We use it only where the fit's epoch lies within 0.15 cycle
of a listed primary eclipse (the project's own test for "same branch"); for 8 of the 115 binaries it does not, and
there the check cannot test the listed phase. For K25 the check's two positions come from the two-decimal phase
column, so they are rounded to 0.01 in phase, and its non-detections there are weak. We apply the check in the same
way to every catalogue.

**K25 phase column.** We compared the K25 phase column with (T_sec − T0)/P mod 1 computed from K25's own listed times,
with a tolerance of 0.011 in phase (the column has two decimals).

**This record's build.** `files/build_phase_table.py` reads the project's tables, drops every catalogue value, and
writes the per-binary table, the per-sector table, the counts and the figure.

## 4. Results

Verdicts of the main fold, relative to the reference phase (K22, K24: listed φ; K25: phase of the listed T_sec):

| catalogue | eccentric binaries | at 1 − reference | at reference | undecided (no usable fold / unclear) |
|---|---|---|---|---|
| K22 | 44 | 39 | 0 | 5 (4 / 1) |
| K24 | 49 | 18 | 21 | 10 (8 / 2) |
| K25 | 22 | 1 | 15 | 6 (1 / 5) |

Adding the ephemeris-fit fold check for the binaries the main fold leaves open (post hoc; Section 3):

| catalogue | at 1 − reference | at reference | still open |
|---|---|---|---|
| K22 | 41 (39 + 2) | 0 | 3 |
| K24 | 19 (18 + 1) | 26 (21 + 5) | 4 |
| K25 | 2 (1 + 1) | 17 (15 + 2) | 3 |

The 39 K22 decisions come from the early sectors in 37 cases (one of them through the full-phase search) and from all
sectors in 2. For these 39 binaries the median all-sector loss is 58.61 ppt at 1 − φ and 0.83 ppt at φ. The figure
shows, for each binary, the losses in the sectors that decided it (early sectors when decisive, else all sectors).

![TESS flux loss at the listed phase against the loss at 1 − listed phase](files/fig_listed_vs_mirror.png)

**K22 details.**

- **Time-variable case, K22-TGV-50 B.** In the three early sectors (S12, S38, S39) the secondary is at 1 − φ (87 to
  89 ppt; at most 2.6 ppt at φ). In S101 to S103 it is at φ (120 to 125 ppt). In S65 neither window shows it (3.5
  and 2.4 ppt). The full-phase search finds the secondary at phase 0.5315 in the early stack and 0.4685 in the late
  stack, so it crossed phase 0.5. This is consistent with apsidal motion, as the project concluded; we did not model
  it. The listed φ could only have been measured on data taken before the catalogue appeared (2022), and the early
  sectors put the secondary at 1 − φ. The reviewer's fold, a median over all seven sectors, and the ephemeris-fit fold
  check (70.73 vs 2.69 ppt; fit graded poor) put it at φ. Per-sector values are in `files/tess_sector_folds.csv`.
- **The 5 binaries the main fold left open.** K22-TGV-11 B and TGV-65 A: the ephemeris-fit fold check puts the
  secondary at 1 − φ (308.55 vs 0.43 ppt and 68.85 vs −0.64 ppt; both fits graded ok). K22-TGV-47 B: no secondary at
  either phase in any fold. K22-TGV-25 B and TGV-65 B: undetermined, because the fit's epoch is 0.16 and 0.44 cycle
  from the listed primary. The reviewer's fold calls TGV-25 B "mirrored", but that rests on a single sector (S98) with
  negative losses at both phases (−7.79 and −4.97 ppt), which its rule turns into a verdict; it is not a detection.
  The main fold dropped that sector because its primary was not detected.
- **A narrowing of a project statement.** The project's later ephemeris report says that "the rule 'every K22 secondary
  is mirrored' does not hold for K22-TGV-65 B", because that fit finds an 86 ppt dip near φ. That fit is graded poor,
  its period differs from the listed one by 0.42 %, and its epoch is 0.44 cycle from the listed primary, so its phases
  are not measured from the listed T0. It does not test the K22 convention, and TGV-65 B stays undetermined. The same
  caveat applies wherever that fit's phase for TGV-65 B is quoted, for example in the project's ephemeris catalogue.
  The report lists 8 binaries where the fit's dip is at its own phase and not at the project's adopted phase. Besides
  TGV-65 B: for K25-TGV-200 A, 234 B and 240 A the fit's epoch is off the listed primary; for K24-TGV-98 B the fit's
  phase lies 0.03 from the listed φ, both show the dip, and the main fold has it as listed; K24-TGV-133 A and 184 B
  are consistent with mirroring (ephemeris-fit fold check 14.97 vs 2.33 and 79.30 vs 0.39 ppt at 1 − φ vs φ); for
  K24-TGV-134 A the fit's dip is near phase 0.50 (11.05 ppt), at neither window (0.22 and 0.21 ppt), so its "as
  listed" verdict is marginal (Section 6).
- So, counting the main fold and the ephemeris-fit fold check, 41 of the 44 eccentric K22 A/B binaries have the
  secondary at 1 − φ in the data that decided them (for TGV-50 B, the early sectors only), none at φ in data the
  catalogue could have used, and 3 are undetermined (TGV-25 B, TGV-47 B, TGV-65 B).

**K24.** The two conventions occur side by side, even within one system: in four systems (TGV-110, TGV-168, TGV-173,
TGV-192) one binary is at φ and the other at 1 − φ. The mirrored entries do not sit on one side of 0.5 (10 above, 8
below). Of the 10 K24 binaries the main fold leaves open, the ephemeris-fit fold check puts TGV-184 B at 1 − φ (79.30
vs 0.39 ppt, fit graded ok) and TGV-105 B (42.03 vs −7.97 ppt, poor), 109 A (21.45 vs 6.74, good), 133 B (28.53 vs
12.33, ok), 156 B (375.21 vs −0.12, good) and 182 B (18.53 vs 8.19, poor) at φ; 133 B and 182 B pass the threshold
narrowly. For TGV-178 B and 198 A the fit's epoch is off the listed primary, and TGV-125 B and 159 B have no fold.

**K25.** For all 22 eccentric binaries the phase column equals 1 − (T_sec − T0)/P. TESS places the secondary at the
listed time in 15 of the 16 decided cases. The exception, K25-TGV-223 A, lies near phase 0.5: its two candidate
phases differ by only 0.045. The full-phase search found the dip at 0.5128, inside the window around the phase-column
value, and the ephemeris-fit fold check is ambiguous for it (35.94 and 31.19 ppt). Of the 6 K25 binaries the main fold
leaves open, the ephemeris-fit fold check puts TGV-199 A (97.66 vs −0.51 ppt) and TGV-203 B (49.85 vs 4.16 ppt) at the
listed time and TGV-206 B at the phase-column value (73.37 vs 2.10 ppt), all three with fits graded poor; TGV-216 B
and TGV-231 B stay undecided and TGV-226 B has no value at the listed time. So, where TESS decides, K25's secondary
times are right in all but one or two cases, and its phase column follows the same mirrored convention as K22. This
suggests that both tables give the phase from the secondary to the next primary, (T0 − T_sec)/P mod 1. For K25 the
listed times show this directly; for K22, which lists no secondary times, it is an inference from the TESS folds.

**What users should do.**

- K22: for eccentric entries take the secondary at T0 + (1 − φ) P. Exceptions: TGV-25 B, TGV-47 B and TGV-65 B
  (undetermined), TGV-50 B (time-variable) and TGV-97 C (not tested). For TGV-11 B and TGV-65 A the advice rests on
  the post hoc ephemeris-fit fold check only.
- K24: use `phase_column_status` in `files/secondary_phase_check.csv`. For the 10 entries the main fold leaves open,
  `ephem_fold_verdict` gives the post hoc check (6 decided, listed above).
- K25: use the listed secondary-eclipse times. If you use the phase column, take 1 − phase.
- Entries within 0.02 of phase 0.5 were not tested (85 in K22, 88 in K24, 48 in K25), nor were the binaries listed
  in Section 2 with a secondary depth but no phase, or a phase but no depth. Mirroring moves near-circular entries by
  at most 0.04 in phase, which can still matter for short eclipses.

## 5. Controls and checks

- **Independent reviewer fold.** Across the three catalogues, 85 binaries are decided by both the main fold and the
  reviewer's fold; they agree on 83. The two differences are K22-TGV-50 B (time-variable, above) and K24-TGV-117 B.
  For K24-TGV-117 B the main fold puts the secondary at 1 − φ (66.93 vs 10.33 ppt over all sectors; early sectors
  unclear) and the reviewer's fold puts it at φ. The project's report attributes the difference to the refined period,
  but the two periods differ by only 0.0003 %. The reviewer's fold does not mask the other binary, and its per-sector
  re-centring put the primary up to 0.13 in phase from the listed epoch, a spread of 0.22 between sectors (main fold:
  offsets within ±0.0012), so its verdict here is unreliable. In K22 the reviewer's fold puts 38 binaries at 1 − φ, 1
  at φ (TGV-50 B) and 2 unclear, and has no row for 3. One of the 38, TGV-25 B, is not a detection (Section 4); the
  other 37 match the main fold. The project's report counts 87 of 89 agreements; that count matches a comparison of
  the reviewer with the project's adopted phases, which include assumed values for binaries the main fold left open.
- **Ephemeris-fit fold check** (where its epoch is on the listed primary). K22: it agrees with the main fold for 38 of
  the 39 decided binaries; the 39th is TGV-50 B, at φ as expected from the late sectors. K24: it agrees for all 18
  binaries at 1 − φ and for 18 of the 21 as listed (2 undecided, 1 without a fold). K25: it agrees for 11 of the 15 as
  listed; for the other 4 its epoch is off the listed primary. No binary with a usable epoch contradicts the main fold,
  except TGV-50 B. Per-binary values are in the shipped table.
- **Parsing and sign checks.** The listed K22 phases in the project's table equal the journal's machine-readable
  values for all 44 binaries. K24's parsed values match the paper's printed rows for the 7 systems printed in its
  arXiv source (TGV-98 to TGV-104, all 14 rows); these include both conventions (TGV-99 A and TGV-104 B at 1 − φ;
  TGV-98 B, TGV-101 B and TGV-103 B at φ). The same fold code finds 21 K24 phases and 15 of 16 K25 secondary times as
  listed, so the K22 result is not a sign error in the folding. (These checks were made for this record and are not
  part of the build script.)
- **Primary depth.** "Primary" means the eclipse at the listed T0. The primary is deeper than the eclipse at 1 − φ in
  38 of the 39 decided K22 binaries, and at least 20 % deeper in 28 (all-sector losses). In the other 11 the two are
  within 20 % (for example TGV-52 B, 205.82 vs 204.05 ppt, for which K22 itself lists equal depths, and TGV-92 A,
  28.07 vs 29.60 ppt). For these 11 the result could equally mean that T0 sits on the other eclipse and φ is
  correct. The practical advice (secondary at T0 + (1 − φ) P) holds either way, but the sign of e cos ω is then not
  fixed by depth.
- **The project's adversarial review.** The builder's first-round phase table (file time 09:17 UTC on 2026-11-20)
  already flagged K22 as mirrored in 14 of the 15 eccentric clocks its archival-timing rule could decide (in all it
  flagged 22 of the 41 K22 binaries the reviewer later folded, including some its rule could not decide); the review
  judged that rule unable to test the convention. A first reviewer agent then folded the TESS light curves
  independently (outputs 09:28 UTC) and found 38 of 41 K22 binaries at 1 − φ. A second reviewer agent summarised that
  fold, ran its own spot fold on 7 K22 binaries the builder had not flagged (7 of 7 at 1 − φ) and reported the effect
  as a critical finding. The builder then wrote the main fold above. A later critic pass on the project's results
  inventory noted that 'all 44 K22 eccentric clocks mirrored' includes 5 set by assumption, and that '39 are mirrored
  from the data'. This record narrows it further (Section 4).
- **Limit on independence.** All three folds read the same light-curve cache and two share most of their method.
  They test the code, not the light curves.

## 6. Limitations

- One light-curve cache, mostly QLP. No fold used data outside TESS.
- The decision thresholds were chosen after the effect was known. The bulk of the K22 result does not hinge on them
  (median loss 58.61 ppt at 1 − φ against 0.83 ppt at φ); individual marginal cases and the K24 split could. Marginal
  cases include K24-TGV-134 A (as listed through the full-phase search, early losses 11.50 vs 7.16 ppt; the
  ephemeris-fit dip is near 0.50, at neither window) and K24-TGV-133 A (mirrored through the full-phase search, with
  loss in both windows: 12.00 vs 20.40 ppt early).
- The ephemeris-fit fold check was set up after seeing the data, and 2 of the 41 K22 binaries at 1 − φ rest on it
  alone.
- Windows are 0.6 eclipse durations wide on each side, so when the two candidate phases are close to 0.5 one eclipse
  can fall in both windows (K25-TGV-223 A, candidate phases 0.045 apart; K24-TGV-166 B, 0.046 apart).
- For 11 of the 39 decided K22 binaries, depth alone does not show which eclipse is the primary (Section 5).
- Undecided binaries keep whatever convention their catalogue uses; we give no verdict for them.
- Not covered here: periods, depths, durations, or secondary eclipses missing from the catalogues. The project's TESS
  search also flags 32 binaries for which the catalogues list no secondary depth (3 of them, K24-TGV-123 B and 142 A
  and K25-TGV-243 B, list a secondary phase or time); those candidates are not vetted (some found dips are as deep as
  the primary, which could mean a period alias), so they are not part of this record. In K24-TGV-113, -123 and -142
  the secondary phase and the secondary depth are listed on different binaries; the two such phases more than 0.02
  from 0.5 (TGV-113 B, TGV-142 A) were not tested.

## 7. What is new and what is not

Within the files we could check, no earlier notice exists. K22 defines the column only as "Secondary phase" (table
note and machine-readable header). The LaTeX sources of K22, K24, K25 and of Majewski et al. 2025 (arXiv:2511.07554, a
speckle-imaging follow-up of TESS quadruple candidates), which the project holds, contain no erratum or remark on the
K22 phases (we searched them for "erratum", "convention", "mirror" and "incorrect"; the hits concern other matters).
K22 derives e cos ω from the phase difference between primary and secondary eclipses and plots its distribution; if
that used the listed phases, its signs for the eccentric binaries would be flipped. We did not check this, nor
whether K24 or K25 show the same. The local copy of arXiv metadata has no erratum entry for any of the three papers.
The project's ADS records list detailed published studies of two systems in the shipped table, K22-TGV-89 (Kostov et
al. 2021, ApJ 917, 93) and K24-TGV-134 (Powell et al. 2025, ApJ 985, 213, a photodynamical model), and the TESS Ten
Thousand catalogue (Kostov et al. 2025, ApJS 279, 50), which also lists secondary phases. We did not read their full
texts, which could test the convention independently. We did not search ADS more widely, the journals' errata pages,
or other later papers on individual K22 systems, which may well have noticed the sign of e cos ω for some of them.
Novelty is therefore not established. Within the project, the K22 pattern was first flagged in the builder's
first-round output and established in the internal review of 2026-11-20 (Section 5).

## 8. Files

All files under `files/` are our own; none holds a catalogue value or a light curve.

| file | what it is | sha256 |
|---|---|---|
| `files/secondary_phase_check.csv` | One row per eccentric A/B binary (115): identifiers (`sys_id` = catalogue + TGV number, TIC, binary A/B) and our values: main-fold verdicts (early, late, all sectors), sector counts, flux losses at the reference phase and its mirror (ppt), primary loss, full-phase search phase and S/N, apsidal flag, reviewer verdict, ephemeris-fit fold deficits with fit grade, the same-branch test and the check's verdict, the K25 column test, and `phase_column_status` (what a user of the phase column should assume). | 574974548b49fef34925db3db9378a75c7961bad06039f9af9e39659df31cd4f |
| `files/tess_sector_folds.csv` | One row per binary and TESS sector of the main fold (553 rows, 106 binaries; 510 with a detected primary): identifiers, sector, light-curve product, re-centring offset of the primary (phase), losses at the primary, the reference phase and its mirror, the sector's noise (ppt), whether the primary was detected, and the number of points. | 3474e45dd473076e709a09baa97ce7edbd44e37ad2a8feba444ca6950c18bd40 |
| `files/summary_counts.json` | The counts this README takes from the build script: verdicts per catalogue, agreement with the reviewer fold, the ephemeris-fit fold check, catalogue context, K24 conventions and light curves. Counts quoted from the project's reports and other files, the K22 C binaries and the parsing checks of Section 5 are not in it. | 40a9da0e9aaede7ee3c1612d6ac26ba351821d57cb7c732eaf0fabaea827a7b2 |
| `files/fig_listed_vs_mirror.png` | The figure above. | ba4256aeae2c1f37abeb8ad78900f5b4144d52f300b92c360b46e2dc6225a87b |
| `files/build_phase_table.py` | The script that made the four files above from the project's tables (paths are arguments; written for this record, nothing redacted). | a61e653af6fa41846862a01c9e0619f1d9dc02e5e95cc6b1b7e13fd1486621a5 |

Column notes for `secondary_phase_check.csv`: `reference` says which listed quantity the fold's reference phase comes
from. `verdict_tess` is relative to that reference (`mirrored` = secondary at 1 − reference). `ephem_fold_verdict` is
the ephemeris-fit fold check, relative to the same reference (`epoch_off_listed_primary`: not usable; `no_fold`: no
value). `phase_column_status` is the main-fold verdict relative to the listed phase column; it differs from
`verdict_tess` only for K25, and it does not include the ephemeris-fit fold check (for K22-TGV-11 B and TGV-65 A it
reads `no_usable_tess`). `reviewer_fold` is the reviewer's verdict as it stands; for K22-TGV-25 B it is an artefact
of negative losses (Section 4). Loss columns are in ppt of the normalised flux; negative values are noise.
`phase_found_*` is the phase of the deepest dip outside the primary, measured from the re-centred primary. The
sector counts are integers and are empty where the main fold had no usable sector. In `tess_sector_folds.csv` the
losses are relative to the same reference; `noise_ppt` is the sector's robust scatter of the binned profile, and a
primary counts as detected when its loss exceeds 4 times that noise and 1 ppt.

## 9. Data sources and provenance

Third-party inputs (not shipped; journal and VizieR tables):

- K22 machine-readable Table 1 (`apjsac5458t1_mrt.txt` per its header), saved by the project on 2026-11-20 (file time
  07:54 UTC); sha256 01ba0b1a760858954a37bee02eb26ba6bb5ce36c37f5088cafbcad167523aef0. Re-fetch from the journal's
  online table for doi:10.3847/1538-4365/ac5458.
- K24 tables `targets` and `bincomp` of VizieR J/MNRAS/527/3995, from the CfA mirror, query time
  2026-11-20T07:57:37; requests
  `https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=J/MNRAS/527/3995/targets&-out.all&-out.max=unlimited` and
  the same with `bincomp`; sha256 21df482df16e02fdd0ff7c36cd2fde4b572411a64a6550caaa6ae0180b9ebc91 (targets) and
  d4ae3e297776369609509dacec3174f16626e438ec823bd98644dc9bd0593f34 (bincomp).
- K25 machine-readable Table 2 (`ajae1b8at2_mrt.txt` per its header), saved by the project on 2026-11-20 (file time
  07:54 UTC); sha256 d83846c5b5730e781cfd25bee44d4cbc1673e8dfea79eba9401abbb5fec25dfb. Re-fetch from the journal's
  online table for doi:10.3847/1538-3881/ae1b8a. The same table is VizieR J/AJ/171/29 `table2`, which the project
  also saved from the CfA mirror (query time 2026-11-20T07:57:47; request
  `https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=J/AJ/171/29/table2&-out.all&-out.max=unlimited`; sha256
  a360e7c301e19bfb737868bc5bd1f18dc24be233d456dfbf7a7f8dc402b42be1).
- TESS light curves from MAST, re-fetchable by TIC number (in `secondary_phase_check.csv`) and sector (in
  `tess_sector_folds.csv`). The TESScut aperture light curves (44 of the 449 used) were made by the project from MAST
  TESScut cut-outs and can be rebuilt from them: 11 x 11-pixel cut-outs per sector, aperture = pixels within 1.6 px of
  the target position (2.2 px if fewer than 2 pixels), the position being the Gaia DR3 one from the project's parsed
  catalogue table, else the catalogue's (all 250 targets have a DR3 position), background = per-cadence median of the
  pixels outside the aperture that are among the faintest 40 % of the median image, cadences with quality flag 0 and
  positive flux, sectors with fewer than 100 such cadences dropped, flux divided by its median; no crowding
  correction. The recipe is in the project's `wp_ephem/scripts/tesscut_sap.py` (listed below); a rebuild need not be
  byte-identical if MAST reprocesses the full-frame images.
- The project's parsed catalogue table also holds Gaia DR3 columns; apart from the TESScut aperture positions above,
  this record uses none of them and ships none.

Project files read by the build script or quoted here (paths relative to the project; sha256 computed for this
record):

| project file | sha256 |
|---|---|
| `data/catalogs/targets_master.csv` (parsed catalogues) | e974e8710871001a553f1366c5787f280191698fbfa3a60be8d1242e21102147 |
| `wp_archphot/out/phase_convention.csv` (main fold, per binary) | c7954eda783f382ce05438f418816bec9c7e7b7fa73bf9f5c5676d839d6c4032 |
| `wp_archphot/out/tess_phase.csv` (main fold, early/late/all) | c84d4ec4dcb95124ae11b9c85905e159b0a4e9b73a0fe007fb1b52383c89bb11 |
| `wp_archphot/out/tess_phase_sectors.csv` (main fold, per sector) | 4f6cc7eb0c453c074347a977012f6dbc6b44222677df394fac9c8c4e9683bd10 |
| `wp_archphot/out/wave1/phase_convention.csv` (builder's first-round table) | 8364380c88742ad0eaa6b56378f4561a8108a6bedeace8abd1f8c8cdf40fbe05 |
| `wp_archphot/out/clock_table.csv` (adopted clock table; the 32 TESS-found secondaries) | dc1e6bc8bbeefb3589b1e6cc934cb917efcf3ba10c2488955b4dfbc6b5ee19e1 |
| `wp_archphot/review/out/phase_mirror_tess_summary.csv` (reviewer fold) | d348edc0edb66a47d0f4d6815e0cf3d5312d1cd2dc15d6f2bd9cab26a5ecc9b5 |
| `wp_archphot/review/out/phase_mirror_tess_all.csv` (reviewer fold, per sector) | bc1cea8fb8ffe4c0225e3909cc1709fe411e3f6f82dba6c2c80087e63254406d |
| `wp_archphot/review/out/r2_mirror_spot.log` (second reviewer's spot fold) | 4154fe2bf4ba326a324a48ebb3c94f84054feeb96e77e35cbdea6ec9cd529c14 |
| `wp_ephem/out/validation/fold_check.csv` (ephemeris-fit fold check) | 0008719b18d52ebfe8dedc1700e217ec2124802b22d222a624d9021aec4d606b |
| `wp_ephem/out/ephemerides.csv` (ephemeris fits) | ced3a34d92ea5bb0f5f7a3268326a28f9b8be4c477997d158431107d32696352 |
| `wp_archphot/scripts/tess_phase.py` (main fold code) | 8228d29989420ac7c992aeaae835a510d41b3bad4e0ab5734113b9398c3aab68 |
| `wp_archphot/src/adopted.py` (adopted-phase rule) | d9060d7856c4b328d67d9e33a803806929dbe06aacbe177529ea63da301c52b2 |
| `wp_archphot/review/scripts/check_phase_mirror_tess_all.py` (reviewer fold code) | d2d6e00c1d2ac2e049e20a340f80ddd3f0e23cd05d4484072a582a7f6dd0ce2e |
| `wp_archphot/review/scripts/r2_mirror_spot.py` (second reviewer's spot-fold code) | f8bd46b40f41d9dc96d05055cf1cb72d3d698b299a9e3577f42eb04cc6179819 |
| `wp_ephem/scripts/validate_fold.py` (fold-check code) | 40126b4bb28d3158b3dfc216fca23d838ca4d6ac6538cd7766356a170264a75f |
| `wp_ephem/scripts/tesscut_sap.py` (TESScut aperture photometry code) | 6c4bffca7fb0ab62d5f577ee6f82c034ec790bef94278a6c95e46a7d2e0236c8 |
| `wp_archphot/REPORT.wave1.md` (builder's first-round report) | bcebd6c2c4baa264f64177b2fd9dcf442a20e973e4d373ed0a6f60ed13be748e |
| `wp_archphot/REPORT.md` (builder's report) | 986987d8fd9e9a4ea574046a92caa2e1a90ee20ad3b4993f3525d19a7bba5bb3 |
| `wp_archphot/review/REVIEW.md` (second reviewer's report) | 26bb03d2d7f06c855685a2041de845a85ef70761bec3b3f0a1cf524de626a294 |
| `wp_ephem/REPORT.wave1.md` (light-curve download and TESScut photometry) | 6089291b233e682cf9372d9708fef8025493e3ae615e1adecf031c61cc1a30eb |
| `wp_ephem2/REPORT.md` (later ephemeris report) | 92e6c40a60c645e5412745ba4cc6cdcec76a98d8cd7e178f9bdbfb7a63187b00 |
| `docs/notes/unpublished_results_inventory_20261207.md` (results inventory with the critic pass) | 0b298a51731736515cdaf1ad64712d6c5aca93cef8b5e2b45e365c829c97fde4 |
| `wp_lit/out/update_2026-11-21_ads/merged_all.json` (ADS records) | 1ed918e15032affc6656c2f5dad83396dcaf9995d56121999d6fdf85fc63bc7a |
| `data/raw/arxiv/2202.05790/main.tex` (K22 LaTeX source) | a861ba54e4f88eb011af19562fdcdaf480e76e41550ab03323a701b523394917 |
| `data/raw/arxiv/2309.14200/main.tex` (K24 LaTeX source) | 029b3b158e6bfb5accb6f0f086e3c91cd319623140ff53d26bd6afeb90274d87 |
| `data/raw/arxiv/2510.27470/main.tex` (K25 LaTeX source) | c1b62c82da736fc3062ecd5e065023678838ca9ef974a6df43e6b90f52abdd40 |
| `data/raw/arxiv/2511.07554/Quad-paper.tex` (Majewski et al. 2025 LaTeX source) | f8a4616385e8a89d6c8fbd074ef5ded67971f82914c86570cb9db5cfb2047b04 |

The project's scripts are not shipped: they hold local paths. The light-curve cache is not shipped; the MAST light
curves are public there, and the TESScut aperture light curves can be rebuilt from MAST TESScut cut-outs.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the main TESS fold (the project's builder agent), the independent
reviewer fold (a first reviewer agent, stopped partway through its review), the spot fold and the critical finding (a
second reviewer agent), the ephemeris fits and their fold check (another work-package agent), and the counts,
cross-checks, figure and text of this record (a drafting agent of the publishing hub working from the project's
files). The two reviewer agents were separate from the builder agent. Before publication, separate AI review agents of
the publishing hub re-checked the numbers, hashes and licence status of this record against the project's files and re-ran
the build script; an AI agent applied their findings. No person reviewed this record before publication. The
publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work uses data from the TESS mission, public at the Mikulski Archive for Space Telescopes (MAST). NASA's Science
Mission Directorate funds the TESS mission. The light curves include MAST high-level science products (QLP,
https://archive.stsci.edu/hlsp/qlp; TESS-SPOC; GSFC-eleanor-lite; TGLC); MAST's data-use terms are at
https://archive.stsci.edu/publishing/data-use.

The MAST products used are SPOC light curves, the high-level science products named above and TESScut cut-outs, all
under MAST's data-use terms; we did not check the pages of TESS-SPOC, GSFC-eleanor-lite and TGLC for this record.

This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier).
The original description of the VizieR service was published in 2000, A&AS 143, 23. (We used its CfA mirror, for the
K24 tables and a copy of the K25 table.) VizieR's terms: https://cds.unistra.fr/vizier-org/licences_vizier.html.

Catalogues: Kostov et al. 2022, ApJS 259, 66 (doi:10.3847/1538-4365/ac5458); Kostov et al. 2024, MNRAS 527, 3995
(doi:10.1093/mnras/stad2947); Kostov et al., arXiv:2510.27470, 2025, published as AJ 171, 29, 2026
(doi:10.3847/1538-3881/ae1b8a; we keep the project's label K25). Their tables keep their publishers' terms; no row or
column of them is shipped. AAS journal terms (K22, K25):
https://journals.aas.org/article-charges-and-copyright/. The terms of MNRAS (Oxford University Press) for K24 were not
established for this record. The hub licence notice
(sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544) states the terms for third-party data.
