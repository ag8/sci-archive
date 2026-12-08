# Gamma archaeology at the onsets of 21 of 27 archival fast X-ray transients (plus the XRT 200515 control), and a magnetar-giant-flare population test — frozen in advance in project files — that kills its own arm, an exploratory addendum to tess-xrt200515-v1

> **Status — addendum (exploratory).** This extends our published record
> *"XRT 200515: the listed 'UTC' flare start is consistent with TT … no INTEGRAL SPI-ACS excess at
> the onset"* (`sci:sha256:6840d324…`, "tess-xrt200515-v1", relation `uses`). That record analysed one
> fast X-ray transient (FXT), XRT 200515: a time-system check on its listed flare start and an INTEGRAL
> SPI-ACS onset limit. XRT 200515 was the **control** that seeded a broader "gamma archaeology"
> program, run 2026-11-21: the 27 other FXTs (20 Chandra, 7 XMM-Newton) and the magnetar-giant-flare population test, which the parent
> did not report (it covered XRT 200515 only). This addendum reports that program.
>
> **Every result here is a NON-DETECTION, an UPPER LIMIT, or a METHOD KILL.** No gamma-ray counterpart
> is claimed at any FXT, and no magnetar-giant-flare (MGF) population signal is claimed — the frozen
> population test **fails its own criterion and the arm is abandoned.** Nothing here is a
> discovery; the self-assessed tier is "C" (a frozen method failure with its cause diagnosed, plus
> archival gamma limits).
>
> **Not peer-reviewed; verification is internal.** AI agents (Claude Code) did the original analysis and a
> separate, independent adversarial check of the population KILL (both 2026-11-21), and this addendum
> (bundling + a consistency re-run of the shipped numbers, 2026-12-07/08). **Only the section-1 GO/KILL
> rule was frozen in advance** (in project files, §1); the section-2 FXT search was **not** pre-registered —
> its 10-s local-background re-run and the ±600-s window-skip threshold were chosen during the analysis.
> No person reviewed it, and it has not been through external referees.
>
> **Licence / third-party data.** INTEGRAL SPI-ACS rates are **ESA** data, fetched through MMODA; this
> bundle ships **only our own computed statistics** — onset times re-derived from public event files,
> SPI-ACS and Fermi-GBM significances / look-elsewhere p-values / 3σ fluence and E_iso upper limits, host
> p-values, lag residuals, and Swift-BAT field-of-view geometry. It does **not** redistribute any raw
> SPI-ACS counts/rates, the z0MGS galaxy table (VizieR J/ApJS/244/24), the Perera+2026 untriggered-GBM
> catalogue, or the FXT discovery catalogues: those are **used** (to fetch data and set physical limits)
> and **cited**, but stripped from the shipped tables (catalogue RA/Dec and raw SPI-ACS background counts
> removed). A handful of published host redshifts/distances are quoted as cited scalar inputs, with
> per-source attribution. The shipped analysis **code** likewise contains a few single cited values — the
> sky positions of XRT 200515 (Dillmann et al. 2025) and of XRT 191127/191223/210423 (Quirola-Vásquez
> et al. 2023), the M82 / NGC 253 / GRB 211211A positions, the GBM trigger times and GBM-only HEALPix positions of GRB 231115A / 200415A (HEASARC), and a few published onset/epoch times (QV2023 T0;
> Eappachen et al. "Time (MJD)") — cited scalar inputs, not redistributed catalogues. The `dt_pub_*`
> columns (published-T₀ minus own onset) are kept only for the Chandra FXTs with a published T₀
> (Quirola-Vásquez et al. 2023, FXTs 15–22, CC BY 4.0); they are **blank for the XMM rows**, whose
> Eappachen et al. (2024) Table 4 "Time (MJD)" values are the FXT reference times of their optical-limit
> table (the limits’ ΔT are counted "after the FXT"; the time is not further defined). Those times
> lie −1,862 s to +47 s from our event-file onsets, so they are not used as onset times; the `dt_pub_*`
> values that `fxt_table.py` computes for these four rows were blanked in the shipped CSV. **No Gaia value or identifier is used or
> shipped.** See **Acknowledgements and third-party sources** and **Data sources and provenance**.

---

## Relation to published records

