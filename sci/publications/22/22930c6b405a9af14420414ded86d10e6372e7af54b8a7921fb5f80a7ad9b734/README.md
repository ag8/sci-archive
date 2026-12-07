# Gaia clock-astrometry methods tested on pre-DR4 mocks: exact photocentre identity for point-like clocks; 0 false dark flags in 1,393 independent mocks, but white-dwarf impostors; 42 phenomena ranked

> **What this is.** A methods record. It collects five method notes of the project behind the Gaia DR4 two-clock
> pre-registration (sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5). AI analysis lanes
> wrote them on 21 November 2026, before Gaia DR4. Independent AI verifiers checked them the same day, except for the
> N-clock algebra of item 1, which had no check by the project's verifiers: the AI agent that drafted this record
> re-derived it, and two AI review agents of the publishing hub re-derived it again before publication. **No Gaia DR4
> release data are used, and nothing here is a detection.** The mocks and injection tests use ESA's public Gaia DR4
> prerelease epoch astrometry of 12 sources (June 2026) for the noise curve, the injection tracks and the colour
> factors. The real-data checks use Gaia DR3 counts, epoch photometry, non-single-star (NSS) orbits and FLAME radii.
> This record was drafted on 7 December 2026 from the project's files of 21 November, five days after DR4 opened,
> while the project held DR4 data (Section 6).
>
> **Main results.** (1) For any number N of independent clocks, each a point at Gaia's resolution, the flux-weighted
> light centre obeys C(t) - C0 = sum_c kappa_c(t) D_c exactly. Pairwise separations need no light ratios, and for
> three clocks with no third light the light fractions follow from the three D vectors alone. (2) For an eclipsing
> binary with an astrometric outer orbit, the eclipse-indexed shift is D(t) = lambda u(t) with lambda = l/(l - q), so
> the companion's light fraction l comes from astrometry, the parallax and the eclipsing pair's mass, without spectra.
> The dark/luminous decision then compares l with main-sequence companions of the orbit's mass, and so needs a host
> mass. The project's full test rule gave 0 false "dark" flags in 1,393 gated independent verifier mocks of luminous
> companions (95 % upper limit 2.2e-3), and 0 in 3,466 when the lane's 2,073 mocks, which share the test's own
> assumptions, are pooled. White-dwarf binaries can pass as dark, at a rate comparable to or above that of true
> neutron-star or black-hole flags. (3) Provisional: on DR4 mocks the pipeline's photometric flux deficits kappa carry
> per-transit errors that its own Monte Carlo under-states. These shrink fitted amplitudes |Delta| by about 3-10 % in
> the three mock systems where this was measured (CzeV1254, TGV-119, TGV-62); it is untested for the other five. (4)
> With clock 1 known exactly (as if the catalogue model were right), a blind search for a second eclipse clock in
> Gaia's sparse photometry recovers it in 12.5 % of known 2+2 targets at simulated DR4 epochs when clock-1 points are
> masked, and in 28.5 % if clock 1 is subtracted perfectly (a ceiling), at false-alarm probability (FAP) 0.01. The DR3
> catalogue period is right for only 46 of 78 known 2+2 systems, so real recovery will be lower. (5) A ranked list of
> 42 time-variable or known-schedule phenomena, with mock forecasts; the highest-ranked proposal that no project lane
> covered is flare-clock astrometry of unresolved M-dwarf binaries (forecast about 1-3k binaries at S/N > 5).
>
> **Main caveats.** All yields, powers and S/N values are forecasts made before DR4. Item (3) is unconfirmed on real
> data: whether the kappa errors are real or come from the mock generator is open. The N = 3 light fractions hold only
> for a response that is the same for every clock, and only if every star in the blend belongs to a clock: third
> light cannot be detected from the D vectors and biases all three fractions without warning. The pulsar-timing
> forecasts of item (5) were made with a frozen helper that the project found on 7 December can fail to converge at
> the targets' eccentricities; re-checked with a converged solver, they do not change (Section 4.5).
>
> **Pre-registration.** The darkness screen, the blind 2+2 census and the flare-clock and pulsar-timing tests are
> registered secondary tests in de487d9a (its plan App. J, App. I and App. K S6). This record gives their method basis
> and pre-DR4 validation. TK1/TK1b (the pulsar-timing tests) were run on Gaia DR4 on 7 December 2026 at 10:04 UTC,
> 47 h after their registered T0 + 72 h deadline; the project has checked their outcome, which is reported in the
> project's second full-list addendum (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271), not here. This record reports no DR4 outcome of any of these
> tests.

## 1. Question

"Clock-indexed" astrometry fits the epoch positions of an unresolved source against a known time base, a "clock":
the eclipses of a binary, a pulsation, flares, or an ephemeris from radio timing. When one star of an unresolved
system varies on its own clock, the light centre moves along the line to that star. The project's main test uses two
eclipse clocks in 2+2 quadruple stars (de487d9a; binding result sci:sha256:a45851cd7644d23c421f7d77a2ad25339a36277c64c6546415e1046362127682).
This record asks five method questions around it:

1. Does the two-clock model extend to more clocks, and what can three clocks give?
2. Can eclipse-indexed astrometry plus an astrometric orbit tell whether an eclipsing binary's companion is dark?
3. How do errors in the photometric flux deficits kappa bias the fitted amplitudes?
4. Can the second clock be found blind in Gaia's own sparse photometry?
5. Which other time-variable or known-schedule phenomena are worth trying in DR4?

## 2. Data

- **Mocks.** The project's simulated DR4 epoch astrometry and photometry: real predicted DR4 transit times and scan
  angles from the project's scan-law predictor, and the per-CCD noise curve of ESA's public DR4 prerelease (epoch
  astrometry of 12 sources, June 2026). Items 2, 3, 4 and 5 rest mainly on these. The signed-clock injections of
  item 1 use 8 real prerelease tracks, and the chromatic term of item 5 uses the prerelease's real colour factors
  (1,008 transits). None of the 12 prerelease sources belongs to any registered sample (de487d9a).
- **Gaia DR3.** Counts from the Gaia archive (TAP): the 870 DR3 VIM (variability-induced mover) solutions; 478 DR3
  eclipsing binaries with astrometric orbits and 1,143 with acceleration solutions. The darkness-test triage used the
  DR3 NSS orbits and FLAME radii of those 478. The census rehearsal used DR3 epoch photometry of 3,293 eclipsing
  binaries with G < 15 (3,135 gave a usable search) from 70 randomly chosen ESA bulk-download files. Queries and
  re-fetch routes are in Section 9.
- **Other.** The Kepler eclipsing-binary catalogue (Kirk et al. 2016) as a list of 795 single eclipsing binaries for
  real-data nulls on their Gaia DR3 photometry; TESS light curves and cutouts (MAST) to vet candidate second clocks.
- **No Gaia archive row or column is shipped.** The shipped tables hold identifiers and values computed by the project
  or by this record (Section 8).

## 3. Methods

Each note comes from one or two analysis lanes (AI agents, each working in its own folder) and, except for item 1's
algebra, one or two independent AI verifiers that wrote their own code. All lanes and verifiers ran on 21 November
2026, before Gaia DR4.

| item | lane (project folder) | independent check | registered in de487d9a |
|---|---|---|---|
| 1. N-clock model | `wp_multiclock` | **none for the algebra**: the verifier checked the lane's other claims; its review and log record no check of the algebra. Re-derived by this record (`files/nclock_algebra_check.py`) and by the hub's review agents | VIM eclipsing binaries as a DR4 positive control: exploratory, no runner (plan Sec. 8.10) |
| 2. darkness test | `wp_longshot/darkcomp`, `wp_galaxy/darkscreen` | `docs/longshot_verify/dark-companion`, `docs/galaxy_verify/darkscreen` | secondary (App. J); X7 exploratory (Sec. 8.10) |
| 3. kappa errors | `wp_longshot/orbplx` | `docs/longshot_verify/orbital-parallax` | the per-system c_EIV factor of H8 (App. F) |
| 4. blind second clock | `wp_longshot/blindsearch`, `wp_census` | `docs/longshot_verify/blind-search`, `docs/orbits_census_verify/census` | secondary blind 2+2 census (App. I); X3 (Sec. 8.10) |
| 5. 42 phenomena | `wp_galaxy/tickets` | `docs/galaxy_verify/tickets` | TK1 and TK2 secondary, the rest exploratory (App. K S6) |

