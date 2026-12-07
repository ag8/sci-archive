# Blind SPHEREx search of 12.57 deg² over 412 days: no confirmed new infrared transient, failed positive control (nova AT 2026hnf), 7 unexplained excursions (4 by the frozen rule), probably instrumental

> **What this is.** A null result and a methods record of the tess project. AI agents (Claude Code) searched the
> public SPHEREx Level-2 (L2) images of a 2-degree disc in the south deep field, day by day, for any new infrared
> transient, without using a catalogue to choose targets.
>
> **Main result.** Under a rule frozen before the real maps of the search area were made (apart from a disclosed
> validation patch of 0.06 % of the area), the search found no confirmed new astrophysical transient in 412 test
> days (MJD 60920-61332; 65,387 detector files). The only pass identified with a known astrophysical source is a
> 2-day outburst of a known dwarf nova, ASASSN-14ky, on MJD 61127. Seven candidates (4 from the frozen rule, 3 more
> from a post hoc variant) stay unexplained: real excesses in the pixels, mostly 4 days long, mainly in detector D3
> (1.6-2.4 µm; three also in D2, one also in D1), of 28-73 µJy by the search's PSF fit and 51-100 µJy by the check's
> uncorrected aperture photometry, at blank positions, all starting within MJD 61037-61050. They are probably
> instrumental, because random positions show excursions of both signs in the same weeks, but no mechanism was found.
>
> **Main caveat: the positive control failed.** The frozen rule missed the bright nova AT 2026hnf inside the disc.
> The nova stayed bright for about half of the test period, so the per-point median that the statistic subtracts
> absorbed it. A post hoc variant saw the eruption but placed it 14.4″ from the nova and rejected it. The
> completeness and the rate limits are therefore valid only for the injected shapes (fast-declining events and
> boxes up to 100 days). Slow novae, young-star outbursts and tidal disruption events are not covered. None of the
> 9 other TNS transients reported in the disc during the test period (unclassified, 18.6-19.7 mag) was recovered
> either (best S 4.4-11.4).
>
> **Kind of result.** A null with weak rate limits, e.g. fewer than 0.44-0.55 events per deg² per year (95 %) for
> 3-100-day flat events of 250 µJy at 1.3 µm (0.40-0.58 for 250-1000 µJy). The limits use n = 0 in every row; that
> rests on the search's judgment that the 4 unexplained primary passes are instrumental (section 4.5).
>
> **Pre-registration.** The rule was hash-frozen inside the project, not in a public registry (`files/rule_v1.json`,
> declared 1 December 2026 09:30:14 UTC). All images were read and stacked before the freeze; the freeze preceded
> only the real statistic maps. The procedure written on 28 November found no threshold meeting its own
> false-positive criterion. On 1 December it was amended (new extent veto, a false-positive count of unexplained
> null passes only, two tiers). This was done after inspecting the sign-flip null, which is the real data with its
> sign reversed. That inspection had already shown excursions of both signs on test days about 87-177, the epoch of
> the 7 excursions. A tile-day mask against them was tested and not adopted. The numerical ARTEFACT threshold of the
> classification was set after the light curves had been seen (section 3.1). The post hoc variant has its own
> frozen rule (`files/rule_ph1.json`), written after the frozen rule had failed its control; its statistic had
> already been computed at AT 2026hnf's position before that rule was declared (section 3.5).
>
> **Check.** A separate AI agent, told to find errors, re-applied the frozen thresholds and vetoes with its own code
> to the search's candidate, null and injection tables. It got the same pass lists, null counts, completeness and
> rates. It did not recompute the maps or re-inject. With its own photometry of the public images it confirmed the
> cause of the failed control, the ASASSN-14ky outburst and that the 7 excursions are real in the pixels. It
> softened the headline from "no new astrophysical transient" to "no confirmed transient; 7 unexplained,
> epoch-clustered excursions, probably instrumental" and corrected three descriptions (section 5). This record uses
> the corrected wording.

**Earlier public notes.** The project's progress page, which is unlisted but readable by anyone with its link,
said on 29 November 2026 that this search had started, on 1 December 2026 at 08:49 UTC that it was still running,
on 1 December 2026 at 14:02 UTC that four of its candidates were unexplained and all started within the same
17 days, and posted a summary of the checked result on 1 December 2026 at 14:23 UTC, with the main numbers given
here. No code or tables were posted.

## 1. Question

SPHEREx observes its two deep fields near the ecliptic poles almost every day, at 0.75-5.0 µm. Does a blind search
of these daily images, with a rule fixed before looking, find infrared transients that optical surveys missed, such
as dust-obscured novae, luminous red novae or young-star outbursts? And if it finds none, what rate does that exclude?

## 2. Data

- **Images.** Public SPHEREx L2 spectral images (collections DR1, DR1 deep, QR3 and QR3 deep), read by HTTP byte range
  from IRSA's public cloud copy. Only the rows of the IMAGE, VARIANCE and FLAGS extensions that cover the disc were
  read: about 2.3 TB in total.
- **Area.** A disc of radius 2.0 deg centred at RA 81.7138°, Dec −62.7909° (12.57 deg²; 4,305,904 grid points of
  6.15″, one SPHEREx pixel). It holds the nova AT 2026hnf (1.36 deg from the centre), the outer north-east disc of the
  Large Magellanic Cloud (LMC; Dec −63 to −65) and a mostly extragalactic part (Dec −61 to −62.5). The deep field's
  coverage is densest around RA 78-82°, Dec −60° to −64°, not at the pole itself; the disc was placed in this dense
  region so that it contains AT 2026hnf.
- **Files.** 87,198 detector files overlap the disc. The 21,811 files before MJD 60920 (MJD 60789.8-60920, 130 days)
  form the static reference and are not searched. The 65,387 files of MJD 60920-61332 (412 days; every day has files)
  are searched. The median grid point has data on 396 test days at 0.75-2.4 µm and 397 at 2.4-5.0 µm.
- **Not searched.** The rest of the south deep field and the north deep field; the LMC bar and inner disc; the
  reference period; events shorter than about 2 days; and, with the frozen statistic, events that stay bright for
  more than about half of the test period (section 4.2).
- **Detector groups.** SW = detectors D1-D3 (0.75-2.4 µm); MW = D4-D6 (2.4-5.0 µm); BOTH = the two together.

## 3. Methods

### 3.1 Pipeline

