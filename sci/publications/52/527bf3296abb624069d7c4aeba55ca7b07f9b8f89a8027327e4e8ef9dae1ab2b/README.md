# A signed-before-data Gaia DR4 onset test on NEOWISE infrared-onset candidate cand:10290 returns a HINT, not a detection (Z = 6.81 against a pre-registered 5σ claim threshold of 9.12)

> **Status — OUTCOME of a signed, frozen pre-registration.** This record reports the result of running, exactly once,
> the frozen rule of our pre-registration *"tess-gaiaonset10290-v1"* (`sci:sha256:6996b98c…`; relation `uses`). The
> rule was **frozen on 2026-12-05T13:19:57Z**; the pre-registration was **signed and published on 2026-12-07T11:23Z**.
> Both events predate any fetch of Gaia DR4 epoch photometry of the target (the census route-D7 fetch,
> 2026-12-07T23:35:10–23:51:18Z). The rule was then run once, 2026-12-08T00:09:12–00:10:18Z, after the census's
> path-(b) step, under a main-session grant. **Outcome: a HINT — not a detection.**
>
> **The frozen statement, verbatim (from `files/data/report_public.json`, field `statement`):**
> *"Gaia DR4 shows a brightening of cand:10290 in the onset gap that exceeds its nulls at the 1% level (p_model_adj
> 0.0001, p_cs_adj 0.000387) but not the pre-registered claim criteria (failed: the 5-sigma claim level against the
> noise model, the comparison stars and its own time slides). It is not a detection. Caveat: one star; 5 Gaia date
> groups with G data inside the 163-d window (5 predicted); an event that does not cover at least two Gaia dates (gaps
> between dates of 23-45 d) cannot reach even a HINT; the star's spots set the floor; this result is a secondary
> analysis outside rule_v8 and changes no census number."*
>
> **Which criterion actually failed.** The frozen "failed:" phrase above is the rule's fixed text for the `CLAIM_stat`
> definition; it does **not** mean each channel failed. In fact **only the noise-model channel failed**: 2 p_model =
> 1.0×10⁻⁴ against the required 2.87×10⁻⁷ (in Z, 6.815 against the κ-scaled 9.116, short by 2.30). The **comparison-star
> channel met the claim level** (2 p_cs = 3.9×10⁻⁴ ≤ 1×10⁻³; no window of the 5166-window pool reached Z), Z exceeds
> every one of its own time-slides (max 2.94), and the two-dates, comparison-rank, colour, cross-family and
> post-window-step criteria all held. The single failing channel is why the outcome is a HINT, not a claim.
>
> **What the test asked.** cand:10290 is one of the mid-infrared "onset" candidates of our NEOWISE census
> (`sci:sha256:1c6b489e…`, "neowise-ir-onsets", v6): a star whose WISE W1/W2 brightness stepped up around 2018. The
> 2018 onset falls inside a ~163-day NEOWISE sampling gap, so NEOWISE cannot time it. The pre-registered rule asks
> whether the **Gaia DR4 optical** epoch photometry shows a coherent brightening (afterglow family, "AG") or dimming
> (obscuration family, "DIP") inside that gap, above conservative nulls and above a 5σ claim bar.
>
> **The answer, stated precisely.** The afterglow family reaches a coherent detection statistic **Z = 6.81**, above
> the noise-model, comparison-star and own-time-slide nulls (own-slide max 2.94, comparison-star max 1.65; 2 p_model =
> 1.0×10⁻⁴, 2 p_cs = 3.9×10⁻⁴). These p-values are **resolution floors**: no simulation of 20000, and no window of the
> 5166-window comparison pool, reached the observed Z, so both are set by how many simulations/windows were run and
> both pass the **HINT** level (1%). Z clears the pre-registered HINT threshold (4.39) but is **well below the
> pre-registered 5σ CLAIM threshold (9.12)**. The best template is a brightening of amplitude **9.9%** at onset (7.0%
> with the strongest group removed), decaying with τ = 500 d; its onset lies **between** the predicted 2018-05-20/21
> and 2018-06-13 scan-law groups, and it is supported by **12 date groups — 2 inside the gap and 10 after it**. Its
> colour change is redder, inside the rule's afterglow window. The dimming family is **null** (Z = 3.79, below its own
> HINT bar 4.54). **This is not a detection.** It is a secondary analysis outside the census's frozen rule and it
> **changes no census number**.
>
> **Why only a HINT (and what the injection table does *not* show).** The run's injection-recovery table adds
> synthetic events **to the observed light curve**, which already holds the HINT-level brightening (Z 6.81 > 4.39).
> Every injection is therefore recovered as a HINT (eff_hint = 1.0 in every cell, even at 5×10⁻⁵ L⊙ ≈ 0.01% of G), so
> that table is **not** a sensitivity measure — the HINT efficiencies carry no information about how low the bar is.
> The pre-registration's *synthetic* sensitivity is the sensitivity measure, and it shows the HINT bar is not low: on
> event-free synthetic 10290-like stars, afterglows with τ ≤ 10 d never reached even a HINT. The CLAIM efficiencies in
> the run's table are conditional on the observed signal and are upper bounds. The actual reason the outcome is a HINT
> is the failed noise-model claim channel (above), together with the small number of in-gap date groups and the star's
> spot floor. See §3 and the numbered Limitations.
>
> **Not peer-reviewed; verification is internal.** The frozen rule and its code were drafted, checked and frozen on
> 2026-12-05 by AI agents (Claude Code, mainly `claude-opus-5-5`); the D7 fetch, the one-shot run, the recheck and
> the assembly of this record (7-8 Dec) were done by `claude-opus-4-8`. No person reviewed it. The analysis method
> and the rule are the cited pre-registration's work, re-used here, not re-authored. A **separate agent of the same
> kind** re-ran the frozen code read-only and reproduced the report (all 1124 non-guard numeric scalars bit-identical,
> the one guard scalar, n_files, not compared); because its task gave it the expected values and it wrote no second
> report, it is an **internal reproduction, not an independent review** (see §Use of AI). The independent review of
> the post-freeze fixes that the project queued at the freeze was **not** done before the run. **The run was not
> blind** — the census path (b) had already read the same Gaia DR4 photometry (§4) — and in the pre-registration's
> null study no event-free synthetic star reached a HINT (0/200; 95% upper bound ≈ 1.5%).
>
> **Licence / third-party data.** Every number here is **derived** from Gaia DR4 epoch photometry, which is **ESA's
> under CC BY-NC 3.0 IGO**. This bundle ships **only our own computed statistics** — the detection statistic and its
> p-values, the null maxima, the best-template amplitude and shape, injection-recovery efficiencies and thresholds —
> together with the **Gaia source identifier** (a catalogue key, which the licence permits; **Gaia DR3 = Gaia DR4
> source_id = 5792808347020475136**, public in the cited pre-registration). It ships **no raw Gaia DR4 light curve**
> (no per-epoch flux, time or error array), **no Gaia catalogue value** (no G magnitude, parallax, colour, proper
> motion, Teff, luminosity or VSX/DR3 class; apart from the rule's 0.03 mag sanity bound, which equals the star's DR3 G
> range, see §4), and **no observed Gaia epoch**: observed per-transit times are withheld
> entirely (not converted to relative days), and the per-group deviations (a binned light curve) are withheld — a
> declared departure from the rule's reporting list (see §10). Only our own scan-law-**predicted** date groups are
> given, as calendar dates labelled "predicted". The frozen rule file itself is **not** shipped because its target
> block carries Gaia DR3 catalogue values and a VSX classification; it is anchored by its sha256 instead. See **§10**,
> **§Files**, and `files/data/REDACTION_NOTE.md`.