What this record added (on 7 December 2026): an independent symbolic and numerical re-derivation of the algebra of
items 1, 2 and 3 (`files/nclock_algebra_check.py`, 24 of 24 checks pass); a recomputation of the item-3 summary
statistics from the lane's mock table (`files/kappa_eiv_summary.py`); the 42-row table with the verifier's outcome
added per row (`files/build_ticket_ranking.py`); a figure; and a title-and-abstract search of the arXiv metadata for
prior art (Section 7). Nothing here was frozen in advance; no rule in this record was pre-registered.

## 4. Results

### 4.1 The model extends exactly to N clocks (item 1; algebra re-derived only by AI agents of the publishing side)

**Equation.** Let clock c (c = 1..N) be a set of stars that share one time base and sit, at Gaia's resolution, at one
point R_c: an eclipsing pair, a pulsating star, or a flaring star. Its signed flux deficit dF_c(t) is positive in
eclipse and negative at pulsation maximum. Constant light (a "third light") sits at R_3. Then the flux-weighted light
centre obeys, exactly and without linearisation,

    C(t) - C0 = sum_c kappa_c(t) D_c,   kappa_c = dF_c / F(t),   D_c = C0 - R_c,

where C0 is the out-of-event light centre and F(t) the total flux. This is an identity for the flux-weighted
photocentre. Gaia measures the light centre only through its image response, which may be below 1 and may differ
between configurations (below). Three identities follow:

- **Separations need no light ratios:** D_i - D_j = R_j - R_i for any pair of clocks. For N = 2 this is the two-clock
  Delta of the main test.
- **Light-weighted sum:** sum_c l_c D_c = -l_3 D_3, where l are out-of-event light fractions and D_3 = C0 - R_3.
- **Three clocks, no third light:** the light fractions are the barycentric coordinates of C0 in the triangle of the
  three clock positions. From the D vectors alone, l_A = (D_B x D_C) / S, l_B = (D_C x D_A) / S,
  l_C = (D_A x D_B) / S, with S the sum of the three cross products. This needs every star of the blend to belong to
  one of the three clocks: a non-variable companion, or a pulsator's non-pulsating partner, is third light. Third
  light cannot be detected from the D vectors. The formula then still returns the barycentric coordinates of C0,
  which sum to 1 but are not the clocks' light fractions; if the constant light sits at one clock's position, that
  clock's fraction includes it.

**Check (AI agents only).** `files/nclock_algebra_check.py` derives the equation symbolically for three variable
clocks plus a constant component and confirms the identities (output in `files/nclock_algebra_check_output.txt`).
Two properties the lane did not state also follow. The N = 3 light fractions do not change under a common linear
amplitude response (D -> c D, tested for c = 0.5, 0.725 and 1.3) or a rotation of the frame. They change when the
response differs between clocks: per-clock factors 0.9, 0.7 and 0.8 turn (0.4, 0.4, 0.2) into (0.351, 0.451, 0.197).
The response is not known to be common. The project's Hipparcos analysis (a separate record, not yet published) finds
a response that depends on separation and solution type (in Hipparcos, not Gaia: 0.78-0.82 below 2 arcsec and
0.60-0.61 beyond for pairs that Hip2 solved as double stars, 0.35 for photocentre solutions). The project's DR4
addendum (sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d, exploratory Section 5) puts
Gaia's amplitude scale at about 0.75-0.80 and finds that it differs between systems (TGV-62 about 0.83, TGV-80 about
0.55). It also finds that eclipse-locked shifts in DR4 line up with the axis along which Gaia's images of the source
are stretched; whether they are separations or an effect of blends or third stars is open. So the common-response
condition matters. The light fractions are undefined when the three positions are collinear. Before publication,
two AI review agents of the publishing hub re-derived the equation and identities independently and found them
correct; no analysis-side verifier did.

**Lane mock.** In the lane's three-clock mock (two eclipsing pairs and a high-amplitude delta Scuti star, TGV-62 DR4
transit geometry) the light fractions 0.40/0.40/0.20 were recovered with 16-84 % ranges 0.354-0.442, 0.380-0.420 and
0.175-0.229, and the separations to about 0.35-0.47 mas (sd). Figure 1 shows the same geometry with simulated errors.

**Figure 1** (`files/fig_three_clock_geometry.png`). Left: the three-clock example geometry (C0 at the origin, each
clock at R_c = C0 - D_c); the light fractions are the barycentric coordinates of C0. Right: simulated recovery of the
light fractions with an illustrative 0.3 mas error per D component (20,000 draws; not a Gaia noise model).

**A signed (pulsator) second clock.** The frozen two-clock fitter, used unchanged as a library, already accepts a
kappa that changes sign. Lane: median recovered |Delta| 10.03 mas for 48 injections of 10 mas on 8 real DR4-prerelease
tracks. Verifier, with its own settings: 15.12 mas for 15 mas (18 fits on 6 tracks); one track had no sensitivity and
one had mean pull^2 6.3. The verifier noted that equal null and injected pulls are expected by construction for a
linear model with exact kappa, so they are not evidence. The package's kappa split clips fractions to [0, 1]
(`kappa.py`, two places, confirmed by the verifier), so a pulsation clock needs a code change there.

