# No lensed-supernova candidate in transient reports at 24,082 Euclid DR1 strong-lens candidates, but the method had no power: 0 of 167 detectable simulated lensed SNe Ia beat the chance threshold

> **Status: a null result with measured chance rates, from a method with no power.** We searched public transient
> reports (Transient Name Server, TNS) at all 24,082 grade A, B and C strong-lens candidates of the Euclid DR1 ECLIPSE
> catalogue, ZTF alerts (ALeRCE and Fink brokers) at those north of Dec −31°, and LSST alerts (Fink) at all of them,
> and the same at 149,377 control positions. Under a rule frozen before any lens hit was scored, **0 lenses carry a
> lensed-supernova candidate** (tier 1 = tier 2 = 0). The best hit, AT 2022faw, did not reach significance
> (look-elsewhere p_L,LEE = 0.18), and the project's independent check then found it to be a **spurious or unrelated
> MASTER report**, not a supernova.
>
> **This zero carries almost no information.** Once the thresholds were frozen, only an extreme hit could have become
> a candidate. Tier 1 needs a transient redshift, and no hit has one. With only 9 control hits, tier 2 could only be
> reached through the fitted tail, which requires S_L > 8.21 mag for the 2 scored lens hits (7.14 mag even for one),
> about 1,900 times brighter than an SN Ia at the deflector redshift. No detectable injection came close (maximum
> S_L 4.10): the rule's second injection metric, the fraction of detectable injections that reach tier 2, is 0 of 167.
>
> **The declared injection control also failed.** None of 167 detectable simulated two-image lensed SNe Ia beat the
> 95th percentile of the control chance hits (a margin that rests on the two highest control hits). So this method
> **cannot certify a typical ZTF-detectable lensed SN Ia against chance coincidences** at this control size. The null
> is a statement about public reports at these lenses, not a limit on the rate of lensed supernovae.
>
> **What was frozen in advance:** the formulas and procedures (2026-11-27 08:37:53 UTC, sha256 `a2ea46ec…`) before
> any hit statistic; one amendment before any lens-hit statistic; numerical thresholds from control hits only
> (17:19:32 UTC, `a92219b7…`) before the lens hits were scored. Control hits had been scored in debug runs, and the
> injections run, before the thresholds were frozen (section 3). The rule was frozen and hashed in the project's own
> log; it was not published before the analysis.
>
> **What changed in the check:** the lens L006180, which the search called a probable new lensed quasar, is
> already in the ECLIPSE A paper (not new); AT 2022faw is weaker than reported; J0316-4106 is triply, not quadruply,
> imaged; one like-for-like p-value is 0.050, not 0.091; a counting bug makes the LSST part of an automatic check
> vacuous. Section 5 gives each change.

Written 2026-12-07 (UTC) from the project's result files, notes and check. The search and its adversarial check ran
on 2026-11-27. AI agents (Claude Code) did all of the work; no person reviewed it (section 10).

## 1. Question

A strongly lensed supernova seen in a public survey would show up as a transient on or next to a known lens, and it
would look too bright for a supernova in the lensing (deflector) galaxy, because lensing magnifies it. Euclid DR1
gives a large catalogue of strong-lens candidates with deflector redshifts (ECLIPSE). Do any public
transient reports or alerts from 2016 to November 2026 sit on these lenses more often, or brighter, than chance
predicts?

## 2. Data

All data inputs are public and were read without a login on 2026-11-27; the literature searches used the NASA ADS
API, which needs a personal API token. Section 9 gives the provenance and terms of each.

- **Lenses.** The ECLIPSE catalogue (Zenodo, doi:10.5281/zenodo.19654904): 26,662 objects, graded A 6,073, B 8,999, C
  9,010 and X 2,580 (X = rejected by experts, used as a control). Einstein radius θ_E (SIE model) for 14,984;
  deflector redshift from the ECLIPSE tables for 14,435 objects, 14,322 of them grade A/B and 113 grade C (DESI
  spectroscopic for 371 objects of all grades, otherwise the ECLIPSE photometric redshift). Where that is missing, the
  analysis uses the Euclid DR1 PHZ photometric redshift of the matched MER source (for grade X, most of grade C, and
  239 grade A/B lenses). 511 grade A/B and 773 grade C objects have no redshift from any of these. Median A/B θ_E
  0.926″.
- **Transient reports.** 141,444 public TNS objects, de-duplicated on the TNS object ID. 136,245 come from all-sky
  harvests: date windows small enough to avoid the server's page cap, covering 2016-01-01 to 2022-11-11, plus later
  objects up to 2024-08-01 kept from a first all-sky pass that had missing pages. 7,163 come from 216 cone searches of
  3° for 2022-09-15 to 2026-11-28 that cover every lens and control position. The two parts share 1,964 objects.
- **Alerts.** ALeRCE and Fink cone searches for ZTF objects at 31,108 positions north of Dec −31° (18,377 lens and
  offset positions, 12,731 matched-galaxy and quasar-reference positions), 0 failed requests; ALeRCE light curves and
  classifier outputs for the 250 ZTF objects found (249 returned). Fink LSST cone searches (first detection on or
  after 2025-01-01) at all 53,324 lens and offset positions, and at 38,329 matched-galaxy positions.
- **Euclid DR1 catalogues.** The MER wide catalogue (888 million rows) and the PHZ catalogue, streamed column by
  column, to match each ECLIPSE object to its MER source and to draw a seeded 5% pool of galaxies (4,012,867 sources;
  3,801,355 with a PHZ redshift). The ECLIPSE cutout-score catalogue (67.6 million cutouts) was streamed to score the
  control galaxies. Euclid VIS cutouts were read for visual vetting only.
- **Others.** IRSA ZTF data-release light curves (for the injections, and in the check for AT 2022faw and the L006180
  quasar); Milliquas v8 (1,021,800 rows) for the lensed-quasar control; NASA ADS (in the search and the check); and,
  in the check, Gaia DR3, one SDSS spectrum and arXiv.

## 3. Methods

