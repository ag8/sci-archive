# Thin note from one internal check: TESS onboard cosmic-ray trimming plus pointing jitter shifts 200-s FFI star centroids by ~1-2 millipixels rms, tracking a forward model (y slope 0.741 ± 0.014)

> **What this is.** A short note on a detector systematic of TESS 200-s full-frame images (FFIs). The onboard
> cosmic-ray mitigation (CRM) drops the highest and the lowest of every ten 2-s reads of each pixel. When the
> pointing jitters inside the exposure, this trimming moves a star's FFI centroid away from the light-weighted mean
> of its positions in the same reads. It is a flux and centroid analysis of star light with the 2-s quaternions; it
> is not a cosmic-ray count analysis.
>
> **Main result.** For 48 stars in high-jitter windows of sectors 86, 94, 97, 103 and 105 (4,608 FFI frames), the
> measured centroid difference D between each FFI and the untrimmed mean of the ten 20-s images of the same reads
> follows a CRM forward model driven by the quaternions. In y: **slope 0.741 ± 0.014**, r = 0.73, within-star
> permutation null −0.007 ± 0.013, χ² 5,387 → 2,639; that is 52 formal standard errors from zero (formal errors
> treat frames as independent; section 4). In x the slope is 0.905 ± 0.019 but r is only 0.47, because the jitter in x is smaller. The shift is
> **about 1-2 millipixel rms**: the model-scaled part (slope × predicted rms) is 0.741 × 1.95 ≈ 1.4 mpx in y and
> 0.905 × 0.92 ≈ 0.8 mpx in x over all frames, and about 2 mpx (0.74 × 2.76) in the frames with the largest
> jitter (median 0.27 px per read). The measured rms of D, which also contains noise, is 2.1 mpx in y overall and
> 2.9 mpx in that bin. That is about 1% of the ~0.2-px intra-exposure signal that the project's pointing-jitter
> clock looks for.
>
> **What kind of result.** A detection of a known mechanism's effect on real data, with a model that gets the sign
> and the frame-to-frame pattern right but not the amplitude (measured ≈ 0.74 × predicted in y). It is not a
> discovery, and nothing was pre-registered.
>
> **Main caveat: provenance.** The result comes from **one AI check agent** of the project. It emerged inside the
> adversarial check that refuted the project's first write-up, and **no further independent check has been run**.
> The publishing hub re-ran the final regression, the permutation null, the per-star and the jitter-bin numbers from
> the check's per-frame tables (they reproduce), but did not re-extract any pixels or re-run the forward model.
>
> **It corrects the project's first write-up.** That write-up stated that a centroid in a CRM'd FFI is exactly the
> light-weighted mean of the instantaneous positions, that the quaternion clock has a +0.033-s phase and that a
> 1.81-s timing error is recovered blindly. The checks found: exact light-weighting fails under CRM (this note); the
> +0.033 s is timing bookkeeping (the true offset is about +0.008 s); the 1.81-s recovery is not independent
> evidence (section 2).

![Figure 1](files/fig1_crm_centroid_bias.png)

*Figure 1. (a) Measured centroid difference D (FFI minus untrimmed mean of the same reads) against the CRM
forward-model prediction, for 4,608 FFI frames of 48 stars; faint dots are single frames (y); markers are means in 16
bins of the prediction (y blue circles, x orange squares). Dashed lines: measured = predicted, and D = 0 (exact
light-weighting). (b) rms of measured (filled) and predicted (open) D over frames, with frames binned by the per-read
pointing jitter along the same axis. Measured rms includes measurement noise, which dominates x at low jitter. Drawn
for this record from the check's per-frame values (`files/crm_frames.csv`, `files/crm_by_jitter.csv`).*

## 1. Result

**What is measured.** For each star and FFI frame, S is the mean of the ten SPOC 20-s images whose reads make up
the FFI (the 20-s data are not trimmed onboard). The FFI is fitted as g·S + c over the stamp, and
D = centroid(FFI − c) − centroid(S), with the same 5×5-pixel first-moment centroid on both. The two images share the
same photons and the same pointing, so D isolates what CRM and calibration do. Per window, the median D of quiet
frames is subtracted. If the FFI centroid were exactly the light-weighted mean of the read positions, D would be zero
apart from noise and would not correlate with a CRM prediction.

