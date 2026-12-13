# TESS's camera-wide optical flashes are sunlit debris 0.5-10 m from the lenses, drifting at 3-8 cm/s (FFI test: 87 of 120 flashes vs 0 of 116 nulls): a veto class, not a discovery

> **Main result.** The 122 camera-wide optical flashes that the tess project catalogued in TESS 20-s data (sectors
> 27-108), events in which whole cameras brighten for one or a few 2-s reads, are **sunlit debris grains 0.5 to about
> 10 m in front of the camera lenses, drifting at 3-8 cm/s**. They are micrometeorite spall, the "fireflies" of the
> TESS operations team: a veto class for TESS transient searches, not a discovery. In the full-frame image (FFI) that
> contains a flash, the light forms defocused disks, dotted chains and comet-like tracks. The disk diameter B gives
> the distance, d = D f / B. The onboard cosmic-ray mitigation (CRM) chops each track into one spot per 2-s read
> boundary, which gives the transverse speed without knowing the distance: 3-8 cm/s for three measured tracks, up to
> 11 cm/s in an independent remeasurement. The cleanest track (sector 89) **approaches the camera on a straight line
> at constant velocity**: its distance falls linearly from 4.0 to 1.7 m in 20 s (0.9% rms), at about 12 cm/s in 3-D,
> mostly radial. An internal adversarial check (a separate AI agent with its own code) finds transient FFI structure
> above the null maximum in **87 of 120 flashes and 0 of 116 sector-matched null epochs** (Fisher p = 2.3e-37), and
> the smear rows show the light is optical.
>
> **Method.** FFI difference imaging around each flash, the CRM read-boundary clock for speeds, and the project's own
> diffuse-flash catalogue (from its earlier particle-storm survey) as the input list.
>
> **Not new.** The TESS operations team described these flashes as "fireflies" (micrometeorite spall) in a 2019
> poster, including defocus, CRM-segmented "caterpillars" and straight-line paths in the spacecraft's shadow. New
> here: the identification of this catalogue, measured distances and speeds, a measured straight-line 3-D track, the
> population test against matched nulls and the timing tests.

## 1. Findings

### 1.1 The flashes are defocused, CRM-chopped tracks of nearby grains

- **The catalogue.** 122 camera-wide brightenings in 60 of 82 sectors (31 in sectors 27-55, 91 in 56-108; 0.058
  per day of 20-s data): the "diffuse optical flash" class of the project's earlier particle-storm survey, which
  classified every multi-camera event in all 20-s target pixel files of sectors 27-108. None carries a SPOC
  spacecraft flag. The brightest is 6,413 ADU per pixel per 20 s (camera median; sector 92, 2025-06-02, camera 4).
- **What the FFIs show** (Figures 1 and 3). Blind labels on 162 shuffled thumbnails, assigned before unblinding:

  | | disks, chains, tracks (D) | arcs, streaks (A) | smooth glow | saturated or scattered light | nothing | no FFI |
  |---|---|---|---|---|---|---|
  | 122 flashes | 79 | 16 | 7 | 6 | 12 | 2 |
  | 40 random controls | 1 | 0 | 4 | 3 | 31 | 1 |

  The one control labelled D, and 4 random epochs labelled A, are slowly varying Earth or Moon scattered light (the
  structure is already there before the epoch); the eye has a false-positive rate of about 3%. All 12 "nothing"
  flashes are faint (at most 12 ADU per 20 s).
- **Distance from defocus.** TESS's lenses have a 105-mm entrance pupil and f = 146.6 mm (from 21.1" per 15-µm
  pixel). A point at distance d is imaged as a disk of diameter B = D f / d, so B = 1 px at about 1 km and
  B = 1.5 mm (100 px) at 10 m. A 100-1,000-px disk therefore means a source within about 10 m; anything beyond about
  1 km is in focus.
