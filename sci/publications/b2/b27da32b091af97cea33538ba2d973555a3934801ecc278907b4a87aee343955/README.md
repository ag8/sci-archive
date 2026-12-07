# SPHEREx saw the LMC nova AT 2026hnf brighten by about 1.2 mag at 1.3 micrometres, starting 9.6 to 12.8 days before discovery (model-dependent): a precursor in two detector arrays (z 11.5 and 6.8)

> **Status.** A detection, with caveats. In public SPHEREx images, the flux at the position of the classical nova
> AT 2026hnf in the Large Magellanic Cloud (LMC) rose well before the eruption. Over days -12 to -4.5 before the
> discovery, the excess is 50 +- 4 uJy in detector D2 (1.1-1.6 um; z 11.5, above all 298 null positions) and
> 108 +- 16 uJy in D1 (0.75-1.1 um; z 6.8, above all 293). In days -8.25 to -4.5 it is 84 +- 6 uJy in D2; at day -6
> the source is about 2.9 times (+1.15 mag) brighter at 1.3 um than in quiescence. An independent check by a separate
> AI agent, with its own photometry (free of catalogue fluxes), partly shared nulls, and rules written after it had
> read the first analysis's results, reproduced both detections and put the excess at the nova.
>
> **Main caveats.** The analysis rules were frozen after the precursor was already known (it was first found by an
> earlier blind rule; section 3). Under its own frozen position criterion the D2 excess formally failed, by 0.1 in
> delta chi-squared. D1 rests on two pointings. Under rule A only D1 passed every test. When neighbours within
> 2 pixels are left free in each exposure (a robustness variant the rules do not count), D2 drops to 35 +- 8 uJy
> (z 4.6) and D1 becomes unconstrained (z 1.1). The counterpart is a strong Gaia DR3 variable, and at earlier epochs
> the flux at its position swings by +-15-23 uJy on month scales, so the onset is less secure than the main
> precursor. The colour of the precursor is not settled. No public optical light curve covers days -14 to -4. A
> sub-arcsecond blend cannot be excluded.
>
> **What the check changed.** The onset interval is day -12.8 to -9.6 (the first write-up quoted -12.8 to -11.3, one
> model only); the claim "first with a known luminosity" is withdrawn; a TESS non-detection before another LMC nova
> does not robustly exclude a similar precursor; the first write-up's warm (about 10,000 K) spectrum rests on the
> weakest detector.
>
> **Pre-registration.** The rules of this analysis (`files/rules_v1.md`) were frozen before any of its nova
> photometry. This record is **not** an outcome of the signed pre-registration
> sci:sha256:15bd7dbd44cbadf433772365cc09cab6a863303f7eb639d7e1d1468b3a3d6358; that pre-registration came later and
> used this analysis as an input (section 7).
>
> **Context.** A frozen-rule SPHEREx census of 28 novae (section 6) found no other precursor. Its one detection is
> AT 2026hnf. The fraction of novae with such a precursor is unconstrained.

Written on 7 December 2026 by an AI agent of the publishing hub's drafting workflow, from the project's own analysis
notes and result files (analysis run on 28 November 2026). No person reviewed it.

## 1. Question

Do novae brighten in the days before they erupt? A nova is a thermonuclear eruption on a white dwarf that takes gas
from a companion star. A few Galactic novae showed a rise before the eruption (section 9), but none outside the Galaxy
and none in the infrared, as far as the project's searches found.

AT 2026hnf (ASASSN-26ch) was discovered by ASAS-SN on 2026-03-28 02:52:48 UTC at g = 13.2. The last ASAS-SN
non-detection was on 2026-03-24 00:14:24 UTC, g > 17.2 (both from the TNS page; TNS position 05:35:42.794
-63:44:05.60). It lies in the LMC, at 49.59 +- 0.09 (stat) +- 0.54 (sys) kpc (Pietrzynski et al. 2019), and in
SPHEREx's deep field near the south ecliptic pole, which SPHEREx samples densely (427 exposures in days -30 to -5 and
114 in days -5 to 0). We ask: does SPHEREx show
an excess at the nova before the eruption, is it at the nova's position, when did it start, and what is its
spectrum? Day 0 is the ASAS-SN discovery, MJD 61127.12.

## 2. Data

