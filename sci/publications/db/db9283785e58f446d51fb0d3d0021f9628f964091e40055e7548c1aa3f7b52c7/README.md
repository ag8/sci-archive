# Signed before Gaia DR4: our scan-law and clock models predict onboard-log rows of the GRB 141221A afterglow at 2014-12-21 09:58:31.7 UTC (p = 0.75) and at ≥ 59 of 118 transits of 2026 ED138 (p = 0.80)

**Status: pre-registration. This bundle contains no data from the Gaia DR4 release.** It does contain DR4-family
data from ESA's public DR4 prerelease sample of June 2026 (12 sources that are not targets here): 1,008 `transit_id` values with
their times, positions and G in `preregistered.csv` (control C1, section 5.4). The original work also used that
sample to check the clock model, to validate the scan-law predictor and to build the astrometric-gap flags in the
frozen files (section 6b). We assembled the bundle on 2 December 2026 between 06:19:19 and 06:37:15 UTC. We
corrected it after a check within the project between 06:58:51 and 07:04:16 UTC, and again after an early review by a
separate session and a delta review from 07:09:49 UTC on (times from `date -u`; section 4 lists every change with its
time). Gaia DR4 opens at
11:00 UTC on the same day. The original prediction files are
from 21 to 27 November 2026 and are wrapped here unchanged. **The RFC 3161 timestamp from FreeTSA that is added when
this bundle is signed is the authoritative proof that the bundle existed before the release.** The file times and
the times written inside the files (quoted below) are supporting records only, because we control the machine that
wrote them.

This is a contribution to the campaign *What will Gaia's new star catalogue show? Predictions signed before its
release on 2 December 2026* (`sci:sha256:404569e9df5db33b9681c056a30018f329e3057fc59031338e0c651275f1444e`).

## 1. Question

