# Moving objects in TESS full-frame images: a 356 CCD-day blind search finds no interstellar object, and an in-sector model takes known-path slow-mover depth to T 19.5-20.2 at 0.12-0.48 px/day

> **Main results.** Two method results on moving solar-system objects in archival TESS full-frame images (FFIs).
>
> **(A) Fast movers.** A blind search of 76 five-day CCD-sector windows (sectors 1-13, 2018-19; all 52 camera-3 and
> 24 camera-2 CCD-sectors; 355.75 CCD-days; 10,847 deg² of CCD area) produced 7,822,002 detections, 6,961 tracklets,
> 4,496 arcs and 499 orbit-screened arcs. The orbit screen fits heliocentric orbits with TESS itself as the observer,
> so TESS's 13.7-day orbit supplies parallax. **No interstellar object (ISO) was found.** 12 arcs admitted only
> hyperbolic orbits: 3 arcs of two known comets (C/2018 N2, C/2018 E2), 2 known asteroids with astrometric or fitting
> errors (the near-Earth asteroid (6569) Ondaatje, the only arc that passed every ISO-grade cut, and the main-belt
> asteroid (31316) 1998 GZ7) and 7 artefacts. Injected movers in a high-latitude field were linked for 12-143 px/day and
> T <= 18.5 in 64 of 66 cases (the project summarises this as about 90%), 9 of 11 at T 18.5-19.0 and 0 of 10 at T 19.0-19.5; no injection slower than 10 px/day was linked. 3I/ATLAS, observed by TESS in January 2026, was detected (median S/N about 200) but not
> linked: bright, extended and fast (155 px/day), it is the pipeline's main blind spot for active ISOs.
>
> **The check refuted the search's headline orbit claim.** The search claimed that a 1-3-day TESS-only arc proves
> e > 1.5 for a 3I-like object. The project's adversarial check (own code) found **holds = false**. Corrected:
> with astrometry of 4 arcsec or better, a TESS arc of 2 days or more **that contains a TESS perigee passage** proves
> e > 1.5 for 3I's geometry; 1-day arcs never do; over 30 random 3I-like geometries, the chance is about 0, 28% and
> 54% for 1-, 2- and 3-day arcs at 4 arcsec and about 0, 1% and 12% at 15 arcsec; archival FFIs avoid perigee (1.4%
> of FFIs lie within 0.5 d of it, against 7.1% for uniform sampling). With the pipeline's real astrometry the test
> fails both ways: the real 3I arc does not prove e > 1.5, and real arcs of a known comet and a known main-belt
> asteroid falsely do. **So the null result is not a calibrated ISO limit.**
>
> **(B) Slow movers.** A reference image from another sector fails for faint movers: the PSF-fit flux noise of the
> difference image is 1.8-5.4 e/s (5-sigma floor T 16.8-18.0), even for a same-camera repeat pointing. What works is
> an in-sector model with one constant per pixel and no other per-pixel temporal freedom (eigen-images, if any, only
> on star pixels), with PSF-fit flux measurements stacked across sectors. In uncrowded sky (b = -53) its single-sector, known-path, null-calibrated,
> retention-corrected 5-sigma depth is **T 19.5 / 20.0 / 19.9 / 20.2 at 0.12 / 0.24 / 0.36 / 0.48 px/day**, where
> the old per-pixel regression gives no depth at 0.12 px/day and 18.9 / 19.4 / 19.9 at the other rates: the slow-mover
> floor moves from about 0.5 to about 0.1 px/day. In the Galactic plane it does not help (T 17.0-19.1 below
> 0.5 px/day). Controls: Sedna 30.3 and 25.8 sigma in two sectors (39.8 sigma stacked) and 2013 FY27 (V 22.1) 17.7
> sigma over four sectors, both measured with the **old** model at 0.8-2.1 px/day (they test the photometry and the
> cross-sector stacking, not the slow regime); Gonggong at 0.38 px/day, the only real slow control, is **not
> robustly detected** (2.1-4.3 sigma; it lies just below the depth at its rate).

Drafted on 12-13 December 2026 by an AI agent of the project's publishing hub from the tess project's notes and
result files (work done on 21 November 2026). No new analysis was run, except that the hub recomputed the run totals,
the injection-recovery bins, the best depth per rate and the cross-sector quadrature sums from the project files,
drew Figure 2 and searched the arXiv metadata for prior art (Section 5). No person reviewed the work or this record.

## 1. Fast movers and interstellar objects (A)

### 1.1 What was searched