- **SPHEREx** Level-2 spectral images from IRSA (0.75-5 um, six detector arrays D1-D6, 6.2" pixels). The analysis
  used 19x19-pixel cut-outs of 10,889 files around the nova and its null positions. Cut-outs of the files behind the
  D1 detection were re-read from IRSA by the check and are pixel-identical. The precursor-window samples listed by an
  earlier check all come from the DR1 deep collection. At AT 2026hnf's position every exposure before day +47 is in
  the DR1 collections (spherex_dr1 and spherex_dr1_deep; the census exposure list), so the analysis of days -60 to +3
  and its references use DR1 only. The census (section 6) also used Quick Release 3 (spherex_qr3 and
  spherex_qr3_deep), in its windows and references for other novae.
- **Catalogues for the scene model** (positions and fluxes of every neighbour): VMC DR6 (VISTA survey of the
  Magellanic Clouds; 14,218 sources), Gaia DR3 (102 more), CatWISE2020 (317 more) and the 2MASS Point Source Catalog
  (3 more): 14,640 sources within 386" of the nova. Gaia DR3 and VMC DR6 have restricted terms: no row or column of
  them is shipped (section 11).
- **Extinction:** E(B-V) = 0.05 +- 0.03, from the Schlafly & Finkbeiner (2011) map at IRSA (0.048) and the OGLE
  red-clump map (Skowron et al. 2021; E(V-I) = 0.063 in the nearest box).
- **TESS** full-frame images (MAST) of two other LMC novae, for a precursor test (sections 4.7, 5).
- **For the census** (section 6): SPHEREx files of 28 novae, with nova lists from public pages (TNS, K. Mukai's list of
  recent Galactic novae, CBAT, ATels, VSX); only identifiers and own values are shipped.

## 3. Methods

**How the precursor was found.** The project's frozen-rule SPHEREx analysis of four Magellanic novae first saw it. That
rule (sha256 in section 11) was frozen at 02:04:59 UTC on 28 November 2026, before any nova flux after day -30 was
computed, so the whole pre-discovery window of AT 2026hnf was blind (the raw nova pixels were on disk for about
8 hours before the rule; no file or log shows they were examined). Its first detection fell at day -8.56. Its check
found that this single-exposure first-detection day depends on the extraction, while window means show the excess
from about day -11. The analysis in this record (hnfdeep) and its check were made afterwards, to test the precursor
as hard as public data allow.

**Photometry A (the main analysis).**
- A neighbour-complete scene: every catalogue source predicted at >= 1 uJy in the band, inside the fit window plus a
  margin, is modelled (about 240 sources at >= 5 uJy per window in D2). Bright and nearby sources get a free spectrum;
  fainter ones a free scale factor with a prior, or a fixed flux. Sources within 3" of the nova are absorbed into the
  target.
- The scene is fitted on up to 500 reference exposures per detector from days < -60. So days -60 to +3 are out of
  sample. Each exposure is then force-fitted at the nova.
- Nulls: 60 random positions 1.5'-5' from the nova, plus 4 offset positions at 15" around each, measured identically
  (300 positions; 2,538,390 null samples).
- Position test: a matched-filter delta-chi-squared map of the window excess on a +-15" grid with 0.5" steps.

**The frozen rule (`files/rules_v1.md`, `files/rules_v1_numbers.json`).** The rule text was written at 13:39:14 UTC on
28 November 2026 (progress-log stamp), when only null positions had been measured. The null-derived thresholds were
frozen at 14:12:44 UTC from null positions only. The nova photometry ran at 14:12:56-14:16:03 UTC. The rules govern
only what this new photometry may claim; the precursor itself was already known. In brief:
- R1, per detector, window WA (days -12 to -4.5): detected if the nova's window z exceeds every null and z / sW >= 4
  (sW = robust spread of null window z); at the nova if the map peak is within 2.5" and delta chi-squared at the nova
  is within 6.0 of the map maximum. Verdicts: SHOWN, SHOWN ELSEWHERE / NOT AT NOVA, MARGINAL, ABSENT, no data.
- R2: the spectrum of the excess in wavelength bins; power-law and blackbody fits (descriptive). R2 declares
  profile intervals and a 1,000-draw bootstrap; the verdict script ran 300 draws for WA and WB. The declared-window
  intervals quoted in section 4.4 are the profile intervals.
- R3: the D2 time profile, days -30 to -4.5: flat (M0), linear ramp (M1), ramp plus plateau (M2), compared by BIC;
  onset from a bootstrap of 1,000 draws. R3 does not say which model gives the onset when the two cannot be
  distinguished. The verdict script (edited after the photometry) used M2 for R4; the first write-up quoted M1 for
  the onset; this record quotes both (section 4.3).
- R4: the ASAS-SN limit g > 17.2 at day -4.11.
- R5, R6: TESS and SPHEREx tests of other Magellanic novae.

One process blemish, found by the check: the script that turns the photometry into the R1-R4 verdicts was last edited
at 14:28:06 UTC, after the nova photometry existed. The check compared its logic line by line with the rules and found
it implemented as declared.

**Photometry B (the check).** A separate AI agent built its own photometry. Its sky is free point sources on a 2"
grid out to 40", plus stars of 300 uJy or more at their catalogue positions (fluxes free). It uses narrow-wavelength
references from the same days < -60, its own regrouping of the same SPHEREx files, and nulls at the same 60 random
positions as A plus 8 new positions 25" from the nova. Its rules (`files/rules_check_v1.md`) were written at
15:25:20 UTC, after the agent had read A's nova results, including A's D2 position failure. They govern only B's own
photometry, which had not yet been run at the nova. For D2, B's reference point (the bright-phase peak) is the TNS
position. Its null thresholds were frozen at 17:18:54 UTC and its nova photometry ran at 17:18:59-17:29:38 UTC. Two
errata to its method came from null data only, before the nova fit.

## 4. Results

### 4.1 Detection, detector by detector (window WA, days -12 to -4.5)

| detector | photometry A: excess (uJy), z, nulls >= nova | rule A verdict | photometry B: excess (uJy), z, nulls >= nova | rule B verdict |
|---|---|---|---|---|
| D1, 0.75-1.1 um | 108 +- 16 (5 samples), z 6.8, 0 of 293 | SHOWN | 111 +- 16, z 6.8, 0 of 67 | REPRODUCED |
| D2, 1.1-1.6 um | 50.3 +- 4.4 (122), z 11.5, 0 of 298 | SHOWN ELSEWHERE / NOT AT NOVA (by 0.1; section 4.2) | 52.4 +- 2.9, z 18.0, 0 of 68 | REPRODUCED, AT NOVA |
| D4, 2.4-3.8 um | 11.5 +- 11.7 (4), z 1.0 | ABSENT; 95 % upper limit 35 uJy | 16.4 +- 12.2, z 1.3 | absent |
| D5, 3.8-4.4 um | 17.2 +- 7.0 (106), z 2.4, 10 of 300 | MARGINAL | 14.7 +- 5.7, z 2.6, 1 of 68 | WEAK |
| D3, D6 | no exposure between day -19.7 and +3 | no data | not run | |

- Second half of the window (WA2, days -8.25 to -4.5): D2 83.8 +- 5.7 uJy (A) and 85.5 +- 4.7 (B); D1 131 +- 18 (A)
  and 137 +- 19 (B); D5 35.1 +- 9.8 (A) and 30.3 +- 9.0 (B).
- Over days -60 to -12 the nova is flat (earlier month-scale swings: section 6): D2 over days -60 to -30 is
  -0.2 +- 4.1 uJy (A) and 1.0 +- 2.4 (B); over days -30 to -12, 1.3 +- 3.7 (A) and 4.2 +- 2.0 (B; 1.9 sW, a pass
  under the check's time-null criterion).
- The D2 and D5 null maxima (z 8.5 and 35.6 in A) come from real variable stars at a few random positions; they are
  kept as declared nulls.
- Robustness (not counted): with every neighbour within 2 pixels also left free in each exposure, D2 over WA becomes
  35 +- 8 uJy (z 4.6) and over WA2 55 +- 12 uJy (instead of 84 +- 6); D1 becomes unconstrained (z 1.1, its error
  grows 8 times with 5 samples); D5 is unchanged. Both photometries assume static neighbours.
- D1 rests on two pointings (B): day -7.95, 125 +- 21 uJy (3 exposures, z 5.8), and day -6.73, 177 +- 38 uJy
  (1 exposure, z 4.6). The exposure at day -10.86 reads 28 +- 33 uJy. Each of the two pointings is significant on its
  own, but D1 has no time profile.

### 4.2 Position

- **D2, photometry A:** the map peaks at (+0.5", +0.5") from the TNS position, 0.53" from the Gaia DR3 counterpart.
  Delta chi-squared at the map maximum is 392.0, at the TNS position 385.9: a gap of 6.1 against the 6.0 allowed,
  so the test fails by 0.1. So under the letter of the rule D2 is "shown elsewhere / not at nova". With the
  chi-squared scaled by the null-calibrated variance (s1 squared = 1.22), the gap is 5.0 and the test would pass;
  this is a reported deviation, not a pass. The bright-phase peaks of the nova itself scatter by 0.5-1" between
  detectors.
- **D2, photometry B:** peak (+0.5", 0); delta chi-squared 382.7 at the peak against 381.7 at the nova's own
  bright-phase peak, which is the TNS position; 100 % of 500 bootstraps within 1.5". AT NOVA in both WA and WA2.
  The check reads the 0.1 failure as a grid and reference-point effect.
- Every catalogued neighbour within 5" is strongly excluded as the D2 source (the check, on the maps of photometry A:
  delta chi-squared deficits 77 to 279).
  An uncatalogued source within about 1" of the counterpart cannot be excluded at SPHEREx resolution.
- **D1:** at the nova in both photometries (A: peak (+0.5", +0.5"), 100 % of bootstraps within 2.5").
- **D5:** not testable under the 16 delta-chi-squared floor. Where it is visible (WA2), it peaks at the nova; an
  earlier check had placed a D5 excess 6-8" to the south-east, and neither A nor B reproduces that.

### 4.3 Onset and time profile (D2, days -30 to -4.5)

| model | photometry A (352 samples) | photometry B (351 samples, post hoc) |
|---|---|---|
| M1, ramp: onset (2.5-97.5 % bootstrap) | day -11.9 (-12.8 to -11.3); slope 15.8 uJy per day | -11.9 (-12.8 to -11.3) |
| M2, ramp + plateau: onset (2.5-97.5 %) | day -11.1 (-12.0 to -9.6; 200 bootstrap draws, not the 1,000 R3 declares); plateau 89 uJy from day -7.5 | -11.1 (-12.0 to -9.6; 200 draws); plateau from -7.6 |
| BIC(M1) - BIC(M2) | 2.3: not distinguishable | 3.9: not distinguishable |
| BIC(M0) - BIC(M1) | 331; 0 of 296 nulls reach it (null maximum 45.7) | 312 |

- **Corrected onset: day -12.8 to -9.6.** The first write-up quoted M1 alone (-12.8 to -11.3); BIC slightly prefers
  M2, so the honest interval spans both models. Its late end rests on M2's 200-draw bootstrap.
- The census check (section 6) found month-scale swings of +-15-23 uJy at this position in earlier data. The early
  part of the ramp is only 1.3-2 times that, so the onset interval is less secure than the precursor itself. In
  photometry A, the first half of the window (days -12 to -8.25: D2 30 +- 5 uJy, z 6.1) is reached by 1 of 296 null
  positions (`files/hnf_windows.csv`).
- The main rise begins between day -4.5 (D2 99 uJy) and day -3.7 (149 uJy). So the precursor leads the main rise by
  about 5 to 9 days.
- An earlier check had an onset near day -14.4 with a different reference construction; the out-of-sample scene of A
  gives a flat baseline (D2 0.7 +- 3.6 uJy over days -60 to -12).

### 4.4 Size and spectrum

- **Size.** The quiescent level of the SPHEREx scene at the nova is 47 +- 3 uJy at 1.28 um. At day -6 the precursor
  is a brightening by a factor of about 2.9 at 1.3 um (+1.15 mag). The radiated energy over about 8 days is about
  3e41 erg (1.6e41 to 1.9e42) if the blackbody fit below is used.
- **As declared** (window WA, R2): power law F_nu ~ lambda^alpha with alpha = -2.29 (68 %: -2.82 to -1.77); the
  blackbody runs to the 100,000 K edge of the grid. These bins mix epochs of a rising source (the reddest D2 bin
  averages day -10.4), which biases the fit steep. In WA2 alone: alpha -1.35 (-1.67 to -1.08).
- **Post hoc, time-normalised to day -6:** power law alpha -1.26 (68 %: -1.56 to -1.02; chi-squared 5.3 for 6 degrees
  of freedom); blackbody 9.5 kK (6.6-18.9 kK), 4.2 solar radii, 130 solar luminosities (60-705) at 49.59 kpc; a pure
  Rayleigh-Jeans tail (alpha = -2) gives chi-squared 10.2 for 7.
- **Same-exposure colours** (simultaneous by construction; post hoc in A, declared descriptive in B), WA2:

  | ratio | photometry A | photometry B | Rayleigh-Jeans value |
  |---|---|---|---|
  | D5/D2 | 0.38 +- 0.11 (39 pairs) | 0.34 +- 0.10 (40 pairs; 2.3 sigma above Rayleigh-Jeans) | 0.10 |
  | D4/D1 | 0.06 +- 0.09 (3 pairs) | 0.09 +- 0.07 (3 pairs) | 0.09 |

  The two colours disagree at about 2 sigma: steep between 0.96 and 3.2 um, flat between 1.26 and 4.0 um. **So the
  first write-up's reading (warm, not Rayleigh-Jeans: about 9.5 kK and 130 solar luminosities, at about the
  temperature of the quiescent star) is one fit to an internally inconsistent spectrum, and its flat part rests on
  D5, which no rule detects.** Emission lines (Pa-delta in D1, Br-alpha in D5) or two components are possible; they
  were not tested.

### 4.5 The ASAS-SN limit g > 17.2 (day -4.11)

- As declared (R4): the WA power law predicts g = 16.64; matching the limit needs alpha >= -1.71, which costs
  delta chi-squared 1.24 (about 1.1 sigma). Verdict: "consistent", not "tension".
- Check (B): D2 is 91.7 +- 6.2 uJy within +-0.5 day of the ASAS-SN epoch. A pure Rayleigh-Jeans tail at that flux
  gives g = 16.90, brighter than the limit (568 uJy of precursor light in g against 415 uJy allowed); the limit needs
  alpha >= -1.68. So a hot Rayleigh-Jeans precursor (for example, a near-Eddington source) is disfavoured (post hoc)
  by about a factor 1.4 in flux, about 2-3 sigma with the limit's own uncertainty. The flatter fits pass.
- At its central value, the D1-to-D2 slope alone (alpha about -2, from the check) would exceed the limit if extended
  to g. So either the spectrum turns over between 1 um and g, or D1 holds line emission, or that slope is flatter
  than its central value (the census check: not a contradiction at more than 1 sigma). No single power law at the
  central values fits D1, D2 and the g limit together.

### 4.6 The quiescent counterpart

- Gaia DR3 4757092686006551552 lies 0.30" from the TNS position, at G 19.46, with a proper motion like the LMC's and
  RUWE 1.045. With VMC near-infrared photometry it fits a blackbody of about 9.1 kK and 44 solar luminosities; the
  SPHEREx scene gives 9.3 kK and 65 solar luminosities over D1-D5 (from the analysis notes; the fit in
  `files/hnf_key_numbers.json`, 9.7 kK and 71 solar luminosities, also includes D6, whose quiescent level is
  unreliable). M_G = +0.85. That is far brighter than a typical quiescent nova (M_V +3 to +5), like a late-B or A star
  or a very bright accretion disc. A Gaia star at least this bright within 0.5" has a chance probability (post hoc)
  of 0.2 % here (0.03 % for blue stars).
- VMC classifies the counterpart as extended (Cl = 1, galaxy probability 0.99), so a blend below an arcsecond cannot
  be excluded.
- In Gaia DR3 it has a large flux scatter for its brightness: a scatter proxy of 0.305, against a median of 0.055 for
  889 stars at G 19.2-19.7 within 10' (an addendum of 1 December 2026, not re-measured here and not checked
  independently; the pre-registration of section 7 states the same proxy).
- As of 28 November 2026, the HEASARC master tables of Swift, XMM-Newton, NICER, NuSTAR and Chandra list no X-ray or
  UV pointed exposure within 0.4 deg (only 6 Swift pointings with 0 s of XRT and UVOT exposure); survey data were not
  checked.

### 4.7 Other Magellanic novae and TESS

- SPHEREx gives no useful test for the other Magellanic novae: AT 2025xvc has 1 D2 sample in its last 7 days,
  AT 2026fbz none after day -54, AT 2026oyp none after day -29.5, and AT 2026aina none after day -19.9.
- TESS, LMCN 2020-11a (sector 31): the first write-up said it excludes an AT 2026hnf-like precursor (3-sigma limit
  107 uJy against about 150 uJy expected). **The check found this not robust** (section 5). Its reading: "TESS S31
  excludes an equal-flux precursor with a ~7-d plateau; a 3-5-d plateau as in AT 2026hnf is not excluded." For
  AT 2025xvc (sector 96), TESS is not constraining.

## 5. Controls and checks

**The adversarial check** (photometry B; a separate AI agent, 28 November 2026, 14:54-18:10 UTC). Verdict: "The core
claim holds: AT 2026hnf brightened at its own position about 11 days before discovery, and this precursor is seen in D2
and D1." It verified the rule-before-data order from file times and sha256 values (all match the logged values). It
re-read the five D1 files (and one D4 file) behind the D1 detection from IRSA (pixels identical). It found these
problems, most serious first, and this record uses its corrected claims:

1. **TESS / LMCN 2020-11a.** The claimed 3-5.6-sigma exclusion uses a sigma from only 4 null apertures (95 % range
   1.25-6.0 e-/s, so the exclusion is anywhere from about 1.5 to 7 sigma), and a template with a 7-day full-amplitude
   plateau, twice AT 2026hnf's own (about 3.4 days after a 4-day ramp). With 3-day and 5-day templates the 3-sigma
   limits are 152-178 and 195-223 uJy, not below the 150 uJy expected. It also assumes the same absolute flux from a
   counterpart that is unusually luminous, and an unverified TESS AB offset. **Changed:** not an exclusion.
2. **"Warm, not Rayleigh-Jeans"** rests on D5, which no rule detects; the simultaneous D4/D1 colour is
   Rayleigh-Jeans-like. **Changed:** the colour is stated as unsettled (section 4.4); the ASAS-SN limit remains an
   independent argument against a hot Rayleigh-Jeans tail.
3. **Novelty wording.** "The first with a known luminosity" is wrong (T Pyx's 2011 rise has one, and V1500 Cyg's
   distance is known). Two related works were not cited: AT 2019qyl in NGC 300 and the OGLE atlas of Magellanic Cloud
   novae. **Changed:** section 9.
4. **Onset precision.** The headline quoted one model. **Changed:** day -12.8 to -9.6 (section 4.3).
5. **D1 rests on two pointings.** Real in both photometries; no D1 time profile.
6. **Minor:** the verdict script was edited after the nova photometry (logic matches the rules); the D2 position
   "failure" is a grid and reference-point effect; VMC flags the counterpart as extended.

**Other controls.** Nova window means over days -60 to -12 are flat in both photometries (section 4.1). Variable
stars at null positions reach window z 8.5 (WA) and 10.5 (days -30 to -12) in D2, so the strongest discriminant is
the time profile: no null position reaches the nova's D2 time-profile statistic (0 of 296). The same pipeline finds
no precursor in its census of other novae (section 6).

## 6. Context: a SPHEREx census of nova precursors (novapre_spx)

A separate frozen-rule analysis on the same day asked how common such precursors are.

- **Sample.** 28 classical novae (21 Galactic, 6 LMC, 1 SMC; one LMC object unconfirmed) discovered between 2025-05-01
  and the last public SPHEREx exposure (2026-10-19), or later with days -60 to -18 still covered (AT 2026aina).
  Novae in M31, M33 and other galaxies were left out: a precursor like AT 2026hnf's would be about 100 times below one
  SPHEREx sample's error there.
- **Coverage.** 18 of the 28 have SPHEREx samples (D1-D3) in days -60 to 0; 8 have any sample in window N1, the
  8 days before t_end (the last published faint epoch, or 3 days before the first eruption detection when no faint
  epoch lies within 12 days of it; for AT 2026hnf, days -12.1 to -4.1). Only AT 2026hnf has dense coverage there
  (173 samples); the other 7 have 3 to 34. SPHEREx visits most of the sky for about 2 weeks every 6 months; only the
  regions near the ecliptic poles, such as the LMC, are sampled densely.
- **Frozen rule** (declared at 14:13:05 UTC on 28 November 2026, from random positions only; sha256 in section 11):
  a window statistic Q normalised at random positions in each field; detection if Q >= 5, both time halves have
  Q >= 2 and the window has at least 6 samples (1 of 1,088 random unit-windows meets this; 0.02 false detections
  expected over the 23 nova windows tested).
- **Result.** One detection: AT 2026hnf, window N1, Q = 12.0 (excess 60.0 +- 2.8 uJy). Its check, with its own
  photometry of 7,582 freshly read files, found 57.4 +- 3.6 uJy, Q 11.2. No other nova window passes; the largest other
  Q is 3.98 (PRIME26ahygn, whose window already holds the eruption).
- **The positive control failed one frozen step.** The frozen classification labelled AT 2026hnf's detection
  "variable counterpart", because one 30-day reference block about 180 days before discovery (2025-09-24 to 10-24)
  deviates by +15.8 +- 1.5 uJy. Post hoc, the census judged that step too strict, because the 60 uJy window excess is
  about 4 times the block deviation (post hoc Q_var 7.8); its check agreed. That check measured the same block
  (+15.4 +- 2.0 uJy) and another at -20.1 +- 2.7 uJy (2025-06-23 to 07-23). So the flux at the position swings by
  +-15-23 uJy on month scales in both census photometries, from progenitor variability or roll-dependent neighbour
  systematics (untested). The early ramp (days -12.1 to -8.6, 27-29 uJy) is only 1.3-2 times that swing, so the
  onset is less secure than the main precursor (days -8.6 to -4.1, 82-91 uJy). The relabelling changes no census
  number, because no other nova was detected.
- **Sensitivity.** By the frozen verdicts, a precursor like AT 2026hnf's was within reach only for AT 2026hnf itself.
  Post hoc absolute-flux checks exclude it for V572 Vel, and (as the census first said) marginally for
  PNV J06302516-6955014. The check found the second fragile (it comes from a negative offset and four untested
  assumptions, including LMC membership): "not constrained" is the honest summary.
- **Answer: the fraction is unconstrained.** With AT 2026hnf left out (it is why the search was made), at most 2 novae
  were clearly within reach and none showed a precursor: below about 78 % at 95 % confidence, which is no constraint;
  without the fragile case only one nova remains, which constrains nothing. The check agreed that "unconstrained"
  is the right answer.
- **Corrections from its check:** the +15.8 uJy reference block recurs in the check's photometry, and the position
  swings on month scales, which makes the onset less secure (previous point); 173 (not 174) samples and 3-34 (not
  3-26) for the other novae; 23 (not 17) extragalactic TNS novae left out; V2104 Aql E(B-V) is 2.45 +- 0.18 in the
  ATel (not 2.18; that nova was untested); the "excess is centred" post hoc test had no power (the centring rests on
  the independent position fits of section 4.2); the "blue" colour from 3-4 D1 samples is weak; the AT 2026hnf
  numbers reuse the same photometry method and image cut-outs as the analysis that first found the precursor, so
  they are not fully independent; the
  rule's list of what was known beforehand left out that earlier analyses had already measured SPHEREx photometry of
  these novae (low impact: every calibration choice came from random positions, and all other results are nulls).
- **Literature context** (not measured here): GOTO saw the 2025 Galactic nova V462 Lup already about 1.2 mag above
  quiescence about 3 weeks before its eruption, rising only 0.24 mag more (ATel 17237, as read by the check).

`files/novapre_census.csv` gives the per-nova coverage, test statistics and verdicts.

## 7. Relation to the pre-registration sci:sha256:15bd7dbd44cbadf433772365cc09cab6a863303f7eb639d7e1d1468b3a3d6358

**This result is not an outcome of that pre-registration.**

- The pre-registration ("Signed before Gaia DR4", published on Sciscape on 2 December 2026) makes predictions about
  Gaia DR4 epoch photometry of nova progenitors. The analysis in this record was done on 28 November 2026, four days
  earlier, and uses no Gaia DR4 data.
- The pre-registration used this analysis as an input. Its section 3 summarises it as the project's own analysis, not
  yet published, and its precursor shapes M1 and M2 (onsets at days -11.9 and -11.1, plateau from day -7.5, peak
  1.25 mag) come from the time-profile fits of section 4.3. It already quoted the corrected onset interval (day -12.8
  to -9.6) and the caveats of section 5. This record is the standalone write-up that it announced.
- Its predictions that name AT 2026hnf concern Gaia DR4: P12a and P12b (the counterpart stays strongly variable in
  DR4), P11 (a periodic signal from the project's pipeline) and P1 (a sampling check that includes it). This record
  tests none of them and reports no outcome of them.
- Nothing in this record contradicts the pre-registration's section 3 except a rounding: it quotes the check's D2 z
  as 18.1, and the check's file gives 18.05 (18.0 here). Its H_var already states that the counterpart is strongly
  variable in Gaia DR3 (section 4.6).

## 8. Limitations

1. **Rules after discovery.** The rules of this analysis and of its check were frozen before their own nova
   photometry, but after the precursor was known. Only the first, blind detection (section 3) was made without
   knowledge of it.
2. **Position.** Under its own declared criterion, D2 in photometry A formally fails by 0.1; the pass rests on the
   variance-scaled reading and on photometry B.
3. **Few D1 data.** D1 has 5 exposures in the window; two pointings carry the signal; and D1 becomes unconstrained
   (z 1.1) when neighbours within 2 pixels are left free per exposure. Both photometries assume static neighbours.
4. **D5 is marginal or weak** under both rules; D3 and D6 have no data; D4 gives only an upper limit.
5. **Colour unsettled** (section 4.4); the blackbody temperature and luminosity rest on a post hoc time normalisation.
6. **Blend.** A source within about 1" of the counterpart cannot be excluded; VMC classifies the counterpart as
   extended (Cl = 1, galaxy probability 0.99).
7. **No optical light curve.** No public light curve covers days -14 to -4. ATLAS and ASAS-SN forced photometry,
   BlackGEM/MeerLICHT and MASTER need an account or a collaboration and were not used. A forced g-band light curve
   over days -14 to -4 would test the colour directly.
8. **Scene model.** The fluxes of faint neighbours rest partly on catalogue-SED priors; the quiescent level includes the
   sources absorbed within 3" (a VMC source at 2.72" contributes about 9-10 uJy in D1 and D2).
9. **One object.** The census cannot say how common such precursors are (section 6).
10. **Onset.** The interval day -12.8 to -9.6 comes from photometries A and B, whose D2 window means before day -12
    are flat (A: -0.2 +- 4.1 and 1.3 +- 3.7 uJy). The census check found month-scale swings of +-15-23 uJy at this
    position in other photometries and earlier data, so the early part of the ramp is less secure than the plateau.
    The late end of the interval rests on a 200-draw bootstrap (R3 declares 1,000).
11. **Variable counterpart.** The counterpart varies (Gaia DR3; SPHEREx month-scale swings of +-15-23 uJy). With one
    object, a chance coincidence of the eruption with an unrelated brightening of the counterpart cannot be excluded.
12. **Amplitude.** With neighbours freed per exposure, D2 over days -8.25 to -4.5 is 55 +- 12 uJy instead of 84 +- 6,
    so the 1.2-mag figure assumes static neighbours.

## 9. What is new and what is not

- **Known before.**
  - Pre-eruption rises of Galactic novae: T Pyx in 2011 rose by 1.1 mag in V from day -18 and faded back towards
    quiescence by day -4, before the eruption (Schaefer et al. 2013); V1500 Cyg (about +7 mag in the weeks before its
    1975 eruption) and V533 Her (a slow rise over about 550 days; Collazzi et al. 2009, 2 of 22 eruptions with a
    significant rise); T CrB (years). In 2025 GOTO saw V462 Lup already about 1.2 mag above quiescence about 3 weeks
    before its eruption (ATel 17237).
  - Slow rises of novae themselves: the eruption rises for about two months (V1405 Cas, arXiv:2111.02463) to about
    133-180 days (PGIR22akgylf, arXiv:2606.12532; Gaia22alz, arXiv:2304.04306). Gaia22alz was 3-4 mag above
    quiescence in its first 50 days; its authors read its early spectra as reprocessed early X-ray/UV flash.
  - Millinovae: 29 stars towards the Magellanic Clouds with long, symmetric outbursts about 1000 times fainter than
    novae, weeks to months long, with no nova eruption (arXiv:2409.17338, 2503.10019).
  - SPHEREx already detected the Galactic nova V572 Vel in eruption before its discovery (ATel 17601).
  - The OGLE atlas of Magellanic Cloud novae (Mroz et al. 2016): 20 eruptions in 16 years of OGLE data. Its text was
    not read, so any pre-eruption behaviour in it was not checked.
  - A Sciscape record found no precursor alert in public ZTF alerts in the last 30 days before 22 Galactic novae (as
    summarised in the pre-registration of section 7; not re-read here).
  - AT 2019qyl in NGC 300 had an infrared-variable progenitor in pre-eruption Spitzer data and an earlier UV-bright
    outburst in 2014, years before; the check, which read its abstract but not its full text, found no weeks-long rise
    before the 2019 eruption reported.
- **New, within the searches made.** No earlier weeks-long pre-eruption rise of an extragalactic nova, distinct from
  a nova's own slow rise to maximum, and none measured in the infrared, turned up in the project's searches (arXiv
  metadata and NASA ADS, 28 November 2026; the full texts of Collazzi et al. 2009 and Schaefer et al. 2013 were read).
  This is conditional on the OGLE atlas of Magellanic novae, whose text was not read. ADS full text had only the three
  TNS reports for AT 2026hnf. A search of local arXiv metadata on 7 December 2026 (entries to 4 December 2026) found no
  paper that names AT 2026hnf. An unpublished or unindexed result is possible.
- **Earlier public description.** The precursor was first described publicly on the project's update page on
  28 November 2026 and summarised in the pre-registration of section 7 (2 December 2026); this record is its full
  write-up.
- **Withdrawn.** "The first with a known distance and luminosity": T Pyx's rise has a known luminosity.
- **The amplitude and lead time match T Pyx, and V462 Lup in 2025 was about 1.2 mag above quiescence about 3 weeks
  before its eruption** (the census concluded that AT 2026hnf's behaviour is not unique in kind). Unlike T Pyx, this
  precursor did not fade before the eruption. AT 2026hnf is a fast nova (D2 falls from 12.9 to 6.0 mJy in 2.3 days),
  so its runaway's own pre-optical phase should last hours; a precursor that leads by about a week at about 0.3 % of
  the Eddington luminosity (if the warm fit of section 4.4 holds) looks more like an accretion event than the runaway
  itself. The early X-ray/UV-flash reading proposed for Gaia22alz is the main alternative. This is the analysing
  agent's interpretation, not a tested claim.

## 10. Files

All files in `files/` are own computed values or own text. The sha256 values were computed by script.

| file | what it is | sha256 |
|---|---|---|
| `LICENSE` | SCI baseline licence (exact copy of the hub's baseline file) | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
| `sci.json` | record metadata | `8b12b40a79af7fcb7a249e402816e1fd437903ef6d0fad47ac6f944f9bef9456` |
| `files/fig_hnf_precursor.png` | figure: daily light curves before the main rise (a) and window z against nulls (b) | `55a85fd6453e4f05ecf9547141083daa1cde43f95628f7d0897e6c0015125c70` |
| `files/hnf_windows.csv` | window means at the nova, photometries A and B, with null statistics and verdicts | `ae71d3caa7672fb344806cb3ecde06e7107b9a35f64f941583e39683d96e8553` |
| `files/hnf_daily_A.csv` | photometry A, one-day means, six detectors, days -60 to +3 (copy of results/hnfdeep/hnf/nova_daily.csv) | `7e230eeebbfb69e288bc29d9d8990187c5227b3f2dac393b62ce65b2c9b52cf3` |
| `files/hnf_daily_B.csv` | photometry B, one-day means (copy of results/hnfdeep_check/hnf/nova_daily.csv) | `b7fe2c4a5143ee6e3a4cab8d9f14d110f81b4eccd272e606857d625ba5647920` |
| `files/hnf_null_daily_band_A.csv` | photometry A, one-day null percentiles (copy of results/hnfdeep/hnf/null_daily_band.csv) | `481623535ae807eb16d487e3bb923f04583d02090eb531dcac5e51601469173d` |
| `files/hnf_spectrum.csv` | binned excess spectrum: declared WA and WA2, post hoc time-normalised | `e0a66973a11763d4ed8da9c9bc3c582885c0366f5a6a6c5128719a00b3b3e150` |
| `files/hnf_key_numbers.json` | verdicts, positions, fits, colours, onset bootstraps (own values) | `de73e8e9831465044101b9894d1b7896e7f9ca7818d7a6723f742de6cd14a922` |
| `files/novapre_census.csv` | the SPHEREx nova-precursor census, per nova (identifiers and own values) | `9c8f0002bff8cb6a71fad49a2ee57c4a3e24f0bbebdb559559e604de2a57673d` |
| `files/rules_v1.md` | frozen rules of photometry A (copy of results/hnfdeep/rules_v1.md) | `5ef2b3aeda6ed66fcd0b4755fa3cd9a35e08560a0118bcb22e962ac71efdb4a9` |
| `files/rules_v1_numbers.json` | frozen null-derived thresholds of photometry A (copy of results/hnfdeep/rules_v1_numbers.json) | `9c585e531ab062c39aac505bad93bed93be089ea5db501ef92df6ceed32d67bc` |
| `files/rules_check_v1.md` | frozen rules of photometry B (copy of results/hnfdeep_check/rules_check_v1.md) | `44837c076fb142d95e15908f2e23a4ad1d0dddfae42227d118336c3d6e275b8a` |
| `files/code/make_record_files.py` | script that built the derived tables and the figure | `dc28ec5d788b75bbb979ac9cbd83a2de8416619e24b9fc6f453412227de644fd` |

Column notes:
- Photometry A is the main analysis; photometry B is the independent check. Days are from the ASAS-SN discovery
  (MJD 61127.12). Fluxes are in microjansky (uJy) and are the excess over the quiescent scene.
- `hnf_windows.csv`: `z_over_sW` is the window z divided by the robust spread of the null window z; `null_N`,
  `null_max_z` and `n_null_ge_nova` describe the null positions; `ul95_uJy` is the 95 % upper limit;
  `rule_verdict` is the frozen-rule verdict (A: R1 for window WA; B: C1-C3 and the C6 time nulls).
- `hnf_daily_A.csv` (columns `day`, `n`, `mean`, `err`, `day_mean`, `det`): one-day means for all six detectors,
  days -60 to +3; `day` is the bin centre. `hnf_daily_B.csv`: the check's one-day means (`det`, `day`, `n`, `mean`,
  `err`). `hnf_null_daily_band_A.csv`: for D1, D2, D4 and D5 (D2, D5: days -29.5 to +2.5; D1, D4: -17.5 to -0.5),
  the 2.5, 50 and 97.5 percentiles (uJy) and the maximum z of the one-day means at the null positions (`n` of them
  per day).
- `hnf_spectrum.csv`: the binned excess spectrum: window WA and WA2 as declared, and the post hoc time-normalised
  bins (scaled to day -6 with the M2 profile).
- `hnf_key_numbers.json`: the verdicts, position maps, fits, colours and onset bootstraps behind the text, from the
  project's result files; catalogue magnitudes are left out. `A_R2_spectrum_fits.progenitor_scene_fit` is the
  declared-code fit to all 32 quiescent-scene nodes, including the unreliable D6 nodes (9.7 kK, 71 solar
  luminosities, chi-squared 201 for 30 degrees of freedom); the 9.3 kK and 65 solar luminosities of section 4.6 are
  the D1-D5 fit of the project's notes, not in a shipped file. `A_R3_time_profile.boot_t1_M2_200` is the 200-draw
  M2 onset bootstrap.
- `novapre_census.csv`: for each nova, the D1-D3 sample counts in windows N1, N2 and N3, the tested windows, the
  number of samples `n` and statistic `Q` of each tested window with its reference pool (A pre-eruption, B same
  pass, C late time), `a50` (the precursor amplitude, in units of AT 2026hnf's at the LMC, recovered in 50 % of
  injections; 0.5 is the lowest value tried, inf means not recovered at 64), the frozen verdict and the post hoc
  absolute-flux verdict, and `posthoc_check_reading`, the census check's reading of that post hoc verdict (given
  for V572 Vel and PNV J06302516-6955014 only). Names are written as in the project's files. For
  PNV J06302516-6955014 read section 6: its "excluded" is fragile.
- `rules_v1.md`, `rules_v1_numbers.json` and `rules_check_v1.md` are byte-identical copies of the frozen rule files.
  The paths they mention (`code/...`, `results/...`, `notes/...`) are inside the project and are not shipped.
  "pids" in `rules_check_v1.md` are position identifiers (1 is the nova), not process numbers.
- `code/make_record_files.py` built the derived tables and the figure from the project's result files (it takes the
  project folder and the output folder as arguments). It was written for this record and contains no local path.
  Re-run on 7 December 2026 after adding the `posthoc_check_reading` column, it reproduced every other shipped file
  byte for byte.

