# Trigger-frame and early optical counterparts of gamma-ray bursts and fast X-ray transients in archival TESS 200-s full-frame images

> **Status.** A search of archival Transiting Exoplanet Survey Satellite (TESS) 200-s full-frame images for optical
> light at the times of gamma-ray bursts (GRBs) and Einstein Probe fast X-ray transients. It is a **detection and
> catalogue** result.
>
> **This is a DRAFT. It has not been submitted to a journal, and authorship is to be decided.** Nothing in it has been
> posted to GCN, TNS, ATel or AstroNote. The analysis is internally consistent and every number is mapped to its source,
> but it has **not** been through external peer review. Its verification is by internal automated adversarial agents
> (language-model skeptics) and red teams that share this project's data and code (§2.8); that is not independent in the
> way external referees are, and a vote certifies that a source is *real*, not that it is the *counterpart*. Several of
> the key new counterparts rest on **TESS-only positions** (their formal error bars understate the true position error),
> and two photometric comparisons are **in tension with published values** (GRB 241030A vs a published "> 17.5", §4.6;
> GRB 241104A vs a MASTER limit, §4.5). Two discrepancies are unresolved and disclosed in place (EP250827a is not the
> earliest detection — ATLAS detected the afterglow first, §4.6; the GRB 241030A 4–6 h TESS-vs-ground offset, cause
> unidentified, §2.3(iii)/Appendix B). Results tagged "deep-dive only" or "[unverified]" were not adversarially
> reviewed. This is a genuine, internally-checked catalogue, not a referee-ready paper.
>
> **Licence / third-party data.** This bundle ships only our own derived products (the catalogue, light curves, figures
> and code) and free-to-redistribute inputs (all science rests on public TESS full-frame images from MAST). Restricted
> third-party catalogue values (Gaia, VSX, SIMBAD, VizieR-sourced) are **not** redistributed: calibrator Gaia colours
> and a few vetting values are replaced by identifiers plus the re-fetch scripts already in the shipped code. This
> follows the SCI licence policy of 3 December 2026. See "Data and code availability" for the per-file inventory.
>
> **Relation to published SCI records.** This paper builds on, and shares events with, three records this project has
> already published, each cited in `sci.json` with the relation "uses":
> (i) the **TESS GRB/FXT trigger-frame census** (`sci:sha256:0453600a…`) — the 55-event targeted sample of §§2–4 *is*
> that census; the counts agree (55 catalogued events, 10 positive controls, 9+1 trigger-frame detections). What this
> paper adds is the uniform re-measurement of every magnitude on one photometric scale (§2.3), the blind search of 113
> poorly-localised bursts (§2.5, with probable counterparts GRB 230309A and 261026B), and the paper-level synthesis and
> figures; no census number changes.
> (ii) the **sub-2-s flash limits** record (`sci:sha256:49d7356e…`) — the §5 flash non-detection and its 90 % rate limit
> are reported from it; its survey code is not re-shipped here.
> (iii) the **FRB optical-limits** record (`sci:sha256:ea55a1df…`) — the §5 FRB 20220912A non-detection is reported from
> it; its search code is not re-shipped here.
> This project's other published records (the Psyche/IPN, 2004 SGR 1806−20 giant-flare, EP/XRT 200515 and SPHEREx-afterglow
> records) concern different instruments or sources and are **not** used here: the IPN boxes in §2.5 come from public GCN
> and Ioffe products, the only magnetar limit here is SGR J1745−2900 (not 1806−20), there is no XRT 200515 or SPHEREx
> content, so none of those is cited.

**DRAFT - NOT SUBMITTED - authorship TBD.** Nothing in this draft has been submitted, posted or sent to anyone
(no GCN, TNS, ATel or AstroNote). Results marked "deep-dive only, not adversarially verified" or "[unverified]"
were not reviewed by the skeptic or red-team process. References were checked against NASA ADS and, where a
claim depends on the text, against the published full text (2026-11-26; notes/grbpaper_litverify.md). Every number is mapped to its source file in `results/grbpaper/numbers.csv`. This
revision applies the corrections of two internal fact checks (`notes/grbpaper_check_numbers.md`,
`notes/grbpaper_check_claims.md`) and of later verification lanes: a re-measurement of every census and
Table 1 magnitude on one photometric scale (`notes/grbpaper_photscale.md`), checked by an independent
re-implementation (`notes/grbpaper_check2.md`), extended to the light curves, light-curve numbers and blind-search
limit (`notes/grbpaper_deepuniform.md`) and tested against spectrophotometric standards and ground photometry
(`notes/grbpaper_groundscale.md`), with the light-curve numbers re-measured again independently
(`notes/grbpaper_check3.md`); a reconstruction of the census selection
(`notes/grbpaper_census_selection.md`); and a literature check with a positive control for the jitter clock
(`notes/grbpaper_litverify.md`). Every change, and every point where we disagree with a checker, is logged in
`results/grbpaper/fix_log.md`.

The per-lane verification notes, the number-to-source map (`numbers.csv`) and the change log (`fix_log.md`) named
above are the project's internal records; they are **not shipped** in this bundle (the number map and a few notes
quote restricted-catalogue values). The shipped code and data (see "Data and code availability") reproduce every
result, number and figure, and the adversarial-verification outcome for each event is shipped as a vote table
(`files/data/verification_votes.csv`, counts only). In this bundle, code referred to throughout as `code/...` is
shipped under `files/code/...`, and data referred to as `results/grbpaper/...`, `results/census/...` or
`results/verdicts_all.md` is shipped (or summarised) under `files/data/...`.

## Abstract

