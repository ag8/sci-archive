# Exploratory post-hoc Gaia DR4 per-CCD folds of two white-dwarf pulsars: AR Scorpii's 59-s beat harmonic seen and spin-down measured (P8 stays NO-GO), J1912−4410's spin not detected — an addendum that changes no frozen score

> **Status — EXPLORATORY addendum.** This is a post-hoc, exploratory analysis attached to our published record
> *"Outcome so far of our signed Gaia DR4 nova pre-registration"* (`sci:sha256:1771138b…`, "tess-dr4nova-outcome-v1").
> It **changes no frozen score.** The pre-registered nova/spin pipeline's **P8 control gate stays NO-GO (0 of 4 spin
> controls "recovered")** and its **nova-photometry fetch stage (F1–F4) stays closed** (F = the nova-photometry fetch
> stage, closed after three failed attempts); the frozen rule, its code and its controls were imported read-only and
> hash-checked, and `analyze.py targets` was never run. **Nothing here is a detection under the frozen rule.** The two
> results below are what a *different*, deliberately post-hoc fold of the same control light curves can see — reported to
> explain *why* the frozen rule did not recover a known-strong white-dwarf pulsar, and to document a coherent five-year
> Gaia measurement as an exploratory finding, not as a pipeline result.
>
> **What this adds, stated precisely.** (1) For **AR Scorpii**, a narrow post-hoc coherent fold of the Gaia DR4 per-CCD
> G photometry (2014–2019) places the **59.0996-s 2×beat harmonic** above the controls: **0 of 1000 transit-phase
> scrambles reach it in either fold** (empirical p ≤ 1/1001 per window, ≤ 0.008 over the eight windows searched; AR Sco
> lies 9.5–10.7 scramble standard deviations above the scramble mean), and all 24 null stars are below it. It measures
> the pulse amplitudes and a **low-precision Gaia-only beat spin-down of −(4.6 ± 1.1)×10⁻¹⁷ Hz s⁻¹** consistent with the
> published optical values (a consistency check, not a new constraint), and shows why the frozen *fundamental*-period
> window nonetheless failed. (2) For **J1912−4410**, a coherent fold at the **Hodge et al. 2026 spin period and Ṗ (epoch
> assumed, phase fitted)** **does not detect the spin**; the Gaia limit is too weak to exclude a TESS-like pulse, and the
> strongest feature (a beat-period line) is **post hoc and marginal after the trials**. Both are **post-hoc**: AR Sco
> stays "not recovered", J1912 stays "not detected".
>
> **Not peer-reviewed; verification is internal.** AI agents (Claude Code) did the analysis, the adversarial checks and
> this write-up. For **J1912** an automated checker re-ran every script with **0 numeric differences** (verdict SOUND
> WITH FIXES) and a re-checker confirmed the fixes. For **AR Sco** the checker re-ran the reproduction, both folds and
> part of the extra scrambles: the deterministic outputs were identical, and the method-B scramble FAPs differ slightly
> with the seed partition (e.g. beat 0.016 vs 0.015); the mechanics and injection runs were checked by reading, not
> re-run; the re-checker's one must-fix (a figure axis label) was then corrected. The checker and re-checker were
> separate sessions of the **same model** as the analyst. No person reviewed the analysis, and it has **not** been
> through external referees.
>
> **Licence / third-party data.** Every number here is **derived** from Gaia DR4 epoch photometry, which is **ESA's
> under CC BY-NC 3.0 IGO**. This bundle ships **only our own computed statistics** — periodograms, folded profiles,
> amplitudes, false-alarm probabilities, jackknife errors, the spin-down, injection-recovery tables — together with
> public object names and our code. It ships **no raw Gaia DR4 per-CCD light curve** (no per-epoch flux, time or error
> arrays), **no Gaia catalogue value** (no G magnitude, parallax, colour or proper motion) and **no Gaia source
> identifier**. The per-CCD epoch photometry is re-obtainable from the ESA Gaia archive via the DataLink
> `EPOCH_PHOTOMETRY_CCD` product (RELEASE=Gaia DR4); it is not redistributed here. See **Acknowledgements and
> third-party sources** and **Data and code availability** for the fetch provenance.

---

## Relation to published records