ESA's list of DR4 contents (local copy saved on 21 November 2026) and the DR4 draft data model (26 June 2026) give a
new table, `onboard_detection_af_xp` (TAP access; 154,760,472,468 rows, 1.9 TB in that list). The draft says that it
has one row for each confirmed on-board detection of the satellite from July 2014 to January 2020 (a "(very nearly)
complete inventory", section 11): its time (in `transit_id`), its
field of view (FoV) and CCD row, a rough position and an on-board G magnitude. Many rows are never matched to a
catalogue star. They include asteroids, image artefacts and, possibly, short optical transients that Gaia saw only
once. Before anyone uses this table to search for unknown objects, it must pass a simple test: **does it contain
known objects exactly where and when a model of the satellite's scanning says they must be?**

We predict the answer for three kinds of known target:

1. a fading gamma-ray-burst afterglow (GRB 141221A), seen in one transit only, and an unexplained short alert
   (Gaia18auq);
2. a slow, faint distant body that Gaia could not know about (the dwarf-planet candidate 2026 ED138, found in
   October 2026);
3. the interstellar comet 2I/Borisov (added on 2 December 2026).

**Terms (added after the early review by a separate session).** Transit: one crossing of a sky position over Gaia's detectors.
Visit: a group of transits within a few days. FoV 1 and FoV 2: Gaia's two telescopes (fields of view). CCD row: one of
the 7 rows of detector chips. AF1: the first CCD strip of the astrometric field; a transit time is the time at AF1.
OBMT: on-board mission time (the satellite clock). TCB: Barycentric Coordinate Time. G: Gaia's magnitude scale; a
larger number is a fainter object. arcsec ("): 1/3600 degree. Frozen file: a file written before 2 December 2026
whose hash or time was recorded then (section 4 says which).

## 2. Predictions in one table

Probabilities are **subjective**. We wrote them on 2026-12-02 at 06:28:55 UTC (`predictions.json`, field
`stated_utc`), with the reasons in section 5. The rules (times, positions, windows, thresholds) come from the original
files listed in section 4 unless the table says "added 2 Dec". Four of these files had no hash recorded when they were
written; their time evidence is the file time or a time written inside the file (section 4). The void rule (section
5, added on 2 Dec after the early review by a separate session) says when a prediction is not scored.

| id | target and table | prediction (the exact rule is in section 5) | probability | rule fixed |
|---|---|---|---|---|
| P1 | GRB 141221A, FoV1; `onboard_detection_af_xp` | a row within 2.0" of the afterglow, FoV 1, AF1 time 2014-12-21 09:58:31.7 UTC ± 2 s (T0 + 1.856 h) | 0.75 | time, position, FoV, row, ±120 s window 2026-11-21 10:56:53Z; 2.0" in the ADQL file (mtime 10:57:20Z); ±2 s in the note (not later than 12:13:46Z) |
| P1b | same row | onboard G = 21 − g_mag/64 is in 19.55–20.25 (19.9 ± 0.35) | 0.65 | note, not later than 2026-11-21 12:13:46Z (not hashed) |
| P1c | same row | CCD row 1 | 0.95 | 2026-11-21 10:56:53Z |
| P2 | GRB 141221A, FoV2 | a row within 2.0", FoV 2, AF1 time 11:45:05.9 UTC ± 2 s (T0 + 3.632 h); expected G about 20.5, near the limit | 0.40 | as P1; but ±2 s by analogy with P1, added 2026-12-02T06:28:55Z (the note gives ±2 s only for FoV1) |
| P3a | Gaia18auq, alert epochs | rows within 2.0" at both alert detections (2018-04-01 06:16:04.2 and 08:02:38.9 UTC, G 17.78 and 17.74) | 0.90 | windows and position not later than 2026-11-21T11:39:56Z (file mtime); 2.0" radius taken from the project's release-day targeted-control code (mtime 2026-11-21T10:57:19Z, not hashed; the note of 21 Nov expected alert epochs within about 1"); pass condition and probability added 2026-12-02T06:28:55Z |
| P3b | Gaia18auq, alert null epochs | at least one row within 2.0" at the two following transits that the alert light curve gives as null (12:16:34.2 and 14:03:19.2 UTC) | 0.55 | windows and position not later than 2026-11-21T11:39:56Z (file mtime); 2.0" radius taken from the project's release-day targeted-control code (mtime 2026-11-21T10:57:19Z, not hashed; the note of 21 Nov expected alert epochs within about 1"); outcome definition and probability added 2026-12-02T06:28:55Z |
| C1 | control, 1,008 DR4 prerelease transit_ids | at least 1,000 found; decoded FoV and row agree for at least 99 % (this clause cannot fail; section 5.4) | 0.90 | ids 2026-11-21T10:56:53Z (v3 CSV); original expectation all 1,008 present (note, not later than 2026-11-21T12:13:46Z); thresholds >= 1,000 and >= 99 % added 2026-12-02T06:28:55Z |
| P4 | 2026 ED138, frozen `rule_log` | **59 or more of 118** predicted transits have a row within 2.0" with onboard G in 19.1–20.3 (FAIL below 30); every such row counts, and chance alone gives about 20–30 (section 5.5) | 0.80 (FAIL 0.10) | 2026-11-21 22:35:27Z (time inside the rule file; its own hash was not recorded then, section 4); the condition decoded FoV 1 or 2 added 2026-12-02T06:28:55Z (it can only lower the count); erratum: section 6a |
| P5 | 2026 ED138, frozen `rule_shortcut`; `all_source_astrometry` | 18 or more of 36 visits have a few-transit source within 4.0" | 0.50 | 2026-11-21 22:35:27Z (as P4) |
| P6 | 2I/Borisov; `onboard_detection_af_xp` | 4 or more of 8 predicted transits have a row within 5.0", same FoV | 0.65 | inputs not later than 2026-11-27 03:07:03Z; threshold and probability added 2 Dec |

Two more rules are recorded in the frozen files but not scored by this bundle, because they need the project's
linking code: the ED138 blind-link rule (`rule_blind` in `ed138_prereg.json`) and the project's 2I linker rule
(section 5.7). We give no probability for them.

![Predicted onboard G of each target](files/fig1_predicted_g.png)

## 3. Why we expect these results

**The method.** Gaia spins once every 6 hours and scans the sky with two fields of view 106.5° apart. If the
scanning law and the on-board clock are known, the time at which any sky position crosses the focal plane, the FoV
and the CCD row can be computed. The original work did this with:

- a scan-law predictor that uses ESA's commanded scan law to 2017-05-28 and a fitted nominal scanning law after it;
- a clock model: TCB at Gaia = OBMT + a quadratic fitted to the commanded scan law's (OBMT, TCB) pairs (rms 1.2 ms),
  plus an AF1 offset of −2.2153 s, which is the median over 3,076 Gaia DR3 asteroid (`sso_observation`) AF1 epochs;
- the `transit_id` bit layout of the DR4 draft data model (OBMT in bits 17–58 in units of 204,800 ns; FoV code in
  bits 15–16; CCD row in bits 12–14; AF1 pixel in bits 0–11). The data model writes the FoV formula as
  `1 + (transit_id >> 15) & 0x03`; it must be read as `1 + ((transit_id >> 15) & 3)`.

Validation before DR4 (all from the original notes):

- all 879 Gaia Science Alert light-curve epochs used fell within 60 s of a predicted transit once the alert times
  (barycentric TCB) were converted to Gaia time;
- the GRB 141221A crossing was recomputed by a separate check within the project, with its own code and geometry and
  a calibration on 10,074 real DR3 CCD records: 09:58:31.53 UTC, row 1, AF1 pixel 1307 (claim: 09:58:31.7 UTC, row 1); FoV2 11:45:05.75 UTC,
  row 5 (claim 11:45:05.9 UTC). In 2-fold cross-validation the check predicted the CCD row of 1,443 of 1,443 AF1
  records;
- see disclosure (b) in section 6 for the check of the clock on DR4 prerelease data.

**GRB 141221A** (Swift trigger 622006, T0 = 2014-12-21 08:07:10 UT; UVOT position 198.28671 +8.20522, ±0.43").
Gaia's FoV1 crossed the afterglow 1.856 h after the burst. Real Gaia DR3 detections show that the instrument was
acquiring in the same FoV and CCD row at that time: the asteroid 2002 GE39 (G = 20.17) 12.2 s later and 0.20° away,
and 1994 TA1 (G = 19.42) 47.5 s before the crossing. No known DR3 or DR2 data gap covers the crossing. The frozen v3 CSV gives both GRB 141221A rows
`astrom_gap_flag` False and `gap_reason` "DR4_empirical_margin:uncertain end of gap (core to td 1813.24; next usable td
1822.03)". This text marks a margin of an empirical gap model for DR4 astrometry, which a related project of the same
team built from the DR4 prerelease sample (original note, item 4; disclosure (b)). The core of that gap ended at td
1813.24 (days from 2010-01-01T00:00 TCB: 2014-12-19, about 05:46 TCB, 2.2 days before the crossing; the original note
says 2014-12-18). An astrometric-processing gap need not remove rows from the onboard log, but this text marks a risk
for P1 and P2. The afterglow
had no catalogued source within 6.7" (Legacy Survey DR10) or 35" (Gaia DR3). Its expected brightness at the FoV1
crossing is G ≈ 19.9 ± 0.35 (original note, from GCN 17209 i' = 20.1 ± 0.3 at 2.61 h, GCN 17212 colours and GCN 17208
decay index α ≈ 0.8). The separate check within the project also fitted the published light curve (Bardho et al. 2016) and
gave G ≈ 19.4–20.0 (extreme 20.3). The onboard detection limit is about G 20.7.

**Gaia18auq (AT 2018apq)** at 4.76359 +53.82678 (b = −8.7°). It was detected at G 17.78 and 17.74 in one FoV pair on
2018-04-01, then the alert light curve gives null in both FoVs of the next pair (6.0 and 7.8 h after the first
detection), and Gaia never detected it again in 149 epochs. ZTF detected the same position (0.09" away) at r 19.83 on
2019-07-04 and r 17.99 on 2020-07-22 (TNS AT 2018apq; ZTF19abdqfdd), so the source recurs; this supports the CV
reading in P3b (section 5.3). It has no Gaia DR3 source within 10" and no known asteroid
within 600". The alert light curve's "null" is not a reliable non-detection: for sources that are present at
G < 18.5, it occurs in 5.8 % of transits and in 0.75 % of FoV pairs. The DR4 log decides whether the source was there.

**2026 ED138** (found in early Rubin data, arXiv:2610.38693; distance about 46 au). Other teams found it in older
data: TESS images (arXiv:2610.40106; also the blind TESS search for trans-Neptunian objects, arXiv:2611.18452), HATPI
images (Hartman et al., Research Note of the AAS, accepted; code doi:10.5281/zenodo.24407437), VVV images of 2010–2011
and Schmidt plates of 1954–1991 (Puerto, doi:10.5281/zenodo.23740113 and doi:10.5281/zenodo.23765290), a century-long
archival search with photographic plates from 1937–2000, VISTA near-infrared images from 2010–2017, SkyMapper and ATLAS
(arXiv:2611.02371), and OGLE images (arXiv:2611.15959). So P4 and P5 test the onboard log and our time model; the orbit
is known from these other data. The frozen magnitude assumption in `ed138_prereg.json` ("papers H_V 3.11-3.19") uses
H_V = 3.11 from arXiv:2611.02371 and H_V = 3.19 from arXiv:2610.38693. ED138 cannot be in the Gaia DPAC
input list of known solar-system objects. From a JPL Horizons Gaia-centric ephemeris (JPL#2, solution 2026-10-29,
115 observations 1937–2026) and the scan law, the original work predicted 118 in-FoV transits in 36 visits
(2014–2019: 3, 10, 50, 38, 9 and 8 per year; FoV1/FoV2 61/57) at G 19.62–19.73, in Galactic-plane fields with
2.1–5.3e5 DR3 sources per deg² at G < 20.7. Interpolated positions agree with exact Horizons positions to 0.10"
(median) and 0.20" (maximum).

![ED138 transits and count scale](files/fig2_ed138.png)

**2I/Borisov.** The project's slow-mover work predicted 8 Gaia transits in 4 visits (2019-10-23 to 2020-01-10) from
the JPL#54 orbit, with onboard G 19.84–20.17 after an assumed coma penalty, and per-transit detection probabilities
0.91–0.99 from its detection model (`twoI_signal_inputs.csv`, column `p_det`).

## 4. The original frozen files

All files below are in `files/original/`. Each is a **byte-identical** copy of the project file. On 2 December 2026
we compared every copy with the project file (`cmp`: identical; run at 06:35:57 UTC and repeated by later checks) and
computed its SHA-256 (`files/integrity/sha256_check.txt`; hashes computed 06:32:03 UTC; `cmp` re-run 06:35:57 UTC; the
text of its `ed138_prereg.json` row was reworded at 07:20:02 UTC, with no hash changed). Where the project recorded a
hash at freezing time, the hash today is the same.

| file | sha256 | recorded hash | time evidence |
|---|---|---|---|
| `ex10-1/preregistered.csv` (v3, 2,274 rows) | `c40403d41313510fee4f230cfbdcd5625ef70c50498448f9691134ef285dd850` | same, in the project's `preregistered.sha256.json` | `created_utc` 2026-11-21T10:56:53.961693Z in that record |
| `ex10-1/grb141221a_dr4_queries.adql` | `91e001e67237505f81f6d36787f97e2e9b11d6ffa81a92cb1c8c6bc0c7c49ce8` | none | file mtime 2026-11-21T10:57:20Z only |
| `ex10-1/gsa_null_epoch_tests.csv` (75 rows, includes Gaia18auq) | `67240d938beef3add3497de4d8f56b8e76e3acdaa6d94ac95cdd4740bb943c38` | none | file mtime 2026-11-21T11:39:56Z only |
| `onboard_log/ed138_prereg.json` (rules) | `ecb05a4779eff6773c05338af51875a63118147b07178329c6a3b6aa77d2f3f3` | none at freezing: the file records the hashes of the two CSVs below, but not its own. The earliest record of its own hash that we found is a project check note (file mtime 2026-11-27T04:47:38Z), which says that it found no earlier record | `frozen_utc` 2026-11-21T22:35:27.231677Z inside the file, and the file mtime 2026-11-21T22:35:27Z; the thresholds 59/118 and 18/36 are also quoted in a project note last changed 2026-11-22T00:15:35Z (erratum: section 6a) |
| `onboard_log/ed138_preregistered.csv` (118 transits) | `408386b3db86b3a3199cb8c2e8b6de0fb126afa378c420ccf36bf53d70119c45` | same, in `ed138_prereg.json` | as above (erratum: section 6a) |
| `onboard_log/ed138_visits.csv` (36 visits) | `c4afb068b851b853491c715698b755cb27ba82903951ec44d80a01b325abaeb2` | same, in `ed138_prereg.json` | as above |
| `slowmover/twoI_signal_inputs.csv` (8 transits) | `0c2a7edf6e0528aa6d2c9be386992aa75f821f0be7b0425418bef27bb9942e72` | same, in the project manifest `frozen_release_day2_v1.json` (`frozen_utc` 2026-11-27T08:05:17Z; the manifest is not in this bundle) | file mtime 2026-11-26T23:59:45Z |
| `slowmover/queries_2i.jsonl` (8 ADQL queries with the 2I windows; the project kept this copy as an input of its day-1 mock test) | `671ff756cbca723b8a19cd25f4eaf70e03507b91fff1c82ddd3fcd37d0b2f385` | none | file mtime 2026-11-27T03:07:03Z only |

**Version chain of `preregistered.csv`** (from the project's hash records; quoted in
`files/integrity/hash_records_quoted.json` with one change: the field `file` held a private absolute path, which we
replaced with the bare file name, so these quoted copies are not byte-identical; the original record files have
sha256 `82589b63969f7c2ba6cda1e89702d6a8d7c841f599edc4e26c2f206dfc8e561f` (v3 record) and
`346ddc3748f211f02b485fc2a602a503b0efd63f282cb65c8709f33bf786f959` (v1 record)):

- v1, sha256 `87d20687983a9371ed9e6b95fbd11af8e8b1abe4a861acb8a91838362e015ebd`, `created_utc`
  2026-11-21T10:37:38.2135Z. Superseded: it treated the alert light-curve times (barycentric TCB) as UTC at Gaia (up
  to about 10 min wrong), and it stored 17-digit `transit_id` values through float64, which corrupts them.
- v2, sha256 `e3a38854f65a3200c362161dc44c1c78351d017d1d408399cc870b4e0bdc6868` (no time recorded; between v1 and
  v3). Superseded: it fixed the times but still had the float64 corruption.
- **v3 (wrapped here)**, sha256 `c40403d4…d850`, `created_utc` 2026-11-21T10:56:53.961693Z. Change: "v2: gsa_epoch
  times barycentric TCB -> TCB at Gaia (Roemer) -> AF1 (-2 s); v3: exact int64 transit_id_exact/tid_lo/tid_hi/obmt
  (v1/v2 were float64-corrupted)"; `roundtrip_exact_ids_ok: true`. **Read it with the integer columns as text or
  Int64**, never as float64.

**What we added on 2 December 2026** (all new files are outside `files/original/`): this README, `sci.json`,
`files/predictions.json` and `files/predictions.csv` (probabilities stated 06:28:55 UTC; the P3b outcome definition;
the P6 threshold and its use of a 5.0" radius; at 06:36:26 and 06:36:58 UTC we corrected only the provenance text of P1
and P2 and the wording of one reason of P3b, with no change to any rule or probability), the code in `files/code/`, the generated query list
`files/dr4_queries.jsonl`, the mock test in `files/mock_test/`, the two figures, `files/integrity/` and
`files/sciscape/agents.json`. Nothing in `files/original/` was changed.

**Corrections after a check within the project (2 December 2026; times from `date -u`).** No rule, no prediction
statement and no probability changed; `stated_utc` stays 06:28:55 UTC.

- 06:58:51–06:59:26: `write_predictions.py`: C1 reasons (the FoV/row clause is not a test of the decoder) and C1
  provenance (the thresholds are from 2 Dec); provenance of P2 (±2 s), P3a and P3b (2.0" radius, pass condition,
  outcome definition) and P4 (FoV condition); P3b reasons; an `erratum` field in P4; "separate check within the
  project" in place of "independent check".
- 06:59:36: `make_figures.py`: the legend of figure 1 (the FoV2 orange bar is our scaling on 2 Dec); figure 1
  rendered again and copied into the bundle at 06:59:50 (figure 2 rendered again byte-identical, not replaced).
- 07:01:46: this README: the title; the time bracket above; section 2 provenance cells (P2, P3a, P3b, C1, P4);
  the gap flag of the GRB rows (section 3); erratum pointers (sections 4, 5.5); the renaming and `g_mag` notes
  (sections 5 and 8); C1 wording (5.4); P3 provenance and P3b reasons (5.3); P2 tolerance (5.2); the softer gap
  wording (5.5); the fix record of erratum (a) (6a); the scope of the statement on ESA and Gaia servers (6, 9); the
  release-day schedule (8); the exact data-model quote (11).
- 07:02:34: `sci.json`: the title, the abstract (shorter sentences, one spelling of "onboard") and both captions.
- 07:02:38: `predictions.json` and `predictions.csv` written again from the edited script (`edited_utc`
  2026-12-02T07:02:38Z at that point; both files were written again at 07:10:55, see the next list).
- 07:02:38: `LICENSE` written by `sci license` (the SCI baseline license).
- 07:04:16: last edit of this README in this round (the times in this list and in the bracket at the top).

**Changes after the early review by a separate session (2 December 2026; times from `date -u`).** Four AI agents
(Claude Code), run by a separate session on the same machine for the same operator, reviewed the bundle as it stood at
06:37:15 UTC. This is not external peer review. No frozen rule, no
prediction statement and no probability changed; `stated_utc` stays 06:28:55 UTC. Two items are new rules of
2 December: the void rule (section 5) and the P4 reading rule (section 5.5), both written at 07:09:49 UTC.

- 07:09:49–07:10:00: `write_predictions.py`: the void rule (`void_rule` in `predictions.json`); the P4 reading rule
  (field `reading`); P4 reasons (chance level, transits that are not independent); P5 reasons (corrected geometry);
  P1 reasons (the gap flag); the time evidence of `ed138_prereg.json` in the P4 and P5 `recorded` fields.
- 07:10:12–07:10:44: in a scratch folder, the mock test with the changed scorer and predictions: the synthetic inputs
  and the three score files were byte-identical to the files in `files/mock_test/`, so we did not replace them.
- 07:10:55: `score_dr4_onboard_log.py`: it now stops if a column that a rule uses is missing (before, it used 0 for a
  missing `virtual_object_flag`). `predictions.json` and `predictions.csv` written again (`edited_utc`
  2026-12-02T07:10:55Z).
- 07:11:01: `files/mock_test/how_run.txt`: how to make the renamed mock log, and the note on the new mock run.
- 07:13:10: `sci.json`: the title (now with the probabilities, and "rows" because the P4 rule counts every row that
  passes the cuts), the abstract (no data from the DR4 release, but the prerelease sample; the ESA contents list;
  the chance level; the void rule; P1 without the CCD row) and the figure 2 caption; two citations of other
  precoveries of 2026 ED138.
- 07:14:56 and 07:15:57: this README: the title; the status paragraph (prerelease data); section 1 (ESA contents list; at 07:15:57 the exact form of the data-model quote) and a
  terms list; section 2 (source of the rules, P3 radius note, C1 clause, P4 chance level, time evidence of the rule
  file); section 3 (UVOT position rounding 198.28671, gap flag, other precoveries); section 4 (time evidence of
  `ed138_prereg.json`, provenance of `queries_2i.jsonl`, this list); section 5 (void rule, accuracy of the
  coordinates); 5.5 (lost-flag transits, chance level, reading rule, correlated visits); 5.6 (P5 reasons); 6(b)
  (other uses of the prerelease sample); "Other disclosures"; sections 7, 8, 9 and 11.
- 07:20:02 (main session): this README, sections 3 and 6(b): an internal project name replaced by "a related project of the same
  team"; `files/integrity/sha256_check.txt`: the ed138_prereg.json row now says its own hash was not recorded at freezing.
- Not listed above, from a comparison of the versions of 06:37:15 and 07:20:02 by the delta review: "separate check
  within the project" in place of "independent check" (sections 3, 5.1, 5.2, 6(c) and Other disclosures), the times of
  the integrity file (section 4) and the citation reason of Bardho et al. in `sci.json`; they were made in the edits
  of 07:01:46 to 07:15:57 listed above.
- Not done: a new scored item "P4-net" with a probability (we give the reading rule without a probability); a P5
  chance diagnostic in the scorer; a full plain-English rewrite of the README; a void condition tied to the C1 result
  (C1 tests exact ids; a documented change of the id layout voids the predictions under condition (c); an
  undocumented change would make C1 fail, and section 7 then reads a P1 miss as a table or id problem, not a sky
  result); figure 2 is not rendered again (its caption now gives the higher chance level).

**Changes after the delta review (2 December 2026; times from `date -u`).** Three AI agents (Claude Code), run by a
separate session on the same machine for the same operator, reviewed the changes in the bundle as it stood at 07:20:02
UTC, and a separate prior-art check (verdict: cite only) listed works to cite. This is not external peer
review. No frozen rule, no prediction statement and no probability changed; `stated_utc` stays 06:28:55 UTC. Two
rules of 2 December changed: the void rule (the columns of each prediction) and the P4 reading rule (one scale for
every outcome). We checked the new citations in the local arXiv metadata and in the Zenodo record metadata (read
between 07:39:22 and 07:40:29 UTC); the TNS details are from the prior-art check.

- 07:40:29: `score_dr4_onboard_log.py`: a missing column now voids only the predictions that use it (table `USES`);
  the others are scored (before, the script stopped for all predictions); the `queries` command has
  `--omit-columns` for `g_class` and `sp_variant`. The 174 queries it writes by default are byte-identical to
  `files/dr4_queries.jsonl`.
- 07:41:39 and 07:46:33: `write_predictions.py`: the void rule (columns of each prediction; P5 columns `source_id`, `ra`, `dec`;
  `g_class` and `sp_variant`; undocumented `g_mag` coding); the P4 reading rule; P4 reasons (two visits with no rows;
  the age of the FAIL/INTERMEDIATE split); P5 reasons (geometry of the two-transit visits; earlier Gaia work); P3b
  reasons (the ZTF recurrence; the probability 0.55 is kept); R1 is marked as a shortened quote ("[...]"). At
  07:46:33 only the words "after an external review" in the P5 reasons became "after an early review by a separate
  session".
- 07:41:53: `predictions.json` written again (`edited_utc` 2026-12-02T07:41:46Z, the `date -u` time when it was
  generated; new field `void_rule_amended_utc` 07:41:39Z). A field-by-field comparison shows no change to any
  statement, rule, probability or `probability_kind`. `predictions.csv` came out byte-identical and was not replaced.
  Written again at 07:46:33 (`edited_utc` 2026-12-02T07:46:33Z) after the wording change above; only the P5 reasons
  and `edited_utc` differ from the 07:41:53 file, and `predictions.csv` again came out byte-identical.
- 07:41:53 to 07:42:05: in a scratch folder, the mock test with the changed scorer and predictions: the synthetic
  inputs and the three score files were byte-identical to the files in `files/mock_test/`, so we did not replace
  them. Between 07:42:05 and 07:42:19, tests with one column removed gave VOID only for the predictions that use that
  column. Between 07:46:33 and
  07:46:37 we ran the three mock commands again with the `predictions.json` of 07:46:33: byte-identical again.
- 07:42:19, 07:42:26 and 07:46:33: `files/mock_test/how_run.txt`: the note on this mock run and on the column
  tests; at 07:46:33 "early review by a separate session" in place of "external review".
- 07:43:14 and 07:43:21: `sci.json`: arXiv:2611.02371 now has the relation "uses"; new citations: arXiv:2611.18452,
  the HATPI code record, the two notes of Puerto, the TNS page of AT 2018apq and arXiv:1107.2858, 1502.00454 and
  2012.06420. The title and the abstract did not change.
- 07:45:33, 07:45:54, 07:46:49 and 07:47:41: this README: the status paragraph; "early review by a separate session" in place of "external early
  review"; section 3 (gap text and date, the duplicate sentence on the DR3 asteroids removed, Gaia18auq "by Gaia" and
  the ZTF detections, other precoveries and the source of H_V); section 4 (integrity-file times, these lists); section
  5 (void rule; 5.3 P3b reasons; 5.5 reading rule, earlier Gaia work, two visits, age of the split; 5.6 P5 geometry and
  earlier Gaia work); 6(a) files not in this bundle; 6(b) gap-model text; sections 7, 8, 9 and 10 (at 07:45:54: the
  wording of the prior-art check, one pronoun in section 3 and the predictions.csv row of section 10; at 07:46:49: the
  entries of this list for 07:46:33; at 07:47:41: the time of the column tests).

A check within the project of the changes above (read-only) found one wrong time and suggested other changes. We
then made these changes:

- 07:59:15: this README: the end of the Zenodo bracket above (07:39:27 → 07:40:29; a second request for the
  description of one Zenodo record was made after 07:39:27, and no `date -u` was taken for it).
- 07:59:44: this README: 5.5 (the 2018-02-27 transit: in the prerelease sample, 7 of the 12 predicted transits in
  that gap window have no astrometry and 5 are masked); section 6 (the statement on requests to ESA or Gaia servers
  does not cover the reviews or the prior-art check); section 9 (other precoveries "not used directly", because some
  of their positions may be part of the JPL#2 arc).
- 07:59:54 and 08:00:01: `sci.json`: the reasons of the TESS, HATPI, VVV and plate citations say the same. The title
  and the abstract did not change.
- 08:01:49: `score_dr4_onboard_log.py`: `--omit-columns` now takes any onboard-log column except `transit_id`
  (before, only `g_class` and `sp_variant`). The 174 queries it writes by default are byte-identical to
  `files/dr4_queries.jsonl`. `write_predictions.py`: one sentence of the void rule. It was "A query that fails only
  because it selects a column that no rule uses (g_class, sp_variant) is run again without that column; that is not
  a failed query under (d)." It is now the sentence in section 5. Reason: every onboard query selects all the rule
  columns, so with the old sentence one absent column (for example `g_mag`) would make every onboard query fail, and
  condition (d) would void all onboard predictions. That disagreed with "A missing column ... voids only the
  predictions that use it". `predictions.json` written again at 08:01:49 (`edited_utc` and `void_rule_amended_utc`
  2026-12-02T08:01:49Z). A field-by-field comparison shows changes only in `void_rule`, `edited_utc` and
  `void_rule_amended_utc`; no statement, rule, probability or `probability_kind` changed. `predictions.csv` came out
  byte-identical and was not replaced.
- 08:01:06 to 08:01:40 (code identical to the 08:01:49 files, in a scratch folder) and 08:02:00 to 08:02:08 (a copy of
  the bundle after 08:01:49): the three mock commands gave the same input hashes and byte-identical score files (not
  replaced). Tests with `g_mag`, `virtual_object_flag` or `res_ref_time` removed gave the same VOID predictions as
  before; `--omit-columns transit_id` is refused.
- 08:03:06: `files/mock_test/how_run.txt`: notes on the mock runs of 07:46:33 to 07:46:37 and 08:02:00 to 08:02:08.
- 08:02:50, 08:03:15 and 08:03:48: this README: the void rule in section 5 and the instructions in section 8 (08:02:50); the
  entries of this list; at 08:03:48 also the date of the prerelease sample (June 2026, from a project note) in the status
  paragraph.

## 5. The predictions, their derivation and the exact DR4 check

**Common conventions for every check.**

- Table and column names are those of the DR4 draft data model (2026-06-26): `onboard_detection_af_xp` with
  `transit_id`, `res_ref_time`, `g_class`, `sp_variant`, `g_mag`, `ra_low_precision`, `dec_low_precision`,
  `virtual_object_flag`; `all_source_astrometry` with `source_id`, `ra`, `dec`, `matched_transits`,
  `matched_semesters`. **A one-to-one renaming of tables or columns at release does not change any prediction.** The
  scoring script takes a renaming map (`--colmap`) for scoring. Its `queries` command writes the draft names (only the
  schema is an option), so put any renamed table or column names into the generated ADQL before you run it.
- **Void rule (added on 2 December 2026 at 07:09:49 UTC, after the early review by a separate session; the part on
  the columns of each prediction added at 07:41:39 UTC, after the delta review; the sentence on queries that fail
  because of an absent column changed at 08:01:49 UTC, after a check of the delta changes; before the release).** A
  prediction is VOID (not scored, no Brier score, not counted as a miss) if: (a) the table that its rule uses
  (`onboard_detection_af_xp`; `all_source_astrometry` for P5) cannot be queried through a public DR4 archive service
  by 2027-06-30; (b) a column that its rule uses (`transit_id`, `res_ref_time`, `g_mag`, `ra_low_precision`,
  `dec_low_precision`, `virtual_object_flag`; for P5 `source_id`, `ra`, `dec`, `matched_transits` and
  `matched_semesters`) is absent and has no
  one-to-one renamed counterpart; (c) the released DR4 documentation gives a `transit_id` bit layout, a unit of
  `res_ref_time`, a meaning of `virtual_object_flag` or a meaning of the low-precision coordinates that differs from
  the draft data model of 2026-06-26, or a `g_mag` coding with no documented conversion to onboard G (for magnitudes,
  see the `g_mag` bullet below; if the documentation gives another formula, apply it and report it); (d) a query that
  the prediction needs still fails after three attempts on three different days. A failed query is run again; it is
  never scored as an empty result. No other change to a rule (tables, columns, radii, windows, magnitude limits,
  thresholds) is allowed. C1 is scored as stated; its result does not make another prediction void. Columns used by
  each prediction: `transit_id` for all onboard predictions and C1; `res_ref_time` only for the ±2 s checks of P1 and
  P2 (and so for P1b and P1c); `g_mag` only for P1b and P4; `ra_low_precision`, `dec_low_precision` and
  `virtual_object_flag` for P1–P4 and P6; `source_id`, `ra`, `dec`, `matched_transits` and `matched_semesters` for P5.
  A missing column or a changed meaning voids only the predictions that use it. A query that fails only because it
  selects a column that is absent from the released table is run again without that column (`g_class` and
  `sp_variant`, which no rule uses, or a rule column); that is not a failed query under (d), and the predictions that
  use the absent column are VOID under (b). If the released documentation does not state the `g_mag` coding, the draft formula
  G = 21 − g_mag/64 applies. The scorer reports VOID for the predictions that use a missing column and scores the
  others. The same text is in `predictions.json` (field `void_rule`).
- **Time system.** Every window is an interval of `transit_id`, which encodes the on-board mission time (OBMT) of the
  AF1 reference acquisition: OBMT [ns] = 204800 × ((transit_id >> 17) & 0x3FFFFFFFFFF) + 50 × res_ref_time. No
  conversion to TCB or UTC is needed to score. The UTC times in this README are for readers; they come from the
  project's clock model.
- A row counts only if `virtual_object_flag` = 0 and the decoded FoV is 1 or 2 (FoV codes 3 and 4 are calibration
  virtual objects). For P4 the FoV condition is our addition of 2 Dec to the frozen rule; it can only lower the count.
- `g_mag` is the onboard magnitude code (0–1023) of the draft, and onboard G = 21 − g_mag/64. If the released `g_mag`
  holds magnitudes (about 5–21), use it directly in place of 21 − g_mag/64 (P1b, P4; in the scorer, the one line that
  sets `g_onboard` in the function `decode`) and state that change.
- Angular distance uses (`ra_low_precision`, `dec_low_precision`). The data model gives these as 4-byte floats of the
  AF1 window position (resolution about 0.1–0.2"). Their accuracy at G ≈ 20 is not known before the release.
- Score each prediction once. A prediction with a probability is scored by its outcome (and, if wanted, the Brier
  score, which the script prints).

### 5.1 P1, P1b, P1c: GRB 141221A at the FoV1 crossing

- **Prediction.** `onboard_detection_af_xp` has a row of the afterglow at AF1 2014-12-21 09:58:31.7 UTC ± 2 s
  (predicted OBMT 36164712116584896 ns), FoV 1, CCD row 1, at (198.2867083, +8.2052222).
- **Check.** Query `transit_id BETWEEN 23145338954579968 AND 23145492554711039` (the frozen ±120 s window; the same
  bounds are in `grb141221a_dr4_queries.adql`) with a cone around the position. **PASS** if a row has
  `virtual_object_flag` = 0, decoded FoV = 1, distance ≤ 2.0" and |OBMT − 36164712116584896 ns| ≤ 2 s. P1b: the onboard
  G of that row is in 19.55–20.25. P1c: its CCD row, (transit_id >> 12) & 7, is 1.
- **Probabilities.** P1 0.75: the afterglow is 0.4–1.3 mag brighter than the onboard limit, the instrument was
  acquiring in the same row 12 s later, and a separate check within the project (own code and calibration) reproduced the timing chain to 0.14 s; but one faint
  transit is one trial with a detection probability below 1 (data loss and dead time take about 15 % of transits in
  the project model). P1b 0.65: the fit of that separate check says the afterglow may be brighter than 19.55, and the onboard G
  of faint sources has scatter. P1c 0.95: the afterglow is at AF1 pixel 1307, at least 116" from either CCD edge.
- **Radius.** The original note's table says "within 1.5"", but the frozen ADQL file and the project's release-day
  code both use 2.0". We use 2.0" and the script also reports the distance, so a reader can apply 1.5".

### 5.2 P2: GRB 141221A at the FoV2 crossing

- **Prediction and check.** As P1 with FoV 2, CCD row 5, AF1 11:45:05.9 UTC ± 2 s (OBMT 36171106336496712 ns;
  the ±2 s is by analogy with P1, added 2026-12-02T06:28:55Z, because the note gives no tolerance for FoV2),
  window `transit_id BETWEEN 23149431255334912 AND 23149584855465983` (the ADQL file has an upper bound one unit
  higher, …984; this makes no difference).
- **Probability 0.40.** The original note gives G ≈ 20.5 ± 0.35. Scaling the FoV1 range of the separate check (19.4–20.0) to
  T0 + 3.632 h with decay indices 0.8–1.3 gives about 20.0–20.9 (our arithmetic on 2 Dec). Both ranges straddle the
  onboard limit of about 20.7.

### 5.3 P3a, P3b: Gaia18auq

- **Check.** For the four rows with `name` = Gaia18auq in `gsa_null_epoch_tests.csv`, use `tid_lo`/`tid_hi` (±120 s of
  OBMT around the alert epoch converted to Gaia AF1 time) and a cone at (4.76359, +53.82678). A row counts if
  `virtual_object_flag` = 0, decoded FoV 1 or 2 and distance ≤ 2.0".
- **Provenance.** `gsa_null_epoch_tests.csv` gives the positions and the windows (not later than
  2026-11-21T11:39:56Z, file mtime). It has no radius and no pass rule, and no project code reads it on release day.
  The 2.0" radius is the default `controls(radius=2.0)` of the project's release-day targeted-control code (file mtime
  2026-11-21T10:57:19Z, not hashed), which applies it only to the rows of `preregistered.csv`. The P3a pass
  condition, the P3b outcome definition and both probabilities were added on 2 December 2026 at 06:28:55 UTC.
- **P3a (probability 0.90).** Both rows with `gsa_null` = False (the two alert detections) have a row. These are real
  Gaia detections at G 17.7.
- **P3b (probability 0.55 of PRESENT; added 2 Dec).** Outcome PRESENT if at least one of the two rows with `gsa_null` =
  True has a row; ABSENT if neither has. Reasons: the alert comment says "Blue hostless transient rising. Candidate
  CV". A CV outburst lasts days, so the source would still be bright 4–6 h later and the alert nulls would be false
  (PRESENT). A flare that stays bright (G 17.78 then 17.74) for about 1.8 h (1.78 h) and then fades by 3 mag or more
  within 4.2 h is unusual (ABSENT). Against PRESENT: the leading guess of the original note was a giant flare on a
  faint ultracool or M dwarf, which is a real fade (ABSENT); and the note estimated p ~ 2e-4 for 2 false null pairs
  among the 3 such pair opportunities in its sample, if the 0.75 % false-null-pair rate of established sources
  applied. For PRESENT: the note itself says that this rate may not apply right after an alert first detects a
  source; the alert comment says "rising" and "candidate CV"; and the source did not fade between its two detections
  1.78 h apart. We weigh these as near balance and give 0.55. The original note gave no probability. Added on 2 December
  at 07:41:39 UTC: Gaia never detected the source again, but ZTF detected the same position (0.09" away; TNS AT 2018apq,
  ZTF19abdqfdd) at r 19.83 on 2019-07-04 and r 17.99 on 2020-07-22. A recurrence supports the CV reading (PRESENT);
  flare stars can also recur. We keep 0.55 as stated at 06:28:55 UTC and do not change it after this information.
- **Reading.** PRESENT means the alert nulls were artefacts and Gaia18auq is most likely a slower outburst. ABSENT means
  the source faded by about 3 mag or more within 4.2 h, or moved by more than 2" (the script reports the on-board
  suspected-moving-object bits of the detection rows, which test motion).

### 5.4 C1: control on the DR4 prerelease transit_ids

- **Check.** `transit_id IN (…)` for the 1,008 values of `transit_id_exact` (rows with `kind` =
  dr4_prerelease_transit), in batches of 200. **PASS** if at least 1,000 are found and, for at least 99 % of those, the
  decoded FoV and CCD row equal the `fov` and `row_pred` columns. Probability 0.90. The ids are in the v3 CSV
  (2026-11-21T10:56:53Z); the original note expected "all 1,008 exact transit_ids present; decoded FoV/row equal to
  the prerelease values" (not later than 2026-11-21T12:13:46Z); the thresholds >= 1,000 and >= 99 % were added on
  2026-12-02 at 06:28:55 UTC.
- **This is not a prediction about the sky.** The ids come from ESA's public DR4 prerelease sample (DR4-family data).
  The control tests only that the table holds these exact ids and that we handle the integers exactly (versions 1
  and 2 of the file had corrupted these ids). The fov and row_pred values of these rows were decoded from the same
  ids, so every id that is found agrees; the FoV/row clause is not a test of the decoder.

### 5.5 P4: 2026 ED138 in the log (frozen `rule_log`)

- **Frozen rule (quoted from `ed138_prereg.json`; erratum: section 6a).** "LOG PASS if >= 59/118 predicted transits have a log row
  (virtual_object_flag=0) within 2 arcsec of the predicted position inside the +-120 s transit_id window, with onboard
  G = 21 - g_mag/64 within 19.7 +- 0.6. FAIL (<30/118) means the log is not usable for faint plane movers or the
  time/position model is wrong (check GRB 141221A control first)."
- **Check.** For each of the 118 rows of `ed138_preregistered.csv`: `transit_id BETWEEN tid_lo AND tid_hi`, distance
  ≤ 2.0" from (`ra`, `dec`), `virtual_object_flag` = 0, 19.1 ≤ 21 − g_mag/64 ≤ 20.3 (our scorer also requires decoded FoV 1 or 2; see the
  conventions above). Count the transits with at least
  one such row. **PASS** if the count is ≥ 59, **FAIL** if < 30, INTERMEDIATE for 30–58 (the frozen rule names no
  outcome there). The 3 transits with `predicted_lost_flag` = True stay in the count, as in the frozen rule. In the
  project's transit file (not in this bundle), one of them (2018-02-27) is in a core window of the empirical DR4
  astrometry gap model (in the prerelease sample, 7 of the 12 predicted transits in that window have no astrometry and
  5 are masked, so this transit may also be missing from the log); an astrometric-processing gap need not remove rows from the onboard log (the project's note and
  code say this). The other two (2014-10-10) are in decontamination #4 of the DR3 gap list, when the instrument may
  have recorded nothing, so they can be missing from the log.