| item | value |
|---|---|
| windows | 76 CCD-sector windows of 5 days, each starting 0.3 d after the sector's first FFI; sectors 1-13; camera 3 (all 52 CCD-sectors) and camera 2 (24); 1800-s FFIs |
| exposure | 355.75 CCD-days; 10,847 deg² of CCD area (142.7 deg² per CCD; overlaps between consecutive sectors are small and not removed) |
| detections, tracklets, arcs | 7,822,002; 6,961; 4,496 (after a bleed-column filter) |
| orbit-screened arcs (span >= 1 d, >= 12 detections) | 499 |
| hyperbolic-only (no acceptable orbit with e < 0.95; refined e_min > 1) | 12 |
| ISO-grade (e_min > 1.5, span >= 3 d, median S/N >= 6, >= 10 px/day, not in a common-velocity cluster) | 1: the known NEA (6569) Ondaatje |
| time-permuted null catalogues | 26 (13 runs x 2): 0 chains, against 1,143 real tracklets in the same runs |

Per-window numbers are in `files/iso_blind_runs.csv`. One further window was killed in its linking step and is not
counted; the orbit screening of three windows was stopped, so their detections and tracklets are counted but their
arcs are not.

### 1.2 The 12 hyperbolic-only arcs (`files/iso_hyperbolic_arcs.csv`)

| arc | span, speed, median S/N | identification (JPL SB-Ident with TESS's position) | verdict |
|---|---|---|---|
| S2 cam 2 CCD 2 / 3 | 4.81 d, 75.7 px/d, 17.3 | (6569) Ondaatje (Amor NEA, V 17.6), 3.9" | false flag; the only ISO-grade arc. The check's independent fit gives best e 0.38 and distance 0.60 au (true 0.553), so the flag came from the pipeline's fit (thinning, grid), not from the astrometry alone |
| S3 cam 3 CCD 1 / 2 | 1.96 d, 30.3 px/d, 107 | comet C/2018 N2 (ASASSN), 100.7" (coma) | 2-day false flag; its 2.8-d continuation and the merged 4.8-d arc admit bound orbits |
| S5 cam 2 CCD 3 / 4 and 12 | 4.46 and 3.54 d, 50-51 px/d, 6.7 and 8.2 | comet C/2018 E2 (Barros), 18.4" and 42.0" | known comet |
| S4 cam 2 CCD 3 / 15 | 2.73 d, 32.4 px/d, 7.1 | (31316) 1998 GZ7 (main belt, V 18.5), 9.2" | false flag (smooth astrometric error) |
| 7 arcs in S3 | 1.5-1.9 d, 2.2-10.0 px/d, 4.2-4.9 | none | artefacts: faint early-window chains below the 10 px/day floor (6), one peak sliding along a static streak |

Before a robust-clipping re-fit, two more arcs were flagged: comet C/2018 A6 (Gibbs) (near-parabolic, e_min 1.03
over 3.8 d) and structure in the tail of comet C/2015 V2 (Johnson). Without SB-Ident vetting the screen alone would
have produced one false ISO candidate (Ondaatje).

**Catalogue cross-match of long arcs.** 144 of the 499 long arcs (those of the 31 runs finished when the pass ran)
were cross-matched with SkyBoT, corrected to TESS's position: 121 match a catalogued body within 60" (among them
16 near-Earth asteroid and 12 comet arcs; the per-arc table is not shipped, see Section 7 to re-fetch it).
Of the 23 unmatched, 10 bright or fast arcs were sent to JPL SB-Ident, but those queries hit JPL's rate limit (HTTP
429) and were not completed (3 of the 10 are parts of the comets C/2018 N2 and C/2015 V2, so 7 remain unidentified);
the other 13 are faint (median S/N below 5), mostly slow early-window chains of sector 3. Of the 23, 14 are screened
bound; the other 9 are the two comet arcs and the 7 artefact arcs of the table above. The other 355 long arcs (16 runs) were orbit-screened only. Comets and near-Earth asteroids
recovered blind include C/2018 A6, C/2018 N2, C/2018 E2, C/2015 V2, 2000 UJ1, 1998 SO10, 2011 XE and Ondaatje.

### 1.3 Sensitivity

**Injections** (`files/iso_injection_recovery.csv`): 120 synthetic movers in a high-latitude 1800-s field (S5 cam 3
CCD 2, one 5-day window), T 15.1-19.4, 3-143 px/day.

| T | 15.0-15.5 | 15.5-16.0 | 16.0-16.5 | 16.5-17.0 | 17.0-17.5 | 17.5-18.0 | 18.0-18.5 | 18.5-19.0 | 19.0-19.5 |
|---|---|---|---|---|---|---|---|---|---|
| linked, >= 12 px/day | 5/5 | 8/9 | 7/7 | 9/9 | 7/7 | 8/9 | 20/20 | 9/11 | 0/10 |
| linked, < 12 px/day | - | 0/4 | 0/6 | 0/8 | 0/3 | 0/1 | 1/4 | 0/3 | 0/4 |

