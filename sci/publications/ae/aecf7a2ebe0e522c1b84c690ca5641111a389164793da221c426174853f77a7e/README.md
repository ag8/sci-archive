# SPHEREx detected the Galactic nova PRIME26ahygn on 18 March 2026, 9.37 days before its listed discovery date, already saturated at 2.4-3.8 micrometres

> **What this is.** A detection report from public NASA SPHEREx images. A census of 56 eruptive objects looked for
> SPHEREx detections made before each object's earliest reported detection. Most of the objects are Galactic
> transients of 2025-26; the list also holds two earlier novae, the V838 Mon remnant, long-lived outbursts such as
> V346 Nor, and one extragalactic control, the M31 luminous red nova AT 2025abao.
>
> **Main result.** SPHEREx's first look at the bulge nova PRIME26ahygn in its March 2026 pass, at 2026-03-18 15:06:21
> UTC (mid-exposure), already shows a bright new source at the nova position. It is saturated at 2.4-3.8 micrometres,
> at the Jy level. That is 9.37 days before the discovery date listed for it (2026-03-28, PRIME survey, ATel 17945).
> The previous SPHEREx pass (2025-08-21 to 09-08) shows no saturated pixels at the position. Apart from the project's
> own live-updates posts (27-28 November 2026), we found no publication of these SPHEREx data.
>
> **Main caveats.** The discovery date is listed only to the day, and we could not read ATel 17945. So we cannot
> confirm that 2026-03-28 is PRIME's own first detection. The novelty check covers ADS and arXiv only. ADS indexes
> only the first sentence of an ATel, and the project's check notes that ATel 17945 has an author who also wrote on
> SPHEREx transients, so the discovery team may already know of the SPHEREx data. SPHEREx does not date the eruption:
> it happened at some point between 2025-09-08 and 2026-03-18.
>
> **Type.** A detection, but not a blind find. An earlier project analysis (a SPHEREx Galactic-plane blind search, in
> which PRIME26ahygn was a control nova; its check was written up on 2026-11-27 at about 03:03 UTC) first saw the
> nova saturated 6.5-9.4 days before the listed date. The detection was already known project-wide (the blind search,
> and the project's public live-updates post u56, dated 03:08 UTC) before the census rule was frozen, at 03:59:35 UTC.
> The rule was declared from random positions, injected sources and bright stars only. The census had fitted the
> objects in the same run, but the rule was computed without reading their rows, and the object results were
> examined only after the declaration. The rule therefore confirms a known lead; it was not pre-registered publicly.
> An independent AI check with its own cut-outs and photometry confirmed the detection. It also removed several
> secondary claims of the first write-up; they are not in this record (section 5).

## 1. Question

Did the routine SPHEREx survey images catch any 2025-26 Galactic eruptive transient before its earliest reported
detection? This record reports the one case that passes the census rule and is not already published. It was first
noticed in an earlier project analysis (section 3).

## 2. Data

- **SPHEREx Level-2 spectral images** (IRSA; DR1 and Quick Release 3) from 2025-04-24 to 2026-10-19. That is the full
  public span on 2026-11-27, checked against IRSA TAP that day. SPHEREx has six detectors: D1-D3 (0.75-2.4 µm) and
  D4-D6 (2.4-5 µm). The two groups see the same sky at the same time. The native pixels are 6.2".
  - The census read 22,109 L2 files.
  - Its check made its own cut-outs at 10 targets: 3,681 cut-outs, of which 3,583 were usable.
  - The images were read by byte range from IRSA's public cloud copy on 2026-11-27.
- **The object list.** 56 objects: 21 in-window Galactic novae, 2 earlier novae, 4 YSO outbursts, 4 symbiotic
  outbursts, 2 luminous red novae, 11 X-ray binaries and 12 Be/X-ray binaries. Not all are Galactic transients of
  2025-26: the luminous red novae are the V838 Mon remnant (eruption 2002) and AT 2025abao in M31, kept as an
  extragalactic control, and some objects are long-lived outbursts (for example V346 Nor, a 2024 Gaia alert).
  - The objects came from K. Mukai's "Recent Novae" list, ATel and CBAT pages, TNS, SIMBAD and VSX (positions of
    some objects).
  - Earliest-detection dates also used public ZTF alert light curves through the ALeRCE broker, for 6 objects.
- **PRIME26ahygn** (ZTF26aaudhyz; "Nova in Ophiuchus") is listed at RA 17h42m10.63s, Dec −25°24′57.9″
  (l = 2.60°, b = 2.50°). The list gives discovery on 2026-03-28 and a peak of H = 11.1, with ATel 17945 as the
  source. The list's notes describe its Discovery column as the date of the earliest known detection. That ATel
  (Masegian et al., "PRIME discovery and IRTF confirmation of a bright nova PRIME26ahygn at the Galactic center")
  carries an ADS publication date of August 2026. The first ZTF alert on the nova (ALeRCE) is later, on 2026-04-24.

## 3. Methods

**Census photometry.** The census fitted an ePSF at every SPHEREx exposure of each object, in all six detectors. It
modelled the 20 brightest CatWISE2020 and 2MASS neighbours, a constant and a plane. Saturated (OVERFLOW) pixels were
masked, so a saturated core was measured from its wings. Each object's excess was measured against same-detector
exposures matched in wavelength to within 3 %.