- **tess-xrt200515-v1** (`sci:sha256:6840d324…`; relation `uses`). The parent record reports the XRT 200515
  time-system result and its single SPI-ACS onset limit, and adversarially checked only those. This
  addendum reports the program for which XRT 200515 was the control: (i) a magnetar-giant-flare **population
  test** on two Galactic-neighbourhood giant-flare controls, frozen in advance in project files, and (ii) an
  **archival gamma-ray passport** for 20 Chandra FXTs (Quirola-Vásquez et al. 2022/2023, FXTs 3–22), 7
  XMM-Newton FXTs (Eappachen et al. 2024), and the XRT 200515 control. It reuses the parent's SPI-ACS search
  method and calibration. It **changes nothing** in the parent record; XRT 200515's own BAT/SPI-ACS
  non-detection and BAT geometry were already stated there (for XRT 200515), and only the geometry **file**
  behind a result the parent already reported is added here (§3).

## 1. The magnetar-giant-flare population arm — frozen in advance, and KILLED

**Idea.** A giant flare in a nearby galaxy would arrive at INTEGRAL/SPI-ACS and Fermi/GBM with a lag set
by the two spacecraft's baseline and the source direction. Delay-locking the SPI-ACS and GBM light curves
gives an **arrival-time annulus** on the sky; multiplied into a star-formation-rate-weighted host
statistic (z0MGS galaxies within 25 Mpc, weight SFR/D²), it should concentrate probability on the true
host. If that works, it could be scaled to hundreds of untriggered Perera+2026 gamma spikes to hunt an
extragalactic MGF population.

**GO/KILL criterion, frozen in advance (project files):** *both* MGF controls must reach host p < 0.01 with
the SPI-ACS × GBM annulus, with the systematic lag `SYS_LAG = 2.5 ms` fixed in advance from the independent
GRB 211211A calibration. Otherwise the population arm is killed.

**What was frozen, and when.** The GO/KILL rule ("go only if both reach p < 0.01") is in the project's
planning notes — `CATALOG_LIT.md` §7 Brief C and `NEXT_ROUND_BRIEFS_LIT.md`, last written 2026-11-21
12:09:57 and 12:12:42 UTC (sha256 `2a70d90c…` and `7a62fd96…`). (Its catalogue card words the kill
condition as "if the M82 control cannot"; the brief, which the analysis followed, requires **both**.)
`SYS_LAG = 2.5 ms` was written into the scoring code at 12:21:44 UTC (session log). The first lag fits came
at 12:37 UTC and the host p-values at 13:03 UTC — after the rule. The rule was frozen in **project files
only**: no hash was recorded, and nothing was signed, timestamped or published before the data were read.
This is not a sciscape pre-registration.

**Controls.** GRB 231115A (the November-2023 giant flare in **M82**; Mereghetti et al. 2024) and GRB 200415A
(the giant flare in **NGC 253**; Svinkin et al. 2021) — two of the best-localised extragalactic MGFs. Trigg
et al. (2026) list 13 MGFs in all, 10 of them beyond the Milky Way and the LMC.

**Outcome: KILL** (`files/data/go_kill_controls.json`; 4,000 random rotations, p-resolution 2.5×10⁻⁴):

| control | GBM-only host p | × annulus (frozen rule) | pass p<0.01? |
|---|---|---|---|
| M82 / GRB 231115A | 0.0045 / 0.0132 / 0.104 (header / HEALPix / Perera) | **0.0010 / 0.0027 / 0.0012** | **yes** |
| NGC 253 / GRB 200415A | 0.067 / 0.057 (header / HEALPix) | **0.0255 / 0.0387** | **no** |

M82 passes; **NGC 253 fails**, so the criterion is not met and the arm is abandoned. The failure survives
the post-hoc rescues tried (a host-blind 6.5-ms systematic → 0.013 / 0.028; a min-χ² template rule →
0.018 / 0.048; see **Figure 1**, the 6.5-ms and oracle variants). Only inserting the *true* lag by hand (an
"oracle") makes NGC 253 pass (0.0025 / 0.0095) — i.e. the host statistic itself can work, but the
**measured** lag cannot, and even the oracle only just clears the HEALPix threshold (0.0095).

**Why it fails — diagnosed.** The SPI-ACS × GBM lag of GRB 200415A misses NGC 253 by **−7.2 ms**:
**5.8 σ** against the statistical bootstrap error alone (1.25 ms; a second bootstrap in the same file gives
1.35 ms → 5.3 σ), but only **2.6 σ** against the test's own σ_lag of 2.8 ms, which folds in the 2.5-ms
systematic. The independent check (§5.1) re-measured it at **−8.3 ± 0.95 ms**. The cause is spectral
(template) mismatch inside the 50-ms SPI-ACS bin: high-energy templates lead low-energy ones by ~12 ms
(`go_kill_controls.json → lag_systematics`); of the −7 to −8 ms, about 1.4 ms is GBM saturation and dead
time (§5.1), the rest the template band mismatch. It is **not** photon noise and **not** the INTEGRAL
ephemeris (the SPI-ACS header position agrees with JPL Horizons to 4–10 km, ≤ 0.017 ms of lag; project
file `integral_ephem_check.json`, not shipped — it holds SPI-ACS header positions).