1. **Photometry.** In every L2 file and at every grid point: a 32×32-pixel masked block-median background and a
   matched filter with the pixel-integrated SPHEREx ePSF (5×5 pixels). Flagged pixels get zero weight. A sample is
   dropped if less than 60 % of the kernel weight survives or if an artefact flag (persistence, ghost, streak, halo,
   saturation halo, snowball, bloom, nonlinear) is set in the central 3×3 pixels.
2. **Reference and daily stacks.** For each grid point and each of 126 wavelength bins, an inverse-variance reference
   from MJD < 60920 only. Each test sample gives an excess over the reference. Excesses are stacked per day in SW and
   in MW; the daily error is inflated by the scatter about a model linear in ln λ.
3. **Statistic S.** Per grid point and 2×2 block, per group (SW, MW, BOTH): subtract a tile-median day offset and the
   point's median over the 412 days, divide by robust day and window scales, and take the maximum over windows of
   2, 4, 8, 16, 32 and 64 days of the inverse-variance window sum.
4. **Candidates.** Points above a base threshold are grouped into friends-of-friends clusters; each cluster's top
   point is the candidate.
5. **Vetoes.** PSF-fit amplitude ≥ 5σ; position offset; PSF shape (χ²); most negative residual; the window must
   survive removal of its brightest single day (asteroids, cosmic rays, glints, single bad files); distance from the
   edge; reference flux; and cluster extent (V_ext, section 3.3).
6. **Thresholds from nulls.** Three day-shuffle nulls (one random permutation of the 412 days each) and one sign-flip
   null were run through the same code. Two tiers were declared: PRIMARY, at most 1 expected unexplained false
   positive (used for the census, the positive control and the rates); TIER 2, at most 10 (a deeper list, reported
   but never a discovery on its own).
7. **Injections.** 2,200 injection sites (fixed seed, at least 120″ from AT 2026hnf) run inside the same pass: flat
   and red boxes, an AT 2026hnf-like eruption template, a precursor-only template, an obscured nova, a luminous red
   nova (LRN), a young-star (YSO) outburst, a supernova (SN) and a tidal disruption event (TDE).
8. **Classification of passes.** Daily series, per-sample light curves in all six detectors, and cross-matches (VSX,
   OGLE, Gaia DR3 variability, SIMBAD, TNS, AllWISE, neighbours in Gaia DR3, 2MASS, VMC and CatWISE2020, and the JPL
   small-body identification service). Classes: KNOWN TRANSIENT, KNOWN VARIABLE, ARTEFACT, VARIABLE (uncatalogued but
   recurrent), UNEXPLAINED. The numerical form of the ARTEFACT condition "signal tied to one detector location or
   wavelength bin" (one 10-pixel detector cell or one wavelength bin carries at least 80 % of the window χ²) was set
   after the light curves had been seen. It is a post hoc operationalisation. This post hoc threshold moved one
   primary pass (SPXD-both-085.2537-61.7492: MW-dominated, 93 % of the window χ² from one detector location) and two
   tier-2 passes from the automatic class UNEXPLAINED to ARTEFACT (two more in PH1); the `automatic_class` column of
   the CSVs gives the class before the threshold.
9. **Positive control.** AT 2026hnf, a nova in the LMC discovered on MJD 61127.12 (test day 207). ERUPTION PASS: a
   passing candidate within 2 grid steps (12.3″) of the nova whose best window overlaps test days 203-240. PRECURSOR
   PASS: the statistic at the nova's position, using only days before day 203, passes every veto.
10. **Rates.** For each injected class and amplitude with no UNEXPLAINED or new-transient detection of that class
    (the rule's wording), R95 < 3.0 / (Ω ΔT C_eff), with Ω = 12.50 deg² (the disc minus a 3-step edge), ΔT the
    range of injection start days of that shape (0.55-1.09 yr) and C_eff the injection completeness times 0.551. The factor 0.551 is one minus the fraction of the area (about 0.45) that lies in large
    clusters of the real map, which would absorb a point source. Per-LMC rates divide by f_disc = 0.0326, the fraction
    of the LMC's Gaia DR3 members (16 < G < 19, proper-motion selected) that lie inside the disc. Luminosities use an
    LMC distance of 49.59 kpc (Pietrzyński et al. 2019). The search set n = 0 in every row (section 4.5).

### 3.2 Order of work and what was known before the freeze

- 28-29 November 2026: feasibility, reference pass and test pass. The analysis machine crashed on 29 November. On
  1 December the lost test-pass chunks (6,507 files) were read again, and the nulls and injection tables were made
  again; the re-made products reproduce the lost ones (identical injection-derived veto parameters, the same flip-null
  and shuffle-1 cluster counts; shuffle 2 differs by 3 clusters, from the re-read chunks).
- 1 December 2026, 08:19 UTC: amendment written (section 3.3).
- 09:30:14 UTC: frozen rule declared (`files/rule_v1.json`, sha256
  effedab2ea2104cc3de2e233909883c023c34e9f6f79b397399daf504afefcdc). The first real map of the search area was written
  18 s later (09:30:32 UTC); the real candidate table at about 09:49 UTC.
- 09:53:10 UTC: the post hoc variant PH1 was designed, after the frozen rule had failed its positive control.
- 12:30:57 UTC: PH1 rule declared (`files/rule_ph1.json`, sha256
  38843895deb1af45e78eb3c7f45b91126c8d4e266dcd196d2002158fa7433a7c); its first real map at 12:31:22 UTC.

Disclosed in the rule file: (a) during development, the statistic was run on real data in a 0.0079-deg² validation
disc (0.06 % of the area). The check found that this disc lies inside the search area (a code comment said otherwise);
it held one real cluster, and inspecting the one sign-flip-null candidate that passed there led to a pipeline change
(the per-bin reference χ² cut). (b) AT 2026hnf's SPHEREx precursor and eruption were already known from earlier
analyses of the project, so the positive control is a known source, not a blind recovery. (c) The null tables and the injection
channels of the whole area were examined to set the parameters.

### 3.3 The amendment before the freeze

With the procedure written on 28 November (expected false positives ≤ 1 from the shuffles and the sign flip), no
threshold on the grid qualified (minimum 7). The binding null was the sign flip: real, time-coherent negative
excursions, mostly in SW, 2-8 days long, concentrated on test days about 87-177 and 270-330, at positions with no
reference source; on those days the share of nearby points with large daily deviations of either sign was 3-10 times
the usual. Before any real-data map of the search area existed (apart from the validation disc), three changes were
written:

1. a new veto V_ext: a candidate's cluster may hold at most 30 + 2S grid entities (4-7 times what a point source
   gives at any S, from the static ePSF);