**Fit of measured D on the CRM prediction** (weighted, through the origin; `files/record_numbers.json`):

| | y | x |
|---|---|---|
| slope (formal error) | **0.741 ± 0.014** | 0.905 ± 0.019 |
| slope / formal error | 52.4 | 46.7 |
| correlation r | 0.73 | 0.47 |
| within-star permutation null (check; hub re-run) | −0.007 ± 0.013; −0.008 ± 0.014 | −0.0003 ± 0.022; −0.0003 ± 0.022 |
| χ² of D: no effect → CRM model (4,608 frames) | 5,387 → 2,639 | 5,793 → 3,613 |
| rms of D, predicted / measured | 1.9 / 2.1 mpx | 0.9 / 1.8 mpx |
| quiet frames only (2,644): slope, r | 0.782 ± 0.019, 0.81 | 0.920 ± 0.024, 0.61 |
| per-star r: median; stars with r > 0.3 | 0.89; 43 of 48 | 0.76; 37 of 48 |
| median per-read jitter rms in the frames | 0.144 px | 0.056 px |

- In y every one of the 48 stars correlates positively (lowest r 0.06); 23 have r > 0.9. The best single star,
  TIC 428761512 (sector 86), has r = 0.99 and slopes 1.01 (y) and 0.98 (x) (`files/crm_per_star.csv`).
- In x the correlation is weaker because x jitter is about 2.5 times smaller, so measurement noise dominates the
  measured rms (1.7 mpx measured vs 0.5 mpx predicted at per-read jitter below 0.05 px).
- The noise-free version of the prediction gives slopes 0.661 ± 0.013 (y) and 0.810 ± 0.018 (x): read and photon
  noise reduce the trimming effect, and the amplitude depends on how they are modelled.

**Size against jitter** (`files/crm_by_jitter.csv`, y axis):

| per-read jitter rms (px) | frames | measured rms (mpx) | predicted rms (mpx) | slope in bin |
|---|---|---|---|---|
| 0.00-0.05 | 222 | 0.77 | 0.44 | 0.79 ± 0.09 |
| 0.05-0.10 | 693 | 1.52 | 1.13 | 0.81 ± 0.05 |
| 0.10-0.15 | 1,551 | 2.00 | 1.74 | 0.75 ± 0.03 |
| 0.15-0.20 | 1,130 | 2.18 | 2.08 | 0.72 ± 0.03 |
| 0.20-0.25 | 668 | 2.32 | 2.38 | 0.71 ± 0.03 |
| 0.25-0.40 | 342 | 2.89 | 2.76 | 0.74 ± 0.04 |

So the shift grows with jitter, as the mechanism requires, and the slope is stable across bins. For scale: the
project's jitter census (its first write-up, all 587,829 FFI blocks of sectors 56-108, camera-1 quaternions; not
re-checked) found per-read rms above 0.15 px in 2.9% of FFIs and above 0.2 px in 0.98%. The effect matters only in those few per cent
of frames, and only for work at the millipixel level.

## 2. What this corrects in the project's first write-up

The project's validation of its pointing-jitter clock (21 November 2026) made four claims that its two adversarial
checks did not uphold as stated (three wrong or overstated, one correct but not new). This record uses the checks'
conclusions.

1. **"A centroid in a real CRM'd 200-s FFI is the light-weighted mean of its positions, to 0.3-3% (64 stellar
   flares)."** The narrow form holds for light that is smooth on 20-s scales, measured with the same estimator on both
   sides: pixel-level slope 1.003 ± 0.002 (x) and 0.968 ± 0.010 (y), or 0.991 ± 0.008 in y after subtracting the CRM
   model (503 flare frames of 44 stars). For moment centroids this is close to a mathematical identity. The producer's
   x value, 1.0296 ± 0.0025, is a pipeline systematic: other analyses of the same frames give 0.973-1.003, and 91% of
   the x leverage in the check's sample comes from one blended star (TIC 206544316). At the level of the 2-s reads,
   exact light-weighting is false under CRM; that departure is the result of this note.