**How this case was found.** PRIME26ahygn was not found blind.
- An earlier project analysis, a blind search for new near-infrared transients in SPHEREx images of the Galactic
  plane, used PRIME26ahygn as a control nova. Its pilot recovered it through a saturation channel (progress log,
  2026-11-26 23:52 UTC).
- That analysis's check, written up at about 03:03 UTC on 2026-11-27 (file time), found the position saturated at
  2.4-4.4 µm from 2026-03-18.6 UTC, 6.5-9.4 days before the listed date.
- The project's public live-updates page reported it, as unverified, in post u56, dated 2026-11-27 03:08 UTC (the
  entry's file was written at 03:09:48 UTC).
- So the detection was already known project-wide (blind search and public post u56) before the census rule was
  frozen, at 03:59:35 UTC (below). The rule therefore confirms a known lead.

**Frozen rule.** The rule (`files/frozen_rules/novapre_rule.json`) was declared at 2026-11-27 03:59:35 UTC. Its
thresholds came only from 448 random positions near the objects, step-source injections and bright control stars. The
objects had been fitted in the same run (03:41-03:59 UTC), but the script that declares the rule reads no object rows
(confirmed by the check). The census's object measurements were examined only after the declaration; the object
results file was written at 04:00:55 UTC (file time). The rule has two detection channels:

- **SAT:** at least 2 exposures in a visit with new OVERFLOW pixels (at least 2 in the central 3×3), while at most 10 %
  of the wavelength-matched reference exposures are saturated. Random positions trigger it on 0.98 % of 712 unit-passes.
- **FLUX:** a visit with Zv ≥ 10 and at least 2 samples with z ≥ 3. Random positions also trigger it on 0.98 % of
  unit-passes.

A pre-discovery detection is a rule detection earlier than the object's earliest reported detection.

**Independent check.** A separate AI agent checked the census on the same day (04:16-05:00 UTC). Its cut-outs,
aperture photometry and positions do not use the census photometry:

- It made its own 31×31-pixel cut-outs.
- It measured fluxes in an EPSF-corrected aperture of radius 2.5 pixels, with OVERFLOW pixels masked and the
  background taken from an annulus 6-10 pixels out.
- It measured excesses against pass 0 (2025-08/09), matched in wavelength to within 3 % on the same detector.
- It measured positions from difference images resampled onto a 1" sky grid, with Gaussian fits and bootstrap errors.
- It declared a pixel-maximum rule (`files/frozen_rules/novapre_check_pixmax_rule.json`) at 04:49:32 UTC, with its
  threshold set on the census's random positions only, before it was applied to any object.
  - The rule works on the census's brightest-central-pixel values, not on the check's cut-outs.
  - It flags a visit (exposures within 0.5 d) when at least 2 samples (exposure × detector) have a brightening
    statistic S ≥ 100, so one exposure seen in two detectors can pass.
  - Random positions trigger it on 0.66 % of 1,662 unit-passes.

The check knew from the census write-up that PRIME26ahygn was a lead. It had also already found the census's miss of
V4371 Oph's single-exposure detection (progress log, 04:44:57 UTC) before it declared the rule. Its rule is therefore
blind in its threshold only, not in which objects mattered.

## 4. Results

### 4.1 The first SPHEREx look at PRIME26ahygn

SPHEREx covered the position in three passes: 2025-08-21 to 09-08 (pass 0), 2026-03-18 to 03-28 (pass 1) and
2026-08-19 to 09-22 (pass 2) (`files/prime26ahygn_pass_summary.csv`).

- **The first exposure of pass 1 is already saturated.** Exposure 2026W12_1A_0471_4, at 2026-03-18 15:06:21 UTC
  (mid-exposure; MJD 61117.6294), has 6 OVERFLOW pixels at the position in D4 at 2.448 µm. Its brightest central
  pixel is 347.9 MJy/sr.
- **The rest of that first visit is saturated too.** All seven exposures of the visit (15:06-19:56 UTC) have OVERFLOW
  pixels at the position in D4, at 2.45-3.76 µm. Their brightest central pixels are 348-1151 MJy/sr.
- **Both rules flag it.** The census rule detects the visit through SAT (6 exposures with new OVERFLOW). The check's
  pixel-maximum rule also flags the visit that starts with this exposure (7 samples with S ≥ 100).
- **Pass 0 shows nothing comparable.** In 2025-08/09, none of 101 measurements has OVERFLOW pixels within 1.5 pixels
  of the position. One D5 exposure has a single TRANSIENT-flagged OVERFLOW pixel in the 2.5-pixel aperture.
  - The median brightest central pixel in D4 was 5.62 MJy/sr.
  - The largest value in any detector without a TRANSIENT flag was 15.66 MJy/sr.
  - Two single D4 exposures, both TRANSIENT-flagged, reach 55.5 and 113.3 MJy/sr (excesses 45 and 95 mJy). Section 5
    explains why they are probably artefacts.
- **Flux levels.** The masked-aperture excess over pass 0 in the first visit is 1.65 to 4.55 Jy at 2.45-3.76 µm.
  - These masked-aperture values are at the low end of the estimators. The check's annulus estimate is 1.45-2.0 times
    higher, because the pixels next to the saturated core are non-linear. The census wing fits give 2.5-12 Jy for the
    same D4 visit. Treat the values as order-of-magnitude only, probably low.
  - At 0.75-1.1 µm (D1) the nova is not securely detected in the first visit. The check's aperture excesses there are
    1.1 to 5.4 mJy (leaving out one D1 sample that is an artefact, section 5). That is within the aperture method's
    scatter of about ±5 mJy in this crowded field. The census ePSF fit gave −0.26 ± 0.06 mJy at 0.75 µm for the
    first exposure.