2. the false-positive count counts only null passes that the declared automatic classification would leave
   UNEXPLAINED;
3. the two tiers above.

A sign-symmetric tile-day quality mask was tested and not adopted (it would blank 11.5 % of SW tile-days and remove
only about half of the flip windows).

### 3.4 Frozen values

| tier | T_SW | T_MW | T_BOTH | shuffle passes | flip passes (unexplained) | expected unexplained false positives | expected false positives, original definition | injection recovery, all 2,200 sites |
|---|---|---|---|---|---|---|---|---|
| primary | 30 | 50 | 20 | 2, 0, 1 | 2 (1) | 1.0 | 2.0 | 0.357 |
| tier 2 | 30 | 20 | 20 | 7, 3, 2 | 8 (2) | 4.0 | 8.0 | 0.385 |

Neither tier meets the criterion of 28 November (at most 1 expected false positive by the original definition).

### 3.5 Post hoc variant PH1

PH1 changes two things and keeps the rest of the code and procedure. (1) A causal baseline: each 16-day chunk is
compared with the median and scatter of the previous 64 days, not with the whole period. (2) Clusters are extracted at
twice the base threshold. PH1 was calibrated on its own nulls and injections. No threshold reached ≤ 1 expected
unexplained false positive (minimum 3.0), so PH1 has only a tier-2 rule: T_SW 30, T_MW 35, T_BOTH 30; 3.0 expected
unexplained false positives; injection recovery 0.287 over all sites. PH1 is labelled post hoc throughout and is not
the census.

Before PH1 was declared, its statistic was computed at AT 2026hnf's grid point (SW S 43.6, above the later T_SW of
30; precursor-only 10.1). The extraction level Q ≥ 2 was chosen after the frozen real map had been seen to
percolate (f_masked 0.447). PH1's positive control is therefore not an independent test.

## 4. Results

### 4.1 The frozen census

87,314 clusters in the real maps; 6 pass the primary rule and 16 more pass tier 2 (`files/passes_frozen.csv`).

| class | primary | tier 2 only | what they are |
|---|---|---|---|
| KNOWN VARIABLE | 1 | 0 | outburst of the dwarf nova ASASSN-14ky (section 4.4) |
| ARTEFACT | 1 | 14 | MW-dominated events, 14 of them 2 days long, carried by one detector cell or one wavelength bin (hot or defect pixels met by the sky position in successive pointings); 7 of the 15 start within MJD 61308-61319 |
| VARIABLE | 0 | 2 | uncatalogued, MW (D6), 35-63 µJy, with further excursions of both signs; probably detector systematics or faint MW variables; not followed further |
| UNEXPLAINED | 4 | 0 | SW 4-day excesses at blank positions, all within MJD 61037-61054 (section 4.3) |

No pass has a TNS object within 10″. The JPL small-body service finds no known asteroid within ±0.05 deg at the
window start and centre for 21 passes; for the 22nd, the second query failed.

**Census verdict (as corrected by the check): no confirmed new transient.** No pass was identified as a dust-obscured
nova, luminous red nova or background supernova. The frozen rule could not have found young-star outbursts, tidal
disruption events or slow novae (completeness 0, or the failed control), and no microlensing shape was injected, so
their absence says nothing.

### 4.2 The positive control AT 2026hnf fails

- **Eruption: FAIL.** No frozen-rule cluster lies within 100″ of the nova (nearest 103″). Within 2 grid steps of its
  position the best S is 12.3 (SW, 8-day window starting on test day 249), far below T_SW = 30. At the nearest grid
  point S is 1.2 (SW) and 1.5 (MW).
- **Precursor: FAIL.** Using only days before day 203, the best S is 8.2. This is expected: the precursor-only
  template was recovered at 0 at 50 µJy, 0.04 at 100 µJy and 0.32 at 200 µJy, so this non-recovery is no test of the
  targeted precursor detection described in the DR4 nova pre-registration record.
- **Why (diagnosed afterwards; nothing was re-tuned).** The daily stack at the nova shows the precursor (SW 50-120 µJy
  on days 197-203) and the eruption (SW 11,064 µJy on day 207, 16,000-25,000 µJy on days 211-219, 2,000-4,000 µJy at
  +30 days and about 1,000-3,000 µJy to the end of the test period). The statistic subtracts the point's median over
  the 412 days and divides by its day-to-day scatter over the same days. Because the nova stayed far above its
  reference for about 205 days, half the test period, the median is 743 µJy (SW) and 432 µJy (MW) and the scale
  factor is 27 (SW) and 26 (MW), so the eruption becomes a modest excursion. The within-day error inflation (scatter
  about a model linear in ln λ) also grows with the nova's line spectrum (daily errors 200-1,300 µJy at peak), capping
  the daily z near 20-50. This is the effect that later defeated PH1 (section 4.6). The injected AT 2026hnf-like
  template fades as (t/2)^−1.5 after day 2 (105 µJy at +30 days at full scale); the real nova was 20-100 times brighter a month later. So the injections did not reveal
  the problem, and **the frozen completeness for slow novae and for anything bright for more than about half of the
  test period is not valid.**
- The check confirmed the cause with its own photometry: the nova exceeds 1,000 µJy (raw aperture) on every sampled
  day from MJD 61130 to 61330, and its median over the sampled test days is about 798 µJy above quiescence.
- The frozen statistic also did not recover any of the 9 other TNS transients reported inside the disc in the test
  period (unclassified, 18.6-19.7 mag; best S 4.4-11.4), as expected from the low completeness near 100 µJy. The
  check did not re-examine these.

### 4.3 The seven unexplained excursions

Four primary passes of the frozen rule (F1-F4) and three PH1 passes (P1-P3) are 4-day excesses (one PH1 window is
8 days) at blank positions; six of them lie in the northern, mostly extragalactic part of the disc (Dec −61.2° to
−62.3°), and P1 lies near the disc centre (Dec −62.88°). Their windows start within MJD 61037-61050 (test days
117-130) and end by MJD 61058. `files/excursions_7.csv` gives the search's PSF values next to the check's
own aperture photometry.

- **They are real in the pixels.** The check's own aperture photometry (1.5-pixel radius, two background annuli,
  every D1-D3 file of MJD 61020-61075) gives D3 window excesses of 51-100 µJy at Z = 12.7-23.0 (12.6-23.5 with the
  wide background), while at most 1 of 20 random control positions per candidate reaches Z = 3. They are not tied to
  one 10-pixel detector cell, not a column defect, not persistence from the previous exposure, and not a known
  asteroid or comet (14 of 16 queries; 2 failed with a server error). Their window centroids lie 1.4-4.6″ from the
  candidate positions.