- **Speed from the CRM clock.** CRM drops the brightest and faintest 2-s read of each pixel in each 10-read group. A
  moving disk keeps light only in pixels whose chord straddles a read boundary, so each boundary leaves one
  lens-shaped spot of perpendicular size B and along-track FWHM B/2, at most 9 per group. The spot spacing s = v x 2 s
  gives v_perp = (s/B) D / 2 s, independent of distance.
- **Measured tracks** (`files/data/tracks_lever.json`, `files/data/track_check_*.json`; the check used its own
  mosaic, spot finder and width definition):

  | track | spots | distance d (analysis / check) | v_perp (analysis / check) | notes |
  |---|---|---|---|---|
  | sector 89, 2025-02-13 00:52 UTC, camera 3 | 10 | 3.3→1.4 m / 4.0→1.7 m | 3.1-5.3 / 3.8-6.5 cm/s | along-track FWHM/B 0.46 / 0.53 (model 0.5); one spot missing exactly at the 10-read group boundary |
  | sector 53, 2022-06-19 23:19 UTC, camera 3 | 8 | 3.5→1.7 m / 3.0→2.1 m (4 clean spots) | 3.7-5.6 / 6.1-7.1 cm/s | camera 2 shows a swarm of dozens of parallel comet-like tracks |
  | sector 79, 2024-05-23 20:50 UTC, camera 4 | 2 disks, 41 mm apart | 0.50-0.74 m / 0.65-0.90 m | 8.3 / 10.7 cm/s | 8 deg/s; one of the survey's "single-read" flashes |

- **A straight-line approach** (Figure 2b). On the check's measurement of the sector-89 track, 1/B (proportional to
  d) is linear in the 2-s clock to 0.9% rms when the missing group-boundary spot is counted (2.7% without it). A
  constant-velocity fit gives v_radial = -11.4 cm/s (approaching) and |v| about 12 cm/s: 12.3 cm/s in the check's
  note, 11.8-12.8 cm/s in this record's recomputation from the shipped track file, depending on whether the lateral
  coordinate is measured from the optical axis or along the track. A ghost of a distant source keeps a fixed disk
  size; this disk grows 2.4 times along a straight track.
- **"Single-read" flashes explained.** In the sector-79 event the disk crosses the camera in about 3 s, so most
  pixels see it in one read. The survey's single-read and ~2-read durations were per-pixel chord times of moving
  disks, not event durations.
- **Grain size (order of magnitude).** The sector-89 spots hold light equal to a source of T about -1.9; at 2.5 m
  and a phase angle of about 68 deg this means grains of tens to about 100 µm, depending on albedo and phase
  function.

### 1.2 The population test: most catalogued flashes (87 of 120), no null epoch

- **The check's test** (statistic Q: transient structured area in the FFI containing the flash over the most in any
  other of six frames, leave-one-out, all 16 CCDs; `files/data/flash_ffi_scores.csv`). Nulls are the same sector,
  4-10 h from the flash. Of 120 flashes with FFIs, 87 exceed the null maximum Q = 37.45, against 0 of 116 nulls.
  At Q > 2: 96 of 120 against 2 of 116, and one of those two nulls is itself an uncatalogued firefly (sector 57,
  2022-10-17, a CRM-chopped comet track in camera 2; Figure 4), so the catalogue misses small fireflies. Using only
  the camera that was brightest in the 20-s data: 91 of 120 above that null maximum (2.29). Median flash Q is 188.
- **By brightness** (brightest camera, ADU per 20 s; flashes above Q = 37.45): at most 30: 14 of 31; 30-100: 21 of
  28; 100-300: 23 of 27; 300-1,000: 17 of 20; above 1,000: 12 of 14.
- **Injections** of 200-px disks and chains into all 116 null epochs (1,160 injections): recovery above Q = 37.45 is
  0 at 15-30 ADU per pixel, 0.41-0.43 at 60, 0.54-0.59 at 120 and 0.57-0.61 at 240. The plateau comes from null
  epochs with heavy scattered light.
