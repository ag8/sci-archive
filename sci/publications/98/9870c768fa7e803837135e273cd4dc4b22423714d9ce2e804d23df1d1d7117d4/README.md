# No single-frame stellar vanishings (≥20% dips in one 200-s TESS frame) in 1.17e9 blind star-frames of G<16 stars: 95% upper limit 2.6e-9 per star-frame

> **Finding.** In TESS 200-s full-frame images, no star of G < 16 lost 20% or more of its light in one frame, and
> only that frame, among the **1.17e9 star-frames of the four blind (held-out) strips**: 0 of 225,273 candidates
> survived a veto cascade that was frozen by hash before those strips were summarised. The 95% upper limit is
> **2.6e-9 per star-frame**. Weighted by injection recovery, total (100%) single-frame vanishings occur at fewer than
> 3.0e-9 per star-frame.
>
> **Only 4 of the 6 strips are blind.** The cascade was tuned on the other two until every survivor there was
> explained, so their zero holds by construction. Counting them too, the limit is 1.8e-9 over 1.66e9 star-frames
> (48.4 deg²).
>
> **What this is.** A null result and an upper limit, not a detection. The shadow of a Pluto-class body at 50 au
> crosses a star in about 80 s, so it would dim one 200-s frame. A Planet-Nine-like shadow would last several frames
> and falls in a second (LONG) class, whose 3 survivors are artefacts. The cascade keeps 82-89% of 50-100% dips
> injected into the raw pixels at T 7.5-15, and it recovers the real occultation by (4489) Dracius without being
> pointed at it (a positive control, on a tuning strip).
>
> **Main caveats.** The search was not independently checked, and no person reviewed it. The two real-occultation
> positive controls, (488) Kreusa and (4489) Dracius, sit on the tuning strips; the four held-out known occultations
> fell outside the class thresholds, so blind efficiency rests on injections alone. The zero needs the flank-flare
> veto: one pre-flare frame (72% local depth, but no dip against the chunk median) passed every other veto. In the
> shallow class (depth ≥ 3%, where asteroid occultations sit), flares fake dips as often as real asteroid
> occultations appear. The limit is about 180 times too weak to test the project's kill criterion (1e-11 false
> orphans per star-frame). Nothing was publicly pre-registered: the freeze is the project's own md5 log
> (2026-11-21T13:40:14Z).

## 1. Results

### 1.1 Vanishing stars: zero survivors

| strip | role | known occultation in field | G<16 stars | star-frames | frames with ≥ 10 hits | D20 candidates → survivors | SHALLOW → survivors | LONG → survivors |
|---|---|---|---|---|---|---|---|---|
| S103 1-2 | held out (blind) | (804) Hispania | 45,854 | 4.49e8 | 3.0% | 73,016 → 0 | 3,097 → 1 | 85,599 → 0 |
| S66 1-4 | held out (blind) | (886) Washingtonia | 32,978 | 3.57e8 | 3.6% | 49,607 → 0 | 9,130 → 0 | 65,689 → 0 |
| S71 2-3 | held out (blind) | (241) Germania | 5,270 | 0.54e8 | 10.2% | 27,138 → 0 | 20,051 → 4 | 10,619 → 3 |
| S98 1-3 | held out (blind) | (45) Eugenia | 13,405 | 3.10e8 | 5.2% | 75,512 → 0 | 31,897 → 1 | 104,678 → 0 |
| **held out** | | | | **1.170e9** | | **225,273 → 0** | 64,175 → 6 | 266,585 → 3 |
| S72 1-3 | tuning | (488) Kreusa | 30,237 | 2.94e8 | 3.5% | 38,611 → 0 | 9,294 → 0 | 17,251 → 0 |
| S72 1-4 | tuning | (4489) Dracius | 20,772 | 2.01e8 | 3.9% | 37,530 → 0 | 9,364 → 1 | 13,825 → 0 |
| **all** | | 48.4 deg² | | **1.665e9** | | **301,414 → 0** | 82,833 → 7 | 297,661 → 3 |