2. **"The quaternion clock phase is +0.033 ± 0.015 s (±0.003 s statistical); adopt read start + 1.962 s if it
   holds."** The first
   check traced this to bookkeeping in the box test: the 0.020-s readout stagger between CCDs (CCD 1's FFI start was
   used for targets on CCDs 2-4), the 20-s cadence starting 0.0114-0.0118 s before the FFI, and the spacecraft clock
   rate (−0.040 s/day) against an exact 200-s grid. These terms are −0.009, +0.011 and +0.031 s for CCDs 2, 3 and 4;
   their spread is the reported 0.015-s scatter. Fitted afresh on 137 targets in 8 windows (7 sectors, all 4 cameras),
   the offset relative to each FFI's own start + 1.929 s is **+0.008 s** (median; 16-84%: −0.002 to +0.028 s), with a
   per-target systematic of about 0.01-0.02 s and no single zero-point.
3. **"A deliberate 1.81-s timing error is recovered blindly (described to the check as ~100σ)."** Shifting the
   assumed grid is an exact re-parametrisation of the same scan, so the recovery is guaranteed and is not
   independent evidence.
4. **"The quaternions predict the 20-s image motion out of sample."** This reproduces (cross-validated R² 0.995
   median; out-of-sample slope 0.933-1.012), but it is not new: SPOC already predicts every 20-s pixel value from the
   2-s delta-quaternions for its cosmic-ray mitigation (Jenkins et al., AAS 237 iPoster, 2021, as cited by the check).

Other results of the producer's note are outside this record.

## 3. Methods (short)

- **Data.** SPOC 20-s target pixel files (FLUX) and SPOC calibrated FFIs of the same stars, and the TESS 2-s camera
  quaternions (engineering files), read by byte range from the public cloud copy of MAST.
- **Sample.** The producer's stellar-flare list in high-jitter windows; the check merged duplicate detections (two
  pairs of TIC ids on the same pixels, repeated detections of one flare) into 67 windows, 48 star-sectors and 45
  distinct TIC ids, on 34 sector-camera-CCD combinations. A frame was used only if all ten 20-s cadences inside it
  were present and clean (quality bits 1, 2, 4, 8 and 32 masked; bit 128, which marks jitter, kept). The 20-s stamp
  matched the FFI cut-out with correlation of at least 0.9991 and zero integer offset in every frame. The
  FFI/untrimmed flux ratio g has a quiet-frame median of 0.99956.
- **Forward model.** Per-read offsets d_k = M (a_k − ⟨a⟩) from the quaternion angles, with M (2×3) fitted per window
  on quiet 20-s cadences (moment centroids, plus constant and linear trend) and scale 1. A pixel-integrated Gaussian
  PSF whose width is the window's quiet 20-s width minus the intra-cadence jitter variance. For each FFI, 100 reads carry the
  20-s step light curve, sky, Poisson noise and 10 e⁻ read noise; per pixel and 10-read group the maximum and minimum
  reads are dropped. D_pred = centroid(trimmed) − centroid(untrimmed), mean of 6 noise draws, same 5×5 box.
- **Fit.** Weighted least squares through the origin, weights 1/σ², with σ the per-window robust scatter of D in quiet
  frames (floor 0.1 mpx). Null: the predictions shuffled within each star, 500 times.
- **Hub re-run.** `files/code/build_record_files.py` merges the check's per-frame files exactly as its analysis code
  does, writes `files/crm_frames.csv` (values rounded to 6 significant digits) and recomputes every number of
  section 1 from that table. The slopes agree with the check's own values to better than 1e-6.

## 4. Limitations

- **One check, not re-checked.** The forward model, the pixel extraction and the per-frame values are the work of a
  single AI check agent. The project itself noted that this result has not passed a second independent check. The hub
  only re-ran the last step.
- **Formal errors are optimistic.** They treat the 4,608 frames as independent, but frames in a window share M, the
  PSF model and the pointing history, and per-star slopes scatter (in y, 5 stars have r ≤ 0.3; in x, 11). The
  detection does not rest on the formal error (43 of 48 stars have r > 0.3 in y), but the slope's uncertainty is
  larger than ±0.014. No star-level bootstrap was run.
- **Amplitude not calibrated.** The model over-predicts the y shift by about a third (slope 0.741; 0.78 on quiet
  frames; 0.66 with the noise-free prediction). Possible causes (PSF shape, the scale of the per-read motion, noise
  treatment) were not tested.
- **One estimator.** All numbers use a 5×5 first-moment centroid. Aperture-with-annulus or PSF-fit centroids respond
  differently (the check found PSF-template and moment centroids differ by 0.88× in x and 1.15× in y on the flare
  frames); the bias for them was not measured.