## 11. Data sources and provenance

**Project files read for this record** (sha256 computed by script; paths are relative to the project's folder; the
six byte-identical copies in section 10 have the same sha256 as their sources):

| file | what it is | sha256 |
|---|---|---|
| `results/mcnovae/rule.json` | the earlier blind rule under which the precursor was first detected (frozen 02:04:59 UTC, 28 Nov 2026) | `449de993f39e6f87327ee83c4806e408e97d6aaf9fbb18d15287936e656ba607` |
| `results/hnfdeep/rules_v1.md` | rules of photometry A (shipped) | `5ef2b3aeda6ed66fcd0b4755fa3cd9a35e08560a0118bcb22e962ac71efdb4a9` |
| `results/hnfdeep/rules_v1_numbers.json` | null thresholds of photometry A (shipped) | `9c585e531ab062c39aac505bad93bed93be089ea5db501ef92df6ceed32d67bc` |
| `results/hnfdeep/rules_v1_numbers_nullwindows.parquet` | null window values behind the thresholds (not shipped) | `b88c08dab21be6e74d1810ed2e7cba58398c1a38ef1784a50212edb5b1ff929e` |
| `results/hnfdeep/rules_v1_numbers_r3null.csv` | null time-profile values behind the thresholds (not shipped) | `83515e7e3cd4d82420a9c5af95c8952cbb374cf7181bb4a559910ce2461d531c` |
| `results/hnfdeep/hnf/ana_nova.json` | verdicts R1-R4 of photometry A | `f4e459080e29b5e3520346f248328ffa4f557873e5dcf88dda5eae2b214bd904` |
| `results/hnfdeep/hnf/posthoc.json` | post hoc fits, colours and positions of photometry A | `e66a854734ded039cbc933eb139913ccacdde1d2b0dc69a210e8a0f2587d232b` |
| `results/hnfdeep/hnf/nova_windows.csv` | window means of photometry A | `85bd3e5fa244d47f2752e2bf9d10f28210e3ae69a57106b711a17424fd71612c` |
| `results/hnfdeep/hnf/nova_daily.csv` | one-day means of photometry A (shipped as `files/hnf_daily_A.csv`) | `7e230eeebbfb69e288bc29d9d8990187c5227b3f2dac393b62ce65b2c9b52cf3` |
| `results/hnfdeep/hnf/null_daily_band.csv` | one-day null percentiles of photometry A (shipped as `files/hnf_null_daily_band_A.csv`) | `481623535ae807eb16d487e3bb923f04583d02090eb531dcac5e51601469173d` |
| `results/hnfdeep_check/rules_check_v1.md` | rules of photometry B (shipped) | `44837c076fb142d95e15908f2e23a4ad1d0dddfae42227d118336c3d6e275b8a` |
| `results/hnfdeep_check/rules_check_v1_numbers.json` | null thresholds of photometry B (not shipped; read for the figure) | `c132bbfaced66c38db527d80bf9b898083342e739652ce8eae013504ed687de8` |
| `results/hnfdeep_check/hnf/ana_check.json` | verdicts of photometry B | `55e614ea89aaa9010f5f4b616f993393197e2f44ff589ff301ac1ec0b64c2717` |
| `results/hnfdeep_check/hnf/posthoc_check.json` | post hoc onset fits of photometry B | `ebe8023c951d04ae95401445a32585811204d7b1413ec2714ecae936e59bbad5` |
| `results/hnfdeep_check/hnf/nova_windows.csv` | window means of photometry B | `12d63e8e106ea54ab02b802cc85d4a968d79dc7ffbde7b1349c0e9375c74bcc7` |
| `results/hnfdeep_check/hnf/nova_daily.csv` | one-day means of photometry B (shipped as `files/hnf_daily_B.csv`) | `b7fe2c4a5143ee6e3a4cab8d9f14d110f81b4eccd272e606857d625ba5647920` |
| `results/novapre_spx/rule.json` | frozen rule of the census (declared 14:13:05 UTC, 28 Nov 2026; not shipped: it names a local path) | `1afd25d772af3fa60dc666b4615e1e024e8d4499ae2dff73222fed1f72b10559` |
| `results/novapre_spx/novae_results.csv` | census results per nova (includes literature values; not shipped) | `af57c2050a5636d3f663e0216ea844d72ccc5952446e4683d3250b267aba830d` |
| `results/novapre_spx/coverage.csv` | census coverage per nova (includes dates; not shipped) | `f8e975bb9a7d0f15d9a76ede644075db7ae4e8608800a74dd9ff6e75dc580084` |
| `results/novapre_spx/posthoc_abs.csv` | census post hoc absolute-flux check (not shipped) | `d0de109051bc1a5600e94d5830238d9848ff475a816a3ae4d33b428cede84e4b` |
| `results/novapre_spx/summary.json` | census summary | `98bae6ca0baf474206136cb358219d7253d936074895383ea9dfe43c354d473a` |
| `results/hnfdeep/cat_AT2026hnf/raw_gaia.csv.gz` | Gaia DR3 extract, IRSA TAP, 386" cone (restricted; not shipped) | `2fff9ffb71c1a619a72d138f4f22736d6e2255e6ae18650a2677e4cb6301c5a7` |
| `results/hnfdeep/cat_AT2026hnf/raw_vmc.csv.gz` | VMC DR6 extract, VizieR II/375/vmc_dr6, 386" cone (restricted; not shipped) | `4b0c8a99ec49fbd246877077ed56e71e41480242ae04e4d8f26bf58d7699d44c` |
| `results/hnfdeep/cat_AT2026hnf/raw_catwise.csv.gz` | CatWISE2020 extract, IRSA TAP (not shipped) | `39377e4b92a4ddfe578405d99ce967f1e5444ecde78a53d920106de6edb643ed` |
| `results/hnfdeep/cat_AT2026hnf/raw_tmass.csv.gz` | 2MASS PSC extract, IRSA TAP (not shipped) | `6a3ca6ffc5a662649c21d8e684a66787855dba5d3b697a35d582a1561bd282e2` |
| `results/hnfdeep_check/cat/gaia_dr3_10arcsec.tsv` | Gaia DR3 extract, VizieR I/355/gaiadr3, 10" cone (restricted; not shipped) | `be77d67a224ae8c06b7e25e353b204da540c73bc9eee83691d55cb3e1d43aee6` |
| `results/hnfdeep_check/cat/vmc_dr6_5arcsec.tsv` | VMC DR6 extract, VizieR II/375, 5" cone (restricted; not shipped) | `4a9d2500eee93ef02c46b689380ca371eb1f709abbfabd4a61eb4670cfd83a2a` |
| `results/hnfdeep/ext/skowron2021_nearest.csv` | OGLE red-clump reddening, nearest boxes (VizieR; not shipped) | `7e8cb456243f2ae173679e9a4d0b61eeadffde0ee162e36ba01536fbb09451a3` |
| `results/novapre_spx/lit/tns_nova_search_2026-11-28.csv` | census: TNS public nova search (restricted; not shipped) | `00fac3fba341e77227c481ed9d85bc634df72624373622de862cb5691edd5077` |
| `results/novapre_spx/lit/tns_lmc_cone_2026-11-28.csv` | census: TNS public cone search around the LMC (restricted; not shipped) | `2d15f29b906c59fd87c134b4423b820fe04456f862e152b8096b4f18a58fb3d2` |
| `results/novapre_spx/lit/tns_smc_cone_2026-11-28.csv` | census: TNS public cone search around the SMC (restricted; not shipped) | `2558877580bf434763d2388234ebf2f7c7e65e98966f976d35e67f9fb1e6067f` |
| `results/novapre_spx/lit/tns_object_photometry.csv` | census: photometry from TNS public object pages (restricted; not shipped) | `c379e5e774564b10b290952a1bb82e3f27dd866b83e90f2e9ad92c8b06f295d2` |
| `results/novapre_spx/lit/gaia_dr3_counterparts.csv` | census: Gaia DR3 counterparts of the novae (restricted; not shipped) | `43a27c073f78e1cefbaae18e6ea5efc449f979551fa7f22d7d5958618f3c12d6` |
| `results/novapre_spx/lit/J06302516-6955014.txt` | census: CBAT TOCP page text of PNV J06302516-6955014 (restricted; not shipped) | `06e42adcaaf1e6bdbab60c8be946ce3dbbebd1c3c6840188a411dd252a4f8957` |
| `results/novapre_spx/lit/J05271319-7009185.txt` | census: CBAT TOCP page text of PNV J05271319-7009185 (restricted; not shipped) | `7d736f7606cd7f44383e5454d49e28a1d17143300e219b42a350dbfde4c3a691` |
| `results/novapre_spx/lit/atel17224.txt` | census: ATel 17224 text, Internet Archive copy (restricted; not shipped) | `5e88e422dc1f93227284c50d24dbc126f524831dbfa873a9fd927953c0115708` |
| `results/spxnova/novapre_check/vsx_recent_novae.csv` | census: VSX recent nova-type entries (restricted; not shipped) | `48ea05d19614c9077514bbd8038b7bb433270969eab7daec1c43c4225fa210e7` |
| `notes/hnfdeep.md` | write-up of photometry A | `ea8df29a470d729e9a1e6f8b4c644a52889524a87d439f80cd0bf289d2c9a877` |
| `notes/hnfdeep_check.md` | write-up of the adversarial check (photometry B) | `1fd3f05a9d9819afaee00ddeb7d0ca3d2154073f811539b4cd827161cf332e1b` |
| `notes/hnfdeep_progress.md` | progress log with the rule and photometry times of A | `96e2f96d98bcd2220994b920e7c1140f814aeecfe9c7621851337467d25b52d0` |
| `notes/hnfdeep_check_progress.md` | progress log with the rule and photometry times of B | `5857cfd1a4a16025264470e7cba8a07d4d3975bcf40aabb5471940b344db3ce0` |
| `notes/novapre_spx.md` | write-up of the census | `902e41c9c4b872c8ddfc5fd113be584038b2afa616275be1e2aa239cebd285fb` |
| `notes/novapre_spx_check.md` | write-up of the census check | `4eb2ebdb766ad0341cfa90b2ecdd1d24056661a9930bcc502428b95f888fb40a` |