- **Derivation.** The project's detection model keeps a detection with probability 0.85 (data loss and dead time),
  and 0.91 more if detections within 1" of a star are lost (they are not removed from the log, but may merge with the
  star's window). That gives about 91–100 of 118. The rule counts every row that passes the cuts, so chance
  matches with field stars add to the count. We estimate this on 2 Dec (the estimate is not frozen) from the DR3
  density along the path (2.1–5.3e5 per deg² at G < 20.7 in the project's path-density file, interpolated to the 118
  transit dates) and a fraction of about 0.43–0.45 of these stars in G 19.1–20.3. A position with no ED138 at all
  would still match in about 19–20 of 118 transits from DR3 stars alone (10–25 at the lowest and highest density on
  the path). If unmatched log rows add the project's pessimistic background (0.25 × the star density), this is about
  24–30. Chance alone reaches 59 only if the log is about 3.7 times denser than our DR3-based estimate, but it reaches
  30 at about 1.6 times. So a complete miss of ED138 cannot give PASS, but it can give INTERMEDIATE instead of FAIL.
  Chance matches also fill transits that ED138 misses, so PASS needs only about 40–53 transits with a real ED138 row,
  not 59. The script also counts matches at four positions offset by 10" to measure this chance level
  in the DR4 data (a diagnostic; it does not change the frozen rule). For it, use cones of at least 12" (the generated
  queries use 15"). A public note on the VVV precovery of ED138 (Puerto, doi:10.5281/zenodo.23740113, 2026-10-28)
  used a similar control in Gaia DR1–DR3: sources along the track against shifted tracks, with no excess found. That
  is the closest earlier Gaia work on ED138. It is a catalogue-level result with no prediction for the onboard log, so
  it does not pre-empt P4.