**Positions and matching.** Each lens is searched within r_search = max(3″, 1.5 θ_E + 1″) (θ_E = 0.926″ when
missing). A broker object and a TNS object count as one transient if the TNS internal names contain the ZTF name, or
if they lie within 1.5″ and their first detections are within 30 days.

**Controls.** (a) One position 30″ from each ECLIPSE object at a seeded random position angle (26,662). (b) The 2,580
grade-X objects. (c) For each A/B lens with a MER match and a deflector redshift, up to 10 Euclid MER galaxies within
1.5° with VIS magnitude within 0.3 mag, size ratio 0.75 to 1.33, photometric redshift within 0.1, and more than 30″
from any ECLIPSE object (120,135 galaxies for 13,060 lenses). All are matched to TNS; the first 3 per lens are also
queried in the brokers (12,413 such positions north of Dec −31°). The ECLIPSE networks score these galaxies as
non-lenses: of the 114,779 with their own cutout, the median ensemble score is 0.0; 829 were flagged by the networks,
1,166 were shown to citizen-science volunteers (Space Warps) and 1 was seen by experts, who graded it X.

**Hit classes.** *Persistent*: detections spanning more than 400 days, or an AGN, quasar, blazar, variable-star,
nova, CV, YSO or star-like class (reported separately; not in the transient statistics). *Excluded*: broker-only
objects with 1 detection, solar-system objects, stars, LSST sources flagged only as glint trails or dipoles, and the
stamp classifier's "bogus". *Transient-like*: every other TNS object, and broker-only objects with at least 2
detections on at least 2 nights.

**Statistic.** The luminosity excess S_L = −19.3 − M_obs, with M_obs = m_peak − DM(z_defl) + 2.5 log10(1 + z_defl)
in Planck18 cosmology (m_peak: brightest detection, or the TNS discovery magnitude). S_L is how much brighter a
transient is than a type Ia supernova at the deflector redshift; Goldstein & Nugent (2017) proposed this selection
(section 7). A redshift excess S_z was also defined, but no lens or control hit has a transient redshift in
TNS, so it was never applied. The p-value p_L is (1 + the number of pooled control hits with S_L at least as large) /
(1 + the number of control hits with S_L); when fewer than 10 control hits exceed it, an exponential tail fitted
above the controls' 80th percentile S_80 is used instead, p_L = 0.2 exp(−(S_L − S_80)/λ). With only 9 control hits,
the tail is always used. p_L is multiplied by the number of scored lens hits N_L (look-elsewhere, p_L,LEE).

**Tiers.** Tier 1 (lensed candidate): p_L,LEE < 0.01 and p_z,LEE < 0.01 and an offset test. Tier 2 (photometric
candidate): p_L,LEE < 0.01, no contrary redshift, and the offset test. Code assigns tiers; vetting by eye cannot
promote a hit.

**Positive controls.** (i) Query completeness of the broker cones. (ii) Lensed AGN: ECLIPSE objects with a Milliquas
type-1 quasar within r_search, against magnitude-matched reference quasars. (iii) Injection: 490 two-image SNe Ia
(peak M_B = −19.3, source redshift z_defl + 0.2 to 0.6, total magnification 5 to 30, SIS image ratio and delay)
injected into ZTF light-curve cadences at 49 lenses (one of 50 had no usable cadence), scored exactly as real hits.
The rule asks for two numbers: the fraction of detectable injections above the 95th percentile of the control S_L,
which must be at least 95%, and the fraction that reach tier 2. "Detectable" was defined in the injection
code, before it was run, as ≥ 2 detections at S/N ≥ 5; the declaration does not define the term. A failure is
reported, not tuned away. (iv) Published lensed-SN candidates placed on the Euclid DR1 footprint.

**Timing (all 2026-11-27, UTC, from the project's log and the check's audit).** Work started at 08:15:55. The rule
(`rule_declaration.json`) was frozen at 08:37:53, when only raw harvests existed and no hit statistic had been
computed. A debug run of the control phase on partial data (3 control hits) followed at about 08:55, after a crashed
attempt at 08:54; it is disclosed in the amendment. Amendment 1 (items A1 to A3 at about 09:24, A4 at about 10:35;
final sha256 `6c785225…`) was written before any lens-hit statistic, but A4, which changes the hit classification,
came after that debug run. The amendment allows the LSST cones of the matched galaxies to finish after scoring (A1),
takes the injection cadence from the best-sampled ZTF object within 60″ because the light curve at the faint deflector
holds only its own detections (A2), sets the quasar reference sample (A3) and maps ALeRCE class names (A4). A1 also
required a recount when that LSST batch finished and, if any transient-like LSST hit appeared, a dated recomputation
of the thresholds and p-values (section 5). At 12:50 the analysis code was changed, with no amendment, so that the
highest classifier version wins when ALeRCE reports several (a bug fix). The injections were run at 12:51, so their
S_L values were known before the thresholds. A pipeline check ran at 13:25. At 13:36 the exploratory rate table was
added to the code; the analysis code was not changed after 13:36:52. A second debug control run on partial TNS data
(to 2022-04) followed at 13:47 and scored 5 transient-like control hits (S_L 0.04 to 4.27); it is not in the
amendment. So the injection failure could be foreseen before the thresholds were frozen. All of these steps came after
control hits had first been scored at about 08:55 and before any lens hit was scored. Thresholds were computed from
control hits only and frozen at 17:19:32 (`rule_thresholds.json`, `a92219b7…`). The first lens-phase run was at
17:19:48. The A1 follow-up line was written at 21:38:59.

## 4. Results

**No lensed-supernova candidate: tier 1 = tier 2 = 0.** Of 70 objects within r_search of a lens, 61 are excluded,
6 are persistent and 3 are transient-like. The 3 transient-like hits are all at grade A/B lenses.