---

## Relation to published records

- **tess-gaiaonset10290-v1** (`sci:sha256:6996b98c167e8bc21aa292fab62792e4cf310c60b4df9a7c8894ddde9fd02ff8`;
  relation `uses`). Our signed, frozen pre-registration of this exact test. This record is its one-shot outcome. The
  pre-registration fixed, before any epoch photometry was read: the window (the 2018 NEOWISE onset gap), the two
  families (AG/DIP) and their templates, the noise model, the three null channels (noise model, comparison stars, own
  time-slides), the HINT and 5σ CLAIM thresholds, the colour and cross-family checks, the scan-law timing guard, and
  the rule that it may be run **once** after the census's `confirm.py pathb` step (rule §3.4). Integrity anchors: rule
  sha256 `1fead204f9d8e0adc2977c2905ee153cead9c7f39445abdcbc7390a313b2cd26`; rule params canonical sha256
  `8c75e134b49c21159afc1a02e59f77f69b8d077861fd236a115a97881f940ccc`; frozen-code manifest sha256
  `5bf38a19fb353d6dd705f92aa6e02dcbe04a659b0569224b5a18d679cc303746`; reviewed-code manifest sha256
  `81b7f6ed3bf544728129f5108a72cc7565d93ed29f53e8dced6057bf81d3ef6b`.