- **Reading rule (added on 2 December 2026 at 07:09:49 UTC, after the early review by a separate session; changed at
  07:41:39 UTC, after the delta review, so that one scale applies to every outcome; not part of the frozen rule; no
  probability).** Let N be the P4 count and C the mean of the four offset counts
  (`chance_control_counts_at_10as_offsets`). Report N − C, whatever the P4 outcome. N − C ≥ 40: the log clearly shows
  ED138. 15 ≤ N − C < 40: partial recovery of ED138. N − C < 15: consistent with chance matches alone. A PASS with
  N − C < 40 therefore means that the frozen rule passed on a count that chance matches helped to reach.
- **Probability of PASS 0.80; FAIL 0.10; INTERMEDIATE 0.10.** The risks are systematic, not statistical: an
  ephemeris error larger than 2" in 2014–2019 (unlikely with an arc from 1937 to 2026), a bias of the onboard G in
  crowded fields that moves rows out of 19.1–20.3, or a log that is less complete at G ≈ 19.7 than the data model
  says. Two visits hold 56 of the 118 transits (30 in July 2016, 26 in November 2017). If neither visit yields any row
  at all (for example because of a data gap), PASS needs 59 of the other 62 transits, which our model gives only about
  0.1–7 % of the time; so the 118 transits are not independent trials. The split FAIL 0.10 / INTERMEDIATE 0.10 was
  stated at 06:28:55 UTC, when our chance estimate was 10–25 of 118 and we expected a complete miss to give FAIL; we do
  not change it after the revised estimate (20–30).