- **Smooth light only.** The stars' light is constant or smooth within 20 s. For short bright flashes CRM acts much
  more strongly (the producer's simulations found simple flux-weighted predictions wrong by more than 3σ in 31-77% of
  cases); that regime is not tested here on real data.
- **Small sample.** 48 flare stars in five high-jitter windows; no brightness or colour dependence was examined, and no
  catalogue values are shipped.

## 5. What is new and what is not

The mechanism is not new: the max/min trimming is documented (TESS Instrument Handbook, section 9.2; HEASARC Cosmic
Ray Primer, which warns about fast asymmetric variability but not about centroids), and the project's flash-limit
record (sci:sha256:49d7356e87581a998cfa85380c21f252088fe88b7252cebb5242a099802e41d0) notes that the handbook
anticipated a coupling of CRM to pointing jitter. SPOC models 20-s pixels from 2-s delta-quaternions for its cosmic-ray handling (Jenkins et al., AAS 237 iPoster,
2021, as cited by the check). Related published effects are photometric: the
20-s data's better precision for bright stars is attributed to different cosmic-ray mitigation (Huber et al. 2022),
20-s "blue noise" is attributed to pointing jitter (Kálmán et al. 2025), and CRM is known to suppress short transients
(Tingay & Yang 2019). The flux-weighted centroid shift itself is the basis of Kepler and TESS centroid vetting (Bryson
et al. 2013). A search of arXiv titles and abstracts (local metadata, 13 December 2026; "TESS" with "cosmic ray
mitigation", with "jitter" and "centroid", with "onboard cosmic", with "pointing jitter"; and "cosmic ray" with
"centroid" and "jitter") gave 3, 0, 0, 4 and 0 papers, none of which measures a CRM × jitter centroid bias; the
check (November 2026) reported finding none either. Full texts and ADS were not searched. What may be new is only
the measurement on real data: its size (about 1-2 mpx rms in high-jitter frames), its growth with jitter, and a
forward model that predicts its pattern.

Within the project, the published GRB record (sci:sha256:307be64ddd386185c691dcd6705abab31062f7a3fdf7067376304367da4549e3)
describes the jitter clock and keeps it conditional; this note publishes one systematic found while checking it. It
is distinct from the records on particle charge passing through CRM in flash searches
(sci:sha256:ac699be96dadce74b0d6edec11758b35628a6774156b70829ceca54b28b6e387,
sci:sha256:49d7356e87581a998cfa85380c21f252088fe88b7252cebb5242a099802e41d0) and on cosmic-ray hit counts during
GRB 221009A (sci:sha256:831d3e22f68437ff0962610d52aa8efe3759fbeaec272ecb6db9bbed5321c7b1): those concern particles,
this one concerns star light.

## 6. Files