### 4.2 The new source is at the nova position

The check's difference images (`files/prime26ahygn_position.csv`) place the new source as follows:

| image | offset east, north (arcsec) | bootstrap error (arcsec) | images |
|---|---|---|---|
| pass 1 minus pass 0, unsaturated D1-D3 | +0.12, +0.16 | 0.09, 0.17 | 36 |
| pass 2 minus pass 0, D4-D6 | −0.20, −0.23 | 0.08, 0.15 | 55 |
| control: static K = 10.6 star, D1-D3 | −0.56, +0.26 | 0.18, 0.10 | 51 |
| control: same star, D4-D6 | +0.43, −0.69 | 0.51, 1.23 | 49 |

The control star sits 0.62" (D1-D3) and 0.81" (D4-D6) from its catalogue position, so the method's systematic error
is about 0.6-0.8". (The check's write-up gave about 0.5", from the D1-D3 control.) Both nova offsets, 0.20" and
0.30", are smaller. A SPHEREx pixel is 6.2", so the new source coincides with the nova.

Nothing bright was at this position before:
- the nearest catalogued source brighter than W2 = 11 is 12" away (check);
- the census's 6" search found no CatWISE2020 or 2MASS counterpart;
- NEOWISE (2014-2024, 3" radius) has a single detection, W2 = 11.0, on 2021-08-27.

The source stays fixed while it falls on many detector positions over ten days. That rules out an asteroid,
persistence or a detector artefact.

### 4.3 Lead time

The listed discovery date is 2026-03-28. The first SPHEREx exposure is 9.37 days before 00:00 UTC on that day
(9.3706 days by our script; the census table gives 9.37). The listed date has no time of day, so the lead against the
listed discovery is between 9.37 and 10.37 days. If PRIME's own first detection is earlier than the listed date
(unverified), the lead is shorter.

SPHEREx kept seeing the nova throughout pass 1:
- 99 of the 101 pass-1 measurements are earlier than 2026-03-28;
- 63 of the 65 D3-D6 measurements before that date have OVERFLOW pixels at the position;
- the last exposure before the listed date is at 2026-03-27 15:46:11 UTC.

### 4.4 Later brightness

Median excesses over pass 0, by detector (`files/prime26ahygn_pass_summary.csv`):

| detector | pass 1 (2026-03) | pass 2 (2026-08/09) |
|---|---|---|
| D1 | 1.27 mJy (not significant) | 0.13 mJy (not significant) |
| D2 | 20.82 mJy | 1.56 mJy |
| D3 | 241.08 mJy (15 of 17 saturated) | 9.56 mJy |
| D4 | 1953.91 mJy (all saturated) | 32.36 mJy |
| D5 | 4669.21 mJy (all saturated) | 69.62 mJy |
| D6 | 4707.98 mJy (all saturated) | 92.08 mJy |

Saturated values are masked-aperture fluxes and probably low (section 4.1). D1 values are within the aperture method's
scatter of about ±5 mJy in this field. The D1 pass-1 values leave out the artefact sample. Pass 2 has no OVERFLOW
pixels. The nova is still clearly present in D4-D6 five to six months after the first look. This record does not
model these fluxes.

### 4.5 The rest of the census (context, not new results)

Four objects pass the census rule before their earliest reported detection. Two of them, AG Dra and AX Per, pass only
through SAT and were rejected by a control computed after the rule was declared (below). That leaves PRIME26ahygn and
V572 Vel, which the check's pixel-maximum rule also flags before discovery (`files/census56_first_detection.csv`).

- **V572 Vel is already published.** SPHEREx detected it in an exposure starting at 2025-06-20 20:09:35 UTC, after a
  non-detection in an exposure starting at 2025-06-18 04:27:16 UTC (header DATE-BEG). That is 4.60 days before its
  optical discovery on 2025-06-25.440 (CBET 5574). Banerjee et al. reported this in ATel 17601 (posted 15 January
  2026): the nova "was detected almost 5 days before the optical discovery". The census only recovers it, and we
  credit that ATel.
  - A side note, confirmed by the check from the image headers: the ATel's JD values (2460846.84 and 2460844.1869) equal
    MJD + 2,400,000 of the two exposures. Its calendar dates (June 20.339, June 17.687) are therefore 0.5 days earlier
    than the exposures, and the lead is 4.60 days.
- **Four SAT-only detections are set aside.** AG Dra, AX Per, 1A 1118-61 and IRAS 21204+4913 were detected only
  through the SAT channel, and all four are bright in quiescence. A check made after the rule was declared found that
  SAT fires on 38 % of unit-passes of K = 5.5-8.5 control stars, so the project marked SAT as not valid for them.
  - AG Dra and AX Per would otherwise have been before their earliest reported detection.
  - 1A 1118-61's onset is known only to the month (January 2026), so its SAT detection on 2026-01-07 cannot be placed
    before or after it.
  - IRAS 21204+4913's SAT detection is 19 days after its earliest reported detection in any case.
- **Every other detected object was seen by SPHEREx only after its earliest reported detection.**
  - The check added two detections that the census rule had missed, both after discovery: V4371 Oph on 2025-09-16
    03:01 UTC (the pixel-maximum rule's first flagged visit) and TCP J17520680-2343207 on 2026-09-22 03:42 UTC (from
    the check's aperture photometry; the rule's first flagged visit starts at 16:40 UTC that day).
  - About 80 pre-discovery passes were tested, so about 0.8 false flags per channel are expected. For a detection
    hundreds of sigma strong, as PRIME26ahygn's is, look-elsewhere does not matter (check).
- **V8056 Sgr is not claimed here.** The census also saw pass-to-pass variability of the infrared counterpart of
  V8056 Sgr before its 2026 eruption. The check found that this counterpart and its infrared variability were already
  public.

## 5. Controls and checks

**What the independent check confirmed:**
- PRIME26ahygn's first SPHEREx look on 2026-03-18 at 15:06 UTC is already saturated, about 9.4 days before the listed
  discovery. The check used its own cut-outs and a different photometry method.
- The new source is at the nova position to within the method's error (section 4.2).
- The census rule's timing holds: the rule was declared from random positions, injections and bright stars before the
  object results file was written, and the script that declares it reads no object rows. The rule was not blind to the
  PRIME26ahygn lead, which was already known (section 3).
- The nearest catalogued source brighter than W2 = 11 is 12" away, NEOWISE is quiet at the position, and the source
  persists for 10 days.
- No other pre-discovery detection was found by the check's own rule.
- Every Galactic nova in the window in a VSX listing the check pulled was already on the census list.

**What the check changed, and what is therefore left out of this record:**
- An emission-line identification in PRIME26ahygn's first-pass spectrum was withdrawn. The line rested on one pixel
  in one D1 exposure (2026W12_1A_0508_1), which is very probably an unflagged cosmic ray. That sample is marked "do not
  use" in `files/prime26ahygn_spherex_photometry.csv`. No line detection is claimed here.
- The first write-up gave a dust temperature and a peak flux. The check showed that both depend on how the saturated
  fluxes are estimated. This record gives no temperature, and quotes saturated fluxes only as order of magnitude
  (probably low).
- The census's statistic of median lead times was corrected by the check. It is not used here.
- An interpretation of V8056 Sgr's progenitor was found to be already public in part and to have a luminosity problem.
  It is not part of this record.

**Controls on the detection.**
- The SAT channel is valid here because the reference epochs (pass 0) are unsaturated.
- The control star gives the position systematic error (section 4.2).
- The two high pass-0 D4 values (55.5 and 113.3 MJy/sr; excesses 45 and 95 mJy) are single exposures. The D4
  exposures taken about 2 minutes before them (and, for the second, also 2 minutes after it), at neighbouring
  wavelengths, read 4.96-7.24 MJy/sr, and the D1 samples taken at the same time read 1.65 and 1.70 MJy/sr. So they are
  probably cosmic rays or similar single-exposure artefacts; the check did not discuss them. Their TRANSIENT flag alone
  does not show this, because the nova's own saturated pass-1 measurements carry it too (D4 15 of 15, D5 18 of 18,
  D6 16 of 17).