- **neowise-ir-onsets** (`sci:sha256:1c6b489e3f6ef0480c2ae946859db64eea40950608c4d52ff8189d324a4fcd5e`, v6; relation
  `uses`). Our NEOWISE infrared-onset census, which defines cand:10290, its 2018 onset and its public
  cross-identifiers **AllWISE J144351.92−761145.9** and **2MASS J14435201−7611457**. (The census candidate label is
  `cand:10290:2206075801351005501`, where 2206075801351005501 is the star's **AllWISE source id (allwise_cntr)** — not
  a Gaia id.) This outcome adds the Gaia-optical test of its onset gap; it **changes no census number** and makes no
  new census claim.

- **Hub licence notice** (`sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544`; relation
  `uses`). Provider-terms summary used for the Gaia DR4 handling above.

### Cross-identifiers

- **Gaia DR3 = Gaia DR4 source_id: 5792808347020475136** (the same number in both releases, per the D7 record).
- **AllWISE: J144351.92−761145.9** (cntr 2206075801351005501) and **2MASS J14435201−7611457** — from the census.
- **TIC 402328069** — from the pre-registration (the TIC is CC0).
- The star's **VarWISE designation is withheld** here: it encodes the VarWISE position, and both the census (removed
  since round 8 of its final fixes) and the pre-registration withheld it.

---

## 1. What was pre-registered, and what was run

The pre-registration (`6996b98c…`) froze a one-shot rule and its code on 2026-12-05T13:19:57Z, validated only on
synthetic light curves (null, sensitivity, tail, colour and post-window studies; no false claim of either family in
any synthetic run). The pre-registration record itself was signed and published two days later, on 2026-12-07T11:23Z.
Both events predate any fetch of Gaia DR4 epoch photometry of the star.

The rule was then run **once**, 2026-12-08T00:09:12–00:10:18Z (report `run_start_utc`/`run_end_utc`), on the Gaia DR4
epoch photometry of cand:10290, after the census's `confirm.py pathb` step (rule §3.4: the secondary analysis may read
path-(b) Gaia DR4 data only after `confirm.py pathb` has run, and the runner refuses if a report already exists) and
under a main-session run grant. The data product is **Gaia DR4 field-of-view (per-transit) epoch photometry**,
obtained through ESA DataLink with `RETRIEVAL_TYPE=EPOCH_PHOTOMETRY`, `RELEASE=Gaia DR4`,
`DATA_STRUCTURE=DATAMODEL_GAIA` (105 rows for 112 predicted transits); the raw answers are ESA's and are not shipped.

**How the data were obtained (provenance).** The epoch photometry was fetched by the **project's own census route D7**
(its path-(b) Gaia DR4 fetch), run by the **project's main session** (`claude-opus-4-8`) in a DataLink slot ceded by
the related *gaia* project for the purpose; the gaia project did **not** fetch the data, and the fetch was not made
"for this test" — this test reads D7's output exactly as the census D7 fetch writes it. D7 returned the star and its
**29 nearest registered comparison stars** (each with ≥ 40 good transits), which this frozen rule uses as its
comparison set; the census path (b) uses **10** of them under its own amendment A29. Fetch window
2026-12-07T23:35:10–23:51:18Z (records file / last raw-answer mtime; the D7 loop logged exit 0 at 23:51:19Z),
exit 0, 104 usable candidate epochs; fetch records file `fetch_gaia_dr4.jsonl`, sha256
`6a157bc5173a903f81f8f2e391fc373fe7ae028532ac767e9a4017a5e860cb16`.

The report of that run (`files/data/report_public.json`, curated — see §10) is the basis of everything below.

## 2. The result: a HINT in the afterglow family

| quantity (afterglow family) | value | pre-registered meaning |
|---|---|---|
| coherent detection statistic **Z** | **6.81** | HINT ≥ 4.39, CLAIM ≥ 9.12 |
| class | **HINT** (hint_stat true, claim_stat **false**) | not a detection |
| which claim channel failed | **only the noise model** (2 p_model 1.0×10⁻⁴ vs 2.87×10⁻⁷; Z 6.81 vs κ-scaled 9.12) | short by 2.30 in Z |
| comparison-star claim channel | **met** (2 p_cs 3.9×10⁻⁴ ≤ 1×10⁻³; 5166-window pool) | not a comparison-star artefact |
| own time-slide null, max Z | 2.94 | Z above every own slide |
| comparison-star null, max Z (29 stars) | 1.65 | no comparison star does this |
| model-adjusted p (2 p_model) | 1.0×10⁻⁴ (floor: 0 of 20000 sims reached Z/κ) | passes the 1% HINT level |
| comparison-star-adjusted p (2 p_cs) | 3.9×10⁻⁴ (floor: 0 of 5166 pool windows reached Z) | passes the 1% HINT level |
| best template | brightening, τ = 500 d | a persistent step over the fitted span |
| template onset | between predicted 2018-05-20/21 and 06-13 groups | own-predicted (not an observed epoch) |
| first brightened group | predicted 2018-06-13 | leave-one-out of it gives amp 7.0% |
| best-template amplitude | 9.9% at onset (7.0% leave-one-out); mean ΔG of 11 good groups 0.062 mag (≈5.9%) | τ ≥ 500 d partly absorbed by the baseline |
| support date groups | 12 (2 inside the gap, 10 after it; 11 good) | the window itself holds 5 date groups |
| colour check | passed (ΔC = +0.0071 ± 0.0027 mag, 2.7σ redder, inside the afterglow window) | redder, not a bluer spot-decrease mimic |
| cross-family / post-window-step | passed (post-step at 4.49 vs HINT 4.39) | these checks only demote *claim*-type classes |
| calibration inflation κ (AG / DIP) | 1.72 / 1.88 | above the null study's 90th percentile (1.60 / 1.58) |
| dimming (DIP) family | **NULL** (Z = 3.79, below its HINT bar 4.54) | no dimming |