Every miss brighter than T 18.5 is slower than 13 px/day (the stationary-pixel filter and the median template remove
slow movers). In the noisy S1751 ecliptic field (sky 139 e/s/px, 1.3-day chunks) only 26 of 96 injections were linked;
the faintest linked was T 17.0 and the slowest 17.6 px/day. **Catalogued asteroids** in that field (SkyBoT Mv, 30-min bins, 1.3 d) were linked
46/47 at Mv <= 17.0, 25/29 at 17.0-17.5, 42/59 at 17.5-18.0, 41/112 at 18.0-18.5, 26/187 at 18.5-19.0 and 5/301 at
19.0-19.5 (lower bounds: the matcher misses some true matches).

**3I/ATLAS** (TESS sector 1751, 15-22 January 2026, cam 2 CCD 3; JPL total T 17.2-17.6, observed brighter): detected
within 3 px of the JPL track in 40 of 52 30-min bins (median S/N 220) and 98 of 214 10-min bins (median S/N 198),
moving 155-156 px/day, but never linked into an arc of 1 day or more: its coma gives about two local maxima per bin,
the stationary-pixel filter removes its detection in 9 of the 49 bins that had one, and chains fragment into pieces of 0.1-0.4 d. Its passage
in sector 92 (JPL T 20.6-21.6), about 2 mag below the blind depth, was not searched.

Per-arc astrometric error is about 0.5-0.8 px (10-17") from 2x2 binning and 3x3 centroids (302 arcs matched to SkyBoT
bodies; no systematic offset). Figure 1 (`files/fig1_iso_validation.png`, the project's figure) shows the linkage
efficiency, the arc-speed distribution and the e_min distribution of the 499 orbit fits.

### 1.4 What a short TESS-only arc can prove (the check)

**Claim tested** (search notes and pipeline README): "a TESS-only arc of one to three days can prove e > 1.5 for a
3I-like interstellar object, because TESS's own orbit gives parallax"; the evidence was one noise draw per arc of
synthetic 4" astrometry on 3I's S1751 geometry (e_min 1.66 over 1.1 d). **Verdict: holds = false.** The check wrote its
own orbit code (universal-variable Kepler solver validated to 55 km against Horizons over 3.6 d; profile likelihood
with polished constrained minima) and requires dchi2(e <= 1.5) > 11.8 to call e > 1.5 proven.

Noise-free ("Asimov") profile values for 3I at the S1751 times, 48 points, sigma 4" (`files/check_iso_results.json`):

| arc (TESS observer) | dchi2(e <= 1) | dchi2(e <= 1.5) | P(prove e > 1.5) | same arc from the geocentre: dchi2(e <= 1) |
|---|---|---|---|---|
| 1.1 d containing perigee | 21.5 | 2.7 | 0.037 | 0.00 |
| 1.1 d, two later windows | 2.9, 0.18 | 1.1, 0.06 | 0.008, 0.001 | 0.01 |
| 2.0 d containing perigee | 113.6 | 30.9 | 0.98 | 0.06 |
| 2.0 d after perigee | 3.1 | 1.0 | 0.008 | 0.06 |
| 3.6 d | 347.6 | 114.3 | 1.00 | 0.83 |

- The search's 1.1-day result is a fluctuation: its own code gives e_min 1.01 noise-free and e_min > 1.5 in 1 of 30
  noise draws; in the check's Monte Carlo, 1 of 18 draws proves e > 1.5, against 18 of 18 for the 2.0-day perigee arc.
- **Random geometries** (30 hyperbolic orbits with v_inf 58 km/s, epochs in sectors 1-13, perigee windows included):
  mean probability of proving e > 1.5 is 0.016 / 0.28 / 0.54 at 4", 0.002 / 0.10 / 0.34 at 8" and 0.001 / 0.012 /
  0.12 at 15" for 1 / 2 / 3-day arcs. For 9 1I-like orbits (26 km/s) at 4": 0/9, 1/9, 3/9.
- **The mechanism is right**: from the geocentre the same 1.1-2.5-day arcs constrain nothing (dchi2(e <= 1) <= 0.17),
  and at 3.6 d a parabolic sungrazer still fits; the constraint comes from TESS's perigee passage. But archival FFIs
  avoid perigee: of 15,645 FFIs of sectors 1-13 (cam 1 CCD 1), 1.4% lie within 0.5 d of perigee against 7.1% for
  uniform sampling, and 26 of 29 data gaps are centred within 0.61 d of perigee (the data downlink).
- **Real astrometry**: per-point errors are 14-38" for 3I and 4-10" random plus tens of arcsec of smooth error for
  asteroids. The real 98-point 3I arc (1.66 d, containing perigee) gives dchi2(e <= 1) = 7.0 and dchi2(e <= 1.5) =
  1.4: it proves neither. Real arcs of C/2018 N2 (1.96 d) and 1998 GZ7 (2.73 d) give dchi2(e <= 1.5) = 94.8 and 41.3
  (60.9 and 21.8 after chi2/dof rescaling): false proofs, while the true positions give about 0.
- The search's grid screen without polishing also falsely excludes bound orbits (near-radial sungrazing solutions lie
  between grid nodes): on the geocentric 3.6-day arc it reports e_min about 5.0, while a parabolic orbit fits at
  dchi2 0.83. The 7.1-day value range it reported excludes 3I's true e = 6.14.