## 6. Limitations

- **Not a blind detection.** The census rule was declared after the lead was known and publicly reported (section 3).
  It confirms the detection but does not make it a pre-registered find.
- **The discovery reference is incomplete.** The listed discovery (2026-03-28; listed peak H = 11.1) comes from a list
  that cites ATel 17945. We could not read that ATel: the site returned HTTP 500 on 2026-11-27, and the Internet
  Archive has no copy. Whether 2026-03-28 is PRIME's first detection is unverified. The lead is measured against the
  listed date.
- **A brightness mismatch is unresolved.** At 2026-03-27 15:46 UTC, SPHEREx measured an excess of 107.2 mJy at
  1.6375 µm. The check converted this to H ≈ 10.0, about 1 mag brighter than the listed peak of H = 11.1. The check
  suggested PRIME saturation or a template effect as possible causes; this is not settled.
- **SPHEREx does not date the eruption.** The eruption happened after the last pass-0 exposure (2025-09-08 00:49 UTC)
  and before 2026-03-18 15:06 UTC. The first write-up suggested it happened weeks to months earlier, while the bulge
  was too close to the Sun to observe from the ground. This record does not test that.
- **Saturated fluxes** are probably low: the check's annulus estimate is 1.45-2.0 times higher, and the census wing
  fits give 2.5-12 Jy for the first D4 visit (section 4.1). D1 is not securely detected in the first visit; the aperture method's scatter is
  about ±5 mJy in this field.
- **The census rule misses some bright sources.** It needs at least 2 exposures per visit, so it can miss a bright
  source seen in only one exposure. Its injections went up to 10 mJy only. The check's pixel-maximum rule covers part
  of this gap.
- **No person reviewed** the analysis or this record.

## 7. What is new and what is not

**New, as far as we could check:** SPHEREx images of PRIME26ahygn already in eruption on 2026-03-18, 9.37 days before
the listed discovery date.

