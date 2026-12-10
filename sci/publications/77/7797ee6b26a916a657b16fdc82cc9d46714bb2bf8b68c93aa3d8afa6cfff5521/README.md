# TESS optical limits at five other FRB sources (plus two withheld under licence) and 24 CHIME/FRB Catalog-2 fields, with an SGR J1555.2-5402 radio/optical null (addendum to tess-frb-optical-limits)

> **Status — addendum; exploratory; non-detection.** This extends our published record *"No significant
> optical excess in TESS images during 812 bursts of FRB 20220912A"* (`sci:sha256:ea55a1df…`,
> "tess-frb-optical-limits", relation `uses`). That record reported the FRB 20220912A optical limit and a
> Parkes × TESS coverage census, and in its §6 ("Not in this record") it listed — as computed by the
> project but **not** part of its adversarial check — exactly the material gathered here: TESS limits at
> other FRB sources, the CHIME/FRB Catalog-2 fields, and a joint radio/TESS test on SGR J1555.2-5402. This
> addendum reports those results, with an arithmetic recheck of the numbers by the bundling agent.
>
> **Time-scale / cosmic-ray caveat (read first).** TESS onboard cosmic-ray mitigation (CRM) **removes any
> flash confined to one 2-s read**, so **millisecond optical flashes are not constrained at all** by these
> data. The limits apply only to emission lasting about **4 s or longer** (at least 2 of the ten 2-s reads
> in one 20-s CRM group; guaranteed for ≥ 6 s), averaged over the 200-s frame. A 4-s flash that straddles
> two CRM groups (about 1 in 10) is also removed. These are therefore weak, long-time-scale optical limits,
> not burst-coincident millisecond limits (see §6).
>
> **Every result here is a NON-DETECTION / upper limit.** No optical counterpart is claimed at any source.
> In forced photometry at the seven localised sources, no per-source stacked significance exceeds 3σ: the
> highest is **+2.5σ** at the withheld DSA-110 source FRB 20220914A (one frame; forced p 0.009, but blind
> p 0.19 after the look-elsewhere over its 21 off-frame positions — not significant), and **+1.4σ** among the
> five sources with reported limits. Per-source **inverse-variance
> stacks over each source's 1–5 good burst frames** reach
> 3σ limits of **T > 17.57–18.76** (deepest FRB 20240209A; shallowest FRB 20230708A, 1 frame); the
> FAST-session stack reaches **T > 18.89**; individual **per-burst single-frame** limits are
> **T > 16.6–18.2**. The CHIME region searches contain sharp detector
> (cosmic-ray-like) peaks that the PSF-width vetting rejects (§3), not optical transients.
>
> **Pre-registration: none.** Nothing here was pre-registered; all analyses are exploratory and post hoc
> (original analysis 2026-11-20; SGR radio/TESS analysis 2026-11-21). The figures are marked EXPLORATORY.
>
> **Not peer-reviewed; verification is internal; fixes after review are unreviewed.** AI agents (Claude
> Code) did the original analysis, the SGR analysis, this addendum, and the publishing hub's two-lens gate
> review (2026-12-08) and re-gate (2026-12-10). The bundling agent re-checked the shipped arithmetic (see §5).
> No person reviewed the analysis or this record, and it has not been through external referees.
>
> **Licence / third-party data.** TESS full-frame-image photometry is NASA/MAST (public). This bundle ships
> **only our own computed statistics** — per-burst and per-source TESS fluxes, 3σ upper limits, magnitude,
> fluence, luminosity and energy limits, and search-region nulls — together with **public source and burst
> identifiers**, a published **host redshift** for each of the five reported sources (single quoted value),
> and TESS frame assignments **for the permissively-licensed catalogues only**. It applies the parent
> record's per-catalogue licence rule (§7): catalogues with non-commercial / share-alike / non-exclusive /
> unstated terms (DSA-110/Law 2024; CHIME/FRB Catalog 2) are **identifiers + status only** — their burst
> times, frame assignments, positions, fluences, **host redshifts** and per-burst limits are **not** shipped.
> **No radio fluence, optical/radio ratio η, or CHIME/DSA burst time or sky position is shipped.** For the
> **CC BY** catalogues the derived 200-s frame mapping is shipped with attribution, so those burst times are
> in principle recoverable from it (as the licence allows); host distances are our own Planck18 conversion of
> the quoted redshifts, not a shipped catalogue quantity (see §7). No Gaia value or identifier is shipped.
> See **§7 Data sources and provenance** and **§9 Acknowledgements**.

---

## Relation to published records

- **tess-frb-optical-limits** (`sci:sha256:ea55a1df…`; relation `uses`). The parent reports (i) the FRB
  20220912A optical limit over 812 bursts in 250 Sector-57 FFIs, measured with its **primary estimator**
  (a 9×9 weighted PSF fit with gradient terms, injection-calibrated aperture correction 1.039, stacked
  limits scaled by an empirical factor 1.366 from a random-position null), and (ii) a Parkes × TESS
  coverage census, and it adversarially checked only those. The parent also ran a single-frame
  forced-photometry census during Sector-56-and-later Parkes windows at six targets (881 good frames
  *outside* stray light; 2 frames ≥ 3σ against 1.68 expected; no candidate), recorded 17.195 h of public
  Parkes coverage at FRB 20240114A in Sector 82 where stray light was present (and **excluded** it), and
  set a limit at FRB 20180301A burst B05 inside a Sector-33 FFI. Its §6 states that the project *also*
  computed limits at FRB 20180916B, FRB 20121102A, FRB 20240114A, FRB 20240209A, the DSA-110 FRBs
  20220914A and 20220920A, the ASKAP FRB 20230708A, the CHIME/FRB Catalog-2 fields, and a joint radio/TESS
  test on SGR J1555.2-5402, and that "these were not part of the adversarial check and are not reported
  here." **This addendum is that carved-out material**, now reported and rechecked. It changes nothing in
  the parent record. Note two method differences (§1): these limits use the parent's **cross-check (p)
  estimator**, not its primary estimator; and **this addendum includes stray-light-flagged frames** (bit
  2048) in its stacks, whereas the parent's census excluded them.