### 5.6 P5: 2026 ED138 as few-transit sources (frozen `rule_shortcut`)

- **Frozen rule (quoted).** "SHORTCUT PASS if >= 18/36 visits have an all_source_astrometry source with
  matched_semesters = 1 and matched_transits <= 8 within 4 arcsec of the visit-mean position. FAIL means few-transit
  sources do not capture slow movers in dense fields -> use full-log regional pulls."
- **Check.** For each of the 36 rows of `ed138_visits.csv`: a source in `all_source_astrometry` with
  `matched_semesters` = 1 and `matched_transits` ≤ 8 within 4.0" of (`ra`, `dec`). PASS if at least 18 visits have
  one; else FAIL.
- **Probability 0.50.** The data model says the table keeps all sources detected on board, including those seen once
  or twice. The visit-mean position is a poor target for long visits. In 4 visits (9, 13, 23 and 24; they include
  the visits of 30 and 26 transits in July 2016 and November 2017), no predicted transit lies within 4" of the visit
  mean, so at most 32 of 36 visits can count through ED138 itself. In 17 of the 18 visits with 2 transits (a FoV1–FoV2
  pair 1.78 h apart, 2.0–5.1" apart), each transit is 1.0–2.5" from the visit mean; in visit 24 the two transits are
  4.2 h and 10.5" apart, so each is 5.2" from the mean. In fields with
  2–5e5 stars per deg² the cross-match can also attach its detections to stars. The rule has no time or semester
  condition, so any single-semester source within 4" counts, and the density of such sources in these fields is not
  known before the release. A PASS therefore does not by itself show that ED138 became few-transit sources. We keep
  0.50 (stated 06:28:55 UTC): the limit of 32 visits lowers it, and chance sources raise it. (Corrected after the
  early review by a separate session: the earlier text gave a general motion of 5–10" that the frozen positions do not support.) The project's own release-day gate applies this rule with extra cuts (called "D6 cuts"
  and a semester-bit check in its notes); this bundle scores the rule as frozen, without them. Closest earlier Gaia
  work: the VVV precovery note of Puerto (doi:10.5281/zenodo.23740113) reports a Gaia DR1–DR3 search along the track
  of ED138, with shifted tracks as a control, that found no excess of sources; that is a catalogue-level result, not a
  prediction for DR4. How Gaia groups onboard detections into sources is described for EDR3 in arXiv:2012.06420.

### 5.7 P6: 2I/Borisov in the log (added on 2 December 2026)

- **What is old and what is new.** The 8 predicted transits (positions, FoV, model onboard G and `p_det`) were fixed
  in `twoI_signal_inputs.csv` (mtime 2026-11-26T23:59:45Z; hash recorded in a project manifest at
  2026-11-27T08:05:17Z), and the ±120 s `transit_id` windows in `queries_2i.jsonl` (mtime 2026-11-27T03:07:03Z). The
  project's pass/fail rule for 2I is a linker test (recorded for the release_v6 kit on 2026-11-27): "2I PASS = one
  accepted fast-branch link with >= 6 rows within 5" of the JPL#54 prediction, purity >= 80% and e - 3 sigma_e > 1.
  FAIL otherwise. ... If fewer than 3 of 2I's 4 visits have both FoV detections in the pull, the test is INCONCLUSIVE".
  That test needs the project's linker, which is not in this bundle. **The log-level rule below is new. We stated it
  on 2 December 2026 (probability stamp 06:28:55 UTC), before the release.**
- **Check.** For each query in `queries_2i.jsonl` (ids 2i_0 to 2i_7; same order as `twoI_signal_inputs.csv`; the
  script checks that the centres agree): `transit_id` between the query's bounds, decoded FoV equal to the `fov`
  column, `virtual_object_flag` = 0, distance ≤ 5.0" from (`ra`, `dec`). **PASS** if at least 4 of 8 transits have
  such a row. The script also reports how many of the 4 visits have rows in both FoVs (the condition for the
  project's linker test).
- **Probability 0.65.** The model gives a sum of `p_det` of 7.7, but its onboard G (19.84–20.17) includes an assumed
  coma penalty of about 3 mag relative to the total magnitude. If the penalty is 0.5 mag larger, 2I is at the onboard
  limit and the count drops; an extended coma may also be detected less reliably than a star.
- **Window check made today.** All 8 windows are 240.0 s wide, and the spacing of their centres agrees with the
  spacing of the prediction times to 0.02 s or better.

## 6. Errata and mandatory disclosures

**(a) The ED138 window erratum (stated next to the frozen hash `408386b3…9c45` and the rule file `ecb05a47…f3f3`).**
The rule text says "inside the +-120 s transit_id window". On 2026-11-27 the project's own check found that its
release-day labelling code (`day1_link.py` in the slow-mover kit release_v5; project files, not in this bundle) compared decoded row times on the TCB
scale with prediction times on the UTC scale. TCB − UTC is 85.6–90.2 s here, so the window that this code actually
applied was **(−208, +32) s** around the predicted transit, not ±120 s. The fix converts the prediction times from UTC
to TCB before matching (the "release_v6" kit). The fix record: `day1_link.py` of release_v6 has sha256
`04215b47f314520d955186449ae7a627c5d3b71aba961462a04a8593468e617e`, recorded in `frozen_release_v6.json` (not in this bundle; file mtime of
`day1_link.py` 2026-11-27T04:16:02Z); the project's progress log has the entry "2026-11-27 04:16Z smlink_check:
APPLIED"; and the project note of that check (sha256 today
`cc0ddd1c8081229457bdcbd0a852801ef74a24451b3e85298093098b90f70386`, file mtime 2026-11-27T04:47:38Z; sections 2.3 and
4) says "Applied 2026-11-27 ~04:15 UTC". The note is not in this bundle. The fix script's file time is 2026-11-27T03:48:13Z and the new manifest
`frozen_release_v6.json` (sha256 `a68784b6327345fc816816231ab85d05cbb4164b553eafd9b52bd402c0364a32`) has
`frozen_utc` 2026-11-27T04:16:03.740159Z, so the fix was applied between 03:48:13Z and 04:16:03Z on 27 November. In
the check's mock tests, ED138 rows placed 40 s late were linked but not counted under v5 (PASS false) and counted
under v6 (27 rows, PASS).

**Scope of the erratum, verified today.** The frozen `tid_lo`/`tid_hi` bounds in `ed138_preregistered.csv` were
computed in OBMT, not by that code. On 2 Dec we decoded all 118 pairs: they lie −120.0002 to −120.0000 s and
+119.9998 to +120.0000 s from the frozen `obmt_af1_ns`. So the window of the frozen `rule_log` (P4) is a true ±120 s
of OBMT, and this bundle's scorer uses these bounds directly. The (−208, +32) s window affected the project's
corridor link test (the labelling of rows as ED138 or 2I), which this bundle does not score. The same check notes
that the 2I query windows were made with the correct UTC-to-TCB conversion.

**(b) The clock model was checked on DR4-family data.** The 1,008 exact `transit_id` values in
`preregistered.csv` come from ESA's public DR4 prerelease sample. The original work used the faint windows of the DR4
prerelease data (the source of these ids) to check the OBMT-to-time model: median offset +0.05 ms (n = 260, commanded-scan-law era) and −1.6 ms (p5–p95
−3.8 to +0.9 ms, n = 368, 2017-05 to 2020-01); bright gated windows come up to 2.2 s later. These are DR4-family
data, but not at the positions or times of any target in this bundle. The ±2 s and ±120 s windows are much wider than
these offsets. The original work used the same prerelease sample in more ways. It validated the scan-law predictor on
it (983 of 984 prerelease transits predicted inside the across-scan limits). A related project of the same team built its 12-source
empirical gap model for DR4 astrometry from it, and that model, together with the DR2 and DR3 gap lists, set the
`gap_reason` and `predicted_lost_flag` values in the frozen files (for example the `gap_reason` text on both GRB
141221A rows, whose `astrom_gap_flag` is False; section 3). The original note's sensitivity
estimate also uses the prerelease per-CCD offsets (SM to AF1, 7.26 s); no rule here depends on it.

**(c) The GRB magnitude range is not in the hashed CSV, and one transit is weak evidence.** The `expected_G` column
of the GRB rows in `preregistered.csv` is empty. The value G ≈ 19.9 ± 0.35 (FoV1) and ≈ 20.5 ± 0.35 (FoV2) is in the
original note `ex10-1.md`, whose last change was at 2026-11-21T12:13:46Z (file mtime; sha256 of the note today
`e0ad6723fe705e8d8a04dbf18d819a226d46b7900b0d46414432e4c8f97cf1c0`). The range G ≈ 19.4–20.0 (extreme 20.3) of
the separate check within the project is in the check note `check_ex10-1.md`, last changed at 2026-11-21T12:28:44Z (sha256 today
`e4ac9115010d17b0fba2cb0333459a485e5da5b70e6369a816dc1195c6771daf`). Both notes contain private paths, so they are
not in this bundle; the numbers are quoted here. Both times are later than the v3 hash (10:56:53Z). **The
per-transit detection probability at G ≈ 19.9 is below 1, so a miss of P1 is weak evidence against the timing
model; it is one trial.** A detection tests the time and geometry chain and the faint-end completeness of the log;
it says nothing about the rate of false transients in a blind search.

**Other disclosures.**

- `grb141221a_dr4_queries.adql`, `gsa_null_epoch_tests.csv` and `queries_2i.jsonl` were not hashed when they were
  written. Their only time evidence is the file mtime. The Gaia18auq windows (P3) and the 2I windows (P6) depend on
  them.
- `ed138_prereg.json`, which holds the text of `rule_log` (P4) and `rule_shortcut` (P5), was not itself hashed when it
  was frozen. Its time evidence is its own `frozen_utc` field and its file mtime (both 2026-11-21T22:35:27Z). A project
  note last changed 2026-11-22T00:15:35Z (file mtime) also quotes the thresholds 59/118 and 18/36.
- The project's hash record for `preregistered.csv` contains a private path, so we quote it with that path replaced
  (`files/integrity/hash_records_quoted.json`) instead of copying it.
- The original v1 hash record and the v2 hash are quoted, but the v1 and v2 files are not wrapped (superseded).
- The separate check of the GRB claim within the project (21 Nov; own code and calibration) gave the claim "HOLDS (confidence ~0.85)" and called the word
  "decisive" overstated.
- We wrote all probabilities on 2 December. None was in the frozen files.
- The agent runs that built, checked and corrected this bundle on 2 December 2026 sent no request to any ESA or Gaia
  server or mirror. This statement covers only these runs: other runs of the project on that day contacted ESA or
  Gaia mirrors for other purposes. No data from the DR4 release are used in this bundle (for the prerelease sample, see disclosure (b)). The DR4 table and column names come from the
  local copy of the draft data model. The reviews and the prior-art check by a separate session are not covered by
  this statement; the prior-art check downloaded the public Gaia Science Alerts list (no DR4 data), and this bundle
  uses nothing from that list.

## 7. What a miss would mean, and what it would not mean

- **P1 miss** (and C1 PASS): the afterglow was fainter than the onboard limit, or the one transit was lost, or the
  timing or geometry model is wrong by more than 2 s or 2". It is one trial; look at P4 before blaming the model. P1
  miss with C1 FAIL points to the table or the id handling, not to the sky.
- **P1 hit with a time offset near 2 s or a different row**: the clock or scan-law model has a small error; check the
  offset against the ED138 hits (the script reports the median OBMT offset of the P4 hits).
- **P2 miss**: expected about 60 % of the time; it says little.
- **P3b ABSENT** does not prove a new kind of transient. It says that Gaia18auq faded by about 3 mag or more within
  4.2 h, or moved. **PRESENT** says the alert nulls were artefacts.
- **P4 FAIL** (below 30): unless N − C ≥ 15 (partial recovery, section 5.5), the log does not contain this faint
  mover where predicted. Check P1 and C1 first; if they pass, the ED138 ephemeris or the log's completeness in crowded
  fields is the likely problem. **INTERMEDIATE** (30–58) and **PASS**: read N − C as in section 5.5 (≥ 40: the log
  clearly shows ED138; 15 to below 40: partial recovery; below 15: consistent with chance matches alone).
- **P5 FAIL** does not mean that the log lacks ED138; it means the few-transit source table does not capture it in
  this simple form.
- **P6 miss**: the coma penalty is larger than assumed, or the comet is not detected on board as a point source. It
  does not test the hyperbolic linker.

## 8. How to score after the release

From `files/` (Python 3 with numpy and pandas):

```
python3 code/score_dr4_onboard_log.py queries --orig original --out my_queries.jsonl [--schema gaiadr4]
# run every query on the DR4 TAP service (174 queries; the list is also in dr4_queries.jsonl);
# put all onboard_detection_af_xp rows in LOG.csv and all all_source_astrometry rows in AS.csv
python3 code/score_dr4_onboard_log.py score --orig original --predictions predictions.json \
        --log LOG.csv --allsource AS.csv [--colmap colmap.json] --out scores.json
```

- The schema name `gaiadr4` is assumed; change it with `--schema` if needed. If a table or column is renamed, put the
  new names into the generated ADQL (the `queries` command writes the draft names) and give the renaming map to
  `score` with `--colmap`. If `g_mag` holds magnitudes, see section 5 (conventions). Check that every query ran without an
  error, because the script cannot tell a failed query from an empty result; run a failed query again (void rule,
  condition (d)). If a query fails only because the released table lacks a column that it selects, write the
  queries again with `--omit-columns` and that column (any onboard-log column except `transit_id`) and run them; that
  is not a failed query, and the predictions that use the absent column are VOID (void rule, condition (b)).
  If a column that a rule uses is missing, the script reports VOID for the predictions that use it and scores the
  others.
- Keep `transit_id` as an exact 64-bit integer (do not let a spreadsheet or float64 parser round it).
- The project plans its own run after the release with its own kit: the onboard-log controls (GRB, alert epochs and
  prerelease ids, 2" radius) on 2 December; the ED138 gates (`rule_log`, and `rule_shortcut` with extra cuts) as the
  first step of the project's day-2 run, which starts no earlier than 11:30 UTC on 3 December 2026; and the linker
  tests. Those results are not part of this bundle, and our scorer is independent of that kit.
- The script was tested only on **synthetic** data in the draft layout (`files/mock_test/`): a "pass" scenario, a
  "fail" scenario and a run with three renamed columns, which gave the same results as the run without renaming.

## 9. Data provenance

All inputs were collected before 2 December 2026 by the original work (21–27 November 2026). On 2 December the agent runs for this
bundle used only local files and the sciscape.io pages; for the citations added after the delta review, also the local
arXiv metadata, Zenodo record metadata and the prior-art check of a separate session (section 4).

- GRB 141221A: GCN circulars 17206, 17208, 17209, 17212 and 17219; Bardho et al. 2016, MNRAS 459, 508
  (arXiv:1602.09014); the Swift GRB table.
- Gaia Science Alerts: the alert list and all 11,048 light curves of 2014-07-25 to 2020-01-20 (fetched 2026-11-21).
- Gaia DR3 `sso_observation` and `gaia_source` (ESA TAP, used before the archive closed on 25 November) for the
  clock calibration, the witnesses and the field densities; ESA's commanded scan law; ESA's public DR4 prerelease
  sample; the DR4 draft data model (2026-06-26).
- JPL Horizons: ED138 (JPL#2, solution 2026-10-29) and 2I/Borisov (JPL#54) Gaia-centric ephemerides.
- ESA's list of Gaia DR4 contents (local copy saved on 2026-11-21, file time 22:37:24Z): `onboard_detection_af_xp`,
  TAP access, 154,760,472,468 rows, 1.9 TB.
- 2026 ED138 discovery: arXiv:2610.38693 (H_V = 3.19); colours cross-checked with arXiv:2611.15959 (OGLE). The
  archival search arXiv:2611.02371 gives H_V = 3.11, one end of the range "papers H_V 3.11-3.19" behind the frozen
  magnitude offset in `ed138_prereg.json`; its archival positions back to 1937 are probably part of the JPL#2 arc.
  Other precoveries, not used directly (some of their positions may be part of the JPL#2 arc): TESS (arXiv:2610.40106; the blind TESS search arXiv:2611.18452), HATPI (Hartman et
  al., Research Note of the AAS, accepted; code doi:10.5281/zenodo.24407437), VVV and Schmidt plates (Puerto,
  doi:10.5281/zenodo.23740113 and doi:10.5281/zenodo.23765290; the VVV note also reports a Gaia DR1–DR3 search,
  section 5.6).
- Gaia18auq: the TNS page of AT 2018apq (ZTF19abdqfdd detections of 2019 and 2020; section 3).
- Background: Japelj and Gomboc on GRB afterglows with Gaia (arXiv:1107.2858); de Bruijne et al. on the onboard
  detection (arXiv:1502.00454); Torra et al. on the cross-match of onboard detections for EDR3 (arXiv:2012.06420).
- Legacy Survey DR10, Pan-STARRS1 DR2 and SkyBoT for host and asteroid checks.

## 10. Files

| path | what it is |
|---|---|
| `files/original/…` | the 8 frozen files, byte-identical (section 4) |
| `files/predictions.json` | all fields: rules, probabilities, reasons, the void rule, the P4 reading rule and the two recorded-only rules |
| `files/predictions.csv` | a flat copy with the columns id, subject, table, statement, probability, probability_kind, rule, recorded and source only; the void rule and the reading rule are in `predictions.json` and section 5 |
| `files/dr4_queries.jsonl` | the 174 ADQL queries that the scorer needs (generated 2 Dec) |
| `files/code/score_dr4_onboard_log.py` | the scorer (`queries` and `score`; paths are arguments) |
| `files/code/make_mock_dr4.py` | makes synthetic DR4-layout tables for the test |
| `files/code/write_predictions.py`, `files/code/make_figures.py` | write the prediction files and the figures |
| `files/mock_test/` | the synthetic test: commands, logs, scores, input hashes, an example renaming map |
| `files/integrity/` | hashes computed today and the quoted hash records |
| `files/fig1_predicted_g.png`, `files/fig2_ed138.png` | figures (no DR4 data) |
| `files/sciscape/agents.json` | the research tools and model IDs |

## 11. Limitations

- All probabilities are subjective and were written on the release day, before the release.
- The GRB and Gaia18auq tests are single transits.
- The ED138 rule has no background subtraction. The chance level (about 19–20 of 118 from DR3 stars, up to about 30
  with unmatched log rows) is our estimate of 2 December, not a frozen number; the reading rule of section 5.5 uses
  the offset counts measured in the DR4 data.
- The detection model of the log at G ≈ 19.5–20.7 in crowded fields is not measured. The draft data model says: "The
  table gives a (very nearly) complete inventory of the confirmed onboard detections (more precisely: the detections
  that led to an SP1 telemetry packet). It thus includes detections where the SP1 were never downlinked". So the
  factor 0.85 for data loss in P1 and P4 can be pessimistic for the log.
- If the final DR4 data model differs from the draft in more than names, the void rule (section 5) applies.

## 12. Credit

The original predictions and this bundle were prepared with an AI research agent (Claude Code; model IDs in
`files/sciscape/agents.json`), under the direction of the publisher.