This zero was all but fixed once the thresholds were frozen. Tier 1 needs a transient redshift, and no hit has one.
With 9 control hits, the smallest empirical p_L is 1/10, and the rule always uses the fitted tail (S_80 = 2.548,
λ = 1.534 in `rule_thresholds.json`). p_L,LEE < 0.01 then needs S_L > S_80 + λ ln(20 N_L): S_L > 8.21 mag for the
N_L = 2 scored lens hits, and 7.14 mag even for N_L = 1. That is a transient about 1,900 times (for N_L = 1, about
720 times) brighter than an SN Ia at the deflector redshift. The injected magnifications are 5 to 30, and the
brightest detectable injection has S_L 4.10, so the rule's second injection metric, the fraction of detectable
injections that reach tier 2, is 0 of 167.

| class | positions | with ≥ 1 transient-like hit | rate |
|---|---|---|---|
| grade A/B lenses | 15,072 | 3 | 2.0 × 10⁻⁴ |
| grade C lenses | 9,010 | 0 | 0 |
| grade X (rejected) | 2,580 | 2 | 7.8 × 10⁻⁴ |
| matched Euclid galaxies | 120,135 | 7 | 5.8 × 10⁻⁵ |
| 30″ offsets | 26,662 | 0 | 0 |

The control transient-like hits (9) have S_L = −1.55, −0.96, 0.04, 0.20, 0.88, 0.88, 1.65, 3.90 and 4.27 mag
(95th percentile 4.12). The two high values are unclassified transients on matched galaxies at redshift about 0.6 to
0.7: AT 2024abtb, and AT 2020fyu (ZTF20aauqecq), a colour outlier in the lensed-SN search of Magee et al. (2023)
that sits on a control galaxy, not on a lens.

The three transient-like lens hits (`files/lens_hits_scored.csv`):

1. **AT 2022faw** at the grade-B lens EUCL-DR1-L009399 (θ_E 0.72″, deflector photometric z 0.48): one MASTER report
   (unfiltered, 18.7 mag, 2022-03-24), 0.76″ from the lens centre. S_L = 3.795 mag, p_L = 0.089, p_L,LEE = 0.18
   (N_L = 2). Not significant. The check later found it spurious or unrelated (section 5).
2. **AT 2025yzr** at the grade-A lens EUCL-DR1-L010363: a DECam detection at r = 22.13, 3.2 θ_E from the centre.
   S_L = −0.62. Unclassified; its brightness (M ≈ −18.7 if at the deflector photo-z 0.31) is consistent with an
   unlensed supernova in the deflector's outskirts.
3. **AT 2022aduq** at the grade-A lens EUCL-DR1-L001710: an ATLAS detection 0.41″ from the centre of the known lensed
   quasar J0316−4106 (Sheu et al. 2026). Most likely the quasar's variability, reported as a transient (inferred from
   the position; its light curve was not examined). Unscored by the rule (no redshift for this lens in the
   inputs).

Persistent lens hits (6): the known lensed quasar SDSS J1524+4409 (Oguri et al. 2008) is recovered; two are AGN at
the deflector nucleus (one of them possibly lensed, unverified); two at grade-C objects are a blazar-like source and
probably a quasar (contaminants); and L006180 (section 5).

**Exploratory rate comparison (added to the code before lens scoring; not a rule criterion).** Grade A/B lenses
against matched galaxies: Fisher p (two-sided) = 0.091 (all hits); against offsets 0.047; against grade X 0.16 (the
A/B rate is lower than the grade-X rate). The check gives the like-for-like value (TNS hits only, because brokers were
queried at only 12,413 of the matched galaxies): **p = 0.050** (3/15,072 against 5/120,135). The excess is carried by
AT 2022aduq (most likely lensed-quasar variability) and AT 2022faw (spurious), so it is not evidence for lensed
transients.

**LSST.** None of the 53,324 lens and offset positions has any Fink LSST alert within 5″.

## 5. Controls and checks

**Positive controls.**
- *Query completeness.* The search tested 1 TNS object (1/1 found). The check retested 25 TNS objects with ZTF names:
  ALeRCE returns the named object 24/25 times (offset 0 to 1.24″), Fink-ZTF 22/25.
- *Lensed AGN (weak).* Only 10 ECLIPSE objects host a Milliquas type-1 source within r_search. North of Dec −31°, 2 of
  6 have a ZTF object; at r 19 to 20 that is 2 of 5, against 25 of 81 reference quasars at r 19 to 20 (the sixth,
  fainter than r 21, has none). The rule set no pass criterion for this control; the search judged it consistent, but
  the test is weak. The check notes that ECLIPSE A reports about 300 lenses matched to external AGN selections and
  about 500 flagged by eye, so the small sample is a choice of this control, not a lack of such objects.
- **Injection: FAILED.** 167 of 490 injections (34%) are detectable. Their S_L has median 2.50 mag (interquartile
  range 1.93 to 3.02, maximum 4.10). **0 of 167** exceed the control 95th percentile of 4.12 (figure 1;
  `files/injections_SL.csv`), and 0 of 167 reach tier 2 (section 4). The 95th percentile is set by the two highest
  control hits. One, AT 2020fyu, is a colour outlier in the lensed-SN search of Magee et al. (2023), so the control
  set may not be purely chance coincidences. Against this, Magee et al. (2023) themselves attribute their colour-outlier
  crossmatch coincidences to chance alignment, and the project did not check how they classed this object, so a
  colour outlier on a control galaxy is also consistent with an ordinary chance contaminant. Without it, 31 of 167 injections would pass (95th percentile 3.11);
  without AT 2024abtb, 21 (3.35); without both, 150 (90%; 1.42). The control fails in every case, but the margin rests
  on two events (recomputed for this record from the shipped tables). The check reproduced the failure and found the
  cause structural: detectable injections sit at the survey limit (S_L minus its minimum detectable value at that
  redshift: median −0.07 mag for a limiting magnitude of 20.5), and S_L correlates with deflector redshift (0.66).
  Chance transients on galaxies at z ≈ 0.6 pass the same threshold. Magee et al. (2023) saw the same kind of
  contamination on real ZTF data: their selections, which included absolute magnitude at the host redshift, gave
  candidates that were mostly AGN, bogus detections or unlensed supernovae. For what ZTF can detect, S_L mostly
  encodes deflector redshift and survey depth, so this test is very unlikely to succeed. The flat-spectrum
  K-correction makes injections at z_s ≈ 1 to 2 too bright, so the 34% detectable fraction is optimistic. The cadence
  substitution (A2) is reasonable (median 1,127 epochs per lens) but slightly undercounts epochs.