Classes:
- **D20** (the vanishing-star class): one frame, local contrast z ≤ -6 and local depth ≥ 20%.
- **SHALLOW**: z ≤ -8, local depth ≥ 3% (no upper cut), T < 12.5. This is where occultations by known asteroids
  sit (3-10% deep), so it tests the cascade on real events.
- **LONG**: at least 2 consecutive frames at ≥ 50% depth against the 12-h chunk median. Planet-Nine-like shadows
  would land here.

T is the project's own predicted TESS magnitude of each star, computed from its Gaia DR3 photometry (section 2).

**Limits.** Zero D20 survivors gives a 95% upper limit (3/N) of:
- 2.6e-9 per star-frame on the four blind strips;
- 1.8e-9 on all six strips (on the two tuning strips zero is guaranteed by construction).

Before vetting, the D20 rate is 1.8e-4 per star-frame. Raw single-frame dips are therefore almost all systematics:
even in quiet frames, each strip has 45-461 star-frames at z ≤ -20 and depth ≥ 20%. Most candidates
(293,975 of 301,414) fall in the 3-10% of frames where 10 or more stars dip at once. The vetoes treat these frames as
dead time, and the injection efficiency includes that loss.

**Efficiency.** Negative PSFs were injected into the raw pixels: 2 single-frame dips per frame (depth 0.3, 0.5 or
1.0) and 24 multi-frame box shadows per chunk. Fraction kept after detection and the full cascade, pooled over the
strips (`files/injection_efficiency.csv`):

| depth | T 7.5-10 | T 10-12 | T 12-14 | T 14-15 | T 15-16 |
|---|---|---|---|---|---|
| 100% | 0.85 | 0.88 | 0.88 | 0.86 | 0.82 |
| 50% | 0.89 | 0.88 | 0.87 | 0.82 | 0.71 |
| 30% | 0.89 | 0.89 | 0.85 | 0.69 | 0.37 |

The main losses are the pixel test (3.5-10%), burst frames (2-10%) and the repeater veto (1-8%). Weighting the
star-frames of each T bin by these pooled efficiencies (hub arithmetic, `files/record_numbers.json`) gives 95% limits
on real single-frame vanishings that fall within one frame:

| injected depth | blind strips | all strips |
|---|---|---|
| 100% | 3.0e-9 | 2.1e-9 |
| 50% | 3.2e-9 | 2.2e-9 |
| 30% | 3.7e-9 | 2.6e-9 |

Long box shadows of 100% depth are kept at 0.42-0.58 at T 7.5-12 and 0.76-0.91 at T 12-16. These efficiencies are
pooled over five strips: S72 1-3 had no long injections.

### 1.2 What survived

All ten survivors are listed in `files/survivors.csv`, located by strip, frame time and nearest TESS pixel.

- **LONG: 3 runs, all in one 12-h chunk of S71 2-3.**
  - Two runs of 44 and 47 frames (median depths 0.94 and 0.90) are on a T 11.7 star. The known asteroid (241)
    Germania (V 11.9) sat 29.8" from it for much of the chunk and raised the chunk-median reference. In a wider window
    the star is brighter, not fainter. This is an asteroid-light artefact.
  - One 11-frame run (depth 0.67, z -5.1) on a T 15.0 star. In a wider window it is a gradual 25-34% ramp at z -2 to
    -2.7, while neighbours 8-10 px away brighten by 77-160%. The Moon was 12° from the target. This is a
    reference-epoch / scattered-light artefact.
  - So there are **no credible long shadows**. The raw frozen-cascade count is 3 in 1.66e9 star-frames.