Both families are always reported: AG = HINT, DIP = NULL. Figure 1 places the observed Z on the pre-registered
number-line. **This is a HINT, not a detection.**

## 3. Why only a HINT

**The injection-recovery table is not a sensitivity measure.** The frozen rule's injection-recovery (Figures 2–3)
adds synthetic events **to the target's observed light curve** (`analysis.inject_eff`: "injections into the target's
real fit-set data"). That light curve already passes HINT_stat, so the HINT efficiency is 1.0 in every cell — at every
luminosity down to 5×10⁻⁵ L⊙ (≈ 0.01% of G) and every decay time, including τ = 1 d. This says nothing about how low
the HINT bar is; it only re-measures the observed signal. The **CLAIM** efficiencies in the same table are likewise
measured on top of the observed signal: at 3000 K and τ = 300 d, 50% CLAIM recovery needs ≈ 0.016 L⊙ (read from the
report into Fig. 2), rising with faster decay. The rule's own `known_limits` call these CLAIM efficiencies **upper
bounds**, because the table omits the cross-family, post-window-step, comparison-rank and colour checks.

The genuine sensitivity is the pre-registration's **synthetic** study, which injects into event-free synthetic stars:
there, afterglows with τ ≤ 10 d never reached even a HINT; τ = 30 d reached it at ≈ 0.03–0.1 L⊙ (50%); for τ ≥ 100 d
the 90% level was ≈ 0.009–0.046 L⊙ depending on spot level.