- *Published lensed-SN candidates.* 207 of 210 were positioned (Townsend et al. 2025, Magee et al. 2023, Park et al.
  2026, 4 named lensed SNe). SN 2025wny and SN 2025mkn were not positioned (outside the TNS cones around the
  footprint), nor was one Townsend et al. candidate whose ZTF name ALeRCE did not resolve; iPTF16geu and SN Zwicky lie
  outside the footprint. 5 lie in the DR1 wide footprint (ZTF22aadeqlh and ZTF20achutix from Townsend et al. 2025,
  ZTF20aauqecq, ZTF21aaaubig and ZTF21aavheiv from Magee et al. 2023), none within an ECLIPSE match radius. The gold
  candidate ZTF22aadeqlh (AT 2022fwi) lies 2.7″ east of a double-nucleus interacting galaxy; Euclid VIS shows no arcs
  or counter-images at its depth, and the ECLIPSE networks scored the host cutout 0.0 (qualitative; not a lens model).

![S_L of injections, control chance hits and lens hits](files/fig1_SL_injection_control.png)

*Figure 1.* Why the injection control failed (made for this record by `files/make_files.py` from the project's
tables). Top: the 167 detectable injections (vertical jitter only for visibility). Middle: the 9 control chance
hits; the dashed line is their 95th percentile, 4.12, which 95% of detectable injections had to beat (the injection
control). Bottom: the two scored lens hits and, open, AT 2022aduq as rescored in the check. The dotted line is the
rule's tier-2 threshold for the two scored lens hits, S_L = 8.21, far to the right of every injection and hit.

**The project's adversarial check** (a separate AI agent, 2026-11-27 17:28 to 17:52 UTC) re-implemented the
analysis with its own code. What it confirmed:
- *Order of steps.* All logged sha256 values match the files. Before the thresholds were frozen, the analysis code ran
  only in its control mode (a crashed run at 08:54, a debug run at about 08:55 and a debug run at 13:47) and once in
  its pipeline mode (13:25); the one TNS object of the pipeline run (AT 2019zzp) sits on a grade-X control. The
  analysis code was not changed after 13:36:52 UTC. The search deleted its debug outputs, so those runs could be
  audited only through the agent's transcript.
- *TNS completeness.* The cone harvest contains all 1,929 objects of an earlier all-sky harvest (2022-09-15 to
  2024-08-01) within 3° of a cone centre. The per-year completeness against TNS name indices reproduces (0.987 to
  0.999 for 2016 to 2021).
- *Units and radii.* θ_E is in arcseconds, as in ECLIPSE A. r_search follows the rule for all 26,662 objects. ZTF
  positions of AGN in deflectors fall 0.07″ to 0.16″ from the Euclid centres.
- *Recomputation.* Lens hits match 70 of 70, with their classes; control hits 143 of 144 (the one difference does
  not matter); the control S_L list is identical (95th percentile 4.120); AT 2022faw gives S_L 3.795 and
  p_L,LEE 0.177.

What it changed:
- **AT 2022faw is a spurious or unrelated report.** On its TNS page the reporters typed it "Other", with the remark
  "variable star". MASTER has two detections, 18.7 and 18.5 mag (Vega, clear), 3 minutes apart. The galaxy itself is
  r 19.09 and i 18.53 in ZTF data-release photometry, so the reported magnitude is the galaxy's own brightness.
  ZTF r epochs 7.6 to 9.0 days later are at baseline: any transient was fainter than r ≈ 21 then (4.4σ), a fade of
  at least 2.3 mag in 5.1 rest-frame days, which no supernova does. Neither broker has a ZTF alert within 10″. A
  "bump" the search noted on one night is a bad-conditions effect (residuals correlate with limiting magnitude). At
  MASTER's 1.85″ pixels the 0.76″ offset says nothing. Gaia DR3 shows only the galaxy core there, no star.
- **The tail p-value is anti-conservative.** For AT 2022faw the empirical p_L,LEE would be 0.60, against 0.18 from
  the declared tail formula. Either way it is far from 0.01.
- **L006180 is not a new lensed quasar.** The search reported the SDSS quasar J094316.97+644333.2 (z = 1.549) next
  to this grade-A lens, variable in ZTF over 7.4 years, with a fainter compact source on the other side of the
  nucleus, as a probable new doubly imaged lensed quasar. The ECLIPSE A paper already shows this lens
  (J094316.828+644334.63) in its Fig. 9 panel i as a candidate lensed AGN; the search had looked only under the SDSS
  name. The check's own measurements: the quasar is 2.44″ from the deflector nucleus measured in VIS (the 1.7″ of the
  search is the distance to the catalogue position); the compact source is 0.51″ from the nucleus, opposite the
  quasar to within 1.7°; a singular isothermal sphere through the pair gives θ_E = 1.47″ (ECLIPSE model 1.13″) and a
  predicted flux ratio of 4.8 against about 20 measured (crude fit); the SDSS spectrum gives z = 1.5477, a broad-line
  quasar, too noisy (S/N 2.9 per pixel) to test for Mg II absorption at the deflector; ZTF shows a 0.9-mag variation
  in g over 2018 to 2025. The geometry partly supports lensing; novelty fails.
- **J0316−4106 is triply imaged**, not a quad (Sheu et al. 2026: z_d = 0.686, z_s = 2.647). With that z_d,
  AT 2022aduq has S_L = 3.92 and p_L,LEE ≈ 0.25. If AT 2022aduq is the quasar's variability, as its position
  suggests, the one genuine lensed variable source in the sample would fail the rule. This shows how little power
  the rule has.