**Corrected claim (the check's wording, condensed):** with astrometry of 4" or better, a TESS arc of at least 2 days
that contains a perigee passage proves e > 1.5 for 3I's S1751 geometry (dchi2 31 at 2.0 d, 114 at 3.6 d); 1-day arcs
never do and off-perigee 2-2.5-day arcs mostly do not; with the present pipeline's astrometry the e > 1.5 test is
unreliable in both directions. Arcs of 5-7 days or more might work at present astrometry (on the one geometry tested,
the 7.1-day two-segment arc needs only 39" for dchi2 = 11.8); this is an untested extrapolation.

## 2. Slow movers (B)

Slow here means an apparent motion of at most about 0.5 px/day (TESS pixels are 21"). In standard anti-solar
sectors TESS's reflex motion is about 170/d px/day for a body at d au, so 0.12-0.48 px/day corresponds to roughly
350-1,400 au for a nearly stationary body; quadrature pointings (such as Gonggong's sector 92 field) are about 5
times slower.

### 2.1 A reference image from another sector does not work (`files/slowmover_crossref_noise.csv`)

The other sector's median image was reprojected onto the target tile (registration to 0.03 px) and PSF-matched per
24-px block with a 5x5 kernel.

| pair | geometry | residual MAD, faint half of pixels | PSF-fit flux noise of the difference | 5-sigma floor |
|---|---|---|---|---|
| Sedna field, S70 cam 4 CCD 2 from S71 cam 2 CCD 4 | different camera, one sector apart | 0.65 e/s | 2.6-5.4 e/s | T 16.8-17.6 |
| 2013 FY27 field, S89 from S62 (cam 1 CCD 3) | same camera, repeat pointing two years apart | 0.46 e/s | 1.8-3.5 e/s | T 17.2-18.0 |

The two median images alone would give about 0.35 e/s; the in-sector stationary stack has a formal error of
0.04-0.05 e/s; a T = 20.5 mover gives 0.88 e/s. Undersampled TESS PSFs and pixel phases differ too much between
epochs; replacing the in-sector reference would need forward modelling of both epochs from a star catalogue and a
PRF model.

### 2.2 What works: one constant per pixel in sector, flux stacked across sectors

Per-pixel temporal freedom absorbs slow movers: the old per-pixel temporal regression keeps 0.4% of a mover's flux at
0.12 px/day, 3.3% at 0.24 and 11.7% at 0.48 (tile A). The precursor's version of it (constant, linear, quadratic and 8
principal-component terms per pixel, fitted with the track masked) reported Gonggong at 822 sigma and T 16.8 (V 21.5),
a degenerate-fit artefact. The new model
keeps one clipped-mean constant per pixel, models everything else with spatial or global terms (block background,
per-frame column and row destriping, global templates, one per-pixel background coefficient, optionally k eigen-images),
uses empirical per-pixel chunk variances, and measures PSF-matched-filter flux along a track; sectors are combined by
inverse-variance weights from each sector's off-track null. Depths are measured by injecting two or three T = 20.5
movers per rate into the raw cube (retention = recovered/injected flux) and from about 150-200 null tracks of the
same length.

**Single-sector known-path 5-sigma depth T5** (best configuration per rate; every configuration in
`files/slowmover_depth_vs_rate.csv`; Figure 2):

| rate (px/day) | 0.12 | 0.24 | 0.36 | 0.48 | 0.71 | 1.03 |
|---|---|---|---|---|---|---|
| A, uncrowded (S92 cam 4 CCD 2, b = -53): per-pixel-constant models (no eigen-images, or eigen-images on star pixels only) | 19.55 | 19.96 | 19.88 | 20.17 | 20.07 | 20.29 |
| A, uncrowded: 4 or 8 eigen-images on all pixels | 18.26 | 19.33 | 19.96 | 20.13 | 20.60 | 20.87 |
| A, uncrowded: old per-pixel regression | none (retention 0.004) | 18.92 | 19.36 | 19.93 | 20.36 | 20.58 |
| C, northern anticentre plane (S71 cam 3 CCD 4, b ~ 2): best | 17.40 | 17.96 | 18.70 | 19.13 | 19.55 | 19.97 |
| B, inner plane (S66 cam 1 CCD 4, l = 351, b = 0): best | 17.05 | 17.19 | 18.09 | 18.55 | 19.10 | 19.79 |

(Rates in tiles B and C are 0.12-1.06 px/day, within 0.03 of the column values. In the first row the best
configuration is the ring-subtracted model without eigen-images at 0.12 px/day (19.55; 19.51 without the ring) and
the model with 4 eigen-images on star pixels at the other rates. Eigen-images on all pixels are per-pixel temporal
regression in disguise: they keep only 2-17% of a mover's flux at 0.12-0.48 px/day.) The gain of the new model is real
only in uncrowded sky below about 0.4 px/day: +0.5-1.0 mag over the old model at 0.24-0.36 px/day, and at
0.12 px/day 19.55 against none for the old model and 18.26 with eigen-images on all pixels. Above about 0.5 px/day
configurations with 4 or 8 eigen-images on all pixels, or the old model, do better. In the plane,
crowded-star residuals set the floor whichever model is used. The price of the per-pixel-constant model is a null
scatter about 3 times its formal error (0.11-0.18 against 0.05-0.057 e/s in tile A).

**Known objects** (`files/slowmover_known_object_controls.csv`; S/N against 150 off-track nulls; V from JPL Horizons;
retention from three injected copies of the object's own track):

| object, sector | V | rate (px/day) | old model S/N | 4 eigen-images S/N | per-pixel constant only S/N |
|---|---|---|---|---|---|
| Gonggong, S92 | 21.46 | 0.38 | 3.7 | 3.4 | 2.1 |
| 2008 OG19, S92 | 20.97 | 0.76 | 4.8 | 7.3 | 3.1 |
| 2013 FY27, S72 | 22.22 | 0.83 | 3.0 | 0.9 | 0.6 |
| Sedna, S70 | 20.81 | 1.11 | 30.3 | 17.2 | 13.6 |
| Sedna, S71 | 20.77 | 1.68 | 25.8 | 22.3 | 12.0 |
| 2013 FY27, S62 / S89 / S100 | 22.12-22.13 | 1.90-2.06 | 9.3 / 10.5 / 8.3 | 6.9 / 10.6 / 2.6 | 1.8 / 4.4 / 1.7 |

- **Cross-sector stacking adds in quadrature.** Sedna S70 + S71: 39.8 sigma (old model; quadrature sum 39.8);
  2013 FY27 over four sectors: 17.7 sigma (quadrature sum 16.6; combined null scatter 0.014 against 0.016 e/s
  expected). After retention correction the brightness agrees across models and sectors (Sedna T 19.62-19.83, i.e.
  V - T about 1.0-1.2; FY27 T 21.05-21.18 in its three fast sectors).
- **Gonggong is not robustly detected** (2.1-4.3 sigma over the reliable configurations; its retention-corrected
  T 20.2-20.7 lies just below T5 about 20.0 at its rate). One configuration (8 eigen-images, no destriping) gave
  7.5 sigma, but self-calibration gives it 0.9% retention, so that signal cannot be Gonggong's light: the injected
  copies exist to catch exactly this.
- **By-product for normal-rate distant bodies:** in uncrowded fields the retention-corrected known-path depth is
  T5 about 21.6-21.9 per sector and about 22.6 for four sectors. For 2013 FY27 in S62 it is 21.88 after and 22.55 before
  retention correction, against about 20.9 (without retention correction) in the project's earlier exploration of the
  same object and field.

**Blind single-tile slow search** (`files/slowmover_blind_tiles.csv`; 2,100-2,800 parallax-plus-drift trials per
1.96 deg² tile; 8 injected movers at T 19.5-21.0 and 0.15-0.5 px/day; time-scrambled null). In uncrowded sky the real
search shows no excess over the null and is clean above Z about 6 (new model) or 7 (old model); the new model recovers
an injected T = 19.5 mover at 0.15 px/day (Z 5.2) that the old model misses, and 2 of 8 injections in all (old model
1 of 8). In the northern plane the spatial model with star-pixel eigen-images gives 22 real against 1 scrambled peak
above Z = 6; the top 25 lie at tile edges or in static-star clusters (none is a candidate); in the inner plane nothing is recovered. The project's estimate of the
blind reach is T about 19.0-19.5 at 0.15-0.5 px/day in uncrowded sky and about 17.5-18.5 in the northern plane.

## 3. Methods (short)

- **Data**: calibrated TESS FFIs (SPOC), streamed by byte range from the public AWS copy of MAST; nothing else was
  downloaded except ephemerides and catalogue queries (Section 7).
- **Fast movers**: 1800-s FFIs co-added into 30-min bins and 2x2-binned on the fly; median template, block background,
  Gaussian matched filter and per-pixel temporal MAD noise give a difference-S/N cube; 3x3 local maxima at >= 4 sigma;
  a stationary-pixel filter; an O(N) chain linker (KD-trees between bins, linear or quadratic prediction, up to 3
  skipped bins) builds tracklets, which are merged into arcs and converted to sky positions with the SPOC WCS.
  The orbit screen is a heliocentric two-body statistical-ranging fit over (distance, range rate) with TESS's JPL
  Horizons state as the observer, light time iterated and universal-variable propagation; hyperbolic-only means no
  acceptable orbit with e < 0.95 on a coarse grid and e_min > 1 after refinement. Flagged arcs were vetted with JPL
  SB-Ident (asteroids and comets, TESS state) and difference-image montages; long arcs with SkyBoT cones corrected to
  TESS's position. Controls: synthetic orbit tests, catalogued-asteroid linkage, injections, time-permuted nulls, 3I.
- **Slow movers**: 256x256-px tiles of 200-s FFIs in 1-h bins, 0.25-day chunks for known-path photometry and 1-day
  chunks for the blind search; the per-pixel-constant model of Section 2.2; self-calibration by injected copies of each
  object's own track; off-track nulls (the time-scrambled null is 2-4 times too optimistic for the spatial models).
- **Check of (A)**: an independent implementation by a separate agent (Section 1.4). (B) had no independent check.

## 4. Limitations

- **(A) is not a calibrated ISO limit.** The orbit screen would usually not flag a real 3I-like ISO on a 1-3-day arc
  at the pipeline's astrometry (Section 1.4), the brightest ISO class (active, extended, > 150 px/day) is not linked,
  and the screen's efficiency for real ISOs on 3-5-day arcs was not measured. Only 144 of the 499 long arcs were
  cross-matched with a catalogue, and 7 bright unmatched long arcs remain unidentified because the SB-Ident queries were
  rate-limited (all are screened bound). The project estimated that this subset had about a 0.6% chance of holding a
  findable ISO, so a null was expected.
- **Sensitivity is from one field each.** The linkage figure (64 of 66 at 12-143 px/day and T <= 18.5) comes from
  120 injections in one high-latitude window; noisy fields reach much shallower (the S1751 ecliptic field
  linked no injection fainter than T 17.0). Nothing slower than 10 px/day is linked.
- **Astrometry** (0.5-0.8 px per point) limits both the orbit screen and the identification; PSF-fit centroids on
  full-resolution difference images were proposed but not built.
- **(B) rests on few tiles and few injections.** Depths come from one 256x256 tile per field type and 2-3 injected
  tracks per rate; the best configuration was chosen per rate from up to eight, which favours the quoted depths
  slightly. The slow regime has no real positive control: Gonggong at 0.38 px/day is not robustly detected, and the
  strong controls (Sedna, 2013 FY27) move at 0.8-2.1 px/day. Cross-sector stacking was verified only on those faster
  controls. No independent agent checked (B).
- **Reach for distant planets.** A Planet Nine-like body (0.2-0.4 px/day in standard sectors; the remaining parameter
  space is mostly V > 20.5-21, near the northern Galactic plane) is out of reach: the northern-plane depth at
  0.24-0.37 px/day is T 18.0-18.7, i.e. V about 18.7-19.7 for V - T 0.7-1.0, about 1-2 mag short in one sector.

## 5. Relation to published work

TESS FFIs have been searched for distant solar-system bodies by shift-stacking along trial orbits: Payne, Holman & Pál
(2019) estimated the yield, Rice & Laughlin (2020) ran a two-sector shift-stack search along the northern Galactic
plane after removing each pixel's baseline flux and recovered Sedna blind, and Ganapathi (2022) modelled systematics
for TNO matched filtering. The closest and strongest result is Han et al. (2026, arXiv:2611.18452): a blind search of
572 CCD fields in 95 sectors with Gaia-based star subtraction (the TESS-Gaia Light Curve package), curved trial paths
and cross-sector linking, which found eleven new TNOs (V 20.8-22.1) and recovers known TNOs and Centaurs at 50% at
V = 21.6. That pipeline does at full scale what Section 2 concludes is needed (forward modelling of stars instead of a
per-pixel reference) and reaches deeper than the blind reach measured here; the contribution of (B) is a measured
account of why per-pixel references and cross-sector difference images fail for slow movers and of the depth an
in-sector per-pixel-constant model reaches at 0.1-0.5 px/day. 3I/ATLAS has been recovered in TESS along its known
orbit (sector 92 precovery: Feinstein et al. 2025; Martinez-Palomera et al. 2025; sector 1751 products: Martinez-Palomera
et al. 2026), and asteroid photometry from TESS FFIs is established (Pál et al. 2020). The closest published work
to the detection stage of (A) is Powell et al. (2026, arXiv:2605.12391), a trajectory-agnostic deep-learning
detector of moving objects in TESS image cubes that needs no assumed speed or direction; it addresses detection,
not orbit determination. We found no published blind search of TESS FFIs for fast movers that uses TESS as the
parallax observer; the check notes that the parallax effect itself is the spacecraft analogue of known results on topocentric parallax in short-arc orbit determination (PASP 2022,
doi:10.1088/1538-3873/ac43ca). (Prior-art search: the project's own searches on 21 November 2026 and the local arXiv
metadata on 12-13 December 2026, title and abstract phrases "TESS" with "interstellar object", "shift-stack",
"trans-Neptunian", "Planet Nine", "full-frame image", "moving object" and "asteroid".)

Not in this record: the project's follow-on blind two-sector search in the northern Galactic plane.

## 6. Files

SHA-256 of every shipped file (computed when this record was drafted). `README.md` and `sci.json` are not listed.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | the SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/iso_blind_runs.csv` | (A) one row per searched window: sector, camera, CCD, days, bins, detections, median noise, tracklets, arcs, orbit-screened arcs, hyperbolic-only arcs, null chains, wall time | `d2913269e7798ee6c1fd8e3e3bb1f8d090b0400fcce350a74fbbb66e38bc63e9` |
| `files/iso_hyperbolic_arcs.csv` | (A) the 12 hyperbolic-only arcs: arc parameters, mid-arc position (own astrometry), e range, distance range, identification, the project's verdict and the check's finding where it made one | `980fe1841d02a4e5476e14afcf1f178529e2ce259a6494c3a03419c8afd59dd1` |
| `files/iso_injection_recovery.csv` | (A) 216 synthetic movers in two fields: magnitude, speed, linked or not | `7dac40f1a61e9ee95c5b0b93cbbf337fac8ebbea1486119b8f356b24c89b5b88` |
| `files/check_iso_results.json` | (A) the check's results: Asimov profile values for 3I (TESS and geocentre), the search code re-run, Monte Carlo, random geometries, real arcs (3I, C/2018 N2, 1998 GZ7, Ondaatje), perigee sampling and physics validation (rounded copy of the project's summary plus two log results) | `9f2bcb8d47509ceda79230a94da17275dda3fd2630bb680c0f54acf1bc9a42dc` |
| `files/fig1_iso_validation.png` | Figure 1, the project's figure (byte copy) | `de4ffb5760d07a58611182587fe38d9c87736280e832f51247fad6eb87467b18` |
| `files/slowmover_depth_vs_rate.csv` | (B) depth versus rate for every configuration in tiles A, B, C: retention, null scatter, formal error, T5 | `790f25b1b39c7c13a30c573bddf663511fde7417df226e980924d0eebd1da6ad` |
| `files/slowmover_known_object_controls.csv` | (B) known-path photometry of Gonggong, 2008 OG19, Sedna and 2013 FY27 per sector and combined (e04), and the configuration factorial on Gonggong and 2008 OG19 (e07) | `fce34c94b4bec5e5e08cd2b765bb1cb79795c768e50f3bee8bb9ed0949330e4f` |
| `files/slowmover_crossref_noise.csv` | (B) cross-sector reference images: residual scatter and PSF-fit flux noise of the difference | `b221abb2d78c569edc7a65ef24b0d2ccc3a4871e6a6c9f7f3b77bee50fc02d8f` |
| `files/slowmover_blind_tiles.csv` | (B) blind single-tile slow search: peak counts above Z 5-10, real and scrambled, and injection outcomes | `dbeaa8e648bcde691f0951b73e022c293fd4629fa293be764d1a6b1dbeb85e8e` |
| `files/fig2_slowmover_depth_vs_rate.png` | Figure 2, drawn for this record from `slowmover_depth_vs_rate.csv` | `5350852161a4b42d80dcf8eecacdaef17f6a12662b5134ed4df71296febfd482` |
| `files/record_numbers.json` | numbers recomputed by the hub: run totals, injection bins, best depth per rate, cross-sector quadrature sums, cross-reference noise ranges | `b47a499dc49631be509faaf2a552832f507efe5d7157b61802d70a4d7fec915b` |
| `files/project_files_sha256.csv` | relpath, SHA-256, size and role of every project file read (notes, code including the SkyBoT re-fetch scripts, results) | `3c1b7cc3b4522d60fc0fd93f1bbfac93cd201e09f54bbef6aa4538831b942737` |
| `files/code/build_record_files.py` | the script that made every file above from the project files (takes the project folder and the output folder as arguments; no network access) | `f3d8e6ee13d3bc97f116d976f861cef6367f1ed38226a394fb693ba0e482abc0` |
| `files/sciscape/agents.json` | the AI agents that did the work and wrote this record | `cd299fcf64278306c27a2b383895258eaa90ab1452cc7882c1327919a98a5ee4` |

Column notes: `t_mid_tjd` is TESS time (BJD - 2457000). `rho_lo_au` and `rho_hi_au` are the acceptable range of
distance from TESS. Configuration names in the slow-mover tables: `temporal` = old per-pixel regression; `sp0k0d1b` =
per-pixel constant with spatial and global terms (the new model); `sp0k4d1b` and `sp0k8d1b` add 4 or 8 eigen-images;
`s20` and `s100` restrict the eigen-images to star pixels; a trailing `a` marks a ring-subtracted filter (it changed T5
by less than 0.1 mag); `d1` and `d0` mean with and without destriping, and a final `b` adds the per-pixel background
coefficient. The project's search code is not shipped (it contains local
paths); it is listed with its SHA-256 in `files/project_files_sha256.csv`.

## 7. Data sources and acknowledgements

- **TESS and MAST**: "This paper includes data collected with the TESS mission, obtained from the MAST data archive at
  the Space Telescope Science Institute (STScI). Funding for US Institutions for the TESS mission is provided by the
  NASA Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under
  NASA contract NAS5–26555." Calibrated FFIs were read from the public AWS Open Data copy.
- **JPL Horizons and SB-Ident** (NASA/JPL Solar System Dynamics, https://ssd.jpl.nasa.gov; queried by the project on
  21 November 2026): TESS state vectors, object ephemerides and V magnitudes, and small-body identifications. Only
  object names, separations and V magnitudes are quoted.
- **SkyBoT** (IMCCE, Berthier et al. 2006; queried on 21 November 2026): catalogued-body cross-match of long arcs and
  the asteroid linkage control. Only counts and aggregate fractions are given; no SkyBoT value (class, magnitude,
  separation, match count) is shipped. To re-fetch: one SkyBoT cone (geocentric, 1 deg) per arc at its mid-time and
  mid-arc position (`t_mid_tjd`, `ra_deg`, `dec_deg` in `files/iso_hyperbolic_arcs.csv` for the flagged arcs),
  corrected to TESS's position with its JPL Horizons state (target -95). The project's scripts for this
  (`code/levers/iso/known_arcs.py`, `known.py`, `known_eff.py`, `vet.py` and the helper `batch_bodies.py`) are listed
  with SHA-256 in `files/project_files_sha256.csv`.
- No Gaia, VizieR or other licence-restricted catalogue values are used or shipped. Every shipped number is the
  project's own measurement, a public identifier or a quoted JPL magnitude or separation.

## 8. Use of AI

AI agents (Claude Code) did all of the work: one agent built and ran the fast-mover search, a separate agent checked
its orbit claim with independent code, one agent built and measured the slow-mover methods, and an earlier exploration
agent produced the precursor tables (`files/sciscape/agents.json`). An AI agent of the publishing hub wrote this record
from the project files and recomputed the summary numbers; a hub agent verifies it before signing. No person reviewed
the analysis or this record. The publishing hub signs and publishes it under the owner's standing authorization.

## Change log

- 13 December 2026, hub verification against the project files: the uncrowded-tile depth row now holds only
  per-pixel-constant models (0.36 px/day: 19.88, not 19.96, which came from a model with eigen-images on all pixels;
  headline 19.9) and the all-pixel eigen-image models get their own row and line in Figure 2; corrected the statement
  on unmatched long arcs (7 are hyperbolic-only artefacts, not bound); tested injection speed range given as
  12-143 px/day; Planet Nine shortfall restated as about 1-2 mag; added Powell et al. 2026 as prior art; title says
  known-path depth.
- 13 December 2026, tess project's own verification applied: no SkyBoT value is shipped (per-class tallies dropped,
  re-fetch recipe and the project's SkyBoT scripts added); the record stays strictly an ISO/fast-mover method with its
  null and a slow-mover method.

## References (short form)

- Ricker et al. 2015, JATIS 1, 014003 (TESS). Jenkins et al. 2016, Proc. SPIE 9913 (SPOC pipeline).
- Berthier et al. 2006, ASP Conf. Ser. 351, 367 (SkyBoT).
- Payne, Holman & Pál 2019, arXiv:1911.03676. Rice & Laughlin 2020, arXiv:2010.13791. Ganapathi 2022, arXiv:2209.09848.
- Han et al. 2026, arXiv:2611.18452. Pál et al. 2020, ApJS 247, 26 (doi:10.3847/1538-4365/ab64f0).
- Powell et al. 2026, arXiv:2605.12391 (trajectory-agnostic asteroid detection in TESS with deep learning).
- Feinstein, Noonan & Seligman 2025, arXiv:2507.21967. Martinez-Palomera et al. 2025, ApJL (doi:10.3847/2041-8213/ae1f91).
  Martinez-Palomera, Tuson & TESS Science Support Center 2026, RNAAS 10 (doi:10.3847/2515-5172/ae43bd).
- Topocentric parallax in NEO initial orbit determination, PASP 2022 (doi:10.1088/1538-3873/ac43ca).