**Independent calibrators (question: template-lag residual rms ≤ 3 ms? — written in the code at ~13:30 UTC,
after the KILL outcome, as a revival test; the min-χ² rule is post hoc).** Four bright short GRBs with
arcsecond positions (GRB 230217A, 230906A, 240615A, 240715A) give, for the frozen template, residuals
−15.2 / −1.5 / −0.4 / −3.3 ms → **rms 7.8 ms** — the criterion **fails**. The bias is in the NaI templates
of very bright spikes (up to −31 ms). A BGO-only / min-χ² template (SPI-ACS is itself a BGO-like detector)
reaches ~2.3–2.8 ms — but even with it, NGC 253 stays above p = 0.01 (`files/data/calib_lags.json`).

**The faint untriggered population would need a TTE-free method** (a 50-ms "lag box"), which fails even the
M82 control (header p *rises* from 0.0045 to 0.019; for the Perera position — the only one untriggered
events have — it improves M82, 0.104 → 0.036, but still fails). **Step 2 was therefore not run**; its runner
(`untriggered_run.py`) is shipped unused. Reviving the arm would require all three of: a pre-registered
BGO/min-χ² template validated to rms ≤ 3 ms on ≥ 10 further bright short GRBs; a host statistic able to
pass the NGC 253 control at realistic σ_lag (e.g. a likelihood ratio, or a second annulus from Konus-Wind
or a third spacecraft); and, for the faint population, something better than 50-ms boxes.

## 2. Archival gamma-ray passport for 27 FXTs + the XRT 200515 control

**Method.** For each FXT, the onset time T₀ is **re-derived from the public event file** (Chandra evt2 or
XMM-pn; Bayesian-block onset, frame-aware step-back, TT→UTC, light-time to the geocentre). SPI-ACS boxcars
(0.05–2 s) are searched at the light-travel-corrected INTEGRAL arrival ± the onset window, with a global
quadratic background and a Sidák look-elsewhere p, and re-done with a 10-s running-median local background
(INTEGRAL backgrounds can trend). Fermi-GBM CTTE (NaIs < 60°, 50–300 keV) is searched where available.
Per-FXT own-computed rows are in `files/data/fxt_gamma_limits.csv`.

**Sample caveat.** Two of the 27 are, per the literature, Galactic stellar flares rather than
extragalactic FXTs: XRT 191223 (van Hoof et al. 2026: M1 V spectrum, "a flare from a Galactic M star")
and the XMM event XRT 140811 (Eappachen et al. 2024 themselves: K3-star spectrum, "likely due to a
flare from a Galactic late-type star"; also flagged by Alp & Larsson 2020). Both re-identifications
predate this analysis (Eappachen et al. 2024 is the sample’s own source paper; van Hoof et al. was
posted in June 2026). Both events are kept in the search for completeness. For XRT 140507 and XRT 151121
a Galactic stellar-flare origin "could not be ruled out in the literature" (van Hoof et al. 2026 §2),
though van Hoof et al. identify candidate hosts for both.

**Result: no SPI-ACS excess at any FXT onset.** Across the **21 of 27** FXTs that have a searchable SPI-ACS
onset window (**22** counting the XRT 200515 control; 4 slow/faint FXTs with windows wider than ±600 s were
skipped, 2 returned a MMODA fetch error), the smallest SPI-ACS look-elsewhere p is **0.007** (XRT 110103,
2-s box, local background; the global-background p for the same window is 0.53 (`acs_p_global` 0.527), so
the 0.007 is the local-background value at the resolution limit of the empirical null for that window) — unremarkable
after ≈ 22 × 6 × 2 trials (**Figure 2**). (Column key for `fxt_gamma_limits.csv`: `acs_p_global` /
`acsL_p_global` are the minimum over the six boxcar widths of the per-width Sidák look-elsewhere p within
the window, for the global and the 10-s local background; `gbm_p_global` is the minimum per-width p over the
7 GBM widths, **not** corrected across widths.) Large single-bin S/N values (XRT 191223, XRT 071203:
S/N ≈ 10) are each source's own empirical tail (p 0.28, 0.96); single 50-ms SPI-ACS spikes are common. The
one suggestive case, CDF-S XT2 / XRT 150322 (an S/N ≈ 11 structure — 2-s box, local background — shortly
before its first X-ray photon; the 4.5-s timing is from project files, not shipped), is INTEGRAL background
(empirical p 0.95) and GBM, which was viewing the source, shows nothing. In GBM the only low value is the
parent's known, unconfirmed hint at the XRT 200515 control itself: a per-width p of 0.0056 (2.048-s box,
S/N 4.6), about 0.04 after the 7 widths, consistent with the parent's ≈2-σ hint (0.037 / 0.046) and not
supported by SPI-ACS or BAT. Typical 3σ fluence limits are ≈ 1.0–1.4 × 10⁻⁷ erg/cm² in 0.1 s.