**Restricted third-party inputs (not shipped; identifiers and own computed values only).**
- **Gaia DR3** (ESA; CC BY-NC 3.0 IGO). Photometry A: IRSA TAP table `gaia_dr3_source`, a 386" cone around the nova
  (columns source_id, ra, dec, G, BP, RP, RUWE, variability flag); stored extract written at 12:53:45 UTC on 28 November
  2026 (file time), sha256 in the table above. Photometry B: VizieR catalogue I/355/gaiadr3 at the CfA mirror, a 10"
  cone, requested at 2026-11-28T15:15:09. To re-fetch: the same cone queries at IRSA or VizieR. Gaia values used in
  the argument are quoted singly in the text (the counterpart's identifier, G, BP (in `files/rules_v1.md`), RUWE,
  separation, M_G, an LMC-like proper motion and the variability proxy of section 4.6). The quiescent g flux behind
  the R4 numbers in `files/hnf_key_numbers.json` derives from BP, and the position-map values "at Gaia" use the
  counterpart's position.
- **VMC DR6** (VizieR II/375/vmc_dr6; ESO public survey, VizieR terms). Photometry A: the same 386" cone (columns
  RAJ2000, DEJ2000, Yap3, Jap3, Ksap3, Cl, pStar, Prim, Var), file time 12:54:05 UTC on 28 November 2026. Photometry B:
  II/375 at the CfA mirror, a 5" cone, requested at 2026-11-28T15:15:11. Used for neighbour positions and fluxes and
  the counterpart's near-infrared SED; no value is shipped.