- **SHALLOW: 7 rows.**
  - One is the real occultation by the Jupiter Trojan **(4489) Dracius** (depth 4.3%, z -10.1, pixel correlation
    0.94, offset 0.09 px), recovered blind.
  - The other **6 rows (on 4 stars) are all dips in the frame just before a stellar flare** (+7% to +190%). Three of
    the stars are catalogued variable stars. The flank-flare veto was deliberately not applied to this class, because
    the asteroid calibrators sit on their own reflected-light hump.
  - One of these rows (S4, the first of three on the star with the +190% flare) has a local depth of 72% (z -157),
    because the flare lifts the comparison frames; against the chunk median it is no dip (0.8%). The same star-frame
    was also a **D20 candidate**: it passed every D20 veto before the flank-flare test, and as a shallow row it passed
    the pixel test (correlation 0.97). **Only the flank-flare veto removed it from D20.** That veto requires the depth
    against the chunk median to be at least half the local depth, which a real vanishing meets. Without it the D20
    count would be at least 1. The veto (part of the frozen cascade) removed 982 D20 candidates, 270 of them on the
    held-out strips; the cascade records only the first veto each candidate fails, so how many of the others would
    have passed the later pixel test is not known.
  - The false rate is 6 / 1.11e8 bright-star-frames = 5.4e-8 (the denominator counts T < 12 star-frames, the
    project's binning; the class reaches T 12.5). That is the same order as the real occultations in the same strips.
    **A blind search for 3-10% dips is flare-limited** until a two-sided flank test is validated on new strips.
- **Known occultations, where they ended up.** The six come from the project's TESS FFI occultation catalogue
  (sci:sha256:ad0e0c19b312215b98ff8a71f49f65614dc6ac001466c44b6b6fa556d22c87d0), which holds the Kreusa and Dracius
  events used as positive controls.
  - (488) Kreusa was vetoed by the pixel test in the main run: the S72 1-3 strip reused earlier photometry that had
    no pixel cutout for this event. When its chunk is re-run with cutouts, Kreusa survives (depth 6.2%, z -14.0,
    pixel correlation 0.91, offset 0.17 px).
  - All four held-out known events fall outside the class thresholds:
    - Hispania: z -6.7;
    - Washingtonia: depth 2.2%;
    - Germania: z -5.8;
    - Eugenia: not in the stored candidates.

### 1.3 What the limit can and cannot say

- **The project's kill criterion is untested.** The project had written that this idea dies if more than ~1e-11 false
  orphans per star-frame survive at ≥ 30% depth. A 95% test at 1e-11 needs 3e11 star-frames, about 180 times this
  sample (about 260 times the blind sample). The verdict is "not killed; untested".
- **Archive scale** (the project's arithmetic): the 200-s era (sectors 56-110) holds about 3.8e12 G < 16 star-frames.
  The all-strip limit allows up to about 6,800 false D20 orphans in all of it.
- **Planet Nine and friends** (`files/shadow_sensitivity.csv`; the project's geometry, rate = Earth's orbital speed /
  distance):
  - A Planet Nine of 4 Earth radii at 500 au casts a 1,711-s shadow (8.6 frames, LONG class, efficiency 0.83).
    Even if it sat inside one of these strips, it would be caught with probability only 0.0011-0.015 per sector,
    depending on star density.
  - A Pluto-class body at 50 au (81 s): 0.0042-0.060. This is an upper value: it applies the 30%-dip efficiency
    and assumes the 40% deficit falls in one frame, while a shadow split between two frames can stay below 20% in
    both. A 1,000-km body at 40 au (34 s) cannot reach 20% depth in a 200-s frame.
  - The project estimates about 0.012 detectable Planet-Nine shadows (4 Earth radii) in the whole archive, if Planet
    Nine exists.

## 2. Methods (short)

- **Data.** Calibrated 200-s FFIs from MAST (the public cloud copy), for six strips of about 256 rows across a CCD
  (`files/strips.csv`; the RA/Dec box of each strip comes from the FFI WCS). Stars are every Gaia DR3 source with
  G < 16 on the strip. T is computed by the project from Gaia DR3 G and BP-RP with the cubic colour relation of the
  TESS Input Catalog (Stassun et al. 2019; formula in the header of `files/code/build_record_files.py`).
- **Photometry.** The data are processed in chunks of 216 frames (12 h):
  - the reference is the chunk median, and the background comes from 32-px block medians;
  - pointing jitter is fitted per 128-px block as [dref/dx, dref/dy, ref];
  - every star gets PSF photometry at its position projected through the FFI WCS, normalised to the TESS flux
    predicted from T.
  - The detection statistic is local contrast: frame t against the mean of frames t±1..3.
- **Cascade.**
  - Single frame: burst frame (≥ 10 stars at z ≤ -5); injection leakage; unphysical depth (> 1.2 + 3σ); blend
    duplicate; row, column and region co-dips; repeater (≥ 2 other quiet-frame dips > 0.25 d away); adjacent
    positive excursion; flank flare (D20 only); and a pixel test on the difference image (correlation ≥ 0.7, centroid
    offset ≤ 0.5 px).
  - Long runs: burst, leakage, unphysical depth, blend, local co-dip, repeater, not box-shaped, weak (combined
    S/N < 7).
  - The per-strip counts for every step are in `files/veto_cascade.csv`.
- **Tuning, freeze and blind strips.** The cascade was developed on S72 1-3 and S72 1-4. Every survivor there was
  explained and turned into a veto. The cascade was then frozen (md5 log, 2026-11-21T13:40:14Z) and run unchanged on
  four new strips, whose summary was written at 17:52 UTC that day. Only those four strips are blind.
- **Survivor vetting.** Each survivor got a wider light-curve window and a known-body and variability check (JPL
  SB-Ident with TESS as the observer, VSX, SIMBAD).
- **Not part of this record.** The project also ran a separate shift-and-stack test behind an earlier 20-s
  single-cadence dip of TIC 27222822 (sector 44; the dip is from the project's KBO-occultation record
  sci:sha256:4d9b67061ed98dbfcac550d7d01c4ae22a4d8ade97a49cd9d33a24801397316f). The project rates it inconclusive,
  and it is left out here.

## 3. Limitations

- **No independent check.** Only the analysis agent ran and inspected the search.
- **Real-event validation is on tuning strips only.** Dracius and Kreusa are on the strips the cascade was tuned on.
  The held-out known occultations all fell outside the class thresholds, so blind efficiency rests on injections
  alone.
- **Injected PSFs may differ from real dips.** The injections, the PSF photometry and the pixel-test template all use
  the same Gaussian (σ = 0.8 px), so injections match the template by construction. Whether the pixel test keeps real
  dips at the injected rate is tested only by the two real occultations (pixel correlation 0.91-0.94).
- **Depth depends on the predicted TESS flux.** In the densest strip (S103 1-2), 15% of the long injections were lost
  because their measured depth exceeded 1.2.
- **Some real events are excluded by design:** dips that repeat on the same star, that co-occur on neighbouring stars,
  that fall in burst frames, or that straddle a chunk boundary. Saturated stars (T < 7.5; 0.07% of the
  star-frames) had only 35-44 single-frame injections per depth, of which only 29-34% were kept, and no long
  injections. Planet-Nine shadows near a stationary point (longer than 12 frames) were not injected.
- **Injected dips are frame-aligned.** Each single-frame injection removes its light within one frame. A real
  shadow shorter than a frame can straddle two frames and split its deficit, so the efficiency-weighted limits hold
  for vanishings that fall within one frame.
- **The D20 zero rests on the flank-flare veto** for at least one pre-flare frame (section 1.2). The veto was added
  during tuning, after a flare faked a dip on S72 1-4, and is part of the frozen cascade; it costs 0.02-0.07% of the
  injections.
- **The 2.6e-9 and 1.8e-9 limits are not efficiency-corrected.** They count star-frames in burst frames as searched.
  The efficiency-weighted limits are given separately (section 1.1).
- **Code provenance.**
  - `cascade.py` and `orphan2.py` match the logged md5 hashes. The logged speed-only edit to `cascade.py` was checked
    for identical output on one chunk.
  - The current `summarize2.py` matches neither logged hash. It differs from the frozen copy (which matches the first
    hash) by the logged speed-only skip and by two added known-event entries (Germania and Eugenia), which only report
    where those events end up.
  - The hashes are in `files/project_files_sha256.csv`.
- **The shallow class is flare-limited** (section 1.2). Its proposed fix is post hoc and not yet validated.

## 4. Where the files differ from the project's summary

These corrections come from the result files:
- **The 1.8e-9 limit uses all 1.665e9 star-frames, tuning strips included.** The project's bottom-line table ties it
  to the 1.17e9 held-out star-frames, but `sensitivity.json` computes 3/1.665e9. The blind value is 2.6e-9; the
  project's own verification of this record confirms that only 4 of the 6 strips (1.17e9 of 1.66e9 star-frames) are
  blind.
- **"82-88% of 30-100% dips at T < 15" is not quite right.** It holds for 50-100% dips (0.82-0.89). 30% dips at
  T 14-15 are kept at 0.69.
- **The shallow survivors are 1 Dracius plus 6 flare rows on 4 stars, not 5 rows.** Kreusa is not among the 7: it
  survives only in the re-run of its chunk.
- **The long-shadow efficiencies are pooled over 5 strips, not 6.**
- **The shallow class has no upper depth cut.** The project calls it a 3-10% class, but its definition is depth
  ≥ 3%, and one shallow survivor row has a 72% local depth (section 1.2).

## 5. What is new and what is not

A quick search of arXiv metadata found no published blind search of TESS full-frame images for single-frame stellar
vanishings, and no published false-orphan rate for one. The search used titles and abstracts for vanishing or
disappearing stars, serendipitous occultations, TESS occultations, and Planet Nine occultations. The closest work
differs in time scale or method:
- **VASCO** (Villarroel et al. 2020, AJ; Solano, Villarroel & Rodrigo 2022, MNRAS) looks for sources that vanish
  between plate and CCD surveys decades apart, not within 200 s.
- **Serendipitous-occultation surveys** such as CHIMERA (Zhang et al. 2023, AJ 166, 242) use sub-second photometry to
  count km-size Kuiper-belt objects. 200-s TESS frames reach only Pluto-size or larger shadows.
- **TESS searches for distant planets** use reflected light in shift-and-stack, not shadows (Holman et al. 2019;
  Payne et al. 2019; Rice & Laughlin 2020).
- **Planet Nine occultations** have been worked out in principle: Schneider (2017, arXiv:1703.09519) estimates the
  flux drop, duration and probability of a star occultation by Planet Nine. This record bounds, for TESS FFIs, the
  false-positive rate such an archival search has to beat: < 2.6e-9 per star-frame for single frames on blind data,
  and 3 artefacts in 1.66e9 star-frames before inspection in the long (Planet-Nine) class. Scaled to the 200-s
  archive, the first allows and the second implies thousands of false events (hub arithmetic), against about 0.01
  detectable Planet-Nine shadows.
- **Cassese et al. 2026** model how known minor planets brighten or dim TESS ecliptic light curves. The same effect
  made this search's long-shadow artefact ((241) Germania).

Within the project, the known-asteroid FFI occultations used as positive controls come from its occultation catalogue
record (cited). Novelty was checked only by this quick metadata search (last re-run on 13 December 2026).

## 6. Files

SHA-256 of every shipped file, computed by script. `README.md` and `sci.json` are not listed; the signed manifest
gives every hash.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | the SCI baseline licence (copy) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `files/strips.csv` | the six strips: sector, camera, CCD, pixel box, RA/Dec box (from the FFI WCS), area, known occultation in the field, chunks, frames, median number of G<16 stars, density, star-frames, burst-frame fraction, candidates and survivors per class, and the fate of single-frame injections | `ea1ca7512bbfe8c2206492851e35bada8cc8e624c24be142b574e8d2d2e28a5e` |
| `files/veto_cascade.csv` | events removed at each step of the frozen cascade, per class and strip, with all-strip and held-out totals | `8d78c6d2836fdd59b0c7486251c93c2c508df89b9e82de610854e44f64617e15` |
| `files/injection_efficiency.csv` | injection recovery pooled over strips: class, depth or amplitude, duration, T bin, number injected, fraction detected, fraction kept after all vetoes | `b07994ba71194a22ae210558262410197b3515fa71e1349e21eb28912bbb39a7` |
| `files/survivors.csv` | the 10 cascade survivors (7 shallow, 3 long): strip, chunk, frame, time, nearest pixel, depth, z, pixel test, verdict | `6ab529a576dde1e7346d64a018873f2362c1f5d1397db5602fc5e3b92533adbe` |
| `files/shadow_sensitivity.csv` | expected detected shadows per sector if a Planet Nine, Planet Y, Pluto-class or 1,000-km body sat in each strip (the project's geometry and efficiencies) | `87fb2cb258c4964441921d6443e0fb3bef8dc3d049626d28e409af63b275e28c` |
| `files/record_numbers.json` | every derived number of this record: star-frame totals, cascade totals, the limits (blind, all, efficiency-weighted), efficiency ranges, known-occultation outcomes | `42ab50597f06b68221cc3dc95658487d6686696ac3a84073ff0e10ae220e2f49` |
| `files/fig1_vanishing_limit.png` | the figure (drawn for this record) | `9617a73bff568bd914ddedca4da6d1e5995aea0d0f3a15b34d2122a03de49eec` |
| `files/project_files_sha256.csv` | size and SHA-256 of the project files read (notes, the search's code folder, result files; project-relative paths), and md5 for the frozen-cascade modules whose md5 the project logged | `3c9bf7e6eb62242eff1e329bd8bd76c496288e0fb5d30808d6cacfe4f4d2c808` |
| `files/sciscape/agents.json` | the AI agents that did the work, with model and role | `ec837f1299527dcd425a099e52786e76ddf7ec1b0b3f753299eb11dc5078f1f0` |
| `files/code/build_record_files.py` | the script that wrote every file in files/ except agents.json and itself, from the project's result files | `8a02663f4341412ebc10f3784530942ebddb3b383b72109adaa16086e895cc16` |

Column notes:
- Survivors are located by strip, chunk, frame index, spacecraft-clock TJD of mid-exposure (`tjd_sc_mid_*`; BTJD
  differs by the barycentric correction) and the nearest TESS pixel (CCD column and row).
- No Gaia DR3, VSX or SIMBAD value or identifier and no raw SkyBoT table is shipped. Star counts, densities, T bins
  and pixel positions are the project's own values (T is computed from Gaia photometry, section 2). The vetting notes
  say only whether a catalogued variable star lies nearby. Asteroid names and two JPL SB-Ident V magnitudes are kept.
- To re-fetch a survivor's star: take the G < 16 Gaia DR3 source nearest to its pixel through the WCS of the FFI at
  its frame time.
- `strips.csv` has no RA/Dec box for S72 1-3: that strip reused earlier photometry, and the project did not store
  its sky box. Its CCD pixel box is given.
- The project's search code is not shipped: it contains local paths and catalogue identifiers. Its hashes, and those
  of the notes and result files read, are in `project_files_sha256.csv`. That list leaves out the project's 14
  survivor-vetting files, which hold third-party catalogue values.

## 7. Data sources and provenance

- **TESS** calibrated FFIs (sectors 66, 71, 72, 98 and 103), MAST, read from the public cloud copy by byte range in
  November 2026.
- **Gaia DR3** (ESA TAP): G < 16 sources per strip, used for star positions and, through the project's colour
  relation, predicted TESS magnitudes. No Gaia value or identifier is shipped. To re-fetch, query
  `gaiadr3.gaia_source` for `phot_g_mean_mag < 16` inside each strip's RA/Dec box in `files/strips.csv` (for S72 1-3,
  map its pixel box through the FFI WCS), in declination slices, because a single query truncates at 50,000 rows.
- **JPL SB-Ident** (known bodies at every survivor, with TESS as the observer from **JPL Horizons** state vectors),
  **AAVSO VSX** and **SIMBAD** (survivor vetting); **IMCCE SkyBoT** was a secondary known-body check and found
  nothing. All were queried by the project on 2026-11-21. Only asteroid names and two SB-Ident V magnitudes are
  shipped.
- **Project result files** are listed with SHA-256 in `files/project_files_sha256.csv`, with md5 for the
  frozen-cascade modules so they can be compared with the project's md5 log.

## 8. Use of AI

AI agents (Claude Code) did all of the work:
- one project agent built and ran the search, the injections, the survivor inspection and the sensitivity arithmetic;
- an agent of the publishing hub wrote this record, its tables, figure and arithmetic (the held-out-only and
  efficiency-weighted limits) and the prior-art query;
- a second hub agent re-checked the key numbers against the project's files and revised the record;
- the tess project verified the draft, and a hub agent applied its corrections (section 10).

No independent agent checked the search. No person reviewed the analysis or this record. The publishing hub signs and
publishes it under the owner's standing authorization.

## 9. Acknowledgements and third-party sources

- **TESS and MAST** (text as in the hub licence notice): "This paper includes data collected with the TESS mission,
  obtained from the MAST data archive at the Space Telescope Science Institute (STScI). Funding for US Institutions
  for the TESS mission is provided by the NASA Explorer Program. STScI is operated by the Association of Universities
  for Research in Astronomy, Inc., under NASA contract NAS5–26555."
- **Gaia**: "This work has made use of data from the European Space Agency (ESA) mission Gaia
  (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Gaia Collaboration
  2016 (doi:10.1051/0004-6361/201629272) and 2023 (doi:10.1051/0004-6361/202243940). No Gaia value is shipped.
- **JPL SB-Ident and Horizons**: JPL Solar System Dynamics, https://ssd.jpl.nasa.gov (NASA/JPL-Caltech), data
  retrieved on 2026 November 21.
- **SkyBoT (IMCCE)**: "This research has made use of LTE SkyBoT VO tool" (Berthier et al. 2006, ASP Conf. Ser. 351,
  367). Nothing shipped.
- **VSX**: "This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO,
  Cambridge, Massachusetts, USA." Used for vetting only; nothing shipped.
- **SIMBAD**: "This research has made use of the SIMBAD database, operated at CDS, Strasbourg, France." Used for
  vetting only; nothing shipped.
- Provider terms are summarised in the hub licence notice
  sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544. The LICENSE of this record covers the
  text, figure, tables and code made by the project and the hub; third-party data keep their own terms.

## 10. Change log

- 12-13 December 2026, to 00:04 UTC: first draft by a drafting agent of the publishing hub, from the project's notes
  and result files (read only); files written by `files/code/build_record_files.py`, Files table by script.
- 13 December 2026, from 00:05 UTC: checked and revised by a second hub agent before publication, against the
  project's notes, results and code (read only). The strip, cascade, limit, efficiency, survivor and test-1 numbers
  were re-derived and match. Added: the D20 candidate removed only by the flank-flare veto (sections 1.2 and 3, status
  box, abstract); the shallow class described as depth ≥ 3% with no upper cut (classes, figure label, section 4);
  the upper-value caveat on the Pluto-class sensitivity; frame-aligned injections, the 29-34% kept fraction for
  saturated stars and test 1's small gain over catalogue completeness (section 3); the missing S72 1-3 sky box; the
  Soejima zero point; the correct count of left-out vetting files (14, not 6); Schneider 2017 as prior art (also in
  `sci.json`); "star-frames" in the title. The figure was redrawn by the build script (only its label changed; every
  other built file is byte-identical), and the Files table was recomputed by script.
- 13 December 2026: the tess project's own verification applied (not a duplicate). The record now leads with the
  blind limit (2.6e-9 on the 1.17e9 star-frames of the 4 held-out strips); the separate, inconclusive sector-44 test
  (former test 1: its section, numbers, `test1_s44_controls.csv` and check agent) is left out but for one sentence;
  VSX types and the M-dwarf label are removed from `survivors.csv`; T is documented as the project's own Gaia-derived
  value, with re-fetch notes; the positive controls cite record ad0e0c19; figure label, build script,
  `project_files_sha256.csv` and Files table regenerated by script.