**A ready-made DR4 positive control.** Of the 870 Gaia DR3 VIM solutions, 759 are eclipsing binaries (TAP recount by
the verifier). Their predicted DR4 single-clock S/N exceeds 10 for 757 (752 after inflating the DR3 errors by the
solutions' own goodness of fit). The DR4 single-clock D of these sources should reproduce their DR3 VIM vectors (after
scaling by F0/F_ref). An ideal Fisher forecast over-predicts the real DR3 VIM S/N by a median factor of 1.16 against
DR3 formal errors; the verifier corrected this to 1.58 (16-84 %: 1.02-2.74). This control is listed in de487d9a as
exploratory with no runner, and it has not been evaluated. DR4 itself carries DPAC VIM solutions for 3,229 eclipsing
binaries (the project's EBC-9 record, sci:sha256:17f4cb99377b1f5ee8ba6c66480dea1e71a1cac279d41bb0850749c9ee8c75e9),
so a larger comparison set exists.

**Pulsator candidates refuted.** The lane's TESS search for a second (delta Scuti-like) clock in VIM eclipsing
binaries gave 4 tier-A and 4 tier-B systems. Pixel-level localisation by the verifier put 7 of the 8 second clocks on
neighbours 13-98 arcsec away, inside the TESS photometric aperture. The eighth (1986902109372015872) is on target but
is a second contact binary (EW), not a pulsator; it remains a 2+2 candidate on the project's hunt list. Two DR3 VIM
sources that are genuine short-period pulsators (1346168202268203904, 531334222419060224) were confirmed on target.
Lesson: any TESS-based second-clock claim needs a pixel-level localisation step.

**Sensitivity (forecast).** An ideal Fisher estimate at G 12 with 88 usable transits and l_2 = 0.5 needs |Delta| of
about 4 mas at S/N 5 for a 10 ppt second clock and 1.5 mas for 30 ppt. The lane divides by about 2.5 for production
pipelines (TGV-62 calibration; pessimistic factor 4); the verifier puts the production pipeline's loss at 2.4-5 and a
lean model's at about 1.6-3.5. Only second clocks of about 10 ppt or more look useful in DR4. One untested idea from
the lane: split a multimode pulsator's kappa into frequency groups and fit one D per group; equal D values place all
modes in one star.

### 4.2 A darkness test for eclipsing binaries with astrometric outer orbits (item 2)

**Physics (exact for a companion of constant flux; re-derived in `files/nclock_algebra_check.py`).** Let an eclipsing
pair A have a companion C with out-of-eclipse light fraction l and mass fraction q = M_C/(M_A + M_C), on a relative
orbit rho(t). Then the eclipse-indexed shift is D = l rho, the light centre orbits the barycentre as u = (l - q) rho,
and at a transit with kappa_k = F_ref/F_k - 1 the light centre sits at [(l - q) + kappa_k l] rho from the barycentre.
So D(t) = lambda u(t) with lambda = l/(l - q). A dark companion gives D = 0 at every transit, whatever the orbit.
With the orbit's angular size, the parallax and the eclipsing pair's mass, l and M_C follow without a mass-luminosity
relation for the companion. The project's screen fits one angle psi, with (l - q, l) proportional to
(cos psi, sin psi), because lambda diverges when l is close to q; psi between 0 and 45 deg is unphysical (it needs
q < 0). The flux at which the light centre sits on the barycentre is l/q times the reference flux; this is the flux
factor of DPAC's DR4 VIMO orbit solutions (the verifier confirmed the definition in the DR4 data model).

**Test.** A profile-likelihood ratio between "dark" (l = 0) and "luminous" (the companion is one or more equal
main-sequence stars of the orbit's mass), profiled over that mass, a host mass-luminosity factor (0.9-1.1) and a
companion luminosity factor (0.5-1.0), with the orbit elements re-optimised and an injection check (an injected
luminous pair must be recovered). So the decision, unlike the measurement of l, uses main-sequence mass-luminosity
relations and a host mass. Classes: DARK, STRICT_DARK (also beats a four-star companion), LUMINOUS, UNPHYSICAL, and
INCONCLUSIVE otherwise.

**Mock validation.**
- False "dark" flags for luminous companions: 0 of 1,393 gated independent verifier mocks (single stars, equal and
  unequal pairs) under the full pipeline (95 % upper limit 2.2e-3 per system). These mocks depart from the test's
  assumptions: non-twin hosts, an independent mass-luminosity relation with scatter, 30 % evolved primaries, unknown
  extinction, physical eclipses. The likelihood-ratio rule alone flagged 1 of the 1,393 (an evolved host); the
  injection check vetoed it, so the injection check is required. The lane's own mocks gave 0 of 2,073 gated (single
  stars and equal pairs), but they share the test's mass-luminosity table, twin hosts and zero extinction, and the
  lane's campaign never ran the injection check. Pooled: 0 of 3,466 (95 % upper limit 8.6e-4).
- Power (gated): lane 0.83, 0.67 and 0.28 for dark companions of 7, 2.5 and 1.4 Msun; verifier 0.76-0.82, 0.61-0.72
  and 0.24-0.27. With the injection requirement, 2.5 Msun power is about 0.55-0.65.
- Four equal stars pass the equal-pair rule in 9-28 % of cases and the STRICT rule in 0 of 740 (the lane's mocks,
  recounted by the verifier; not simulated independently).

**What the verifier refuted or narrowed.**
- A "dark, more than 1.4 Msun" flag is not a neutron star or black hole. A companion that is itself a binary with a
  white dwarf passes as DARK: 7-9 % of M dwarf + white dwarf companions (total above 1.4 Msun) and 32-39 % of
  white-dwarf pairs in the verifier's mocks. The expected number of such impostor flags (about 0.07; P(at least one)
  about 9 %) is comparable to or larger than that of true neutron-star or black-hole flags (P(at least one) 2-4 %).
  The lane's compact-companion expectations use per-orbit rates from Shahaf et al. (2024; white dwarfs), El-Badry et
  al. (2024; neutron-star candidates) and Hallakoun et al. (2024; the deficit of massive white dwarfs).
- The errors of psi are not calibrated: |pull| > 3 in 4.5-10 % of the lane's mocks and 8-11 % of the verifier's,
  against 0.27 % for a Gaussian. Error control rests on the likelihood-ratio margin and the injection check.
- "1,000-2,300 DR4 systems with light fraction to +-0.02" used too small an error constant; corrected about 700-2,000.

**Forecasts and the DR3 screen (made before DR4; not checked against DR4).**
- DR4 eclipsing binaries with astrometric orbits: lane about 2,700 (5-95 %: 1,900-4,500); verifier's independent
  estimate 1,700-3,300.
- Of the 478 DR3 eclipsing binaries with orbits, the lane's triage left 7 "strictly dark" systems, 2 with useful DR4
  power. The verifier found the impostor flag (FLAME radius against half the pair's separation) biased by sqrt(2) for
  twin pairs; after correction up to 11 are strictly dark and 3 have useful power: 3448175740107527808,
  4476037933179174144 and 4503315407915781120 (the verifier's recount; the lane's output files were not regenerated).
  These three are de487d9a's exploratory item X7, which the project's stage 09 ran on 7 December (10:53 UTC); its
  outcome will be reported separately, not here.
- The watch target 4476037933179174144 is 1.15 mag brighter than the median of 205 DR3 eclipsing binaries of the same
  period and colour, which implies about 50-65 % third light and favours a luminous third star. Its "neutron star or
  black hole" label came from reading a contact-binary host as two main-sequence twins.
- The registered version (de487d9a, Sec. 22.7) took these corrections: only the black-hole class (3-sigma mass lower
  bound above 3 Msun) may be called a dark compact-object candidate; sigma_psi is multiplied by 1.4; the injection test
  is mandatory; the watch target is expected LUMINOUS.

V Pup, the brightest single target of this method, is treated in a separate project analysis (not yet published) and
not repeated here. Its registered DR4 rule H6 was evaluated in the project's stage 09 on 7 December; the outcome is
reported in the project's second full-list addendum (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271).

### 4.3 Errors in the flux deficits kappa bias amplitudes low (item 3; provisional)

**Lane (DR4 mocks; kappa compared on 8 systems x 10 mocks; the orbital-parallax precision runs count only mocks the
frozen pipeline detected).**
- The pipeline's kappa against the mock truth: kappa^2-weighted scale median 0.97 (16-84 %: 0.81-1.03); per-transit
  residuals quoted as 11-56 % rms; the pipeline's own kappa Monte Carlo spread only 12-21 %.
- Errors-in-variables (EIV) shrinkage predicts the fitted bias: 0.925 predicted against 0.925 observed for CzeV1254,
  0.971 against 0.965 for TGV-119. The lane reads this as a 3-10 % low bias of |Delta|, and as a plausible cause of
  the forecast's -7 % |Delta| bias for TGV-62.
- Two Monte Carlo corrections failed (a refit mixture over the pipeline's kappa draws double-counts the photometric
  noise; a Berkson-type resimulation centred on the measured kappa returns no shrinkage), so the lane says shrinkage
  must be calibrated per system by injections.

**Verifier.** With zero astrometric noise, refitting data built with the true kappa using the pipeline kappa gives
orbital-parallax ratios (which scale with the fitted amplitude) with median 0.928 for CzeV1254 (rms 13 %) and 0.92
for TGV-62 (rms 21 %; one mock 0.61). Per
transit, the real kappa error against the Monte Carlo spread is 41 % against 30 % (CzeV1254) and 25 % against 14 %
(TGV-62), and 4.2 times for one TGV-62 mock. The Monte Carlo draws centre on a scale of 0.99 while the true scale is
about 0.94, so they cannot see the bias.

**This record's recomputation** (`files/kappa_eiv_summary.py` on the lane's `kappa_scale.csv`; output in
`files/kappa_eiv_summary_output.txt` and `files/kappa_eiv_summary.csv`):
- The scale reproduces: median 0.972 (16-84 %: 0.812-1.031) over 160 system-clock-mock entries.
- Per-transit residuals: median 0.223, 5-95 % range 0.017-0.483, full range 0.006-0.669; per-system medians
  0.052-0.478. We could not reproduce the lane's exact "11-56 %" from this file.
- The amplitude of a noise-free, single-clock fit made with the pipeline kappa is s/(s^2 + r^2) of the truth (scale s,
  relative residual r; checked in part F of the algebra script). Over all entries its median is 0.998 (16-84 %:
  0.944-1.021). It is lowest for CzeV1254 clock A (median 0.941) and TGV-62 (0.950 and 0.912). A kappa scale below 1
  partly cancels the attenuation. This crude proxy ignores the second clock and the other fitted terms, and it misses
  the shrinkage that full fits measured where both exist: TGV-119 gives 0.997 and 1.019 against a measured 0.965, and
  CzeV1254 0.941 and 0.984 against 0.925. It is a diagnostic only and is not evidence that the effect is small in the
  other systems.

