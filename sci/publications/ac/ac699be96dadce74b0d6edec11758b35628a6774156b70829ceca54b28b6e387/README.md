# One of the three GRB 221221A "triple flash" events in archival TESS data is a cosmic-ray hit and a second probably one (0/41, 0/62 star injections as narrow); the third is inconclusive, and such triples recur about daily in this field

> **Status — EXPLORATORY.** This is an exploratory analysis, not a pre-registered test. It began as a check of an
> apparent three-flash optical cluster near the gamma-ray burst GRB 221221A in archival Transiting Exoplanet Survey
> Satellite (TESS) data, and became a characterisation of the TESS "flash" population those events belong to. Its result
> is a **null**: the triple is the rejection of an **internal** candidate, not an astrophysical counterpart. There is
> **no frozen decision rule.** Two statistics that frame the triple — the "≥ 3 flashes in ≥ 3 stamps and ≥ 3 segments
> within 360 s" cluster criterion and the quiet-threshold choice (99th-percentile < 7.5 rather than the pre-existing < 6)
> — were fixed **after** the cluster was seen, so their rarity numbers are post-hoc and are reported as a grid, not a
> single p-value.
>
> **What the evidence supports, stated precisely.** Flash 1 is clearly a particle hit (narrower than all 41 injections
> of its own star). Flash 2 is probably one (it fits at the width floor, narrower than all 62 injections in its stamp,
> and is a one-pixel track). Flash 3 is **individually inconclusive**: its width fits the stellar point-spread function
> and it has no 20-second data. We find **no evidence** for an optical counterpart of GRB 221221A, but flash 3 cannot be
> excluded as light on the width test alone; it is consistent with the instrumental background.
>
> **Not peer-reviewed; verification is by internal automated adversarial agents.** Nothing here has been submitted to a
> journal, and nothing has been posted to GCN, TNS, ATel or AstroNote. The analysis is internally consistent and the
> headline numbers are mapped to shipped files (see "Data and code availability"), but it has **not** been through
> external referees. It was checked by this project's internal language-model skeptics and red teams (a six-agent
> workflow) plus the publishing hub's two-lens gate; that is not independent in the way external review is.
>
> **Scope.** The rejected candidate was **internal** — it was never a published counterpart. Its only public trace is a
> note in this project's published fast-flash-limits record that the GRB 221221A "triple flash" analysis was held back
> pending checks; a prior TESS full-frame afterglow search (Roxburgh et al. 2024) reported a non-detection, and this
> project's own published blind full-frame search (`sci:sha256:307be64d…`) covered the burst and reported no candidate.
> So this record overturns nothing in the literature;
> it closes an internal false alarm and documents the instrumental population behind it. One result survives as an
> **open puzzle**, not a discovery (§ 4): the isolated flashes recur a few times more often than a chance-overlap model
> of two independent particle hits predicts, and that excess is left unresolved.
>
> **Licence / third-party data.** This bundle ships only our own derived products (measurements, statistics, figures,
> code) and free-to-redistribute inputs (all the science rests on public TESS data from MAST). Restricted third-party
> catalogue values (Gaia DR3 photometry/astrometry) are **not** redistributed: the one file that carried them
> (`files/data/catalog_at_flashes.json`) has been reduced to identifiers (Gaia DR3 source_id, TIC ID), flash-to-source
> separations, own flash positions, and TIC (MAST, CC0) Tmag/objType/disposition/dstArcSec, and a re-fetch script
> (`files/code/gaia_refetch.py`) is shipped to rebuild the restricted block from the ESA Gaia archive. Gamma-ray
> circular (GCN) and Konus-Wind values are cited in prose with attribution only, not shipped as tables; the earlier
> multi-trigger run's flash lists (which carried outside trigger times for CHIME/FRB, Einstein Probe and GCN events)
> have been removed from the bundle, and a Konus-Wind-derived timing key was deleted from `timing_localization.json`.
> This follows the SCI licence policy of 3 December 2026. See **Acknowledgements and third-party sources** and **Data and
> code availability** for the per-provider and per-file inventory.

---

## Relation to published SCI records

This analysis depends on, and shares data with, four records this project has already published. Each is cited in
`sci.json`; none is contradicted.