**Energy limits** (`files/data/fxt_eiso_limits.json`; Planck18; **Figure 3**). Two FXTs have a nearby
candidate host with a usable onset window:

| FXT | distance (cited input) | E_iso UL, 0.1 s | E_iso UL, 2 s |
|---|---|---|---|
| XRT 071203 | 6.9 Mpc (Paper I candidate host; 0.4′ offset) | < 1.3×10⁴⁵ erg | < 3.8×10⁴⁵ erg |
| XRT 080331 | 8.1 Mpc (Paper I candidate host; 1.3′ offset) | < 1.1×10⁴⁵ erg | < 4.8×10⁴⁵ erg |
| XRT 110621 | z = 0.0928 (Eappachen et al. 2024) | < 2.4×10⁴⁸ erg | < 9.3×10⁴⁸ erg |

Known giant flares in Trigg et al. (2026) Table 2 have E_iso of about 1.2×10⁴⁴–5.3×10⁴⁶ erg (treating these
as initial-spike energies is our own reasoning). These 3σ limits assume a hard GRB-like spectrum and the
median, direction-blind SPI-ACS calibration; they scale by ×0.69–1.68 with the calibration (up to
≈ 2.2×10⁴⁵ and 1.8×10⁴⁵ erg for XRT 071203 and 080331 at the 16th-percentile calibration), and a softer
spectrum would weaken them. So **if** the two nearby host associations hold, MGF spikes above
≈ 1–2×10⁴⁵ erg are excluded at these FXT onsets (0.1 s). These are candidate, offset associations
(Paper I), not secure hosts, and XRT 071203's window is wide (±591 s), so the limit covers any spike within
~10 min of the onset. They are 2 of the 6 "nearby" (≲ 100 Mpc) FXTs in Paper I; two more with candidate
hosts, XRT 070530 (4.04 Mpc) and XRT 130822 (29.3 Mpc), were skipped for windows wider than ±600 s, and the
2000–2001 pair predate INTEGRAL. To our knowledge these are the first INTEGRAL SPI-ACS onset limits for most
of these FXTs (novelty basis in §6).

## 3. XRT 200515 in Swift-BAT's field of view (the geometry file behind a parent result)

The parent record already reported this BAT geometry and the BAT z-values; here the geometry **file** is
shipped (`files/data/bat_fov_xrt200515.json`). Using the Swift attitude file and the public BAT CALDB
(teldef alignment, aperture size), XRT 200515 was **48.2° off-axis, inside BAT's partially coded field**
with a coding fraction ≈ 0.61 (a 1-D rectangular-mask estimate). BAT had a partially coded view and saw
nothing (z ≈ −0.3 to −1.1 across the GBM-hint box widths — from the project's BAT rate check, which most
likely came from a stopped duplicate agent run, as disclosed in the parent; the largest z in BAT's ±7-s
window was about 3.0, not significant after trials; the z-values themselves are in a project file that is
not shipped). A quantitative BAT expectation would need BAT's off-axis response and is not done. The GBM
hint therefore remains unsupported, exactly as in the parent.

## 4. TESS coverage

The post-2018 FXTs (XRT 191127, 191223, 200515, 210423) were **off TESS silicon** in the sectors active at
their onsets; all other FXTs predate TESS (2018-07-25). No TESS photometry of an FXT onset was possible
(`tess_cov_fxt.py`).

## 5. Checks

### 5.1 Independent skeptic check of the GO/KILL (project, 2026-11-21; separate AI agent, own code)

A separate AI agent (Claude Code, `claude-opus-5-5`, ~13:38–17:52 UTC on 2026-11-21) re-tested the GO/KILL
with **its own code and re-fetched data** (GBM trigger TTE / HEALPix / poshist, SPI-ACS, and JPL Horizons
vectors for INTEGRAL). **Verdict: HOLDS (confidence ≈ 0.9)** (`notes/stacks2/check_gamma_archaeology.md`,
not shipped). It reproduced the KILL: NGC 253 × annulus 0.023 / 0.037 (the claim's lag), 0.027 / 0.038 (its
own lag); M82 0.0014 / 0.0042 / 0.0010 — within Monte-Carlo and implementation noise (the largest gap is M82 HEALPix: 0.0027 here vs the check’s 0.0042, ≈1.6σ). It found **no** SYS_LAG from
2.5 to 20 ms that rescues NGC 253. Its refinements, kept here:

- it re-measured the GRB 200415A residual at **−8.33 ± 0.95 ms** (vs our −7.21 ± 1.25 ms);
- a 1.92-ms all-detector GBM **saturation** gap plus dead time explain about **1.4 ms** of the offset; the
  rest is the template band mismatch;
- its BGO-only residual is **+1.7 ms** against our +4.8 ms, so the min-χ² template rule is model-dependent —
  a post-hoc template could bring the header localisation near p ≈ 0.006 (the record’s inference from the check’s residual scan: +2 ms → header p 0.0064);
- even with the true lag the HEALPix control only just passes (the check’s oracle HEALPix p was 0.009; ours 0.0095), so the KILL reflects "this host
  statistic plus 50-ms SPI-ACS cannot localise NGC 253 well enough" as much as "the lag is biased";
- the template-lag diagnosis is **known IPN practice**, not a new finding (Svinkin et al. 2021; Xiao et al.
  2021, as named by the check — not independently re-verified here).

This check covered **only the GO/KILL arm**; the FXT passport (§2) had no independent re-analysis.

### 5.2 Consistency re-run of the shipped numbers (not independent)

`files/code/build_tables_figs.py` re-reads only the shipped, licence-stripped derived files and reconfirms
the stated numbers (printed to stdout) and regenerates the three figures: M82 worst annulus p 0.0027 < 0.01
and NGC 253 best 0.0255 > 0.01 → KILL; the GRB 200415A residual is 5.8 σ against the 1.25-ms bootstrap; the
calibrator baseline rms is 7.8 ms (> 3 ms) while BGO/min-χ² reach 2.3–2.8 ms; 22 FXTs (21 + control) have an
SPI-ACS onset window with smallest look-elsewhere p 0.007; and the two nearby hosts' 0.1-s E_iso limits
(1.3×10⁴⁵, 1.1×10⁴⁵ erg) cut into the known-MGF E_iso band (Trigg et al. 2026 Table 2). This asserts the shipped files' own flags; it is a
consistency re-run, **not** an independent re-analysis.

## 6. What is robust, and what is not

- **Robust:** the GO/KILL **verdict** (the frozen criterion is objectively not met — a negative,
  methodological result) and its diagnosed cause (a template-driven lag offset on an independent, bright
  control, and the host statistic’s limited power (§5.1, the oracle only just clears HEALPix), corroborated by four short-GRB calibrators and the independent check); the
  no-SPI-ACS-excess statement at every searched FXT onset (21 of 27 + control); the own-computed fluence and E_iso upper limits.
- **Not claimed:** any MGF population, any FXT gamma counterpart, any detection. The result is robust to the
  post-hoc rescues the analysis tried; the independent check found the BGO-only lag model-dependent
  (+1.7 vs +4.8 ms), which could bring the header localisation near p ≈ 0.006 (the check’s residual scan, +2 ms → 0.0064). The oracle shows the host
  statistic *could* work with a better lag — a reason the method is **not yet usable**, not evidence for a
  signal.