- **OGLE red-clump reddening** (Skowron et al. 2021; VizieR J/ApJS/252/23): one value, E(V-I) in the nearest box.
- **TNS** (the AT 2026hnf discovery and classification reports) and the **ATels** named in the text: single values
  and identifiers only.
- **Census inputs** (section 6): the TNS public nova search (object type 26, discovered 2025-03-01 to 2026-11-28) and
  cone searches of 7 deg around the LMC and 240' around the SMC, all of 28 November 2026; TNS public object pages;
  K. Mukai's list of recent Galactic novae (copy of 28 November 2026); the CBAT TOCP pages of the two PNVs; ATels
  (ATel 17224 through its Internet Archive copy); VSX recent nova-type entries (file time 2026-11-27 04:33:06 UTC);
  and Gaia DR3 counterparts. The stored copies of the census's own fetches have file times of 14:38:47 UTC on
  28 November 2026; their sha256 are in the table above. Only nova names and own computed values are in
  `files/novapre_census.csv`; dates, positions and peak magnitudes are not shipped. To re-fetch: the same public TNS
  searches and object pages, the CBAT TOCP pages, the Internet Archive copy of ATel 17224, VSX, and a Gaia DR3 cone
  at each nova.

**Free third-party inputs (used, not shipped as raw data).** SPHEREx Level-2 images (IRSA), CatWISE2020 and 2MASS PSC
(IRSA TAP; the same cone), the Schlafly & Finkbeiner (2011) reddening at IRSA DUST, TESS full-frame images (MAST), and
the HEASARC master tables.