**Checks made:**
- ADS full text on 2026-11-27: "PRIME26ahygn" or "ZTF26aaudhyz" returned only ATel 17945. "SPHEREx" together with the
  object's names returned nothing.
  - ADS indexes only the first sentence of an ATel, so this search cannot see the body of ATel 17945.
  - That ATel carries an ADS publication date of August 2026, four to five months after the listed discovery date.
  - The project's check notes that one of its authors is also an author of Karambelkar et al. 2026, a SPHEREx
    transient study. The check therefore rated the novelty of this detection unverified.
- The local arXiv metadata copy, searched on 7 December 2026 (newest version dates 3-4 December 2026): no title,
  abstract or comment contains "ahygn" or "aaudhyz".
- Not checked: the text of ATel 17945 (unreadable), TNS object pages (HTTP 403 on 2026-11-27), and any CBET.

The discovery team may already have the SPHEREx data, so we call the result apparently unpublished.

**Earlier public mentions by the project.**
- On 27 November 2026, in an entry dated 03:08 UTC, the project's public live-updates page reported PRIME26ahygn as
  an unverified lead: SPHEREx saw it saturated 6.5-9.4 days before its listed date.
- In an entry dated 05:47 UTC the same day, it reported the detection 9.4 days before PRIME's date. That post also
  gave a 700-800 K dust reading at 5-9 Jy, the inference that the nova erupted weeks earlier while the bulge was too
  close to the Sun, and a median lead time for the other novae. This record gives no dust temperature, quotes the
  saturated fluxes only as order-of-magnitude values, does not test the eruption-time inference, and does not use the
  median lead (sections 5 and 6).
- On 28 November 2026, in an entry dated 18:08 UTC, a figure caption on the same page mentioned the object
  ("PRIME26ahygn's window already contains its eruption"; section 8).

**Not new:**
- A SPHEREx pre-discovery detection of a Galactic nova was reported earlier for V572 Vel (Banerjee et al., ATel 17601,
  15 January 2026).
- SPHEREx dust in V572 Vel was reported in ATel 18127.
- Earlier SPHEREx work classified Galactic infrared transients, including novae (Karambelkar et al. 2026).

## 8. Relation to other records

- **`tess-hnfdeep-at2026hnf`** (draft) reports a pre-eruption precursor of the LMC nova AT 2026hnf. It includes a
  separate frozen-rule census of nova precursors (novapre_spx). In that census, PRIME26ahygn's window gives Q = 3.98,
  below its detection threshold of 5; that record notes that the window "already holds the eruption". The two
  censuses ask different questions (a weeks-long rise before eruption versus a detection before discovery) and use
  different statistics, references and sample selections. This record does not explain why a window that holds a
  source tens to hundreds of mJy bright in D2-D3 (section 4.4) gives Q below threshold.
- **`tess-mcnovae-at2025xvc`** (draft) reports TESS timing and SPHEREx dust formation in the LMC nova AT 2025xvc. It
  uses PRIME26ahygn as one of four controls for its SPHEREx pipeline. Its photometry there shares this census's code
  basis, so it is not independent. Its dust test A flags PRIME26ahygn at days 120-200 (ratio 60, z 114); that record
  does not count this as a clean positive control, because the bulge reddening cannot be separated. This record makes
  no dust claim (section 5).
- **The project's SPHEREx afterglows record** (sci:sha256:af7bba5062929c8fa0a6f42a161dd15c00c047ac3cd1aa6fa39399e4c6032a19)
  ships redacted copies of the L2 reader and ePSF library this census used. It holds no nova result.

## 9. Files

| file | what it is | sha256 |
|---|---|---|
| `files/fig1_prime26ahygn_spherex.png` | figure: brightest pixel per exposure in three passes; excess flux in pass 1 | `4f557ba15793b2d7a6ba4b730fb046e1c722f42d333000d68b21ae17b2ec4d7d` |
| `files/prime26ahygn_spherex_photometry.csv` | the check's aperture photometry at PRIME26ahygn, 307 rows (exposure x detector), with flags and notes | `0a255c0670a68bb245b0a38a1f381bcab2939527abfc43f2de212e4d52d23171` |
| `files/prime26ahygn_pass_summary.csv` | per pass and detector: counts, saturation, brightest-pixel and median-excess summaries (artefact sample left out) | `c9799ed7db51b8b1700b4bd5f8f231854204f05875d649857f2794a2cb384a61` |
| `files/prime26ahygn_position.csv` | offsets of the new source from the nova position, and the control star | `26b12729400447b81488d0e6dcb6e06e970547e59136185f3266ed7655afb857` |
| `files/census56_first_detection.csv` | the 56 census objects: SPHEREx coverage, first detection, pre-discovery yes/no | `47d34d5a69b62e25afdf0bb4876e541a234c6d386b2df4af6dffbd7944e07395` |
| `files/key_numbers.json` | numbers of sections 4.1-4.3, computed by the script | `e65ae0cdcf19b2d7e22b42399a563d5345250a7b4a4ff4720309694d7281dafc` |
| `files/frozen_rules/novapre_rule.json` | the census rule, frozen 2026-11-27 03:59:35 UTC (byte-identical to the project file) | `4ee2014767b4a81a660f3f84401ea89c565845a23a4ed38b5ec4a1bb76904db8` |
| `files/frozen_rules/novapre_check_pixmax_rule.json` | the check's pixel-maximum rule, frozen 04:49:32 UTC (byte-identical) | `f25f3b6054eafe1046781200517062393dd2cd8911004a6c9757ffe1508a6596` |
| `files/code/make_record_files.py` | script that builds every table, the key numbers and the figure | `3da8f4d9003054664be260723664b4a58b708f2c2b507c41f4e44a717312a02a` |