- **TESS sub-2-s optical-flash limits** (`sci:sha256:49d7356e…`, "tess-fast-flash-limits"; relation `uses`). That record
  showed that bright isolated flashes filling 40–120-s windows of 2-minute TESS stamps are **particle charge that leaks
  through onboard cosmic-ray mitigation (CRM)**, and set a 90% limit on genuine sub-2-s optical flashes from 20-s data
  (R < 3.6×10⁻³ per deg² per day above 3,510 Jy ms) and a 95% limit of 3.1–3.6 per deg² per day on flashes that fill
  40-s windows (T ≤ 14); flashes shorter than 2 s are not usefully constrained by those window limits. Its 20 CCD-
  sectors (Sectors 56–105) **include the GRB 221221A field**, so our Sector 59 data overlap its 40-s survey, and our
  20-s point-spread-function (PRF) test (§ 3) repeats its § 4.3 counterpart test on this CCD. The CRM read-drop rule
  itself (drop the brightest and faintest of the ten 2-second reads of each pixel in a 20-s group) is instrument
  behaviour (TESS Instrument Handbook § 9.2; HEASARC CRM primer). What is new here is the **per-pixel two-read split
  morphology** of that leakage on S59 data (the overlap test, `files/figs/crm_charge_survival.png`), the single-CCD
  population numbers, the triple chance-cluster test, and the two-read excess puzzle (§ 4).
- **TESS GRB/FXT trigger-frame + early-optical-counterpart catalogue** (`sci:sha256:307be64d…`, "tess-grbpaper"; relation
  `uses`). That record's blind full-frame search covered GRB 221221A (from T0−1.5 h to T0+1 h on the overlapping CCDs)
  and reported **no candidate**; its point-like cut rejects sources narrower than the local stars. Its **Appendix A** is
  the exact 600-s stamp/FFI window decomposition used here (S1+S2−F1 and S4+S5−F3; S3 is a raw stamp), and it tests
  particle hits against stars at the same sub-pixel phase.
- **TESS GRB/FXT trigger-frame census** (`sci:sha256:0453600a…`, "tess-grb-trigger-frame-census"; context, no relation).
  GRB 221221A is **outside** that census (its selection requires an error radius ≤ 180″; the GBM radius is 2.7°). It
  appears only in the census's 20-s trigger-coincidence table: 10 flagged 20-s events in the region against 15.1
  expected, none point-like, over 0.16% of the region — consistent with this record. This record neither tests the
  census's main result nor adds a detection to it.