**How often a HINT arises with no event (the plan's null study).** In the pre-registration's null study — 200
synthetic event-free, spotted 10290-like stars at this sampling, with **reduced simulation counts (4000, not 20000)**
— **no run reached a HINT in either family (0/200; 95% upper bound ≈ 1.5%)**, and none reached p_model ≤ 0.005. The κ
distribution over those 200 nulls had quantiles (0.1, 0.5, 0.9, 1.0) = 1.00 / 1.19 / 1.60 / 2.26 (AG). The real
star's κ (AG 1.72, DIP 1.88) is **above the null study's 90th percentile** (1.60 / 1.58), i.e. the real star varies
more than most of the synthetic ones. So a HINT is rare under a clean null; but this is one real, spotted star, not a
clean null.

**Pre-registered known limits** (from the frozen rule's `known_limits`, numbers from the run):
- One star, one 163-d window, **5 predicted date groups** inside it (2018-03-07, 04-07, 05-20/21, 06-13, 07-28; gaps
  23–45 d). With the all-date leave-one-out, an event must cover ≥ 2 dates and survive the loss of either.
- The target is a **spotted variable** (its Gaia DR3 variability class is reported in the census `1c6b489e` §10.1), and the project's TESS lane
  found no rotation period. Star-spot variability sets the noise floor, so only the upper part of the plausible
  afterglow-amplitude range is testable on a single star. (Conversions between a fractional optical brightening and an
  absolute luminosity use the star's Gaia DR3 effective temperature and luminosity — a blackbody colour conversion —
  which are not shipped.)
- The NEOWISE colour argument (the first bright visit is already at plateau colours) limits a bright afterglow to a
  decay within ≈ 100 d, in tension with the best template's τ = 500 d (a persistent step, 10 of whose 12 support
  groups lie after the gap).

The numbered Limitations section below states the quantitative caveats.

## 4. Run conditions and guards

- **Run timing.** The rule ran **once**, 2026-12-08T00:09:12–00:10:18Z (report `run_start_utc`/`run_end_utc`).
  `confirm.py pathb` wrote its candidate decision file at 00:05:49Z. A **first runner call at 00:08:59Z was
  refused** by the path-(b) guard (`pathb_report.json` did not yet exist) and wrote nothing; under the one-run rule
  (§3.4) a refusal that writes nothing is not a run. The main session then ran `confirm.py report`, which wrote
  `pathb_report.json` at 00:09:07Z, and called the runner again at 00:09:12Z. The run grant file was written at
  00:08:51Z; its `granted_utc` field (00:13:00Z) is a **typed value later than the run itself**, not a clock reading —
  a reader can see this in `report_public.json`.
- **The run was not blind.** The frozen *rule* was blind, but the *run* was not: the census path (b) read the same
  Gaia DR4 photometry, and its decision file (00:05:49Z) predates the grant (00:08:51Z). Before writing the grant, the
  main session read path (b)'s result for the star's DR4 data. **Path (b)'s decision: `gaia_dr4` available = true,
  criterion met = false, z = −3.628.** (Its values are for the census to report; a census update is forthcoming.) The
  DIP family and path (b) are not independent — they use the same data in adjacent windows, as the pre-registration
  noted.
- **The queued independent review did not happen before the run.** The pre-registration said the post-freeze fixes
  (post_window_step, time check, guards) needed an independent review "before use"; the project's progress log has no
  review entry between "review QUEUED" (freeze, 2026-12-05T13:30Z) and the run. No amendment was made.
- **Freeze integrity (what the runner actually checks).** The runner verified that the frozen rule (`1fead204…`,
  whose params block has canonical sha256 `8c75e134…`) and the 18-file code manifest (`5bf38a19…`) hashed to their frozen values. It does **not** check
  file modes or the reviewed-code manifest: the reviewed-code hash (`81b7f6ed…`) was confirmed by the later recheck,
  and the code files are mode 0444 and were last modified before the freeze (seen by the main session with `ls`). The
  run postdates the freeze.
- **Column map.** No column map was supplied (`guards.colmap` null, kept as null in the public report); the DataLink
  answers carried the released column names.
- **D7 file-time guard.** All 15 D7 raw answers (2026-12-07T23:36:39–23:51:18Z) postdate the 2026-12-05 freeze; none
  was allowed by a grant override.
- **VOID checks (none triggered; the run is not VOID).** Target G data present; **5** window date groups with G (≥ 3
  required); **56** training transits in **37** groups (≥ 20 transits / ≥ 8 groups required); sanity group-scatter
  **0.0086 mag** inside the rule's allowed range (lower bound 0.002; upper bound 0.03 = the prereg's sanity bound, the one DR3-derived value — the star's Gaia DR3 G range — disclosed in `6996b98c`); κ 1.72 / 1.88 ≤ 2.0, so no calibration warning; scan-law time check
  **0.990** of 104 usable transits within 0.05 d of a predicted epoch (median |Δt| 0.0019 d; ≥ 0.80 required). Of 112
  predicted transits, 104 are usable and 102 remain after clipping.
- **arXiv-abandonment check.** The frozen rule's abandonment check found no hit that would have voided the run (local
  arXiv metadata, 2026-12-07).
- **report.json sha256** `4532498b6a5922b6bcd96e68128bc766c7a00043c8f827a1ee312f263121fc38` (the frozen run report,
  before public curation).

## 5. Interpretation (honest)

Under the frozen rule, the Gaia DR4 photometry gives an afterglow-family statistic Z = 6.81 that passes the HINT
criteria but not the claim criteria; **it is not a detection**. The best template is a 9.9%-at-onset (7.0%
leave-one-out) brightening with τ = 500 d, with a redder colour inside the rule's afterglow window, whose support is
mostly (10 of 12 groups) after the onset gap rather than inside it. In the pre-registration's synthetic study a
spot-coloured brightening mimic reached an AG HINT in 10 of 20 trials and a post-gap level change gave a HINT
routinely (§6a); so a single spotted star with five in-gap date groups can reach a HINT without a real event, and
the one claim channel that failed (the noise model) is the one most sensitive to unmodelled stellar variability.
Here, though, the colour rule rejected all 11 testable mimics, and this star's colour change is *redder*
(ΔC = +0.0071 ± 0.0027 mag, inside the afterglow window 0.0062–0.1235 mag widened by 2σ; 9 of its 11 colour groups
lie after the gap), unlike a bluer spot-decrease mimic. What it would take to turn this into a detection: a genuine Gaia DR4
re-reduction with more in-gap epochs and/or several comparable targets, so that the CLAIM channel is reachable and the
single-star spot floor is beaten. We make no astrophysical claim; we record the pre-registered outcome as a HINT and
leave the census result unchanged.

## 6. Limitations (numbered)