Column notes:
- `prime26ahygn_spherex_photometry.csv`: the check's aperture photometry, one row per exposure and detector.
  - Fluxes and excesses are in µJy; the excess is over pass 0.
  - `n_overflow_core` counts OVERFLOW pixels within 1.5 pixels of the position.
  - `pixel_max_core_MJy_sr` is the brightest pixel within 1.5 pixels.
  - `note` marks the artefact sample, masked saturated fluxes and flags.
- `prime26ahygn_pass_summary.csv`: the D1 pass-1 row leaves out the artefact sample (16 of the 17 measurements).
- `prime26ahygn_position.csv`: `offset_total_arcsec` is the length of the east and north offsets, computed by the
  script.
- `census56_first_detection.csv`: per object, the first SPHEREx detection (UTC) and whether it precedes the earliest
  reported detection. It holds no discovery dates.
  - The detection is the census rule's, except for V4371 Oph and TCP J17520680-2343207, where the check corrected
    it.
  - The four SAT-only detections on objects bright in quiescence (AG Dra, AX Per, 1A 1118-61, IRAS 21204+4913) are
    marked "rejected", with a short reason.
  - The check's rule also flagged slightly earlier visits for 4U 0115+63 (2026-08-03) and AT 2026stb (2026-08-29), and an
    artefact at Cha 1107-7626. None of these precedes the object's earliest reported detection, and none is in the
    table.
- `key_numbers.json`: the numbers of sections 4.1-4.3, as computed by `files/code/make_record_files.py`.
- `frozen_rules/`: the two rule files, byte-identical to the project's files (section 10 lists the project hashes).
- `code/make_record_files.py`: builds every table, `key_numbers.json` and the figure from the project's result files.
  Run it as `python3 -I make_record_files.py <census results> <check results> <output folder>`. It reads no network
  resource. It is new code written for this record; nothing in it needed redaction.

## 10. Data sources and provenance

**SPHEREx.**
- L2 images: SPHEREx DR1 Spectral Images (doi:10.26131/IRSA678) and SPHEREx Quick Release 3 Spectral Images
  (doi:10.26131/IRSA662), at IRSA.
- The exposure index was checked against IRSA TAP on 2026-11-27 (latest exposure end MJD 61332.0039).
- The census read cut-outs on 2026-11-27 between 03:20 and 03:41 UTC, and the check between 04:20 and 04:44 UTC.
- To re-fetch, query IRSA's SPHEREx exposure table for the position and read the L2 files named by `obs_id`.

**Other sources.**
- CatWISE2020 (doi:10.26131/IRSA551), 2MASS PSC (doi:10.26131/IRSA2) and NEOWISE-R (doi:10.26131/IRSA144) at IRSA:
  neighbours and counterpart checks.