- **tess-dr4nova-outcome-v1** (`sci:sha256:1771138b7955d82524ed55c975aa8fe8e14e58b131d66f25f930cfd873b924e5`; relation
  `uses`). That record reports the outcome of our signed Gaia DR4 nova pre-registration: the spin-control gate returned
  **NO-GO (0 of 4 "recovered")**, and it already noted, in passing, a post-hoc beat-fold detection of AR Scorpii in the
  same control data. **This addendum quantifies that detection** (amplitudes with jackknife errors, the 2×beat
  significance against scrambles and nulls, and a Gaia-only spin-down), **adds the second white-dwarf pulsar
  J1912−4410** (a coherent-ephemeris non-detection with injection limits), and **adds the prior art / competition** that
  the internal check flagged as missing. It neither changes nor challenges the published outcome: the frozen gate stays
  NO-GO and the closed nova-photometry fetch stage F is not reopened. Everything below is labelled post-hoc.

- **tess-wdpffi-v1** (`sci:sha256:1adb4730dcff7626d9745ecb1ef18be0634e771d1f8c272eb055c73158e1c618`; relation
  `uses`). Our published TESS white-dwarf-pulsar record. It confirms J1912−4410's spin in the S104 2-min TESS data
  (270.504 c/d, agreeing with Hodge et al. 2026) and reports that an independent check measured that TESS spin at
  **about 6 %** rather than 9–10 % — the amplitude-scale caveat used in § 2. The S104 PDC/SAP amplitudes and the
  beat/spin ratio 0.36 compared here come from the project's **unpublished** S104 control files, not from this record.

AR Scorpii and J1912−4410 are the two known **"white-dwarf pulsar"** binaries — detached (or nearly so) systems in which
a rapidly spinning, magnetic white dwarf sweeps a beam across a cool companion, producing pulses at the white dwarf's
**spin** frequency and at the **beat** between spin and orbit. In the frozen pipeline they entered only as **spin
controls** (known-signal stars used to calibrate the detection rule); they are not novae and not pipeline targets.
J1912−4410 was a long-period control **outside the four-star GO pool**, so it never counted toward P8.

## 1. AR Scorpii: the 59-s 2×beat in a post-hoc fold, and why the frozen fundamental window failed

**Data.** 569 Gaia DR4 per-CCD AF photometric points of AR Sco in 65 transits over 32 visits, archive days 2014-09-07
to 2019-10-07 (T = 1.60×10⁸ s), median per-CCD relative error 0.40 %. The frozen control run reproduces **exactly**
(every status, Z, FAP and count identical; largest relative difference 2.1×10⁻⁹).

**The detection (post hoc).** Two independent folds — a per-transit-offset coherent fold (method A) and a mean-flux fold
that first removes AR Sco's orbital light curve with a 4-harmonic model at the Gaia orbital period (method B) — both
place AR Sco's **2×beat line at P = 59.099583 s** far above every control:

| fold | best period | distance above scramble mean, in scramble SD (not a Gaussian significance) | nulls below AR Sco |
|---|---|---|---|
| method A (per-transit offsets) | 59.099583 s | 9.5 (0 of 1000 scrambles ≥ AR Sco; FAP = 1/1001) | all 24 (max null amplitude 3.0 %) |
| method B (mean-flux, orbital model removed) | 59.099583 s | 10.7 (0 of 1000 scrambles ≥ AR Sco; FAP = 1/1001) | all 24 (max null amplitude 2.45 %) |

The empirical false-alarm probability is bounded only at 1/1001 per window (0 of 1000 scrambles); "9.5–10.7" is the
distance above the scramble mean in scramble standard deviations, **not** a Gaussian 10-σ significance. In method B the
beat-fundamental and 2×beat peaks fall on the same grid point; in method A the beat window is not significant (FAP
0.26). These are **narrow coherent searches**, not zero-trial folds (the published ephemeris epochs/frequencies could
not be read offline, so each window carries 1147–2338 width×T trials on 3×-oversampled grids). The 2×beat survives all
eight windows searched (two methods × four windows), a Bonferroni bound of ≤ 0.008 — a clear post-hoc detection for a
known pulsar, but not a 10-σ one.

**Amplitudes (semi-amplitude of relative G flux; delete-one-visit jackknife errors).** From a joint fit of the beat
harmonics 1–4 and the spin harmonics 1–2 at the Gaia frequencies:

| component | semi-amplitude (delete-one-visit jackknife) |
|---|---|
| beat (118.2 s) | **11.4 ± 2.3 %** |
| 2×beat (59.1 s) | **15.1 ± 1.2 %** |
| 2×spin (58.6 s) | **9.3 ± 1.1 %** |
| spin (117.1 s) | 0.2 ± 1.4 % |

In a window search over the same folds, **only the 2×beat is significant**: the shipped window-scramble FAPs are, for
the beat, 0.015 (method B) and 0.26 (method A), and for the 2×spin, 0.032 (B) and 0.21 (A) (`fold_meanflux_AR_Sco.json`,
`fold_AR_Sco.json`). The beat waveform (harmonics 1–4) has a **45 % peak-to-peak** range about
the orbital-mean flux (rms 13.6 %): a classic double-peaked beat pulse (primary +36 %, secondary +13 %, minimum −15 %).
Its primary/secondary height above the minimum is ≈ 1.8 (about 1.6–2.1 from the primary bin's jackknife error alone; (36+15)/(13+15)), averaged over 2014–2019 and consistent with the time-varying "about twice in 2015"
of Garnavich et al. 2023. The white, χ²-scaled errors first obtained treat AR Sco's correlated flicker as white and are
1.5–3× too small; they are **replaced throughout by jackknife errors**.

**Gaia-only spin-down (a low-precision consistency check).** On a fine (ν, ν̇) grid in the 2×beat window, the data
**prefer the published spin-down over a constant period**:

> **ν̇_beat = −(4.6 ± 1.1)×10⁻¹⁷ Hz s⁻¹** (delete-one-visit jackknife ratio 4.3 from zero),
> **P_beat = 118.199161 ± 0.000003 s** at t_ref = 2017-04-24 (archive day 2670).

This agrees with the published optical values **−5.14(32)×10⁻¹⁷ Hz s⁻¹** (Stiller et al. 2018) and **−4.83×10⁻¹⁷ Hz s⁻¹**
(from Pelisoli et al. 2022's P/Ṗ = 5.6×10⁶ yr). **This is a consistency check, not a new constraint:** its error is
about 3× Stiller et al. 2018's and about 11× Pelisoli et al. 2022's. The detection folds fixed ν̇ at −4.787×10⁻¹⁷ (our conversion of
Pelisoli et al. 2022's P/Ṗ; −4.83×10⁻¹⁷ with the spin frequency); the free fit searched (−8 to −2)×10⁻¹⁷ Hz s⁻¹, and zero was compared only on a coarse grid (strongly
disfavoured, with white-noise scaling labelled indicative in the data file); the "4.3" is the jackknife ratio, not a
Gaussian significance. The spin-down was once disputed (Potter & Buckley 2018; Marsh et al. 2016's estimate was about
half Stiller et al.'s); the Gaia value sides with the later measurements (Stiller et al. 2018; Gaibor et al. 2020;
Pelisoli et al. 2022).

**Why the frozen fundamental window did not recover AR Sco.** The pre-registered rule tests the **spin-fundamental /
beat-fundamental** window (116–119.5 s) with a *visit-coherent* statistic and a *transit-phase* scramble null, and only
then tries the P/2 harmonic window as a recovery. Two things combine (both verified numerically):

1. **The transit-phase scramble keeps almost all of the power at 118 s.** It adds an independent time offset to each
   transit, which leaves each transit's own power unchanged; it only tests the *coherence between transits of a visit*.
   A 34–39-s transit covers only a third of a 118-s cycle, so after its offset is removed it constrains about **one** of
   the two phase parameters (per-transit normal-matrix eigenvalue ratio 11.0 at 118 s, against 2.2 at 59 s). AR Sco's
   pulse is harmonic-rich and sits on intra-transit flicker, so a scrambled copy keeps nearly the same statistic: the
   real coherent excess is only **~3 σ** of the scramble distribution (FAP_self ≈ 0.0045 over 10⁴ further scrambles — it
   fails the rule's < 10⁻³ under *every* seed, but barely). A pure 118-s sinusoid on the same sampling passes easily
   (z = 8–11); AR Sco's **own Gaia-measured, perfectly coherent waveform** plus photon noise fails the self-null in 3 of
   5 realisations — so the failure is marginal and largely set by pulse shape and sampling: the measured waveform passes
   in 2 of 5 realisations, and dropping the single most powerful transit (1 of 65) makes the real data pass (FAP_self
   0.001; `files/data/arsco/mechanics.json`, `real_drop_top1`).
2. **The P/2 (2×beat) window passed every per-window criterion but could not be promoted.** In the 58–59.75-s window
   AR Sco met FAP_bonferroni, FAP_self (0/10⁴ further scrambles), the two-halves and the two-FoV splits, with no edge or
   artefact flag. The rule's own recovery clause promotes a harmonic only if its standardised statistic exceeds the
   fundamental's; because the two are standardised against different per-window null models, that comparison did not
   favour the harmonic, so AR Sco was scored "not recovered." **Changing either the fundamental's self-null or the
   recovery clause alone would have recovered it.** The harmonic pass is itself narrow (the largest of 10⁴ further
   scrambles reaches 99.45 % of AR Sco's statistic; an independent 1000-scramble draw would fail about 5 % of the time),
   and dropping AR Sco's single strongest transit makes the fundamental pass its self-null (FAP_self 0.000999; the other
criteria were not re-run). **Even under either change, P8 would count
   1 of 4 controls against the 3 required, so it would still be NO-GO; the GO forecast (0.52) is not rescued.** This is
   reported as a property of the frozen rule — it is **not** applied, and the frozen 0-of-4 stands.

**The other three spin controls** (V1460 Her, LAMOST J0240+1952, CTCV J2056−3014) have no published phase-connected
ephemeris usable over 2014–2019, so they were folded as narrow known-period searches with ν̇ = 0. **None shows anything
secure** (best cases: CTCV J2056−3014 spin window p = 0.006 (5 of 1000 scrambles), 1.39 % amplitude, with 4 of 24 nulls
larger; LAMOST J0240+1952's 2×spin is equally weak, p = 0.005–0.007). Their published pulsed fractions (~0.2–0.4 % in g)
are at or below what a ~10⁴-trial Gaia fold can reach.

## 2. J1912−4410: the spin not detected, a weak limit, and a post-hoc beat line

**Data and ephemeris.** Published spin periods **disagree**: Pelisoli et al. 2023 report 319.34903(8) s (full-text value, as recalled by the analysing agent and as quoted,
270.55038(7) c/d, in tess-wdpffi-v1; not verified here; its abstract gives 5.30 min); Hodge et al. 2026
(period from its full text as quoted in project notes, not verified here) give 319.40357 s — a 0.0545-s gap (682 of
Pelisoli's quoted σ) — which the project's own TESS data support. tess-wdpffi-v1 attributes the offset to a probable
cycle-count alias. We fold at the **Hodge period and Ṗ = 4.13(8)×10⁻¹²
s s⁻¹**, with an **assumed epoch of 2024.5 ± 2.5 yr** and the **phase fitted**. The orbital period 0.16811989 d is the
project's own TESS value, not a published one. A first-pass sub-window at 319.349 s, taken from the analysing agent's
**recall** of Pelisoli et al. 2023, was superseded (it is the shaded band in fig1). With the Hodge period carried back
to the DR4 reference epoch with Ṗ, the spin window is **effectively zero-trial** (~1.3 independent frequencies) even
allowing ±2.5 yr of epoch uncertainty — so a fully coherent fold over the whole DR4 span is feasible.

**No spin detection.** At the fundamental or the harmonic, by any of four fold methods, the spin is **not detected**:
ephemeris-pass false-alarm probabilities are **0.06–1.0** against both a transit-phase and a visit-phase scramble null.
The joint-fit spin semi-amplitude at the ephemeris frequency is **7.1 ± 5.1 %** (mean-flux + orbital-model fold;
scramble p = 0.44) — **consistent with zero**. The TESS comparison values (PDC spin 10.2 % / SAP 2.2 %, crowding factor
4.6; beat/spin ratio 0.36) come from this project's **unpublished** S104 control files; the project's **published** TESS
record (tess-wdpffi-v1, `sci:sha256:1adb4730…`) reports that an independent check measured J1912's TESS spin at **about
6 %**, not 9–10 %, so any absolute-amplitude comparison is only indicative. We keep the crowding-free **beat/spin ratio**
(below) as the main comparison.

**The limit is weak — a TESS-like spin cannot be excluded.** Exact injection-recovery on J1912's *own* data (each
injected set gets its own scramble test) needs a coherent semi-amplitude of about **A50 ≈ 21 %, A90 ≈ 30 %** for a
FAP ≤ 10⁻³ detection with this fold. The observed 7 ± 5 % spin is far below that threshold, and essentially 0 % of 8 %
or 12 % injections are recovered, so **the fold cannot rule out a 10 %, TESS-like spin.** J1912's own flicker and
orbital modulation — not Gaia's photon noise — set this limit.

**A beat-period line, post hoc and marginal.** The strongest feature at the ephemeris is the **beat** (ω − Ω,
P ≈ 326.584 s) in the mean-flux + orbital-model fold: 0 of 21 000 transit-phase and 0 of 21 000 visit-phase scrambles
exceed it in the narrow ephemeris sub-window (p ≤ 4.8×10⁻⁵). But the fold method that produced it and the extra
scrambles were chosen **after** the first pass, so the honest accounting is **Bonferroni over 32 tests (ephemeris pass)
to 72 tests (all)**, giving **p ≤ 1.5×10⁻³ to 3.4×10⁻³** — marginal, not a detection. That best figure is the most
favourable of several: **at the ephemeris frequency itself, p = 0.003–0.004 (0.12–0.27 after the same Bonferroni); the
amplitude scramble gives p = 0.013; in the full abstract window, p = 0.005–0.009; the declared primary method B gives
0.004–0.009; method A shows a 2×beat sub-window value of 3 of 21 000.** The signal is spread over the span (both halves,
both fields of view agree in phase within 1.7 σ), but the three most influential visits each remove 14–22 % of the
statistic. We report it as a feature to re-test with the full ephemeris, not as a result.

**A ~2 σ ratio tension, unresolved.** Because the absolute TESS and Gaia amplitudes are not directly comparable (the
TESS PDC amplitude carries a crowding correction; SAP is 4.6× lower), the crowding-free comparison is the **beat/spin
amplitude ratio**: **TESS 0.36** against **≈ 2.2 in Gaia G** (mean-flux joint fit, large errors). Fitting the TESS ratio
to the Gaia amplitudes gives χ² ≈ 4.9 for 1 dof — about **2 σ**. The absolute Gaia beat is likewise ~2 σ above the TESS
PDC beat. Possible causes are a band difference, an epoch difference, the winner's curse near the injection A50, and
residual flicker; the tension is **noted, not explained**.

**A field-of-view resonance matters for the null.** 106.5 min (the gap between Gaia's preceding- and
following-field-of-view transits, set by the 106.5° basic angle and the 6-h spin — about 0.44 of J1912's orbit, not a
TESS or half-orbit gap) is **20.01 spin cycles**, so the two field-of-view transits of a visit sample nearly the same
spin phase; their transit
means are anti-correlated (r = −0.52). The transit-phase scramble is therefore **not exchangeable** near the beat
period, and the visit-phase scramble is not exchangeable at some others; the two disagree in both directions. **Every
claim here is required to pass both nulls.**

## 3. Prior art (the internal check flagged this as missing)

- **Pelisoli et al. 2025** (*A targeted search for binary white dwarf pulsars using Gaia and WISE*, arXiv:2505.04693)
  used Gaia and WISE colours and astrometry to **select 56 candidates for ground-based follow-up**; it **did not measure
  spins in Gaia photometry**, and its **one new pulsar is J1912−4410 itself** (a target of this addendum).
- **Roelens et al. 2018** (*Gaia DR2: short-timescale variability processing and analysis*,
  DOI 10.1051/0004-6361/201833357) searched Gaia DR2 photometry for **generic** short-timescale periodic variability
  (not specific to white-dwarf pulsars).
- **arXiv:2404.02201** measured **white-dwarf variability periods from sparsely sampled Gaia DR3 epoch photometry
  alone**, down to 256 s (seven systems under 1000 s) — the closest prior art for finding short white-dwarf periods in
  Gaia epoch data.
- **Wevers et al. 2018** (*The fast transient sky with Gaia*, arXiv:1710.08924) exploited **Gaia per-CCD photometry
  at 4.5-s sampling**.

We found **no published detection of AR Sco's or J1912−4410's pulses in Gaia epoch photometry** (search: local arXiv
metadata, abstracts only, 4 December 2026; Gaia DR4 papers released December 2026 were not read in full). DPAC has
searched Gaia photometry for short-timescale periodic variability since DR2; **we did not check whether AR Sco or
J1912−4410 appear in DPAC's short-timescale products with these periods, so novelty against them is unchecked.** The
contribution here is the two specific, quantified, post-hoc measurements of § 1–2 on the DR4 per-CCD epoch photometry.

## 4. Injections and limits

**AR Sco** limits use the **frozen detection rule** (FAP_bonferroni < 10⁻³, FAP_self with **1000 transit-phase
scrambles** < 10⁻³, no edge, no flag, halves, FoV split), evaluated exactly per injection — no visit-phase scramble.
**J1912** limits use an **exact two-null rule** (each injected set gets 1000 transit-phase **and** 1000 visit-phase
scrambles; detection = none ≥ the injected Z). An earlier J1912 "shifted-threshold" rule was anti-conservative against
the exact test and is **superseded** (its script is shipped below a SUPERSEDED header, J1912 only, for provenance).

| star / host | method | A50 (FAP ≤ 10⁻³) | note |
|---|---|---|---|
| AR Sco sampling, white noise | fundamental window | **2.1 %** | a coherent ~11 % sinusoid would pass easily on white noise … |
| AR Sco's own residual variability | fundamental window | **23.5 %** | … but **fails** against AR Sco's own intra-transit flicker — the § 1 mechanism from the injection side |
| J1912 own data | mean-flux + orbital model | **≈ 21 %** (A90 ≈ 30 %) | so a TESS-like 10 % spin is **not** excluded |
| J1912 white noise (quoted errors) | mean-flux | 0.35 % | `af_flux_error` is a known DR4 issue; the empirical within-transit scatter is ~1.56× larger, so scale these up |

The J1912 white-noise limits assume the quoted per-CCD errors, which the 24 control stars show to be optimistic by a
median factor ~1.56; the scaled limits (e.g. 0.55 % for the mean-flux fold) are in the data files.

## 5. What is robust and what is not

**Robust.**

- The frozen AR Sco control run reproduces exactly; the frozen P8 gate stays NO-GO and the closed nova-photometry fetch
  stage F is not reopened.
- AR Sco's **2×beat at 59.099583 s** is above 1000 scrambles (0 of 1000 reach it) and all 24 nulls by **both** fold
  methods (9.5 and 10.7 scramble SD above the scramble mean) — this survives the eight-window search (Bonferroni
  p ≤ 0.008).
- AR Sco's G-band amplitudes (jackknife): beat 11.4 ± 2.3 %, 2×beat 15.1 ± 1.2 %, 2×spin 9.3 ± 1.1 %; 45 % peak-to-peak
  (fits at the known beat/spin frequencies; in a window search only the 2×beat is significant, beat and 2×spin FAP
  0.015–0.26).
- AR Sco's **Gaia-only spin-down −(4.6 ± 1.1)×10⁻¹⁷ Hz s⁻¹**, agreeing with the published optical values.
- J1912's spin is **not detected** by any method; the injection limits on J1912's own data are from the exact rule.
- The field-of-view-pair resonance and the need for a visit-phase null at the beat period.

**Not robust / limited.**

- Everything is **post hoc**: AR Sco stays "not recovered", J1912 stays "not detected"; no frozen score changes.
- The folds are **narrow searches** with the trials stated, not zero-trial ephemeris folds (the published ephemeris
  epochs/frequencies were not readable offline; for J1912 the Hodge et al. 2026 spin period came from project notes).
- The J1912 **beat line is post hoc and marginal** (Bonferroni p ≤ 1.5×10⁻³ to 3.4×10⁻³) and leans on a few visits.
- The J1912 **beat/spin ratio tension (~2 σ)** is unresolved.
- The white-noise limits assume the quoted Gaia per-CCD errors (optimistic by ~1.56×).
- Literature amplitudes are from paper **abstracts**, in other bands; full texts were not read offline.

## Data and code availability

This bundle ships our **own computed statistics and code only** — no raw Gaia DR4 light curve, no Gaia catalogue value,
no Gaia source identifier (see the licence note in the status box). A machine-readable SHA-256 of every shipped file is
in `files/data/FILES.sha256`. Headline numbers map to shipped files as follows:

| Result | File |
|---|---|
| AR Sco 2×beat 9.5 / 10.7 scramble SD, 0 of 1000 scrambles, all 24 nulls below; amplitudes; beat profile | `files/data/arsco/fold_AR_Sco.json`, `fold_meanflux_AR_Sco.json` |
| AR Sco scramble window-maxima (fundamental + 2×beat) | `files/data/arsco/scrambles_AR_Sco.npz`, `fold_curves_AR_Sco.npz`, `fold_meanflux_curves_AR_Sco.npz` |
| AR Sco spin-down ν̇_beat, P_beat, jackknife errors, binned profile | `files/data/arsco/postcheck.json`, `postcheck_fine2d.json`, `extras.json` |
| Why the fundamental window fails (scramble mechanics) | `files/data/arsco/mechanics.json`, `mechanics_run1.json` |
| AR Sco injection thresholds (H1 2.1 %, H2 23.5 %) | `files/data/arsco/inject.json`, `inject_fine_white.json`, `inject_fine_resid.json` |
| AR Sco frozen-control reproduction (exact) | `files/data/arsco/reproduce_controls.json` |
| V1460 Her / LAMOST J0240+1952 / CTCV J2056−3014 folds (nothing secure) | `files/data/arsco/fold_V1460_Her.json`, `fold_LAMOST_J0240p1952.json`, `fold_CTCV_J2056-3014.json` (+ `fold_curves_*`, `scrambles_*`) |
| J1912 spin non-detection, FAPs, first + ephemeris pass | `files/data/j1912/fold_J1912.json`, `ephem_J1912.json`, `fold_curves_J1912.npz` |
| J1912 beat line, 21 000-scramble p, halves/FoV consistency, influence | `files/data/j1912/extras_J1912.json` |
| J1912 amplitudes, jackknife + scramble errors, TESS ratio tension | `files/data/j1912/jack_J1912.json`, `side_checks_J1912.json` |
| J1912 injection limits (A50 ≈ 21 %; white limits; superseded rule) | `files/data/j1912/inject_J1912_eph.json`, `inject_J1912_abs.json`, `inject_J1912_eph_shiftedrule.json` |

Each `*.log` beside a JSON gives the exact command line (`files/data/arsco/commands.log` collects them for AR Sco).
`files/figs/` holds the three display figures (`arsco/fig_public_fold.png`, `j1912/fig1_fold_windows.png`,
`j1912/fig2_injection.png`) and five supporting figures. `files/code/arsco/` and `files/code/j1912/` hold the analysis
scripts; the J1912 folder re-uses **copies** of the AR Sco `common.py`, `fold.py` and `fold_meanflux.py` (output folder
changed; copied before the AR Sco post-check docstring fixes, so one label in the J1912 copy still reads
2017-04-28 / −4.83e-17 — no computation differs), plus the checker's `jack_arsco_checker.py`. In the code, absolute
paths are replaced by the placeholders `$TESS_ROOT` and
`$ARXIV_PARQUET`; substitute them before running; private scratch-folder names in four J1912 docstrings are replaced by
`<checker scratch>`/`<analyst scratch>`. All code imports the project's frozen `spin.py` / `analyze.py` /
`rule_v2.json` read-only and hash-checks them (these frozen files are **not** shipped here; they are in the published
`sci:sha256:1771138b…` lineage).

**Re-fetch provenance.** The per-CCD AF epoch photometry is the DataLink **RETRIEVAL_TYPE=EPOCH_PHOTOMETRY_CCD**
(RELEASE=Gaia DR4) product, fetched **3 December 2026** as calls **C1a-0043** and **C1b-0044** of the parent record;
the reply and id-list SHA-256 are in the parent's `files/calls_timeline.csv`. The **24 null stars** are the non-control
sources of those two calls (their Gaia source ids are **not shipped**), so reproducing the null comparison needs those
two calls, not a by-name re-fetch.

**Not shipped (by design):** the raw Gaia DR4 per-CCD light curves and any per-epoch flux/time/error arrays (restricted
Gaia DR4 photometry — re-fetch as above); the internal adversarial `CHECK.md` / `RECHECK.md` notes (they quote
out-of-scope, not-yet-published project workstreams and are summarised in the status box instead); and the bulk
arXiv-abstract text dumps (the queries that reproduce them are in `files/code/*/arxiv_query.py`). `fixer_numbers_j1912.py`
and `fixer_numbers_J1912.log` had two out-of-scope blocks (a Gaia DR4 archive-sizing figure and a blind-band
detection-threshold figure, both from a separate workstream) removed for this record; their hashes therefore differ from
the project's run copies. Out-of-scope arXiv ids from the same workstream were likewise removed from the third-pass id
list in `files/code/j1912/arxiv_query.py`, keeping only the short-period white-dwarf reference this record cites. As
restricted values, `orbit_gaia.mean_flux` (AR Sco's absolute mean G flux) was removed from `fold_AR_Sco.json` and
`fold_meanflux_AR_Sco.json`, and `t_first_arch`/`t_last_arch` (each star's first and last Gaia epoch) from the four
`fold_<star>.json`. No other value changed. Those files therefore differ from the run copies, and re-running fold.py
writes the keys back.

## Acknowledgements and third-party sources

- **Gaia / ESA.** "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
  in particular the institutions participating in the Gaia Multilateral Agreement." The epoch photometry analysed here
  is **Gaia DR4**, released under **CC BY-NC 3.0 IGO**; it is not redistributed in this bundle. Gaia mission paper:
  Gaia Collaboration (Prusti et al.) 2016; DR3 summary: Gaia Collaboration (Vallenari et al.) 2023; DR4 papers are
  listed on ESA's Gaia DR4 papers page.
- **TESS / MAST.** The TESS comparison amplitudes and beat/spin ratio come from this project's unpublished S104 control
  files; the published record tess-wdpffi-v1 (`sci:sha256:1adb4730…`) confirms the S104 spin and gives the ~6 % check
  amplitude and the Hodge et al. 2026 ephemeris agreement; the TESS mission is cited via Ricker et al. 2015. "This paper includes data collected with the TESS mission, obtained from the
  MAST data archive at the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is
  provided by the NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy,
  Inc., under NASA contract NAS5–26555."
- **Published ephemerides and pulsed fractions** were read from paper **abstracts** on the local arXiv metadata mirror
  (full texts were not readable offline; the J1912 spin period was taken from the Hodge et al. 2026 full text, and the
  precise Pelisoli et al. 2023 value 319.34903(8) s from that paper, both via project notes): Marsh et al. 2016, Stiller et al. 2018, Pelisoli et al. 2022 and Garnavich et al. 2023 (AR Scorpii);
  Pelisoli et al. 2023, Schwope et al. 2023 and Hodge et al. 2026 (J1912−4410); Potter & Buckley 2018 and Gaibor et al.
  2020 (AR Sco spin-down history). Prior art: Roelens et al. 2018 (Gaia DR2 short-timescale variability), Pelisoli et al.
  2025 (Gaia+WISE candidate selection), arXiv:2404.02201 (white-dwarf periods from Gaia DR3 epoch photometry) and
  Wevers et al. 2018 (Gaia per-CCD at 4.5-s sampling).

## Use of AI

AI agents (Claude Code) did all of the analysis, the adversarial checks and this write-up. For **J1912** an automated
checker re-ran every script with **0 numeric differences** (verdict SOUND WITH FIXES) and a re-checker confirmed the
fixes. For **AR Sco** the checker re-ran the reproduction, both folds and part of the extra scrambles — deterministic
outputs identical, method-B scramble FAPs differing slightly with the seed (e.g. beat 0.016 vs 0.015) — and checked the
mechanics and injection runs by reading, not re-running; the re-checker's one must-fix (a figure axis label) was then corrected. The
checker and re-checker were **separate sessions of the same model** as the analyst, so this is not independent in the way
external review is. The fixes (amplitude errors from jackknife rather than white scaling, the spin-down value, the
null-amplitude corrections, the crowding-free ratio comparison, the superseded injection rule, and the missing prior
art) are incorporated above. The
bundling, licence/privacy scrub and this README were done on **claude-opus-4-8** (7 December 2026). **No person reviewed
the analysis or this record before publication.** It is published through the project's SCI hub under the owner's
standing authorization. See `files/sciscape/agents.json` for the per-role tool/model record.