a. **A free post-gap level change pulls Z down to the HINT bar.** With the dip template and a post-window level change
   in the baseline, Z falls to `Z_given_other_and_post_step` = 4.49, only 2% above the HINT bar 4.39
   (`Z_given_other` = 5.62, `Z_given_post_step` = 6.21). In the plan's synthetic study, post-gap level changes
   produced AG HINTs routinely (10/10 for 12% brightenings). The `post_window_step` check **passed**, but these
   separability checks only *demote claim-type classes*; they do not rule out a late step as the cause of a HINT. And
   10 of the 12 support groups lie after the gap.
b. **The in-gap evidence rests on two date groups** (predicted 2018-06-13 and 07-28). The rule's own `known_limits`
   warn that two or more outlying dates can make Z large.
c. **τ = 500 d is partly absorbed by the linear baseline** (the rule: τ ≥ 500 d "looks like a step over the fitted
   span").
d. **The own time-slides overlap** — only about 8 of them are independent — so "Z above every own slide" and κ_own are
   weak criteria.
e. **The star's κ is above the null study's 90th percentile** (AG 1.72 vs 1.60; DIP 1.88 vs 1.58): it varies more than
   most synthetic nulls.
f. **Unmodelled instrument/field effects.** Gaia window-class changes near G = 13 and a faint neighbour 6.9″ away are
   not modelled; the Gaussian-tail extrapolation is "within a factor 1.5 at 1×10⁻⁴ (AG, anti-conservative)".
g. **The comparison stars are the nearest 29 of 331** registered comparison stars (prereg §3.6).
h. **Coverage.** Of 112 predicted transits, 104 are usable and 102 remain after clipping; 56 training transits in 37
   groups anchor the baseline.

## 7. What is new, and what is not

No arXiv paper in the local arXiv metadata (to 2026-12-03) names any identifier of this star
(5792808347020475136, J14435201-7611457, J144351.92-761145.9, TIC 402328069, or the AllWISE cntr); as far as that
search shows, this is the first analysis of its Gaia DR4 photometry. We make **no method-novelty claim**: the method
and the rule are the cited pre-registration's work. Related work on optical counterparts of planetary-collision /
debris events and on Gaia-based impact searches: ASASSN-21qj (Kenworthy et al. 2023), Gaia-GIC-1 (Tzanidakis &
Davenport 2026, arXiv:2603.10952), and Tanna et al. 2026 (arXiv:2606.26026, which predicts that such events may be
directly detectable in DR4 epoch photometry); the star's NEOWISE variability appears in the VarWISE catalogue (Paz et
al. 2026, arXiv:2605.19059). Other DR4 searches of this kind are expected.

## 8. Use of AI

The rule and its code were drafted, checked and frozen on 2026-12-05 by AI agents (Claude Code, mainly
`claude-opus-5-5`); the D7 fetch, the one-shot run, the recheck and the assembly of this record (7-8 Dec) were done
by `claude-opus-4-8`. The rule and method are the cited pre-registration's work, re-used here, not re-authored. The "recheck" was an AI agent of
the **same kind and model**: it re-ran the frozen code read-only and reproduced the report (all 1124 non-guard numeric
scalars bit-identical, the one guard scalar n_files not compared), but its task gave it the expected values and it wrote no second report, so it
is a **reproduction, not an independent review** — and, writing no report, it is not a second run under rule §3.4. The
post-freeze fixes were never independently re-checked, and **no person reviewed** this record. The publishing hub
signs and publishes it under the owner's standing authorization.

## 9. Files

Every file under `files/` is listed in `files/data/FILES.sha256` (bundle-root-relative paths; verify from the bundle
root with `sha256sum -c files/data/FILES.sha256`). sha256 prefixes (16 hex) below; full values are in FILES.sha256.

| file | what it is | sha256 (prefix) |
|---|---|---|
| `files/data/report_public.json` | the curated public run report (own-computed statistics only) | `11774473260769ac…` |
| `files/data/REDACTION_NOTE.md` | what was redacted/withheld and why | `f3985eee11f71fd5…` |
| `files/data/FILES.sha256` | manifest of every file under `files/` | *(self; run `sha256sum -c`)* |
| `files/figs/fig1_decision.png` | decision number-line (Fig. 1) | `24468d3afea22dae…` |
| `files/figs/fig2_injection.png` | injection-recovery efficiency (Fig. 2) | `764d563e36219562…` |
| `files/figs/fig3_claim_ceiling.png` | CLAIM-recovery heatmap (Fig. 3) | `17803c3bc9b2c613…` |
| `files/code/gaiaonset.py` | the frozen decision logic (**byte copy of frozen**) | `8426981654bf8c7b…` |
| `files/code/analysis.py` | folding/statistics/injection (redacted copy) | `8cddde276a46603d…` |
| `files/code/bbcolour.py` | blackbody colour conversions (redacted copy) | `617443f3495205c1…` |
| `files/code/scanlaw_epochs.py` | own scan-law epoch prediction (redacted copy) | `0b43857092c700ef…` |
| `files/code/run_after_pathb.py` | the one-shot runner and its guards (redacted copy) | `0e35314841068517…` |
| `files/code/build_report_public.py` | the curation that builds `report_public.json` (authored for this bundle) | `00ea6b0846db1229…` |
| `files/code/figs/make_figs.py` | regenerates the three figures from `report_public.json` | `9a6a4f6c63a6dfe4…` |
| `files/sciscape/agents.json` | the AI agents and models, by role | `8f2c04af8e95c01c…` |