- **Evidence that they are instrumental (indirect).** (1) Among 140 random control positions in the same 55 days,
  four D3 excursions of 6σ or more occur, with both signs: three dips (−48, −69 and −109 µJy) and one rise (30 µJy).
  The −109 µJy dip is at a blank position, where a real source cannot fade by that much. (2) The sign-flip null
  contains the mirror image of a plateau: a negative, SW, 4-day event at a blank position (RA 80.0224°, Dec −62.8336°,
  test day 118) that passes the primary thresholds and vetoes; the check reproduced it (D3 Z −11.2, −54 ± 5 µJy). Its
  flipped series has further excursions, so the automatic classification would have called it VARIABLE, not
  UNEXPLAINED. The one unexplained primary flip pass is a 2-day MW event of about 3.9 mJy. (3) Four independent
  transients with uniform start days would fall within 17 of 412 days with probability 2.7 × 10⁻⁴ (post hoc; the
  span was taken from the observed start days). The search's post hoc tile outlier test found both-sign outlier
  fractions on the window days in the top 0.5-6.6 % of the tile's days for 3 of the 4 frozen passes, and none for
  F4. (4) With 1.0 unexplained false positive expected, 4 were found (Poisson P(≥ 4) = 0.019): the null does not
  describe this epoch. With the automatic classification that the null count uses, 5 primary passes are unexplained
  (Poisson P(≥ 5) = 0.0037). (5) About 10 of the 15 real candidates that fail only the V_ext veto are SW or BOTH
  windows on test days 92-143, the same epoch. (6) In this epoch the field has fewer exposures: at AT 2026hnf about
  300-360 files per 20 test days on days 100-160, against about 600-1,400 elsewhere.
- **Reading.** The seven are best read as the positive tail of a population of point-scale D3 excursions of either
  sign, tens of µJy over about 4 days, in the epoch around MJD 61007-61097. The mechanism is not identified. They are
  listed, not claimed.
- **Corrections from the check.** The search described them as "SW-only (D3, once D2+D3), 35-46 µJy". In fact F4, P1
  and P2 are also detected in D2 (Z 12.2, 7.1 and 21.3) and P2 in D1 (Z 7.4). The amplitudes depend on the method: the
  check's aperture values are about 1.2-2 times the search's PSF values (for P2, the search's D3 value was especially
  low). Post hoc, the check compared the spatial profile of the window excess with real point sources. In D3 the only
  reference available was AT 2026hnf itself, a very bright line-emission source. Against it the profiles are
  consistent with a point source; the check's first reading, against references in other detectors (D1, D2, D4), had
  called them about twice as broad and was withdrawn. For P1 and P2 the D1/D2 excesses are broader than real point
  sources.

### 4.4 ASASSN-14ky: one real outburst

The primary pass SPXD-sw-080.8180-63.1241 is an outburst of ASASSN-14ky (VSX type UG|SN, 3.15″ from the cluster
position; Gaia DR3 4757322488219624576 lies 0.83″ from the VSX position). Rise between MJD 61127.12 and 61127.32;
single D1 exposures up to about 720-800 µJy at 0.8-1.1 µm; about 90-170 µJy at 2.4-3.8 µm; about 100 µJy left at
MJD 61129.15. The check reproduced it (own daily SW Z 26.9 on MJD 61127-61128; all other days of MJD 61115-61140
below 4.8) and showed that it is fixed on the sky and is not a ghost of AT 2026hnf, which erupted the same day
1.5 deg away: 41 of its 50 samples at ≥ 3σ were taken with the nova off the array, and it shows nothing on
MJD 61126.7-61127.1, when the nova was already bright. By the check's estimate, a same-day coincidence has a chance
of order 0.4-1 % (2 SPHEREx outbursts in 540 days); the ghost reading is excluded. The search also reports one
earlier SPHEREx outburst, on MJD 60911 in the reference period (157 ± 13 µJy); the check did not re-examine it.

**Correction.** The search wrote that this recurrence "settles" the star's ambiguous VSX type in favour of a dwarf
nova. The check showed that this is over-stated: the public ASAS-SN Sky Patrol light curve already shows at least 8
separate short outbursts between 2014 and 2024 (for example MJD 56990, 58082, 58395, 58853, 59166, 59286, 59404 and
60431). The 2026 outburst is a new epoch, not what settles the class.

### 4.5 Rate limits (frozen formula; n = 0 set by the search's judgment)

`files/rates_frozen.csv` gives all 77 template rows. Selected rows (C_inj is the injection completeness before the
factor 0.551):

| template (reference wavelength) | peak or plateau | ν L_ν at the LMC | C_inj | R95 per deg² per yr | R95 per LMC per yr |
|---|---|---|---|---|---|
| flat box (1.3 µm), 3-100 d | 250 µJy | 44 L☉ | 0.83-0.96 | < 0.44-0.55 | < 171-212 |
| flat box (1.3 µm), 10-30 d | 120 µJy | 21 L☉ | 0.58-0.88 | < 0.49-0.70 | < 189-268 |
| red box (2.0 µm), 30 d | 120 µJy | 14 L☉ | 0.88 | < 0.49 | < 189 |
| obscured nova (4.0 µm) | 300 / 1000 / 3000 µJy | 17 / 58 / 173 L☉ | 0.48 / 0.90 / 0.98 | < 0.99 / 0.52 / 0.48 | < 382 / 201 / 186 |
| luminous red nova (2.0 µm) | 300 / 1000 µJy | 35 / 115 L☉ | 0.75 / 0.95 | < 0.76 / 0.60 | < 291 / 230 |
| AT 2026hnf-like, fast-decline template (1.3 µm) | 386 / 1287 µJy | 68 / 228 L☉ | 0.73 / 0.90 | < 0.67 / 0.54 | < 257 / 207 |
| background SN (1.3 µm) | 200 µJy | - | 0.40 | < 1.32 | - |
| TDE (to 200 µJy), YSO outburst (to 1000 µJy) | - | - | 0 | no limit | no limit |

- These limits are weak. The whole-LMC limits (about 200 per year above about 50-200 L☉ in the near and mid infrared)
  are about 100 times the OGLE classical-nova rate of the LMC, 2.4 ± 0.8 per year (Mroz et al. 2016), because the
  disc holds only 3.3 % of the LMC. The expected number of LMC novae inside the disc in the test period is 0.088.
  AT 2026hnf is inside the disc because the disc was placed to contain it, so its presence is a selection, not
  evidence about the nova rate.