- **LSST counting bug.** The analysis code counted LSST detections as rows per object, but Fink returns one row per
  object with the count in a separate field, so every LSST object was "excluded". The main result is unaffected (no
  LSST object at any lens or offset position). With the count fixed, on the 11,201 matched-galaxy positions done at
  the time of the check, two low-reliability, negative-flux objects at one control galaxy become transient-like.
  They have no S_L, so the thresholds are unchanged; the matched-galaxy count goes from 7 to 8 positions and the
  all-hits Fisher p from 0.091 to 0.116. The automatic A1 follow-up, run when all 38,329 matched-galaxy LSST cones
  had finished, reported 6 LSST objects at matched galaxies and "transient_like 0", but it used the faulty count, so
  its LSST part is vacuous and the full batch was not re-scored with the fixed count. With only 6 LSST objects at
  matched galaxies in the full batch, this cannot change the tiers: the check's simulation shows that even 600 added
  low-S_L control hits would only bring AT 2022faw's tail p_L,LEE to 0.012, still above 0.01. Still, A1's commitment
  was not met: its recount was vacuous, and the fixed-count recount of the full batch, and the dated amendment that
  the 2 transient-like objects found by the check would trigger under A1, were never made. This record does not make
  them either.
- **LSST coverage is small.** LSST alerts in the footprint are confined to small areas; 15 lenses 1.0° to 1.6° from
  the one matched-galaxy control position with LSST alerts (3 objects within 5″) returned nothing even at 60″.

The check's verdict: the null holds; the injection failure reproduces and is structural; the lensed-quasar by-product
is not new.

## 6. Limitations

- **The zero was all but fixed in advance.** Tier 1 needs a transient redshift, and no hit has one. With only 9
  control hits, tier 2 could only be reached through the fitted tail, which requires S_L > 8.21 mag for the 2 scored
  lens hits (7.14 mag even for one), about 1,900 times brighter than an SN Ia at the deflector redshift. No
  detectable injection came close (maximum S_L 4.10); the rule's second injection metric is 0 of 167 (section 4).
- **The method has no power for lensed SNe Ia that ZTF can see.** The injection control failed, and a real lensed
  variable (J0316−4106) would also fail the rule. The null therefore says that no public report at these lenses
  stands out from chance; it does not say that no lensed supernova occurred there, and it gives no rate limit.
- Only 9 control hits set the thresholds, so the tail is poorly known and the tail p-value is anti-conservative. The
  injection-control margin rests on the two highest control hits, one of which is a published lensed-SN colour
  outlier (section 5).
- No TNS redshift exists for any hit, so the redshift test never ran. Many hits are single TNS reports.
- 511 grade A/B and 773 grade C objects have no redshift in the inputs (no ECLIPSE, DESI or Euclid PHZ value), so the
  rule cannot score hits there; AT 2022aduq is one, judged only by its position.
- ZTF and ATLAS forced photometry were not used (both need a login). The alert brokers cover only north of Dec −31°,
  and only 12,413 of the 120,135 matched galaxies were queried in them.
- The LSST alert search covers little sky so far, and its classification has the counting bug described above.
- The K-correction is a flat-spectrum approximation.
- The lensed-AGN control used 6 objects (5 at r 19 to 20) and had no pass criterion.
- Amendment A1's commitment (a valid recount and, if needed, a dated recomputation) was not met (section 5).
- No spectroscopy or lens model was made for L006180; no human looked at the cutouts.

## 7. What is new and what is not

- **Not new, the method.** Matching a lens catalogue against public transients: Magee et al. (2023) crossmatched a
  catalogue of known and candidate lenses with 15,215 ZTF transients and found three coincidences, all chance
  alignments; Sheu et al. (2023) searched archival DECam images at 5,807 known lenses and candidates and reported
  seven lensed-SN candidates; Craig et al. (arXiv:2111.01680) monitored 114 known lenses for two years and found no
  plausible lensed SN. Monitoring known or Euclid lenses was proposed by Shu et al. (2018) and Sainz de Murieta et al.
  (2024), who conclude that "monitoring Euclid lenses is a plausible alternative to searching the entire LSST alert
  stream". The luminosity-excess statistic is the method of Goldstein & Nugent (2017); Magee et al. (2023) tested it,
  with other selections, on real ZTF data and found candidates that were mostly AGN, bogus detections or unlensed
  supernovae, consistent with our failed injection control. Sagués Carracedo et al. (2024) studied which lensed SNe
  ZTF can detect with the magnification method.
- **Not new, the objects:** the lensed-AGN candidate L006180 (ECLIPSE A, Fig. 9i); the lensed quasars J0316−4106
  (Sheu et al. 2026) and SDSS J1524+4409 (Oguri et al. 2008); the lensed-SN candidate ZTF22aadeqlh (Townsend et al.
  2025; also in a ZTF superluminous-supernova AstroNote). Matching Rubin alerts to Euclid data has a prototype
  described in a preprint (Duffy et al. 2026, arXiv:2602.18173).
- **New, as far as the check found:** the first such match for the ECLIPSE DR1 catalogue (released November 2026),
  with matched controls and measured chance rates; the finding that AT 2022faw is not a lensed or ordinary
  supernova; and the positional association of AT 2022aduq with J0316−4106 (not tested with its light curve). The
  check searched NASA ADS full text, an arXiv mirror, ADS-indexed ATel, GCN and TNS AstroNotes on 2026-11-27 and
  found no ECLIPSE × transient cross-match; AT 2022faw, AT 2025yzr and AT 2022aduq appear only in their discovery
  reports. The ATel site and a lensed-quasar database returned HTTP errors, and the GCN page needs JavaScript, so
  those searches are weak. The Euclid consortium may have an internal cross-match (unverified).
- The check searched only for ECLIPSE × transient matches and the named objects, not for earlier uses of the method.
  The prior art in the first bullet was added when this record was reviewed, from the project's planning notes and
  local arXiv metadata.
- This record does not depend on, update or repeat any earlier published record of this project.

## 8. Files