## 1. Other FRB sources: per-burst and per-source TESS limits (five reported; two DSA-110 withheld)

**Method (the parent's cross-check estimator, not its primary one).** For each catalogued burst whose
geocentric arrival time falls in a good 200-s TESS FFI covering the source position, the per-frame excess
is measured by **PSF-weighted forced photometry on difference images** (`tesslib.ffilc.forced_lc`) with a
**TIC-based aperture correction** (0.84–0.98; a **fallback of 0.93** is used for FRB 20180916B and the
CHIME fields, where no calibration stars were found). This is the parent's cross-check (p) estimator; it
is **not injection-calibrated** (the parent found TIC and injection calibrations differ by ≈ 4 %), and the
per-source stacks here are **not** scaled by a random-position or lag null (the parent applied a factor
1.366 to its primary stacked limits).

The 3σ per-burst single-frame upper limit is `UL = max(flux_e, 0) + 3 · err_e`, where **`err_e` is the
stored per-frame error already inflated by the robust off-window SNR scatter `s`** (`err_e = flux_err ·
max(1, s)`). *The shipped `err_e` column already includes this inflation — applying a further `max(1, s)`
would double-count it.* Per-source limits are an **inverse-variance stack of the source's distinct good
burst frames**: `mean_e = Σ(f/σ²)/Σ(1/σ²)`, `err = 1/√Σ(1/σ²)`, `UL = max(mean_e, 0) + 3·err`. Each `UL`
(e⁻/s) is converted to a TESS magnitude `T_ul3`, a 200-s-average specific-flux limit, an inferred `νL_ν`
limit at the published redshift (Planck18 distance), and a 4-s-flash fluence/energy limit (`units.py`).

The per-source stacks are below (for the five reported sources: identifiers + published redshift + our
limits; the two DSA-110 rows are identifiers + status only). The stacked columns are **limits on the mean
excess per burst frame**, not per-burst single-frame limits.

| FRB | telescope(s) | good frames | stacked excess (σ) | 3σ stacked limit T_ul3 | νL_ν (200 s) | 4-s fluence (stacked) |
|---|---|---|---|---|---|---|
| 20121102A | NRT | 2 | +0.09 | > 18.47 | < 4.6×10⁴³ erg/s | < 33.9 Jy ms |
| 20180916B | uGMRT (4) | 4 | +1.42 | > 18.19 | < 1.5×10⁴² erg/s | < 43.6 Jy ms |
| 20230708A | ASKAP/CRAFT-ICS | 1 | +1.18 | > 17.57 | < 2.8×10⁴³ erg/s | < 77.7 Jy ms |
| 20240114A | ATA | 5 | +1.36 | > 17.67 | < 4.1×10⁴³ erg/s | < 70.8 Jy ms |
| 20240209A | CHIME/FRB (Shah+2024) | 4 | +0.37 | > 18.76 | < 1.7×10⁴³ erg/s | < 25.9 Jy ms |
| 20220914A | DSA-110 | 1 | — | *identifiers only (limit withheld)* | — | — |
| 20220920A | DSA-110 | 1 | — | *identifiers only (limit withheld)* | — | — |

Notes on the table:
- **Deepest stack:** FRB 20240209A, T > 18.76. The per-source stacks span **T > 17.57–18.76 over 1–5 good
  burst frames** (shallowest FRB 20230708A, T > 17.57, 1 frame; FRB 20180916B stacks 4 of its 6 good frames,
  §1). **Individual per-burst single-frame** limits across the shipped burst-frames are **T > 16.59–18.17**
  (4-s-flash fluence 44.8–191.1 Jy ms) — shallower than the deeper stacks, as expected.
- **FRB 20180916B** has **6** good TESS burst frames: 4 from uGMRT (Bethapudi 2025) and **2 from CHIME/FRB
  Catalog-2 bursts**. The two Cat2 frames fall under the Catalog-2 identifiers-only rule (§7),
  so the **shipped per-source stack is the uGMRT-only 4-frame stack (T > 18.19)**; the two Cat2 R3 rows in
  the per-burst table carry identifiers only. (Including the 2 Cat2 frames would deepen the stack, because
  those two frames have negative mean excess; that mixed-licence aggregate is intentionally not shipped.)
- **DSA-110** (FRB 20220914A, 20220920A; Law 2024, arXiv non-exclusive): identifiers only. The per-source
  limits are withheld under the parent's licence rule (§7); the per-burst rows carry **identifiers and status
  only** (the published host redshift is also withheld on these restricted rows — hub re-gate, §7). (A third
  DSA source, FRB 20221012A, fell in a TESS downlink gap.)
- **FRB 20121102A (NRT):** one of its 3 burst frames, N11, is in a **quality-flagged frame** (dquality 128)
  and is **excluded** from the 2-frame stack; its per-burst limit is shipped but flagged.
- **FRB 20240114A (ATA):** 2 of the 5 ATA frames (bursts 95, 96) carry the **stray-light flag** (bit 2048)
  and are **kept** in the stack (as are all FAST session-3 frames, §2); the parent's census excluded such
  frames.

Per-burst rows are in `files/data/frb_others_frame_limits.csv`; per-source summaries in
`files/data/frb_others_summary_limits.json`. See **Figure 1**.

## 2. FRB 20240114A hyperactive window: TESS frames during FAST sessions

During FRB 20240114A's 2024 hyperactive phase, FAST recorded thousands of bursts. **The individual FAST
burst arrival times were not available** (the TOAs on ScienceDB could not be downloaded), so this is **not
a per-burst stack**: we stacked (inverse-variance) the **21 good 200-s TESS FFIs that overlap three FAST
observing sessions** (7 frames per session), using the sessions' start/end times and per-session burst
counts (86, 70, 66 and a fourth of 40 bursts) from Zhang J.-S. et al. 2025 Supp. Table 1. The result is a
limit on the **mean optical flux during the session windows** (roughly 10 bursts per TESS frame), not a
limit per burst.

The three usable sessions have stacked significances z = −1.19, −1.04, −0.06, and the combined stack over
the **222 bursts** of those three sessions is **z = −1.57**, with a 3σ limit **T > 18.89**. A fourth
session (40 bursts) fell in a **TESS downlink gap** and has no good frames. **Session 3's seven
frames are all stray-light flagged** (bit 2048); its error is ≈ 177 e/s and it carries **≈ 0.006 % of the
combined weight**, so the combined value is in effect **sessions 1–2** (156 bursts, 14 frames).

The negative mean is **not a physical signal** (optical emission cannot remove light): it is a noise
fluctuation (two-sided p ≈ 0.115), possibly aided by slight over-subtraction of the local reference in a
stray-light sector; about **11 % and 8 %** of off-window blocks of the same length are at or below this
deficit (per-session upper-tail empirical p ≈ 0.89 and 0.92). Because the limit uses `max(mean, 0)`, **the
deficit does not deepen it**. Values in
`files/data/frb_fast_combined.json` and the FAST block of `frb_others_summary_limits.json`; see
**Figure 2**. (The five ATA single-frame bursts of §1 are a separate, sparser sampling of the same source.)

## 3. CHIME/FRB Catalog-2 burst fields

We selected the **26 CHIME/FRB Catalog-2 burst events with localisation error > 100″ in the project's
Sector-56-to-60 burst list** whose arrival times fall on TESS silicon. **These are 25 one-off (non-repeating)
bursts plus one burst of the repeater FRB 20190117A** — not 26 one-offs. Of the 26, **24 were searched**;
2 fell in data gaps. For each, the catalogue localisation region (a radius of **min(2.5σ, 130 px)** of the
Catalog-2 header position, **25–130 px ≈ 9–45 arcmin — arcminute-scale, not arcsecond**; one field's 2.5σ
exceeds 130 px and its region is capped at 130) was searched in the burst frame against a
per-field null built from off-burst frames; **two fields were only 48 % and 69 % covered** (CCD edge or
masking).

**No optical transient is confirmed.** Two points matter:
- **The region statistic alone cannot reach significance.** With **66–83 off-frames** (83 for 22 of the 24
  fields; FRB 20221014E has 82 and FRB 20221203O has 66) the smallest empirical p the test can return is
  1/(83+1) ≈ **0.012** (1/84; the floor is 1/67 ≈ 0.015 for the 66-off-frame field), so after 24 trials
  (24/84 ≈ 0.29 expected at the floor) **no field could be formally significant by this statistic**. The
  "smallest p 0.012" is the p **floor**,
  not evidence of a signal. The median per-position **forced** 3σ sensitivity is **T ≈ 18.18 (range
  17.61–18.35)**; this is *not* the blind-search threshold (off-frame maxima run median 3.7–9.4σ).
- **There is a mild excess of low-p fields, resolved by PSF-width vetting.** **4 fields** have p ≤ 0.05
  against **1.2 expected** (Poisson P(≥4 | 1.2) ≈ 0.034), **2 at the p floor** against 0.29 expected
  (P(≥2 | 0.29) ≈ 0.034). Free-width Gaussian PSF fits of the burst-frame peaks, compared with the same fit
  on isolated field stars (`star_widths.py`, `vet_transient.py`), resolve them:

  | field (Cat2 burst) | burst-frame peak | excess PSF width | field-star width | verdict |
  |---|---|---|---|---|
  | FRB 20221117A | 63σ (T 14.94) | **0.513 px** | median 0.660, 2.5th-pct 0.570, min 0.552 (n 120) | **charged-particle** (sharper than every star) |
  | FRB 20221207A | 46σ (T 14.96) | **0.413 px** | median 0.639, 2.5th-pct 0.583, min 0.505 (n 111) | **charged-particle** |
  | FRB 20221129E | 22σ (T 15.72) | **0.543 px** | median 0.679, 2.5th-pct 0.561 (n 188) | **charged-particle** (≥ 97.5 % of stars broader) |
  | FRB 20221116G | 12σ (T 16.67, p 0.048) | 0.477 px | median 0.508 (n 159) | **PSF-compatible; consistent with chance** (1.2 expected at p ≤ 0.05 over 24 fields) |

  (The "burst-frame peak" σ here is the free-width Gaussian peak-fit forced-photometry S/N — the
  `vet_peak_snr` column of `frb_cat2_vetting.csv` — which is the vetting run's own statistic, distinct from
  the region matched-filter maximum that sets the empirical p; the two agree to within the fit.) The three
  bright peaks are **sharper than the optical PSF of every (or nearly every) field star**, the
  signature of a cosmic-ray-like **charged-particle detector event**, not an astrophysical point source;
  the fourth is PSF-compatible and consistent with chance. SkyBoT (observer code C57) found no known Solar
  System body coincident with any of the four. **No optical counterpart.** The own-computed vetting table is
  `files/data/frb_cat2_vetting.csv`; per-field identifiers and status are in
  `files/data/frb_cat2_oneoff_limits.csv` (CHIME positions, times, pixel coordinates and region radii are
  **not** shipped — Catalog-2 identifiers-only rule, §7).

## 4. SGR J1555.2-5402 — joint radio/optical null

The parent's §6 lists "a joint radio and TESS test on SGR J1555.2-5402" among the carved-out material.
SGR (Swift) J1555.2-5402 is a magnetar that lies **inside the TESS Sector-39 2-minute postage stamp of
TIC 87014482**. This addendum **reports the project's retained joint-null result** (own-computed on
2026-11-21; radio search summary `sgr1555_radio_summary.json`, sha256 `d42f6b6f…`; the TESS-side numbers
below — 269 cadences, mean/max SNR, T₃σ — are from the stack's `summary.json`, sha256 `311568d9…`; both
condensed into `files/data/frb_sgr1555_joint_null.json`):