- Object list and dates: K. Mukai's Recent Novae list (https://asd.gsfc.nasa.gov/Koji.Mukai/novae/novae.html, read
  2026-11-27), ATel and CBAT pages, TNS, SIMBAD and VSX (positions of some objects).
  - Public ZTF alert light curves through the ALeRCE broker (https://api.alerce.online/ztf/v1/) entered the dates of
    6 objects (V691 Ser, PRIME26ahygn, AT 2026lck, AT 2026ldc, V2104 Aql, AT 2026stb).
  - Only single values are quoted in the text. No rows from these sources are shipped.
  - The census table ships identifiers and our own values only.
- The check's completeness test used a VSX listing through the CfA VizieR mirror; none of it is shipped.
- The earlier blind-plane analysis and the project's live-updates entries are listed below; nothing from them is
  shipped.

**Project files used (not shipped; sha256 as on disk on 7 December 2026, paths relative to the project):**

| project file | sha256 |
|---|---|
| `results/spxnova/novapre/rule.json` (frozen rule; shipped byte-identical) | `4ee2014767b4a81a660f3f84401ea89c565845a23a4ed38b5ec4a1bb76904db8` |
| `results/spxnova/novapre_check/pixmax_rule.json` (check's rule; shipped byte-identical) | `f25f3b6054eafe1046781200517062393dd2cd8911004a6c9757ffe1508a6596` |
| `results/spxnova/novapre/objects_results.csv` | `149a4c0800ae04d87af6f8e37019b14691c111ba9a0eaed94f0c29ecab74b043` |
| `results/spxnova/novapre/objects_summary.csv` | `fbddcc07cead8d89f6ddddad9246c14b446064df51c8c7f67d926110a598b4fd` |
| `results/spxnova/novapre/summary.json` | `eb312c62890a24ec94f5cf55490240c58ba058a1d3b289e488f658ed807d5095` |
| `results/spxnova/novapre/coverage.csv` | `201cfc1888cb0b39d4a3ce881cbe6ba93d9c8e9ce650be7d7ab7d26d5d1fecf7` |
| `results/spxnova/novapre_check/prime_apphot.csv` | `a9cadd2fc72cb3d2c7616976cbb90171730d433b18b95c5f812edddad3e74f5d` |
| `results/spxnova/novapre_check/centroids.txt` | `8cbb9e3c328e1abbdc3d78d857d31fe67097e21b78bf49ee006218cf11f6ab05` |
| `results/spxnova/novapre_check/objects_summary_corrected.csv` | `fe24ccfeeed10a3c23902304cf8472db3bc9e59ca1ef136b05322c59350f4302` |
| `results/spxnova/novapre_check/corrections_log.csv` | `33f3619629594e748f47579a23620dcffcfa34db07795b035c50886903b291c5` |
| `results/spxnova/novapre_check/pixmax_first_detection.csv` | `f4b8bb6f3e466b9b0b39f5f986c54676ede43bf6b98903a93b0b65c3eecbcfc9` |
| `notes/spxnova_novapre.md` (census write-up) | `3c6cf1f11a0486ccd43af32d607eea0ba3ffe1a9d5c894e66748517dbc192570` |
| `notes/spxnova_novapre_check.md` (check write-up) | `2a5704f4db8d6a9494a8fcb2404845a584659ebe7e45663e2447082e41020eb0` |
| `notes/spxnova_progress.md` (timestamped progress lines) | `827b48cbcf594a5031bbc28c52fec5edd61706a918b79ef93c5e05f93ed617a9` |
| `code/spxnova/novapre/calib.py` (declares the rule) | `a7e01adfc1ced97764c2fae2621c093e61a8a0b5c7bcd2801babd0d6034b2228` |
| `code/spxnova/novapre/evalobj.py` (applies the rule) | `ec81495ed95e5e617ef05ad46d8bd8eb325289e41dc381b71afd8cca77524195` |
| `code/spxnova/novapre/ana.py` | `4846d221a4815c78dfbe02d6d542a62d769cb3ea2f825109f925bc62d6d977dc` |
| `code/spxnova/novapre/fit.py` | `33d5779ec84dcca8da3c96b6c89dc0e31b42461913f26cfd875b6976f85dd7d5` |
| `code/spxnova/novapre/fetch.py` | `f8719959266265e2e9be9b95cda59b23b86fe8a95e35c60fa97b2cd6f15cf478` |
| `code/spxnova/novapre/common.py` | `83e550ec4499c67e20f293cbc5aec4d3e9b7e1d5cb00f87b99cdb7d3d4f18169` |
| `code/spxnova/novapre_check/fetch.py` | `41fcd73d5d85e6defb40fb8fb23fc6a827b951d5d5d22e42ca98a653b53441d3` |
| `code/spxnova/novapre_check/apphot.py` | `65b2084df7b0e2ac52b0fcd48b8a1b90c4caedeaa8d2db2813fe38d6fde8d710` |
| `code/spxnova/novapre_check/centroid.py` | `cd81eaed30ff58785844f4b5071b19bdf25a867001db180a3e26b901d484ef40` |
| `code/spxnova/novapre_check/pixmax_fast.py` | `e7f22a23f6687f85c395ed122f8ccd282181e2257c7722d36c410258971cc4f4` |
| `code/spxnova/novapre_check/corrections.py` | `2602536cfb4d606d59c6b790e3166bc8c9b6a0f0354faf8d0196832e0e12bdca` |
| `code/spherex_census2/psflib.py` (ePSF library, last changed before the run) | `56375565a2ae7bebef631834da92217465ad7e171142191aceca07dd72cd45c5` |
| `code/campaign1/spherex_bursttimes/spxlib.py` (L2 reader, last changed before the run) | `531db1d8bf741ec8815a5cacf674836ac855d34ecbe8e16a99cb75d47fdf3682` |
| `results/spxnova/novapre/dates.csv` (date sources per object, including the ALeRCE entries) | `334a0f07774161c68bda579794de6705113b2d10035988803e2879ee2aaf8427` |
| `results/spxnova/novapre/lit/mukai_2025_2026.csv` (Recent Novae rows read for the census; Discovery and Peak columns) | `1f8895a351e96cf592aee0d58ee9e284c381d8b1a83a209ebf4c406f8463e05d` |
| `results/spxnova/novapre_check/ads_novelty.json` (the check's ADS searches) | `0932b22ada59460aacfd9e18895f469ffbbb79363f4f131e1840f8f331fbc0cb` |
| `notes/spherex_blind_progress.md` (blind-plane progress log; pilot recovery of PRIME26ahygn as a control) | `9712ecb0bf708bc5127df183cdb9e3f737b3c484d18abb4310d81664d5ac4665` |
| `notes/spherex_blind_check.md` (blind-plane check; first notice of the saturated position) | `90f10bd35073f2412cf53a0293b9a9878639c7e00f06fddca6ce872074eb9d82` |
| `results/updates/u56.json` (live-updates entry of 27 November 2026, 03:08 UTC: the lead) | `1e9d70146a94e32792dae3a47188d087ef474dfd6929e92e635d14dc911945d2` |
| `results/updates/u57.json` (live-updates entry of 27 November 2026, 05:47 UTC) | `7681df9719713354d72240f406b6fceeacd91876d0180dc0b42ba27273b09596` |
| `results/updates/u70.json` (live-updates entry of 28 November 2026, 18:08 UTC) | `aefcbc50dfd9df4ba0163c89cdf7f28ee332f95f113b47f205c798e347a62c9b` |
| `results/updates/updates.json` (all live-updates entries, with their times) | `65c3fdfeb497d458fb5a2a548629fedbf4385d7bf9be2b96d8ea8a36972889ec` |

The project code is not shipped. It contains local paths, and the census's date curation holds text from ATel and
CBAT pages. The record's own script is enough to rebuild every shipped table and the figure from the project's result
files.

## 11. Use of AI

AI agents (Claude Code) did all of the work:
- the earlier SPHEREx Galactic-plane blind search and its check (2026-11-26/27), which first noticed the saturated
  position of PRIME26ahygn, a control nova there, so the detection was known project-wide before the census rule
  was frozen;
- the census analysis (2026-11-27, 03:07-04:25 UTC);
- the adversarial check (04:16-05:00 UTC), by a separate AI agent with its own cut-outs and photometry, and its own
  rule threshold applied to the census's brightest-pixel values;
- the writing of this record (7 December 2026), by an AI agent of the publishing hub. It used only the project's
  files and the local arXiv metadata copy, made no new measurements, and computed every shipped table with the
  included script.

No person reviewed the analysis or this record before publication. The publishing hub signs and publishes it under the
owner's standing authorization.

## 12. Acknowledgements and third-party sources

The providers' standard acknowledgement texts, verbatim, as given in the project's published records:
- "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics
  and Space Administration and operated by the California Institute of Technology."
- "This publication makes use of data products from the Spectro-Photometer for the History of the Universe, Epoch of
  Reionization and Ices Explorer (SPHEREx), which is a joint project of the Jet Propulsion Laboratory and the
  California Institute of Technology, and is funded by the National Aeronautics and Space Administration."
- "This publication makes use of data products from the Near-Earth Object Wide-field Infrared Survey Explorer
  (NEOWISE), which is a joint project of the Jet Propulsion Laboratory/California Institute of Technology and the
  University of California Los Angeles. NEOWISE is funded by the National Aeronautics and Space Administration."
- "This publication makes use of data products from the Wide-field Infrared Survey Explorer, which is a joint project
  of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of
  Technology, and NEOWISE, which is a project of the Jet Propulsion Laboratory/California Institute of Technology.
  WISE and NEOWISE are funded by the National Aeronautics and Space Administration." (CatWISE2020: Eisenhardt et al.
  2020; Marocco et al. 2021.)
- "This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project of the
  University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology,
  funded by the National Aeronautics and Space Administration and the National Science Foundation."
- "This research has made use of the SIMBAD database, operated at CDS, Strasbourg, France" (Wenger et al. 2000).
- "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23"
  (Ochsenbein et al. 2000).
- "This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO, Cambridge,
  Massachusetts, USA." (Watson et al. 2006).

The following sources have no acknowledgement text in the project's published records. They are cited, and nothing
from them is shipped:
- The Astronomer's Telegram: ATel 17601, 17945 and 18127 (https://www.astronomerstelegram.org/).
- CBAT: CBET 5574 and the TOCP pages (http://www.cbat.eps.harvard.edu/).
- The Transient Name Server (https://www.wis-tns.org/).
- K. Mukai's Recent Novae list (https://asd.gsfc.nasa.gov/Koji.Mukai/novae/novae.html).
- Zwicky Transient Facility (ZTF) public alerts, through the ALeRCE broker (https://api.alerce.online/ztf/v1/), used
  for the first-detection dates of some objects. ZTF public releases:
  https://www.ztf.caltech.edu/ztf-public-releases.html. Terms pages not checked (no network access while drafting).
- NASA ADS (https://ui.adsabs.harvard.edu/).

The hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544 explains which
material the record's LICENSE covers.

## References

- Banerjee, D. P. K., et al. 2026, ATel 17601, "Detection of Nova V572 Vel by SPHEREx that precedes the optical
  discovery" (https://www.astronomerstelegram.org/?read=17601).
- Banerjee, D. P. K., et al. 2026, ATel 18127, "Detection of dust in the nova V572 Velorum from SPHEREx observations"
  (https://www.astronomerstelegram.org/?read=18127).
- Bock, J. J., et al. 2026, ApJ 999, 139 (doi:10.3847/1538-4357/ae2be2; arXiv:2511.02985; the SPHEREx mission).
- Karambelkar, V. R., et al. 2026, ApJL 1000, L8 (doi:10.3847/2041-8213/ae4aa9; arXiv:2602.07129; SPHEREx Galactic
  infrared transients, including novae).
- Masegian, A., et al. 2026, ATel 17945, "PRIME discovery and IRTF confirmation of a bright nova PRIME26ahygn at the
  Galactic center" (https://www.astronomerstelegram.org/?read=17945; text not read).
- CBET 5574 (discovery of V572 Vel; cited through ATel 17601 and CBAT).
- Eisenhardt, P. R. M., et al. 2020, ApJS 247, 69 (doi:10.3847/1538-4365/ab7f2a; CatWISE).
- Marocco, F., et al. 2021, ApJS 253, 8 (doi:10.3847/1538-4365/abd805; CatWISE2020).
- Ochsenbein, F., Bauer, P., & Marcout, J. 2000, A&AS 143, 23 (doi:10.1051/aas:2000169; VizieR).
- Watson, C. L., Henden, A. A., & Price, A. 2006, Society for Astronomical Sciences Annual Symposium 25, 47 (VSX).
- Wenger, M., et al. 2000, A&AS 143, 9 (doi:10.1051/aas:2000332; SIMBAD).