**Status.** Provisional. Shrinkage was measured in three of the eight mock systems (CzeV1254 and TGV-119 by the lane,
TGV-62 by the verifier); it is untested for the other five. The lane and its verifier both say it is open whether the
kappa error model reflects real DR4 photometry or the mock generator. The registered mass test H8 already carries a
per-system c_EIV factor (de487d9a, App. F), so the caveat is not new for H8.

**Relation to d93e33c0.** The project's full-list result addendum
(sci:sha256:d93e33c0c2844b97d5ea7ad644cb22cab0570fdb7b2a40d3ec450ac3827d4e3d), in its exploratory Section 5, puts the
amplitude scale at about 0.75-0.80, so its separations are probably 1.25-1.35 times the raw values, and finds the
cause open. It reports that its pipeline injections recover 0.96 to 1.02, so the pipeline does not explain the
shortfall. A 3-10 % EIV shrinkage has the same sign but is smaller than that 20-25 % shortfall. Whether d93e33c0's
injection test bounds it depends on how the injections modelled kappa. Injections built on the pipeline's measured
kappa as truth cannot show EIV shrinkage (the lane's Berkson-type resimulation returned none, and part F of our
algebra check shows why), so such a test neither excludes nor supports the link. Injections with independently
simulated photometry would limit the shrinkage to the few per cent that 0.96-1.02 allows. The injections behind
0.96-1.02 (the project's twoclock part-B injection suite, re-analysed for d93e33c0) are not of the first kind: the
signal is built from the simulation's own clocks. In the rows that give 0.98 (27 injections at S/N 5 or more) and
1.02 (7 at S/N 10 or more) the pipeline measured kappa from separately simulated photometry (Gaussian, about 1 mmag
per transit at G <= 13) and split it between the clocks with a model carrying ephemeris and 20 % depth-scale errors;
the rows that give 0.96-0.97 used exact clocks. So that test can show the shrinkage caused by its own kappa errors and
finds at most a few per cent, but the size of those errors was not compared with the 11-56 % per transit of item 3,
and the samples are small. **EIV shrinkage is at most a possible partial explanation; the link is untested.**

**Side result: no test of the parallax zero-point.** Orbital parallaxes from eclipse-timing (light-travel-time) orbits
plus two-clock astrometry give an ensemble precision of about 0.19 mas (six candidate systems) or 0.23 mas (three
with published timing orbits), against a DR3 zero-point of about 0.02-0.04 mas; even perfect kappa and timing orbits
give 0.05-0.06 mas (verifier's Cramer-Rao floor). The prototype's own rehearsals are weak: a second CzeV1254 mock
missed its truth by about 5 sigma (1.61 +- 0.03 against 1.773 mas, effective sample size 1.02), and the showcase mock
fails the lane's own reporting rule (Delta chi^2 13.4 against 13.3). The two-clock fitter's orbit-mode
`dynamical_parallax_mas` is not independent of the Gaia parallax (its prior scales with it) and should not be quoted
as an orbital parallax.

### 4.4 A blind search for a second eclipse clock in sparse Gaia photometry (item 4)

**Method.** Take clock 1 from the Gaia eclipsing-binary catalogue model, mask or subtract it, and search the residual
G photometry for a second periodic eclipse with a leave-one-visit-out box statistic. False alarms are calibrated on
matched nulls or visit-aligned scrambles of real light curves. The recovery test below did not use the catalogue
model: it took clock 1 as known exactly.

**Recovery at simulated DR4 epochs with clock 1 known exactly (verifier's own search; the clock-1 ephemeris and
deficits are the simulation's truth; 270 known 2+2 targets and 1,620 matched nulls, 269 and 1,614 for the masked
row).**

| clock-1 treatment | FAP 0.01 | FAP 0.001 |
|---|---|---|
| true clock-1 deficits subtracted exactly (a ceiling) | 28.5 % (95 %: 24.7-32.5) | 17.8 % (14.6-21.3) |
| clock-1 points masked using the true deficits, no shape model | 12.5 % (9.8-15.5) | 4.8 % (3.2-7.0) |
| the lane's first pipeline | 0.7 % | 0 % |

Recovery is about 0 when clock 2 has fewer than 5 epochs deeper than 3 sigma (3 of 266) and 24-55 % when it has at
least 5. So sampling sets a limit, but the lane's first pipeline stopped about 20 times below it; the lane's "sparse
sampling kills it" was refuted as an attribution. In real data clock 1 comes from the catalogue, whose period is right
for only 46 of 78 known 2+2 systems in DR3 (and for 87.1 % of Kepler single eclipsing binaries), so real recovery
will be lower than in this table.

**Real-data checks (DR3 sampling).** On 795 Kepler single eclipsing binaries, with clock 1 masked using the DR3
catalogue model, the search's scores match the simulated null (median 2.95 against 2.92; 99th percentile 5.62 against
5.83; maximum 6.77 against 8.0). Second clocks injected into these real light curves were recovered at least as often
as in simulation (80 against 61 of 795). On the real DR3 photometry of known 2+2 systems it recovers 7 of 86 at
p = 0.01, but 22 of 86 also show high scores at a wrong period (14 after removing flagged points); a real run needs
flag cleaning, a BP/RP veto and harmonic folding.

**Census pipeline and DR3 rehearsal (`wp_census`).** A scalable version with an exact prefilter, real-residual
false-alarm calibration and five vetting checks was run on 3,293 DR3 eclipsing binaries with G < 15, of which 3,135
gave a usable search. It found 30, 4 and 0 candidates at per-source false-alarm probabilities 1e-2, 1e-3 and 1e-4,
against 31.35, 3.135 and 0.3135 expected (3,135 x FAP): a null, as expected for DR3. TESS showed no independent
second clock among 30 checked candidates and confirmed it in 6 of 6 known 2+2 controls. The verifier corrected the
name of the one known system recovered at 1e-3 (K22-TGV-45, through a 3/2 period alias, not K25-TGV-231) and found
exact score ties between unrelated periods in 15 of 31 DR3 candidates.

**Forecast (not run on DR4 data).** The lane forecast about 6 new 2+2 systems in DR4 (68 %: 1-17). The verifier
removed the 78 already known systems from "new" and found about two-thirds of the lane's efficiency: about 3-4 new
(68 %: 0-9 to 0-13), P(at least one) about 0.81, and P(at least one with astrometric S/N >= 5) 0.39-0.57. "Known"
means the project's 78 catalogued 2+2 systems, from the Kostov et al. TESS catalogues and the Zasche et al. lists; the
203 ZTF double-eclipsing candidates of Vaessen & van Roestel (2024) were not added as a list (at least four of them
are project targets and so are among the 78), so the count of new systems may be lower if more of their candidates
are real 2+2 systems. The 14 verifier issues were adopted in the registered census (de487d9a, Sec. 22.7 and App. I).
As of 7 December 2026 only the census's software gate G0 had run (the frozen census test suite passed 34 of 34
tests), besides the X3 step of the project's stage 09 (7 December, 10:53 UTC), which only exercises the search code
and had 0 sources to search; the census itself had not been run on DR4.

### 4.5 A ranked list of 42 clock phenomena for DR4 (item 5; forecasts)

The lane listed 42 classes of time-variable or known-schedule phenomena, each with a clock source, a forecast signal
against realistic DR4 noise, a usable number, prior art (22 ADS queries plus arXiv), DPAC overlap, and a subjective
score (payoff x probability x uniqueness). For classes no project lane covered it ran injection-recovery mocks on real
predicted DR4 transits with the prerelease noise curve times 1.5. The table, with the verifier's outcome added per
row, is `files/ticket_ranking_42.csv`. **Every number in it is a forecast or a subjective score.**

Proposals that survived the mocks, with the verifier's corrections:

| ticket | idea | lane forecast | verifier |
|---|---|---|---|
| T4 flare clock | which star of an unresolved M-dwarf binary flares, and the separation vector, from flare transits; per-CCD photometry as an intra-transit clock | 2,000-5,000 binaries at S/N > 5; per-CCD chromatic term mandatory (9-17 % false positives without it) | plausible but overstated: **about 1-3k (central about 2.4k)** once the image-fit response, blend jitter and chromatic penalty are included; mostly 50-200 mas pairs; the chromatic term is mandatory (real colour factors give a 0.19-0.40 mas spurious shift at kappa = 1) |
| T2 timing orbits | reflex orbit of the Be star in PSR J2032+4127 / MT91 213 with the radio-timing ephemeris (periastron 2017-11-13, inside DR4) | S/N 33; LS 2883 S/N 9; Cyg X-1 3.6 (MT91 213 and LS 2883: bare model, without the acceleration nuisance) | confirmed: S/N 32.8 at the lane's orientation, 26-30 median over orientations; mass ratio to about 10 % and total mass to about 25 %, not precise neutron-star and Be masses; LS 2883 9.4; Cyg X-1 3.2. The registered TK1 model adds an acceleration nuisance that costs about 2.2x: mock median S/N about 14.5 (de487d9a App. K S6.1) |
| T5 bright-star clocks | Algol's light centre jumps toward Algol C in primary eclipse | P(at least one deep-eclipse transit) 0.86 | conditional: 1.00 if the 2019.49 scan cluster is covered, but Algol may not be in the bright-star (VOsync) table (about 50 %), so about 0.4-0.5 |
| T3 symbiotics | accretion-state-indexed astrometry of T CrB | S/N 6.5; inclination +-2.3 deg | optimistic: signal-only S/N 4.9 (4.0-5.8), 3.1 if the hot fraction in G is 0.16; the inclination comes from the plain orbit, which DPAC publishes |

**Caveat on the timing forecasts.** The T2 forecasts were computed with the frozen helper `tk.kepler_E`. On
7 December 2026 the project found that this helper can fail to converge for eccentricities of 0.8 or more; both
targets are above that (e 0.98 for MT91 213 and 0.86987 for LS 2883, de487d9a App. K S6.1). Whether the pre-DR4
forecasts change was then checked: they do not. At the timing periastron the frozen solver converges on every
predicted DR4 transit of both targets; re-running the lane's T2 mock with a bisection solver gives the same S/N as the
frozen helper (MT91 213 32.7, LS 2883 9.13, Cyg X-1 3.63); the verifier's 32.8 came from its own Kepler solver; and
the project reports that no registered TK1/TK1b forecast, threshold or verdict changes. The defect bites only in fits
with a shifted periastron or eccentricity (the specificity test, the timing grid); it changes one registered design
sentence not used here ("a smooth 0.3 mas/yr^2 curvature passes the bare model in 2/12" becomes 0/12 to 1/12: 1/12
with the mock code's own uniform epochs, 0/12 on the predicted DR4 transit epochs).

Verified negatives (useful to others): starspot astrometry is not feasible in DR4 (photocentre rms 0.007-0.014 mas;
S/N 1.2-1.7 per star even with a perfect map); Betelgeuse's Great Dimming is not sampled (last predicted transit
2019.7695); AG Peg's 2015 outburst peak falls in a scan gap; Cyg X-1's node is out of reach (the lane's finding; the
verifier confirmed only the low S/N, 3.2, behind it). The "first flare located on a stellar disk" lottery was refuted
(0.76 %, not 2.3 %, and false alarms dominate at 3 sigma). Not rechecked: 31 of the 42 rows, the scoring weights, and
several secondary targets.

Registered in de487d9a (App. K S6): TK1 (the MT91 213 and LS 2883 timing orbits, with a spurious-orbit guard) and
TK2 (flare-clock rules: chromatic term always free; a null on at least 200 flare transits of isolated flare stars
with an S/N > 5 rate of at most 1 %; validation on 983 WDS M-dwarf pairs closer than 0.6 arcsec). The 983 validation
pairs have WDS coordinates only, no Gaia identifiers, and were not in the project's DR4 fetch queue (de487d9a, open
item O1). The flare count itself is exploratory. TK1/TK1b were run on Gaia DR4 on 7 December 2026 at 10:04 UTC, 47 h
after the registered T0 + 72 h deadline; the project has checked their outcome, which is reported in the project's
second full-list addendum (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271). TK2 had not started as of the project's inventory of 7 December. This
record reports no DR4 outcome of TK1 or TK2.

## 5. Controls and checks

| item | check | by | outcome | what it changed |
|---|---|---|---|---|
| 1 | symbolic and numerical re-derivation of the N-clock equation and identities | this record's drafting agent; then two AI review agents of the publishing hub | 24 of 24 checks pass; the reviews agree | adds two conditions: common response, non-collinear clocks; third-light caveat |
| 1 | signed-clock injections | lane; verifier rerun | 10.03 of 10 mas; 15.12 of 15 mas; one insensitive track | pulls equal by construction; kappa clipping needs a change |
| 1 | VIM counts; realism factor | verifier (TAP recount) | 759 of 870 confirmed; 757 (752) with S/N > 10 | realism factor 1.16 -> 1.58 |
| 1 | TESS second-clock candidates | verifier (pixel maps) | 7 of 8 on neighbours; the eighth a second contact binary | pulsator candidate list refuted |
| 2 | false "dark" flags; power | lane and verifier (independent mocks) | 0 of 1,393 independent (0 of 3,466 pooled); power reproduced within about 10-15 % | injection check mandatory |
| 2 | impostors; psi errors; counts | verifier | white-dwarf binaries pass as DARK; psi tails heavy; count 700-2,000 | only black-hole class may be called compact; sigma_psi x 1.4 |
| 3 | EIV bias; Monte Carlo coverage | lane; verifier | 0.925 predicted and observed (CzeV1254); Monte Carlo spread too small | provisional; per-system injection calibration needed |
| 3 | recomputation from the lane's table | this record | scale reproduces; "11-56 %" not reproduced exactly; single-clock proxy median 0.998 | the proxy misses the measured shrinkage; not evidence the effect is small |
| 4 | recovery with clock 1 known exactly; real-data null | verifier (own search) | 12.5-28.5 % at FAP 0.01; real null matches simulation | lane's attribution refuted |
| 4 | DR3 rehearsal; yields | verifier (own statistic and scrambles) | counts reproduce; yield 3-4 new, not 6 | 14 fixes adopted in the registration |
| 5 | MT91 213, Betelgeuse, AG Peg, starspots, flare count, lotteries | verifier | negatives confirmed; flare count 1-3k; disk lottery refuted | registered numbers corrected (TK1, TK2) |

The algebra script also checks the darkness-test relations (D, u, lambda, psi, the l/q flux factor) and the EIV
formula, including that Berkson-type errors do not attenuate.

## 6. Limitations

- **Timing.** The notes and their checks date from 21 November 2026, before Gaia DR4. This record was drafted on
  7 December 2026, five days after DR4 opened (2 December 2026, 11:00 UTC), while the project held DR4 data. Of the
  methods here, TK1/TK1b have been run on DR4 (7 December, 10:04 UTC; outcome reported separately, in
  sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271), and the census's software gate G0 has passed (a test of the frozen code, not a result).
  According to the project's files of 7 December, the blind 2+2 census proper (App. I), the darkness screen (App. J)
  and TK2 had not been run on DR4, and the VIM control has no runner. The project's stage 09, run on 7 December on a
  copy of the binding run's inputs (finished 10:53:54 UTC; the binding run itself untouched), also ran two exploratory
  entries named here: X7, the single-clock D of the three watch-list systems (outcome to be reported separately, not
  here), and X3, the census's exploratory entry, whose stage-09 step only exercises the search code on the photometry
  that run delivered and had 0 sources to search, so it is not a census run. The yields, powers and
  S/N values are forecasts from mocks whose noise model and image response may not match DR4; none has been
  compared with DR4 data in this record.
- Item 1's algebra had no check by the project's verifiers; only AI agents on the publishing side re-derived it. The
  model assumes each clock's light comes from one point at Gaia's resolution, that the deficits of overlapping clocks
  can be split, and a linear image response. For N = 3, every star must belong to a clock; third light biases the
  light fractions and cannot be detected from the D vectors. The project's own ZTF and Hipparcos analyses (separate
  records, not yet published) find responses below 1 that depend on separation, and d93e33c0 finds a Gaia DR4
  amplitude scale of about 0.75-0.80 that differs between systems; a response that differs between clocks biases the
  N = 3 light fractions.