## 12. Use of AI

AI agents (Claude Code) did all the work: the analysis (photometry A and the census), the checks and the writing. The
adversarial check of the analysis (photometry B) and the check of the census were each run by a separate AI agent
with its own code, photometry and rules. The census check used its own random positions; photometry B shares 60 of
its 68 null positions with photometry A, and its rules were written after it had read A's nova results. An AI agent
of the publishing hub's workflow drafted this record from the project's files. No person reviewed the analysis, the
checks or this record. The publishing hub signs and publishes the record under the owner's standing authorization.

## 13. Acknowledgements and third-party sources

The providers' standard acknowledgement texts, verbatim, as given in the project's published records:
- "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics
  and Space Administration and operated by the California Institute of Technology."
- "This publication makes use of data products from the Spectro-Photometer for the History of the Universe, Epoch of
  Reionization and Ices Explorer (SPHEREx), which is a joint project of the Jet Propulsion Laboratory and the
  California Institute of Technology, and is funded by the National Aeronautics and Space Administration."
- "This publication makes use of data products from the Wide-field Infrared Survey Explorer, which is a joint project
  of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of
  Technology, and NEOWISE, which is a project of the Jet Propulsion Laboratory/California Institute of Technology.
  WISE and NEOWISE are funded by the National Aeronautics and Space Administration." (CatWISE2020: Eisenhardt et al.
  2020; Marocco et al. 2021.)