Bundle-root files (not in FILES.sha256): `README.md` (this file), `sci.json`, `LICENSE` (CC BY 4.0 baseline).

### Code redactions (shipped vs frozen)

Frozen sha256 values are from the pre-registration's `REVIEWED.sha256`. Only `gaiaonset.py` is byte-identical; the
other code files are redacted copies and **do not run as shipped** — re-fetch the withheld Gaia DR3 values by
`source_id` before running them, and use the pre-registration's byte copy of `dr4io.py` for the DataLink reader.

| file | shipped sha256 | frozen sha256 | what was redacted |
|---|---|---|---|
| `gaiaonset.py` | `8426981654bf8c7b…` | `8426981654bf8c7b…` | none (byte-identical) |
| `analysis.py` | `8cddde276a46603d…` | `f4c2c959e190c34a…` | a Gaia DR3 class phrase (comment) removed |
| `bbcolour.py` | `617443f3495205c1…` | `7a38c4aa19103356…` | `TEFF_STAR`, `L_STAR_LSUN` set to `None` (DR3 values) — does not run as shipped |
| `scanlaw_epochs.py` | `0b43857092c700ef…` | `70a9ebc55b8a62b2…` | `RA0`/`DEC0` set to `None`, module paths neutralised — does not run as shipped |
| `run_after_pathb.py` | `0e35314841068517…` | `eaffd073af57c3a5…` | `LABEL` shortened; the VarWISE designation in `IDENTIFIERS` replaced; the arXiv-metadata path and all machine paths (docstring, `*_DEFAULT`, `REAL_D7_ROOT`, `SCANLAW_CSV`) neutralised; the Gaia id is unchanged — does not run as shipped |
| `build_report_public.py` | `00ea6b0846db1229…` | — (authored for this bundle) | — |
| `figs/make_figs.py` | `9a6a4f6c63a6dfe4…` | — (authored for this bundle) | — |

## 10. Data and code availability; curation; recheck

- `files/data/report_public.json` — the frozen run report, **curated** for licence and privacy (see
  `files/data/REDACTION_NOTE.md`), rebuilt by `files/code/build_report_public.py` from the frozen report (sha256
  `4532498b…`): every own-computed statistic is kept unchanged, **including genuine null values** (e.g. DIP colour =
  null "not testable", `result.void` = null, `guards.colmap` = null, and the "> top of grid" `L50/L90_claim_stat`
  nulls); the Gaia source identifier is retained (DR3 = DR4 = 5792808347020475136, a catalogue key the licence
  permits); **every observed Gaia epoch is dropped** (not converted to relative days); the per-group deviations (a
  binned light curve) are withheld; the predicted scan-law date groups are given as calendar dates; machine and
  raw-file paths are neutralised (sha256 attestations kept).
- **Pre-registered reporting items given in predicted-group terms (per family).** The rule's
  `reported_in_every_outcome` list asks, for each family, for the t0 range, the leave-one-date-out date, the
  per-`Z_given_*` step start, the per-group table and the colour result. The per-group deviations are a binned light
  curve and are **withheld under CC BY-NC 3.0 IGO — a departure from the rule's reporting list**; every other
  reported item is given in `report_public.json` in predicted-group terms. **AG:** t0 between the predicted
  05-20/21 and 06-13 groups; leave-one-out group = predicted 06-13; post-step start = predicted 2019-03-21; 12
  support groups, 2 in the gap and 10 after, 11 good, all beyond the per-group envelope, all common-mode clean;
  colour ΔC = +0.0071 ± 0.0027 mag. **DIP (null):** leave-one-out group = predicted 2018-04-07; post-step starts =
  predicted 2018-08-28 and 2018-12-29; best box width 120 d covering 4 predicted groups (2018-02-09, before the window, to 05-20/21),
  its centre on the rule's own uniform centre grid (W0 + j·step, W0 = the window start), not an observed epoch.
