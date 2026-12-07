# TESS FFI star positions shift radially outward with Gaia BP-RP colour by 0.088-0.099 px (1.85-2.07 arcsec) per mag at 1600-2000 px off-axis: a Gaia-calibrated field profile from 4 camera-sectors, with pilot flare, RR Lyrae and blend-flag uses

> **What this is.** A calibration and methods pilot from the tess project (one day, two successive AI agent
> sessions, 2026-11-21). In TESS full-frame images (FFIs), the fitted position of a star, compared with its Gaia DR3
> position, moves radially away from the camera's optical axis as the star gets redder in Gaia BP-RP. We give the size of this shift across the
> field for 4 camera-sectors (S97 cam1, S97 cam3, S99 cam2, S84 cam1; 3 distinct cameras, camera 4 not calibrated),
> measured on 1885-2973 isolated Gaia stars per camera-sector in the fitted cutouts.
>
> **Main result.** The radial colour slope is not proportional to field radius. It rises from about 0.00-0.015 px per
> mag of BP-RP within 400 px of the axis to a peak of 0.088-0.099 px/mag (1.85-2.07 arcsec/mag at 21 arcsec/px) at
> 1600-2000 px, then falls to 0.033-0.071 px/mag in the field corners. The four camera-sectors agree to about 10-13%
> between 800 and 2400 px. The gaia project measured the same effect independently, earlier on 2026-11-21, on 3 other
> sectors (+1.40, +1.81 and +2.08 arcsec/mag at 6.4-11.2 deg off-axis), and published it on 2026-12-07
> (sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df, Part D); its values are consistent
> with this profile within their 14-18% errors, a loose test (Section 4.5).
>
> **What is not new.** The effect itself is known. TESS-team documents say the TESS PRF/PSF is chromatic and varies
> over the field (TESS Instrument Handbook, Sullivan et al. 2015, Chrisp et al. 2015), but none of the documents read
> gives a number. The idea that a chromatic PRF turns a one-band space photometer into a multi-colour one, including
> flare temperatures and a Gaia-based calibration, is from Hedges et al. (2021) for Kepler. Three Gaia-calibrated
> TESS colour slopes at 6.4-11.2 deg are already published by the gaia project (above). What may be new, as far as
> checked (no ADS full-text search), is the binned full-field profile: 0 to about 2800 px, including the fall beyond
> 2000 px and in the corners, on 4 camera-sectors.
>
> **Main caveats.** (1) The mechanism is open: lateral colour in the lenses, red light absorbed deeper in the thick
> CCDs under oblique beams, and colour-dependent PSF asymmetry read through a Gaussian fit are not separated. (2) The
> per-mag coefficient is calibrated mostly on stars with BP-RP between 0.65 and 1.41, and is not linear in colour.
> (3) The absolute colour scale is uncertain by at least +-30%. (4) Centroids were not re-measured from pixels for
> this record. (5) The flare, RR Lyrae and blend-flag uses are pilots; flare temperatures are not reliable, and the
> blend flag also fires (at 3.9 sigma) on the unblended control, with no threshold set.
>
> **Kind of result.** A measured instrumental calibration (a detection of a known effect, quantified), plus pilots.
> Nothing was pre-registered.

## 1. Question

TESS has four refractive cameras and one broad band (about 600-1000 nm). Refractive optics can image light of
different colours at slightly different places, and thick CCDs absorb red light deeper than blue light. Either effect
moves a star's apparent position by an amount that depends on its colour. How large is that shift in TESS FFIs, in
which direction does it point, and how does it change across the field? Can it be used as a second colour channel:
to tell the colour of a flare's light from the 20-s position of a flaring star, to follow the colour of a pulsating
star, or to flag a blend?

## 2. Data

- **TESS FFIs** (calibrated SPOC 200-s FFIs, MAST). For each camera-sector, 10 FFIs with quality flag 0 near the
  middle of the sector, median-stacked: S97 camera 1, S97 camera 3, S99 camera 2 and S84 camera 1. S97 and S99 data
  are from 2025-26; S84 is from 2024. Camera-sector runs for S97 cam4 and S99 cam4 stalled when the ESA Gaia archive
  did not respond, so camera 4 is not calibrated.
- **Gaia DR3** (gaia_source, ESA archive TAP): positions, proper motions, G, BP-RP and RUWE of stars around each
  cutout, fetched on 2026-11-21 during the runs (the per-star tables were written between 08:04 and 08:57 UTC that
  day, file times). The query is in Section 9. Gaia DR3 vari_rrlyrae gave the colour amplitude of one RR Lyrae
  control star.
- **20-s and 2-min target pixel files** (SPOC, MAST) for the pilots: 9 flare stars (S97, S99, S103), the RRab star
  TIC 437761208 (S84, 20 s), three blended RRab stars (S86 20 s; S67 and S68 2 min) and the M dwarf
  SIPS J1809-7613 = TIC 343648067 (S103, 2 min).
- **The gaia project's measurement** (Section 4.5): its verifier's field-star slopes in TESScut cutouts of sectors
  14, 37 and 41 (`fieldstar_slopes.csv`, file time 2026-11-21 03:17:50 UTC), published in Part D of
  sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df.

## 3. Methods