- The SN limit is about 30 times above the expectation from OGLE (about 0.04 SNe per deg² per year peaking brighter
  than I = 18; Kozlowski et al. 2013): about 0.1 SN detection was expected, and none was found.
- The AT 2026hnf-like rows hold only for the fast template. The real AT 2026hnf, bright for more than 200 days, was
  missed although the fast template at the same peak is recovered 90 % of the time.
- The frozen rule gives a limit only for classes with no UNEXPLAINED detection. The search set n = 0 in every row
  because it judged the 4 UNEXPLAINED primary passes instrumental. That is a post hoc judgment, and the check calls
  it unproven. Rows whose amplitudes overlap the 7 excursions (28-73 µJy by PSF fit, 51-100 µJy by aperture) are
  therefore not frozen-rule limits: box 60 µJy 10-100 d, red box 30 µJy 30 d and red box 60 µJy 30-100 d, and the
  50-100 µJy rows of the precursor-only, LRN, obscured-nova and SN templates. With n = 4 they would be 3.05 times
  weaker. The rows quoted above (≥ 120 µJy) lie above every amplitude of the 7 by both methods (largest 100 ± 4 µJy,
  or 102 µJy with the check's wide background) and stand. As the check notes, the frozen null was violated for SW
  4-day events of about 35-100 µJy.

### 4.6 PH1 (post hoc)

- **Completeness against the frozen primary rule** (same sites; PH1 needs no cluster-loss factor): AT 2026hnf-like
  template at 129 / 386 / 1287 µJy 0.03 / 0.45 / 0.75 (frozen 0.13 / 0.73 / 0.90); obscured nova 300 / 1000 / 3000 µJy
  0.33 / 0.75 / 0.88 (0.48 / 0.90 / 0.98); YSO outburst 300 / 1000 µJy 0.18 / 0.48 (frozen 0). PH1 trades depth for
  short events for sensitivity to long ones.
- **Positive control: FAIL by its declared criterion, narrowly.** PH1 sees the eruption: a cluster with S = 44.7 (SW,
  window MJD 61132-61140, PSF amplitude 1530 ± 22 µJy). But its top point is 2.34 grid steps (14.4″) from the nova
  (criterion ≤ 2.0) and it fails the position veto (1.41 steps against a limit of 1.32). The PSF-fit centroid itself is
  5.7″ from the nova. For this very bright line-emission source, the error inflation is largest at the PSF core, so S
  is flat out to about 2.3 steps and its maximum drifts into the wing. Precursor (days ≤ 203 only): S 10.1 < 30, FAIL.
  Nothing was re-tuned.
- **Real run.** 13,571 clusters; 21 PH1 passes (`files/passes_ph1.csv`): ASASSN-14ky again, 14 ARTEFACT, 2 VARIABLE
  and 4 UNEXPLAINED. Of the 4, one (SPXD-mw-085.8874-63.1283) is a D4 pixel defect on inspection (its two strongest
  samples fall on the same D4 pixel; the check confirmed it), and three are the SW excursions P1-P3 of section 4.3. One
  VARIABLE pass with a 27-mJy PSF amplitude at a single grid point (SPXD-mw-079.8202-61.0143) is a stack glitch; the
  check found a likely source: one flagged D5 sample of about 330 mJy (flags TRANSIENT, SUR_ERROR, OUTLIER, HALO; the
  search had looked only at unflagged samples); how it entered the stack despite the flag rules of section 3.1 was
  not established. **PH1 confirms no new transient either; its 3 SW unexplained passes are P1-P3 of section 4.3.**

## 5. Controls and checks

**Built into the search:** four nulls (3 day-shuffles, 1 sign flip) through the same code; 2,200 injection sites; the
positive control AT 2026hnf (failed, section 4.2); a precursor test (failed); the 9 other TNS transients in the disc
(not recovered).

**The project's adversarial check** (1 December 2026, 13:34-14:20 UTC by its log and file times; its notes say
14:30). A separate AI agent was told to find errors. It imported none of the search's code, wrote its pass rules before the measurements they govern (rules file sha256
e3f4ab8c4d0b274421a14549dd3ce6eddaedfd31eb8e49aef6fbda578e84f095, 13:39 UTC, and three addenda; it disclosed that it
had seen partial debug output of one test before writing addendum 1), and made its own photometry from fresh reads of
6,595 public L2 files (0 errors) plus 952 previous-exposure reads. Its verdict: **holds, with corrections**
(its stated confidence 0.75).

| check | outcome |
|---|---|
| rule before data | holds: both rule hashes unchanged; real maps start 18 s after the frozen rule and 25 s after the PH1 rule; the only earlier real-data product is the disclosed validation disc, which lies inside the search area |
| pass lists and nulls: frozen thresholds and vetoes re-applied with own code to the search's candidate and null tables | identical: 6 primary, 22 tier-2 passes; nulls 2 / 2, 0, 1 (primary) and 8 / 7, 3, 2 (tier 2) |
| completeness and rates: frozen vetoes re-applied with own code to the search's injection table (maps not recomputed, no re-injection) | identical: 785 of 2,200 sites recovered, 0 disagreements; rates reproduced to 6 × 10⁻⁵ |
| positive control | cause confirmed with own photometry (its own C4 rule failed as worded on a quiescent-blend clause, a design error of the check; the substance holds) |
| the 7 excursions | real in the pixels; the "instrumental" reading is unproven but supported indirectly (section 4.3) |
| ASASSN-14ky outburst | reproduced; fixed on the sky; not a ghost of AT 2026hnf |
| artefact spot checks | the readings of two PH1 passes (a D4 pixel defect and a stack glitch) hold; 2 of 3 frozen ARTEFACT passes hold as described; the third (SPXD-mw-085.3912-61.8218) is an artefact by its wavelength-bin share, not by one detector location (two single-exposure D4 hits 80 px apart) |
| literature | no published blind SPHEREx time-domain search found; all cited journal references confirmed |

**What the check changed (used in this record):**

1. Headline: "no new astrophysical transient" became "no confirmed transient; 7 unexplained, epoch-clustered
   excursions, probably instrumental".
2. The description of the 7 excursions: also seen in D2 (and D1) for three of them; amplitudes method-dependent.
3. "Settles the UG|SN ambiguity" of ASASSN-14ky is over-stated.
4. Minor: the validation disc lies inside the search area; the search's refined ASASSN-14ky position is 1.25″ from
   VSX, not 0.5″; a flagged 330-mJy sample is the likely source of the 27-mJy PH1 glitch.