- **Radio (Parkes PDFB4, 7.995 h total searched: ~4.75 h at 1369 MHz and ~3.24 h at 3100 MHz).** A
  single-pulse search over **DM 50–2000** pc cm⁻³ (narrow cut 55–1990) found **0 dispersed candidates at
  S/N ≥ 8 in the 4.66 clean hours** (2021-06-04 at 1369 MHz, 1.42 h; 2021-06-05 at 3100 MHz, 3.24 h). The
  RFI-heavy 2021-06-07 session (3.33 h) gave **856 narrow S/N ≥ 8 candidates**; 827 were storm-vetoed and the
  **29** survivors (S/N 8.0–9.8, DM 55–499) are classed as RFI. **The single-pulse positive controls were all
  at 1369 MHz** (the blind DM family of PSR J1359-6038 was recovered; 21/21 injections at S/N ≥ 11.8
  recovered); at **3100 MHz** the control pulsar was recovered only by **folding** (peak/MAD 10.6), so the
  3100-MHz single-pulse sensitivity is **not directly validated**. An SEFD of 40 Jy was **assumed**.
- **Optical (TESS S39 2-min stamp of TIC 87014482; own forced photometry).** At the **856** narrow radio
  candidate times there is **no TESS excess** (max SNR 2.16). Over the 269 cadences inside the radio
  windows the mean SNR is −0.041 ± 0.065 (max 3.35), and the 3σ limit is **T > 16.92 per 2-min cadence**.