| file | what it is |
|---|---|
| `README.md` | this record |
| `sci.json` | metadata and citations |
| `LICENSE` | the SCI baseline licence (CC BY 4.0 for the record's own content) |
| `files/lens_hits_scored.csv` | the 9 transient-like and persistent lens hits: lens identifier, transient identifier, source, class, tier, S_L, p_L, p_L,LEE, offset/θ_E, offset test, and a verdict written for this record from the vetting and the check |
| `files/control_transient_like_SL.csv` | the 9 transient-like control hits: control position, class, parent lens, transient identifier, S_L |
| `files/injections_SL.csv` | the 490 injections: lens identifier, index, total magnification, number of detections, detectable flag, S_L, whether above the control 95th percentile |
| `files/hit_rates_by_class.csv` | positions and hit counts per class, the search's exploratory Fisher p-values, and the check's TNS-only and LSST-fix counts and p-values |
| `files/fig1_SL_injection_control.png` | figure 1 |
| `files/make_files.py` | the script that wrote the four tables and the figure from the project's result files (takes the input and output folders as arguments; no paths or names in it) |

The tables keep only identifiers (ECLIPSE, TNS, ZTF and the project's control-position names) and values computed by
the project. They leave out ECLIPSE grades (the control class 'gradeX' marks the two grade-X control hits), Einstein
radii and redshifts, TNS and broker magnitudes, dates, classes and positions, and Milliquas columns. The injections
table leaves out the deflector and source redshifts and peak magnitudes, which together with S_L would give back the
ECLIPSE redshifts. Single catalogue values that the argument needs are quoted in the text.

sha256 of the shipped files (computed by script on 2026-12-07):

| file | sha256 |
|---|---|
| `LICENSE` | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `sci.json` | `8495776b769ba96333256b0834092d26882e1162277ae6275e390a0bddaf01f7` |
| `files/control_transient_like_SL.csv` | `27375d3c6699eaf6d86783cffaa3556efc85c616ef60b36f98a1244667ef5c18` |
| `files/fig1_SL_injection_control.png` | `c54715639e48e58bf3cadb8155ad45d08e6459ecf2eb2f6e232d712c3c6e984b` |
| `files/hit_rates_by_class.csv` | `a380c95f63e7edb3dcf1f90c234a7cf62cbfb879586b636f9f2de73651d5bb43` |
| `files/injections_SL.csv` | `29bca5d94243cbeb6f793d19b8f9280a03396ff1a638795a7892f6cf10a4225b` |
| `files/lens_hits_scored.csv` | `77a291c1f73da52afe85394b1d0bedb5ad7af9daf77f20f19e0b8ef227ece5e0` |
| `files/make_files.py` | `ddfd809ec871e0dc1a46c6c6ce44e227b4f65aa8ff8b0f7205da577e6a9ab960` |

Project files cited and not shipped (sha256 of each file as read on 2026-12-07). The first five match the values the
project logged when it wrote them on 2026-11-27 (`control_hits.csv` was logged only by its first 16 hex digits, which
match).

| project file | sha256 |
|---|---|
| search results `rule_declaration.json` (frozen rule) | `a2ea46ece36a90397068d16ff9c927ade64f95105d013bf3d3060d5fcebb3ea7` |
| search results `rule_amendment_1.json` | `6c785225e944ef4ef7738752e55b130b9a6d2a822c5bf30c6c2a460bf0ea1fef` |
| search results `rule_thresholds.json` | `a92219b795369adbefb80effd244c7918dafaacf00942a73fd0fade6c02e46a2` |
| search results `control_hits.csv` | `2f9bfbc5d0e1e7f1796004aa1ece06446961b014095ee4ad352ad66e00e1cacb` |
| search results `lens_hits.csv` | `8e542fc0d8b2f3bbdec9030d00de412892e7bce1ff36e0e24d4f6826bb4c4cc3` |
| search results `hit_rates_by_class.csv` | `5fb33404722b5c5d36c323752a926fccefd0692fb2d6da51e37653efadb999bb` |
| search results `injections.csv` | `12e0453449621dcf394c9bdfaa00ac1063dea5b60aba96d8bda90cf8412653b1` |
| search results `ranked_candidates.csv` (vetting notes) | `95c7c23c84b738c6168cb338be08dfb4a02b74a73b814e3b3cb8229c738750a0` |
| search results `pc_agn_summary.json` | `396a0521475859f681a48bd25cc21f5fd1520640f040fbba9b1d379ac4a1056c` |
| search results `cutcat_mer_controls_summary.json` | `5e08437bfa829753922daba027140fca4119cde7a22a0e6b2c5a155fa8db58f2` |
| search results `published_candidates.csv` | `d7127f01de9ea733c2f536e75da859c7c1a920bb4c6af8a89786e1c9f30ef6e8` |
| search results `lens_table.csv` (redshift counts) | `2ecd09930ef19223f60ec74b07fb4f5ff47fa4ed652569f55118649f3f426dec` |
| search results `eclipse_mer.csv` (redshift counts) | `7f338476bfdde36f1a34032437fa6ee901a3c601c833c0b6efd56cffdfd4a3d3` |
| check results `ranked_candidates_corrected.csv` | `4fbbc50b34cc9ff5869a5fb1e4f48adffca8c4251a1b9325efec5e57d33f24a3` |
| check results `recompute_summary.json` | `48f45d9f8321c2c2f438f52c64c2fa64ff636bbdf63c42e216ec457e5e66d945` |
| check results `recompute_summary_fixlsst.json` | `7efa419cbb310254371f70f147c887dba4f2d6a3284e4d7ebc22db7df066ef1c` |
| check results `novelty.json` | `ebf8e856e516cc7b05b91a0b32c671a2da42360d7e439c948489f71a9a093329` |
| search write-up (with the check's appended corrections) | `b2c1c6ecab3828fd0d879e6ac9b5441503e60ab42b41d4930cd3911ead955248` |
| check write-up | `36b480cf740bfb7368aab7be02763c1c8c1a9182f3b524f70375cddd9c84b626` |
| search progress log (timing) | `84b2c4cbac7af345212ce855ddb17357c5463bbf7671ce4513cabd47a9c67b55` |
| check progress log (timing audit) | `63f7262489dcf055b222e7695db0384a36f3f46c09bb83b90f4b7d68dd4641b0` |

These files hold third-party values (positions, magnitudes, catalogue columns) and stay with the project.

## 9. Data sources and provenance

Restricted inputs are not shipped; they are named here with the query and time so that they can be fetched again.
The project kept no sha256 of the raw downloads.

| source | terms as treated here | what was read, when (2026-11-27, UTC) | how to fetch again |
|---|---|---|---|
| ECLIPSE catalogue, Zenodo record 19654904 (Euclid-derived) | treated as ESA Euclid data: not redistributed | object catalogue (26,662 rows), redshift key catalogue and lens-model catalogue (15,072 rows each), 08:19:55; cutout-score catalogue streamed 11:30 to 12:29 | doi:10.5281/zenodo.19654904 |
| Euclid DR1 MER wide and PHZ catalogues (ESA Euclid, HATS copy in IRSA's cloud archive) | ESA archive terms: https://www.cosmos.esa.int/web/esdc/terms-and-conditions | columns object_id, ra, dec, flux_detection_total, kron_radius, semimajor_axis, ellipticity, point_like_prob, spurious_flag, det_quality_flag, vis_det; PHZ median redshift; 08:31 to 09:12 | Euclid DR1 at ESA or IRSA |
| Euclid DR1 VIS mosaics (ESA Euclid) | as above | small cutouts by byte-range reads, for visual vetting only | as above |
| Transient Name Server | no redistribution assumed; identifiers and single values only | public-object CSV search: all-sky date windows 2016-01-01 to 2022-11-11, plus first-pass all-sky pages to 2024-08-01; 216 cones of 3° for 2022-09-15 to 2026-11-28; cone harvest finished 17:19:03; merged table of 141,444 objects at 17:19:17; AT 2022faw object page read in the check | https://www.wis-tns.org search with the same windows |
| ALeRCE (ZTF alerts) | identifiers only | object cone searches (radius max(5″, r_search)), finished 11:02 (lens/offset) and 12:50 (others); light curves for 250 objects | https://api.alerce.online |
| Fink (ZTF and LSST alerts) | identifiers only | ZTF cone searches finished 11:30 and 13:25; LSST cone searches (first detection ≥ 2025-01-01) finished 16:12 (53,324) and about 21:38 (38,329) | https://api.ztf.fink-portal.org, https://api.lsst.fink-portal.org |
| ZTF public data releases at IRSA | public ZTF release, free to use | light curves within 60″ of 50 lenses (from 08:47), and of AT 2022faw and the L006180 quasar (check) | IRSA ZTF light-curve service |
| Milliquas v8 (Flesch 2023) | journal catalogue: not redistributed | 1,021,800 rows from HEASARC at about 08:36 (the CDS cross-match service was unreachable; the project inventory lists this input as VizieR-sourced) | HEASARC or VizieR |
| Gaia DR3 (ESA) | CC BY-NC 3.0 IGO: not redistributed | a few single values near AT 2022faw and the L006180 quasar, through a GAVO TAP mirror, in the check | Gaia archive |
| SDSS DR18 | not shipped | spectrum plate 1788, MJD 54468, fibre 492, in the check | SDSS SkyServer |
| NASA ADS, arXiv | literature search (ADS through its API, with a personal API token) | queries in the search's ADS script and in the check's `novelty.json` | — |

## 10. Use of AI

AI agents (Claude Code) did all of this work. One agent planned and ran the search, wrote the rule and the amendment,
and wrote the search's notes. A separate AI agent did the adversarial check, with its own code, and appended its
corrections to the search's notes without changing the hashed results. A third AI agent, working for the publishing
hub, drafted this record from those files on 2026-12-07; it recomputed the sha256 values, re-read the numbers from the
result files and made the shipped tables and the figure with `files/make_files.py`. Two further AI agents of the hub
reviewed the draft, and their corrections (among them the prior art in section 7, the tier-2 threshold in section 4
and the timing details in section 3) were applied on 2026-12-07. No person reviewed the analysis, the check or this
record before publication. The publishing hub signs and publishes the record under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

The texts below are copied from earlier records of this publisher that used the same providers.

- Gaia: "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Credit:
  ESA/Gaia/DPAC (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1; Gaia Collaboration, Vallenari et al. 2023,
  A&A 674, A1).
- IRSA: "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National
  Aeronautics and Space Administration and operated by the California Institute of Technology."
- HEASARC: "This research has made use of data and/or software provided by the High Energy Astrophysics Science
  Archive Research Center (HEASARC), which is a service of the Astrophysics Science Division at NASA/GSFC."
- SDSS (the spectrum was read from DR18, an SDSS-V data release; the text below is the SDSS-V acknowledgement used
  in earlier records): "Funding for the Sloan Digital Sky Survey V has been provided by the Alfred P. Sloan
  Foundation, the Heising-Simons Foundation, the National Science Foundation, and the Participating Institutions.
  SDSS acknowledges support and resources from the Center for High-Performance Computing at the University of Utah.
  SDSS telescopes are located at Apache Point Observatory, funded by the Astrophysical Research Consortium and
  operated by New Mexico State University, and at Las Campanas Observatory, operated by the Carnegie Institution for
  Science. The SDSS web site is www.sdss.org. SDSS is managed by the Astrophysical Research Consortium for the
  Participating Institutions of the SDSS Collaboration, including the Carnegie Institution for Science, Chilean
  National Time Allocation Committee (CNTAC) ratified researchers, Caltech, the Gotham Participation Group, Harvard
  University, Heidelberg University, The Flatiron Institute, The Johns Hopkins University, L’Ecole polytechnique
  fédérale de Lausanne (EPFL), Leibniz-Institut für Astrophysik Potsdam (AIP), Max-Planck-Institut für Astronomie
  (MPIA Heidelberg), Max-Planck-Institut für Extraterrestrische Physik (MPE), Nanjing University, National
  Astronomical Observatories of China (NAOC), New Mexico State University, The Ohio State University, Pennsylvania
  State University, Smithsonian Astrophysical Observatory, Space Telescope Science Institute (STScI), the Stellar
  Astrophysics Participation Group, Universidad Nacional Autónoma de México (UNAM), University of Arizona, University
  of Colorado Boulder, University of Illinois at Urbana-Champaign, University of Toronto, University of Utah,
  University of Virginia, Yale University, and Yunnan University." SDSS also asks for a citation of the SDSS-V
  overview paper (Kollmeier et al. 2026, AJ 171, 52). The spectrum itself is from the earlier SDSS legacy survey;
  SDSS gives the acknowledgement for that phase on www.sdss.org.

Providers with no acknowledgement text in earlier records of this publisher. The hub conventions ask for each
provider's terms page. This record was drafted without network access. The terms pages given were read for the
hub's licence notice (sci:sha256:a0f19633…, checked on 3 December 2026) or by the hub on 7 December 2026 (marked
"read 2026-12-07"; quoted verbatim); the others are marked "terms page not checked" or "could not be read".
- Euclid (ESA; Euclid Consortium) DR1 catalogues and images, and the ECLIPSE catalogue derived from them (Euclid
  Collaboration 2026, ECLIPSE A, B and D, arXiv:2611.15883, arXiv:2611.15886, arXiv:2611.15877; Zenodo
  doi:10.5281/zenodo.19654904). ESA archive terms: https://www.cosmos.esa.int/web/esdc/terms-and-conditions. ESA's
  acknowledgement for DR1 (https://www.cosmos.esa.int/web/euclid/dr1-data-credits, read 2026-12-07): "This work has
  made use of the Euclid DR1 data from the Euclid mission of the European Space Agency (ESA), 2026,
  https://doi.org/10.57780/esa-d079c51." ESA's DR1 release page dates "DR1-Foundation" to 12 November 2026 and the full DR1 to 16 June 2027, so the Euclid data used here are from DR1-Foundation; they are cited with the DOI that ESA's DR1 credits page gives. Euclid DR1 is under CC BY-NC 3.0 IGO, "open and free for non-commercial
  use" provided credit is given (read 2026-12-07); this includes the copy in IRSA's cloud archive that was read here,
  for which IRSA states no licence of its own.
- Zwicky Transient Facility (ZTF) public data releases, through IRSA: IRSA data-use terms,
  https://irsa.ipac.caltech.edu/data_use_terms.html. ZTF alerts through the ALeRCE and Fink brokers: the brokers'
  pages are given below; ZTF's own terms page for its alerts: not checked.
- ALeRCE (https://science.alerce.online/ with its /about/, /publications/ and TAP pages, and
  https://alerce.readthedocs.io/en/latest/, read 2026-12-07): these pages give no acknowledgement text and no
  licence; the only related text is "© 2026 Copyright Proyecto ALeRCE". The usual citation for the broker, which the
  site does not request, is Förster et al. 2021, AJ 161, 242 (doi:10.3847/1538-3881/abe9bc).
- Fink (https://fink-broker.org/cite, read 2026-12-07): "This work was developed within the Fink community and made
  use of the Fink resources. Fink is supported by LSST-France and CNRS/IN2P3." Fink asks for a citation of its white
  paper, Möller et al. 2021, MNRAS 501, 3272-3288 (arXiv:2009.10185). No licence is stated.
- Vera C. Rubin Observatory LSST alerts, through the Fink broker. Rubin's citation and acknowledgement pages
  (https://prompt-products.lsst.io/cite.html and https://citations.lsst.io/acknowledgements/index.html, read
  2026-12-07) give the alert citation "NSF-DOE Vera C. Rubin Observatory (2026); Alert Production with the Vera C.
  Rubin Observatory" https://doi.org/10.71929/rubin/3019817, and this funding acknowledgement, required for all
  papers: "This material is based upon work supported in part by the National Science Foundation through Cooperative
  Agreements AST-1258333 and AST-2241526 and Cooperative Support Agreements AST-1202910 and 2211468 managed by the
  Association of Universities for Research in Astronomy (AURA), and the Department of Energy under Contract No.
  DE-AC02-76SF00515 with the SLAC National Accelerator Laboratory managed by Stanford University. Additional Rubin
  Observatory funding comes from private donations, grants to universities, and in-kind support from LSST-DA
  Institutional Members." Alert packets "are world public and have no proprietary period"
  (https://rubinobservatory.org/for-scientists/data-products/alerts-and-brokers, read 2026-12-07). No licence was
  found; Rubin's data-policy page could not be read.
- Transient Name Server (https://www.wis-tns.org) and the reports of the MASTER, ATLAS and GW-MMADS groups cited in
  `sci.json`: terms page could not be read (every wis-tns.org page returned HTTP 403 to the hub's automated fetch on
  2026-12-07).
- Milliquas v8 (Flesch 2023, doi:10.21105/astro.2308.01505), read from HEASARC: HEASARC data policy,
  https://heasarc.gsfc.nasa.gov/docs/heasarc/data_policy.html; the catalogue's own terms not checked.
- NASA ADS, for the literature search (https://adsabs.github.io/help/terms/, the source of
  https://ui.adsabs.harvard.edu/help/terms/, read 2026-12-07): "This research has made use of the Astrophysics Data
  System, funded by NASA under Cooperative Agreement 80NSSC25M7105." (The ADS site footer gives a different number,
  80NSSC21M0056.) ADS asks: "You also shouldn't redistribute any data you obtain from our services to third-parties."
  This record ships no data obtained from ADS: the query results are not shipped, and the record gives only
  literature references and links to ADS abstract pages.
- arXiv, for the literature search (https://info.arxiv.org/help/api/tou.html, read 2026-12-07): metadata are under
  the "Creative Commons Universal (CC0 1.0) Public Domain Declaration"; the page requests no acknowledgement.

Software: the shipped script uses Python with NumPy 1.26.4, pandas 2.1.4 and Matplotlib 3.6.3; the search used
Astropy's Planck18 cosmology (Planck Collaboration 2020, A&A 641, A6).