The check also noted that the frozen shape and extent vetoes are permissive at high S/N, and that V_ext was set after
the flip null had been inspected; it removed 15 real candidates, most of them in the same systematics epoch. This is
not an error, but the census leans on vetoes designed from the systematics it then meets.

## 6. Limitations

1. **Failed positive control.** The frozen statistic is blind to events that stay bright for more than about half
   the test period (slow novae, YSO outbursts, TDEs, dust-forming events); for bright line-emission sources the
   within-day error inflation also caps the daily z (section 4.2). The post hoc fix (PH1) also failed its
   declared criterion, for a second reason (position drift for very bright sources). A third variant would again be
   post hoc.
2. **Completeness holds only for the injected shapes**, all with fast declines or flat boxes up to 100 days, and is
   multiplied by 0.551 for cluster loss in the frozen map.
3. **The null under-predicts the systematics of one epoch** (around MJD 61007-61097, mostly D3). The 7 unexplained
   excursions are judged, not proven, instrumental.
4. **Weak limits.** The disc holds 3.3 % of the LMC; the per-LMC limits are about 100 times the known nova rate.
5. The SW reference covers only 130 days; the shape vetoes use the static ePSF; events shorter than about 2 days are
   not searched.
6. "Pre-registered" means hash-frozen inside the project, not in a public registry. The amendment and the tier
   structure were written after the null tables, including the sign-flip null (the real data with its sign
   reversed), had been inspected; the ARTEFACT threshold after the light curves had been seen; PH1's extraction level
   after the frozen real map had been seen. The rate limits use n = 0 by the search's judgment (section 4.5).
7. No optical confirmation of the 2026 ASASSN-14ky outburst: ASAS-SN Sky Patrol has no 2026 data, and ATLAS forced
   photometry needs an account, which the project did not use.
8. Not checked by the check: the 9 other TNS transients; an independent Gaia query for f_disc (arithmetic only); PH1
   maps or a pixel-level re-injection; 12 of the 15 frozen MW artefacts; 2 of 16 asteroid queries (server errors).

## 7. What is new and what is not

- **Novelty search.** The search queried arXiv metadata (abstracts naming SPHEREx with transient, variability, light
  curve, time-domain, multi-epoch, outburst or nova terms: 29 papers by the search's notes, a count that its saved
  list of 45 rows does not reproduce; re-checked on 1 December 2026) and NASA ADS (15 queries, 1,574 records,
  28 November 2026). The check repeated this on 1 December (46 arXiv papers, 4 ADS
  queries). On 7 December 2026 the drafting agent re-ran an arXiv-metadata query of this kind on a local copy whose
  newest entry was created on 3 December 2026: 29 papers, the newest 2611.24734 (18 November 2026); none is a blind
  time-domain search. SPHEREx team-internal or unpublished work could not be checked.
- **Not new.** Blind infrared transient searches exist for WISE/NEOWISE (the WISE Transient Pipeline, e.g. Masterson
  et al. 2024; Myers et al. 2024; Tran et al. 2024; Karambelkar et al. 2025; the unTimely catalogue and its
  variability catalogue, Meisner et al. 2023, and Kang et al. 2026), for Spitzer (SPIRITS, Jencson et al. 2019)
  and, for the Magellanic Clouds, SAGE-Var (Riebel et al. 2015) and VMC young-star variability (Zivkov et al. 2020).
  Published SPHEREx time-domain work picks its targets from other surveys; the closest is Karambelkar et al. (2026), who
  classify NEOWISE-selected transients with SPHEREx spectra. Ground-based blind near-infrared searches exist for the
  same classes: Palomar Gattini-IR (De et al., arXiv:1910.13319, doi:10.1088/1538-3873/ab6069), which found heavily
  reddened, optically missed novae (De et al., arXiv:2101.04045, doi:10.3847/1538-4357/abeb75), and VVV searches for
  eruptive young stars (Contreras Peña et al., arXiv:1602.06267, doi:10.1093/mnras/stw2801; Lucas et al.,
  arXiv:2401.14471, doi:10.1093/mnras/stad3929). These were found by an AI review of this record, not by the
  search's novelty check. The dwarf-nova nature of ASASSN-14ky was already clear from ASAS-SN.
- **New, as far as these searches found.** (1) A blind, catalogue-free, pre-registered search of SPHEREx deep-field
  daily stacks, with nulls, injections and a frozen rule. (2) A worked example, in SPHEREx daily stacks, of a known
  pitfall: a whole-period per-point baseline erases transients bright for more than about half the baseline, and
  fast-declining injection templates do not reveal it (the methods literature was not searched). A second one, in
  the post hoc variant: for a very bright line-emission source, error inflation flattens the matched-filter
  statistic over the PSF core and the position veto rejects it. (3) Epoch-dependent, sign-symmetric, point-scale D3
  excursions that dominate the false positives in this field; SPHEREx's own documentation of known artefacts was not
  checked, so this may be a known effect. (4) A SPHEREx-observed 2026 outburst of ASASSN-14ky (modest). Nothing
  here is an astrophysical discovery.

## 8. Files

All files under `files/` are listed below with their sha256, written by script. Columns of the three derived CSV
tables are named in plain words; `rates_frozen.csv` keeps the project's column names, explained below. µJy values are
fluxes above the reference.

- `files/rule_v1.json`: the frozen rule, byte-identical to the project's file (sha256 effedab2…). It holds the
  thresholds, veto parameters, null counts, completeness per template, the sha256 of the code and input files, the
  rule text, the pre-freeze amendment and the disclosures.
- `files/rule_ph1.json`: the frozen rule of the post hoc variant PH1, byte-identical to the project's file.
- `files/passes_frozen.csv`: the 22 passes of the frozen rule (identifier, position, group, S, window, PSF amplitude,
  cluster size, SW and MW window means, detectors with ≥ 3σ samples, the largest share of window χ² from one detector
  location and from one wavelength bin, automatic class, final class). Catalogue columns of the project's table are
  removed.
- `files/passes_ph1.csv`: the 21 PH1 passes, same columns.
- `files/excursions_7.csv`: the 7 unexplained excursions: the search's PSF values and the check's aperture
  photometry (D3 excess and Z with two backgrounds, D2/D1/SW Z, random controls, detector-cell share, verdict).
- `files/rates_frozen.csv`: completeness and 95 % rate limits for all 77 injected templates, byte-identical to the
  project's file (columns: type, amplitude, duration, number of injections, C_inj, C_eff, ΔT in years, number
  observed, R95 per deg² per yr, R95 per LMC per yr, reference wavelength, ν L_ν at the LMC); its n_obs column is 0
  in every row by the search's judgment (section 4.5).