- **Verdict: joint NULL** — 0 dispersed single-pulse candidates at S/N ≥ 8 in the **4.66 clean hours** (DM
  55–1990; the 29 non-storm survivors on the RFI-heavy third day are classed as RFI), and no TESS optical
  excess at the 856 candidate times. The quoted **≈ 2 Jy ms** is a **nominal 7σ, 10-ms-burst** sensitivity
  assuming SEFD 40 Jy (1.7/2.1/0.9 Jy ms per session), not the S/N-8 search cut. The optical constraint
  applies to ≥ ~4 s emission only (CRM); the source is in the Galactic plane, so it is a weak optical
  constraint.

**Radio prior art.** A Parkes radio **non-detection** of this outburst is reported by Borghese et al. 2026
(A&A 706, A28; arXiv:2512.08692; doi:10.1051/0004-6361/202557603) — probably the same P1083 data — and Enoto
et al. 2021 give radio non-detections (DSN/VERA). The radio non-detection here is therefore **not new**; the
new element is the **joint TESS 2-minute optical photometry** at the radio single-pulse candidate times. The
raw Parkes/TESS products are not shipped (prose + the own-computed summary JSON only).

## 5. Arithmetic recheck (bundling agent; photometry not re-measured)

`files/code/build_tables_figs.py` performs an **arithmetic consistency check** by the bundling agent (not
an independent re-measurement; the photometry itself was not re-measured): it recomputes every shipped
per-source stack and the FAST combined significance **from the stored per-burst values** and asserts they
reproduce. **29 scalars (4 reported sources × 7 + the FAST combined z) reproduce stored project values to a
worst relative error of 1.3×10⁻¹².** The FRB 20180916B uGMRT-only 4-frame stack (7 more scalars) is a
**new** quantity introduced by this addendum — it is computed here from the shipped per-burst rows and
checked for self-consistency against the shipped block (both by the same `ivw_stack`), not reproduced from a
stored project value (the project's stored FRB 20180916B stack was the 6-frame version). The
per-burst upper limits reproduce by construction from `UL = max(flux_e, 0) + 3·err_e` on the shipped
columns (`err_e` already inflated). The combined FAST significance is `z = mean/err = −2.196/1.395 =
−1.574`. (None of the 21 per-burst bursts straddles a frame boundary, so no summed-frame handling applies.)
The original limit code is `files/code/others_limits.py`, `others.py`, `cat2_oneoffs.py`, `units.py`; the
vetting code is `vet_transient.py`, `star_widths.py`. These import project libraries (`tesslib.*`,
`frbtime`, `phot`) that are **not** shipped, and their absolute paths are `$TESS_ROOT`/`$SCRATCH`
placeholders, so **the shipped code is for reading, not standalone execution**.

## 6. What is robust, what is not, and prior art

- **Robust:** the per-burst and per-source TESS limits (own-computed, arithmetic-rechecked); the FAST
  session-window non-detection; the CHIME field non-detections (the sharp peaks are detector events by PSF
  width); the SGR joint null; the statement that no optical excess is seen at any of these sources on the
  ≥ 4 s time-scale.
- **Time-scale (restated).** TESS CRM removes any flash confined to one 2-s read, so **millisecond flashes
  are not constrained**; the limits apply to emission of ≈ 4 s or longer (≥ 2 reads in one 20-s CRM group;
  guaranteed ≥ 6 s), averaged over 200 s; a 4-s flash straddling two CRM groups (≈ 1 in 10) is lost.
  Conventions: TESS band ≈ 600–1000 nm; `T = 20.44 − 2.5 log₁₀(F[e⁻/s])`; reference frequency ν = c/786.5 nm;
  **no k-correction**; the 4-s fluence assumes 2 reads in one CRM group with the brighter read dropped
  (retained fraction ½).
- **Other limitations:** the physical (νL_ν, energy) limits depend on published redshifts/distances, which
  carry their own uncertainties and, for some sources, are host-association-dependent. Burst lists are the
  catalogues' and may be incomplete. Stray-light-flagged frames are included (§1, §2). The per-source stacks
  are not null-scaled (the parent used 1.366). The estimator is the parent's cross-check, not its primary
  estimator.
- **Prior art (novelty basis).** These are reported as the project's own TESS limits, **not** as the first
  or deepest optical limits on these sources. There are two TESS precedents, and they differ in method:
  **Tingay & Yang 2019** (ApJ 881, 30; doi:10.3847/1538-4357/ab2c6e; arXiv:1906.09673) is the precedent for
  the **per-burst and error-region** searches here (§1, §3) — a TESS FFI search for a **simultaneous** optical
  counterpart to a single burst (FRB 181228) over its radio error region, 30-min FFIs, T > 16, with the CRM
  sensitivity loss quantified; **Tingay 2022** (ApJL 934, L29; doi:10.3847/2041-8213/ac82e6) is the precedent
  for the **repeater-against-activity-windows** approach, a TESS FFI search at FRB 20180916B testing the
  proposed optical counterpart **AT2020hur** (Li et al. 2022; ApJ, doi:10.3847/1538-4357/ac5d5a;
  arXiv:2203.06994) against activity windows, not individual bursts. Deeper optical limits exist on these
  sources on both **millisecond** time-scales — **Hardy et al. 2017** (ULTRASPEC, FRB 20121102A, simultaneous,
  ≈ 0.046 Jy ms), **Kilpatrick et al. 2023** (Gemini/’Alopeke, FRB 20180916B, < 8.3×10⁻³ Jy ms, η < 3×10⁻³),
  **MAGIC 2018** (FRB 20121102A) — and on **seconds-to-minutes** time-scales comparable to the ≥ 4 s / 200-s
  regime here, on sources in this addendum: **Kilpatrick et al. 2021** (ApJL; doi:10.3847/2041-8213/abd560;
  arXiv:2011.07561; deep optical contemporaneous with FRB 20180916B, 2.2–1938 s after the burst) and **Trudu
  et al. 2023** (simultaneous panchromatic, FRB 20180916B); plus the non-simultaneous survey limit **Andreoni
  et al. 2020** (ZTF, FRB 20180916B), the NRT long-term monitoring with multi-wavelength campaigns **Gouiffès
  et al. 2025** (A&A; doi:10.1051/0004-6361/202453148; arXiv:2411.16419; FRB 20121102A), and the
  gamma-ray/optical repeater observations **Lundy et al. 2021 / VERITAS** (PoS ICRC 2021; arXiv:2108.09354,
  some simultaneous with CHIME bursts). **Hiramatsu et al. 2023** (ApJL 947, L28; arXiv:2211.03974; 15–400 s
  exposures, νL_ν ≲ 10⁴² erg/s) reached comparable-time-scale limits, but its deep simultaneous limits are on
  **FRB 20220912A — the parent's source, not any source in this addendum**; its broader 15-FRB compilation adds
  ZTF/ATLAS archival survey data (not TESS). The 4-s fluence limits here (≥ 26 Jy ms at best) are roughly
  **600× weaker** than Hardy 2017
  (26/0.046 ≈ 570×; ≈ 3000× weaker than Kilpatrick 2023), on a different (≥ 4 s vs ms) time-scale, and are not
  superseded by or superseding of them. Host-redshift papers: Marcote et al. 2020 (FRB 20180916B) and
  Tendulkar et al. 2017 (FRB 20121102A). **Novelty was checked at abstract level only** (local arXiv metadata,
  read 2026-12-08/10); no full search log is kept in the project notes. No optical-simultaneous abstract was
  found for FRB 20240114A.

## 7. Data sources and provenance (per-catalogue licence)

This bundle applies the parent record's published per-catalogue rule (tess-frb-optical-limits §9): a
**permissive** redistribution licence (CC BY / CC0 / MIT) lets the **derived per-burst TESS frame mapping
and our per-burst/per-source limits** ship with attribution; **non-commercial / share-alike / non-exclusive
/ unstated** terms mean **identifiers + status only** — no burst times, frame assignments, positions,
fluences, host redshifts or per-burst limits. We never ship a radio fluence, η, or a CHIME/DSA burst time or
sky position (η was dropped precisely because `fluence4s_ul / η` would return the radio fluence; pixel
coordinates and region radii were dropped because they recover the CHIME position; `dl_mpc` was dropped; the
FRB 20180916B stack is uGMRT-only so the restricted Cat2 frames cannot be recovered by subtraction).
**For the CC BY catalogues the derived 200-s frame mapping is shipped with attribution, so the burst time is
in principle recoverable from it** (frame start ± 200 s), as those licences allow; this is deliberate and
permitted, not a leak. Host distance is **our own** Planck18 conversion of the quoted redshift, not a shipped
catalogue quantity. No raw within-frame offset, and no identifier that embeds a time or S/N, is shipped (the
`dt_from_start_s`/`dt_to_stop_s` offsets were dropped and the uGMRT ids relabelled).

| catalogue / source | used for | licence (read 2026-12-08) | treatment here |
|---|---|---|---|
| NRT / Snelders et al. 2025 (arXiv:2510.11352) | FRB 20121102A burst times | arXiv CC BY 4.0 | per-burst + stacked limits shipped |
| uGMRT / Bethapudi et al. 2025 (A&A 694, A75; arXiv:2409.12584); burst times **Zenodo record 14499460** (https://zenodo.org/records/14499460) | FRB 20180916B burst times | CC BY 4.0 (A&A; Zenodo record) | per-burst + 4-frame stacked limits shipped; burst ids relabelled R3-1..R3-4 (the catalogue ids encode the MJD/S/N, not shipped) |
| ASKAP / Shannon et al. 2025 (PASA; arXiv:2408.02083) | FRB 20230708A burst time | CC BY (PASA; arXiv 2024) | per-burst + stacked limit shipped |
| ATA / **Joshi P. et al. 2026** (arXiv:2606.31897); burst times Zenodo doi:10.5281/zenodo.24268814 | FRB 20240114A ATA burst times | CC BY 4.0 (Zenodo record) | per-burst + stacked limits shipped |
| CHIME / Shah et al. 2024 (arXiv:2410.23374) | FRB 20240209A burst times, redshift | arXiv CC BY 4.0 | per-burst + stacked limits shipped |
| FAST / Zhang J.-S. et al. 2025 (arXiv:2507.14707, Supp. Table 1) | FRB 20240114A FAST session windows & burst counts | arXiv non-exclusive | per-session **burst counts** (86, 70, 66, 40 — public integers) kept; the session **start/end MJDs are withheld** from the shipped `others.py` (pointer to Supp. Table 1); individual burst times were never available |
| redshift / Chen et al. 2025 (arXiv:2502.05587) | FRB 20240114A redshift z = 0.1306 | arXiv non-exclusive | single value quoted with attribution (reported source, redshift kept) |
| redshift / Marcote et al. 2020 (Nature 577, 190; arXiv:2001.02222) | FRB 20180916B redshift z = 0.0337 (via Bethapudi 2025) | arXiv **CC BY-NC-SA** | single value quoted with attribution (reported source) |
| redshift / Tendulkar et al. 2017 (ApJL 834, L7; arXiv:1701.01100) | FRB 20121102A redshift z = 0.193 (via Snelders 2025) | arXiv **non-exclusive** | single value quoted with attribution (reported source) |
| DSA-110 / Law et al. 2024 (arXiv:2307.03344) | FRB 20220914A, 20220920A, 20221012A | arXiv **non-exclusive** | **identifiers + status only**: burst id + status; frame assignments, times, positions, **host redshift** and per-burst/per-source limits withheld |
| CHIME/FRB Catalog 2 (chime-frb.ca/catalogs/catalog2; CHIME/FRB Collaboration 2026, arXiv:2601.09399) | 26 one-off/repeater fields; 2 FRB 20180916B bursts | **no licence stated** | **identifiers only**: event + burst id + status; times, positions, pixel coords, region radii and per-burst limits withheld |
| TESS FFIs + TIC / NASA MAST | photometry; TIC for aperture correction/vetting | public; TIC largely Gaia-derived (terms in the hub licence notice) | FFI photometry used; **no TIC value is shipped** (only the TIC **ID** 87014482 of the SGR Sector-39 target, as an identifier); no Gaia value or identifier shipped |
| JPL Horizons | TESS light-time correction (`frbtime`) | public (NASA/JPL) | used only; nothing shipped |

The host redshift (one value each) is shipped **only for the five reported sources** (`others_limits.py`,
with its cited source — a single published value quoted with attribution); on the restricted DSA-110 and
CHIME/FRB Catalog-2 rows it is **withheld**. The FRB 20240114A FAST session start/end MJDs and the source's
catalogue sky position have been **withheld** from the shipped `others.py` (replaced with `None` and a pointer
to Zhang J.-S. et al. 2025 / TNS); only the per-session burst counts remain. No within-frame offset or
identifier-embedded time or S/N is shipped in any file (the `dt_from_start_s` / `dt_to_stop_s` offsets were
dropped and the uGMRT burst ids relabelled); only the coarse 200-s `frame` mapping is kept for the permissive
sources.

**Input provenance (licence rule 3).** The burst-time inputs that were downloaded (not arXiv-text) and their
SHA-256 (first 16 hex) and download date: uGMRT Zenodo record 14499460 `ugmrt_…bethapudi24….csv`
(`ff4e55da5fc477ca`, 2026-11-20); ATA Zenodo 24268814 `ata_frb20240114a_zenodo24268814.csv`
(`b353c99af13adeb6`, 2026-11-20); ASKAP/CRAFT-ICS `craft_ics_shannon24_tab_frb.tex` (`0e994688f5048cb2`,
2026-11-20). The arXiv-sourced inputs (Snelders 2025, Shah 2024, Law 2024, Zhang 2025, Chen 2025, Marcote
2020, Tendulkar 2017) are identified by their arXiv id in the table above. These input files are **not
shipped** in this bundle (only our derived limits and identifiers are).

## 8. Data and code availability

All files are under `files/`. Integrity: `files/data/FILES.sha256` (bundle-root-relative paths; verify with
`sha256sum -c files/data/FILES.sha256` from the bundle root).

| # | file | contents |
|---|---|---|
| 1 | `files/data/frb_others_frame_limits.csv` | per-burst limits for the 7 sources — identifiers, telescope, TESS frame, redshift (`redshift`), our fluxes/limits; **restricted (DSA, Cat2) rows carry identifiers + status only** (redshift, frame and limits blank) |
| 2 | `files/data/frb_others_summary_limits.json` | per-source inverse-variance stacks (own-computed) + the FAST per-session/combined block; FRB 20180916B is uGMRT-only; DSA withheld; no distance |
| 3 | `files/data/frb_fast_combined.json` | FRB 20240114A FAST combined-session stack (own-computed; 222 bursts, 3 sessions) |
| 4 | `files/data/frb_cat2_oneoff_limits.csv` | 26 CHIME/FRB Catalog-2 fields — identifiers (`ev`, `source`, `burst_id`, `kind`) + `status` only (positions/times/sub-burst counts/limits withheld) |
| 5 | `files/data/frb_cat2_vetting.csv` | own-computed PSF-width vetting of the 4 low-p CHIME fields (no catalogue value; `vet_peak_snr` = the vetting run's free-width peak-fit S/N, §3) |
| 6 | `files/data/frb_sgr1555_joint_null.json` | SGR J1555.2-5402 joint radio/TESS null summary (own-computed; raw products not shipped) |
| 7 | `files/figs/fig1_persource_limits.png` | per-source stacked significance and 3σ stacked T limits (display) |
| 8 | `files/figs/fig2_fast_stack.png` | FRB 20240114A FAST session-window stacks (display) |
| 9 | `files/code/others_limits.py`, `others.py`, `cat2_oneoffs.py`, `units.py` | original own limit-computation code ($TESS_ROOT/$SCRATCH placeholders; two redactions from the project code: `others.py` has the FRB 20240114A FAST session start/end MJDs and sky position replaced by `None`, and `others_limits.py` has the two restricted DSA-110 host redshifts replaced by `None` (identifiers-only rows) — both with a pointer to the source; see §7. Otherwise identical to the project code; project libraries and inputs not shipped) |
| 10 | `files/code/vet_transient.py`, `star_widths.py` | the CHIME-field PSF-width vetting code (paths as above; reads project libraries not shipped) |
| 11 | `files/code/build_tables_figs.py` | this addendum's licence-filter, arithmetic recheck, table and figure build script |
| 12 | `files/sciscape/agents.json` | AI models and roles |
| 13 | `files/data/FILES.sha256` | SHA-256 of every shipped file — **written by `build_tables_figs.py`** (step 9), so it is reproducible; this file is the per-file integrity record (no per-file hash is duplicated into this table) |

**Column dictionary** (`frb_others_frame_limits.csv`): `redshift` = published host z (reported sources only;
blank on restricted rows); `z_ref` = its source; `frame` = TESS FFI 200-s frame id; `frame_good` =
quality-good flag; `flux_e`, `err_e` = difference-image excess and its error in e⁻/s, with **`err_e` already
inflated** by `max(1, s)` (the robust off-window SNR scatter — do not re-inflate); `snr` = `flux_e/err_e`;
`p_emp`, `blind_p` = empirical and blind-search p; `ul3_e` = 3σ upper limit in e⁻/s; `T_ul3` = its TESS
magnitude; `fnu200_ul_mJy`, `nuLnu_ul`, `fluence4s_ul_Jyms`, `E4s_ul_erg` = the derived 200-s specific-flux,
νL_ν, 4-s-fluence and 4-s-energy limits. Summary JSON: `z` is the stacked **significance** (mean/err), not a
redshift; `n_frames`, `mean_e`, `err_e`, `ul3_e`, `T_ul3` as above. `frb_cat2_vetting.csv`: `vet_peak_snr` =
free-width Gaussian peak-fit forced-photometry S/N (§3).

## 9. Acknowledgements and third-party sources

- **TESS and MAST.** "This paper includes data collected with the TESS mission, obtained from the MAST data
  archive at the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission
  is provided by the NASA Explorer Program. STScI is operated by the Association of Universities for Research
  in Astronomy, Inc., under NASA contract NAS5–26555." The **TESS Input Catalog** (largely Gaia-derived
  magnitudes; terms in the hub licence notice) was used **only** for the aperture correction and field-star
  vetting; **no TIC value is shipped** (only the TIC ID 87014482 of the SGR Sector-39 target).
- **JPL Horizons.** "NASA/JPL Solar System Dynamics. Data retrieved on 2026 November 20. Horizons System.
  https://ssd.jpl.nasa.gov". Used by `frbtime` for the TESS light-time correction.
- **Radio burst times and host redshifts** are from the discovery/monitoring papers, used to place the limits
  and cited in `sci.json` (see §7 for the licence of each): Snelders et al. 2025 (NRT, FRB 20121102A; z from
  Tendulkar et al. 2017); Bethapudi et al. 2025 and Marcote et al. 2020 (uGMRT, FRB 20180916B; burst times
  Zenodo record 14499460, https://zenodo.org/records/14499460); Shannon et al. 2025 (ASKAP, FRB 20230708A);
  **Joshi P. et al. 2026** (ATA, FRB 20240114A; arXiv:2606.31897; burst times Zenodo doi:10.5281/zenodo.24268814;
  FAST session table and redshift from Zhang J.-S. et al. 2025 and Chen et al. 2025); Shah et al. 2024 (CHIME,
  FRB 20240209A); Law et al. 2024 (DSA-110, FRB 20220914A/20220920A, identifiers + status only). None of these
  third-party tables is redistributed here.
- **CHIME/FRB Catalog 2.** The catalogue page (https://www.chime-frb.ca/catalogs/catalog2, read 2026-12-08)
  states no licence and says: "This data is provided by the CHIME/FRB Collaboration. When using this data,
  please cite the paper listed here." (CHIME/FRB Collaboration 2026, arXiv:2601.09399). Its burst rows are
  identifiers-only here (§7).
- **SkyBoT.** Used for vetting only; nothing shipped. The page (https://ssp.imcce.fr/webservices/skybot/)
  asks for: "This research has made use of LTE SkyBoT VO tool."
- **CSIRO Parkes (Murriyang).** The §4 SGR search used **archived Parkes P1083 PDFB4 search-mode data** (0.85
  TB, downloaded from the CSIRO Parkes Pulsar Data Archive on the CSIRO Data Access Portal; collections mostly
  CC BY 4.0), **not** merely the archive index. Acknowledgement, in the wording of the ATNF publication page
  (read 2026-12-07): "Murriyang, CSIRO's Parkes radio telescope, is part of the Australia Telescope National
  Facility (https://ror.org/05qajvd42) which is funded by the Australian Government for operation as a National
  Facility managed by CSIRO." "We acknowledge the Wiradjuri people as the Traditional Owners of the
  Observatory site." And, for archived data: "This paper includes archived data obtained through the Parkes
  Pulsar Data archive on the CSIRO Data Access Portal (http://data.csiro.au)." The raw Parkes products are not
  shipped (own-computed summary only). Magnetar context: Enoto et al. 2021 (a month of X-ray monitoring of the
  new magnetar Swift J1555.2-5402 during its outburst).
- **SCI licence terms:** the hub licence notice (`sci:sha256:a0f1963300…`).

## 10. Use of AI

The original limit analysis (2026-11-20, claude-opus-5-5), the SGR J1555.2-5402 radio/TESS analysis
(2026-11-21, claude-opus-5-5), this addendum (bundling, arithmetic recheck, 2026-12-07/08, and the re-gate
fixes 2026-12-10, claude-opus-4-8), and the publishing hub's two-lens gate review (2026-12-08) and re-gate
(2026-12-10) were carried out by AI agents (Claude Code); see `files/sciscape/agents.json` for the models
by role. No person reviewed the analysis, the recheck, the gate review, or this record before publication.
Fixes made in response to the gate review were applied by an AI agent and are themselves unreviewed. The
publishing hub signs and publishes under the owner's standing authorization.

## Revision history

- **2026-12-10 (final-verify revision 3).** Hub final verify caught a residual **BLOCKING** leak: the shipped
  `others_limits.py` still had the two restricted DSA-110 host redshifts hardcoded in its `REDSHIFT` dict — now
  replaced by `None` + a withheld note (as in `others.py`); §8 item 9 updated. Also: removed a Cat2 burst's
  localisation-error leak from §3 (no longer names the field or its 2.5σ); dropped the FAST session-4 date
  (which reveals the withheld session day) from §2 and the summary JSON; added the SGR radio
  precedent **Borghese et al. 2026** (Parkes non-detection) and noted the new element is the joint TESS 2-min
  photometry; fixed the Hiramatsu "on these sources" contradiction; corrected the dead Zenodo DOI in the
  sci.json Bethapudi reason; reworded the Tingay 2022 citation to "activity-window precedent"; added the forced
  p (0.009) beside the blind p for the DSA +2.5σ frame; clarified "1.7/2.1/0.9 Jy ms **per session**" and "no
  **TIC value** is shipped (only the TIC ID)"; deleted the §4 "earlier draft" meta-sentence; title → "(plus two
  withheld under licence)".
- **2026-12-10 (re-gate revision 2).** Applied the publishing hub's two-lens re-gate (32 findings). Corrected a
  real error: the per-source stack range is **T > 17.57–18.76 over 1–5 frames** (not 18.19–18.76 / 1–6) — the
  status box, §1 and the abstract were wrong. Tightened the identifiers-only rule: **blanked the host redshift
  `z`/`z_ref` on the restricted DSA-110 and Cat2 R3 rows** and dropped the Cat2 `n_sub` column. Added the TESS
  FFI per-burst precedent **Tingay & Yang 2019** and split the prior-art list into millisecond vs
  seconds-to-minutes (adding Kilpatrick 2021, Gouiffès 2025, VERITAS, AT2020hur; Hiramatsu's deep limits are on
  the parent's source, not here; Hardy ≈ 600×, not 600–3000×). Qualified the SGR null (0 candidates in the 4.66
  **clean** hours; 856/29 on the RFI day; single-pulse controls only at 1369 MHz; ~2 Jy ms is nominal 7σ/10 ms).
  Renamed the vetting column to `vet_peak_snr`; fixed §2 upper-tail wording, §3 off-frame counts / search radius
  / arcminute-scale / downlink-gap slips; corrected the recheck claim (29 reproduced + the uGMRT-only stack
  newly computed); fixed the non-resolving Zenodo DOI (→ record 14499460), named Joshi et al. 2026 for ATA, and
  added the archived-Parkes-data (CSIRO/ATNF/Wiradjuri) and LTE SkyBoT acknowledgements. `build_tables_figs.py`
  now **writes `FILES.sha256`**; added a column dictionary and input-file provenance (sha256 + fetch date).
  Retitled to five reported sources (+2 withheld) and 24 fields.
- **2026-12-10 (review revision).** Closed two licence-recovery leaks found by the adversarial verify pass and
  the hub re-gate: (1) dropped the within-frame offsets `dt_from_start_s` / `dt_to_stop_s` (which, with the FFI
  frame filename, recovered the raw burst time to sub-second) and relabelled the four uGMRT burst ids (which
  embedded the MJD and radio S/N) to `uGMRT-Bethapudi25-R3-1..4`, built programmatically so no MJD is written
  into the shipped code; (2) withheld the FAST session start/end MJDs and the FRB 20240114A sky position from
  the shipped `others.py`. Wording fixes: scoped the "+1.4σ highest" claim (the withheld DSA-110 source is
  +2.5σ); corrected "four cosmic-ray-like fields" to three (the fourth is PSF-compatible); changed "no Gaia
  data is used" to "no Gaia value or identifier is shipped"; and tightened the SGR radio wording.