- Item 2: the impostor channel (white-dwarf binaries) is as large as the signal channel for "dark, more than 1.4 Msun";
  the dark/luminous decision needs a host mass and main-sequence mass-luminosity relations, and the host mass sets the
  mass class; psi errors are not calibrated. The lane's mocks share the test's own assumptions; the independent
  verifier mocks are the stronger check.
- Item 3 was measured in three of eight mock systems and is unconfirmed on real data, and the mock rehearsals of the
  orbital-parallax prototype include a 5-sigma miss.
- Item 4: the recovery fractions assume clock 1 known exactly, while the DR3 catalogue period is right for only 46 of
  78 known 2+2 systems; the 2+2 fraction among eclipsing binaries (0.03-0.5 %) is an unverified prior; the DR4 tests
  used simulated sampling; only the null used a real catalogue clock-1 model.
- Item 5: the scores are subjective; 31 of 42 rows were not rechecked; flare-rate inputs are unsourced; the timing
  forecasts were re-checked after the `tk.kepler_E` convergence defect was found and do not change (Section 4.5).
- The prior-art search of this record covers titles and abstracts in an arXiv metadata copy, not full texts or ADS;
  Section 7 also draws on the overlap table of the project's published Correction 1 to de487d9a.

## 7. What is new and what is not

The project's published Correction 1 to de487d9a
(sci:sha256:699bbb2270be50ca7903e2e3348fc223c2e147bce424bb3de84b2ac2262a0755) gives a full overlap table, with
quotations, for the two-clock method; most of the works and SCI records cited below are in it.