- **The analysis's own test** (R0: high-pass structure in the flash FFI over a pre-flash null;
  `files/data/flash_ffi_R0.csv`): 65 of 120 flashes above the maximum of 153 null epochs (1.54; 39 controls and 114
  random epochs), and R0 > 1.3 with R0 > R1 in 61 of 120 flashes against 1 of 153 nulls. It is less sensitive than
  Q for faint flashes.
- **Positive near-field evidence** (Q > 2 or R0 > 1.54) exists for 99 of 120 flashes, 102 with the visual D/A
  labels. The other 18 are 14 faint flashes (5-12 ADU per 20 s) and 4 at 64-273 ADU that show only smooth glow or
  scattered-light ramps.
- **Optical, not electronic** (`files/data/flash_collateral.csv`). For readout outputs whose image level rises above
  2,000 ADU, the median smear-row/image ratio is 0.011 for flashes (102 outputs) and 0.012 for known scattered light
  in null epochs (46 outputs). The virtual (leading) columns of the 982 flash outputs above 200 ADU change by a
  median of 0 ADU (90th percentile 19 ADU, one requantization step).

### 1.3 Timing: the light moves

- **20 s** (`files/data/flash_timing20_order.csv`). Of the 91 flashes in sectors 56-108, 58 light two or more
  cameras in the pixels of the 20-s stamps (0 of 40 controls). An ordering test (a light curve common to all cameras
  must give a non-decreasing cumulative fraction across the cameras' interleaved cadence boundaries) passes 43 of 58.
  Four are inconsistent at z > 4 and three at z 2.5-4: in these, the light moved between cameras over 10-20 s.
  Controls, from the analysis note: GRB 221009A, whose gamma rays hit all four cameras at one instant, gives violation
  0.067 (z 1.0); the same data with camera 4 shifted by one cadence give 0.67 (z 11.6).
- **2 s** (`files/data/flash_rho_withincam.csv`). A flash common to a camera would give every stamp in it the same
  CRM-retained fraction rho. In the 30 brightest multi-camera events (335 stamps), 76 of 111 camera-events reject
  a common rho at p < 1e-3, and 29 of 30 events have at least one such camera. The note reports that the rho
  difference between stamp pairs grows with their focal-plane separation (330 pairs; Spearman 0.23, p = 1.6e-5), as
  for disks moving across the camera.
- **Attitude.** The brightest event (sector 92) shows no attitude kick in the 2-s quaternions (all four cameras
  within the normal ±2" jitter).

### 1.4 When they happen

For the 91 flashes of sectors 56-108 against 4,000 random exposure draws (`files/data/flash_context_rates.json`):
no dependence on time since a momentum dump (KS p = 0.45), TESS's distance from Earth (p = 0.91), or the Earth or
Moon direction (p = 0.56, 0.35). The rate does depend on the Sun's angle from the boresight in the spacecraft frame
(KS p = 2.1e-5): 35 observed against 18.9 expected at 100-120 deg, 44 against 62.9 above 120 deg. That angle is set
by the sector pointing, so the effect is confounded with pointing families and epoch. Fireflies bright enough to
light whole cameras are rare: 0 of 114 random 200-s FFIs pass the R0 test (< 0.020 per FFI, 90% CL), while the more
sensitive Q finds a small one in 1 of 116 null epochs (about 1%; 90% range 0.04-4%).

## 2. Methods

The input is the diffuse-flash catalogue of the project's earlier particle-storm survey of all 20-s target pixel
files of sectors 27-108 (122 events). The tess project's agents then ran two tasks on 21 November 2026. (1) An
analysis task streamed the raw FFIs of all 16 CCDs from 3 frames before to 3 after each flash (600-s FFIs in
sectors 27-55, 200-s from sector 56) and of 40 random control and 120 random census epochs and differenced them;
labelled shuffled thumbnails blind; measured three clean tracks in focal-plane millimetres with a vectorised
tess-point model (agreement with tess-point's reverse transform better than 0.005"), taking distances from the
disk size and speeds from the CRM read-boundary clock; built per-camera 20-s light curves from the pixels of every
20-s stamp around each flash, measured the CRM ratio rho in 335 stamps, and compared flash times with momentum dumps
and the Sun, Earth and Moon directions seen from TESS. (2) An adversarial check, with its own code and only the
project's FFI reader and tess-point in common, added sector-matched null epochs (same sector, 4-10 h away, at least
1 h from any catalogued flash and 15 min from any storm event), the Q statistic, 1,160 injections, a smear-row and
virtual-column test on every readout output, an independent remeasurement of the tracks, its own blind labels (16
flashes and 16 nulls), a SkyBoT search at the sector-89 flash (nothing within 20 magnitudes of the flash; the reply
is not shipped and can be re-fetched with a geocentric SkyBoT cone search of radius 10 deg on RA 126.34 deg,
Dec -52.72 deg at 2025-02-13 00:52:19 UTC) and the chance rate of the catalogue's two Fermi GBM coincidences (1.28
expected; P(≥2) = 0.37). This record's numbers are recomputed from the shipped tables by
`files/code/recompute_numbers.py` (output `files/record_numbers.json`). Values not in the shipped tables (for
example the timing controls, the rho separation trend, the grain size and the catalogue's sector count) come from
the project's notes, which are listed with their sha256 in `files/project_files_sha256.csv`.

## 3. Limitations

- **18 of 120 flashes have no positive near-field evidence** (faint, or in scattered light). Calling them debris
  is an extrapolation from the population: nothing points elsewhere, but nothing proves it event by event. Two
  flashes have no FFI.
- **The distance scale is soft at about 20%**: it depends on how B is read off a spot (the two measurements differ
  by that much). Only three hand-picked tracks were measured, spanning 0.5-4.0 m; "about 10 m" comes from the
  smallest disks seen (about 1.5 mm), not from a measured track.
- **3-8 cm/s is the transverse speed.** The 3-D speed was measured for one track (about 12 cm/s, mostly radial),
  and the independent remeasurement gives up to 11 cm/s transverse (sector 79).
- **The Sun-angle rate effect is confounded** with pointing families and epoch.
- **Visual labels mislead** about 3% of the time (scattered light); the objective Q and R0 tests carry the result.
- **The grain size is an order of magnitude**, from an approximate model.
- **The poster disagrees on one point**: it suggested higher rates at larger distances from Earth (so a
  non-terrestrial source); the analysis found no distance dependence (KS p = 0.91). This was not pursued.

## 4. Prior work and relation to earlier records

The closest published work is the TESS operations team's poster at the 2019 TESS Science Conference (Villaseñor,
Vanderspek & TESS Operations Team): micrometeorite impacts release spall that is lit by the Sun, defocused when
close and point-like when far; CRM segments the trails into "caterpillars" of 9-spot clusters; trails point to an
anti-solar vanishing point; particles move on straight (ballistic) paths in the spacecraft's shadow and are pushed
anti-sunward once sunlit; CRM segments give time resolution; 90 events in the first 13 sectors. This record reaches
the same physical picture independently and adds measurements: defocus distances, distance-free speeds from the CRM
clock, one straight-line 3-D track, a population test against matched nulls and timing tests. The analogue on Kepler
is the "Argabrightening": sunlit dust from micrometeorite hits (Jenkins et al. 2010). Euclid's DR1
spacecraft-performance paper reports meteoroid impacts at L2 (abstract read only). A search of the titles and
abstracts of 3.26 million arXiv papers (Argabrightening; firefly/caterpillar, micrometeoroid, spall or dust with
TESS; 13 December 2026) found no paper on TESS fireflies. Full texts were not searched.

This result is distinct from two published records of the project about compact "flashes" that are particle charge
leaking through CRM: the fast-flash limits record
(`sci:sha256:49d7356e87581a998cfa85380c21f252088fe88b7252cebb5242a099802e41d0`) and the GRB 221221A "triple flash"
record (`sci:sha256:ac699be96dadce74b0d6edec11758b35628a6774156b70829ceca54b28b6e387`). Those are charge deposits a
few pixels across; the flashes here are optical (smear rows), extended and camera-wide. The triple-flash record and
the record of trigger-frame and early optical counterparts of GRBs in TESS FFIs
(`sci:sha256:307be64ddd386185c691dcd6705abab31062f7a3fdf7067376304367da4549e3`) veto firefly swarms in their
transient searches; this record gives that veto its physical basis and numbers. The GRB 221009A record
(`sci:sha256:831d3e22f68437ff0962610d52aa8efe3759fbeaec272ecb6db9bbed5321c7b1`) describes the burst used here as the
simultaneous control of the 20-s timing test.

## 5. Files

| file | what it is | sha256 |
|---|---|---|
| `files/figs/fig1_flash_forensics.png` | Figure 1 (analysis): (a) sector-89 chain, (b) sector-53 swarm, (c) sector-79 disks, (d) 20-s timing of a sequential and a one-instant event, (e) R0 test, (f) a sector-72 event on all 16 CCDs. | `383c3068355e5891fb544d121fc5f3d3a2a21a7d21f8c8c34cea269c17837e10` |
| `files/figs/fig2_check_flashes.png` | Figure 2 (check): (a) sector-89 spots with measured B, (b) 1/B against the 2-s clock, (c) Q for flashes and matched nulls, (d) injection recovery, (e) collateral pixels, (f) detection against brightness. | `2e4c2d36e2f0eea46f36589f98ad95ca365880f2ff72f6a527fb871c318934ea` |
| `files/figs/fig3_tracks_s53_s79.png` | Figure 3 (check): camera mosaics in focal-plane mm of the sector-53 camera-3 chain and the sector-79 camera-4 disks. | `5fe46e8df095325c2757dab24c80f588d5b9fea8c85b35548cbda289e51d0391` |
| `files/figs/fig4_null_epoch_firefly_s57.png` | Figure 4 (check): the uncatalogued firefly in null epoch m057_017 (sector 57, camera 2). | `a07ea3d673e0931c9e7597d2ccc8189c21fc500e9274c0826ded4f7ba9ca019b` |
| `files/data/flash_ffi_scores.csv` | Check: one row per flash (tag f) and matched null (tag m): sector, UTC, 20-s brightest-camera median `bmax` and camera, the analysis's label and R0/R1, Q per camera, Qmax, Qb, FFI exposure, OR of SPOC quality bits. | `338c8a0ef7c8f021a6fc930db4cbee1d1122c2cb86020829ecaa6391ccf095b8` |
| `files/data/flash_ffi_R0.csv` | Analysis: R0 and R1 per flash, control, random epoch and the three KBO-search dip epochs (kind `kbo`). | `a37c386c9b3a683b5f805b861c495b214ed5ede8cb5ee8d4257147c15c292c88` |
| `files/data/flash_blind_labels.csv` | Analysis: blind thumbnail labels (D, A, G, X, N, F) of 122 flashes and 40 controls. | `e8de5a1b03f44407fea0332634cb5c222e191fc6d1dedfae3d6e3b7dc194ee84` |
| `files/data/flash_injections.csv` | Check: 1,160 injections (null epoch, CCD, disk or chain, amplitude, recovered Q). | `8e67f58420693c4662abbbcf6035ee79cdf0a9822e9f3f2378bf6319aafd2910` |
| `files/data/flash_collateral.csv` | Check: per readout output, leave-one-out change of image, leading and trailing virtual columns, smear rows and virtual rows. | `ddb2dd06ff53e64fd99ee40266101b3630a34c9266cdbcf6f811e4c5f90c80b6` |
| `files/data/flash_timing20_order.csv` | Analysis: 20-s ordering-test violation and z per sector-56+ flash. | `a7900f29b5b86e5f871cd9aa7ad00159a24a17c220347e715bcd2773437da8c4` |
| `files/data/flash_rho_withincam.csv` | Analysis: per camera-event CRM ratio rho (mean, range), chi-square test of a common rho. | `788dc79585f7f30ed5c2c1a9af8e328c9ed52a0b4dd5ea03fc47af52dcc44bc4` |
| `files/data/flash_context_rates.json` | Analysis: flash rate against dumps, distance, Sun, Earth and Moon angles (KS tests, binned counts). | `7e67dc7ea9edd9465fa30d7f3c8c206956baa1e2a8f615ca6a4c54f6324e909b` |
| `files/data/flash_check_summary.json` | Check: summary counts and quantiles (the key `>1000` replaces the project's open upper bin label). | `1e6f635a990990c1f3759ca697fce061f71dc903f72ef949755d12b0988a3299` |
| `files/data/flash_timing_control_grb221009a.json` | Analysis: top-hat timing fit of GRB 221009A and of the camera-4-shifted control. | `8351a0ac73663d8e00ea6223db408d472125470be02d2b81bd9ba69fb6fffb65` |
| `files/data/tracks_lever.json` | Analysis: the three measured tracks (spots, B, spacing, d, v_perp, angular rate). | `f2a4d2845883eadad39fae2dcdf24e5e6d72926e853a8bc232eb2e55c054f726` |
| `files/data/track_check_s89_cam3.json` | Check: independent sector-89 track measurement. | `228c6cbff3812e519e5b8795552c802512bc057c1a45189143ad6025603ed080` |
| `files/data/track_check_s53_cam3.json` | Check: sector-53 track measurement. | `1968684faf39297c3885fdc89504a3e0edd75aa3fb5d60e179c80da26a8b6519` |
| `files/data/track_check_s79_cam4.json` | Check: sector-79 disk measurement. | `4349262543d9c637db59703d97d97a17a677f8042cbb22d7c8b3216b196c11d8` |
| `files/record_numbers.json` | The numbers of this record, recomputed from the shipped tables. | `4d99632afebbb2fda375e8e762dfda3a930a02b601e4407b93339cd4de2321fa` |
| `files/code/recompute_numbers.py` | Script that writes `record_numbers.json` from `files/data/` (python3, numpy, pandas, scipy). | `4cd4a09cd25dfffd14b976489e1096ed94cc24c35e646fbaa47fc24a630be0f6` |
| `files/project_files_sha256.csv` | The project notes, code and result files used, with path in the project, sha256, bytes, role and the shipped file each became (not shipped themselves; the raw SkyBoT row gives its re-fetch query). | `b584c8ebeeaed2729d6d477e61bd905d221d3acb240773480a408f86370fcda9` |
| `files/sciscape/agents.json` | The AI agents that did the work. | `5097f683ab560c9438ab820995c5baeb05122c8fcebfc24943c159cf3e283a54` |
| `LICENSE` | The SCI baseline licence. | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |

The shipped tables are the project's result files with floating-point values rounded to 6 significant digits
(spacecraft times to 1e-6 d); the two JPEG figures of the check were decoded and stored as PNG with identical pixels.
Not shipped: the input catalogue (its rows carry third-party gamma-ray, particle and geomagnetic catalogue values;
the flash list itself, with sector, UTC and brightest camera, is in `flash_ffi_scores.csv`), the raw SkyBoT reply
(re-fetch query in section 2), a thumbnail key holding local placeholder paths, and a stamp table whose rows carry
TESS Input Catalog identifiers.

## 6. Data sources, use of AI and acknowledgements

- **Data.** TESS SPOC full-frame images, 20-s target pixel files and 2-s engineering quaternions, from MAST, read
  from the AWS Open Data copy (https://registry.opendata.aws/tess/). TESS's orbit from JPL Horizons; SkyBoT for the
  known-object check; the Fermi GBM trigger list (HEASARC) for the chance rate. Only the project's own computed
  values are shipped; no pixel data, catalogue rows or third-party tables.
- **Use of AI.** AI agents (Claude Code) did all of the work: the survey that built the catalogue, the analysis, the
  adversarial check, the writing of this record and the checks of it against the project's files and the literature
  (section 7). `files/sciscape/agents.json` lists them. The project files record no person reviewing the analysis or
  this record. The publishing hub signs and publishes it under the owner's standing authorization.
- **Acknowledgements.** "This paper includes data collected with the TESS mission, obtained from the MAST data
  archive at the Space Telescope Science Institute (STScI). Funding for the TESS mission is provided by the NASA
  Explorer Program. STScI is operated by the Association of Universities for Research in Astronomy, Inc., under NASA
  contract NAS5-26555." Most MAST data are in the public domain under CC0 by NASA policy
  (https://archive.stsci.edu/publishing/data-use). TESS: Ricker et al. (2015); SPOC: Jenkins et al. (2016); geometry:
  tess-point (Burke et al. 2020). This research used SkyBoT (Berthier et al. 2006), JPL Horizons and HEASARC. arXiv
  metadata: CC0 1.0.

## 7. Change log

- 2026-12-13, pre-publication check (AI agent): the key numbers were re-checked against the project's notes and
  tables, and `recompute_numbers.py` was re-run (identical output); no number changed. Fixed: "straight at the
  camera" became "on a straight line" (the fit gives a mostly radial constant velocity, not a collision course); the
  title says the 87-of-120 count is an FFI test and section 1.2 no longer calls it "almost every" flash; the poster's
  own straight-line and CRM-clock statements were added, and the published GRB 221221A record is cited for its
  firefly veto; edits to the cosmic-ray-table section (removed in the next entry).
- 2026-12-13, corrections from the tess project's own verification (AI agent): the record now reports the debris
  result alone. Removed the cosmic-ray-table section (the solar-particle-storm table, which belongs to a separate
  project analysis, and the common-mode spike census, which the project does not support), with its four tables,
  Figure 5, its agent, its project files and its references; the method is now given as FFI difference imaging, the
  CRM read-boundary clock and the project's diffuse-flash catalogue; the CRM particle-charge records (49d7356e,
  ac699be9) are named as distinct; the SkyBoT re-fetch query is given. `recompute_numbers.py` re-run: no flash
  number changed.

## References

- Berthier, J. et al. 2006, ASP Conf. Ser. 351, 367 (SkyBoT).
- Burke, C. J. et al. 2020, tess-point, Astrophysics Source Code Library, ascl:2003.001.
- Euclid Collaboration: Schirmer, M. et al. 2026, Euclid DR1: spacecraft performance in the L2 environment
  (arXiv:2611.16548).
- Jenkins, J. M. et al. 2010, ApJL 713, L87 (doi:10.1088/2041-8205/713/2/L87; arXiv:1001.0258), Kepler pipeline and
  Argabrightenings.
- Jenkins, J. M. et al. 2016, Proc. SPIE 9913 (doi:10.1117/12.2233418), TESS SPOC.
- Ricker, G. R. et al. 2015, JATIS 1, 014003 (doi:10.1117/1.JATIS.1.1.014003), TESS.
- Sullivan, P. W. et al. 2015, ApJ 809, 77 (doi:10.1088/0004-637X/809/1/77), TESS optics (10.5-cm pupil, f/1.4).
- Villaseñor, J., Vanderspek, R. & TESS Operations Team 2019, "Fireflies and caterpillars: the morphology and
  statistics of micrometeorite events on TESS", poster, TESS Science Conference II
  (https://tsc.mit.edu/2019/posters/Villasenor_Joel.pdf).