**Star selection.** In each camera-sector, 25 cutouts of 120 x 120 px per CCD (a 5 x 5 grid, 100 cutouts per
camera-sector; 87 for S99 cam2: the project's fit skips cutouts with fewer than 12 stars or without Gaia data). Gaia
stars with 9 < G < 14.5, RUWE < 1.4 (or no RUWE), a finite BP-RP, at least 2 px inside the 120-px cutout and no other
Gaia source within 4 px brighter than G + 3 were kept. Gaia positions were propagated with the proper motions to the
epoch of the FFIs and projected with the SPOC WCS.

**Centroids and colour slope.** Each star's position was fitted with a Gaussian PSF on the median-stacked image. In
each cutout with at least 12 stars, the offsets dx and dy from the Gaia positions were fitted with an affine term in
pixel position plus a linear term in BP-RP (3 rounds of 5-sigma clipping). The colour terms were projected on the
radial and tangential unit vectors about the camera's optical axis, taken as the science-area corner shared by the
four CCDs (CCD 1 and 3 at column 2091, row 2047; CCD 2 and 4 at column 44, row 2047; 0-based; CCD gaps ignored). The
field radius r of a cutout is the mean distance of its stars from that corner. This gives one radial slope and one
tangential slope (px per mag of BP-RP) per cutout.

**Profile and summary model.** The main deliverable is the binned radial profile: the inverse-variance weighted mean
of the per-cutout radial slopes in 400-px bins of r, the last bin holding the field corners (2400 px to the largest
r, 2797-2806 px). Errors are scaled by sqrt(chi2/dof) within each bin where that exceeds 1. The project's own
single-number model is a through-origin fit slope = k r; we give k only as a summary, with errors scaled by
sqrt(chi2/dof). Where a slope is needed at one radius (the pilots), the project's local estimator is used: a
weighted straight-line fit to the cutouts within +-350 px, with a 0.01 px/mag floor added in quadrature to each cutout error.

**Pilots.**
- *Flares (20-s and 2-min stamps).* Each frame is modelled as a constant plus a scaled, shifted copy of the local
  quiescent template (median of quiet cadences within +-0.05 d). The fitted shifts s are regressed on the flare
  fraction phi of the aperture flux: s = phi delta, separately for the radial and tangential components. delta is
  the offset of the flare light from the quiescent star; errors are bootstrapped over flare events. delta divided by
  the local slope gives a Delta(BP-RP)-equivalent of the flare light.
- *RR Lyrae.* 10-min bins of the 20-s stamp; the radial and tangential shifts are regressed on TESS magnitude
  (slope b, px per TESS mag; not the same unit as the colour slopes above, which are per mag of BP-RP). The ratio of
  b to the value predicted from the local calibration slope and the Gaia DR3 colour amplitude is the response.
- *Static M dwarf.* In the S103 stamp of TIC 343648067, a multi-star Gaussian-PSF fit at all Gaia stars in the stamp
  gives the offset of the quiescent target from its Gaia position, against a prediction from the pooled-camera slope.
- *Blend flag.* A tangential term that is large compared with the radial term is read as possible contamination,
  since a pure colour shift is radial. No threshold was set in advance (Section 4.6 (d)).

**What was decided when.** Nothing was pre-registered. The project chose the model, bins and controls during the
work. The profile bins and the scaled-error convention here follow the adversarial check of 2026-12-07.

**Recomputed for this record.** From the project's per-cutout tables we recomputed k, its scaled errors, all chi2
values, the binned profile, the tangential statistics, the agreement between camera-sectors, the local slopes used by
the pilots and the comparison with the gaia project (`files/make_tables.py`). The centroids themselves were not
re-measured: the FFI stacks and the Gaia cache are no longer on disk, so every check here is downstream of the stored
per-cutout fits.

## 4. Results

### 4.1 The binned radial profile

Weighted mean radial slope in px per mag of BP-RP, +- the scaled error, with the number of cutouts in brackets
(`files/radial_profile.csv`; multiply by 21 for arcsec per mag):

| r bin (px) | S97 cam1 | S97 cam3 | S99 cam2 | S84 cam1 |
|---|---|---|---|---|
| 0-400 | 0.014 ± 0.018 (4) | 0.015 ± 0.013 (4) | 0.006 ± 0.007 (4) | 0.000 ± 0.021 (4) |
| 400-800 | 0.032 ± 0.009 (12) | 0.033 ± 0.007 (12) | 0.037 ± 0.006 (12) | 0.049 ± 0.007 (12) |
| 800-1200 | 0.068 ± 0.007 (16) | 0.063 ± 0.008 (16) | 0.067 ± 0.005 (14) | 0.061 ± 0.003 (16) |
| 1200-1600 | 0.078 ± 0.007 (19) | 0.088 ± 0.008 (17) | 0.088 ± 0.004 (16) | 0.078 ± 0.003 (19) |
| 1600-2000 | 0.088 ± 0.005 (17) | 0.098 ± 0.006 (19) | 0.099 ± 0.005 (16) | 0.088 ± 0.004 (17) |
| 2000-2400 | 0.080 ± 0.007 (20) | 0.088 ± 0.005 (20) | 0.092 ± 0.005 (17) | 0.083 ± 0.003 (20) |
| 2400 to corner (2797-2806) | 0.057 ± 0.007 (12) | 0.071 ± 0.005 (12) | 0.033 ± 0.007 (8) | 0.051 ± 0.007 (12) |

- **Direction.** Redder stars sit further from the camera axis. 94%, 94%, 95% and 97% of cutouts have a positive
  radial slope (46, 55, 62 and 65 cutouts above 3 sigma).
- **Peak.** 0.0986 px/mag (S99 cam2, 1600-2000 px), i.e. 2.07 arcsec per mag of BP-RP; the lowest camera-sector peak
  is 0.088 px/mag (1.85 arcsec/mag; S97 cam1 and S84 cam1). A 1-mag colour difference therefore moves light by up to
  about 0.1 px (2 arcsec) at that radius.
- **Agreement.** Between 800 and 2400 px, the four camera-sectors span 10-13% of their mean in each bin (standard
  deviation 5-7%). The spread is larger at 400-800 px (S84 cam1 is 1.5 times S97 cam1) and in the corner bin (S99 cam2
  is about half of the others). With the outer edge of the corner bin at 2800 px instead, the corner values are
  0.061, 0.071, 0.033 and 0.060.
- **Correction to the project note.** Recomputed from the per-cutout tables, the note's profile differs in every bin.
  Rounded to 3 decimals, the differences are up to 0.003 px/mag in the innermost bin (0.017/0.015/0.004 there for
  S97c1/S97c3/S99c2, now 0.014/0.015/0.006) and up to 0.002 px/mag elsewhere (e.g. S97 cam3 at 400-800 px: 0.035 in
  the note, 0.033 here; S99 cam2 at 2000-2400 px: 0.094 and 0.092). At 1600-2000 px the note has S97 cam3 highest
  (0.099); the recomputation has S99 cam2 highest (0.0986). The S84 cam1 column (0.000 in the innermost bin) is added.
  The note and the project catalogue also left out the corner bin.

![Binned radial colour profile](files/fig_radial_profile.png)

**Figure 1.** (a) Binned radial colour slope against field radius for the four camera-sectors (scaled errors; points
offset by a few px for legibility), the range of the four through-origin fits k r (grey band), and the gaia project's
independent field-star slopes (black crosses; converted from arcsec to px at 21 arcsec/px and placed at the nominal
radius angle x 3600/21). (b) Per-cutout radial (blue) and tangential (orange) colour slopes for all 387 cutouts; 9 of
the 774 values fall outside the plotted range.

### 4.2 Single-number summary k, and why it is only a summary

(`files/k_summary.csv`)

| camera-sector | stars measured | cutouts | k (1e-5 px/mag/px), scaled error | chi2/dof of k r | chi2 of k r | chi2 of a constant |
|---|---|---|---|---|---|---|
| S97 cam1 | 2779 | 100 | 3.99 ± 0.19 | 2.42 | 239.4 | 222.6 |
| S97 cam3 | 2959 | 100 | 4.33 ± 0.17 | 2.78 | 275.1 | 291.4 |
| S99 cam2 | 1958 | 87 | 4.24 ± 0.21 | 9.42 | 810.4 | 610.6 |
| S84 cam1 | 2973 | 100 | 4.06 ± 0.15 | 4.83 | 478.4 | 325.1 |

S99 cam2: 1958 stars measured, 1885 of them in the 87 fitted cutouts (1843 kept after clipping); the other 73 are in
8 cutouts skipped for having fewer than 12 stars, and 5 cutouts have no measured star. For the other three
camera-sectors every measured star is in a fitted cutout.

- The four k agree: range/mean 8.3%, chi2 2.36 for 3 dof (p 0.50), weighted mean 4.15 ± 0.09 e-5 px per mag per px.
  The two camera-1 sectors sit about 6% below cameras 2 and 3 (1.5 sigma). The unscaled errors in the project note
  (0.07-0.12 e-5) are too small by the factors sqrt(chi2/dof).
- But k r fits badly (chi2/dof 2.4-9.4), and a slope that does not depend on radius at all fits better in 3 of 4
  camera-sectors. At each bin's mean radius, k r divided by the binned slope runs from 0.28 (inside 400 px) to 2.06
  (corner bins), and reaches 3.45 in the S99 cam2 corner bin. So k r gets the local slope wrong by factors of about
  0.3 to 3.5 (undefined in the S84 cam1 innermost bin, where the binned slope is about zero): use the binned profile
  or the local slope, not k r.
- k depends on the estimator, by up to about 23%: unweighted, k is 3.72-4.68 e-5 (recomputed); the adversarial check
  found 3.56-4.38 e-5 with only BP-RP 0.5-2 stars, and 8-22% lower values with only BP-RP < 1.5 stars (not
  recomputed here: it needs the per-star Gaia colours). Adding a G-magnitude term changed k by under 2% (check).

### 4.3 A radial effect about the camera axis; tangential terms

- **Tangential means** (weighted, px/mag): +0.0008 ± 0.0018 (S97 cam1), +0.0010 ± 0.0019 (S97 cam3),
  +0.0020 ± 0.0012 (S99 cam2) and -0.0030 ± 0.0011 (S84 cam1; z -2.6, two-sided p 0.009). Against zero, the
  per-cutout tangential chi2 values are 130.1, 126.2, 85.5 and 148.7 for 100, 100, 87 and 100 cutouts (p 0.023,
  0.040, 0.52 and 0.0011). So there is a small excess tangential scatter, and a tangential floor of about
  0.003 px per mag of BP-RP.
- **Not a pixel-frame shift.** A fixed (dx, dy) colour shift in each CCD's pixel frame fits worse than the radial
  model on all 16 CCD-sectors (adversarial check; not recomputed).
- **Axis position.** Fitting the point that the shifts radiate from puts it 25-577 px from the assumed corner, median
  about 155 px (adversarial check; not recomputed). The assumed axis is therefore approximate, which affects mainly
  the innermost bins.

### 4.4 Colour range and nonlinearity

- In a typical cutout 90% of the calibration stars lie between BP-RP 0.65 and 1.41 (medians over cutouts of the 5%
  and 95% quantiles, computed here from the project's per-cutout tables); the adversarial check put the full span at
  about 0.6-2.5. The per-mag coefficient applies to that range.
- The response is not linear in colour. At r = 1200-2400 px, stars bluer than BP-RP 1.0 move only 0.65-0.83 times
  the linear slope; the bootstrap 16-84% range excludes 1 in all 4 camera-sectors. At the RR Lyrae control's radius
  (881 px) the test is inconclusive (adversarial check; not recomputed).
- Colour from position alone (S99 cam2, cross-validated): BP-RP recovered with MAD sigma 0.32 mag at G 9-11 and 11-12,
  0.35 at G 12-13 and 0.38 at G 13-14.5 (correlation 0.76 at G < 12, 0.41 over all). The check found that at
  G 12-14.5 this is no better than the sample's own BP-RP spread (0.314 and 0.190 mag), so it is informative only at
  G < 12.

### 4.5 Independent measurement by the gaia project

The gaia project's TESS centroid lane met the same effect while testing whether TESS can measure two-clock
separations of 2+2 quadruples, and its verifier measured it on field stars (lkprf PRF fits of 14-15 isolated Gaia DR3
stars in 41 x 41-px TESScut cutouts, a global affine fit, then a local PRF fit per star). The lkprf PRF models have no
colour dimension (Section 5.3). Radial slopes: **+1.40 ± 0.20 (S41), +1.81 ± 0.33 (S14) and +2.08 ± 0.38 arcsec/mag
(S37)**, at field angles 6.35, 9.68 and 11.16 deg; cross-axis slopes -0.11 ± 0.16, -0.21 ± 0.32 and
-0.06 ± 0.29 arcsec/mag. Its file is dated 2026-11-21 03:17:50 UTC, before the tess project's calibration outputs of
the same day (08:04 to 08:57 UTC, file times), and its code and sectors are different.

Compared at r = angle x 3600/21 px (`files/gaia_fieldstar_comparison.csv`), the tess local slopes are 1.28-1.45,
1.70-1.94 and 1.77-2.00 arcsec/mag across the four camera-sectors, and k r gives 0.91-0.99, 1.39-1.51 and
1.60-1.74. The gaia values lie 0.2, 0.0 and 0.5 sigma (their errors) from the mean local slope, and 2.3, 1.1 and 1.1
sigma above the mean k r. They are consistent with the profile; the comparison mildly disfavours k r, most clearly at
6.35 deg.

The comparison is loose. The gaia fits use 14-15 stars per field, spanning BP-RP 0.27-3.09 over the three fields (a
wider range than the calibrators here), with a PRF estimator rather than a Gaussian; their errors are 14-18% of the
slopes; across its star cuts (all stars, RUWE < 1.4, G < 12.5) the gaia slope ranges from 1.15 to 2.49 arcsec/mag; and
its field angles are measured from the camera boresight (tess-point), not from the assumed CCD corner used here.

The gaia project's measurement is published in its record gaia-predr4-nulls-and-limits
(sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df, Part D). That record calls its
calibration thin (3 sector-fields, 14-15 stars each; 1.15 to 2.49 arcsec/mag across star cuts) and notes that in its
small sample the slope rises with field radius (not tested there). The same slopes are quoted in
gaia-kepler-centroid-twoclock (sci:sha256:fe177d1c90108b4d8a7660284973a0c9a76fcf708582711dcd419d8e8d669722), which
treats the corresponding colour systematic in Kepler. Both were published on 7 December 2026.

### 4.6 Pilot uses

All of these are pilots from one day's work; none has a measured false-alarm rate or an external calibration.

**(a) Flare colours from 20-s centroids** (`files/flare_pilot.csv`). Of 9 flare stars tried, 7 give a significant
radial offset, 3 of those 7 are flagged as blends, 2 are insignificant, and 4 are usable:

| star | sector, camera | r (px) | flare events | delta_rad (px) | delta_tan (px) | slope used |
|---|---|---|---|---|---|---|
| TIC 382552502 | S97, cam3 | 2065 | 67 | -0.175 ± 0.008 | -0.001 ± 0.008 | own S97 cam3 |
| TIC 29928567 (GJ 65 A and B both in the stamp) | S97, cam1 | 1418 | 56 | -0.219 ± 0.011 | -0.002 ± 0.006 | own S97 cam1 |
| TIC 201795667 | S97, cam3 | 1913 | 197 | -0.199 ± 0.010 | -0.08 ± 0.13 (uninformative) | own S97 cam3 |
| Proxima Cen (TIC 388857263) | S99, cam4 | 767 | 2 | -0.119 ± 0.006 (bootstrap over 2 flares; not reliable) | +0.007 ± 0.026 | pooled cameras, +10% systematic |

- Flare light sits radially inward of the quiescent star, i.e. it is bluer, at 20.6-22.2 sigma for the three S97
  stars. Proxima's two flares are also inward, but its error comes from a bootstrap over only 2 flare events and is
  not reliable. It also uses the pooled-camera slope (0.0446 px/mag) with a 10% systematic: at r = 767 px the local
  slopes of the four calibrated camera-sectors run from 0.043 to 0.052 px/mag, up to 16% from the pooled value, and
  camera 4 itself is not calibrated.
- The Delta(BP-RP)-equivalent of the flare light, relative to the star, is -1.88 to -2.80 mag for these four. The four
  usable flare stars are M dwarfs, redder than nearly all calibration stars, and the coefficient is not linear in
  colour (Section 4.4), so these values extrapolate the calibration.
- TIC 29928567 is GJ 65 A and B, 0.11 px apart (project note). Both are in the stamp, so the flare light, which comes
  from one of them, can sit off the pair's photocentre by a fraction of that separation for reasons other than
  colour. Part of its delta_rad may come from which star flared, and its Delta(BP-RP)-equivalent (-2.80, the most
  extreme of the four) is not a clean colour: the A/B TESS-band flux ratio and the flaring component are unknown. In
  `files/flare_pilot.csv` its label is therefore `AB_blend_unresolved`, not the project note's `clean` (changed
  after the tess project's fact-check); it stays marked usable, and it drives no headline result.
- TIC 201795667's tangential test is uninformative: its tangential error (0.13 px) is 13 times its radial error.
- Flagged: TIC 152475404 and TIC 166787846 (S97 cam3) have tangential terms of -0.120 ± 0.017 and +0.107 ± 0.015 px
  (about 7 sigma); TIC 343648067 (S103, 2-min) has a tangential term of +0.226 ± 0.068 px, and the target holds only
  35% of the window flux (project note). Insignificant: TIC 423750384 and TIC 271893367.
- Per 20-s cadence, the project reports a colour precision of +-0.25 mag only at the peak of the best flare
  (phi = 0.48, TIC 382552502); not recomputed.
- **Flare temperatures are not reliable** and are not given here: the absolute scale is uncertain (item (c)), the
  colour response is nonlinear, and the effective-wavelength conversion saturates for hot light.
- The project's summary file leaves the slope source empty for TIC 29928567 (marked usable) and for the two flagged
  S97 cam3 stars. We recomputed each slope: they equal the star's own camera-sector local slope at its radius to all
  printed digits (TIC 29928567: 0.0782 ± 0.0051 px/mag from 28 S97 cam1 cutouts). Only the label was missing; it is
  restored in the shipped table.

**(b) An RR Lyrae colour curve.** TIC 437761208 (RRab, P = 0.442263 d; S84 20-s, cam1, r = 881 px; Gaia neighbours
hold 0.2% of the window flux per the project note). Over 2961 bins of 10 min:
- Radial shift against TESS magnitude b = +0.02293 ± 0.00024 px per TESS mag (fainter is redder is outward, as
  predicted); tangential -0.00045 ± 0.00011 px per TESS mag (3.9 sigma, 2% of the radial term; see (d)); residual
  scatter 0.0026 px per bin. A Gaussian-PSF estimator gives 0.0240 ± 0.0003 (4.8% higher).
- Phase-folded, the shift is -0.0100 px at maximum light and +0.0039 px, constant, over phases 0.5-0.85 while the star
  keeps fading (project note): the known constant colour of RRab stars near minimum light. Sign and shape are right.
- The amplitude is not. Against the S84 cam1 local slope at 881 px (0.0550 ± 0.0040 px/mag, 28 cutouts; recomputed),
  the measured colour amplitude is Delta(BP-RP) = 0.26 ± 0.02 against 0.41 predicted from Gaia DR3 vari_rrlyrae
  (a BP-RP peak-to-peak amplitude difference of 0.41, BP and RP maxima assumed in phase): **response 0.64 ± 0.07**.
  Against k r at that radius (0.0357 px/mag) it would be 0.98, so the response depends on the calibration model.

**(c) A static absolute check.** The quiescent M dwarf SIPS J1809-7613 (TIC 343648067; S103 2-min, cam2,
r = 2076 px) sits 0.212 ± 0.040 px radially outward of its Gaia position, against 0.188 ± 0.019 px predicted from
the pooled-camera slope at that radius (0.0889 ± 0.0090 px/mag, no own S103 calibration) and its colour relative to
24 Gaia reference stars in the stamp: **response 1.13 ± 0.24**; tangential offset -0.058 px. This check is not
clean. The target holds only 35% of the window flux (project note; the same star is flagged as a blend in (a)), so
the offset rests on the 25-star PSF fit (template chi2/dof 1.20). The prediction uses a colour difference of 2.11 mag
between the target and the reference stars (prediction divided by slope; computed here), and the target is far
redder than the calibrators (mostly BP-RP 0.65-1.41), so it extrapolates the calibration. The two scale checks,
0.64 ± 0.07 (relative colour amplitude, local slope) and 1.13 ± 0.24 (static offset, pooled slope), are in 1.9-sigma
tension. **The absolute colour scale is therefore uncertain by at least +-30%**, and depends on which calibration a
response is measured against.

**(d) Tangential blend flag.** Three other bright RRab stars have Gaia neighbours holding 8-11% of the window flux
(project note). Their tangential terms are +0.0037 (S86, TIC 410137462), -0.0077 (S67, TIC 129112145) and +0.0076
px per TESS mag (S68, TIC 89358641), at 19, 35 and 18 sigma and 30-55% of their radial terms, and their
radial/predicted ratios scatter (0.14, 1.25 and 0.56). The flag fired on all three known blends. What limits it:
- The unblended RR Lyrae control of (b) also has a tangential term, -0.00045 ± 0.00011 px per TESS mag (3.9 sigma,
  2% of its radial term), so a bare significance rule would flag it too. A usable flag needs a threshold relative to
  the radial term, and none was set in advance.
- No floor was measured in these units. The Section 4.3 floor (about 0.003 px per mag of BP-RP) applies to the FFI
  colour slopes, not to these per-TESS-mag terms.
- An error in the assumed axis position also makes a tangential term. For TIC 129112145 (r = 458 px) an axis error
  of 162-173 px would produce all of it (computed here); the fitted radiant points of Section 4.3 lie 25-577 px from
  the assumed corner. For the other two blends, 407-562 px would be needed.
- No false-alarm rate was measured, and no unblended sample was tested beyond the single RR Lyrae above.

**(e) Colour from position alone**: see Section 4.4 (useful only at G < 12).

**Practical note: flare centroid shifts in FFIs.** The project's pointing-jitter clock (which tries to time flashes
inside a 200-s FFI from the image motion; its timing use is not validated: in the project's record
sci:sha256:0453600ac881792489ba67cd3ac278cba5348151da99db13e5b9ed9bf055fa71, two adversarial checks of the
jitter-clock method reproduced only a narrow core) saw FFI centroid shifts of 0.04-0.08 px during flares, against at
most 0.0005 px predicted from the 2-s quaternion jitter. For TIC 382552502 the measured flare-frame shift was
(+0.084, +0.009) px in (column, row), with the radial-inward unit vector (+0.98, +0.20); the chromatic prediction,
delta_rad x phi = -0.175 x 0.39, is about 0.07 px inward (project note): size and direction match. For TIC 152475404
(a flagged blend) the three flare frames move 0.033-0.060 px radially inward and at most 0.006 px tangentially
(computed here from the project's jitter-clock file): the direction matches. So these shifts are consistent with this
colour effect, not jitter; centroid timing or localisation of a flash on a star should model it or use only the
tangential component. Ramsay et al. (2021) are the earliest attribution of TESS flare photocentre shifts to chromatic
aberration found here (no ADS search): they report shifts of about 0.1 px in intense flares and "a few 1/100 of a
pixel" in their TIC 271698144 example, qualitatively and without a radial analysis or calibration.

**Context only (comparisons, not attributions; computed here).** At the peak of 2.07 arcsec/mag, the 2.5-arcsec
quadrature term that the SPOC Data Validation centroid-offset analysis used in Sector 1 (3-sigma floor 7.5 arcsec;
S1 Data Release Notes) equals the colour shift for 1.21 and 3.62 mag of colour difference. The 0.06-px rms residual
of the POC focal-plane model in the Instrument Handbook (§9.3.1, no colour term) equals the peak shift for 0.61 mag.
Neither document attributes any part of its term to colour.

## 5. Controls and checks

### 5.1 The project's own controls

- RR Lyrae (an unresolved star cannot blend with itself): sign and shape pass; amplitude response 0.64 ± 0.07, a
  partial failure that the project traced to neither the estimator (the Gaussian-PSF fit agrees within 5%) nor the
  pooled slope (the own-camera slope gives the same result). Still open: whether A_BP - A_RP is the right colour
  amplitude, and whether 20-s data differ from 200-s FFIs.
- Static M dwarf: response 1.13 ± 0.24; 1.9-sigma tension with the RR Lyrae.
- Blended RRab: the tangential flag fired on all three (and, at 3.9 sigma, on the unblended RR Lyrae; no threshold
  was set); the project's simple Gaia photocentre blend model overpredicted what the template fit sees by 5-20 times
  (project note), so blended stars need a PSF-weighted model.
- Failed: TIC 229913521 (S85 2-min; the regression matrix was singular with too few bins per block; also blended).
  Camera 4 calibrations stalled (ESA archive time-outs); Proxima uses the pooled slope with a 10% systematic.

### 5.2 Adversarial check (2026-12-07; three lenses; AI-run)

The publishing hub's adversarial check of 2026-12-07 (three independent AI lenses) held the record until the TESS
team's documentation was checked, and narrowed it. What it changed, all applied here:
- Lead with the binned profile, including the corner bin; give k only as a summary, with scaled errors, its poor fit
  and its estimator dependence (Sections 4.1-4.2).
- Correct the note's profile values (recomputed in every bin) and add the S84 cam1 column (Section 4.1).
- State the colour range and nonlinearity (Section 4.4) and the scope: 4 camera-sectors, 3 distinct cameras, camera 4
  uncalibrated.
- Mechanism: "radial colour-dependent PSF centroid shift, consistent with lateral colour", not lateral colour alone.
- Novelty: drop the project's "TESS is secretly a two-colour instrument" and "no calibrated space lateral-colour
  colorimeter found"; credit Hedges et al. (2021) as the concept precedent (Section 7).
- Citations in the project note: "Riley et al. 2024/2025" are Clarke et al. (arXiv:2402.06002, 2507.19584; the first
  author's surname is Clarke). The note's sentence that "Hedges et al. (Kepler/TESS) treat flare centroid shifts as a
  contamination diagnostic" is deleted: no such text was found; the nearest is Hedges et al. (2021) §5.2.2, where
  centroiding separates flares from cosmic rays. The note's sentence that "Kepler/TESS PRF models include colour
  dependence as a nuisance" is replaced: the SPOC PRF models delivered to MAST have no colour dimension (Section
  5.3); among the documents read, only the pre-launch simulation of Sullivan et al. (2015) used colour-dependent
  PRFs. The Kepler half was not checked (whether the Kepler PRF of Bryson et al. 2010 has a colour term) and is
  dropped.
- Cite the gaia project's earlier measurement (Section 4.5).
- Absolute scale as a lower bound, naming the calibration each response is measured against (Section 4.6).
- Applications as pilots, with the tangential floor of the colour calibration (units differ from the RRab terms) and
  no false-alarm rate; flare temperatures not reliable; the empty slope-source label explained (Section 4.6).
- State that centroids were not re-measured from pixels (Section 3).
- Licence: ship no Gaia columns (Section 9).

### 5.3 The hub's network checks (2026-12-07; AI-run)

The hub's network checks ran on 2026-12-07 (11:47:36 to 12:00:59 UTC), with no logins; every source below was
read 2026-12-07. Results:

- **TESS Instrument Handbook** (Vanderspek et al., Version 0.1, Draft of 6 December 2018; the version on MAST; no
  later version was found). §7.6 (printed p. 49): "The PRF is also slightly chromatic and varies with temperature."
  §4.1.1 gives a collection depth "close to 100µm"; §6.6.1 (Figure 6.6 caption) notes that "Longer-wavelength photons
  penetrate deeper into the silicon" and, about red and blue stars near the CCD straps, that "The magnitude of these
  variations has not been quantified". No hit for lateral colour, telecentricity or chief-ray angle; no
  centroid-shift figure.
- **Sullivan et al. 2015** (arXiv:1506.03845v4), §6.1: "Due to off-axis and chromatic aberrations, the TESS PSF must
  be described as a function of field angle and wavelength … Chromatic aberrations arise both from the refractive
  elements of the TESS camera and from the deep-depletion CCDs absorbing redder photons deeper in the silicon." A
  pre-launch Zemax model; it reports cumulative flux fractions only, no centroid shift, direction or size.
- **Chrisp et al. 2015** (SPIE; NASA NTRS 20150018419): "The positive aspheric lens in front of the final lens helps
  with the correction of the transverse chromatic aberrations." No residual is given. A DOI for this paper was seen
  only in a search listing and was not verified, so it is cited by its NTRS record.
- **Nothing on colour-dependent centroids** in Ricker et al. 2015 (arXiv:1406.0151v3), the Primeau et al. 2016 slides
  (NTRS 20160010628), Woods et al. 2021 (PASP 133, 014503; qualitative "chromatic effects" only), the SPOC PRF model
  READMEs on MAST (one PRF per grid point, no colour dimension), the TESS Data Release Notes for S1, S4, S84, S97, S99
  and the S1-92 multi-sector run, and Twicken et al. 2018 (the Kepler Data Validation paper; the S1 notes describe
  TESS DV by its differences from Kepler's, and no other TESS DV centroid documentation was read). Software READMEs
  (lkprf, with its source files; TESS-Localize, tess-point, tglc, TESS_PRF): no colour-dependent PRF.
- **Other full texts checked for colour terms; none found:** Bryson et al. 2013 (PRF-fit centroid bias, no colour),
  Kostov et al. 2019 (DAVE), Higgins & Bell (arXiv:2204.06020; an extrinsic-error model and a pointing-model
  systematic of about 0.5 arcsec, no colour), Han & Brandt 2023 (TGLC, arXiv:2301.03704; "chromatic" only for strap
  reflections in the background), Gai et al. 2022 (arXiv:2212.02357), Guerrero et al. 2021 (TOI catalogue,
  arXiv:2103.12538) and Dallas et al. 2026 (ExoVetter, arXiv:2610.32949).
- **SPOC Data Validation floor.** The S1 Data Release Notes give a 2.5-arcsec quadrature term for TESS difference
  imaging and offset analysis (3-sigma floor 7.5 arcsec). The recent Release Notes do not restate it, so whether it
  is still used was not verified.
- **Citers of Hedges et al. 2021** (Semantic Scholar 5, OpenAlex 8), web searches and the local arXiv abstracts found
  no TESS chromatic-PRF calibration. Hedges et al. (2021) give no TESS number: they expect the TESS effect to be
  larger than Kepler's, and propose flare characterisation from the PRF change (§5.2.2) and a Gaia-based data-driven
  PRF (§6). Hedges et al. (2021b, Linearized Field Deblending) treat Kepler only. Ramsay et al. (2021) is confirmed
  (§2, quoted in Section 4.6). Clarke et al. authorship confirmed.
- **New analogue (not TESS).** Euclid DR1 VIS processing (Euclid Collaboration, McCracken et al., arXiv:2611.15890,
  §4.2.3) describes a "colour-dependent displacement of object centroids in VIS images", mapped by binning VIS-minus-
  Gaia residuals in Gaia colour across the focal plane, with a CCD oblique-incidence term among its causes.
- **Decision: DRAFT.** No TESS-team document quantifies the effect; no published Gaia-calibrated TESS profile was
  found. (The gaia project's three TESS slopes were published after these checks, later the same day; see Sections
  4.5 and 7.)

**Items of the adversarial check's list that the hub could not close** (stated plainly; not checked):
- No ADS full-text or citation search (an API token is needed), including AAS and TESS Science Conference abstracts;
  Semantic Scholar and OpenAlex probably under-count the citers of Hedges et al. (2021).
- Four citers of Hedges et al. (2021) were judged from their titles only (arXiv:2310.17733, arXiv:2312.02092, the
  SAG21 report in RASTI and a thesis).
- The TESS CCD SPIE papers (Krishnamurthy et al.; Suntharalingam et al.) were not read. No chief-ray angle or
  telecentricity value for the TESS lens was found in any document, so lateral colour and CCD absorption depth cannot
  be separated from documents, as they cannot be from these data.
- The Chrisp et al. 2015 DOI is unverified; the DV 2.5-arcsec term is from 2018; the Kepler PRF colour question
  (Bryson et al. 2010) was not checked; only Handbook v0.1 is on MAST.
- Optional checks not done: a camera-4 calibration, and re-measuring centroids from the FFI pixels. The licence pages
  of the SVO filter service and STScI CDBS were not read; they are not needed, because no SVO or CDBS file is shipped
  and the project's effective-wavelength conversion is not used here.

### 5.4 The tess project's fact-check (2026-12-07; AI-run)

Fact-checked by the tess project's AI agents on 2026-12-07; GO after the licence and GJ 65 label fixes. Its
adversarial pass and its independent re-derivation pass found no recomputation disagreement. Both fixes are applied
here: the raw Gaia DR3 vari_rrlyrae BP and RP amplitudes of the RR Lyrae control are no longer quoted (Sections
4.6 (b) and 9), and GJ 65's row of `files/flare_pilot.csv` is relabelled `AB_blend_unresolved` (Section 4.6 (a)).
The fact-check accepted the narrowed novelty and the "loose consistency test" framing, verified both cross-link
hashes against the gaia project's published bundles, and found the hedged statements about the pilot query's
G limit, the unlogged fetch times, the unset blend-flag threshold and the unvalidated jitter-clock method accurate.

## 6. Limitations

- **Mechanism open.** The data cannot separate lateral colour in the lenses from deeper absorption of red light in
  the 100-µm-thick CCDs under oblique beams, or from colour-dependent PSF asymmetry read through a Gaussian fit. The
  TESS team names the first two as sources of PSF chromaticity; no chief-ray angle was found to tell them apart.
- **Coverage.** 4 camera-sectors, 3 cameras (camera 1 twice), no camera 4; one epoch per camera-sector; 4 cutouts in
  the innermost bin; the axis position is assumed (the fitted radiant point lies 25-577 px away).
- **Colour.** Calibrated mostly on BP-RP 0.65-1.41; nonlinear for bluer stars; the flare and M-dwarf uses extrapolate
  to much redder stars.
- **Estimator.** Gaussian-PSF centroids on median stacks. Other estimators (PRF fits, moment centroids) may see a
  different slope; k moves by up to about 23% with the fitting choices.
- **No pixel-level re-measurement** for this record; all checks use the stored per-cutout fits.
- **Pilots.** One day's work, few stars, no threshold or false-alarm rate for the blend flag (it also fires at
  3.9 sigma on the unblended control), absolute scale uncertain by at least +-30%, no reliable flare temperatures.
- **Other uses in the project note are left out on purpose:** the colour of the GRB 230307A prompt flash (not
  informative at its precision), a colour for the S103 superflare of TIC 343648067, and conversions of flare colours to
  effective wavelength or temperature.

## 7. What is new and what is not

**Not new.**
- That the TESS PSF/PRF is chromatic and varies over the field: TESS Instrument Handbook §7.6 ("slightly chromatic"),
  Sullivan et al. (2015, §6.1; PSF modelled against field angle and wavelength, from the lenses and the deep-depletion
  CCDs), Chrisp et al. (2015; lens correction of "transverse chromatic aberrations"), Woods et al. (2021; "chromatic
  effects").
- The concept that a chromatic PRF gives multi-colour information from a single-band space photometer, its use for
  flares, variable stars and vetting, the expectation that TESS shows it more strongly, and the suggestion of a
  Gaia-based data-driven chromatic PRF: Hedges et al. (2021), for Kepler, measuring PRF shape rather than centroid
  position.
- TESS flare photocentre shifts attributed to chromatic aberration: Ramsay et al. (2021), qualitatively.
- Gaia-calibrated TESS radial colour slopes at three field angles (6.4-11.2 deg; +1.40 to +2.08 arcsec/mag), and the
  split of colour-driven centroid offsets into radial and cross-axis parts to separate colour from sky-fixed offsets:
  the gaia project's published records (sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df,
  Part D, for TESS; sci:sha256:fe177d1c90108b4d8a7660284973a0c9a76fcf708582711dcd419d8e8d669722, for Kepler), both
  published on 2026-12-07; the TESS slopes come from the gaia verifier's file of 2026-11-21 03:17:50 UTC. The gaia
  project is a sibling project of the same owner.
- Colour from image position: Gaia's pseudocolour (Lindegren et al. 2021). Flare temperatures from single-band
  positions via differential chromatic refraction from the ground: Clarke et al. (2024, 2025).
- Chromatic photocentre motion or chromatic PSF effects for colour-variable or extreme-colour stars (Pourbaix et al.
  2003, Hipparcos; Tisserand et al. 2023, Gaia, HdC and EHe stars) and
  colour-induced displacement as a blend diagnostic (Pourbaix et al. 2004, 2016; Bhattacharya et al. 2023, with HST;
  Makarov & Goldin 2016, variability-induced motion in Kepler).
- Instrumental chromatic astrometric terms in other instruments: WISE/NEOWISE (Stecklum 2023), DECam (Bernstein et
  al. 2017), and Euclid VIS, where a Gaia-colour-binned centroid shift is mapped across the focal plane (Euclid
  Collaboration, McCracken et al. 2026, arXiv:2611.15890), the closest method analogue.
- Spectral information in single-band PSF shapes: Centofanti et al. (2025); Langker et al. (arXiv:2610.41092).
- TESS flare temperatures by other means: Bicz et al. (2025).

**Possibly new, as far as checked.** The binned radial colour-centroid profile of TESS FFIs over the whole field,
0 to about 2800 px, including the fall beyond 2000 px and in the corners, on 4 camera-sectors (the gaia project's
published slopes are three points at 6.4-11.2 deg). The radial/cross-axis split itself was used before, in the gaia
project's published records (above), to separate colour from sky-fixed offsets; here it is tried, as a pilot, as a
blend flag on single stars, together with the 20-s flare and RR Lyrae pilots on TESS centroids. The search covered
the TESS-team documents listed in Section 5.3, the Semantic Scholar and OpenAlex citers of Hedges et al. (2021), web
searches, the local arXiv abstracts and, in the adversarial check, the abstracts of TESS and Kepler vetting and PRF
papers (for example Hadjigeorghiou & Armstrong 2023), none of which mentions colour; it did not include an ADS
full-text search, so a conference abstract or an unindexed calibration could have been missed.

## 8. Files

All files in `files/` are our own computed values, our code and our figure. sha256 written by script:

| file | bytes | sha256 |
|---|---|---|
| `files/chroma_cutouts.csv` | 54059 | a0c59e6db26992f79d5c0dff2ed5ea8171931daea6c976c4f31142a13c3b1b38 |
| `files/fig_radial_profile.png` | 185726 | b3494eb10060b38d703ff99180277841b23e3fbf06efbce09dd49ed6ba6f6083 |
| `files/flare_pilot.csv` | 2066 | 8f7ad4fc9351203e49636557af30e09179a5eab1160915410cbecad939614f0f |
| `files/gaia_fieldstar_comparison.csv` | 734 | 6fba27e284830494b30ee513ac518dca3bb03a5f67b71da66f87435d64ee5c54 |
| `files/k_summary.csv` | 951 | 248886bd9a885aead9114ea12ff741138df3db72827402937d4904731d582e07 |
| `files/make_figure.py` | 3477 | b18ea3a40177973131658f51b64d0a979703be8327704f0a9110f5ca3b1895af |
| `files/make_tables.py` | 17134 | 1402250938c3e2d7daaf1ce454d65fabbd39c61fcda4c7e303b002dd57afc91d |
| `files/project_file_hashes.csv` | 9105 | 6a72ef0c8ba8972723ad95717b69db27e30d0eeac338ac5d7a23cf502264e498 |
| `files/radial_profile.csv` | 3670 | b31fb8fe3148fc7719c6d007586adb06ccf18195dd1fd32bdba00cf45428ca51 |
| `files/record_numbers.json` | 7186 | 86238f5ca900dc903537492713e69eecef1c324c37db4e23127e3a88ba58d72b |
| `files/refetch_gaia_calibrators.py` | 2668 | ba268275e2876e2ade7fded77fbcf424aecfe016da6efdc9816717ca61eeee1a |

- `chroma_cutouts.csv`: one row per cutout (387): sector, camera, CCD, cutout index, number of stars fitted and kept,
  field radius r and mean position (px, rounded to 0.01), radial unit vector, colour slopes in the CCD frame
  (slope_dx, slope_dy) and their radial and tangential projections with errors (px per mag of BP-RP). The project's
  Gaia colour quantile columns (bprp_lo, bprp_hi) and PSF-width columns are left out.
- `radial_profile.csv`: the binned profile of Section 4.1 per camera-sector (weighted mean radius, slope, formal and
  scaled errors, chi2, arcsec/mag, k r at the mean radius and its ratio to the binned slope); `binning` =
  `corner_edge_2800` gives the corner bin with an outer edge at 2800 px.
- `k_summary.csv`: Section 4.2 and 4.3 per camera-sector: k with formal and scaled errors, chi2 of k r and of a
  constant, unweighted k, fraction of positive radial slopes, tangential mean and chi2 with p values.
- `flare_pilot.csv`: the 9 flare stars of Section 4.6 (a): identifiers, geometry, radial and tangential offsets of
  the flare light, slope used and its source (3 labels restored, marked), usable flag, Delta(BP-RP)-equivalent and the
  project note's label (`note_label`). One label was changed after the tess project's fact-check: GJ 65
  (`s97_29928567`) is `AB_blend_unresolved`, where the note had `clean` (Section 4.6 (a)). The project's Gaia colours
  and effective-wavelength and temperature columns are left out.
- `gaia_fieldstar_comparison.csv`: Section 4.5: the gaia project's three field-star slopes, their field angles, and
  the tess local slopes and k r at the matching radii.
- `record_numbers.json`: the other numbers computed here (agreement of k, camera-1 offset, spread between
  camera-sectors, peak and context comparisons, restored slope labels, RR Lyrae and M-dwarf responses, blended RRab,
  and, added in revision, the RR Lyrae tangential z, the tangential/radial ratios and the axis errors that would
  produce them, star counts in the fitted cutouts, the camera-sector local slopes at Proxima's radius, the gaia
  slope range across its star cuts, and the jitter-clock flare frames of TIC 152475404).
- `fig_radial_profile.png`: Figure 1.
- `make_tables.py`: builds the tables above from the project's result folder and the gaia verifier's output folder
  (both given as arguments; no paths are written in it). Rerun for the revision: the five CSV tables came out
  byte-identical; `record_numbers.json` gained the keys listed above. After the tess project's fact-check, its GJ 65
  label was changed and it was rerun on 2026-12-07: `flare_pilot.csv` changed only in that label, and the other four
  CSV tables and `record_numbers.json` came out byte-identical. It prints one Gaia-derived statistic (the
  calibrators' colour range of Section 4.4) to the screen only.
- `make_figure.py`: draws Figure 1 from the shipped tables.
- `refetch_gaia_calibrators.py`: re-issues the project's Gaia DR3 query for one cutout, with source_id added. It was
  not run for this record. Its docstring's edge criterion was corrected in revision (at least 6 px inside the 128-px
  stamp, i.e. 2 px inside the 120-px cutout).
- `project_file_hashes.csv`: sha256 and size of the project files this record was built from (paths relative to each
  project), including those not shipped. Two rows were added in revision (`blend.py` and
  `jitclock_s97_152475404.json`).

The project's code (`chroma.py`, `flare_chroma*.py`, `periodic_chroma.py`, `diffimg_colour.py`, `blend.py` and others) is not
shipped, because it contains local paths; its sha256 values are in `project_file_hashes.csv`. The scripts shipped
here were written for this record and contain no local paths.

## 9. Data sources and provenance

- **TESS** (NASA, MAST; CC0): calibrated SPOC FFIs of S84 cam1, S97 cam1 and cam3, S99 cam2; SPOC 20-s and 2-min
  target pixel files of the pilot stars (Section 2). Only our derived values are shipped.
- **Gaia DR3** (ESA; CC BY-NC 3.0 IGO). Used for star positions, colours and RUWE, and for one RR Lyrae colour
  amplitude. Not shipped: the per-star tables (which carry Gaia positions, G and BP-RP), the Gaia colour quantiles of
  the per-cutout tables, the Gaia colours of the flare stars, and the vari_rrlyrae extract. Only identifiers and the
  projects' own fitted values are shipped; single Gaia-derived values that the argument needs are quoted in prose
  (the RR Lyrae's BP-RP peak-to-peak amplitude difference, but not its BP and RP amplitudes; the calibrators' colour
  range; the M dwarf's colour difference from its reference stars; and the BP-RP range of the gaia project's field
  stars).
  - Query (the project's `chroma.gaia_box`, run once per cutout, ESA archive TAP sync, 2026-11-21):
    `SELECT ra,dec,pmra,pmdec,phot_g_mean_mag,bp_rp,ruwe FROM gaiadr3.gaia_source WHERE
    CONTAINS(POINT(ra,dec),CIRCLE(<ra>,<dec>,<radius_deg>))=1 AND phot_g_mean_mag<17.0`, with the circle centred on
    the cutout centre (radius 31.5 arcmin). The query has no source_id; `files/refetch_gaia_calibrators.py` adds it.
    The raw responses (the project's Gaia cache) were deleted with the project's scratch space, so they have no
    hashes; the sha256 of the derived per-star tables are in `project_file_hashes.csv`.
  - To re-fetch: take the cutout centres listed by `refetch_gaia_calibrators.py` (0-based CCD pixels), convert them
    to RA/Dec with the WCS of a mid-sector SPOC FFI of the camera-sector, and run the script per cutout.
  - Pilots: the same query, in a 3-arcmin circle around each pilot star, with G < 17.0 to match the flare stars and
    the M dwarf to Gaia (the project's `flare_chroma_batch.py`) and G < 17.5 (the script's default) for the
    multi-star PSF fit of the M-dwarf stamp (`diffimg_colour.py`); the Gaia window-flux fractions quoted from the
    project note used a 1.5-arcmin circle with G < 18 (`blend.py`): the 0.2% and 8-11% are explicitly from
    `blend.py`, while the M dwarf's 35% is from the note's flare table (a `blend.py`-type estimate; its source is
    inferred). All on 2026-11-21; fetch times were not recorded, and the responses were in the same deleted cache.
    To re-fetch, run the query of `refetch_gaia_calibrators.py` with that radius and G limit at the star's position.
  - RR Lyrae colour amplitude: gaiadr3.vari_rrlyrae (peak_to_peak_bp, peak_to_peak_rp) for TIC 437761208 = Gaia DR3
    2857456211775108480 (identifier from the project note). The project did not record the query; its two extracts
    were written at 08:48:43 and 08:55:18 UTC on 2026-11-21 (file times), and their sha256 are in
    `project_file_hashes.csv`. To re-fetch, query gaiadr3.vari_rrlyrae for that source_id.
- **The gaia project** (a sibling project; its TESS field-star slopes are published in
  sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df, Part D, which ships them as
  `partD_tess_fieldstar_slopes.csv`): `fieldstar_slopes.csv` and `radial_axis_independent.csv` of its TESS-centroid
  verifier; their values are the gaia project's own fits and geometry. Its per-star files, which carry Gaia
  identifiers and colours, are not shipped.
- **Literature and documents** (TESS Instrument Handbook, Data Release Notes, PRF READMEs, papers): short attributed
  quotes only, as read by the hub on 2026-12-07.

## 10. Use of AI

AI agents (Claude Code) did all of this work. Two successive AI agent sessions of the tess project made the
measurements and wrote the project note on 2026-11-21. The gaia project's lane and its verifier, whose field-star
measurement is compared here, were also AI agents, working independently with their own code. The adversarial check
(three lenses) ran on 2026-12-07 as separate AI agent runs from the analysis; the hub's network checks of the TESS
documentation and literature ran on 2026-12-07 as an AI agent run; the tess project's fact-check (Section 5.4) was
also run by AI agents. All reviews were AI-run. This record was drafted by an AI agent of the publishing hub (Claude
Code, model claude-opus-5-5), which recomputed the tables and drew the figure from the projects' files. Two AI review
passes of the publishing hub then checked the draft against the projects' files, and an AI agent of the hub (Claude
Code, model claude-opus-5-5) applied their fixes, including the citations of the gaia records published on 2026-12-07.
The record was then fact-checked by the tess project's AI agents on 2026-12-07 (GO after the licence and GJ 65 label
fixes), and an AI agent of the hub (Claude Code, model claude-opus-5-5) applied those two fixes. No person reviewed
the analysis, the checks or this record. The publishing hub signs and publishes it under the owner's standing
authorization.

## 11. Acknowledgements and third-party sources

- **TESS and MAST.** "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555." (text from https://archive.stsci.edu/publishing/mission-acknowledgements, read
  2026-12-07). MAST data use (https://archive.stsci.edu/publishing/data-use, read 2026-12-07): "Most data hosted at
  MAST are in the public domain. Per NASA policy, they are licensed under CC0".
- **Gaia.** This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement. Gaia data are under
  CC BY-NC 3.0 IGO (https://www.cosmos.esa.int/web/gaia-users/license); no Gaia value is shipped (Section 9). We cite
  the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016) and the Gaia DR3 summary paper (Gaia Collaboration,
  Vallenari et al. 2023). The providers' terms as reviewed by the hub are in the licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.
- **Software used by the projects:** lkprf and tess-point (gaia project's verifier); TESS documents and the SPOC PRF
  models are cited, not redistributed.
- **Papers quoted.** Short attributed quotes only. arXiv licences read on the abstract pages: Hedges et al. 2021
  (CC BY-NC-SA 4.0; cited, not pasted); Ramsay et al. 2021, Sullivan et al. 2015 and Ricker et al. 2015 (arXiv
  non-exclusive distribution licence); Clarke et al. 2024 and 2025 and Euclid Collaboration, McCracken et al. 2026
  (CC BY 4.0).
- **Literature search tools:** Semantic Scholar and OpenAlex (citers of Hedges et al. 2021) and arXiv metadata (CC0);
  no ADS data were used. The terms pages of Semantic Scholar and OpenAlex were not read; no data from either service
  is shipped (only the identities of citing papers are named).

## 12. References

- Bernstein, G. M., et al. 2017, doi:10.1088/1538-3873/aa6c55, arXiv:1703.01679 (DECam astrometric calibration).
- Bhattacharya, A., et al. 2023, doi:10.3847/1538-3881/acc85e, arXiv:2303.05544 (colour-dependent centroid shift with HST).
- Bicz, K., et al. 2025, arXiv:2505.09345 (peak flare temperatures in main-sequence flaring stars).
- Bryson, S. T., et al. 2010, doi:10.1088/2041-8205/713/2/L97, arXiv:1001.0331 (the Kepler PRF; not checked for colour).
- Bryson, S. T., et al. 2013, doi:10.1086/671767, arXiv:1303.0052.
- Centofanti, E., et al. 2025, A&A 694, A228, doi:10.1051/0004-6361/202452224, arXiv:2501.16151.
- Chrisp, Clark, Primeau, Dalpiaz & Lennon 2015, "Optical Design of the Camera for Transiting Exoplanet Survey
  Satellite (TESS)", SPIE conference paper, NASA NTRS 20150018419,
  https://ntrs.nasa.gov/api/citations/20150018419/downloads/20150018419.pdf.
- Clarke, R. W., et al. 2024, ApJS, doi:10.3847/1538-4365/ad4110, arXiv:2402.06002.
- Clarke, R., et al. 2025, arXiv:2507.19584 (first temperature profile of a stellar flare using DCR).
- Dallas, M. M., et al. 2026, PASP 138, 104504, doi:10.1088/1538-3873/aeab34, arXiv:2610.32949 (ExoVetter).
- Euclid Collaboration, McCracken, H. J., et al. 2026, arXiv:2611.15890 (Euclid DR1 VIS processing and data products).
- Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272.
- Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940.
- Gai, M., et al. 2022, PASP 134, 035004, doi:10.1088/1538-3873/ac584a, arXiv:2212.02357.
- gaia project (sibling project), gaia-kepler-centroid-twoclock, SCI record
  sci:sha256:fe177d1c90108b4d8a7660284973a0c9a76fcf708582711dcd419d8e8d669722 (published 2026-12-07).
- gaia project (sibling project), gaia-predr4-nulls-and-limits, SCI record
  sci:sha256:11a3861233cb153634db7bb62737e9283228017be2454ef9b0f4d395d81f85df (published 2026-12-07; Part D).
- Guerrero, N. M., et al. 2021, doi:10.3847/1538-4365/abefe1, arXiv:2103.12538 (the TESS Objects of Interest catalogue).
- Hadjigeorghiou, A., & Armstrong, D. J. 2023, arXiv:2310.15833.
- Han, T., & Brandt, T. D. 2023, AJ 165, 71, doi:10.3847/1538-3881/acaaa7, arXiv:2301.03704 (TGLC).
- Hedges, Luger, Dotson, Foreman-Mackey & Barentsen 2021, AJ 161, 95, doi:10.3847/1538-3881/abd31c, arXiv:2102.00044.
- Hedges, C., et al. 2021b, doi:10.3847/1538-3881/ac0825, arXiv:2106.08411 (Linearized Field Deblending).
- Higgins, M. E., & Bell, K. J. 2023, doi:10.3847/1538-3881/acb20c, arXiv:2204.06020.
- Kostov, V. B., et al. 2019, doi:10.3847/1538-3881/ab0110, arXiv:1901.07459.
- Langker, M., et al. 2026, arXiv:2610.41092 (spectral information content of diffraction-limited images).
- Lindegren, L., et al. 2021, A&A 649, A2, doi:10.1051/0004-6361/202039709, arXiv:2012.03380.
- Makarov, V. V., & Goldin, A. 2016, doi:10.3847/0067-0049/224/2/19, arXiv:1603.06939.
- Pourbaix, D., et al. 2003, A&A 399, 1167, doi:10.1051/0004-6361:20021843, astro-ph/0212201.
- Pourbaix, D., et al. 2004, A&A 423, 755, doi:10.1051/0004-6361:20040346, astro-ph/0403219.
- Pourbaix, D., et al. 2016, A&A 591, A96, doi:10.1051/0004-6361/201628688, arXiv:1605.03336.
- Primeau et al. 2016, "Tolerancing, Alignment and Test of the TESS Optical Assembly", NASA NTRS 20160010628 (slides).
- Ramsay, Kolotkov, Doyle & Doyle 2021, Solar Physics, doi:10.1007/s11207-021-01899-x, arXiv:2108.10670.
- Ricker, G. R., et al. 2015, JATIS 1(1), 014003, doi:10.1117/1.JATIS.1.1.014003, arXiv:1406.0151.
- SPOC PRF model READMEs, https://archive.stsci.edu/missions/tess/models/prf_fitsfiles/start_s0001/00README.txt and
  https://archive.stsci.edu/missions/tess/models/prf_fitsfiles/start_s0004/00README.txt.
- Stecklum, B. 2023, doi:10.3847/2515-5172/ad1247, arXiv:2312.01495.
- Sullivan, P. W., et al. 2015, ApJ 809, 77, doi:10.1088/0004-637X/809/1/77, arXiv:1506.03845.
- TESS Data Release Notes (S1, S4, S84, S97, S99 and the S1-92 multi-sector run), index at
  https://archive.stsci.edu/tess/tess_drn.html.
- tess project, tess-grb-trigger-frame-census, SCI record
  sci:sha256:0453600ac881792489ba67cd3ac278cba5348151da99db13e5b9ed9bf055fa71 (published 2026-12-07; its notes on the
  jitter-clock method).
- Tisserand, P., et al. 2023, arXiv:2309.10148 (HdC and EHe stars and Gaia's chromatic PSF effects).
- Twicken, J. D., et al. 2018, doi:10.1088/1538-3873/aab694, arXiv:1803.04526 (Kepler Data Validation I).
- Vanderspek, Doty, Fausnaugh, Villaseñor, Jenkins, Berta-Thompson, Burke & Ricker 2018, TESS Instrument Handbook,
  Version 0.1 (Draft of 6 December 2018),
  https://archive.stsci.edu/files/live/sites/mast/files/home/missions-and-data/active-missions/tess/_documents/TESS_Instrument_Handbook_v0.1.pdf.
- Woods et al. 2021, PASP 133, 014503, doi:10.1088/1538-3873/abc761.