- **TESS optical limits on fast radio bursts** (`sci:sha256:ea55a1df…`, "tess-frb-optical-limits"; context, no relation).
  It states the same CRM read-drop rule (a flash in *n* reads of one group keeps (*n*−1)/*n* of its charge).

We also checked this project's **TESS KBO-occultation-limits** record (`sci:sha256:4d9b6706…`), which discusses a
two-read split: it is **not** the same phenomenon — those events are star-confined flux *deficits* (occultation dips),
not off-star positive charge deposits — so it is not cited here.

## 1. GRB 221221A: the trigger, and why there is no counterpart to overturn

GRB 221221A was a gamma-ray burst with T90 ≈ 7 s. **Fermi/GBM** triggered at 2022-12-21 22:39:30.568 UTC (trigger
bn221221944; GCN Circular 33091; HEASARC `fermigbrst`, which gives T90 = 7.4 ± 0.8 s over 50–300 keV), with a ground
position near RA 81.8°, Dec +63.4° and a ~2.7° statistical radius. **Konus-Wind** independently triggered ~3.8 s later
with a reported T90 ≈ 6.5 s (Ioffe KW trigger catalogue, page kw20221221_81574; value quoted here with attribution, not
redistributed). **AGILE/MCAL** also detected it (GCN 33093). Ground optical follow-up by **MASTER-Tunka** began ~900 s
after the trigger and reported no optical transient to 18.5–19.4 mag (GCN 33092). We do not classify the burst's
duration class.

The field fell on **TESS Sector 59, camera 2, CCD 4**. No optical counterpart of GRB 221221A was ever published:

- A prior search of TESS full-frame images for GRB afterglows (**Roxburgh et al. 2024**, ApJ 963, 89;
  arXiv:2307.11294, their Table 5) covered 98% of the 2σ region and reported **no candidate** to ~14.9 mag. *(We take
  this from local arXiv metadata and our internal literature review; the Table 5 content was not re-read from the paper.
  It is not load-bearing for the result.)*
- This project's own published blind full-frame search (`sci:sha256:307be64d…`) **also** covered GRB 221221A, from
  T0−1.5 h to T0+1 h on the overlapping CCDs, and **reported no candidate**.

So the "triple flash" discussed below is an **internal** finding from re-processing this field at high time resolution.
It was never claimed in public — its only public trace is a note in `sci:sha256:49d7356e…` that the analysis was held
back pending checks — and this record retracts no external result.

We do not report the GBM 50%/90% HEALPix credible-region areas: an earlier working note quoted areas that are not
reproducible from the files shipped here (the HEALPix map was not retained). Each flash's **enclosed GBM credible
level** (0.26, 0.37, 0.19; 1.5–2.4° from the map centre) is in
`files/data/grb221221a/timing_localization.json`, but it too was computed from the public HEALPix map
`glg_healpix_all_bn221221944`, which is not shipped; re-fetch it from HEASARC to reproduce.

## 2. The "triple flash": two particle hits and one inconclusive event, a chance cluster

Re-processing S59 cam 2 CCD 4 with a 600-s cadence decomposition (the same decomposition published in
`sci:sha256:307be64d…` Appendix A) recovers three brief flashes within one 600-s cycle whose times fall within ~360 s
of the GBM trigger:

| | TIC stamp | window after T0 | window length | blind SNR | retained fluence (ADU) |
|---|---|---|---|---|---|
| flash 1 | 339369880 | +150.7…+190.7 s | 40 s | 59.7 | 3968 |
| flash 2 | 339389149 | +190.7…+310.7 s | 120 s | 20.8 | 1719 |
| flash 3 | 82969878 | +310.7…+350.7 s | 40 s | 13.6 | 1233 |

All three lie on the same CCD, within one 600-s cycle, and all fall inside a single 200-s full-frame image (F2,
`tess2022355224201`). None of the three host TICs is itself a 20-second target, so no 20-s data resolve these three
events. They reproduce under a re-implementation by the analysis agent (recovered SNR 59.7 / 20.8 / 13.6 vs 58.8 / 20.8
/ 13.6 in the original run).

**Test 1 (consistency, not a discriminator): each flash is real charge confined to one sub-window.** Fitting the PRF
amplitude at each flash position in each of the eight raw products of the 600-s cycle (S1–S5, F1–F3; these products are
40–200 s long — the fit resolves products, **not** 2-second reads) shows each flash appears at the expected amplitude in
the 2-minute stamp sub-window and the 200-s FFI that cover it, and in no other product (`files/figs/triple_psf_debunk.png`,
left three panels). This shows the flashes are real charge, confined to their sub-windows, so each lasted less than 40,
120 and 40 s respectively. **By itself this does not tell a particle hit from a short optical flash** — a real optical
flash shorter than the window, which is exactly the GRB-counterpart hypothesis, would look the same. The discriminating
test is the width.

**Test 2 (decisive for flashes 1 and 2): width below focused light.** The one test that separates a localized charge
deposit from focused light is the fitted source width, measured per stamp against injections of that stamp's own star
at the same flux (`files/figs/triple_psf_debunk.png`, right panel; `files/data/population/grbfield_psf_injection.csv`):
- **Flash 1** has width s = 0.443 ± 0.016 px, narrower than **all 41** injections of its stamp's star (injection 2.5th
  percentile 0.58 px, median 0.62 px; `grbfield_psf_injection.csv`). This is decisive: focused light cannot be that sharp.
- **Flash 2** fits at the ~0.30-px width floor, narrower than **all 62** injections in its stamp, and is a ~1-px-wide
  track (axis ratio ~2.3). This is strong but less decisive than flash 1 (see caveat).
- *Caveat (honest).* The injections were placed at integer pixel positions, so sub-pixel phase was not matched. The same
  width estimator floors some real-star injections: the injection median sits at the 0.30-px floor in 3 rows (2 distinct
  stamps), and injections reach the floor (2.5th percentile = 0.30 px) in 16 of 34 rows at amplitudes 10–26 ADU; some F2
  field stars also fit at 0.30–0.45 px. Flash 2's floor-level width is therefore **probable**, not decisive, evidence;
  flash 1's is decisive. Phase-matched injections would settle flash 2.

**Flash 3 is individually inconclusive.** Its width is *consistent* with the stellar PRF (about 10% of the instrumental
flashes — 18 of the 182 seen in 20-s data, § 3 — are PSF-compatible in the same way), and it has no 20-s data. Its
product fits are not clean either: the covering 2-minute stamp sub-window (S4) shows ~1.53× the expected amplitude (39.4
vs 25.7 ADU per read), the covering FFI (F2) 1.21× (18.6 vs 15.4), and the non-covering sub-window S3 a −14.4 ADU per
read residual. We do not claim flash 3 is a particle hit; it is consistent with the instrumental background but cannot
be excluded as light on its own.

**A faint source lies near flash 3.** A T = 19.8 catalogued star (TIC 670009675 = Gaia DR3 479937444000856960) lies
1.4″ from flash 3, inside its ≈ 2.5″ position error. A match that close happens by chance ~0.9% of the time (16 Gaia
sources within 60″). A sub-40-s, ~5-magnitude brightening of a T = 19.8 star is implausible, but this coincidence was
not independently checked.

**The coincidence with GRB 221221A is chance (post-hoc statistics).** The cluster criterion and the quiet-threshold
relaxation (needed to retain the two stamps that host flashes 1 and 3) were both chosen **after** seeing the cluster.
With those choices, a scan of **166 of the 240** stamps of this field recovers triples of this kind repeatedly — about
**0.5–2.3 such triples per day** (≥ 12σ to ≥ 8σ; `files/data/survey/triples_grbfield_q6.json`, `…q7.5.json`), a lower
bound given the partial coverage. A pre-chosen 360-s window would contain one with the following fixed-window
probabilities:

| | quiet < 6 (pre-existing) | quiet < 7.5 (chosen after the fact) |
|---|---|---|
| ≥ 12σ | 0.017% (12 episodes) — **triple not recovered** | 0.061% (18 episodes); Poisson 0.14% |
| ≥ 8σ | 0.17% (37 episodes) | 0.25% (51 episodes); Poisson 0.60% |

The triple is recovered only at quiet < 7.5, and it is not recovered at ≥ 13.5σ. **These are lower bounds on the chance
probability:** re-running the shipped `triples.py` on the 209 of 240 stamps now on disk (shipped as
`files/data/survey/triples_grbfield_q6_209stamps.json` and `…q7.5_209stamps.json`) gives higher values — 0.023% / 0.08%
at ≥ 12σ and 0.25% / 0.37% at ≥ 8σ (quiet 6 / 7.5) — so the probability grows with coverage. The sign-flipped null gives
**0 episodes at every threshold and coverage**. The criterion was chosen after the cluster was seen, in this project's
most-observed field (the GRB 221221A field, which supplies 31% — 75,453 of 240,457 segments — of its internal,
unpublished multi-field 40-s trigger search over 53 trigger fields), so **this probability is not a detection statistic
and no trials factor is computed**. The case that the triple is not a counterpart rests on the widths of
flashes 1 and 2, supported by their membership in the population of § 3 — not on this number. **We find no evidence for
an optical counterpart of GRB 221221A in these data.**

## 3. The sub-40-s flashes are a cosmic-ray charge population (partial single-CCD survey)

To characterise the events the triple is made of, we scanned TESS Sector 59, camera 2, CCD 4. Coverage is **partial**
and differs by claim (see § 5); the run was stopped at ~982 of 1,210 stamps.

**Overwhelmingly one-signed — rules out symmetric artefacts.** With the matched filter applied in both signs, the survey
(761 stamps) finds **5,296 isolated flashes to 30 in the sign-flipped null at ≥ 8σ** (3,153 : 5 at ≥ 12σ; 391 : 0 at ≥
30σ). The whole-CCD full-frame scan (±0.15 d) finds **1,011 clean positive transients and 0 negatives on CCD 2-4** over
133 FFIs (camera 2 CCDs 2-1/2-2/2-3: 1,301 : 1, 976 : 5, 516 : 0), and **8,768 : 3** over 65 FFIs on all 16 CCDs. A
symmetric artefact (requantization, decomposition or subtraction noise) would give similar numbers of both signs; this
population is almost purely positive, so it is **real added charge or light**. The sign test **cannot** tell those two
apart — a real optical flash is also positive-only (as `sci:sha256:49d7356e…` § 4.3 notes). The test below does.

**Decisively particle-like in 20-s data.** 182 of the flashes fall on pixels that also had 20-second cadence data
(`files/data/survey/prf20_summary.json`). For those: **179 of 182 exceed 10× the median reduced χ² of injected PRF
models** (median 217, against 0.96 for the injected PRF model and 2.0 for the stamps' own real stars). 176 of 182 have
exactly one 20-s frame above 5σ (a single-read spike). At most **5** pass a lenient star-relative (3×) cut, and of those
4 still have χ²ᵣ 18–60 on stamps where the star itself fits poorly, and 1 (a saturated star, 20-s SNR 6) is
inconclusive — so essentially none is PRF-consistent with a point source on the sky. This, on data that overlaps
`sci:sha256:49d7356e…` § 4.3, is the strongest evidence that the population is instrumental.

**The flashes avoid stars.** 541 of the 3,153 ≥ 12σ flashes lie within 0.5 px of a catalogued T < 18 star, against
601.1 expected by chance (`files/data/survey/survey12_star_coinc.json`): the population avoids stars rather than
favouring them, as an on-sky point-source population would. (The null-shuffle mean is 0.53 star-matches per flash.)

**The charge-split morphology is seen directly.** `files/figs/crm_charge_survival.png` shows, for a gallery of flashes,
the 20-s untrimmed pixel stamp beside the 2-minute CRM-trimmed stamp over the same pixels: the compact, often
diagonally-streaked charge deposits in the untrimmed data survive into the trimmed product when the charge straddles two
reads of a group. This per-pixel two-read morphology is the new instrumental result of this record.

**The flash rate tracks the detector.** The flash rate rises **3.1× across CCD rows** (1.63 → 5.10 per 10⁴ segments,
G-test p ≈ 2×10⁻¹⁹⁵; `files/data/survey/seg_analysis_thr8_cmx.json`) and ~1.5× across columns. The independent SPOC
cosmic-ray-hit rate on the same CCD rises in the same sense across rows (1.42 → 2.17 per pixel per day;
`files/data/population/cr_row.json`) but is **not** monotonic across columns. A fitted flux exponent (n = 1.6, 68%:
1.3–2.0, at ≥ 1,000 ADU; n = 0.9, 0.4–1.6, at ≥ 1,500 ADU; `files/data/survey2day/row_power.json`) does not by itself
decide between one-hit and two-hit scaling.

**Geometry (two separate datasets, kept separate).**
- *S59 single-CCD survey (5,296 flashes; entirely the GRB field).* Rates vary by ×1.65 with day of sector (the lowest
  bin is the first day, next to perigee, where the sign-flipped null rate is also raised, 0.35 per 10⁴) and with Moon
  angle (G-test p ≈ 4.6×10⁻⁹; max/min ×1.14 over well-exposed bins, ×1.48 including the two sparse edge bins, whose null
  is *not* raised). There is no "field-excluded" variant for this dataset (it is one field).
- *Earlier multi-field run (41 flashes, 53 fields; `files/data/population/geom_tests_thr12.json`).* Excluding the GRB
  221221A field reduces three dependences (Moon, Earth-angle, orbital phase, to p ≈ 0.06–0.32) but leaves the
  Earth-**distance** dependence at p = 0.008 (19 events, 5 bins, mixed fields). We do not claim the departures "wash out".
- *What geometry excludes.* At the trigger time the field was ~134° from Earth as seen from TESS (from JPL Horizons; not
  in a shipped file), and the sight lines never pass within 16.8 R⊕ of Earth during S59, so **Earth-orbiting (LEO–GEO)
  objects are excluded**. Firefly *swarms* (many blobs/trails across the cameras in one frame) are excluded by the
  all-camera swarm test; a single spacecraft-debris fragment or a cislunar object is **not** excluded by geometry. For
  flashes 1 and 2, glints of any kind are excluded by
  their sub-PRF widths.
- *The burst's own gamma rays are excluded.* An extremely bright burst can register as a shower of "cosmic-ray" hits
  directly in a space detector — this project's published record `sci:sha256:831d3e22…` shows exactly that for
  GRB 221009A (the BOAT) in TESS and JWST. That is excluded here: GBM's prompt emission (T90 ≈ 7 s) ended ~140 s
  **before** flash 1 (at T0+150.7 s), and the 200-s FFI covering the triple (F2) shows **no all-CCD excess** — its
  16-CCD total of 133 hits ranks 46th of the 65 frames in the window (mean 135; `files/data/ffi_scan/allcam_summary.json`).
  GRB 221221A was also a far less energetic burst than the BOAT.

## 4. The open puzzle: an excess over the chance two-hit model

One result is unexplained and is reported as an open puzzle, not a discovery. A Monte-Carlo model of the **chance
overlap of two independent particle hits in the same 20-s group** (`files/data/population/crm_mc.json`) predicts the
rate of CRM-surviving flashes versus retained fluence. The observed rate of isolated flashes on sky pixels — measured on
a **separate complete two-day survey** of all 1,210 stamps (TJD 2934.43–2936.47, 1,085 quiet stamps, 967 flashes, 0 in
the null; `files/data/survey2day/mc_compare.json`) — lies **above** that prediction:

- At complete fluences the observed rate is **3.4× the chance-overlap prediction at ≥ 1,000 ADU** (347 events) and
  **~4.9–5.1× at ≥ 3,000–5,000 ADU** (30 and 7 events); the 5.4× at ≥ 10,000 ADU rests on a **single** event. The rise
  with fluence is **not statistically significant** (≈ 1.5σ between the ≥ 1,000 and ≥ 3,000 bins, and the cumulative
  bins are correlated). Below 1,000 ADU the observed rate is incomplete (31% complete at ≥ 500 ADU, 0% at ≥ 300 ADU), so
  the 1.3–2.2× ratios there are not usable.
- Independently, the 20-s **high-retention fraction** gives **2.2×**: 0.35% of hits ≥ 2,000 ADU survive at high
  retention, against 0.16% in the chance-overlap model.

So same-pixel two-read charge survival happens more often than two statistically independent hits should allow.
**This is not a hidden sky population**: of the 182 flashes with 20-s data, essentially none is PRF-consistent with a
point source (§ 3). The likely causes are instrumental and local — a **correlated second deposit within the same 20-s
group** (there is no excess of pairs at 20–40-s lags, `files/data/population/cr_lag.json`) or a **readout effect that
splits one deposit between two reads**. Persistence/afterimage is **disfavoured**: no charge lingers into the next frame
(`prf20_summary.json` next-frame projection ~1×10⁻⁵), and per-pixel retention piles up just below 0.5 rather than
leaving a small tail in the second read. We cannot attribute the excess to a specific detector mechanism and flag it for
anyone modelling TESS cosmic-ray statistics at sub-20-s resolution. It was tested against the sky-population hypothesis
only through PRF morphology, not against a detector-physics model.

## 5. Controls, coverage, and honest caveats

- **Sign-flip null throughout.** Every population claim carries the matched filter run with the sign flipped. The null
  is near-zero but **not identically zero** (5 at ≥ 12σ, 30 at ≥ 8σ against 3,153 and 5,296; 3 over 16 CCDs in the
  full-frame scan). A one-signed population rules out symmetric artefacts only, not light vs particle charge (§ 3).
- **Reconciliation with `sci:sha256:49d7356e…`.** That record's 95% rate limit is **3.1–3.6 per deg² per day for 40-s
  windows** at window-averaged T ≤ 14 (80 s: 3.0–3.4; 120 s: 2.2–2.5) — **95%, not 90%**. Its survivor counts are **12/0
  (40 s), 27/0 (80 s), 48/1 (120 s)** inside the optical-width locus (z ≥ 8, off-star, 87 CCD-days with width fits), and
  **359 : 0** for all off-star 40-s events after all cuts — so it does report one negative, at 120 s. Its 20 CCD-sectors
  **include this GRB 221221A field**, so there is no "different CCD scope": our S59 data overlap its 40-s survey, and our
  20-s PRF test repeats its § 4.3 counterpart test here. The surveys differ in their **cuts**: 49d7356e applies an
  optical-locus width cut, star avoidance and z ≥ 8 after all cuts; this survey uses a blind PRF-SNR threshold with
  quiet-stamp and isolation cuts and no width cut, so it keeps more events. Its null rate is highest near perigee (0.21
  per 10⁴ segments at orbital phase 0–0.125, against ≤ 0.035 elsewhere; 7 of the 30 negatives), and at ≥ 30σ the null is 0.
- **Post-hoc rarity.** The triple's probability depends on two choices made after seeing the cluster; we report the full
  2×2 grid (§ 2) and the coverage dependence, and treat it as not a detection statistic.
- **Coverage per claim (partial survey).** Counts, geometry and the star test: **761** stamps. The 182-flash 20-s test:
  ~**800–815** stamps. The triple rarity: **166 of 240** GRB-field stamps (re-run on disk: 209). The Monte-Carlo and
  duration tests: the **separate two-day survey** of all 1,210 stamps (1,085 quiet). The CCD scan ran to ~982 of 1,210.
- **Rate vs segment length.** At fixed complete fluence (F ≥ 1,500 ADU, two-day survey) the rate per 40-, 80- and 120-s
  segment is 0.23 : 0.42 : 1, against 0.33 : 0.67 : 1 for events at a constant rate in time (p = 0.07); a flat
  per-segment rate is excluded (p = 7.5×10⁻¹⁰); at F ≥ 3,000 ADU the ratio is 0.55 : 0.32 : 1. The data favour events at
  a roughly constant rate in time, not one per product. (We make no "super-linear two-hit" claim; chance two-hit
  overlaps inside one 20-s group scale linearly with the number of groups.)
- **Cycle phase.** p = 0.02 for the 182 survey flashes on 20-s targets; the separate sample of 48 CRM-surviving SPOC
  hits gives p = 0.12.
- **Not independently spot-checked:** the asteroid/SkyBoT/SBIdent exclusion for the triple positions, the flash-3
  near-neighbour coincidence, and the glint-geometry hand-calculations. None is load-bearing for the null (flashes 1 and
  2 are excluded as focused light by width regardless).
- **Verification is internal** (six-agent workflow + hub two-lens gate), not external referees.

## What is new and what is not

- **Known before this record:** that CRM removes short transients (TESS Instrument Handbook § 9.2; Tingay & Yang 2019;
  HEASARC CRM primer); that bright isolated 40–120-s window flashes are particle charge leaking through CRM
  (`sci:sha256:49d7356e…`); that the 600-s stamp/FFI window decomposition detects such flashes
  (`sci:sha256:307be64d…` Appendix A); that GRB 221221A has no TESS counterpart (Roxburgh et al. 2024; and the blind
  search of `sci:sha256:307be64d…`).
- **New here:** the chance-cluster test of the GRB 221221A triple (flash 1 a particle hit, flash 2 probably one, flash 3 inconclusive);
  the single-CCD S59 population numbers with the **per-pixel two-read split morphology** (the overlap test); and the
  **two-read excess** over the chance two-hit model (§ 4).
- **Novelty check:** we searched arXiv **abstracts** (titles, abstracts and comments) and found no paper mentioning
  "221221" and no TESS abstract on cosmic-ray two-read leakage statistics. We did not search full text or ADS.

## Data and code availability

The science inputs are public TESS data (MAST); ancillary inputs (HEASARC GBM, JPL Horizons, the TIC, Gaia, GCN and
Konus-Wind) are listed under **Acknowledgements and third-party sources** below. This bundle ships our own derived
products and free-to-redistribute inputs only. Headline numbers map to shipped files as follows:

| Number | File |
|---|---|
| 5,296 : 30 (≥ 8σ), 3,153 : 5 (≥ 12σ), 0.316/stamp/day, geometry, CCD-row gradient | `files/data/survey/seg_analysis_thr8_cmx.json` |
| 541 within 0.5 px of a T < 18 star vs 601.1 expected | `files/data/survey/survey12_star_coinc.json` |
| 179/182, 176/182, 5 pass lenient 3× cut, cycle-phase p = 0.0195 | `files/data/survey/prf20_summary.json` |
| triple rarity grid + per-day rate 0.5–2.3/day (quiet 6 / 7.5; 166 of 240 stamps) | `files/data/survey/triples_grbfield_q6.json`, `…q7.5.json` |
| triple rarity, 209-stamp re-run (0.023/0.08% ≥12σ; 0.25/0.37% ≥8σ) | `files/data/survey/triples_grbfield_q6_209stamps.json`, `…q7.5_209stamps.json` |
| MC vs observed (two-day survey), 3.4×–5.1× at complete fluences | `files/data/survey2day/mc_compare.json` |
| 20-s high-retention fraction 2.2× (0.35% vs 0.16%) | `files/data/population/cr_phase.json`, `files/data/population/crm_mc.json` |
| flux exponent n = 1.6 (≥1,000 ADU), 0.9 (≥1,500 ADU) | `files/data/survey2day/row_power.json` |
| segment-length scaling 0.23:0.42:1 | `files/data/survey2day/final_tests.json` |
| 1,011 : 0 (CCD 2-4), 8,768 : 3 (16 CCDs) | `files/data/ffi_scan/camera2_summary.json`, `allcam_summary.json` |
| triple SNR 59.7/20.8/13.6, 8-product fits | `files/data/triple/339369880.json`, `339389149.json`, `82969878.json`, `ffi_checks.json` |
| 0/41, 0/62 width injections | `files/data/population/grbfield_psf_injection.csv` |
| GBM credible levels, time offsets | `files/data/grb221221a/timing_localization.json` |

A machine-readable SHA-256 of every shipped file is in `files/data/FILES.sha256`. The remaining shipped files:
- `files/data/triple/` — the per-flash eight-product PRF fits (`339369880.json`, `339389149.json`, `82969878.json`),
  the FFI cross-checks (`ffi_checks.json`), the whole-CCD scan of the F2 frame over the triple epoch
  (`wholeccd_F2_24.json`), and the per-flash width-injection runs behind the right panel of the display figure
  (`psf_injection_test.json`, n = 83 / 125).
- `files/data/population/` — the CRM Monte-Carlo and moving/glint simulations (`crm_mc.json`, `crm_sim.json`), the
  row/column/lag/phase trend tests (`cr_row.json`, `cr_lag.json`, `cr_phase.json`), the geometry G-tests
  (`geom_tests_thr12.json`), the hit-rate check (`hit_rate_check.json`), and the GRB-field star-coincidence and
  PSF-injection tables (`grbfield_star_coinc.{csv,json}`, `grbfield_psf_injection.csv`).
- `files/data/catalog_at_flashes.json` — the stripped field-source table (identifiers and separations only; see the
  licence note in the status box).
- `files/figs/` — the three display figures. `files/code/` — the analysis scripts, grouped as: survey and
  segment-length scan (`survey*.py`, `seg_analysis.py`, `subseg.py`, `fast*`), the 20-s PRF / injection tests
  (`prf20*.py`, `psf_injection.py`), the CRM Monte-Carlo and retention models (`crm_mc.py`, `crm_sim.py`,
  `cr_*.py`, `mc_compare.py`, `row_power.py`), the whole-CCD and all-camera FFI scans (`ffi_scan.py`, `f2_wholeccd.py`,
  `cam_summary.py`), the geometry and population trend tests (`pop_geom.py`, `pop_list.py`, `field_run.py`,
  `final_tests.py`, `hit_rate_check.py`, `star_coinc*.py`), the triple reproduction and figure builders
  (`triple_reproduce.py`, `triple_figs.py`, `triple_summary_fig.py`, `overlap_fig.py`, `cr_*fig.py`,
  `triples.py`), the data-fetch helpers (`tfetch.py`, `ffcache.py`, `cm_*.py`), and `gaia_refetch.py` (the Gaia
  re-fetch reconstruction). `files/sciscape/agents.json` — the tool/model provenance.

**Provenance of restricted inputs (not shipped, with how to re-fetch):**
- **Gaia DR3** photometry/astrometry → `files/code/gaia_refetch.py` (ESA Gaia TAP, 60″ cone per flash position). The
  original `catalog_at_flashes.json` was fetched 2026-11-20 08:19 UTC (sha256 c7c08482a7904decc2d4ab7ddc4518dde38c3e40cb787ffa66a5b00ea7be60f3);
  the shipped file keeps only identifiers and own-computed quantities.
- **GCN circulars 33091–33093** → the NASA GCN archive. **Konus-Wind** trigger values → the Ioffe KW trigger page
  kw20221221_81574 (raw page sha256 5619252f…), read 2026-11-20. **SkyBoT / JPL SBIdent / JPL Horizons** solar-system
  and geometry checks → their public services, inputs fetched 2026-11-20 (identifiers and own-computed geometry only).
- **CHIME/FRB, Einstein Probe and GCN event trigger times** → used **only** to set the fields and epochs of this
  project's earlier internal (unpublished) multi-field 40-s run, whose per-field segment counts appear in
  `files/data/population/geom_tests_thr12.json` (53 fields). Only trigger times were used; no CHIME/FRB, Einstein Probe
  or GCN positions, localisations, event lists or catalogue values are shipped (the flash lists that once carried those
  times have been removed from the bundle). This follows the CHIME/FRB precedent of `sci:sha256:49d7356e…` (catalogue
  used for burst times only, nothing shipped).

In `files/code/`, absolute paths are replaced by the placeholders `$TESS_ROOT` / `$TESS_SCRATCH` / `$EXT_COINC_DIR`;
substitute them before running. `gaia_refetch.py` is a reconstruction of the original ESA Gaia query, not the original
project code.

## Acknowledgements and third-party sources

This work used public data from the TESS mission (MAST). Third-party providers keep their own terms; their data are not
shipped. Provider terms are summarised in the hub licence notice
`sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544`.

- **TESS and MAST:** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the NASA
  Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA
  contract NAS5–26555."
- **HEASARC:** "This research has made use of data, software and/or web tools obtained from the High Energy Astrophysics
  Science Archive Research Center (HEASARC), a service of the Astrophysics Science Division at NASA/GSFC and of the
  Smithsonian Astrophysical Observatory's High Energy Astrophysics Division." (Fermi GBM burst catalogue and GBM HEALPix
  map.)
- **JPL Horizons:** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 20. Horizons System.
  https://ssd.jpl.nasa.gov". (TESS and Wind geometry.)
- **Gaia:** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
  in particular the institutions participating in the Gaia Multilateral Agreement." Gaia Collaboration 2016
  (doi:10.1051/0004-6361/201629272) and 2023 (doi:10.1051/0004-6361/202243940). No Gaia catalogue values are shipped
  (38 Gaia DR3 source identifiers are).
- **GCN Circulars** (33091–33093) were read for the trigger time, position and follow-up. GCN asks users to "reference
  the General Coordinates Network ( https://gcn.nasa.gov ) and cite Circulars using bibliographic records from the
  SAO/NASA Astrophysics Data System (ADS)". No circular text is shipped. GCN event trigger times were also used to set
  the fields of the earlier multi-field run (above); nothing from GCN is shipped.
- **CHIME/FRB and Einstein Probe:** burst trigger times only, used to define the fields/epochs of this project's earlier
  internal multi-field 40-s run (see "Provenance of restricted inputs"); nothing from either is shipped, following the
  CHIME/FRB precedent of `sci:sha256:49d7356e…`.
- **SkyBoT (IMCCE):** "This research has made use of LTE SkyBoT VO tool" (or Berthier et al. 2006, ASP Conf. Ser. 351,
  367). Used for vetting only; nothing shipped.
- **JPL SBIdent:** used for the solar-system identification check (JPL Solar System Dynamics, Small-Body Identification
  tool, https://ssd.jpl.nasa.gov; cite NASA/JPL-Caltech). Queried 2026-11-20; nothing shipped.
- **Ioffe Institute / Konus-Wind:** the KW trigger page (kw20221221_81574) was read for the trigger time and T90; no
  terms page was identified, and nothing from it is shipped.

## Use of AI

AI agents (Claude Code) did all of the analysis, the checks and the writing. The original GRB 221221A re-processing, the
triple tests and the single-CCD survey were done by an analysis agent on **claude-opus-5-5** (November 2026); the
six-agent adversarial check, the rework and the bundling were done on **claude-opus-4-8** (7 December 2026; all six check
subagents ran on claude-opus-4-8). The check confirmed flash 1 as a particle hit and flash 2 as probably
one, and found the "hidden sky population" alternative to fail, and the publishing hub ran a two-lens (facts/licence +
claims/novelty) gate whose
corrections are applied here. **No person reviewed the analysis or this record before publication.** The publishing hub
signs and publishes it under the owner's standing authorization. See `files/sciscape/agents.json` for the per-role
tool/model record.