- `files/fig1_search_summary.png`: the search's summary figure (Figure 1), byte-identical to the project's file.
- `files/fig2_check.png`: the check's figure (Figure 2), byte-identical to the project's file.
- `files/make_tables.py`: the script that wrote the three derived CSV tables from the project's result files
  (`python3 make_tables.py <project root> <output folder>`).

The search's code is not shipped: it contains local paths, and its byte hashes are frozen in `files/rule_v1.json`.
Its shared photometry library `sdlib.py` (L2 reader, ePSF matched filter, injections) is shipped in the published
SPHEREx afterglows record (sci:sha256:af7bba5062929c8fa0a6f42a161dd15c00c047ac3cd1aa6fa39399e4c6032a19,
`files/repro/code/spxdeep/sdlib.py`), in a copy with local paths redacted; that record's code manifest gives the
original sha256 7b5fbb6f6a5a0efbd7807226adde4b164284a6bb98273fb139da3e4cc98276b8, the same as in `files/rule_v1.json`.
A full re-run reads about 2.3 TB of byte ranges from the public L2 files.

SHA256 (written by script):

```
d8a88d47f831064a25f3ddadcd84888a4f57c09a5212c148b116fc89d8864a2b  files/excursions_7.csv
39f933374b9688ef9ae1d47aa7d79b6807d7dca305fabeeb6b658e9d201b364f  files/fig1_search_summary.png
5eeac3ec031ce4e82f9e0e5b801857c31f9f501557bdb5ffb86b6cfebfd49480  files/fig2_check.png
2498c9ab5a1283baf2acd96b4aa632b58e7d1f0811c3ecbd9a75c88c90fbba69  files/make_tables.py
14e2c0d18bb1d717224f0d55a981f71b9c3591aaec97d7da2b4514f0ff274723  files/passes_frozen.csv
d43f0419a903a0e64a39376671c7f859cd55125ad4766ffd417f88a5f93073d7  files/passes_ph1.csv
7d37824683086d900b8e3cbe971d5314dda80f31c67c3c827bab8b25ff45c1f4  files/rates_frozen.csv
38843895deb1af45e78eb3c7f45b91126c8d4e266dcd196d2002158fa7433a7c  files/rule_ph1.json
effedab2ea2104cc3de2e233909883c023c34e9f6f79b397399daf504afefcdc  files/rule_v1.json
8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478  LICENSE
```

## 9. Data sources and provenance

| Source | Used for | Access | Shipped here |
|---|---|---|---|
| SPHEREx L2 spectral images (IRSA) | all photometry | anonymous HTTP byte-range reads of IRSA's public cloud copy; file lists from the project's IRSA-derived exposure index (search) and IRSA TAP `spherex.obscore` (check) | only own computed values and figures |
| Gaia DR3 (IRSA TAP `gaia_dr3_source`) | f_disc, the share of LMC members inside the disc | query cut `phot_g_mean_mag > 16 AND phot_g_mean_mag < 19 AND (parallax IS NULL OR parallax < 5*parallax_error) AND SQRT(POWER(pmra-1.85,2)+POWER(pmdec-0.30,2)) < 0.9`, 2026-11-28 20:22:48 UTC | one derived number (0.0326) |
| VSX and Gaia DR3 variability (VizieR, CfA mirror) | known-variable matches | cone of 2.25 deg at RA 81.7138, Dec −62.7909: `B/vsx/vsx` (2026-11-28 20:09:34 UTC, sha256 7347776c4f448d83b40c083e649abce0dbca7b37642f343c02035e5cd669250c), `I/358/vclassre` (20:09:36 UTC, sha256 7ea40ef5170fd3696f8b7734ab9d2dc7f261a7ae8de2e6f96828115e321434e6), `I/358/vari` (20:09:38 UTC, sha256 f654b72c29e76ecdabd2e1411f22a866eb68efdafb59f50d66507839b220454b) | no rows; one name and type quoted in text |
| Per-candidate cones: Gaia DR3, 2MASS, VMC DR6, CatWISE2020, AllWISE (VizieR, CfA mirror); SIMBAD (Harvard mirror TAP) | classification of passes | xmatch code of the search, 1 December 2026; answers kept in the project's results folder | no rows; one Gaia DR3 identifier quoted |
| OGLE OCVS identification files (OGLE-IV LMC classes, OGLE-III LMC long-period variables) | known-variable matches | anonymous FTP from the OGLE archive, 2026-11-28 20:09:15-20:09:33 UTC; sha256 of each file in the project's fetch log | nothing |
| Transient Name Server | known transients in the disc; AT 2026hnf position and discovery date | public search CSV, cone of 8,100″ at the disc centre (2026-11-28 20:09:42 UTC, sha256 4767a21402b8ffc2acb72fdf58b5257f1b32f0d73d84f2c23c2e49cc859c6bfc) and 60″ at AT 2026hnf (20:09:48 UTC, sha256 6dd966474db237a8c414843d497f5933268022386cafbfba310e0de20db5a18d) | object names; the position and discovery date of AT 2026hnf inside `files/rule_v1.json` |
| JPL Small-Body Identification API | asteroid check | `https://ssd-api.jpl.nasa.gov/sb_ident.api`, 1 December 2026 | nothing |
| ASAS-SN Sky Patrol v2 | light curve of ASASSN-14ky | Sky Patrol client, 1 December 2026 | nothing; outburst dates quoted in text |
| arXiv metadata, NASA ADS | prior art | local copy of arXiv metadata; ADS API | nothing |

To re-fetch a restricted input, repeat the query above at the provider. No account or login was used for any
astronomical data; the NASA ADS literature queries used the project's ADS API key.

## 10. Use of AI

AI agents (Claude Code) did all of this work. One agent designed and ran the search, wrote the rules and the notes
(28 November to 1 December 2026). A separate agent of the same kind, launched by the project's own session and told to
find errors, did the adversarial check with its own code and photometry (1 December 2026). It is an internal check,
not an independent replication or peer review. A drafting agent of the SCI publishing hub (Claude Code, model
claude-opus-5-5) wrote this record from the project's notes and result files on 7 December 2026, built the three
derived tables with `files/make_tables.py`, and re-ran the arXiv-metadata query of section 7. Two further AI agents of
the hub reviewed the draft against the project's files; their corrections, checked against those files, are applied
here. No person reviewed this record before publication. The publishing hub signs and publishes it under the
owner's standing authorization.