We searched archival TESS full-frame images (FFIs) taken at 200-s cadence for optical emission at the times of
gamma-ray bursts (GRBs) and Einstein Probe (EP) fast X-ray transients. A targeted census covered all 55
catalogued events with error radii ≤ 180″ that were on TESS silicon, with FFI data, at the trigger time (all in
Sectors 58–110, October 2022 to November 2026; 45 science events and 10 positive controls), and a blind search covered the coarse error regions of
113 poorly localized bursts in Sectors 56–110 (23,803 deg² effective), calibrated with 64 null triggers. Each
detection claim was reviewed by three automated adversarial verifiers (language-model agents working from the
project's data and code; a vote certifies that a source is real, not that it is the counterpart), and the two
TESS-only counterparts by red teams. In the census, light is detected at ≥ 5σ in the 200-s frame that contains the
trigger for 9 of the 43 events with a trigger-frame measurement, and marginally (3.8σ) for a tenth, GRB 260614B; one of
the nine, GRB 231106A, entered the census through a position that TESS itself provided (without it, 8 of 42 at
≥ 5σ). Every census, Table 1 and light-curve magnitude was re-measured on one photometric scale tied to catalogued (TIC-8) stars, on which the trigger-frame
detections span T = 12.81–17.35. Synthetic photometry of 33 spectrophotometric standards shows that this scale is
0.05 ± 0.02 mag fainter than the Vega-based TESS magnitude, which the nominal TESS zero point reproduces to within
about 0.03 mag; the 0.07–0.30 mag field-to-field spread between star-tied and nominal values comes mostly from
neighbour light in the nominal-scale values quoted here. Six of the ten (one of them the marginal GRB 260614B) have no TESS publication, including GRB 251002A
(z = 2.178; T = 12.81, or 12.72 on the nominal zero point, the brightest CRM-trimmed 200-s trigger-frame mean of any
TESS GRB as of 2026-11-26), GRB 250725A (z = 5.26; T = 13.78, nominal 13.60) and the onset of EP260518a/AT 2026ndp (z = 2.28) inside the frame of the unlocalized Konus-Wind burst
GRB 260518A, an association that rests on timing. For GRB 241030A our trigger-frame detection (T = 16.08 on the nominal zero point, 12σ)
differs from a published "> 17.5"; Swift/UVOT had already detected optical emission inside this frame. The blind
search finds sources switching on in the frame containing T0 for five GBM- or IPN-localized bursts: probable
counterparts of GRB 230309A (inside its 0.20 deg² IPN box; per-event chance ≲ 6×10⁻⁵ at 95%, limited by the size of
the null sample) and GRB 261026B (the source is confirmed by a public ZTF alert; the association rests on timing
and the GBM region), candidate counterparts of GRB 250606A and GRB 230524.357 whose association is unproven, and a
tentative GRB 260316B. As a population these onsets are not a statistically significant excess over the null. A
200-s frame cannot show whether this light is prompt emission or a very early afterglow, and none of our detections
demonstrates gamma-ray-tracking optical emission. We find no astrophysical optical flash shorter than 2 s in all
20-s target data from Sectors 56–108 (90% upper limit 3.6×10⁻³ deg⁻² day⁻¹ above 3,510 Jy ms, excluding the
cut-tuning sectors and conservatively counting two survivors classed as glints) and no optical emission from
FRB 20220912A in Sector 57 (stacked limit T > 19.55 per burst frame for emission lasting ≳ 4 s). Several
detections already appear, uninterpreted, in a public automated TESS-GRB candidate listing, and GRB 240207A was
independently reported to TNS (AT 2024aikd); we state the novelty of every result explicitly.

## 1. Introduction

The Transiting Exoplanet Survey Satellite (TESS; Ricker et al. 2015) images a 24°×96° strip of sky
continuously for 27.4 d (two 13.7-d orbits) per sector. Since Sector 56 (September 2022) its full-frame images are
200-s sums of 2-s detector reads, which makes TESS a wide-field optical monitor of whatever happens in its field
at the moment of a high-energy trigger, with no slewing delay. Bursts that fall on TESS silicon are therefore
observed before, during and after the gamma rays, with a uniform cadence and a stable point-spread function.

TESS observations of GRBs are an established niche. Smith et al. (2021, arXiv:2102.11295) measured the afterglow
of GRB 191016A in 1800-s FFIs (Sector 17), with the brightest TESS point at T0+2589.7 s, and estimated about one
GRB afterglow per year above the TESS limit. Fausnaugh et al. (2023, RNAAS 7, 56; arXiv:2303.07319) detected a
prompt component of GRB 230307A at T = 14.49 in a single 200-s FFI. Jayaraman et al. (2024, ApJ 972, 162;
arXiv:2308.05148, "J24") searched the 22 Swift-XRT-localized GRBs that fell in the TESS field in Sectors 1–69,
detected optical emission from nine and analysed eight (GRB 191016A, published by Smith et al. 2021, was excluded).
Their Table 4 lists six bursts whose TESS frame containing the trigger shows flux "that could be consistent with
prompt emission" (GRB 200412B, 200901A, 210204A, 220623A, 230307A and 230903A; the table caption says five). Jayaraman
et al. (2025, ApJ 991, 2; arXiv:2507.06285, "J25") compared gamma-ray and optical spectra for 24 bursts (the J24
sample without GRB 210222B, which fell in a data gap, plus GRB 231106A, 241030A and 241030B). The TESS-GRB team (the
authors of these papers) has also issued 11 GCN
circulars between 2019 and 2026. A public, automated candidate pipeline ("Fermi-TESS GRBs",
dentalfloss1.github.io/tess-fermi-results) lists candidates for Fermi-GBM bursts, other GRBs and EP events. Its pages
name no author or institution, and its GitHub repository (dentalfloss1/tess-fermi-results) has no licence. TESSELLATE (Roxburgh
et al. 2025, AJ 170, 186; arXiv:2502.16905) searches every FFI for transients, and Roxburgh et al. (2024, ApJ 963, 89;
arXiv:2307.11294) searched TESS data inside the reported error regions of the 1444 GRBs up to February 2023,
69 of which had coincident TESS observations, and found 11 candidate afterglows (three high-likelihood). Ridden-Harper et
al. (2026, arXiv:2608.17242) reported AT 2020afjz, the first fast extragalactic transient discovered by TESS. Most
relevant here, N. Rotundo reported a TESS archival afterglow of GRB 240207A to TNS as AT 2024aikd on 2026-10-24
(2026TNSTR4264....1R).

All of this work uses FFIs only. Onboard cosmic-ray mitigation (CRM) trims the brightest and faintest read of each
pixel in every 20-s group of the 120-s and 200-s products, so a frame mean is a lower limit for spiky light and a
flash confined to a single 2-s read is deleted (HEASARC CRM primer); J24 (Appendix) correct frame means by
assuming that the optical light tracks the gamma-ray light curve. In this Letter we (i) run a uniform,
null-calibrated search of the 200-s FFIs at the times of GRBs and EP transients from Sector 56 onward, both at known
positions and blindly inside coarse GBM and IPN regions, (ii) subject every claim to internal adversarial review,
(iii) state each result's novelty against the public record as of 2026-11-26, including the automated TESS-GRB
listing, and (iv) note, in Appendix A, which parts of the onboard sums can be combined without a light-curve model
(a technique that drives no result here and whose novelty we have not checked).

## 2. Data and method

### 2.1 TESS products and onboard cosmic-ray mitigation

TESS reads its detectors every 2 s and stores sums of reads (notes/CONTEXT.md):

* **20-s target pixel files**: sums of 10 reads, with no CRM;
* **120-s target stamps**: 60 reads in 6 groups of 10; the maximum and minimum read of each pixel in each group
  are dropped, leaving 48;
* **200-s FFIs** (since Sector 56; 1800 s in Sectors 1–26 and 600 s in Sectors 27–55): 100 reads in 10 groups,
  80 retained.

Every 20-s target also has a trimmed 120-s stamp of the same pixels. Three consequences follow. A flash confined
to one 2-s read is removed pixel by pixel from the 120-s and 200-s products, so only 20-s data can see sub-2-s
flashes. A smooth source is retained at the 80% level that the calibration already assumes. A spiky source is
under-represented by an amount that depends on its light curve within each 20-s group, so recovering a "prompt"
brightness from an FFI requires a model of the optical light curve; J24 and J25 assume it tracks the gamma rays.

### 2.2 Model-free sub-exposure windows (Appendix A)

Differences between 2-min stamps and FFIs isolate exact 40–80-s windows without a light-curve model, and 20-s data
bound the brightest 2-s read (Appendix A). Both need a stamp at the position, and none of the 17 GRB/EP detections
in the census had one, so the technique drives no detection here. We use it only for the 80-s timing of
stellar-flare onsets (§ 5) and the extreme-read particle-hit test of the 20-s survey (§ 5).

### 2.3 Timing and photometry

We place every product on spacecraft time, TSTART − BARYCORR for FFIs; the deep dives also propagate the gamma-ray
trigger time to TESS with its JPL Horizons ephemeris (corrections of at most 0.64 s here). Re-analysing seven published TESS-team events showed why this matters
(results/deepdive/Re_analysis_vs_published_TESS_results/key_numbers.json): SPOC header times are barycentred for
the CCD reference direction, which differs from the GRB direction by −38.8 to +24.5 s, and comparing an
un-barycentred trigger time with header BJD misplaces T0 by −57 to +494 s, which would put it in the wrong FFI for 6
of the 7 events. TICA time stamps run 1.91–1.97 s later than SPOC's.

Photometry is forced PSF photometry on difference images against a median of pre-trigger frames, with empirical
noise from off-window frames (code/tesslib). Magnitudes use the TESS band (600–1000 nm, Vega-like; T = 0
corresponds to 2,583 Jy; T_AB ≈ T + 0.37). Because the census, blind-search and deep-dive pipelines tied their
zero points in different ways, every census and Table 1 magnitude in this paper (including the blind-search rows of
Table 1) was re-measured with one recipe, the uniform scale (results/grbpaper/photscale/; notes/grbpaper_photscale.md; Appendix B). It uses SPOC
calibrated FFIs; a reference that is the per-pixel median of good frames from T0 − 0.35 d to T0 − 0.025 d, so that
no afterglow light enters it (where fewer than 40 such frames exist, the code extends the window to T0 − 0.7 d, as
for GRB 250725A, and then adds frames from T0 + 0.6 d to T0 + 0.9 d, as for GRB 260614B and EP260518a; 131 of the
132 reference frames of EP260518a are post-trigger frames that contain its afterglow, which makes its uniform
values about 0.02–0.04 mag too faint); a Gaussian-PSF estimator (σ = 0.8 px) forced at the declared position on 21×21-px
difference images with a plane removed; a baseline and noise from the running median and MAD of the reference
frames within ±0.1 d, with the noise scaled up by √(B/B_ref) in stray light; and a per-frame zero point tied to
25–119 (median 82) TIC v8.2 stars in the same image with 8.5 < T < 13 and 0.2 < BP − RP < 2.8, inside the range −0.2 < BP − RP < 3.5 for
which Stassun et al. (2019, § 2.3.1) call their Gaia-based T relation valid (it degrades for BP − RP > 2), measured with the same estimator. The field zero point is the intercept of a
fit of the star zero points against 1/flux, which removes the background and crowding bias of photometry on direct
images. The scatter per star is 0.037 mag (median) and the tie uncertainty 0.015 mag (median; 0.004–0.121, largest
in the Galactic-centre field). The colour term, −0.019 ± 0.003 mag per mag of BP − RP, moves the zero point by
0.004 mag at afterglow colours and is not applied. The systematic error of a single value relative to the TIC magnitudes of the calibrators is therefore
about 0.016 mag (median), which replaces the ±0.2 mag adopted in an earlier version of this draft; it does not
include the uncertainty of the TESS-band scale itself, discussed next. On this star-tied
scale a source is fainter than on the nominal TESS zero point (15,000 e⁻ s⁻¹ at T = 10, T = 20.44 − 2.5 log F, in an
r = 5 px aperture) by 0.116 mag (median over 43 fields; 0.066–0.301), in every field, consistent with the
0.08–0.19 mag (median 0.12) that the re-analysis of seven published TESS-team events found; we give each value on
both scales, the nominal one in parentheses. Neither scale is exactly the Vega-based TESS magnitude (T = 0 for Vega; Sullivan et al. 2015), which we tested in
three ways (notes/grbpaper_groundscale.md). (i) For 33 CALSPEC spectrophotometric standards with 0.2 < BP − RP < 2.8,
synthetic photon-counting T, computed with the TESS response function (v2.0) and the CALSPEC spectrum of Vega (Bohlin et al. 2020), is
0.049 ± 0.002 mag brighter than TIC-8 Tmag (robust scatter 0.007 mag; 0.064 with an older response curve), and 12
isolated standards measured in the FFIs with our estimator are 0.057 mag (median of 15 measurements) brighter
in synthetic T than the zero point of the TIC stars around them implies; the star-tied values are therefore
0.05 ± 0.02 mag too faint on the Vega-based system. (ii) The nominal zero point is a pre-launch throughput prediction
("∼15,000 e⁻/s for a star of TESS magnitude 10", which "photometric measurements … confirm … to a few percent";
Vanderspek et al. 2018, § 7.1; 20.44 ± 0.05 in Fausnaugh et al. 2021). Anchored on the standards themselves, the
r = 5 px aperture zero point is 20.456 (median of 14 FFI measurements; 20.447 from TIC stars in six uncrowded census
fields after the 0.049 mag offset), and 20.47 for the total flux (the median radial profiles of 45 bright isolated
stars add 0.013 mag between 5 and 12 px), i.e. about 15,400 e⁻ s⁻¹ at T = 10: the nominal value is about 3% low, and
nominal magnitudes of point sources are about 0.03 mag too bright. (iii) Ground r, R and
SVOM/VT_R photometry of GRB 241030A (GCN 37957, 37958, 37960, 37965) and 251002A (GCN 42062, 42065) within 2 h of the
trigger, converted to the TESS band (β = 0.9 ± 0.4
and 1.0 ± 0.3, Cardelli et al. 1989 Galactic extinction), gives TESS minus ground of −0.001 ± 0.040 mag on the
Vega-based scale, +0.048 ± 0.040 on the star-tied scale and −0.093 ± 0.040 for the nominal-scale values quoted here
(six epochs); later epochs of GRB 241030A (4–6 h, TESS flux below 35 e⁻ s⁻¹) disagree with every scale by 0.17–0.34 mag
in the same direction, for reasons not identified. The 2-h cut was chosen after that disagreement had been seen; all 12 epochs give −0.112 (Vega-based), −0.063 (star-tied) and −0.221 mag (nominal), with reduced χ² 2.0–2.6, so the standards (i) remain the primary evidence. The 0.066–0.301 mag range of the star-tied minus nominal offset
tracks crowding (Spearman ρ = 0.58, p = 1×10⁻⁵, against the calibrators' TIC contamination; 0.11 mag in 23 uncrowded
fields and 0.19 in 8 crowded ones): it is mostly neighbour light in the r = 5 px nominal conversion, not an uncertainty
of the star-tied scale. To place a star-tied value of this paper on the Vega-based T, subtract 0.05 ± 0.02 mag. The TESS team's published magnitudes are on the nominal scale: the nominal-scale values of the
uniform reduction reproduce the four frame-matched published detections with SNR ≥ 8 (GRB 230307A, 230903A,
231106A and 241030B) to +0.05 ± 0.05 mag, and the re-analysis's nominal aperture photometry reproduced them to
−0.001 ± 0.033 mag; SPOC and TICA pixels agree (median flux ratio 0.999 over 184 frames). Comparisons with
published values are therefore made nominal against nominal. On 447 held-out pre-trigger frames the uniform noise
model gives a robust SNR scatter of 1.06; in strong stray light (EP260518a, GRB 260614B, 250725A, EP260628a) the
uncertainties depend on the noise model by a factor of about 1.5 or more. The deep dives' own values, quoted in § 4
where they add information, are on their own zero points; § 4 gives the uniform value beside them, and Figures 1–3, the § 4 light-curve numbers (later frames, binned values, decay indices) and the blind-search limit of § 2.5 come from the same recipe extended beyond frame +8, with the per-frame zero-point term applied to every frame (results/grbpaper/deepuniform/).

### 2.4 Targeted census

The census (results/census/census_table.csv; notes/census_catalog.md) contains every GRB, EP fast X-ray transient
and SGR burst triggered during TESS Sectors 56–110 (to 2026 November 13) with a reported error radius ≤ 180″ that
was on TESS silicon, with FFI data, at the trigger time, plus 10 positive controls (GRB 230307A and 9 X-ray-triggered stellar flares). For each we measure the frame
containing T0 (the "trigger frame"), the following frames and binned afterglow light curves. A detection in the
trigger frame is classified "detected trigger frame"; a null trigger frame followed by a detection starting in the
next frame (within about 10 min of T0) is "detected early optical". Trigger-frame limits are conservative 3σ limits
(measured flux if positive plus 3σ). The trigger-frame criterion is a convention: whether the gamma rays fall in the
frame containing T0 or straddle two frames depends on where T0 falls in the 200-s cadence, so Table 1 also gives
which part of the high-energy emission each frame contains.

The input list is a merged catalogue of 1,979 high-energy events triggered between 2022 September 1 and 2026
November 20. It draws on GCN circulars to GCN 46320, the Fermi-GBM burst and trigger catalogues, the Swift GRB
table and BAT notices, catalogued magnetar positions and EP stellar-flare circulars (data/catalogs/he_events.csv).
Four cuts select the census (results/grbpaper/census_cutflow.csv; the cut flow below): (1) a reported error
radius ≤ 180″ (90% radius for Swift, EP and SVOM; half the longest dimension of IPN boxes), or a magnetar burst or
stellar flare located at its catalogued source; (2) a trigger time inside the FFI span of a sector; (3) a position
on a CCD science area at least 2 pixels from its edge; and (4) an FFI exposure on that CCD within ±300 s of the
trigger. The trigger fell inside an exposure for all 55 survivors. Three events were lost to data gaps
(GRB 250807B and two EP stellar-flare triggers). No cut was made on Earth or Moon angle, scattered light,
data-quality flags, extinction, fluence or duration. Setting aside the 10 positive controls and 2 events without a
usable measurement (GRB 250520A, saturated by scattered light, and a GBM trigger wrongly attributed to
SGR 0526−66) leaves 43. The list was built interactively, not by a project script; rerunning the cuts on the same
inputs (code/grbpaper/census_selection/) reproduces the 55 events exactly, with the same sector, camera and CCD.
The 180″ threshold is the boundary with the blind search (§ 2.5), which takes every burst with a larger error;
loosening it to 1° would move 7 bursts, all already in the blind search, into the census.

| Step | Cut | Events left |
|---|---|---|
| 0 | catalogue: triggers 2022 Sep 1 to 2026 Nov 20 | 1,979 |
| 1 | error radius ≤ 180″, or magnetar burst or stellar flare at its catalogued source | 943 |
| 2 | trigger inside the FFI span of a TESS sector | 928 |
| 3 | on a CCD science area, ≥ 2 px from its edge | 58 |
| 4 | an FFI exposure on that CCD within ±300 s of the trigger | 55 |
| 5 | positive controls set aside | 45 |
| 6 | no usable trigger-frame measurement set aside | 43 |

Of five on-silicon events that a literature review lists as missing, three (EP240930a, EP250109a, EP260128a) are
census GRBs under other names. EP250908c lies 1.0 pixel beyond the last science column. GRB 230723A has an IPN
box entirely off silicon; its only arcsecond position, an SPT-3G millimetre transient, was ruled inconsistent with
that box (GCN 34309). Two selection effects matter for the detection fraction. First, GRB 231106A is a GBM-only
burst whose sole arcsecond position is the TESS team's own counterpart (GCN 35047), so it entered the census
because TESS detected it. Second, 27 of the 43 catalogue positions come from reported optical, UV or radio counterparts; 9 of
these 27 show light in the trigger frame (8 at ≥ 5σ on the uniform scale), against 1 of the 15 events with
X-ray-only positions. Three of the 27 were candidates later found to be unrelated or not real (GRB 240703A,
GCN 36820; GRB 241104A, GCN 38093; EP250806a, GCN 41255), and that of GRB 231106A is the TESS detection itself;
with the X-ray positions, which also pass the cuts, in place of the three retracted candidates, the split is
8 of 24 against 2 of 18. The census fraction is therefore a fraction of well-localized events, biased towards optically bright
ones, not of all bursts on silicon. The 43 measured science events are heterogeneous: 30 GRB-named events, one of
which, GRB 250827A, is really the EP fast X-ray transient EP250827a with no gamma-ray detection; a blazar flare
that triggered as GRB 241206B; 11 EP fast X-ray transients, two of them analysed at a wrong position (EP250806a
and EP261015a); and one Galactic-Centre magnetar burst.

### 2.5 Blind search in GBM and IPN regions

For 114 bursts with only coarse localizations we searched every CCD that overlaps the region (406 CCD jobs, 398
successful; code/widefield/; notes/widefield.md). Regions are IPN 3σ boxes or annuli from the Ioffe HEALPix maps
where they exist, ECLAIRs/BAT circles, and otherwise a GBM circle of radius 1.42 √(σ_stat² + 3.7²) degrees capped
at 25°. These circles hold only about 50–60% of the GBM probability, and the median on-silicon coverage of a region
is 40%, so the search is incomplete. For each job we difference the calibrated FFIs from T0 − 1.5 h to T0 + 1 h
against a median of pre-burst frames, remove a smooth background, run a PSF matched filter normalised by its own
robust scatter, and fit every peak ≥ 5σ inside the region. A source must reach forced-PSF SNR ≥ 6, be point-like
(not narrower than the local stars and not elongated), be absent before T0 − 1,200 s, be stationary to 1 px, lie
off bright stars and saturated columns, and sit in a frame that is not noisy (≤ 100 peaks ≥ 7σ per Mpix). The
median trigger-frame 3σ limit over the search is T = 17.92 (10–90%: 17.28–18.11) on the pipeline's nominal zero point and noise model; re-measured with the uniform recipe of § 2.3 (one CCD per event, median of 12 random positions in the searched region; results/grbpaper/deepuniform/blindlim_summary_random.json) it is T = 18.05 (10–90%: 17.41–18.31; 112 events), or 17.91 on the nominal scale (per CCD, nominal minus pipeline has median +0.05 mag), so the difference is the star-tied zero point, not the noise, and the effective area is
23,803 deg². GRB 251013A could not be searched (too few reference frames), so 113 events were searched.

### 2.6 Vetting

Survivors are vetted against the four known impostor classes:

* **Asteroids.** SkyBoT and JPL SB-Ident with TESS as the observer (a geocentric query is wrong by up to ~400″ of
  parallax for main-belt objects), rejecting any asteroid with V < 20 within 120″; stationarity over later frames.
* **Glints and "fireflies".** A camera-wide test for swarms of sunlit debris (new blobs and trails across all
  CCDs of the camera) for every source with SNR ≥ 20; in the 20-s survey, sight-line intersection with the sunlit
  geostationary belt.
* **Particle hits.** PSF width and shape against the stars at the same sub-pixel phase; persistence beyond one
  frame; raw (uncalibrated) FFIs; and, where 20-s data exist, the extreme-read ratio, which tells whether the light
  fell in a single read.
* **Variables and flares.** Gaia DR3 (Gaia Collaboration, Vallenari et al. 2023) neighbours (reject if a G < 17 star lies within 1.5 px and the new
  flux is < 3× the star, or a red star with BP − RP ≥ 1.8 and G < 20 lies within 1.5 px and the new flux is < 100×
  the star), VSX and SIMBAD, and the whole-sector light curve at the position.

The verifiers found two bugs in the blind-search vetting: the Gaia check silently accepted VizieR error pages as
"no stars" in 13 of 34 evidence files, and the "SkyBoT from TESS" query was in effect geocentric. For every
surviving candidate both checks were redone independently. These automatic cuts were applied only in the blind
search; census candidates, whose positions were fixed in advance, were vetted case by case, and one of them
(GRB 240703A, § 4.4) would fail the blind-search red-star rule.

### 2.7 False-alarm rates

The blind search was run identically on 64 fake triggers at random times on the same sectors and CCDs (113 CCD
jobs, 14,679 deg² effective). The cumulative rate of null sources passing every cut is 194 per 1000 deg² per trigger
at SNR ≥ 6 and 37.9 at SNR ≥ 10; for persistent sources (≥ 3σ in the next frame) it is 22.6 and 0.409 (Figure 5). No
persistent null source exceeds SNR 12.3, while single-frame null flashes reach SNR 85. The per-event false-alarm
probability is FAP = 1 − exp(−rate × area) at the candidate's SNR, with a factor 2 for choosing between the
all-source and persistent classes. Where the null has no counts (every persistent candidate above SNR 12.3) we use a
one-event bound, so those FAPs are null-limited: about 0.01 for an 80-deg² region. The FAPs of GRB 261026B,
250606A and 230524.357 (0.0106–0.0116) all sit at this floor, so they cannot rank these sources and are not measured
significances. In-sample, 11 of the 64 null triggers (17%) have a source at FAP < 0.1, 4 (6%) at < 0.05, 1 (1.6%) at
< 0.02 and none at < 0.01. Scaled to the 113 searched events this predicts about 19, 7, 2 and < 1 events; we observe
23, 12, 8 and 1. These excesses are not significant: the expectation at FAP < 0.02 rests on one null trigger, and a
conditional binomial test (8 of the 9 triggers with a source at FAP < 0.02 are real events, against a fraction
113/177 expected) gives p = 0.11, and 0.26 and 0.40 at FAP < 0.05 and < 0.1. Three of the 8 real events at FAP < 0.02 are
false alarms that the skeptics rejected 0/3 (a glint for GRB 231012A, a single-frame flash for GRB 260624A and a
source switching on 450 s after T0 for GRB 260522B), against about 2 expected in total, and the verifiers found that
real data hold more long-lasting sources starting outside the trigger frames than the null predicts (7 against 0
above SNR 12.3). The null therefore under-predicts false alarms at the low-FAP end, and floor-level FAPs for
persistent sources are probably optimistic by a factor of about 2. Onset timing gives no significant population
signal either: of the 19 persistent sources with FAP < 0.1, 6 switch on in the frame containing T0 or the next one,
against 26% of persistent null sources (binomial p = 0.38; search frames span T0 − 300 s to T0 + 600 s;
results/grbpaper/fix/onset_test.json). The one suggestive pattern was found a posteriori: all 5 real persistent
sources brighter than SNR 20 (GRB 230309A, 261026B, 250606A, 230524.357 and 240207A) switch on in one of those two
frames (p ≈ 1–4×10⁻³ for that threshold, before any allowance for having chosen it), while all 7 between SNR 12.3
and 20 switch on elsewhere. A low FAP alone does not make a counterpart; an independent detection or a small
(IPN-sized) region does.

Eight known counterparts were searched blind inside artificial circles of 28–194 deg² offset from the true
position (results/widefield/control_recovery.csv). Six were the top-ranked source in their circle. The faint
GRB 250901A flash ranked 6th (FAP 0.29), so a ~7σ counterpart is not recoverable blind in a GBM-sized region, and
EP260518a was lost in strong stray light (trigger-frame limit T = 15.15 against a source at T ≈ 13.5).

### 2.8 Adversarial verification and novelty checks

Every new detection claim went to three skeptics with novelty, instrumental and astrophysical lenses. The skeptics
and the red teams were automated reviews run inside this project by language-model agents, each given the claim,
the project's data products and code, and instructions to refute it. Many re-measured the data with their own
code, but they share the project's data access, the tesslib library and the claim's framing, so they are not
independent in the way external referees are. A vote records whether the agent judged the source real
(astrophysical, not instrumental); it does not certify that the source is the counterpart, and several sources with
3/3 votes have associations that every lens called unproven (§ 4.1). Table 1 therefore gives the votes and,
separately, our assessment of each association. A claim is kept with at least two votes (results/verdicts_all.md).
In the census, 18 detection claims were verified: 16 survived and 2 were rejected (GRB 250215A, 0/3; GRB 250516A,
1/3); the published detection of GRB 250502A was not verified. In the blind search, the 13 lowest-FAP sources
(FAP ≤ 0.048) were verified; the other 15 with FAP < 0.1 were classified by the pipeline author, without skeptics,
as single-frame flashes or as persistent sources that began well before or after T0. Red teams examined the two
TESS-only counterparts (GRB 240703A and 241104A). Results that the single-event deep dives added later (the
CRM-corrected luminosities, the GRB 250725A pointing-jitter clock and the EP260518a timing annulus) were never
reviewed adversarially and are marked as such.

Novelty was checked on 2026-11-20 (results/novelty_final.csv; notes/novelty_final.md) and refreshed on
2026-11-26 up to 06:30 UTC (results/grbpaper/novelty_refresh.csv; notes/grbpaper_novelty.md) against: GCN
circulars to 46370; TNS 60″ cones and object pages; arXiv metadata (to papers created 2026-11-24), ADS full text
and OpenAlex; ATel (RSS feed only, because the website returned HTTP 500) and AstroNotes; and the automated TESS-GRB
listing ("Fermi-TESS GRBs"; § 1), including its rejected ("flagged") candidates. No claim changed status between the two
checks. Coverage gaps: arXiv postings of 25–26 November and very recent ADS full text are not covered, and TNS
cannot be searched by who submitted follow-up photometry to someone else's object.

## 3. Results

Table 1 lists the detections discussed in this paper, in five groups: (A) blind-search sources that switch on in the
frame containing T0, (B) light in the frame containing T0 in the census, (C) early optical detections with an empty
trigger frame, (D) reproductions of published TESS-team detections, and (E) GRB 240207A, which the skeptics
rejected (1/3) as a new counterpart and which we list only for comparison with AT 2024aikd. The "Skeptics" column
counts votes that the source is real; the "Association" column is our separate assessment of whether it is the
counterpart. GRB 250502A (group D) was not verified. Figures 1–3 show the light curves, Figure 4 the
trigger-frame brightness against gamma-ray fluence and Figure 6 (Appendix B) the photometric calibration.

<!-- TABLE1 START -->

| Event | Date | T0 (UTC, source) | S/cam/ccd | RA (deg) | Dec (deg) | sigma (") | T0 frame (s) | T, T0 frame | Peak T | Peak frame (s) | gamma rays in T0 frame | E(B-V) | A_T | Skeptics: source real | Association | Novelty (as of 2026-11-26) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **A. Blind-search sources with onsets in the frame containing T0 (GBM/IPN regions; candidate localizations)** | | | | | | | | | | | | | | | | |
| GRB 261026B | 2026-10-26 | 07:21:12.38 GBM | 109/1/2 | 63.81645 | -6.47424 | n.q.^a^ | -129..+71 | 16.37 (16.25) | 14.62 (14.50) | +71..+271 | all (GBM T90 28 s) | 0.053 | 0.10 | 3/3 | probable | new: first identification as the counterpart (public ZTF alert ZTF26acdbupk) |
| GRB 230309A | 2023-03-09 | 12:32:18.67 KW | 62/4/2 | 88.72330 | -62.54820 | 1.3 | -21..+179 | 15.58 (15.46) | 15.58 (15.46) | -21..+179 | all (KW -6..+63 s) | 0.045 | 0.08 | 3/3 | probable (in IPN box) | new |
| GRB 250606A | 2025-06-06 | 04:28:41.8 GBM | 93/3/4 | 32.74837 | -79.78994 | 1.3-3 | -157..+43 | 15.87 (15.76) | 15.87 (15.76) | -157..+43 | GBM T90 6.3 s all; KW soft pulses ~+100..+130 s in next frame | 0.073 | 0.13 | 3/3 | candidate | new candidate localization and interpretation (detection in pipeline flagged bucket, 2.4") |
| GRB 230524.357 | 2023-05-24 | 08:34:31.5 GBM | 65/3/4 | 170.97455 | -88.65616 | 1.2 | -157..+43 | 15.79 (15.68) | 15.79 (15.68) | -157..+43 | all (GBM T90 11 s) | 0.091 | 0.16 | 3/3 | candidate | new candidate (GCN 33866: MASTER limits 3.2 deg away, no constraint) |
| GRB 260316B | 2026-03-16 | 17:12:52.68 GBM | 101/4/2 | 321.57620 | -79.39960 | 3 | -19..+181 | 17.20 (17.11) | 17.20 (17.11) | -19..+181 | all (~2-s pulse) | 0.173 | 0.31 | 2/3 | tentative | new, tentative |
| **B. Light in the frame containing T0 (targeted census, deep dives)** | | | | | | | | | | | | | | | | |
| GRB 251002A | 2025-10-02 | 20:14:51.01 GBM | 97/1/4 | 13.90815 | -5.56698 | 0.37 | -132..+68 | 12.81 (12.72) | trig. |  | all (98-103% of GBM net counts) | 0.045 | 0.08 | 3/3 | secure (VT position) | listed (uninterpreted) as automated PASS candidate (3.7"); position, per-pixel CRM simulation, interpretation new |
| EP260518a / GRB 260518A | 2026-05-18 | 07:44:29.44 KW (geoc.) | 104/2/3 | 299.03963 | -48.63577 | 1.24 | -118..+82 | 13.60 (13.50) | 13.04 (12.94) | +82..+282 | all (KW -9..+9 s) | 0.042 | 0.08 | 3/3 | source secure (AT 2026ndp); GRB link probable (timing only) | new (TESS data and GRB association) |
| GRB 250725A | 2025-07-25 | 01:51:34.81 GBM | 94/3/3 | 35.48108 | -82.79092 | 1.2, 1.6 | -132..+68 | 13.78 (13.60) | trig. |  | all (GBM T90 9.5 s) | 0.097 | 0.15 | 3/3 | secure (VT position) | new |
| GRB 260614B | 2026-06-14 | 13:49:53.51 GBM | 105/2/1 | 353.90883 | -54.11628 | 0.5 (VT) | -43..+157 | 14.63 (14.52); 3.8 sigma | trig. |  | all (GBM T90 30 s) | 0.011 | 0.02 | 3/3 | secure (VT position); detection marginal (3.8 sigma uniform; up to ~9 sigma by estimator; stray light) | new |
| GRB 241104A / EP241104a | 2024-11-04 | 18:30:15.42 GBM | 85/1/3 | 32.59118 | +31.55360 | 0.81 | -42..+158 | 15.41 (15.30) | trig. |  | all (GBM T90 10.5 s) | 0.068 | 0.12 | 2/3^c^ | candidate (red team: likely) | listed (uninterpreted) as automated PASS candidate (1.0"); position, analysis, interpretation new |
| GRB 250901A | 2025-09-01 | 18:14:22.92 ECL | 96/1/3 | 356.18453 | -15.74171 | 0.5 (VT) | -102..+98 | 16.40 (16.27) | trig. |  | all (ECLAIRs T90 17 s) | 0.024 | 0.05 | 3/3 | secure (VT position) | new (nearest pipeline entry: flagged, 88.4" away) |
| GRB 241030A | 2024-10-30 | 05:48:03.33 GBM | 85/3/3 | 343.13825 | +80.45007 | 0.6, 0.8 | -110..+90 | 16.26 (16.08) | 12.21 (12.03) | +290..+490 | part: BAT initial episode 0..+45 s; bright episode +105..+230 s in next frame | 0.115 | 0.21 | 3/3 | secure (UVOT position) | detection published (GCN 38134; J25); trigger-frame value new (J25 lists >17.5) |
| **C. Early optical: frame containing T0 empty, next frame(s) detected** | | | | | | | | | | | | | | | | |
| GRB 240703A / EP240703a | 2024-07-03 | 00:38:40 WXT | 80/1/3 | 273.83364 | -9.68387 | 1.17 | -142..+58 | >17.72 (>17.54) | 16.27 (16.10) | +458..+658 | KW onset and brightest peak (frame empty) | 1.21 | 2.1 | 2/3^c^ | candidate (red team: likely) | listed (uninterpreted) as automated PASS candidate (1.7"); position, analysis, interpretation new |
| GRB 251001B | 2025-10-01 | 14:17:19.05 GBM | 97/2/3 | 42.65135 | -23.02000 | ext. (GOTO) | -78..+122 | >17.61 (>17.54) | 17.19 (17.12); 4.6 sigma | +122..+322 | all (BAT -5..+90 s; frame empty) | 0.021 | 0.04 | 3/3 | secure (GOTO position); detection baseline-dependent (4.6 sigma uniform, 5-7 sigma census) | new, with only a rejected entry in the pipeline listing |
| GRB 250805A | 2025-08-05 | 06:09:08.86 BAT | 95/3/3 | 24.21611 | -81.40218 | ext. (VT) | -186..+14 | >17.95 (>17.85) | 18.01 (17.92) | +214..+414 | most (from -60 s; T90 79 s); last seconds in next frame | 0.078 | 0.14 | 2/3 | secure position; detection tentative | new, tentative (~3.5 sigma per event, ~2-3 sigma after trials) |
| EP250827a | 2025-08-27 | 07:39:01 WXT | 96/2/1 | 3.46800 | -56.49803 | ext. (Gemini) | -178..+22 | >18.52 (>18.44) | 17.71 (17.63) | +22..+222 | none (X-ray only; WXT onset 22 s before frame end) | 0.011 | 0.02 | 3/3 | secure (Gemini position) | new as a TESS light curve (ATLAS detected it first, GCN 41596) |
| **D. Reproductions of published TESS-team detections (cross-checks; not new)** | | | | | | | | | | | | | | | | |
| GRB 231106A | 2023-11-06 | 18:13:23.39 GBM | 71/4/1 | 113.44669 | +29.22473 | 0.66, 0.48 (TESS refit) | -95..+105 | 13.99 (13.88) | trig. |  | all (CALET -41.5..+47.9 s) | 0.050 | 0.09 | 3/3 | secure | published (GCN 35047; J25) |
| GRB 241030B | 2024-10-30 | 18:34:20.39 GBM | 85/1/4 | 50.79275 | +34.44722 | ext. (HMT) | -87..+113 | 16.63 (16.51) | trig. |  | all (GBM T90 6.8 s) | 0.176 | 0.32 | 3/3 | secure | published (GCN 38158; J25) |
| GRB 230903A | 2023-09-03 | 17:22:56.24 BAT | 69/2/3 | 9.91061 | -40.95001 | ext. (XRT) | -65..+135 | 17.35 (17.26) | trig. |  | all (BAT T90 2.5 s) | 0.010 | 0.02 | 3/3 | secure | published (GCN 34650; J24) |
| GRB 250502A | 2025-05-02 | 08:46:29.27 ECL | 91/2/4 | 206.52333 | -10.75886 | ext. (COLIBRI) | -22..+178 | >17.95 (>17.83) | 16.68 (16.56) | +378..+578 | all (41-s ECLAIRs window); frame empty | 0.051 | 0.09 | not verified | secure | published (GCN 40459) |
| GRB 260207A | 2026-02-07 | 05:42:33.65 GBM | 100/2/4 | 161.04721 | -33.16002 | ext. (VLA) | -198..+2 | >17.68 (>17.61) | 16.35 (16.27) | +402..+802 | first 3.4 s of 15.5-s T90; rest in next (detected) frame | 0.055 | 0.10 | 3/3 | secure | detection reported (GCN 43936, no magnitude)^d^ |
| GRB 230116D | 2023-01-16 | 21:04:43.26 BAT | 60/1/2 | 98.61754 | +49.87233 | ext. (NEXT) | -165..+35 | >17.53 (>17.37) | 17.94 (17.78); 3.4 sigma | +35..+235 | ~34 s of 41-s T90; last ~18 s in next frame | 0.098 | 0.18 | 3/3 | secure; TESS detection marginal per frame | published (J24) |
| **E. Listed for comparison only: formally rejected (1/3) as a new counterpart; independent re-detection of AT 2024aikd** | | | | | | | | | | | | | | | | |
| GRB 240207A | 2024-02-07 | 15:20:18.2 GBM | 75/1/4 | 167.34296 | +47.28356 | ~2^f^ | -115..+85 | >17.55 (>17.45) | 15.57 (15.46) | +285..+485 | all (GBM T90 23 s) | 0.011 | 0.02 | 1/3^b^ | candidate (unconfirmed) | not new: independent re-detection of AT 2024aikd (Rotundo, TNS 2026-10-24) |

<!-- TABLE1 END -->

**Table 1 notes.** T0 sources: GBM = Fermi-GBM, KW = Konus-Wind (EP260518a: Wind time minus the 4.085-s
Wind–geocentre delay), ECL = SVOM/ECLAIRs, BAT = Swift-BAT, WXT = EP-WXT. Windows are seconds from T0 in the
spacecraft frame. "T, T0 frame" and "Peak T": the 200-s CRM-trimmed mean on the uniform scale tied to TIC
stars in the image (§ 2.3; results/grbpaper/photscale/table1_uniform.csv), with the nominal-zero-point value in
parentheses for every row; values at 3–5σ carry their SNR; ">" marks a conservative 3σ limit (measured flux if
positive plus 3σ). The deep-dive and blind-search values quoted in § 4 agree with these within 0.06 mag except
where § 4 gives both; § 4 light-curve values beyond these frames are on the same uniform scale. For EP260518a and
GRB 260614B the per-frame zero-point term of the uniform recipe is a stray-light background bias (Appendix B): with
the difference-image term their T0-frame values are 13.67 and 14.65, and the EP260518a peak is 13.10; the table keeps
the values of the recipe. To place any uniform value on the Vega-based TESS magnitude, subtract 0.05 ± 0.02 mag
(§ 2.3). "trig." means the peak is the T0 frame. σ is the 1σ statistical position
error per axis (two values: x, y); "ext." marks an external position (source in parentheses) used for forced
photometry. For TESS-only positions the statistical σ understates the error: red-team tests on 36 real variable
stars with the same fit and Gaia tie gave a 90% radius of 3.0–3.8″ (notes/redteam_GRB_240703A.md), which we adopt as
a floor for every TESS-only position. "γ rays in T0 frame": which part of the gamma-ray emission (X-ray for
EP250827a) falls in the frame containing T0, from the GBM catalogue (T90 and its start time), the Konus-Wind, CALET,
BAT and ECLAIRs circulars and the census records; it does not mean the optical light is prompt, which no entry
demonstrates. E(B−V) is Schlafly & Finkbeiner (2011) from IRSA DUST; A_T is from the deep dives where available
(Fitzpatrick 1999 with R_V = 3.1 in most; Cardelli, Clayton & Mathis 1989 for GRB 250901A; integrated over the TESS
response) and otherwise ≈ 1.81 E(B−V) (results/grbpaper/extinction/ebv_irsa.csv; approximate); at |b| < 5° (GRB
240703A) the maps are uncertain by about ±0.3–0.5 mag in A_T. "Skeptics: source real": how many of the three
skeptics judged the source real, which is not a judgement that it is the counterpart. "Association": our assessment
(secure: at the position of a known afterglow; probable; candidate; tentative). Distances to TESS-GRB pipeline
candidates are measured from the Table 1 positions. ^a^ TESS position; the ZTF alert ZTF26acdbupk (ALeRCE mean
position 63.81605, −6.47396; σ ≈ 0.09″) is 1.8″ away. ^b^ The source is real in the data, but only the instrumental
lens voted "real": the novelty lens rejected it as not new (it is AT 2024aikd) and the astrophysical lens as an
unconfirmed counterpart in tension with MASTER-Tunka limits. ^c^ Red team: "counterpart likely" (not secure). ^d^ Not
re-checked in the 2026-11-26 novelty refresh. ^f^ The pipeline, astrophysical-lens (Gaia-corrected) and
instrumental-lens positions differ by up to 2″; each has a statistical error of about 1″. The TESS-GRB pipeline
listing gives no interpretation for any of its entries. Circulars for T0s, positions and redshifts not cited in the
text: GCN 37956, 41150, 41158, 41169, 41554, 41557, 41646, 41726, 42040, 42047, 42061, 42076, 43628, 44937, 44939.

![Blind-search sources (group A of Table 1). Flux density per 200-s calibrated FFI on the uniform scale of § 2.3 (F_ν = 2583 Jy × 10^−0.4T^; files/data/deepuniform/lc/), forced at the TESS position. Filled blue points are ≥ 3σ; open grey points are not. The shaded band is the frame containing T0; the dashed line is T0. GRB 230309A and 261026B are probable counterparts, GRB 250606A and 230524.357 candidates and GRB 260316B tentative. Bottom right: GRB 240207A, independently reported as AT 2024aikd by N. Rotundo. DRAFT.](files/figs/fig1_widefield_lightcurves.png){width=100%}

![Light in the frame containing T0. Flux density per 200-s frame on the uniform scale of § 2.3 (F_ν = 2583 Jy × 10^−0.4T^; files/data/deepuniform/lc/), so all panels share one scale. Filled blue points are ≥ 3σ (GRB 260614B: 3.8σ, marginal); every GRB 250725A frame carries quality flag 128 and is kept; EP260518a lies in strong stray light, and in the frames nearest T0 the stray-light zero-point term (Appendix B) makes its points and those of GRB 260614B about 6% and 2% too high. GRB 241030A uses a symmetric-log axis to show the trigger frame under the bright afterglow. DRAFT.](files/figs/fig2_triggerframe_lightcurves.png){width=100%}

![Early optical detections whose trigger frame is empty (flux density per 200-s frame on the uniform scale of § 2.3, files/data/deepuniform/lc/; GRB 251001B is shown on the uniform pre-trigger baseline, against which the three frames before the trigger frame sit 2.6σ low, § 4.6). GRB 250805A is tentative. DRAFT.](files/figs/fig3_early_optical_lightcurves.png){width=88%}

![TESS 200-s trigger-frame mean (CRM-trimmed, not corrected; uniform star-tied scale of § 2.3) against gamma-ray fluence. Blue: census trigger-frame detections at ≥ 5σ (open circle: GRB 260614B, 3.8σ); open triangles: census 3σ limits (events with a catalogued fluence; circle-wide limits for the events without an arcsecond position); orange: blind-search sources in the frame containing T0 (probable, candidate and tentative counterparts). Fluence bands are heterogeneous (GBM, Konus-Wind, BAT, ECLAIRs), so the x-axis is only roughly comparable. DRAFT.](files/figs/fig4_trigT_vs_fluence.png){width=72%}

![Null calibration of the blind search: cumulative rate of sources passing all cuts in 64 fake triggers, for all sources and for persistent ones, against forced-PSF SNR. Dotted lines: SNRs of the blind-recovered positive controls. DRAFT.](files/figs/fig5_widefield_null_rate.png){width=72%}

In the census, 10 of the 43 events with a trigger-frame measurement show light in that frame (10 of 45 science
events; 2 had data problems); for GRBs alone the fraction is 9 of 30. On the uniform reduction 9 of the 10 are
detected at ≥ 5σ; the tenth, GRB 260614B, is marginal at 3.8σ (about 5–6σ with other models of its stray-light
noise; § 4.6), so the ≥ 5σ fractions are 9 of 43 (21%) and 8 of 30 for GRBs. Without GRB 231106A, whose position
came from TESS (§ 2.4), the fractions are 9 of 42 (21%; 8 of 42 at ≥ 5σ) and 8 of 29 for GRBs (7 of 29 at ≥ 5σ).
One census nondetection, GRB 250215A, reaches 4.4σ on the uniform reduction; the skeptics had rejected its excess
(0/3) as not significant after trials, and we keep it as a nondetection. Four of the 10 have TESS-team publications:
GRB 231106A, 230903A and 241030B, and GRB 241030A, whose afterglow is published but whose trigger-frame detection
is new (§ 4.6). On the nominal zero point the re-analysis reproduces the published trigger-frame magnitudes of
GRB 230307A, 230903A, 231106A and 241030B to −0.001 ± 0.033 mag (§ 2.3). On the uniform star-tied scale these frames are 0.10–0.23 mag fainter than the
published values (T = 13.99 against 13.84 in J25; 17.35 against 17.20 in GCN 34650; 16.63 against 16.40 in GCN 38158;
and, for the positive control GRB 230307A, 14.59 against 14.49); on the nominal scale the uniform reduction gives
13.88, 17.26, 16.51 and 14.48, i.e. +0.05 ± 0.05 mag from the published values. Six have no TESS-team publication: GRB 250725A,
250901A, 251002A, 260614B, EP260518a and GRB 241104A (a candidate, 2/3 votes); GRB 251002A and 241104A are listed,
uninterpreted, as automated PASS candidates by the TESS-GRB pipeline. The detections span T = 12.81–17.35 in the
trigger frame (uniform scale) and gamma-ray fluences of 5.9×10⁻⁷ to 6.2×10⁻⁵ erg cm⁻². None is proven to be prompt emission: for
GRB 241030A, 241030B, 250901A, 260614B and 251002A the skeptics showed that a steep early afterglow or reverse
shock can supply most or all of the trigger-frame fluence. Six further events are detected starting in the next
frame (group C and GRB 250502A, 260207A in group D; GRB 251001B reaches only 4.6σ on the uniform reduction, § 4.6). Classified by overlap with the high-energy emission instead of
by the frame containing T0, four of these would also count: GRB 260207A, whose first detected frame (+2…+202 s,
SNR 9.9) holds about 12 s of its 15.5-s T90; GRB 230116D, whose marginal next-frame excess overlaps the last ~18 s
of its gamma rays; the tentative GRB 250805A, whose first detected frame (+14…+214 s) overlaps the end of a 79-s T90
that began about T0 − 60 s; and EP250827a, whose first detected frame overlaps the X-ray emission.

The 33 trigger-frame 3σ limits (26 nondetections, 6 early-optical and 1 afterglow-only events) have a median of
T > 17.80 (interquartile range 17.53–18.03; range 14.77–18.52) on the uniform star-tied scale with the conservative
convention, using circle-wide limits for the three events without an arcsecond position; the 30 limits at
arcsecond positions have a median of 17.93 (interquartile range 17.62–18.04). On the nominal zero point the median
is T > 17.64 (interquartile range 17.37–17.90), comparable to 17.61, the median of eight published TESS-team
200-s limits; 19 of the 33 are deeper than that value. With noise-only limits, which the published values may use
[unverified], the nominal-scale median is 17.90 and 26 of the 33 are deeper (results/grbpaper/photscale/summary.json).
Some of the published limits may not refer to the trigger frame [unverified]: J24's Table 1 "3σ limit" for GRB 230903A is 17.83,
although that frame is detected at 17.20 (GCN 34650). Per event, the uniform limits differ from the census limits by
−1.43 to +0.63 mag (median +0.06), mainly because most census limits used the nominal zero point and noise
estimators that varied from record to record; the −1.43 is EP260628a, whose circle-wide limit is set by stray-light
frames (16.76 when forced at the circle centre).

## 4. Notable cases

### 4.1 Blind-search counterparts and candidates for poorly localized bursts

**GRB 261026B.** A Fermi-GBM-only burst (90% area 368 deg², fluence 2.35×10⁻⁵ erg cm⁻², T90 = 28 s). The TESS
source (Sector 109, camera 1, CCD 2) lies 5.1° from the GBM centre, at the 49.5% credible level. It is absent in the
frame −329…−129 s, appears in the frame −129…+71 s that contains T0 (T = 16.37, 14.0σ, on the uniform scale; 16.25 nominal), peaks
at T = 14.62 (73σ) at +71…+271 s and decays smoothly, approximately as a power law, α = 0.66 ± 0.01 over 271 s–12.5 h (0.52–0.67 over other ranges), to T = 18.59 ± 0.11 at 11.5–13.5 h and 19.05 ± 0.09 at 18–24 h, with at most a mild steepening after 8 h (α = 0.92 ± 0.13 over 8–24 h). The steepening near 8–9 h and T ≈ 19.4 at 12.5 h of the blind-search pipeline's light curve are not reproduced: beyond T0 + 0.495 d that pipeline's running baseline comes from frames after T0 + 1 d (code/widefield/deep.py), which still hold afterglow light (3.7 e⁻ s⁻¹ at 18–24 h in the uniform reduction against 5.7 at 11.5–13.5 h; nearby blank-sky positions drift by about +0.5 e⁻ s⁻¹ at these times, which is not subtracted). The public ZTF alert ZTF26acdbupk (63.81605, −6.47396) detected the same source at
r = 17.85 ± 0.05 at T0 + 2.92 h, 1.8″ from the TESS position, when TESS gives T = 17.42 ± 0.08 (uniform scale, 2.67–3.17 h; 17.30 nominal); it is the only ZTF
detection in 1,747 visits. The ZTF detection settles that the source is real (chance match about 10⁻⁶). The
association with the burst rests on onset timing and the GBM region (credible level 0.495, the pipeline's value,
not independently checked), and its FAP (0.0106) is the null floor. The skeptics left two alternatives open: a
flare on the faint source 2.3″ away in the ZTF reference image, and a non-afterglow light curve, since a double
exponential fits the decay as well as a broken power law (judged on the pipeline light curve; on the uniform light
curve, 271 s–24 h, a broken power law with α = 0.90 breaking to 0.60 at about 1,100 s gives χ² = 383 for 426 degrees
of freedom, against 438 for a double exponential and 473 for a single power law with 428; our fit, reproduced from an independent
re-measurement in notes/grbpaper_check3.md; results/grbpaper/round3/dexp_261026B.json). The ZTF alert was never reported to TNS or GCN, ALeRCE's
image classifier ranked it as most likely "bogus", and the only other circulars (GCN 46032, 46036, 46052, 46066)
report no counterpart; MASTER's pointings were at least 2.8° away. Status: probable counterpart; the first
identification of this source as the counterpart of GRB 261026B (not "unseen": it is in the public ZTF alert
stream).

**GRB 230309A.** A bright long burst (Konus-Wind fluence 1.69×10⁻⁴ erg cm⁻², GCN 33511). The IPN 3σ box (GCN 33484,
712 arcmin²; 0.195 deg² as the Ioffe HEALPix region) was 97% on silicon; after weighting by frame quality the
effective searched area is 0.157 deg². The TESS source (Sector 62, camera 4, CCD 2) lies inside the box. The frame
−21…+179 s, which contains all of the gamma-ray emission (−6…+63 s), gives
T = 15.58 (52σ; 15.46 nominal) on the uniform scale, after −0.9σ in the previous frame; the next frames give T = 16.18, 16.64
and 17.12, followed by a power-law decay with α = 0.54 ± 0.02 (379 s–12 h; 0.51–0.57 over other ranges that start at or after 379 s; 0.61 ± 0.02 over 179 s–12 h, i.e. with the frame +179…+379 s, which lies 9.5σ above the power law fitted from 379 s; 0.57 ± 0.02 from the pipeline light curve and up to 0.72 in other reductions) to T = 19.86 (7σ) at 10–13 h. No persistent null source is this bright, so the null sample sets only an
upper bound: the per-event FAP is ≲ 6.4×10⁻⁵ at 95% (the zero-count floor is 2.1×10⁻⁵), and ≲ 7×10⁻³ across the 113
searched events (our arithmetic). The remaining risk is astrophysical: a G = 19.1 Gaia star 6.9″ away would have to
brighten 13- to 27-fold (2.8–3.6 mag, depending on the colour assumed) for more than 12 h with a power-law decay,
and a blue r = 21.6 point source 1.9″ away could be the host galaxy or a background quasar. No optical or X-ray
follow-up circular exists; the automated TESS-GRB pipeline searched only a 4′ circle at the IPN box centre, 21′
away, and found nothing. Status: probable counterpart; a TESS-only localization, not independently confirmed.

**GRB 250606A.** Fermi-GBM (catalogue T90 = 6.3 s, starting 0.13 s before T0; Konus-Wind also triggered: Ioffe trigger list,
04:28:44.768 UT at Wind, about 1.0 s after the GBM trigger once the 1.90-s Wind–Earth light time is removed;
Konus-Wind T90 = 125.1 s, set by weak soft pulses about 100–128 s after a single bright spike, so that part of the
emission falls in the next TESS frame; there is no Konus-Wind or IPN circular); fluence 2.5×10⁻⁶ erg cm⁻²; GBM 90% area
449 deg². The TESS source (Sector 93, camera 3, CCD 4; 0.11 credible level) gives T = 15.87 (36σ; 15.76 nominal) on the uniform scale
in the frame −157…+43 s, T = 16.03 in the next, then a plateau at a mean T = 18.61 ± 0.06 from about 0.3 to
7 h, with a dip to T = 19.07 ± 0.23 at 0.5–1 h and a rebrightening to T = 18.32 ± 0.08 at 2–4 h, 3.8σ above the dip (pipeline: about 5–6, 2.8 and 6.0–6.5 e⁻ s⁻¹), that an afterglow would
explain only with a second component. A same-CCD null gives a per-event chance below about 5×10⁻⁴ (< 0.16 over the
114 events; instrumental lens), while the novelty lens's SNR-scaled estimate puts the chance of such a source
somewhere among the 114 events at roughly 0.15–0.4; its FAP (0.0106) is the null floor. It is not significant on
its own. A flare on an M dwarf below the Gaia limit remains the main alternative, although the 7-h plateau is unlike
the null flares, which fade within about 1 h. MASTER imaged the GBM region from T0 + 91 s (GCN 40641), but its
nearest pointings were about 1.2° away and give no constraint. No GBM–Konus-Wind annulus has been published,
and one would test the position only weakly: the Wind–Earth light time differs by 0.08 s between our source and the
GBM centre (0.093 s per degree; our arithmetic from the JPL Horizons position of Wind). Status: candidate counterpart; new candidate localization and
interpretation. The detection itself is publicly listed, uninterpreted, in the TESS-GRB pipeline's rejected
("flagged") bucket (cand21788/cand23137, 2.4″ away, S/N 11.64, flag `preburst_signal`, a generic flag carried by
most of the 6,153 entries in this event's flagged bucket), so the detection itself is not new.

**GRB 230524.357** (GBM catalogue burst bn230524357; T90 = 11 s; fluence 1.42×10⁻⁶ erg cm⁻²). A short flash in the
frame −157…+43 s (T = 15.79, 47σ, on the uniform scale; 15.68 nominal; T ≈ 14.1 if all of the light came after T0), then T = 16.43, 17.55 and
18.03, and below 3σ after about +640 s. The gamma rays (GBM T90 11 s, from T0 − 5.6 s) lie entirely in the first
frame. Two verifiers measured a GBM credible level of 0.54 (the pipeline's 0.82 was wrong). The FAP (≤ 0.012) is
the null floor, with a 95% upper limit of about 0.035, and the trigger frame alone has a single-frame FAP of 0.115
(instrumental lens). An exponential flare on a star fainter than G ≈ 21 fits equally well, one verifier found the
PSF 4σ wider than the stars, and every lens called the association plausible but unproven. GCN 33866 (MASTER-OAFA)
reports limits from pointings 3.23–3.26° away, so it gives no constraint. Status: candidate counterpart; new.

**GRB 260316B** (tentative; 2 of 3 skeptics). Inside the IPN box (GCN 44111: 1.7 deg²; 1.85 deg² as the HEALPix
region), of which 0.81 deg² (44%) was on silicon, so the prior chance that the counterpart lay in the searched part
was at most 44%; Konus-Wind fluence 2.66×10⁻⁶ erg cm⁻². The burst was a single pulse of about 2 s (GCN 44165, 44039,
44040, 44100), entirely inside the frame −19…+181 s, where the source appears at SNR 6.8 in the pipeline
and 8.9σ in forced photometry (T = 17.17; 10.6σ and T = 17.20 on the uniform scale), and persists for about 20 min (≥ 3σ in every frame to +1,381 s on the uniform scale). Its FAP is 0.013 (0.0026 counting only
onsets in the first two frames), but the novelty lens puts the chance of a coincidence this good somewhere in the
search at 0.25–0.5. A faint galaxy (r = 21.9) lies 1.8″ away.

**GRB 240207A: an independent re-detection (Table 1, group E).** Our blind search also found a real afterglow-like
source for this GBM-only burst (GBM T90 23 s, from T0 − 11 s): nothing in the frame containing T0
(6.3 ± 3.1 e⁻ s⁻¹; T > 17.44, or 2.3σ and T > 17.55 on the uniform scale), then a rise to T = 15.58 (28σ; 15.57 at 30σ on the uniform scale, 15.46 nominal) at
+285…+485 s and a decay with α ≈ 0.83–0.94 in the verification reductions, 0.76 ± 0.02 on the uniform scale (485 s–30 ks; 0.74–0.83 over other ranges). N. Rotundo had already reported the same source to TNS as AT 2024aikd on
2026-10-24 at 17:43:57 UT (2026TNSTR4264....1R), 1.35″ from our position, from the same archival FFIs and with the
same interpretation (their peak T = 15.45). Our detection is an independent re-detection of AT 2024aikd, and the
discovery credit belongs to Rotundo. The skeptics rejected it as a new counterpart (1/3): it is not new, its FAP
(0.048) is the zero-count floor, and the association rests on timing and the GBM region alone. We note one
tension: MASTER-Tunka (GCN 35703) covered the position at T0 + 9,296 s and T0 + 10,219 s with limits of 19.5 and
19.4, where the TESS light curve predicts about 18.3–18.9 (on the uniform scale TESS gives T = 18.00 ± 0.15 and 17.98 ± 0.14 there, ±600 s; 17.89 and 17.88 nominal).

### 4.2 EP260518a: an optical onset inside the frame of an unlocalized Konus-Wind burst

AT 2026ndp was discovered by ATLAS 24.0 h after GRB 260518A and 18.0 h after the sub-threshold EP-WXT detection that
defines EP260518a (13:44:21 UTC, GCN 44690). GRB 260518A, a hard burst of about 18 s seen by
Konus-Wind and AstroSat-CZTI (fluence 4.59×10⁻⁶ erg cm⁻², 20 keV–10 MeV; GCN 44671), was never localized, and
SVOM/ECLAIRs saw a soft episode, GRB 260518B, about 9 min later (GCN 44753). In TESS (Sector 104, camera 2, CCD 3;
strong stray light), the source switches on in the frame −118…+82 s around the Konus-Wind trigger corrected to the
geocentre (07:44:29.444 UTC): T = 13.54 ± 0.11 (13.49 nominal), 9.5σ (uniform scale: 13.60 ± 0.09, 13.50 nominal, 11.8σ after
the stray-light noise scaling; 13.67 once the per-frame zero-point term, which in this frame is a stray-light
background bias, is replaced by the difference-image term of Appendix B, while the afterglow light in its reference
(§ 2.3) biases it about 0.03 mag the other way), after a 3σ limit of T > 14.71 in the previous frame (> 15.01 on the uniform scale). It peaks in the next frame at T = 13.01 ± 0.06 (17.6σ; 13.04 ± 0.05 at 21.0σ on the uniform scale, or 13.10 with the difference-image zero-point term of Appendix B), plateaus at T ≈ 14.55 from 0.5 to 2 h and then fades
as t^−1.23±0.07^ to T ≈ 19.3 at 3 d (deep dive). With the uniform recipe the plateau is T = 14.73 (its reference holds afterglow light from +0.6…+0.9 d) or 14.62 with a late reference at +3.7…+6.2 d, and the 3–77-h decay index is 1.02–1.05 when the afterglow light in the baseline frames is modelled and 1.22 when it is ignored, with T = 19.52 at 2.75–3.25 d relative to the frames at +3.7 d; the late decay index is therefore reduction-dependent (≈ 1.0–1.2), not least because the late-reference light curve is nearly flat (2.5 and 2.1 e⁻ s⁻¹ at 48–66 h and 66–80 h) just before a data gap, which neither model describes [unverified whether this is a step across the gap]. The census first timed the onset 450–650 s before the gamma rays from the
ECLAIRs trigger; the skeptics found the Konus-Wind burst inside the onset frame, so the onset is consistent with the
main burst.

Fermi was Earth-occulted for this direction (by 31°) and GBM saw nothing; the deep dive's orbit model also puts the
direction behind the Earth for SVOM from about 07:20 to 07:53 UTC, which would explain why ECLAIRs saw only the
later soft episode as the source rose (GCN 44753). We do not know whether EP-WXT observed the field at 07:44; EP's
only report is the sub-threshold detection six hours later (GCN 44690), so the simultaneity here is with the
Konus-Wind gamma rays, not with an X-ray detection. From timing alone, the chance that an unrelated reported GRB
falls in the onset frame is 7×10⁻⁴ to 2×10⁻³ per event (the novelty skeptic's figure; the deep dive gets 7.1×10⁻⁴ to
2.3×10⁻³). This carries no trials factor, and one is needed: the gamma-ray reference was moved from the ECLAIRs
trigger to the Konus-Wind trigger after the onset had been timed, and we have not counted how many optical onsets
were compared with burst lists in this way. The deep dive also built an unofficial Konus-Wind/CZTI
timing annulus from a digitized Konus-Wind light curve; requiring consistency with it and with the Fermi occultation
multiplies the chance by 0.0135, to about 10⁻⁵–3×10⁻⁵ (deep-dive only, not adversarially verified). No IPN
localization confirms the association. At the redshift of AT 2026ndp, z = 2.28 (GCN 44695), GRB 260518A would have
E_iso ≈ 6.0×10⁵² erg (deep dive). Status: new; the optical source is secure and its link to GRB 260518A is probable,
on timing alone. It is not the first TESS detection in a frame containing gamma-ray emission: J24 (Table 4) list six
earlier bursts, including the GRB 230307A of Fausnaugh et al. (2023), whose trigger-frame flux could be consistent
with prompt emission (§ 1).

### 4.3 GRB 250725A at z = 5.26

GRB 250725A (T90 ≈ 9.5 s; E_iso = 5.85×10⁵³ erg from Konus-Wind, GCN 41166; z = 5.26 from VLT/FORS2, GCN 41160) fell on Sector 94,
camera 3, CCD 3. The frame −132…+68 s gives T = 13.77 ± 0.01 (stat) ± 0.05 (sys) on the nominal zero point (13.90
star-tied) at SNR 76 in the deep dive; the uniform reduction gives 13.78 (13.60 nominal; SNR 80), agreeing with the census
value of 13.80, and we adopt it (the frames around the trigger carry quality flag 128 and 2.8 times the reference
background; the cause of the deep dive's 0.12–0.17-mag offset was not isolated); the next frame gives 15.34, the third 16.9 (only 3.8σ; 16.80 at 4.8σ on the uniform scale), and nothing is detected after +468 s (on the uniform scale no frame reaches 3σ to +6 h; maximum 2.6σ in 106 frames).
The frame covers the first 42 s after T0, before any published ground photometry (BOOTES-7 from +42 s, GCN 41159;
MASTER-OAFA from +47 s, GCN 41157). MASTER also reports wide-field images taken before, during and after the burst
(GCN 41163), not yet published, which may cover the same interval. At z = 5.26, Lyman-α falls at 761 nm, inside the TESS band, so
intergalactic absorption removes the part of the band blueward of it and the band-averaged T underestimates the flux
density redward of the break (this draft's arithmetic; the deep dive's SED treatment is in
results/deepdive/GRB_250725A/sed.json). The automated TESS-GRB pipeline searched Sector 95, but
the burst was in Sector 94, so the detection is new.

The trigger frame carries quality flag 128, which here marks a ±0.3–0.5 px pointing oscillation with a period of
about 23 s. The deep dive reconstructed the pointing read by read from the 2-s quaternions (on 20-s target data
this reproduces the image motion with R² = 0.99 along y), so a transient's centroid becomes the pointing averaged
over the moments its light arrived. The measured offset, Δy = −0.03 ± 0.05 px, against +0.24 px expected if the
optical tracked the gamma rays, disfavours gamma-ray tracking at 5.5σ (6.9σ with the alternative scale; about 2.7σ
if the centroid error is doubled), and a joint fit allows at most 31% (2σ) of the frame's optical fluence to track
the gamma rays, with 86–91% arriving before +42 s. A later internal validation campaign
(notes/campaign1/jitter_clock_validation.md) confirmed that the 2-s quaternions reproduce the per-read image motion
(an ingredient that SPOC already uses for cosmic-ray mitigation), found that stellar flares cannot serve as a timing
control because they are smooth within 20 s, and re-derived 2.5–7.5σ for this burst depending on the colour model
and scale; its own adversarial checks found parts of its calibration overstated. A positive control with known
sub-exposure timing now exists in this frame and its neighbours (notes/grbpaper_litverify.md): stamp-minus-FFI
differences of 48 stars on the same CCD isolate light from exactly known 40-, 80- and 120-s windows of 57
consecutive high-jitter 600-s cycles (3881.29–3881.68 TJD, per-read rms 0.13–0.31 px). With every clock parameter
fixed beforehand, the CRM-aware clock predicts the 399 star-averaged window offsets with slope 1.048 ± 0.004 in y
(r = 0.997; residual 9.5% of the signal), recovers the quaternion time alignment to +0.05 s, and identifies which
run of 20-s groups held the light in 86–96% of cases (chance 11–20%), never excluding the true window at > 5σ in
19,152 single-star trials. In the trigger frame the windows at 0–120 s and 120–200 s (T0 is at 131.8 s) show 18% more motion
than predicted, and its three windows together 7% more (median over all frames 5%), which would raise, not
lower, the gamma-ray-tracking prediction if the same factor applied to ~10-s light. The control does not test light shorter than 40 s, the CRM response to
short bright light, or the chromatic offset that dominates the error budget, because those cancel or are absent for
stars. **This "jitter clock" result therefore remains conditional: the paper's skeptics did not review it, and the
novelty of the technique is [unverified]. We do not use it as evidence elsewhere in this paper.**

### 4.4 GRB 240703A: a heavily extincted, rising candidate counterpart

GRB 240703A is a Konus-Wind long burst (fluence 1.36×10⁻⁵ erg cm⁻²) inside an EP-WXT 3′ circle (GCN 36807); GBM did
not trigger. The field is at Galactic latitude 3.5° with E(B−V) = 1.21 (Schlafly & Finkbeiner; 1.41 for SFD), i.e.
A_T ≈ 2.1 (2.4), uncertain by about ±0.3–0.5 mag this close to the plane. The frame containing T0, which holds the Konus-Wind onset and
its brightest peak, shows nothing (3σ T > 17.59; > 17.72 on the uniform scale). A new stationary source then rises: 4.5σ at +58…+258 s in the deep
dive (4.6σ, T = 17.30, on the uniform scale; 4.3σ in the red team's calibrated and raw reductions, brighter than every one of 1,360 off-window frames), a
peak of T = 16.08 ± 0.09 (SNR 12.3) at +458…+658 s (dereddened T ≈ 14.0 ± 0.4; on the uniform scale
16.27, or 16.10 nominal, the difference reflecting the zero point of this crowded field; dereddened with the same A_T = 2.1, T ≈ 14.2 ± 0.4, or 14.0 nominal), a second hump at +1658…+1858 s
(T = 16.38; 16.53 at 10σ on the uniform scale), and it is fainter than T ≈ 19.1 by 2–3 h in the deep dive (uniform scale: T = 18.34 ± 0.18 at 1–2 h and > 18.79 (3σ) at 2–3 h). The TESS position (±1.17″ per axis) is 109″ from the WXT centre.

The red team (notes/redteam_GRB_240703A.md) found that the deep dive had underestimated the astrometric errors (a
90% radius of about 3–3.8″ on real variable stars, not 2.3–2.5″), so every star within about 5″ is an acceptable
host. A red Gaia star (G = 19.93, BP − RP = 2.94) lies 1.4–2.0″ away and would need a ×14 flare in the TESS band; a
UKIDSS source without a Gaia counterpart (K = 18.5) lies 2.0″ away and would need ≳ ×80; and a G = 17.48 K7 dwarf
4.4–5.2″ away is excluded only at about 5–10% and would need just ×2.3. The blind-search vetting rule (reject a red
star with G < 20 within 1.5 px unless the new flux exceeds 100× the star's) would therefore have rejected this
source; the census applied no such rule. Against a chance flare, the host-agnostic rate gives (0.4–1.5)×10⁻⁵ per
event within ±10 min of T0 and ≲ 2×10⁻³ after 57 trials, and nothing similar occurs at the position in the rest of
Sector 80, which is why we keep it as a candidate, but a stellar flare is not excluded. Verdict: 2 of 3 skeptics
accept the source, the novelty skeptic calls it a "marginal candidate counterpart (about 3σ temporal coincidence)",
and the red team rates it "counterpart likely" but not secure. Status: listed (uninterpreted) as an automated PASS
candidate by the TESS-GRB pipeline, 1.7″ from our position (S/N 10.94); the Gaia-tied position, CRM-corrected limit,
chance probability and interpretation are new.

### 4.5 GRB 241104A: a TESS-only candidate counterpart in tension with MASTER

GRB 241104A was detected in gamma rays by Fermi-GBM, SVOM and CALET; EP was Earth-occulted during the burst, and
EP-WXT detected X-ray emission from about 4 min after the trigger (EP241104a, GCN 38081). The SVOM/VT candidate was
retracted and no afterglow position was ever published. The TESS frame −41.7…+158.3 s contains all of
the gamma rays and gives T = 15.39 ± 0.03 (TIC zero point; 15.27 nominal) at S/N 38, after T > 18.15 in the previous frame (> 17.74 on the uniform scale). A fading tail (α = 0.70 ± 0.11; 0.72 ± 0.09 on the uniform scale) follows; the deep dive gives T > 19.1 (3σ) after 1 h, whereas the uniform reduction still has T = 19.39 ± 0.16 at 1–2 h (6.7σ statistical), but the same baseline drifts to −2.6 ± 0.2 e⁻ s⁻¹ by 18–24 h (against +3.1 ± 0.5 e⁻ s⁻¹ at 1–2 h) and the scatter at 6–12 h is 1.8 times the propagated error, so the 1–2-h detection is not secure. The position, 02ʰ10ᵐ21.88ˢ +31°33′12.97″
(±0.81″ per axis, statistical; see the 3–4″ floor in the Table 1 notes), is 53″ from the EP-WXT centre. The tail, extrapolated back, supplies at most 43–63 of the
117 e⁻ s⁻¹ in the trigger frame (deep dive; 50–74 of 122, i.e. 41–61%, on the uniform scale for a tail starting at 10 s or 0.5 s), so an early component is required at the best-fitting decay index (for α + 1σ the tail could supply up to 88%).

From the blind-search null, the red team (notes/redteam_GRB_241104A.md) gets a per-event chance of 5.2×10⁻⁶ for any
source this bright and < 4.3×10⁻⁷ for one with a tail (a one-event bound; < 1.3×10⁻⁶ at 95%), or 2.9×10⁻⁴ and
< 7×10⁻⁵ (95%) after 55 events. The problem is MASTER-Tunka (GCN 38076): a 430-s coadd of exposures at +584…+1,020 s
covering the position gives C > 20.1 (its later single exposures, to +1,204 s, reach only C > 19.4) where TESS measures
T ≈ 18.05–18.2 (18.23 ± 0.19 on the uniform scale, 18.12 nominal). This requires C − T ≳ 1.4–2.0 (1.4–1.9 on the uniform scale), whereas ordinary afterglow or flare colours give 0.0–0.6; the
tension is 3.7σ for an afterglow colour and 4.0σ for a flare with the red team's empirical noise, and 4.1σ and 4.5σ with the uniform per-frame noise, which holds near T0 (three-frame means of the 141 reference frames scatter by 0.85–0.97 of their propagated error). The surviving explanations are a high redshift
(z ≳ 4.4–6.2 at 2σ, depending on the MASTER C-band model), a dusty host, or a shallower MASTER limit at this spot.
Two of three skeptics accept the source; the red team found nothing better than "counterpart" but could not resolve
the MASTER limit. Status: candidate counterpart; listed (uninterpreted) as an automated PASS candidate, 1.0″ from
our position (S/N 8.86); position, analysis and interpretation new.

### 4.6 Other trigger-frame detections and a disagreement with a published table

**GRB 251002A (z = 2.178).** The frame −131.5…+68.5 s, which holds 98–103% of the GBM net counts, gives T = 12.81 ± 0.005
(stat) ± 0.02 (cal) on the TIC zero point (12.72 nominal; SNR 225), after T > 17.85 in the previous frame (> 17.76 on the uniform scale); the
following frames give T = 14.37, 15.59, 16.04 and 16.42 (14.37, 15.61, 16.07 and 16.42 on the uniform scale). The Gaia-tied position is 0.47″ from SVOM/VT. As of
2026-11-26 this is the brightest raw (CRM-trimmed) 200-s trigger-frame mean of any TESS GRB; TESS has recorded
brighter points outside a trigger frame (GRB 241030A), in model-dependent prompt estimates (GRB 231106A: raw
trigger-frame mean 13.84, J25 Table 3; 12.0–12.6 in J25 Table 1, which J25 describe as not CRM-corrected; 12.7–14.4
after their afterglow subtraction and CRM correction, J25 Table 3) and on other cadences (GRB 200412B: raw 1800-s
trigger-frame mean T = 12.15 and CRM-corrected 5.7–11.5, J24 Table 4). Only if the light
tracked the gamma rays, which is not shown, would a CRM forward model give a mean of T = 10.3–11.0 over T90 and a 1-s
peak of T = 8.6–9.5, with a peak M_AB ≈ −35.5, as luminous as GRB 990123 (Akerlof et al. 1999); this conversion is
pure assumption about the light curve and a deep-dive-only result, not adversarially verified (its input, T = 12.81, equals the uniform value to 0.003 mag, so the uniform scale leaves it unchanged). Whether the light is
prompt is not demonstrated: a forward shock
explains the frame only if it peaked within about 1–2 s, while one skeptic finds that an afterglow starting 2–5 s
after the trigger with α ≈ 1.2–1.4 can supply 69–134% of the fluence. The safe statement is that the optical source
was bright within about 70 s of the gamma rays. Status: listed (uninterpreted) as an automated PASS candidate
(3.7″ from our position, S/N 213); our per-pixel CRM simulation with true read timing and the conditional luminosity
are new (J24 and J25 correct for CRM by rescaling the gamma-ray light curve).

**GRB 250901A** (SVOM-only; Fermi was Earth-occulted). The frame −102…+98 s contains the whole gamma-ray pulse and
gives T = 16.34 ± 0.15 (deep-dive star calibration) at 7.1σ, or 16.40 ± 0.10 on the uniform scale
(16.27 nominal) at 10.4σ, 3.5″ from SVOM/VT; the next frame gives T = 17.25 (3.2σ) in the deep dive and 17.14 (6.0σ) on the uniform scale. As of 2026-11-26 these are the earliest published optical data on this burst; SVOM's ground wide-angle
cameras (GWAC) can image the ECLAIRs field during bursts; no GWAC circular exists for this or any other Table 1
event (GCN archive to circular 46367), but we know of no public GWAC image archive, so unreported GWAC coverage
cannot be excluded. The nearest TESS-GRB pipeline entry is a flagged candidate 88.4″ away (S/N −0.48), not our source.

**GRB 260614B.** The frame −42.8…+157.2 s contains all of the gamma rays but sits in stray light (background
1.28×10⁴ e⁻ s⁻¹ px⁻¹, about 160 times the clean level). The deep dive measured T = 14.46 ± 0.22 (star-calibrated) at 4.9σ conservatively,
and the skeptics found SNR 4.2–8.8 depending on the estimator. The uniform reduction gives T = 14.63 ± 0.29
(14.52 nominal; 14.65 with the difference-image zero-point term of Appendix B) at only 3.8σ: its noise comes from reference frames in brighter stray light
(2.6×10⁴ e⁻ s⁻¹ px⁻¹); scaling the noise as √B both ways gives about 5.3σ, and ten pre-trigger frames suggest the
noise is overestimated by about 1.5× (about 5.9σ). The clean-reference spatial p is only about 0.06 and raw data give
SNR ≈ 3.3, so this is a marginal detection (3.8–6σ by noise model), not a ≥ 5σ one on the uniform method. The frame ends about 5 s before the
first SVOM/VT exposure (VT_R = 15.56 at +162.5…+212.5 s, GCN 44943), and the TESS flux agrees with the VT
extrapolation. As of 2026-11-26 it is the earliest optical measurement of this burst, by that margin.

**GRB 241030A: a trigger-frame detection that differs from J25.** The TESS team published this burst's afterglow
(GCN 38134; J25), with the prompt epoch listed as "> 17.5" in J25 Tables 1–2 (Table 2: a 3σ limit of 17.46 at trigger
time BTJD 3613.74442). That trigger time agrees with our GRB-direction BJD of the GBM trigger to 0.67 s, so the
entry refers to the frame −109.5…+90.5 s, in which the deep dive measures T = 16.18 ± 0.10 (nominal;
SNR 10.5; 16.34 star-tied) in both SPOC and TICA images, and the uniform reduction 16.26 ± 0.09 (16.08 nominal;
12.0σ), 1.3–1.4 mag brighter than the J25 entry. Only one time
convention, comparing an un-barycentred trigger time with SPOC header BTJD, would move T0 into the preceding blank
frame; TICA times are not barycentred and GCN 38134 places T0 correctly, so that is unlikely to be the cause. J25's
limit equals the generic 200-s sensitivity quoted in GCN 38134 at 0.6 d, which both of their tables cite, but J25 do
not state how the entry was derived, so we report the disagreement, not its cause. Swift/UVOT had already detected
optical emission inside this frame (V = 1.29 ± 0.23 mJy at T0 + 68 s; Wang et al. 2025; GCN 37974); emission at
that level, switching on between about T0 − 25 s and T0 + 55 s, explains the TESS fluence, so this is not a clean
prompt flash, and the main gamma-ray episode (+105…+230 s) falls in the next frame. Status: the detection is
published; only the trigger-frame value is new.

**Early afterglows.** GRB 251001B is detected at T ≈ 16.95 at +122…+322 s in the census photometry
(5–7σ; 3/3 skeptics). On the uniform reduction the same frame is only 4.6σ (T = 17.19, 17.12 nominal; 5.2σ in an
independent re-implementation of the same recipe, whose noise estimate is about 9% lower) and no frame to
+1,700 s exceeds 5σ in that reduction, but the three frames before the trigger frame average 2.6σ below the pre-trigger reference, and
with that local baseline the frame gives T = 16.84; the detection therefore depends on the baseline at the ±0.3-mag
level. If it is real, as of 2026-11-26 it is the earliest detection of this burst longward of 600 nm. Status: new, with only a rejected forced-position entry in the pipeline
listing (6.5″, S/N 6.64). GRB 250805A (T ≈ 18.0–18.4 over +14…+814 s; 18.11, 18.01, 18.41, 18.50 at 4.9σ, 5.4σ, 3.6σ, 3.3σ on the uniform scale) is tentative: about 3.5σ per event and about
2–3σ after census-wide trials. EP250827a (z = 1.613) is detected at T ≈ 17.8 at +22…+222 s (17.71 on the uniform scale, 6.7σ) and followed to about 16 h (T = 19.16, 10σ, at 16–18 h on the uniform scale); it does not fade monotonically: on the
uniform reduction it brightens from T = 18.32 at 1–2 h to 17.79 at 4–8 h, as the ground photometry did (r = 18.93 at
0.86 h, 18.65 at 2.39 h and 18.44 at 5.1 h; GCN 41560, 41568, 41564);
ATLAS detected the afterglow within the same interval (o = 18.71 at +145 s, GCN 41596), so the TESS light curve is new
but TESS is not the earliest detection.

## 5. Non-detections and the FRB limit

**Census limits.** Section 3 gives the distribution of the 33 trigger-frame limits. The 11 EP fast X-ray transients
without a trigger-frame detection (10 nondetections and EP250827a) have a median trigger-frame limit of T > 17.94 on the uniform scale (17.89 in the census photometry), and apart from EP250827a the census found no
published optical data simultaneous with these X-ray transients. These limits refer to the X-ray trigger time,
which can lag the X-ray onset (our stellar-flare controls below show optical onsets 12–107 min before the WXT
trigger). The tesslib default excludes T0 − 14.4 min to T0 + 72 min from the reference image, shorter before T0
than the 30 min we recommend below, and the windows used for individual EP events in the census photometry were not
re-checked for this draft. The uniform reduction (§ 2.3), which gives the limits quoted here, ends its reference at
T0 − 36 min (0.025 d) unless its fallbacks apply, so an onset more than 36 min before the trigger still enters its
reference (for the flare of trigger 01709318491, 20 of the uniform reference frames are ≥ 3σ above the baseline). The one magnetar-burst limit, SGR J1745−2900 at the Galactic Centre (T > 17.29 on the uniform scale; 16.84 in the census, with the PSF at a stamp edge), is
uninformative, because the extinction toward the Galactic Centre is of order A_V ≈ 30 mag.

**Stellar-flare controls.** In all 8 EP-WXT triggers on stellar flares, the TESS optical flare began before the
onboard trigger, by 11.6–106.5 min (median of the window midpoints 22.3 min), and the optical peak also came first,
by 0.6–90 min. Six of the eight onset brackets come from 80–120-s stamp sub-exposure windows (Appendix A). The uniform reduction of the 200-s FFIs (§ 2.3) gives the same result at its coarser resolution: the first ≥ 3σ frame of each flare ends 9.6–100.5 min before the trigger (median of the frame midpoints 22.0 min) and contains or directly follows the stamp bracket, and the peak frame lies 0.6–90.5 min before it (results/grbpaper/deepuniform/flares/). Prompt-optical
windows and reference exclusions for EP events should therefore start at least 30 min before the trigger.

**Sub-2-s flashes in all 20-s data.** Because CRM deletes single-read flashes from FFIs and 2-min stamps, we searched
every 20-s target pixel file of Sectors 56–108 (127,750 files) using the single-cadence outliers that SPOC removes and
stores in its cosmic-ray extension (notes/fast20survey.md). Of 25,201 events followed up in raw pixels, 11,182 were
decidable, 95% of them single-read particle hits; 4,604 passed the two-sided ring test and 4 passed every
optical-PSF cut. None is astrophysical: three are glints from objects in the sunlit geostationary belt (sight lines
crossing it about 121,000–124,000 km from TESS) and one is a particle hit at the end of a bleed column; all four were
rejected 0/3 by the skeptics. Two of the glint classifications rest on circumstantial evidence (stray light near
data-gap edges), so the rate limit conservatively counts them as possible signal (N = 2, μ90 = 5.32). Excluding the
sectors used to tune the cuts (S56–S67, which have no survivors by construction), the exposure is 3,348 deg² day,
and with an injection-measured efficiency of 0.44 (single-read and quiet-neighbour efficiencies assumed to be ≈ 1)
the 90% upper limit on astrophysical flashes much shorter than 2 s is 3.6×10⁻³ deg⁻² day⁻¹ above 2×10⁵ e⁻
(3,510 Jy ms; T ≈ 7.9 if spread over 2 s). Including those sectors (3,994 deg² day) gives 3.0×10⁻³, and counting
neither survivor as signal gives 1.3–1.6×10⁻³ (results/grbpaper/fix/fast20_limit_variants.json). In the 119 trigger
regions that contained 20-s sky pixels, 4,086 flagged events were found
against 4,000 expected, with a median per-trigger 90% detection fluence of 31 Jy ms.

**FRB 20220912A.** The hyperactive repeater was on TESS silicon in Sector 57 (notes/frb.md). Of 6,554 FFIs, 250
contain at least one of 821 catalogued bursts. The stacked burst frames show an inverse-variance mean excess of
0.86 ± 0.34 e⁻ s⁻¹ (z = 2.5; p = 0.006–0.025 against lag nulls, after about six statistics were tried), which we treat
as a fluctuation, not a detection. Per burst, the median 3σ limit is T > 17.25 (range 16.57–17.96), or < 104 Jy ms for
a 4-s flash. The stack gives < 2.26 e⁻ s⁻¹ (3σ) per burst frame, T > 19.55, i.e. < 12.5 Jy ms for a 4-s flash, and an
optical-to-radio fluence ratio η < 0.10 for a 4-s flash and < 0.065 for emission lasting ≳ 20 s. These FFI limits
constrain only optical emission lasting ≳ 4 s: no localized FRB position lay in a 2-min or 20-s stamp, and the three
CHIME FRB regions that 20-s stamps touched were covered over only 0.8–1.5% of their area (90% detection fluences
25–39 Jy ms). TESS's best-case sensitivity to a millisecond flash in one read, about 4.7 Jy ms (3σ;
notes/lit_review.md), is about 2,600 times worse than the 1.8×10⁻³ Jy ms (5σ) that HiPERCAM reached on
FRB 20200120E (Dhillon et al. 2026).

## 6. Discussion

**How often does TESS see light in the trigger frame?** Over Sectors 58–110 (2022-10-29 to 2026-11-13, 4.04 yr of
public FFIs) the census finds light in the trigger frame for 10 of 43 well-localized events with a measurement (23%),
or 2.47 per year; 9 of 43 (21%, 2.23 per year) are at ≥ 5σ on the uniform scale, and without GRB 231106A, whose
position came from TESS (§ 2.4), the fraction is 9 of 42 (21%; 8 of 42 at ≥ 5σ). Adding the five blind-search onsets in the frame containing T0 (the probable counterparts of
GRB 230309A and 261026B, the candidates for 250606A and 230524.357, and the tentative 260316B) and the GRB 230307A
control, TESS recorded light in the frame containing T0 for 16 bursts in this period, about 4 per year (13, or
about 3.2 per year, without the blind-search candidate and tentative cases, and 11, or 2.7 per year, if the
candidate GRB 241104A and the marginal GRB 260614B are also left out), of which 4 were published by the TESS team
(GRB 230307A, 230903A, 231106A and 241030B). These counts depend on where T0 falls in the 200-s cadence (§ 3), and
they are not directly comparable with the "~1 GRB afterglow per year" above the TESS limit of Smith et al. (2021)
or J24's "up to 10 GRBs per year in the TESS field of view", which count different things. They are
also incomplete and biased: the blind search covered a median 40% of each region, the census limits (median
T > 17.80 on the uniform scale; 17.64 nominal) miss fainter early emission, and requiring an arcsecond position
favours optically bright events (27 of the 43 census positions come from reported optical, UV or radio counterparts; § 2.4). The detections are spread over two decades of gamma-ray fluence (Figure 4); the brightest
trigger frames (GRB 251002A, EP260518a, 250725A, 231106A) belong to bursts with fluences of 4.6×10⁻⁶ to
1.2×10⁻⁵ erg cm⁻², while several bursts of similar or larger fluence give only limits, which would be expected if
dust, redshift and the ratio of prompt to afterglow light vary from burst to burst (an interpretation, not tested
here).

**What a 200-s frame can and cannot say.** None of these detections demonstrates prompt, gamma-ray-tracking optical
emission. CRM forward models convert a trigger-frame mean into a brightness during the gamma rays only under an
assumed light curve, and for every case the skeptics examined (GRB 241030A, 241030B, 250901A, 260614B, 251002A) a
steep early afterglow or reverse shock can supply most or all of the fluence. The GRB 250725A jitter-clock result
(§ 4.3) bears on this question; its positive control covers 40–120-s windows of star light but not ~10-s light,
so we do not use it here. The model-free 40–80-s
windows of Appendix A would sharpen such tests, although they cannot resolve bursts lasting ~10 s, and they exist
only for the rare burst that falls in a 2-min stamp; none of the 17 census GRB/EP detections did.

**What archival mining adds.** Most of the new results here did not require new data, only a different use of
public data: (i) blind, null-calibrated searches of GBM and IPN regions, which give candidate arcsecond positions
for bursts that otherwise have none (probable for GRB 230309A and 261026B; candidates for 250606A and 230524.357);
(ii) optical coverage of EP transients at the time of the X-ray trigger (limits for 11; for EP260518a the
simultaneity is with the Konus-Wind gamma rays); and (iii) cross-checks of published values (the GRB 241030A
trigger-frame entry, and the caution that mixing barycentred and un-barycentred times can move T0 into the wrong
FFI, although every published TESS-team value we checked used the right frame). Independent archival miners are
also active (AT 2024aikd). The most useful follow-up for the TESS-only results is independent imaging, searched
over error circles of at least 3–4″ (90%): deep host searches at GRB 230309A, 261026B and 250606A, near-infrared
imaging at GRB 250606A, 230524.357 and 240703A to test for hidden M dwarfs, archival ATLAS forced photometry at
GRB 240703A, MASTER forced photometry at GRB 241104A, and an IPN triangulation of GRB 260518A.

## 7. Conclusions

1. In archival 200-s TESS FFIs from Sectors 58–110 we detect optical light in the frame containing the trigger for
   9 of 43 census events at ≥ 5σ on one uniform photometric scale and marginally (3.8σ) for a tenth, GRB 260614B
   (10 of 43, or 9 of 30 GRBs, counting it; 9 of 42 and 8 of 29 without GRB 231106A, whose position came from
   TESS), 6 of the ten without a TESS-team publication (two of these listed,
   uninterpreted, by the automated TESS-GRB pipeline), and a trigger-frame value for GRB 241030A that differs from
   the published limit.
2. A null-calibrated blind search of GBM/IPN regions in Sectors 56–110 yields probable counterparts of GRB 230309A
   (inside its IPN box) and GRB 261026B (a source also in a public ZTF alert), candidate counterparts of
   GRB 250606A (detection in the TESS-GRB pipeline's rejected bucket) and GRB 230524.357, and a tentative
   GRB 260316B; as a population they are not a significant excess over the null. GRB 240207A is an independent
   re-detection of AT 2024aikd (Rotundo).
3. The optical onset of EP260518a falls in the frame of the unlocalized Konus-Wind GRB 260518A (an association by
   timing alone); GRB 250725A at z = 5.26 is detected at T = 13.78 (13.60 nominal) in its trigger frame; GRB 240703A
   is a heavily extincted rising candidate counterpart that a stellar flare does not exclude; GRB 241104A's
   TESS-only candidate counterpart conflicts with a MASTER limit unless very red.
4. No detection demonstrates prompt emission; the CRM luminosity results are untested deep-dive results, and the
   jitter clock is positive-controlled only for 40–120-s windows of star light.
5. There is no astrophysical sub-2-s flash in any 20-s data (R < 3.6×10⁻³ deg⁻² day⁻¹ above 3,510 Jy ms) and no
   optical counterpart to FRB 20220912A bursts (T > 19.55 stacked, for emission lasting ≳ 4 s).

## Novelty statement (as of 2026-11-26 06:30 UTC)

No claim's status changed between the 2026-11-20 sweep (GCN 46320) and 2026-11-26 06:30 UTC; no GCN circular, TNS
report, ATel, AstroNote or paper reports TESS data for the claims called "new" below (results/grbpaper/
novelty_refresh.csv).

* **New:** the probable counterparts of GRB 230309A and GRB 261026B (first identification as the counterpart; the
  source is in the public ZTF alert stream as ZTF26acdbupk), the candidate counterpart of GRB 230524.357 and the
  tentative GRB 260316B; the trigger-frame detections of GRB 250725A, EP260518a/GRB 260518A (the association),
  GRB 250901A and GRB 260614B (marginal); the early afterglows of GRB 250805A (tentative: ~3.5σ per event, ~2–3σ
  after trials) and EP250827a (as a TESS light curve); GRB 251001B (new, with only a rejected entry in the pipeline
  listing; the detection is baseline-dependent, 4.6σ on the uniform reduction and 5–7σ in the census).
* **New candidate localization and interpretation only:** GRB 250606A (detection in the TESS-GRB pipeline's
  rejected bucket).
* **Listed, uninterpreted, as automated PASS candidates by the TESS-GRB pipeline** (our positions, analyses and
  interpretations are new; distances from our Table 1 positions): GRB 241104A (1.0″), GRB 240703A (1.7″),
  GRB 251002A (3.7″).
* **Not new:** GRB 240207A (AT 2024aikd, N. Rotundo, TNS 2026-10-24); the detection of GRB 241030A (GCN 38134; J25),
  for which only our trigger-frame value is new; and the reproduced TESS-team detections in Table 1, group D.
* **Superlatives** ("brightest raw 200-s trigger-frame mean of any TESS GRB", "earliest optical data/measurement",
  "earliest detection longward of 600 nm") hold on the public record as of 2026-11-26 only; for the SVOM bursts
  (GRB 250901A, 251002A, 260614B) no GWAC circular exists, and we know of no public GWAC image archive, so
  unreported GWAC coverage cannot be excluded.
* **Priority risks (no status change):** MASTER's unpublished wide-field frames taken during GRB 250725A
  (GCN 41163; nothing further in GCN to circular 46367 or in arXiv to 2026-11-25; for every other Table 1 event
  MASTER's earliest reported pointing began ≥ 57 s after the trigger, GCN 38076); a co-author of TESS-GRB team circulars also led the ATCA radio circular on GRB 260614B (GCN 45063),
  so the team may know of that burst.
* **Unverified:** the novelty of the jitter-clock technique (§ 4.3) and of the model-free sub-exposure windows
  (Appendix A).

## Data and code availability

All science inputs are public TESS full-frame images from the MAST/AWS bucket `s3://stpubdata` (NASA/MAST, free to
redistribute). This bundle **is** the public archive of the derived products and code; it ships what a reader needs to
verify the catalogue, light curves and figures. It follows the SCI licence policy of 3 December 2026: own derived
tables are shipped with all restricted-catalogue values stripped; restricted values are re-fetchable with the shipped
code; no raw Gaia/VSX/SIMBAD/VizieR rows, headers or web captures are shipped.

**Shipped data (`files/data/`) — all our own computed values; each verified licence-clean (no Gaia/VSX/SIMBAD/VizieR
values):**

| File(s) | Content | Licence |
|---|---|---|
| `table1.csv` | the catalogue (24 Table-1 events: positions, both-scale magnitudes, votes, association, novelty) | READY — our values |
| `census/census_table.csv`, `census_status.csv` | the full targeted census (55 events) and status flags | READY — our values |
| `census_cutflow.csv` | the 4-cut selection flow (1979 → 55) | READY — our values |
| `photscale/table1_uniform.csv`, `census_uniform_events.csv`, `census_uniform.csv`, `published_comparison.csv`, `tie_variants.csv`, `colour_term.json`, `summary.json`, `events.csv` | uniform-scale photometry, per-frame reductions, zero-point-tie diagnostics, and our-vs-published comparison (§2.3, Appendix B) | READY — our values; the published-comparison column holds TESS-team published magnitudes (free) |
| `photscale/events/<event>/stars.csv` (×50) | per-field calibrator tables | READY — Gaia `bp,rp,gmag` **stripped**; `tic` identifier + TESS-band `Tmag` (TIC-8, free) + our measured flux columns kept. Re-fetch the Gaia columns with the shipped `uniform_phot.py` (`_viz()` queries VizieR IV/39/tic82) |
| `deepuniform/lc/*.csv` (×18), `binned_u2.csv`, `decay_fits_u2.csv`, `derived_u2.json`, `numbers_u2.json` | per-frame light curves behind Figs 1–3 and all §4 numbers; binned points; power-law decay fits | READY — our values |
| `deepuniform/blindlim_u2_random.csv`, `blindlim_u2_blank.csv`, `blindlim_summary_random.json` | blind-search 3σ limits (§2.5, §2.7) | READY — our values |
| `extinction/ebv_irsa.csv` | E(B−V), A_T from the IRSA DUST service (free; Schlafly & Finkbeiner 2011). Re-fetch with `fetch_extinction.py` | READY |
| `novelty_refresh.csv` | the novelty ledger (§2.8, Novelty statement) | READY — our values + public references |
| `rates.json` | census/stamp coverage rates (Appendix A) | READY — our values |
| `census/census_starflare_timing.csv` | §5 stellar-flare positive controls (timing) | READY — Gaia `spectral_type,distance_pc` **stripped**; our timing columns kept |
| `verification_votes.csv` | per-event adversarial-verification outcome (37 event-verdicts: vote counts and SURVIVES/other). A condensed, values-free summary of the internal `results/verdicts_all.md`, which is **not** shipped (it quotes many Gaia neighbour values) | READY — vote counts only |

**Shipped figures (`files/figs/`):** `fig1_widefield_lightcurves.png` … `fig5_widefield_null_rate.png` and
`photscale_comparison.png` (Fig 6) — all our own plots; see the captions in the body and in `sci.json`.

**Shipped code (`files/code/`, 113 files):** `tesslib/` (the FFI reader + forced-PSF photometry engine);
`grbpaper/photscale/` (uniform photometry; `uniform_phot.py` holds the VizieR calibrator re-fetch query),
`grbpaper/deepuniform/` (light curves), `grbpaper/census_selection/` (census rerun), `grbpaper/draft/`
(figure/table builders + `fetch_extinction.py` IRSA re-fetch), `grbpaper/groundscale/` (spectrophotometric-standard and
ground-photometry scale tests), `grbpaper/check2/` and `grbpaper/check3/` (two independent re-implementations); and the
`census/` (targeted-census selection and vetting) and `widefield/` (blind search) pipelines. The 20-s flash survey and
the FRB 20220912A search summarised in § 5 are **separate published SCI records** and their code is not re-shipped here;
see `sci:sha256:49d7356e87581a998cfa85380c21f252088fe88b7252cebb5242a099802e41d0` (fast-flash limits) and
`sci:sha256:ea55a1df5a9ee93fb8006e4433309515af2a2e1eebdc26b741d0d0849facb0b3` (FRB optical limits), cited in `sci.json`.
Literature/reference-fetch helpers that read personal API tokens (`ads_q.py`, `oa_fetch.py`) are **not** shipped.
Absolute machine paths in the shipped code have been replaced with the placeholders `$TESS_ROOT` (the project root) and
`$TESS_SCRATCH` (the scratch/cache directory); the code is a faithful record of the method, not a turn-key pipeline
(the restricted-catalogue inputs it reads are re-fetched, not bundled).

**Not shipped:** the raw `results/verdicts_all.md` and the `numbers.csv` number-map (restricted-catalogue values); raw
Gaia/VSX/SIMBAD/VizieR query results and the per-field neighbour dumps used only for vetting; captures of external web
pages (referenced by URL and access date only). `files/sciscape/agents.json` records the tools used.

### Acknowledgements and third-party sources

This work uses observations from the TESS mission, obtained from the Mikulski Archive for Space Telescopes (MAST);
NASA's Science Mission Directorate funds the TESS mission. The trigger times and positions come from the Fermi
Gamma-ray Burst Monitor, the Neil Gehrels Swift Observatory, the Einstein Probe (via GCN circulars), Konus-Wind (Ioffe
Institute), SVOM and the IPN, and from the GCN/TACH circular archive — all public. Spectrophotometric standards are from
CALSPEC (STScI); the TESS spectral response is from MAST; Galactic reddening is from the IRSA Dust service (NASA/IPAC).
Barycentric timing uses JPL Horizons. The ZTF alert for ZTF26acdbupk was accessed through the ALeRCE broker, and
transient names through the IAU Transient Name Server (TNS). This research has made use of NASA's Astrophysics Data
System.

This work also used, for calibration-star colours and for candidate vetting, data from the European Space Agency (ESA)
mission *Gaia* (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC),
and the SIMBAD database, the VizieR catalogue access tool and the AAVSO VSX, all at/via CDS, Strasbourg. **Those
restricted-catalogue rows are not redistributed in this bundle;** they are replaced by source identifiers and the
re-fetch scripts noted above (VizieR IV/39/tic82 for the TIC-8/Gaia calibrator columns). Gaia is used under the ESA
Gaia data policy (CC BY-NC); VSX and SIMBAD under their respective non-commercial / ODbL terms.

## References

All entries checked against NASA ADS on 2026-11-26 (bibcode in brackets).

* Akerlof, C., Balsano, R., Barthelmy, S., et al. 1999, Nature, 398, 400 (GRB 990123) [1999Natur.398..400A]
* Bohlin, R. C., Hubeny, I., & Rauch, T. 2020, AJ, 160, 21 (CALSPEC flux scale) [2020AJ....160...21B]
* Cardelli, J. A., Clayton, G. C., & Mathis, J. S. 1989, ApJ, 345, 245 [1989ApJ...345..245C]
* Dhillon, V. S., Spitler, L. G., Lackeos, K., et al. 2026, MNRAS, in press, doi:10.1093/mnras/stag2212,
  arXiv:2611.21861 (HiPERCAM limits on FRB 20200120E) [2026MNRAS.tmp.2037D]
* Fausnaugh, M. M., Vallely, P. J., Kochanek, C. S., et al. 2021, ApJ, 908, 51 [2021ApJ...908...51F]
* Fausnaugh, M. M., Jayaraman, R., Vanderspek, R., et al. 2023, RNAAS, 7, 56, arXiv:2303.07319 (GRB 230307A)
  [2023RNAAS...7...56F]
* Fitzpatrick, E. L. 1999, PASP, 111, 63 [1999PASP..111...63F]
* Gaia Collaboration, Vallenari, A., Brown, A. G. A., et al. 2023, A&A, 674, A1 (Gaia DR3) [2023A&A...674A...1G]
* HEASARC TESS cosmic-ray mitigation primer, https://heasarc.gsfc.nasa.gov/docs/tess/TESS-CosmicRayPrimer.html
* Jayaraman, R., Fausnaugh, M., Ricker, G. R., Vanderspek, R., & Mo, G. 2024, ApJ, 972, 162, arXiv:2308.05148 (J24)
  [2024ApJ...972..162J]
* Jayaraman, R., Fausnaugh, M., Ricker, G. R., & Vanderspek, R. 2025, ApJ, 991, 2, arXiv:2507.06285 (J25)
  [2025ApJ...991....2J]
* Konus-Wind trigger list, Ioffe Institute, http://www.ioffe.ru/LEA/kw/triggers/2025/kw20250606_16124.html
  (GRB 250606A; accessed 2026-11-26)
* Ricker, G. R., Winn, J. N., Vanderspek, R., et al. 2015, JATIS, 1, 014003 (TESS mission) [2015JATIS...1a4003R]
* Ridden-Harper, R., Roxburgh, H., Montilla, C., et al. 2026, arXiv:2608.17242 (AT 2020afjz) [2026arXiv260817242R]
* Rotundo, N. 2026, Transient Name Server Discovery Report 2026-4264 (AT 2024aikd) [2026TNSTR4264....1R]
* Roxburgh, H., Ridden-Harper, R., Lane, Z. G., et al. 2024, ApJ, 963, 89, arXiv:2307.11294 [2024ApJ...963...89R]
* Roxburgh, H., Ridden-Harper, R., Moore, A., et al. 2025, AJ, 170, 186, arXiv:2502.16905 (TESSELLATE)
  [2025AJ....170..186R]
* Schlafly, E. F., & Finkbeiner, D. P. 2011, ApJ, 737, 103 [2011ApJ...737..103S]
* Smith, K. L., Ridden-Harper, R., Fausnaugh, M., et al. 2021, ApJ, 911, 43, arXiv:2102.11295 (GRB 191016A)
  [2021ApJ...911...43S]
* Stassun, K. G., Oelkers, R. J., Paegert, M., et al. 2019, AJ, 158, 138 (TESS Input Catalog v8)
  [2019AJ....158..138S]
* Sullivan, P. W., Winn, J. N., Berta-Thompson, Z. K., et al. 2015, ApJ, 809, 77 [2015ApJ...809...77S]
* Vanderspek, R., Doty, J. P., Fausnaugh, M., et al. 2018, TESS Instrument Handbook, v0.1 (6 December 2018), MAST,
  https://archive.stsci.edu/tess/ (MAST TESS documentation; Instrument Handbook v0.1 PDF)
  (not in ADS; accessed 2026-11-26)
* Wang, Q.-L., Zhou, H., Wang, Y., et al. 2025, arXiv:2501.04906 (GRB 241030A, Swift/UVOT) [2025arXiv250104906W]

* Automated TESS-GRB candidate pipeline ("Fermi-TESS GRBs"), https://dentalfloss1.github.io/tess-fermi-results/
  (accessed 2026-11-20 and 2026-11-26)
* ALeRCE ZTF alert broker, object ZTF26acdbupk (accessed 2026-11-26)
* GCN circulars cited by number: 33484, 33511, 33866, 34309, 34650, 35047, 35703, 36807, 36820, 37957, 37958, 37960, 37965, 37974, 38076, 38081, 38093, 38134, 38158,
  40459, 40641, 41157, 41159, 41160, 41163, 41166, 41255, 41560, 41564, 41568, 41596, 42062, 42065, 43936, 44039, 44040, 44100, 44111, 44165, 44671, 44690,
  44695, 44753, 44943, 45063, 46032, 46036, 46052, 46066.

## Appendix A. Exact 40-s windows and a peak bound

Stamps and FFIs are sums of the same retained reads, and their clocks coincide every 600 s (stamps S1…S5 cover
0–120, …, 480–600 s; FFIs F1…F3 cover 0–200, 200–400, 400–600 s). Differences therefore isolate exact independent
windows with no model: [120, 200] s = F1 − S1, [200, 240] s = S1 + S2 − F1, [360, 400] s = S4 + S5 − F3 and
[400, 480] s = F3 − S5. Shot noise of the shared reads cancels; requantization noise of about 35 ADU per stored word
does not. Where 20-s data exist, the trimmed extremes also give a lower bound on the brightest 2-s read in a pair of
20-s groups, max read ≥ ⌈(8S − 9T)/16⌉ (notes/CONTEXT.md). We have not checked whether these identities are already
in the literature [unverified].

We validated this on flight data (results/pipeline_validation.json). On Proxima Cen in Sector 99 the closure of
the decomposition has |median|, 95th percentile and maximum of 29, 108 and 979 ADU over 44 cycles. The recovered
40-s windows correlate with scaled 20-s sums at 0.982, against 0.808 for the parent stamp, and on 60 random 20-s
targets the median aperture ratio of 40-s windows to 0.8× the 20-s sums is 0.99957. The peak bound is positive in
32 of 12,582 pixel-windows; the best case, +995 ADU, is a cosmic ray that SPOC had already tagged.

The technique works, but it drives no detection in this Letter: the windows exist only inside 2-min stamps and the
peak bound only inside 20-s stamps. Of the 55 census events, 13 touch a 2-min stamp, 8 of them stellar-flare
controls whose flaring star is the target, and none of the 17 GRB/EP detections in the census had a stamp
(results/grbpaper/rates.json).


## Appendix B. The uniform photometric scale

Every census and Table 1 magnitude in this draft comes from one reduction, called U2 in the project
files (code/grbpaper/photscale/uniform_phot.py; results/grbpaper/photscale/; notes/grbpaper_photscale.md). It covers
the 43 census events, the 6 blind-search rows of Table 1 and the control GRB 230307A, frames −3 to +8 around the
trigger frame, with no per-event choices other than the declared position and T0 (§ 2.3 gives the recipe, including the
automatic reference-window fallbacks used for three events).

**Checks.** For GRB 230307A the uniform reduction gives F = 229.5 e⁻ s⁻¹ (re-analysis 230.0) and
T = 14.585 ± 0.013 ± 0.007, or 14.475 nominal against the published 14.49 ± 0.05. An independent re-implementation of the recipe (own
code for the reference, estimator, plane, noise and TIC tie; notes/grbpaper_check2.md) on 18 events reproduces
every uniform magnitude at ≥ 5σ in frames −1 to +3 to ≤ 0.010 mag, and the SNRs to within 0.89–1.04 of the
uniform values, once the per-frame zero-point term is applied; that term is below 0.004 mag in 90% of frames but
reaches −0.07 mag in the trigger frame of EP260518a (strong stray light) and −0.02 mag in those of GRB 250725A
and 260614B. Measured on the same constant stars with the transient's own method (difference image, local plane,
same estimator; notes/grbpaper_groundscale.md § 7), the term is −0.006 ± 0.004 mag for EP260518a, −0.001 ± 0.004 for
GRB 260614B and −0.022 ± 0.004 for GRB 250725A, whose stars are 1.1% broader than in its reference, so that its term is
real for a fixed-width estimator. The −0.07 and −0.02 mag of EP260518a and 260614B come from annulus backgrounds on
direct images in a steep stray-light gradient (on the same CCD pixels, quiet Sector 105 frames give |term| ≤ 0.002
mag; in a Sector 105 stray-light ramp of similar level the difference-image term itself reaches −0.018 mag, so a residual of about 0.01 mag may remain), so their uniform values are too bright: with the difference-image term the EP260518a trigger and next frames
are 13.67 and 13.10 and the GRB 260614B trigger frame 14.65; GRB 250725A is unchanged. On 447 good pre-trigger frames
that entered neither the reference nor the noise estimate, the SNR has median +0.02 and robust σ 1.06, with 0.9%
above +3σ and none below −3σ. The colour term was fitted to 3,137 calibrators in 50 fields. In crowded fields the
1/flux intercept, the all-star median and the bright-star median of the star zero points differ by 0.05–0.12 mag,
always in the sense that the intercept is fainter; in clean fields they agree to ≤ 0.03 mag. VizieR silently
truncated the TIC answers for four crowded bulge fields; re-queried in small boxes, GRB 240703A went from 4 to 37
calibrators.

**What changed.** Trigger-frame detections agree with the census values to −0.07…+0.06 mag (median +0.001) and with the earlier Table 1 values to −0.12…+0.17 mag; including the trigger-frame limits of groups B–D,
the change against the earlier Table 1 is −0.12…+0.22 mag (median +0.02). Changes of 0.1 mag or more: GRB 250725A
(13.90 → 13.78; § 4.3), the first post-trigger frame of GRB 251001B (16.95 → 17.19, 4.6σ; § 4.6), the peak of
GRB 240703A (16.09 → 16.27, crowded field) and GRB 260614B (14.46 → 14.63, 3.8σ; § 4.6). The trigger-frame limits
move by −1.43 to +0.63 mag against the census (§ 3). The same recipe, run beyond frame +8 with the per-frame zero-point term on every frame, gives the light curves of Figures 1–3 and the § 4 light-curve numbers; on frames −3…+8 it reproduces the tabulated uniform values to 5×10⁻⁵ mag (results/grbpaper/deepuniform/; notes/grbpaper_deepuniform.md).

**Published TESS-team values on the same frames** (Figure 6b). Besides the four detections of § 2.3, our
nominal-scale value of GRB 241030B in the frame after the trigger is 16.75, against 16.50 ± 0.15 in GCN 38158
(+0.25 mag, 1.1σ), and the following frame, published at 17.08 ± 0.25, is only 2.5σ here. For the GRB 241030A
trigger frame J25 list > 17.5; the uniform reduction detects it at 12σ (T = 16.26, or 16.08 nominal).

**Scale.** The uniform scale inherits the TIC-8 zero point, which is 0.05 ± 0.02 mag fainter than the Vega-based
T of CALSPEC standards; ground photometry of two afterglows within 2 h of the trigger agrees with the Vega-based scale to −0.001 ± 0.040 mag
(§ 2.3, where the a posteriori 2-h cut and the 12-epoch values are given). The nominal conversion uses an r = 5 px aperture on bright calibrators and includes neighbour light: the
uniform-minus-nominal offset is 0.088 mag (median) in six uncrowded fields, which is 0.049 (TIC offset) + about 0.01
(the Vega-based r = 5 px zero point above 20.44) + 0.025 (neighbour light in the aperture), and reaches 0.18–0.30 mag
in crowded fields; the light outside r = 5 px adds only 0.013 mag. **Not verified:** the cause of the 0.17–0.34 mag disagreement between TESS and ground photometry of
GRB 241030A at 4–6 h; in stray light the uncertainties depend on the noise model by a factor of about 1.5 or more;
late light-curve bins (§ 4) carry baseline drifts that are not in their quoted errors (nearby blank-sky positions
drift by −0.5 to +0.7 e⁻ s⁻¹, and the GRB 241104A position, next to a bright star, by −2.6 e⁻ s⁻¹ at 18–24 h).

![The uniform photometric scale. (a) Uniform minus census trigger-frame values (filled: detections; open triangles: conservative 3σ limits, circle-wide for the three events without an arcsecond position). (b) Our values minus published TESS-team values on the same frames: nominal-scale values (blue), uniform star-tied values (orange) and our noise-only nominal limits minus published limits (green). (c) Uniform minus nominal magnitude for the same flux, by field (median +0.116 mag). DRAFT.](files/figs/photscale_comparison.png){width=100%}

## How this work was done (use of AI)

AI agents (Claude Code; the model is recorded in `files/sciscape/agents.json`) ran the search, the photometry, the
census, the blind search, the figures and the writing, under a human owner who authorised publication of this
public-data result. The owner's standing rule delegates the decision to publish results from public data to the
coordinating AI agent; under that rule this bundle discloses the catalogue with the caveats stated above and in the
status box. **No person has read, reviewed or independently verified the scientific content of this record** — the
analysis, numbers, figures and text. The human owner's authorisation is a standing delegation to publish public-data
results, not a sign-off on the science; the review and signature before publication are performed by another AI agent
(the coordinating SCI hub), not by a person. Each detection claim was then attacked by separate AI agents (same model family) acting as skeptics, and
the two TESS-only counterparts by red teams, all working from this project's own data and code (§2.8). That internal
adversarial process is **not** a substitute for external peer review: it shares the pipeline it is checking, and a
"real" vote does not establish that a source is the counterpart. No part of this work has been submitted to a journal
or reported to GCN, TNS, ATel or AstroNote.

## Change log

- 2026-12-07 (tess project; time from `date -u`): **first SCI bundle of grbpaper.** Assembled from the draft of
  2026-11-26 (revised after two internal fact checks, five verification lanes and two independent re-implementations;
  novelty status 2026-11-26 06:30 UTC). The scientific text, numbers, figures and caveats are carried unchanged from
  that draft. For this bundle: (i) the paper was wrapped as a SCI record (status box, this change log, use-of-AI
  section, per-file data/code inventory); (ii) **licence compliance** under the 3 December 2026 policy — the Gaia
  columns `bp,rp,gmag` were stripped from the 50 `stars.csv` calibrator tables, `spectral_type,distance_pc` from
  `census_starflare_timing.csv`, and the raw `results/verdicts_all.md` (which quotes many Gaia neighbour values) was
  replaced by a values-free vote table `verification_votes.csv`; the number map `numbers.csv` and the per-lane
  verification notes are not shipped; re-fetch of the restricted values is via the shipped `uniform_phot.py` (VizieR
  IV/39/tic82) and `fetch_extinction.py` (IRSA); (iii) literature-fetch helpers that read personal API tokens were
  excluded from the shipped code; (iv) the 20-s flash-survey and FRB-20220912A search code (§5) was **not** re-shipped —
  those results are this project's separately published records `sci:sha256:49d7356e…` and `sci:sha256:ea55a1df…`, now
  cited in `sci.json`, as is the trigger-frame census record `sci:sha256:0453600a…` (see "Relation to published SCI
  records"); (v) absolute machine paths in the shipped code were replaced by the placeholders `$TESS_ROOT`/`$TESS_SCRATCH`,
  and no private host/account/run identifiers are shipped. **No scientific result, number, figure or caveat changed.**
  This draft remains NOT SUBMITTED, authorship TBD; `sci check` passes and the privacy/licence screens are clean.