- **Not new (item 1):** variability-induced motion (VIM) of a blend whose one component varies (Wielen 1996, as cited
  by the project; Pourbaix et al. 2003; Makarov & Goldin 2016, ApJS, in Kepler data; varstrometry of quasars, Hwang et
  al. 2020). Two simultaneous VIM signals from different stars were already separated in one Kepler blend, KIC 8462852
  (Makarov & Goldin 2016, ApJ 833, 78), the nearest precedent for more than one clock. TESS difference images already
  give one centre of light per eclipse set in multiply eclipsing systems (Powell et al. 2021; Kostov et al. 2021).
  DPAC's DR4 astrometric binary processing fits orbits and VIM together (Arenou et al. 2026, arXiv:2612.04623), and
  in DR4 it gives VIM solutions for 3,229 eclipsing binaries (the project's EBC-9 record, 17f4cb99). The vimbinary
  papers model orbit, pulsation and convection jointly (Sivkova et al., arXiv:2611.14690; Decin et al.,
  arXiv:2608.30641). Binnenfeld et al. (2026, arXiv:2611.08282) propose joint use of epoch photometry and astrometry
  for VIMs in DR4. Stecklum (2025, arXiv:2504.05401) uses photocentre shifts of a pair with a known separation to
  split a joint light curve. SCI records test a VIM flux model on Hipparcos (sciscape 388b217b) and pre-register a
  DR4 test of brightness-tied light-centre motion in unresolved pairs (d623adb3). The publishing hub's inventory sweep
  (an AI agent, 7 December 2026) rated the N-clock model a straightforward generalisation of VIM and the two-clock
  model; item 1's verifier did not test the algebra; the N = 3 light-fraction identity is elementary geometry.
- **Not new (item 2):** testing whether an astrometric companion is dark. Shahaf et al. (2019, arXiv:1905.08542;
  2023, arXiv:2209.00828) triage astrometric orbits for companions that cannot be single or binary main-sequence
  stars. DPAC's VIMO solutions carry the same l/q physics as item 2, and DPAC fitted them to 194 DR4 eclipsing binaries
  (17f4cb99). Frozen photocentre-orbit predictions for two resolved eclipsing binaries test flux weighting against dark
  companions with Hipparcos and hand the decisive test to DR4 (sciscape 4976673013); eclipse astrometry has been
  proposed to tell which component supplies the light (84c3607f). Czavalinga et al. (2023, MNRAS 526, 2830) model
  eclipse-driven jumps in the Gaia photocentre orbits of triply eclipsing triples. Duan, Xiao & Feng (2026,
  arXiv:2611.41608) fit a Gaia astrometric orbit jointly with eclipse photometry, which gives the eclipsing pair's
  G-band light share; Akar & Baştürk (2026, arXiv:2611.09551) fit ground-based astrometry jointly with eclipse timing
  and exclude astrometry taken in eclipse; Xiao et al. (arXiv:2512.20087) combine eclipse timing with Hipparcos and
  Gaia astrometry for dark tertiaries of eclipsing binaries; Gaia Collaboration (arXiv:2612.04279) list dormant black
  holes from DR4 orbits. The lane's 7 ADS queries found no published eclipse-indexed darkness test, and our arXiv
  abstract search found none either; neither search covered the SCI records above. What may be new is the use of the
  eclipse-indexed shift D together with an ordinary (non-VIMO) orbit solution to bound the companion's light, with an
  impostor control and a DR3 watch list, all registered in de487d9a.
- **Not new (item 4):** searching sparse light curves for a second eclipsing period (Vaessen & van Roestel,
  arXiv:2312.08529, ZTF light curves of Gaia eclipsing binaries). What differs here is the use of Gaia's own epoch
  photometry with the catalogue clock as clock 1.
- **Not new (items 3 and 5):** classical orbital parallaxes (Groenewegen 2023; Gallenne et al. 2023),
  errors-in-variables attenuation in general, pixel-level localisation of TESS signals (Higgins & Bell,
  arXiv:2204.06020), starspot astrometric jitter (Eriksson & Lindegren 2007; Lanza et al. 2008; Taaki et al. 2025,
  2026), a TESS-based bound on spot-driven light-centre shifts of 48 M dwarfs against Gaia DR3 excess noise (sciscape
  fb148e6a), a forecast of a fade-driven light-centre shift in HD 98800 (438ab707), and flare localisation in a
  resolved pair with Kepler pixels (Lurie et al. 2015). We found no flare-clock astrometry of unresolved binaries in
  the arXiv abstracts; the lane's and verifier's ADS queries found none either. The prior-art column of
  `files/ticket_ranking_42.csv` is the lane's own unverified screen.
- de487d9a already publishes the registered forms and many numbers of items 2, 4 and 5 and the X3/X7 entries. This
  record adds the derivations, the full mock and DR3 rehearsal numbers, the 42-row list, the refuted candidates and the
  kappa caveat.

## 8. Files

All files in `files/` were written by this record's drafting agent from the project's outputs. They contain no Gaia
rows or columns: only identifiers, values computed by the project or by this record, and, in
`files/ticket_ranking_42.csv`, a few catalogue table sizes quoted by the lane. They hold no absolute paths and no
personal names; nothing needed redacting. sha256 computed by script:

| file | what it is | sha256 |
|---|---|---|
| `files/nclock_algebra_check.py` | this record's independent symbolic (sympy) and numerical re-derivation of the N-clock equation and identities, the darkness-test relations and the errors-in-variables formula (items 1-3) | `6e58936589e3349d682ab541bee38906a1de27163132bdd978fb1b8fea5a98bc` |
| `files/nclock_algebra_check_output.txt` | its output: 24 of 24 checks pass | `cf1da00fbb881bb41581f19abb5501d1b083b6583938cbd75e5b5b378ca71d01` |
| `files/kappa_eiv_summary.py` | recomputes the item-3 statistics from the project's mock table `wp_longshot/orbplx/out/kappa_scale.csv` | `fc19f940066d17d0baf3607221cbaa2bfe66fad8acf451ee24ffebb4fb36f1c3` |
| `files/kappa_eiv_summary.csv` | per system and clock (8 x 2): target name, DR3 source_id, number of mocks, median kappa scale, median/min/max per-transit residual, median single-clock proxy s/(s^2+r^2); mock-based, no Gaia values | `917d697a846fc63b46648be47ad1d4a24579433da24dafe4bda9182de47f3d08` |
| `files/kappa_eiv_summary_output.txt` | the script's summary lines quoted in Section 4.3 | `0e6cc405c7fbe7fb740d5290459a9b927975a74ef4a998bda516b2a39e96066e` |
| `files/build_ticket_ranking.py` | builds the 42-row table from the project's `wp_galaxy/tickets/out/ticket_table.csv` and adds the verifier column | `8bda956379585b26dd3646ff58dc538796339dc29aaff299ebce56b4f65003fb` |
| `files/ticket_ranking_42.csv` | the ranked list of 42 phenomena (item 5): lane forecasts and scores (all made before DR4) plus the verifier's outcome per row; its `prior_art` column is the lane's own unverified screen ("none found" there is not a novelty check) | `314e8d1075e1e172da7751b7a1a37b6efddb4a98072377089526fa5d23f23b3e` |
| `files/make_figure.py` | draws Figure 1 | `13f97b68826fadd8fb3085c1d21cc4e9e77a049438c2896e0c91c16f97412e80` |
| `files/fig_three_clock_geometry.png` | Figure 1: three-clock geometry and simulated recovery of light fractions | `f5006fc9f1d01d5f9816abb9c1a9579cdbe0f387b74666a7dff7b858b9143b13` |

## 9. Data sources and provenance

Project files read for this record (paths relative to the project folder; sha256 computed by this record on
7 December 2026). The project folder is not public; its files to be published are named in de487d9a.

| project file | role | sha256 |
|---|---|---|
| `wp_galaxy/darkscreen/REPORT.md` | item 2, darkness screen lane report | `c586d43fc22bb713aba5081f93f9bf9f4dcd8113713e4dd5b82075fee839da6f` |
| `wp_galaxy/darkscreen/out/prereg_darkscreen.txt` | item 2, the lane's registration text (registered in de487d9a App. J) | `b24f7528baf22aa731d72bd6285129e03ca1d5e8ab5fa28dd479a3791c1f2f02` |
| `docs/galaxy_verify/darkscreen/REVIEW.md` | item 2, verifier review | `a577a728673d09a31be0e8454daa0e3dbb0262cc90d09682f44c9ae26f089ad1` |
| `docs/galaxy_verify/darkscreen/scripts/tap_counts.py` | item 2, verifier's TAP counts of DR3 eclipsing binaries with orbits and accelerations | `e3ef9b547bb2ace64c82383896250e89e9dd9e87073fb430753b7a9717176b16` |
| `docs/galaxy_verify/darkscreen/scripts/tap_ebx_orbit.py` | item 2, verifier's TAP query of the 478 DR3 orbit rows (output not shipped) | `0737d46494bfb04eb5b113091a047330acd106d924f27bea3b6d23d0e175f042` |
| `wp_longshot/darkcomp/REPORT.md` | item 2, dark-companion lane report (physics, DR3 triage) | `98163e34e90a9e379863551729afc15a39474467f84ab6917d2fc1982d302ac3` |
| `docs/longshot_verify/dark-companion/REVIEW.md` | item 2, verifier review | `ab7b728b87d02e9f7c1968c1707dcefedc93908ada3d99fe3a6e5de15878fae3` |
| `wp_multiclock/REPORT.md` | item 1, N-clock lane report | `c42816db09752d6fe5e46758bda94b426b3922d1cc9530aa78c46f7d8beddb18` |
| `wp_multiclock/out/test_three_clock.txt` | item 1, lane three-clock mock result | `94a7ee7cca261448f506b377cd22e177d5ac21702f52b948e9622c128baaf43f` |
| `wp_multiclock/out/vim_ecl_dr4_control.txt` | item 1, VIM control summary | `49e12beb212d06ed2ac676d485d780c78c42b75c93e40991cbee456feff47517` |
| `wp_multiclock/out/vim_ecl_dr4_control.csv` | item 1, VIM control list (holds Gaia DR3 columns; not shipped) | `eb49555bbfe6ceeff29c59aed77b66d8b5998b9d32e777838fe1770ea35cab9c` |
| `docs/explore_verify/multiclock/REVIEW.md` | item 1, verifier review (lane claims other than the algebra) | `058bda78e78900dd7ce4869428647fd175c145670ac9af21c74eb4187285111f` |
| `docs/explore_verify/multiclock/scripts/tap_vim.py` | item 1, verifier's TAP recount of the DR3 VIM solutions (output not shipped) | `a60dc1118f81babea373fffb64e52e54ba4974a34ec1f1f90854829771b2ddf7` |
| `wp_longshot/orbplx/REPORT.md` | item 3, orbital-parallax lane report | `3cf25b66e6051dec4307894152aad60eded250fe0f8b85a98f14fd63d4732f48` |
| `wp_longshot/orbplx/out/kappa_scale.csv` | item 3, mock kappa comparison (input of kappa_eiv_summary.py) | `52255c511109bea3fbc5e49fb177dd0b341868e7294d523255b98365ced969bb` |
| `wp_longshot/orbplx/out/ensemble_zp.json` | item 3, zero-point ensemble precision | `34bd689e1bb306e99e20abcd77dbfa20b4591aabde4a572ccd0e43b921a17074` |
| `docs/longshot_verify/orbital-parallax/REVIEW.md` | item 3, verifier review | `e94793fce7b2765519c9a05aa77e85a01d2b9e097c5beeb9c20a082ab857dae8` |
| `docs/longshot_verify/blind-search/REVIEW.md` | item 4, blind-search verifier review | `5c11729a6fb7d104c3f9d7810f0aa7abd09521fd6b2486673b559e842e1e80d4` |
| `docs/longshot_verify/blind-search/out/verify_summary.json` | item 4, verifier recovery numbers | `ea246931d78395fde5bee87a3338a85f215ef612814820da1457d175c54f243c` |
| `docs/longshot_verify/blind-search/oracle_known.py` | item 4, verifier's recovery test (clock 1 taken as known) | `f09b1a1be69970b832e86d834f0a8d4618fff9295d5665b43161b917c284842d` |
| `wp_census/REPORT.md` | item 4, census lane report | `3c59c5e9ab9d81081ba487540d9617407fe972f9a28d1f133083694709c6476b` |
| `wp_census/out/analysis_v1.json` | item 4, DR3 rehearsal counts | `1694698d367b89f0586afbfdedf3bff7bf43694d8dbee3f050df076fc058ec93` |
| `docs/orbits_census_verify/census/REVIEW.md` | item 4, census verifier review | `8444410dc415a5ba00327d13d4d28068f7e5e5b76fb16bf50d2b016a8ada5895` |
| `wp_galaxy/tickets/REPORT.md` | item 5, tickets lane report | `e4bb18558cbf7cad1a945368985d3e2afd1d9bf7e13ea9ee856cc1dff56fd63e` |
| `wp_galaxy/tickets/out/ticket_table.csv` | item 5, the 42-row table (input of build_ticket_ranking.py) | `b64957e17c7c7777fee37cda744de0060ac27cba8355583ce8cd4e850672f929` |
| `docs/galaxy_verify/tickets/REVIEW.md` | item 5, verifier review | `fed75185b28384a6de21a043b296c7044bf383b2069cd41767c89ed719f0f1e6` |
| `prereg/PREREGISTRATION.md` | the registered plan document (v1.6; listed with this sha256 in de487d9a's table of frozen items; not one of the 4,368 frozen-manifest files): App. K S6.1 forecasts and eccentricities; open item O1 | `857a858376c818a7fd3cebd2fff8615f7500b35e03380851ab1e208c934192b7` |
| `docs/notes/unpublished_results_inventory_20261207.md` | the project inventory that selected these items (items 35, 36, 41, 47, 48 there) and gives the run status of the registered lanes (item 26) | `0b298a51731736515cdaf1ad64712d6c5aca93cef8b5e2b45e365c829c97fde4` |
| `release/runs/release_s09copy/secondary_eval/SECONDARY.txt` | stage-09 status lines (X3 and X7 done; H6 evaluated); no outcome of them is reported here | `b06c6115be045496f379e6d487048e580bf7c04239c7fc91afbac3cc7132f0b4` |
| `release/runs/release_s09copy/secondary_eval/exploratory.json` | stage-09 exploratory runners (X7 on the three watch-list systems); results not reported here | `8dbeb76b4366ac4d5ab939c9b5258824b27ed4102ce0eb6adafd622cf0df1588` |
| `release/runs/release_s09copy/secondary_eval/logs/exploratory_X3.log` | stage-09 X3 step: "0 sources to search" | `02f2fb71e5b511e21e57623b3b5ca193822a69c814e3c6cc257159a22486801c` |
| `release/s09copy_ops/s09_copy.log` | stage-09 operations log: inputs copied from the binding run, stage 09 finished at 10:53:54 UTC (the time in `SECONDARY.txt`), binding run "unchanged", frozen-file check at 10:53:55 UTC | `1fc47ebe551d80e168ccf3d369654a53f26109b847d3b6a97112d9f605ba3783` |
| `wp_census/logs/fetch_slice.log` | item 4, fetch times of the 70 DR3 epoch-photometry files | `d8d4a6ee1b6f30fde82c11c3a2e6bb39d3619c8e53230562b4a0a5f97c6fe3f8` |
| `wp_census/scripts/fetch_slice.sh` | item 4, download script of the census slice | `e7ecf7111e7819dff77aaf8266aed7fcbd542721234edf3207a92523cf091a2b` |
| `wp_census/scripts/tap_slice.py` | item 4, TAP selection of the 3,293 eclipsing binaries of the slice | `06dda81c52237f7760a7fdcad3e3ec68331bb21746724133deef3cdcfe82d5a7` |

`wp_galaxy/darkscreen/out/prereg_darkscreen.txt` has the sha256 that de487d9a registers for it (App. J), so the
darkness rule described here is the registered one. `wp_multiclock/out/vim_ecl_dr4_control.csv` holds Gaia DR3
columns and is not shipped; its sha256 is listed so the control list can be matched later. The statements about
TK1/TK1b, the `tk.kepler_E` defect and census gate G0 come from the project's reports of 7 December 2026 to the
publishing hub, made for its second full-list addendum (sci:sha256:a6fa2ef84ac69eab732e8e4372d13ccf98a99e78f58380d681f26eaccb331271); those about stage 09 come from the four
stage-09 files above (the copied inputs and the untouched binding run from the operations log). The re-check of the
timing forecasts in Section 4.5 was made on 7 December 2026 by the project's independent AI fact-checker of this
record, which re-ran the lane's
`wp_galaxy/tickets/scripts/mock_T2_timing_orbits.py` (sha256
`1e897ed130da43050a18c95cb93695342cf6c5206b953a7a01d6ea0a08702e07`) with a bisection solver and matched the lane's
`wp_galaxy/tickets/out/T2_timing_orbits.json` (sha256
`ba2bfbfb90b46403312b14cebf37929a99c143b39f2153bf56b8e09a0fc3495b`).

**Restricted inputs (Gaia, ESA) and how to re-fetch them.** No raw archive response is shipped.
- *DR3 counts.* The lanes and verifiers queried the ESA Gaia archive by TAP (https://gea.esac.esa.int/tap-server/tap;
  archive pages at https://gea.esac.esa.int/archive/) on 21 November 2026 (file times of the verifiers' query
  scripts and outputs, 03:30-08:28 UTC). The 870 VIM solutions, 759 of them eclipsing binaries: `gaiadr3.nss_vim_fl`
  joined to `gaiadr3.gaia_source`, left-joined to `gaiadr3.vari_classifier_result` (eclipsing binaries:
  `best_class_name = 'ECL'`) and `gaiadr3.vari_eclipsing_binary` (`tap_vim.py`). The 478 eclipsing binaries with
  astrometric orbits and 1,143 with accelerations: `gaiadr3.nss_two_body_orbit` and `gaiadr3.nss_acceleration_astro`,
  each joined to `gaiadr3.vari_eclipsing_binary` on `source_id` and counted by `nss_solution_type` (478 = Orbital
  455 + AstroSpectroSB1 21 + OrbitalTargetedSearch 1 + OrbitalAlternative 1; 1,143 = Acceleration7 884 +
  Acceleration9 259; `tap_counts.py`). The orbit rows of the 478, with `gaiadr3.gaia_source` columns, came from
  `tap_ebx_orbit.py`. The sha256 of the three scripts are in the table above.
- *DR3 epoch photometry (census rehearsal).* 70 randomly chosen files (seed 20261121) of ESA's Gaia DR3
  epoch-photometry bulk download (https://cdn.gea.esac.esa.int/Gaia/gdr3/Photometry/epoch_photometry/), giving
  3,293 eclipsing binaries with G < 15 (`wp_census/REPORT.md`, Section 2). The 70 files were fetched on 21 November
  2026, 06:39:54-06:41:13 UTC (`wp_census/logs/fetch_slice.log`, by `wp_census/scripts/fetch_slice.sh`), and the
  3,293 eclipsing binaries in them were selected by TAP (`wp_census/scripts/tap_slice.py`); the step that drew the 70
  files with seed 20261121 left no script in the project (its file list was on a scratch disk, since cleared).
- *DR3 NSS orbits and FLAME radii (darkness triage).* From the same archive (DR3 `nss_two_body_orbit`,
  `vari_eclipsing_binary`, `binary_masses` and FLAME radii, as listed in the project inventory, item 35); not shipped.
- *DR4 prerelease.* ESA's public Gaia DR4 prerelease of June 2026 (epoch astrometry of 12 sources;
  https://www.cosmos.esa.int/web/gaia/dr4-prerelease), used for the noise curve, injection tracks and colour factors.

## 10. Use of AI

AI agents (Claude Code) did all of this work: the analysis lanes, the independent verifiers (separate AI agents with
their own code), the project inventory that selected these items, and this record. The drafting agent re-derived the
algebra, recomputed the kappa statistics, built the tables and the figure, searched the arXiv metadata and wrote the
text. Two AI review agents of the publishing hub then checked the draft against the project's files and each
re-derived the item-1 algebra independently; one also reran the shipped scripts. Their findings were applied to this
version. An independent AI fact-checker of the project then checked 182 claims against the project's files on
7 December 2026 and re-ran the shipped scripts; an AI agent of the hub applied its corrections, mostly run-status
updates. That fact-checker re-ran `files/nclock_algebra_check.py` (24 of 24 checks pass) but records no re-derivation
of its own, so item 1's algebra was re-derived only by the publishing-side AI agents named above (the drafting agent
and the hub's two review agents), not by the project's 21 November verifiers. No person reviewed the analysis or this record. The publishing hub signs and publishes it under the owner's standing authorization.

## 11. Acknowledgements and third-party sources

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

ESA asks for these citations: the Gaia mission paper (Gaia Collaboration, Prusti et al. 2016, A&A 595, A1, doi:10.1051/0004-6361/201629272); the Gaia DR3 summary paper (Gaia Collaboration, Vallenari et al. 2023, A&A 674, A1, doi:10.1051/0004-6361/202243940); and the Gaia DR4 summary paper, "Gaia Data Release 4: Content and properties" (Gaia Collaboration 2026), listed on ESA's Gaia DR4 papers page (https://www.cosmos.esa.int/web/gaia/dr4-papers). The providers' terms are in the hub licence notice sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544.

Hipparcos (a catalogue query by the tickets verifier to rank Algol among the brightest stars; nothing from it is shipped): Credit: ESA.

This work uses data from the TESS mission, public at the Mikulski Archive for Space Telescopes (MAST). NASA's Science Mission Directorate funds the TESS mission.

The Kepler eclipsing-binary catalogue (Kirk et al. 2016, doi:10.3847/0004-6256/151/3/68) was read through VizieR (catalogue J/AJ/151/68) as a list of sources only; nothing from it is shipped. Its terms are those of the journal catalogue and of VizieR (https://cds.unistra.fr/vizier-org/licences_vizier.html). "This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier). The original description of the VizieR service was published in 2000, A&AS 143, 23".

The Washington Double Star Catalog (U.S. Naval Observatory) supplied the M-dwarf pair list of the tickets lane, which is not shipped: "This research has made use of the Washington Double Star Catalog maintained at the U.S. Naval Observatory." (text as given in the hub licence notice). The staged list's column names are those of VizieR's WDS table (B/wds/wds), so it was most likely read through VizieR (the download record was deleted); the VizieR acknowledgement above then applies to it too.

AAVSO and ASAS-SN are named in the 42-row table only as possible clock sources; the files read for this record show no light curves fetched from them for this work, and nothing from them is shipped.

Gaia data stay under ESA's CC BY-NC 3.0 IGO terms, outside the licence of this record.