- "This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project of the
  University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology,
  funded by the National Aeronautics and Space Administration and the National Science Foundation."
- "This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
  processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Credit:
  ESA/Gaia/DPAC (Gaia Collaboration, Prusti et al. 2016; Gaia Collaboration, Vallenari et al. 2023).
- "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23"
  (Ochsenbein et al. 2000).
- TESS: "This work uses data from the TESS mission, which are public at the Mikulski Archive for Space Telescopes
  (MAST). NASA's Science Mission Directorate funds the TESS mission."
- "This research has made use of data, software and/or web tools obtained from the High Energy Astrophysics Science
  Archive Research Center (HEASARC), a service of the Astrophysics Science Division at NASA/GSFC and of the
  Smithsonian Astrophysical Observatory's High Energy Astrophysics Division." (HEASARC master tables, section 4.6.)
- VMC (Cioni et al. 2011), an ESO public survey served by VizieR II/375 (VMC DR6). ESO's acknowledgement for data
  products, with the VMC programme ID in place of the placeholder
  (https://www.eso.org/sci/observing/phase3/release_description.html, read 2026-12-07): "Based on data products
  created from observations collected at the European Organisation for Astronomical Research in the Southern
  Hemisphere under ESO programme(s) 179.B-2003". The programme ID is from the VMC DR7 release description ("VMC; ESO
  program 179.B-2003") and the VMC DR1 page (https://www.eso.org/sci/observing/phase3/data_releases/vmc_dr1.html),
  both read 2026-12-07. The DR7 release adds tiles from further programmes; this record used DR6, and whether DR6
  includes tiles from programmes other than 179.B-2003 was not checked.
- NASA ADS, used for the literature and prior-art searches. Acknowledgement (https://adsabs.github.io/help/terms/,
  read 2026-12-07): "This research has made use of the Astrophysics Data System, funded by NASA under Cooperative
  Agreement 80NSSC25M7105." ADS asks that data obtained from its services not be redistributed; this record ships no
  ADS query results, only literature references and links to ADS abstract pages.

Providers with no acknowledgement text in the project's published records, named with the page found in the
project's files (pages not re-read for this record):
- ASAS-SN (Shappee et al. 2014; Kochanek et al. 2017): the discovery and the last non-detection of AT 2026hnf, through
  the TNS reports; https://asas-sn.osu.edu/.
- The Transient Name Server (TNS): the discovery and classification reports; https://www.wis-tns.org/.
- OGLE: the red-clump reddening map of Skowron et al. (2021), through VizieR.

Gaia data stay under ESA's terms; the hub licence notice
sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544 explains which material the record's
LICENSE covers.

## References

- Aydi, E., et al. (doi:10.1093/mnras/stad1914; arXiv:2304.04306; Gaia22alz, early X-ray/UV flash).
- Bock, J. J., et al. 2026, ApJ (doi:10.3847/1538-4357/ae2be2; arXiv:2511.02985; the SPHEREx mission).
- Cioni, M.-R. L., et al. 2011, A&A 527, A116 (doi:10.1051/0004-6361/201016137; arXiv:1012.5193; the VMC survey).
- Collazzi, A. C., et al. 2009, AJ (doi:10.1088/0004-6256/138/6/1846; arXiv:0909.4289).
- Eisenhardt, P. R. M., et al. 2020 (doi:10.3847/1538-4365/ab7f2a; arXiv:1908.08902; CatWISE).
- Gaia Collaboration, Prusti, T., et al. 2016, A&A 595, A1 (doi:10.1051/0004-6361/201629272).
- Gaia Collaboration, Vallenari, A., et al. 2023, A&A 674, A1 (doi:10.1051/0004-6361/202243940).
- Hachisu, I., & Kato, M. (arXiv:2503.10019; millinovae).
- Jencson, J. E., et al. 2021, ApJ 920, 127 (doi:10.3847/1538-4357/ac1424; arXiv:2102.11291; AT 2019qyl in NGC 300).
- Kochanek, C. S., et al. 2017 (doi:10.1088/1538-3873/aa80d9; arXiv:1706.07060; the ASAS-SN light-curve server).
- Marocco, F., et al. 2021 (doi:10.3847/1538-4365/abd805; arXiv:2012.13084; the CatWISE2020 catalogue).
- Mroz, P., et al. 2016, ApJS 222, 9 (doi:10.3847/0067-0049/222/1/9; arXiv:1511.06355; OGLE atlas of classical novae
  II, Magellanic Clouds).
- Mroz, P., et al. 2024, ApJL 977, 37 (doi:10.3847/2041-8213/ad969b; arXiv:2409.17338; millinovae).
- Ochsenbein, F., et al. 2000, A&AS 143, 23 (doi:10.1051/aas:2000169; arXiv:astro-ph/0002122; VizieR).
- Pietrzynski, G., et al. 2019, Nature (doi:10.1038/s41586-019-0999-4; arXiv:1903.08096; the LMC distance).
- Ricker, G. R., et al. 2015, JATIS 1, 014003 (doi:10.1117/1.JATIS.1.1.014003; arXiv:1406.0151; the TESS mission).
- Schaefer, B. E., et al. 2013 (arXiv:1109.0065; T Pyx 2011 and its pre-eruption rise).
- Schlafly, E. F., & Finkbeiner, D. P. 2011 (doi:10.1088/0004-637X/737/2/103; arXiv:1012.4804; the reddening map).
- Shappee, B. J., et al. 2014 (doi:10.1088/0004-637X/788/1/48; arXiv:1310.2241; ASAS-SN).
- Skowron, D. M., et al. 2021, ApJS (doi:10.3847/1538-4365/abcb81; arXiv:2006.02448; OGLE reddening maps).
- Sokolovsky, K. V., et al. (arXiv:2606.12532; PGIR22akgylf, a slowly rising nova).
- Wischnewski, E. (arXiv:2111.02463; V1405 Cas, a nova with a pre-maximum phase of almost two months).
- TNS reports on AT 2026hnf: 2026TNSTR1329 (ASAS-SN discovery), 2026TNSCR1348 and 2026TNSCR1378 (classifications).
- ATel 17237 (GOTO; V462 Lup). ATel 17601 (V572 Vel in SPHEREx data before its discovery).