## 11. Acknowledgements and third-party sources

Provider texts, verbatim, as given in earlier records of this project:

- "This research has made use of the NASA/IPAC Infrared Science Archive, which is funded by the National Aeronautics
  and Space Administration and operated by the California Institute of Technology."
- "This publication makes use of data products from the Spectro-Photometer for the History of the Universe, Epoch of
  Reionization and Ices Explorer (SPHEREx), which is a joint project of the Jet Propulsion Laboratory and the
  California Institute of Technology, and is funded by the National Aeronautics and Space Administration." Data sets:
  SPHEREx DR1 Spectral Images (doi:10.26131/IRSA678); SPHEREx Quick Release 3 Spectral Images (doi:10.26131/IRSA662).
- "This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
  processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national
  institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Credit:
  ESA/Gaia/DPAC (Gaia Collaboration, Prusti et al. 2016; Gaia Collaboration, Vallenari et al. 2023). Gaia data are
  distributed by ESA under CC BY-NC 3.0 IGO; no Gaia column is in this record.
- "This research has made use of the SIMBAD database, operated at CDS, Strasbourg, France" (Wenger et al. 2000).
- "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI :
  10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS; 143, 23"
  (Ochsenbein et al. 2000).
- "This research has made use of the International Variable Star Index (VSX) database, operated at AAVSO, Cambridge,
  Massachusetts, USA." (Watson et al. 2006).
- "This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project of the
  University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology,
  funded by the National Aeronautics and Space Administration and the National Science Foundation."
- "This publication makes use of data products from the Wide-field Infrared Survey Explorer, which is a joint project
  of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of
  Technology, and NEOWISE, which is a project of the Jet Propulsion Laboratory/California Institute of Technology.
  WISE and NEOWISE are funded by the National Aeronautics and Space Administration." (AllWISE; CatWISE2020: Eisenhardt
  et al. 2020 and Marocco et al. 2021, as IRSA asks.)

From the SCI hub licence notice (sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544):

- JPL, in the form JPL requests: "NASA/JPL Solar System Dynamics. Data retrieved on 2026 December 1. Small-Body
  Identification API. https://ssd.jpl.nasa.gov".
- ASAS-SN asks users of its light curves to cite Shappee et al. (2014) and Kochanek et al. (2017).

Providers with no acknowledgement text in earlier records, named with their terms pages: the VISTA survey of the
Magellanic Clouds (VMC DR6, ESO; https://archive.eso.org/cms/eso-data-access-policy.html), answered through VizieR;
the OGLE project (https://ogle.astrouw.edu.pl), whose identification files were used for matching only; and the
Transient Name Server (https://www.wis-tns.org), of which only object names and one position and date are used. The
SCI hub's licence notice (sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544) restates the
terms of Gaia, VSX, SIMBAD and VizieR; this record ships no rows or columns from them.

## References

- Doré, O., et al. 2014, arXiv:1412.4872 (SPHEREx science case and survey design).
- Pietrzyński, G., et al. 2019, arXiv:1903.08096, doi:10.1038/s41586-019-0999-4 (LMC distance, 49.59 kpc).
- Eisenhardt, P. R. M., et al. 2020, ApJS 247, 69, doi:10.3847/1538-4365/ab7f2a (CatWISE2020).
- Marocco, F., et al. 2021, ApJS 253, 8, doi:10.3847/1538-4365/abd805 (CatWISE2020).
- De, K., et al., arXiv:1910.13319, doi:10.1088/1538-3873/ab6069 (Palomar Gattini-IR survey).
- De, K., et al., arXiv:2101.04045, doi:10.3847/1538-4357/abeb75 (reddened novae from Palomar Gattini-IR).
- Contreras Peña, C., et al., arXiv:1602.06267, doi:10.1093/mnras/stw2801 (eruptive young stars in VVV).
- Lucas, P. W., et al., arXiv:2401.14471, doi:10.1093/mnras/stad3929 (the most variable VVV sources).
- Akeson, R., et al. 2026, ApJS 285, 67 (arXiv:2511.15823; SPHEREx image and spectrophotometry processing).
- Karambelkar, V. R., et al. 2026, ApJL 1000, L8, doi:10.3847/2041-8213/ae4aa9 (arXiv:2602.07129).
- Mroz, P., et al. 2016, ApJS 222, 9, doi:10.3847/0067-0049/222/1/9 (arXiv:1511.06355; LMC nova rate).
- Kozlowski, S., et al. 2013, AcA 63, 1 (arXiv:1301.3909; supernovae in OGLE-IV Magellanic Bridge data).
- Masterson et al. 2024, ApJ 961, 211; Myers et al. 2024, ApJ 976, 230; Tran et al. 2024, MNRAS 530, 2076;
  Karambelkar et al. 2025, ApJ 993, 109 (WISE Transient Pipeline results).
- Meisner et al. 2023, AJ 165, 36 (unTimely); Kang et al. 2026, ApJS 284, 59.
- Jencson et al. 2019, ApJ 886, 40 (SPIRITS).
- Riebel et al. 2015, ApJ 807, 1 (SAGE-Var); Zivkov et al. 2020, MNRAS 494, 458 (VMC YSO variability).
- Gaia Collaboration, Prusti, T., et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272.
- Gaia Collaboration, Vallenari, A., et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940.
- Wenger, M., et al. 2000, A&AS 143, 9, doi:10.1051/aas:2000332 (SIMBAD).
- Ochsenbein, F., Bauer, P., & Marcout, J. 2000, A&AS 143, 23, doi:10.1051/aas:2000169 (VizieR).
- Watson, C. L., Henden, A. A., & Price, A. 2006, Society for Astronomical Sciences Annual Symposium 25, 47 (VSX).
- Shappee, B. J., et al. 2014, ApJ 788, 48, doi:10.1088/0004-637X/788/1/48 (ASAS-SN).
- Kochanek, C. S., et al. 2017, PASP 129, 104502, doi:10.1088/1538-3873/aa80d9 (ASAS-SN).
- Related records of this project: SPHEREx afterglows
  (sci:sha256:af7bba5062929c8fa0a6f42a161dd15c00c047ac3cd1aa6fa39399e4c6032a19), which ships the search's photometry
  library; the Gaia DR4 nova pre-registration (sci:sha256:15bd7dbd44cbadf433772365cc09cab6a863303f7eb639d7e1d1468b3a3d6358),
  whose section 3 describes the project's targeted measurement of the AT 2026hnf precursor that this blind search did
  not recover.