SHA-256 of every shipped file, computed by script when this record was drafted. `README.md` and `sci.json` are not
listed; the signed manifest gives every hash.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | the SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/crm_frames.csv` | one row per star and FFI frame (4,608): identifiers, camera, CCD, frame start, quiet flag, flare excess, bit-128 count, measured D and its per-window noise, predicted D (noisy mean, error, noise-free) and per-read jitter rms, in x and y | `17f3be11db67e90eb8f9731ecf53517f45436352d0524453619544cc75065f04` |
| `files/crm_per_star.csv` | per star and axis (48 stars x 2): frames, quiet frames, median per-read jitter, correlation and slope of measured on predicted D, predicted and measured rms | `f26fbd046a25be9da7aefc18a0fd38df50001e718474e38f305b926e6783ddec` |
| `files/crm_by_jitter.csv` | frames binned by per-read jitter, per axis: frames, median jitter, measured, predicted and noise-free predicted rms of D, median per-window noise, slope and correlation in the bin | `96f132dc61d6e56e4051320f99aae292577e413d2b56c21235405d695cae7aa8` |
| `files/record_numbers.json` | every derived number of this record: sample counts, the CRM fit per axis (hub re-run and the check's own values), per-star summaries, the narrow light-weighting numbers and the timing corrections copied from the project's JSON | `5943db0482c62871047956d89f4a687c07a227085b0ed5c2105bfcd8f40f5d70` |
| `files/fig1_crm_centroid_bias.png` | figure 1 (drawn for this record by the build script) | `61990da44c55e8a6554b6cfad163736e87c3423e1e528e3c16bdf86b16473014` |
| `files/project_files_sha256.csv` | size and SHA-256 of every project file read or cited (notes, the check code, result files; project-relative paths) | `10583008f514ba17c4cf89b3e7d9cfb44daf2dff6c2a0e2cbb47aed30226d9b9` |
| `files/sciscape/agents.json` | the AI agents that did the work, with model and role | `be0850a8d40ecadad8d08ae4b4c59925e30f41ce51e6a5c57a995297f27d849d` |
| `files/code/build_record_files.py` | the script that wrote every file in files/ except agents.json and itself, from the project files (run as: python3 -I -B build_record_files.py PROJECT_ROOT RECORD_DIR) | `01a15507036c0cdfaf4deb8886db6c3177a5ceab4f69a22e04ddfb95e49dd1e0` |

Column notes:
- `crm_frames.csv`: one row per star and FFI frame. `star` is sector_TIC; `tics` shows the two merged duplicate
  pairs; `frame_start_tjd_sc` is the FFI start on the spacecraft clock (TJD; BTJD differs by the barycentric
  correction); `quiet` marks frames with |flare excess| below 0.3% (0.6% in windows with fewer than 4 such frames); `n_q128` counts 20-s cadences with quality bit 128;
  `D_meas_*` is the measured D after subtracting the window's quiet median; `sigma_D_*` the per-window noise used as fit
  error; `D_pred_*` the forward-model prediction (mean of 6 noise draws) with its error; `D_pred_noisefree_*` the
  noise-free prediction; `jit_rms_*` the rms of the 100 per-read offsets in the frame. All in TESS pixels.
- `crm_per_star.csv` and `crm_by_jitter.csv` are recomputed from `crm_frames.csv` by the build script.
- The project's notes, code and result files are not shipped (they contain local paths); their sizes and hashes are
  in `project_files_sha256.csv`.

## 7. Data sources and provenance

- **TESS** SPOC 20-s target pixel files and calibrated FFIs of sectors 86, 94, 97, 103 and 105, and TESS engineering
  quaternion files (MAST), read by byte range from the public AWS Open Data copy by the project in November 2026.
- **Project files** (read only): the producer's note, both check notes, the second check's code and result files
  (per-frame table, forward-model outputs, window list, fit summary), the first check's summary files and the
  producer's flare fit, listed with SHA-256 in `files/project_files_sha256.csv`.
- No catalogue values (Gaia or other) are used or shipped. TIC numbers serve only as identifiers.

## 8. Use of AI

AI agents (Claude Code) did all of the work: project agents wrote the jitter-clock validation; two separate project
check agents, each with its own code, checked it, and the second produced every measured and predicted shift in this
record; a publishing-hub agent re-ran the final statistics, drew the figure, searched for prior art and wrote the
text. No independent agent has checked the second check's result. No person reviewed the analysis or this record.
The publishing hub signs and publishes it under the owner's standing authorization.

## 9. Acknowledgements and third-party sources

- **TESS and MAST** (text as in the hub licence notice): "This paper includes data collected with the TESS mission,
  obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for US Institutions
  for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities
  for Research in Astronomy, Inc., under NASA contract NAS5–26555."
- Provider terms are summarised in the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. The LICENSE of this record covers the
  text, figure, tables and code made by the project and the hub; TESS data keep their own terms.

## 10. Change log

- 13 December 2026, 00:14-00:28 UTC: first draft by a drafting agent of the publishing hub, from the project's notes,
  code and result files (read only); files written by `files/code/build_record_files.py`, Files table by script.
- 13 December 2026, 00:32 UTC: pre-publication check by a hub checking agent. Key numbers re-checked against the
  two check notes and their JSON; the build script re-run (all shipped files byte-identical). Fixed overclaimed size:
  title "~2" to "~1-2 millipixels"; summary and abstract now give the model-scaled shift (about 1.4 mpx in y, 0.8 in
  x, about 2 mpx at the largest jitter) and call the 2.1 and 2.9 mpx values measured rms including noise; the 52σ is
  labelled formal. Section 2: "did not uphold as stated" (claim 4 reproduced but is not new); the producer's
  1.962-s quote restored with "if it holds". No file in files/ changed; Files table unchanged.