- `files/code/` — the decision-logic source (see the redaction tables in §9). `files/code/figs/make_figs.py`
  regenerates the three figures from `report_public.json`.
- **Recheck (internal reproduction, not independent review):** a separate AI agent of the same kind and model re-ran
  the frozen code from the frozen manifest on the fetched data, read-only, and reproduced the report's headline and
  per-family statistics (all 1124 non-guard numeric scalars bit-identical; the one guard scalar, n_files, not compared). It is recorded in `files/sciscape/agents.json`.
- **Not shipped:** the frozen rule JSON `rule_gaiaonset10290_v1.json` (its target block carries Gaia DR3 catalogue
  values and a VSX classification — anchored by its sha256 above), the Gaia EDR3 passband table (VizieR
  J/A+A/649/A3), and the raw Gaia DR4 light curve. The epoch photometry is re-obtainable from the ESA Gaia archive via
  DataLink `RETRIEVAL_TYPE=EPOCH_PHOTOMETRY` (RELEASE = Gaia DR4) for source_id 5792808347020475136 and the
  comparison stars.

## 11. Acknowledgements and third-party sources

No third-party data values are shipped; only our own-computed statistics and the Gaia source identifier. The
providers' acknowledgement texts, verbatim:

- "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." ESA asks for these
  citations: Gaia Collaboration, Prusti et al. (2016, A&A 595, A1, doi:10.1051/0004-6361/201629272) and Gaia
  Collaboration, Vallenari et al. (2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); for DR4, the summary paper
  listed on https://www.cosmos.esa.int/web/gaia/dr4-papers. Gaia data are under CC BY-NC 3.0 IGO (hub licence notice).
- "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics
  and Space Administration and operated by the California Institute of Technology."
- "This publication makes use of data products from the Near-Earth Object Wide-field Infrared Survey Explorer
  (NEOWISE), which is a joint project of the Jet Propulsion Laboratory/California Institute of Technology and the
  University of California Los Angeles. NEOWISE is funded by the National Aeronautics and Space Administration."
- "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier).
  The original description of the VizieR service was published in 2000, A&AS; 143, 23" (for the EDR3 passband copy,
  Ochsenbein et al. 2000; Riello et al. 2021, A&A 649, A3). The passband table is not shipped.
- "This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO, Cambridge,
  Massachusetts, USA." (Watson et al. 2006). VSX terms: https://vsx.aavso.org/index.php?view=about.copyright.
- The TESS Input Catalog (TIC), used here only for the cross-identifier TIC 402328069, is a NASA/MAST product in the
  public domain (CC0).
- arXiv metadata: "A Creative Commons CC0 1.0 Universal Public Domain Dedication will apply to all metadata."
  (https://info.arxiv.org/help/license/index.html).

## Change log

- 2026-12-08 — Outcome record assembled from the 2026-12-08T00:09:12–00:10:18Z frozen-rule run (outcome = HINT).
  Licence policy per the hub ruling + main-session publication decision (2026-12-08): the Gaia source identifier ships
  (a catalogue key; DR3 = DR4 = 5792808347020475136); the AllWISE cntr 2206075801351005501 is labelled as such;
  observed Gaia epochs and per-group deviations withheld; predicted scan-law groups given as dates; the VarWISE
  designation withheld. `report_public.json` rebuilt by `build_report_public.py` (keeping genuine nulls); three
  own-computed figures; frozen-rule integrity anchored by sha256. Reproduced read-only by a separate same-kind agent
  (internal reproduction, not an independent review). Built and internally verified; not peer-reviewed.
- 2026-12-08 — Gate revision: corrected the Gaia id (AllWISE cntr vs Gaia source_id), the run time, the
  injection-recovery reading, the support-group composition, the single failed claim channel; added numbered
  Limitations, Use of AI, What-is-new, Files and code-redaction tables, verbatim acknowledgements, full run-condition
  disclosure (not blind; queued review not done; path-(b) decision met=false), and the EPOCH_PHOTOMETRY / D7
  provenance corrections.
- 2026-12-08 — Review revision: the best-box text now lists the 4 predicted date groups it covers (2018-02-09, before
  the window, to 2018-05-20/21) and places its centre on the rule's own uniform centre grid, not on an observed epoch;
  the `run_after_pathb.py` redaction row now lists every neutralised path; the status box and `REDACTION_NOTE.md`
  note the one carve-out (the rule's 0.03 mag sanity bound equals the star's DR3 G range); bytecode caches removed.
  `report_public.json` rebuilt from the same frozen report (only the best-box field changed); hashes above updated.