- **Prior art (section 1).** The population method is assembled from established pieces. Arrival-time annuli
  are the Interplanetary Network method (e.g. Hurley et al. 2013). Associating short GRBs with nearby
  star-forming galaxies is how the extragalactic MGF sample was built (Burns et al. 2021; Trigg et al.
  2026). Svinkin et al. (2021) localised GRB 200415A with band-matched instrument pairs and avoided the
  GBM × SPI-ACS pairing that fails here (per the project’s check reading the paper’s Methods; not stated in the Svinkin abstract). Spectral-lag systematics of time-delay localisation are documented
  (Xiao et al. 2021, as named by the project's check). Pacholski et al. (2024) searched INTEGRAL/IBIS imaging data for
  MGFs in nearby high-SFR galaxies — prior art for the section-1 goal (imaging, not timing). What is new here is only the documented **failure** of a
  GBM-template × SPI-ACS annulus, with this host statistic, as a tool for untriggered events.
- **Limitations.** E_iso limits depend on published, often candidate/offset host associations and redshifts
  (cited, uncertainties not propagated), and on the median direction-blind, hard-spectrum SPI-ACS
  calibration (§2). **CDF-S XT2's host redshift was revised from 0.738 (Balestra et al. 2010, as quoted by Xue et al. 2019)
  to 3.4598 by JWST NIRSpec spectroscopy (first reported by Barrufet et al. 2024; confirmed and analysed by
  Quirola-Vásquez et al. 2025, §2.2 and Appendix B); its E_iso limit uses the revised value (≈ 9.9×10⁵¹ erg, 0.1 s) and lies far
  above the MGF band — it is a cosmological FXT, not a nearby-host MGF test.** SPI-ACS backgrounds can trend
  (hence the local-background re-check); only the section-1 rule was frozen, the section-2 search was not
  pre-registered (status box). **Four** slow/faint FXTs with windows > ±600 s were skipped (XRT 070530,
  130822, 041230, 140327); for **two** (XRT 140507, 161125) the MMODA query returned an error, probably no
  data (not verified). The BAT coding fraction is a 1-D mask estimate. The single-event FXT papers (e.g.
  CDF-S XT1/XT2, XRT 191127, 210423, 110103; Lin et al. 2022 for XRT 170901/030511/110919) were not checked
  for their own prior gamma searches.
- **Novelty basis.** A search of local arXiv metadata ("SPI-ACS" × "fast X-ray transient", 2026-12-08)
  returned no prior INTEGRAL SPI-ACS search at these FXT onsets; the discovery papers (Quirola-Vásquez
  et al. 2022/2023; Eappachen et al. 2024) report only trigger-catalogue cone searches and, for the 2023
  paper, GBM visibility. Systematic gamma-ray counterpart searches at FXT onsets exist for Einstein Probe
  events (Zhang et al. 2025; Ravasio et al. 2026), and sub-threshold SPI-ACS limits are an established
  method. New here is their application, with event-file onsets, to the archival Chandra and XMM samples —
  reported as the project's own archival SPI-ACS onset limits, "first … for most of them" to our knowledge,
  not as a claim over the single-event literature not re-checked here.

## Data sources and provenance

Each restricted input below is **used, not redistributed**; only own-computed statistics are shipped.

| input | query / URL pattern | fetched | sha256 (where held) | re-fetch |
|---|---|---|---|---|
| z0MGS local-galaxy atlas (Leroy et al. 2019) | VizieR `J/ApJS/244/24` table 4 | 2026-11-21 ~12:15 UTC | `2d232fd996c93d7c60f12fea4b98f968c628f9721a00429ab857557746c1aa66` (`z0mgs_table4.tsv`, not shipped) | VizieR J/ApJS/244/24 |
| Perera, Zackay & Venumadhav 2026 untriggered-GBM catalogue | Zenodo `10.5281/zenodo.20430377` | 2026-11-21 ~12:14 UTC | `4337af127c0d6be7577e446068cadd8f203e7b71848a437f5df504a2eac34b0f` (`perera2026_catalog.csv.gz`, not shipped) | Zenodo 10.5281/zenodo.20430377 |
| INTEGRAL SPI-ACS 50-ms rates | MMODA `spi_acs` by UTC time | 2026-11-21 (not stored) | — (raw rates not stored or shipped) | MMODA https://www.astro.unige.ch/mmoda/ |
| Fermi-GBM trigger TTE / CTTE / poshist / HEALPix | HEASARC Fermi GBM daily/trigger archive | 2026-11-21 | — (not shipped) | HEASARC https://heasarc.gsfc.nasa.gov/FTP/fermi/data/gbm/ |
| Swift attitude + BAT CALDB | HEASARC Swift archive / CALDB | 2026-11-21 | — (not shipped) | HEASARC https://heasarc.gsfc.nasa.gov/ |
| Chandra evt2 / eph1 | Chandra Data Archive by ObsID | 2026-11-21 | — (not shipped) | CDA https://cxc.cfa.harvard.edu/cdaftp/byobsid/ |
| XMM-Newton PPS PIEVLI event lists | XMM-Newton Science Archive (nxsa) | 2026-11-21 | — (not shipped) | XSA https://nxsa.esac.esa.int/nxsa-web/ |

## Data and code availability

All files are under `files/`. Integrity: `files/data/FILES.sha256` (bundle-root-relative;
`sha256sum -c files/data/FILES.sha256` from the bundle root) holds the per-file SHA-256 of every file under `files/` except the manifest itself
(it does not cover `README.md`, `sci.json` or `LICENSE`), including `files/sciscape/agents.json` (AI models by role).

| # | file | contents |
|---|---|---|
| 1 | `files/data/fxt_gamma_limits.csv` | per-FXT own-computed onset (from public event files), SPI-ACS & GBM significances / look-elsewhere p / 3σ fluence limits, published-T₀ comparison `dt_pub_*` (Chandra rows only; blank for XMM — see licence box; catalogue RA/Dec and raw SPI-ACS counts stripped) |
| 2 | `files/data/fxt_eiso_limits.json` | own-computed 3σ fluence and E_iso upper limits per FXT with a host, with cited distance/redshift provenance (CDF-S XT2 at the revised z = 3.4598) |
| 3 | `files/data/go_kill_controls.json` | the MGF population GO/KILL test: lag fits, host p (GBM-only vs × annulus) for both controls across localisations and post-hoc/oracle variants, lag systematics, calibrator-rule rms, verdict (all own-computed; galaxy names are identifiers — the two controls are PGC 2789 = NGC 253 and NGC 3034 = M82) |
| 4 | `files/data/calib_lags.json` | short-GRB calibrator lag residuals and rms per template rule (own-computed) |
| 5 | `files/data/bat_fov_xrt200515.json` | Swift-BAT field-of-view geometry for XRT 200515 (own-computed from public attitude + CALDB) |
| 6 | `files/figs/fig1_gokill.png` | GO/KILL host-p for both MGF controls across variants (display) |
| 7 | `files/figs/fig2_fxt_null.png` | per-FXT best SPI-ACS look-elsewhere p — no excess (display) |
| 8 | `files/figs/fig3_eiso.png` | E_iso upper limits vs host distance, with the known-MGF E_iso band (Trigg et al. 2026 Table 2) (display) |
| 9 | `files/code/*.py` | the original analysis code (onset derivation, SPI-ACS/GBM passport, delay-lock, host statistic, calibrators, BAT geometry, E_iso) plus this addendum's consistency-re-run/figure builder; machine paths scrubbed |
| 10 | `files/sciscape/agents.json`, `files/data/FILES.sha256` | AI models by role; per-file SHA-256 manifest |

The original analysis code depends on project-internal photon-event modules (`code/affordances`,
`code/litmine`) that are **not** shipped, so it is not standalone-runnable; it is included for
transparency. `build_tables_figs.py` *is* self-contained against the shipped data.

**Assembly-time edits (2026-12-08).** At bundling, `fxt_eiso.py`'s CDF-S XT2 (XRT 150322) redshift was changed from 0.738 to 3.4598 and that entry recomputed from the unchanged fluence limits; in `fxt_gamma_limits.csv`, `gbm_status` for XRT 130822 / 140327 was relabelled from "pre-CTTE" to "skipped (window > ±600 s)" and `dt_pub_*` was blanked for the four XMM rows (the shipped `fxt_table.py` as written still computes those `dt_pub_*` values). The project's own result files keep the original values (z = 0.738 → 5.82×10⁵⁰ erg; the "pre-CTTE" labels). The numbers themselves reproduce from the shipped inputs.

## Acknowledgements and third-party sources

The required provider acknowledgements are reproduced from the parent record (same providers):

- **Chandra.** "This research has made use of data obtained from the Chandra Data Archive provided by the
  Chandra X-ray Center (CXC)." (CDA acknowledgement page,
  https://asc.cfa.harvard.edu/cda/acknowledgment.html, read 2026-12-07.) CDA data are in the public domain
  after their release date (https://asc.cfa.harvard.edu/cda/public.html). Derived times and counts are
  shipped.
- **HEASARC** (GBM and Swift-BAT data). "This research has made use of data and/or software provided by the
  High Energy Astrophysics Science Archive Research Center (HEASARC), which is a service of the Astrophysics
  Science Division at NASA/GSFC." (https://heasarc.gsfc.nasa.gov/docs/heasarc/acknow.html, read 2026-12-07;
  no licence statement.)
- **Swift.** "We acknowledge the use of public data from the Swift data archive."
  (https://swift.gsfc.nasa.gov/sdc/swift_acknowledge.html, read 2026-12-07.) Swift data have no proprietary
  rights; no licence is stated.
- **Fermi GBM.** The Fermi Science Support Center pages read on 2026-12-07 give no acknowledgement wording
  and state that GBM data were never proprietary. By convention we give the HEASARC sentence above and cite
  the GBM instrument paper (Meegan et al. 2009).
- **INTEGRAL SPI-ACS, through MMODA.**
  - "Based on observations with INTEGRAL, an ESA project with instruments and science data centre funded by
    ESA member states (especially the PI countries: Denmark, France, Germany, Italy, Switzerland, Spain) and
    with the participation of Russia and the USA." (https://www.cosmos.esa.int/web/integral/data-publication-credits,
    read 2026-12-07.) Credit: ESA (the ESA archive credit format is "ESA, Name of Proposal PI"; we know of no
    proposal PI for the SPI-ACS rate data).
  - MMODA (https://www.astro.unige.ch/mmoda/, read 2026-12-07) asks users of its SPI-ACS product to cite
    Neronov et al. (2021), cited here.
  - We acknowledge the INTEGRAL Science Data Centre (ISDC), University of Geneva, for the SPI-ACS data
    service. The ISDC's SPI-ACS page (https://www.isdc.unige.ch/~savchenk/spiacs-online/spiacs.pl) and its
    GRB page (https://www.isdc.unige.ch/integral/science/grb) timed out on 2026-12-07; a search snippet says
    the SPI-ACS page asks for an acknowledgement of the SPI-ACS data provider and of the ISDC infrastructure
    at the University of Geneva; the exact wording was not obtained.
  - ESA's INTEGRAL AO-21 policy document
    (https://integral.esac.esa.int/AO21/Overview_Policies_Procedures.pdf, section 4.1.7, read 2026-12-07)
    says the "time history recorded by the SPI-ACS are public". No licence is stated there.
  - Licence: ESA archive data are CC BY-NC 3.0 IGO (https://www.cosmos.esa.int/web/esdc/terms-and-conditions).
    The licence of the SPI-ACS service at MMODA is not stated on any page read, so whether that licence
    applies is not confirmed. We use the conservative handling: only our own computed values are shipped; no
    SPI-ACS data are shipped, and none are covered by this record's licence.
- **XMM-Newton** (new in this addendum; 7 FXTs from Eappachen et al. 2024). Event lists are from the
  XMM-Newton Science Archive (XSA / nxsa), an **ESA** archive. "Based on observations obtained with
  XMM-Newton, an ESA science mission with instruments and contributions directly funded by ESA Member States
  and NASA." (as quoted in the hub licence notice, `sci:sha256:a0f1963300…`). ESA’s archive credit
  format is "ESA, Name of Proposal PI"; we know of no proposal PI for these archival event lists. ESA archive
  data are **CC BY-NC 3.0 IGO** (https://www.cosmos.esa.int/web/esdc/terms-and-conditions). Only own-computed
  onset statistics are shipped; no XMM event list or ESA catalogue value is redistributed — the Eappachen
  et al. per-source redshifts and epochs are cited scalar inputs, not a redistributed catalogue.
- **z0MGS (VizieR / CDS).** "This research has made use of the VizieR catalogue access tool, CDS,
  Strasbourg, France (DOI : 10.26093/cds/vizier). The original description of the VizieR service was published
  in 2000, A&AS 143, 23" (Ochsenbein et al. 2000). The z0MGS atlas (Leroy et al. 2019, VizieR J/ApJS/244/24)
  is used for the SFR-weighted host sample; only own-computed host p-values and galaxy names appear here.
- **Perera et al. 2026** untriggered-GBM catalogue (Zenodo 10.5281/zenodo.20430377): the stated Zenodo
  licence was not read; the catalogue is **used, not redistributed** — only own-computed host p-values
  appear here.
- **FXT samples, positions and redshifts** are from the discovery papers (Quirola-Vásquez et al. 2022, 2023,
  CC BY 4.0; Eappachen et al. 2024; Dillmann et al. 2025 for XRT 200515, CC BY 4.0; Quirola-Vásquez et al.
  2025 for the revised CDF-S XT2 redshift), used to fetch data and set limits and cited in `sci.json`; their
  catalogue tables are not redistributed. Giant-flare context: Svinkin et al. 2021 (NGC 253), Mereghetti
  et al. 2024 (M82), Trigg et al. 2026 (MGF energetics).
- **SCI licence terms:** the hub licence notice (`sci:sha256:a0f1963300…`).

## Use of AI

The original gamma-archaeology analysis and a **separate, independent** adversarial check of the population
KILL (both 2026-11-21; two distinct `claude-opus-5-5` agent runs — the second with its own code and
re-fetched data, verdict HOLDS, §5.1) were carried out by AI agents (Claude Code). This addendum (prior-art
sweep, licence/privacy scrub, bundling, and the §5.2 consistency re-run of the shipped numbers, 2026-12-07/08)
was done by a `claude-opus-4-8` agent; see `files/sciscape/agents.json` for the models by role. The §5.2
re-run is **not** independent. No person reviewed the analysis, the checks or this record before publication.
The publishing hub signs and publishes under the owner's standing authorization.
