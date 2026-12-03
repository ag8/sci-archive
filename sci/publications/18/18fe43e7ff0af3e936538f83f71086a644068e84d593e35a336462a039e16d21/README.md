# Three periods of 1eRASS J075023.4-481033 return and add up in TESS images new to us, so our pre-set rule calls it a probable intermediate polar; X-ray data are too shallow to test this

**Addendum 1 to the signed bundle `tess-ip-spins`:**

> sci:sha256:fa5738f399886e2ae3d08630ce1ba7c07cedde3d82b548e9286f08e4fe2217aa
> ("Blind TESS searches and X-ray pulses show that SWIFT J1857.6-0748 (476.6-s spin) is a probable and IGR J14298-6715
> (450.5-s spin) a confirmed intermediate polar, if both accrete onto white dwarfs"; signed 2026-12-02, FreeTSA
> timestamp 13:16:13 UTC.)

We call it "the parent bundle" below. Its README section 5.5 lists weaker candidates from its first blind TESS search
(Survey 1; the second is Survey 2). Three of them have an optical spectrum of a cataclysmic variable (CV) in Schwope et
al. 2026 (A&A 714, A180). This addendum reports new TESS tests of those three. It changes one label of the parent bundle
and corrects no result of it. It adds three notes on the parent:
- Section 10 adds the eROSITA-DE, Gaia, HEASARC, VizieR, ESO, SDSS-V and XMM-Newton acknowledgements that the parent
  omitted. We found no Einstein Probe text, and the parent's NuSTAR data and other services are not covered.
- Section 5.3 confirms the parent's spin of 1eRASS J090802.4-382811 (J0908): 312.66 s, not 555 s. The parent's
  checker had chosen it by the drift test between sectors, which our re-run repeats on new photometry.
- Section 5.3 shows, from the parent's progress logs and file times, that both its surveys read their sector-110 data
  before the archive replaced those files. We re-read them for its four labelled Survey 1 candidates with such data and
  all 62 Survey 2 target-sectors with such data. The re-reads match its stored light curves, except frames that the
  archive changed later. Its other Survey 1 sector-110 data were not re-read.

**We do not call any star here a confirmed intermediate polar (IP) by Koji Mukai's criteria (section 8), and no spin
is detected in X-rays.** "Probable IP" for J0750 (1eRASS J075023.4-481033) is the label of a test rule. We fixed that
rule with a SHA-256 hash before we read the TESS data new to this project (section 3). Section 8 lists the limits of
that label.

## Short summary

An intermediate polar (IP) is a binary in which a magnetic white dwarf accretes gas from a companion star. The white
dwarf spins in minutes. Its light pulses at the spin frequency (omega). Parts of the binary that move with the orbit,
such as the companion star, absorb this light and emit it again. That light pulses at the beat frequency
omega - Omega, where Omega is the orbital frequency. So a spin line, a beat line and an orbital line whose frequencies
add up are a typical IP signature. Here a line is a peak in the frequency spectrum of a light curve, that is, a
periodic signal.

The parent bundle found TESS lines in three CVs of Schwope et al. 2026, who already classify J0750 as an IP candidate.
The parent bundle did not test whether they are IPs. TESS is NASA's Transiting Exoplanet Survey Satellite. Here we read
older TESS full-frame images (FFIs) of these stars that this project had not read before. Others may have read them
(section 8). They are from 2019 (1800-s exposures) and 2021 (600-s exposures). We froze the test rule with a SHA-256
hash before we read any target light curve. We ran 15 known IPs (positive controls) first.

J0750 has three lines. They are f1 at 2786 s (31.017 cycles per day, c/d), fp at 3513 s (24.592 c/d) and F at
3.735 h (6.425 c/d). Within the errors, f1 - fp = F.

| source (Gaia DR3) | label in the parent bundle (5.5) | label after this addendum | why |
|---|---|---|---|
| 1eRASS J075023.4-481033 (5518266753197554560), "J0750" | weak candidate | **probable IP** (the rule's label) | f1, fp and F return in 2019 and 2021 data that we had not read before. In the 2019 1800-s images, f1 and fp lie above the Nyquist frequency (24 c/d), so those data show only that power persists where expected. In 2021, fp rests on S34 alone. The independent check passes it only with the rule's 0.3-day detrend, and does not reproduce the 2019 fp detection. The frequencies satisfy f1 - fp = F. All three lines are centred on this star, not on a known neighbour. |
| 1eRASS J103302.8-670141 (5233150228333079424), "J1033" | candidate | candidate (unchanged) | The 420.67-s spin is present in 2021. The 600-s images see it through its alias near 61.39 c/d. No orbit was found, but the orbit search is too insensitive for that non-detection to mean anything. |
| 1eRASS J090802.4-382811 (5621307691554972416), "J0908" | weak candidate | weak candidate (unchanged) | No usable new data on the 312.66-s spin. A post-hoc re-run shows that its 555-s reflection in the 200-s data has the same power in each sector. So power alone cannot pick the spin. The drift between sectors favours 312.66 s, as the parent's checker had already found (section 5.3). A 3.53-h line persists from 2019 to 2026. It is very likely the 6.804-c/d period that Gaia DR3 lists (2014-2017 data); Gaia gives no error, so this is not proven. |

The main caveats:
- J0750's "probable IP" does not include an X-ray spin; the X-ray data have too few photons to test one (they are
  too shallow). Its 3.735-h period conflicts with the likely 3.20-h orbital period of Schwope et al. 2026. That period
  more likely comes from ground-based data (section 8).
- F may be the orbital frequency or twice it (orbit 3.735 h or 7.47 h). The spin may be 2786 s, 3513 s or 2307.6 s
  (f1 + F; section 5.1).
- The relation f1 - fp = F was already seen in sector 61 (2023) before we froze the rule. The new data test that the
  relation persists, not the relation itself.
- An independent check did not reproduce the 2019 (1800-s) detection of fp. In 2019, f1 and fp also lie above the
  Nyquist frequency. So the label rests on the 2021 (600-s) detection of fp.
- That detection comes from S34 alone (z 19.8; 2.1 in S35). In the independent check it passes the random-frequency
  gate with the rule's 0.3-day detrend (p_rand 0.0017 against 0.0025). With a 0.5-day detrend it fails (0.0027).
- In the independent check, the per-sector frequencies of f1 and fp scatter more than their errors allow (chi2/dof
  3.17 and 2.89; section 8).
- The blind orbit search recovered the orbit of only 1 of 15 known IPs used as controls. So it is not sensitive
  enough at the faintness of these stars (G about 17.5-18). One control, HZ Pup, used a faulty sector-110 light curve.
  Re-run post hoc with a correct one, it is still not a recovery (section 6).
- A code bug (an overflow) made the frozen run (the first run under the rule) count 2 of 15 controls. The corrected
  count is 1 of 15. A re-run with the bug fixed, made after the results and labelled post hoc, also gives 1 of 15. No
  target result changes.

Terms: S7 is TESS sector 7 (one pointing of about 27 days). c/d is cycles per day. S is the stacked detection
statistic (section 4); a larger S is a stronger line. z is the same kind of statistic for one sector. p_corr is a
false-alarm probability corrected for the tests in a family. p_rand is the share of random test frequencies that give
an equal or stronger line. The Nyquist frequency is the highest frequency that a sampling resolves. A line above it
also appears, with about the same power, at a reflection below it. Localised means that the line's signal over the
pixels fits the target's position better than that of any nearby Gaia star (section 4). The frozen rule is the test
rule that we fixed with a SHA-256 hash before we read any new target light curve (section 3). The frozen run is its
first run. Post hoc means added after the results were known; a post-hoc result cannot change a label. "New to us" and
"not read before" mean not read by this project before the rule was frozen. The lane is the analysis reported here.
Mukai's criteria are in section 2. A detrend removes slow brightness changes with a running median over the stated
window (0.3 or 0.5 day). chi2/dof is chi-squared per degree of freedom; about 1 is expected when the scatter matches
the errors. An alias is a copy of a line at another frequency, made by the sampling; a reflection is one kind of
alias. The independent checker's statistic, written "log10 p" here, is minus the base-10 logarithm of its false-alarm
probability. Like S, a larger value means a stronger line. G is the Gaia brightness in magnitudes (larger is fainter).
1eRASS names come from the first eROSITA All-Sky Survey catalogue of X-ray sources (Merloni et al. 2024). S110 is
TESS sector 110. Its cube files were replaced on 2 Dec 2026, after the parent read them (27 Nov) and before this
addendum's first read (section 5.3). The "main session" is the project's top-level AI agent session, which started
the agents that did this work. Survey 1 and Survey 2 are the parent's first and second blind TESS searches.

## Source positions

Gaia DR3 positions at epoch J2000.0 (ICRS axes), copied from the parent bundle
(`files/data/source_positions.csv`; its `label` column holds the parent bundle's labels). Distances are the geometric
distances of Bailer-Jones et al. (2021), median (16-84%).

| short name | source | TIC | RA, Dec (J2000, epoch J2000.0) | error RA, Dec (mas) | G | distance (pc) |
|---|---|---|---|---|---|---|
| J0750 | 1eRASS J075023.4-481033 | 268759185 | 07:50:23.7081, -48:10:34.848 | 1.2, 1.4 | 17.44 | 2432 (2104-2818) |
| J1033 | 1eRASS J103302.8-670141 | 844283763 | 10:33:03.0505, -67:01:41.631 | 1.5, 1.3 | 17.73 | 2214 (1878-2627) |
| J0908 | 1eRASS J090802.4-382811 | 192079072 | 09:08:02.4427, -38:28:12.416 | 1.2, 1.3 | 17.78 | 2810 (2403-3870) |

## 1. Relation to the parent bundle

- **What this addendum adds.** New TESS tests of three weaker candidates of the parent bundle (its section 5.5), with
  a rule frozen before the test, 15 positive controls, X-ray tests and four independent checks.
- **What it changes.** One label: J0750 goes from "weak candidate" to "probable IP" under this addendum's rule. The
  labels of J1033 ("candidate") and J0908 ("weak candidate") stay.
- **What it corrects.** No result of the parent bundle. The parent's 312.66 s for J0908's spin is the period of its
  survey fit (276.34212 +- 0.00173 c/d). The 276.34438 c/d tested here, from the parent's checker, is 312.65 s. The two
  estimates agree within errors (section 5.3).
- **Notes on the parent.**
  - Acknowledgements (section 10). We add those that the parent omitted for its eROSITA-DE, Gaia, HEASARC, VizieR, ESO,
    SDSS-V and XMM-Newton data. We found no Einstein Probe text. The parent's NuSTAR data and other services (for
    example SIMBAD and AAVSO VSX) are not covered.
  - J0908's spin (section 5.3). Power alone cannot tell it from its 555-s reflection in the 200-s data. The parent's
    checker had already settled this with the drift test between sectors. Our re-run confirms its choice of 312.66 s.
  - Sector 110 (section 5.3). The parent's progress logs and file times place its S110 reads on 27 Nov 2026, before
    the cube files were replaced on 2 Dec. We re-read S110 post hoc for the four labelled candidates of the parent
    (its sections 5.4-5.5) whose Survey 1 search uses S110, and for all 62 Survey 2 target-sectors with S110 data. The
    re-reads reproduce the stored light curves, except about 115 frames per light curve in cameras 1-3 that the
    archive has since changed. We recomputed S for the four candidates only: read from the current files with the
    same 5,212 orbit-1 frames, it changes by 3% or less, and no label changes. Survey 1 used S110 for 1,015 targets,
    among them 26 other rows of the parent's `candidates.csv` (10 of them in camera 3 CCDs 1-2). We did not re-read
    those or recompute any other parent statistic.
- **Not re-tested.** The five main sources and the other weaker candidates of the parent bundle.
- **Read the parent bundle for** the surveys that found these lines (its sections 4.1 and 5.5), the false-alarm
  probabilities of the original lines, the spectra, and Mukai's criteria (its section 2).
- **Shared code.** The photometry reader and the eRASS1 X-ray statistic come from the parent bundle
  (`files/code/tesslib/s3.py`, `files/code/j0407_xray/`, `files/code/ipconfirm/xlib.py` there). They are not copied
  here (section 11).

## 2. What was tested

- **Mukai's criteria.** The parent bundle (section 2) states the criteria of Koji Mukai's IP pages for a confirmed IP:
  (1) a published optical spectrum consistent with a CV; (2) a known or inferred orbital period (an orbit from the
  difference of two stable periods is allowed); (3) a persistent, coherent period shorter than the orbit. All three
  sources meet (1) through Schwope et al. 2026.
- **The question.** Can old TESS data that this project had not read add an orbit and a sideband (a line at
  omega +- Omega) to the optical spins of these three CVs?
- **What the parent bundle had** (light curves already read before this test):
  - J1033: 420.67 s (205.38516 +- 0.00062 c/d) in S64, S65 and S90 (200-s images), coherent, localised. Schwope et al.:
    "nova-like candidate", no period.
  - J0908: 312.66 s (the period of the parent's survey fit, 276.34212 +- 0.00173 c/d; the frequency tested here,
    276.34438 c/d from the parent's checker, is 312.65 s; the two agree within errors, section 5.3), weak (2 of 4
    sectors), in S62, S89, S109 and S110; a strong 6.803-c/d (3.53-h) line. Schwope et al.: "magnetic-CV candidate",
    likely orbital period 3.60 h.
  - J0750: 2786 s (f1 = 31.0127 c/d) and about 3513 s (fp = 24.5901 +- 0.0030 c/d, that is 3513.6 +- 0.4 s; the
    six-sector fit of section 5.1 gives 3513.4 s) in S61 only. Their difference equals a 6.42-c/d
    (3.74-h) line F. Schwope et al.: "IP candidate", likely orbital period 3.20 h. An ESO EFOSC2 spectrum gives
    He II/H-beta = 0.74 (parent bundle, section 5.5).
- **New data** (TESS FFIs from TESScut cubes, never read by any earlier analysis of this project):
  - J0750: S7, S8 and S9 (2019, 1800 s); S34 and S35 (2021, 600 s);
  - J1033: S10 and S11 (2019, 1800 s); S37 and S38 (2021, 600 s);
  - J0908: S8 and S9 (2019, 1800 s); S35 (2021, 600 s).
- **Two planned tests were impossible.** Before the freeze, the cube coordinates (WCS) showed that J0908 is off the
  CCD's science area in S99 (column 32.6; science columns start at 44) and J0750 is off it in S88 (row 2052.4; science
  rows end at 2047). tess-point does not list these sectors either.
- **Exposure smearing.** A long exposure reduces the amplitude of a fast pulse by |sinc(f t)|, where t is the 600-s
  or 1800-s cadence (the 2-s frames are summed over the whole cadence). J1033's spin keeps 22% of its amplitude in
  600-s images and 6% in 1800-s images. J0908's spin keeps 4% in both, so it cannot be tested again until a new 200-s
  sector is public. J0750's f1 and fp keep 93-95% (600 s) and 44-62% (1800 s); F keeps more than 97%.
- **No TESS 2-min or 20-s products** exist for any of the three stars.

## 3. The rule and the order of runs

- **Rule frozen first.** `files/data/ipmukai/rule.json`, SHA-256
  `1554a33719ba9e352081225acccbbdd757d5340690f39a74db3de8587a3c94d4`, declared 2026-12-02T15:54:57Z (`date -u`). The
  file is a byte-identical copy (manifest). The rule also records the SHA-256 of the ten frozen code files (key
  `code_sha256`). The project files match all ten hashes (manifest, columns `source_sha256` and `note`).
- **Three bundle copies differ from these hashes.** Seven copies in `files/code/ipmukai/` are byte-identical and
  match `code_sha256`. In `coverage_mk.py`, `cube_mk.py` and `mk_xray.py` we replaced local paths (1, 3 and 2 lines:
  `sys.path` lines and cube-cache folders; section 10 lists them). So their SHA-256 differs from `code_sha256`. For
  these three files the match holds for the project files, and a reader cannot check it from the bundle. The
  launcher `run_many.sh` was written after the freeze; it only starts `mk_run.py` and checks the rule hash.
- **Before the freeze** we read, of the new target sectors, only metadata (cube coordinates, the TESS product list,
  the eRASS1 catalogue rows and the Swift file list). We also knew the parent survey's results on the S56 and later
  sectors (section 8; `rule.json`, `prior_reads_disclosed`). We ran the code, including photometry, on one
  development system, 1eRASS J165019.4-555334 (an IP candidate of the parent bundle; not a control), to debug it.
- **Order of runs after the freeze** (lane progress log, `files/data/records/ipmukai_progress.md`; times UTC on
  2 Dec 2026 from `date -u`):
  - 15:55:05: freeze logged; photometry of the 15 controls followed (done 15:56:53); their analyses ran 15:56-16:07.
  - 16:08:55: control summary written. Then the first target light curves were read.
  - 16:09:27: target photometry done; 16:16:00: target analyses done.
  - 16:16:25-16:17:43: X-ray tests (declared last).
- **The independent checker confirmed this order** from the builder's tool-call log
  (`files/data/records/ipmukai_check.md`, section 1): the first target light curve was read at 16:08:55, about 14 min
  after the freeze. (The check report says "38 min"; that is a slip, the two times differ by 13 min 58 s.)
- **Outcome table** (declared in the rule, key `outcomes`):
  - J0750 is "probable IP" only if f1 and fp are each DETECTED in at least one new data group, F is DETECTED in the new
    data, |f1 - fp - F| is within 3 sigma, and at least one line is localised on the target and none elsewhere.
  - J1033 is "probable IP" only with an accepted orbit (O1-O4 in section 4).
  - J0908 stays "weak candidate" in every case, because its spin cannot be re-tested.
  - "X-ray-confirmed spin" is added only if the declared X-ray test passes.
  - "Mukai-confirmed" is never claimed from optical data alone.

## 4. Methods

All of this is fixed in the rule. Code: `files/code/ipmukai/`.
- **Photometry** (`mk_phot.py`). 21 x 21-pixel cutouts of TESScut cubes, read by byte range from the public bucket
  `s3://stpubdata`. Circular aperture of radius 1.0 px. Background from a star-masked 5-10 px annulus. Pixels outside
  the science area are masked. 48 off-target apertures of the same radius, 4-9 px away, serve as null
  pseudo-targets. Times are barycentric (BJD_TDB).
- **Spectra and statistic.** The Lomb-Scargle power is divided by its running median and multiplied by ln 2, so white
  noise gives z with an exponential distribution. Over n sectors, S = max(-log10 P(Gamma(n) >= sum z),
  max z / ln 10 - log10 n). This is the Survey 1 statistic of the parent bundle.
- **Fixed-frequency tests** (J0750 lines, J0908 line, spins). S_obs is the largest S within a small window around the
  test frequency. p_corr = K N_win 10^(-S_obs), with K tests in the family and N_win independent frequencies in the
  window. DETECTED means p_corr <= 1e-3, p_rand <= 0.01/K (against 5000 random frequencies on the same light curves)
  and p_off <= 0.1 (against the 48 off-target apertures).
- **Orbit search** (J1033 and the controls). 1.5-20 c/d on light curves detrended with a 1.5-day running median,
  stacked over all sectors. Aliases of the spin are vetoed. The threshold is S_thr = max(8, 99th percentile of the
  band maximum in 1000 time shuffles). Up to 3 candidates. A candidate is an accepted orbit only if (O1) S >= S_thr,
  (O2) p_off <= 0.1, (O3) it is localised on the target and (O4) a declared sideband (f1 - Omega, f1 + Omega or
  2 f1 - Omega, for Omega = F or F/2) is DETECTED.
- **Localisation.** A sine fit at the line frequency in each pixel of an 11 x 11 block. Then a point-spread-function
  fit for each Gaia DR3 star near the target. The target must fit best, and the next star must be worse by
  dchi2 >= 9.
- **Positive controls.** 15 known IPs from the parent bundle's Survey 1 control table: Mukai confidence >= 4, spin
  200-3000 s, published orbit, G 15.5-18.5, Dec < -10 deg. Each control has up to 2 sectors of 1800 s, 2 of 600 s and 3
  of 200 s, like J1033. A FULL RECOVERY is an accepted orbit within 0.03 c/d of the published one. The rule calls the
  J1033 procedure sensitive if at least 2 controls are full recoveries. Otherwise a J1033 orbit null says nothing
  against an IP.
- **X-ray tests** (declared; they cannot change an optical label). eRASS1 events (0.5-5 keV, radius 45") with the
  frozen window-aware likelihood-ratio test (LRT) of the parent bundle's `j0407_xray` code. Swift XRT data of J1033
  with the Z^2_1 statistic, and a joint eRASS1 + XRT test.

## 5. Results

### 5.1 J0750 (1eRASS J075023.4-481033): probable IP under the rule

![Figure 1](files/fig1_j0750_tess.png)

**Figure 1.** See the caption in `sci.json`. Numbers: `files/data/ipmukai/per_source/J0750.json`.

Declared tests in data that we had not read before (frozen run; the independent checker's log10 p in brackets, its
variant A, `files/data/ipmukai_check/j0750_out.json`; see the notes below the table):

| test | sectors | S (checker) | z per sector | p_corr | verdict |
|---|---|---|---|---|---|
| f1 (2786 s), K = 4 | S34, S35 (600 s) | 39.4 (37.2) | 58.1, 37.2 | 1.5e-39 | DETECTED |
| fp (3513 s), K = 4 | S34, S35 | 8.3 (4.36) | 19.8, 2.1 | 2.1e-8 | DETECTED |
| f1, K = 4 | S7, S8, S9 (1800 s) | 12.8 (19.3) | 14.3, 13.9, 7.7 | 6.7e-13 | DETECTED |
| fp, K = 4 | S7, S8, S9 | 4.2 (1.98) | 6.7, 5.9, 2.0 | 2.5e-4 | DETECTED; **not reproduced by the checker** (p_corr 0.04) |
| F (6.423-c/d test), K = 2 | S7-S9, S34, S35 | 146.6 (140.4) | 49, 53, 56, 115, 84 | 5e-147 | DETECTED |
| 7.50 c/d (Schwope et al.'s 3.20 h), K = 2 | same | 1.95 (1.14) | - | 0.13 | not detected |

Every DETECTED test has p_rand 2e-4 (the smallest value 5000 random frequencies allow) and p_off 0.02.

Note on the 1800-s rows (super-Nyquist). In S7-S9 the frames are 1800 s apart, so the Nyquist frequency is 24 c/d. f1
(31.01 c/d) and fp (24.59 c/d) lie above it. Each line and its reflection (16.99 and 23.41 c/d) carry the same power.
With the frozen photometry and statistic, f1 has S 12.78 and its reflection 12.88; fp has 4.21 and its reflection 4.24.
Per sector the power ratios are 0.995-1.068. Within these sectors the barycentric correction moves a reflection by at
most 0.0013 c/d. The two reflections also differ by F (6.4240 c/d). So these rows show only that power persists at the
expected positions. The 600-s and 200-s data, where f1 and fp lie below the Nyquist frequency (72 and 216 c/d), fix
which member is real. These numbers are post hoc (`files/data/ipmukai/v2_prep/r5_reflection.json`, section 8).

Note on the checker's values. The checker's variants A and B are two photometries. A uses a 3x3 core weighted by a
Gaussian PSF model; B uses a 5x5 core weighted by PSF/variance (`files/data/records/ipmukai_check.md`, section 3). Both
subtract the same background: per frame, the median of the darker 60% of the pixels 4-8 px from the star, with no sigma
clip. The shipped `files/code/ipmukai_check/chk_cube.py` is variant B; its module docstring ("3x3 core with a
sigma-clipped annulus background") is stale. The checker did not save variant A. We rebuilt it from the checker's
session log as `files/code/ipmukai_v2/chk_cube_variantA.py`. Re-run on the TESScut cubes, it reproduces `j0750_out.json`
byte for byte (`files/data/ipmukai/v2_prep/r11_variantA_check.json`). Its variant A run (`run_j0750.py`) used a 0.5-day
detrend. The rule's spin-band detrend is 0.3 day (`rule.json`, `fixed_spin_band.win_d`). In that run, fp at 600 s has
p_rand 0.0027. This is above the rule's gate of 0.01/K = 0.0025, so under the rule it fails. The checker ran variant B
with both detrends: with 0.5 day fp has p_rand 0.0027 again (log10 p 3.83;
`files/data/ipmukai_check/j0750b_out_0.5.json`), and with the rule's 0.3 day it has log10 p 4.40 and p_rand 0.0017,
which passes (`files/data/ipmukai_check/j0750b_out_0.3.json`). So the detrend, not the photometry, decides the pass.

- **Stability over six sectors, 2019-2023** (sine fits per sector of the frozen pipeline, including S61; the
  checker's fits scatter more, section 8):
  - F = 6.42491 +- 0.00065 c/d (P = 3.735 h), chi2/dof 1.15;
  - f1 = 31.01665 +- 0.00101 c/d (2785.6 s), chi2/dof 1.21;
  - fp = 24.5919 +- 0.0018 c/d (3513.4 s), chi2/dof 1.39.
- **The sum relation.** f1 - fp - F = -0.0002 +- 0.0022 c/d. The checker gives -0.0029 +- 0.0028 c/d. Both are
  consistent with zero.
- **Localisation.** All three lines are on the target. The next Gaia star is worse by dchi2 88 (f1), 25 (fp) and 571
  (F). The free centroids lie 0.23, 0.06 and 0.10 px from the target. The checker's pixel maps peak on the target
  pixel, not on a G 13.35 star 1.7 px away.
- **Reading.** A coherent pair of lines whose difference equals a stable, localised third line, with a CV spectrum.
  This meets the rule's "probable IP". If F is the orbital frequency Omega (orbit 3.735 h), either 2786 s is the spin
  and 3513 s the beat (omega - Omega), or 3513 s is the spin and 2786 s is omega + Omega (spin-to-orbit ratio 0.21 or
  0.26). The rule's wording ("orbit 3.74 h") assumes F = Omega. Two other readings fit the same three lines and are
  not excluded:
  - (a) F = 2 Omega: the orbit is 7.47 h and f1 - fp = 2 Omega. There is no power at F/2 (z <= 2.2 per sector in our
    pipeline; the checker's largest is 4.4, in S35). This does not decide between Omega and 2 Omega, because
    ellipsoidal modulation of the companion star puts most of its power at 2 Omega and little at Omega.
  - (b) f1 is the beat omega - Omega, fp is omega - 2 Omega, and the spin is f1 + F: 37.4416 c/d, that is
    2307.60 +- 0.07 s (spin-to-orbit ratio 0.17 if F = Omega).
  - Post hoc, f1 + F has z 6.78, 3.72 and 6.63 (S34, S35, S61), and 2 f1 has z 6.28, 2.69 and 9.97 (same sectors).
    Summed over these sectors, their chance probabilities before trials are 6e-6 and 1e-6. S7-S9 are left out: at
    1800 s both frequencies lie above the 24-c/d Nyquist frequency and keep only about 26% and 20% of their amplitude
    (their z there is 0.1-1.9; `r6_posthoc_lines.json`). This hints that f1 is a
    non-sinusoidal spin with a sideband at f1 + F, but it does not exclude (b). None of these post-hoc numbers is used
    for the label (`files/data/ipmukai/posthoc_diagnostics.json`, key `J0750_posthoc_lines`;
    `files/data/ipmukai/v2_prep/r6_posthoc_lines.json`).
  - The lane wrote these numbers with inline code that it did not save as a file. A copy from its tool-call log, with
    3 local paths replaced (its header SHA-256 and the manifest's `source_sha256` are of the unmasked original), is
    `files/code/ipmukai_v2/posthoc_diagnostics_inline_1617.txt`. It is a record, not runnable as shipped: it read a
    scratch folder that was deleted.
  - The lane report's sentence "so F is probably Omega, not 2 Omega" (`files/data/records/ipmukai.md`, section 5.3)
    is superseded by this bullet; a dated line in that file says so.
- **Not seen.** TESS shows no line at Schwope et al.'s 7.50 c/d (3.20 h), nor near 7.42 c/d, the 1-day alias of F
  (1 + F; the checker tested 7.426 c/d).
- **X-ray** (`files/data/ipmukai/xray/erass_J0750.json`). eRASS1 (MJD 58977.9-58979.9) has 95 events (2.8 expected from
  background) in 13 survey passes. LRT 2.94 at f1 and 4.13 at fp; p_corr 0.46 and 0.25. Not detected. The
  pulsed-fraction limit (< 0.45 at 95%) is only indicative (section 8).

### 5.2 J1033 (1eRASS J103302.8-670141): candidate, unchanged

![Figure 2](files/fig2_j1033_j0908.png)

**Figure 2.** See the caption in `sci.json`. Numbers: `files/data/ipmukai/per_source/J1033.json`,
`files/data/ipmukai/per_source/J0908.json`, `files/data/ipmukai/posthoc_diagnostics.json` and the checker's
`J1033_out.json` and `J0908_out.json`.

- **Spin in 2021** (S37 and S38, 600 s, not read by us before): S 19.1 (z 24.7 and 23.3), p_corr 7e-20, DETECTED.
  The checker finds log10 p 17.6. The spin (205.385 c/d) lies above the 72-c/d Nyquist frequency of the 600-s
  images, so this test cannot tell the spin from its alias near 61.39 c/d, which carries the same power. In the
  barycentric frame the alias lies at 61.386 c/d (S37) and 61.383 c/d (S38), inside the test window of +-0.005 c/d
  (post hoc, `files/data/ipmukai/v2_prep/r5_reflection.json`). The rule itself calls this test "the spin at the
  600-s alias".
- **Spin frequency** (post hoc): 205.38285 +- 0.00311 (S37) and 205.38301 +- 0.00338 c/d (S38), against 205.3866,
  205.3846 and 205.3849 c/d in S64, S65 and S90. The five sectors give chi2/dof 0.79. The spin has kept its frequency
  since 2021, but no cycle count links 2021 to 2023.
- **Spin in 2019** (S10, S11, 1800 s): S 0.84, not detected. This is expected: the exposure keeps 6% of the amplitude.
- **Orbit search, 7 sectors.** No candidate. The largest S in the band is 4.1 (15.68 c/d), against S_thr = 8. The
  largest of 1000 time shuffles is 7.27. The checker's own search also finds no line (largest log10 p 3.6).
- **This orbit null is uninformative.** The controls are insensitive at this depth (1 of 15; section 6). By the rule's
  validity clause, the null says nothing against an IP. One control, HZ Pup, used a faulty S110 light curve in the
  frozen run. Re-run post hoc with a correct one, HZ Pup is still not a recovery, so the count stays 1 of 15 and this
  reading does not depend on the fault (section 6).
- **X-ray, not detected** (`files/data/ipmukai/xray/`):
  - eRASS1 (MJD 58864.6-58868.1): 137 events (5.2 from background), 22 passes, LRT 2.75 at the spin, p_corr 0.50;
    pulsed-fraction limit < 0.40 (95%).
  - Swift XRT observation 03000445001 (2026-09-22, 1249 s): 33 events (31 net), Z^2 0.95 at omega and 2.46 at 2 omega.
  - Joint eRASS1 + XRT: sum 3.71 against chi2(4), p_corr 0.89.

### 5.3 J0908 (1eRASS J090802.4-382811): weak candidate, unchanged

- **Spin.** The 312.66-s spin cannot be re-tested. S99 is off the science area, and the 600-s and 1800-s images keep
  only about 4% of its amplitude.
- **Which member is the spin?** (post-hoc re-run, added in v2 of this bundle.) In the 200-s data of S62, S89, S109 and
  S110 (Nyquist frequency 216 c/d), the 276.344-c/d line has a reflection near 432 - 276.344 = 155.656 c/d
  (555.07 s). The first check tested that reflection with a wrong sampling frequency (86400/199.9799 c/d instead of
  432 c/d). So it looked about 0.04 c/d away from the reflection and found log10 p 0.36. We re-ran its test (the logic
  of `run_other.py J0908`; code `files/code/ipmukai_v2/r5_reflection.py`, output
  `files/data/ipmukai/v2_prep/r5_reflection.json`) with fs = 432 c/d and a window of +-0.033 c/d around
  155.65562 c/d. The window was set from the time stamps alone and allows each sector's barycentric shift (up to
  -0.027 c/d within a sector). We wrote the criterion down before we made any light curve of this re-run: the
  reflection has comparable power if 0.5 <= S_refl/S_line <= 2. The script was extended after that: the photometry
  parts, a cached Gaia-cone fallback, the variant-A photometry (`photA`) and its run, and the cross-check without S110.
  It was extended again after the analysis (`summarise`). `r5_reflection.json` records the script's SHA-256 at each of
  these three stages, and the shipped file is the last one. The criterion block is unchanged (its `prereg_sha256`
  verifies).
  - Result (the pre-stated primary: the checker's shipped photometry, variant B, and its statistic log10 p): 16.31 at
    276.344 c/d and 10.70 near 155.66 c/d, ratio 0.66. So the reflection has comparable power, and power alone cannot
    tell 312.65 s from 555.07 s.
  - In each sector the two members carry the same power (z 17.1 and 17.4 in S62, 13.2 and 13.2 in S89, 6.9 and 6.8 in
    S109, 10.7 and 9.9 in S110). The stacked reflection is weaker only because it moves between sectors. The
    checker's variant A gives 20.43 and 13.62 (ratio 0.67); this variant-A run was added after the criterion was
    written and is not the pre-stated primary. The frozen photometry and statistic give S 14.80 and 11.14 (0.75), but
    these include our faulty S110 light curve (below). Without S110 they are 15.82 and 12.16 (0.77).
  - A drift test, also post hoc, favours 312.65 s. Its decision rule was written with the criterion above: it favours
    a member if that member's chi2 has p >= 0.01 and the other member's chi2 is larger by >= 9. It is the parent
    bundle's own way to pick the true member of an alias family (its section 2). Per sector, the 276-c/d member keeps
    one frequency (276.3460, 276.3436, 276.3469 and 276.3483 c/d; chi2 0.62 for 3 degrees of freedom). The 155-c/d
    member moves as the sampling predicts (155.6528, 155.6563, 155.6334 and 155.6261 c/d; chi2 30.9). On the frozen
    photometry without S110, the test gives chi2 1.31 against 23.5 (2 degrees of freedom).
  - No sideband is detected, and no sideband reflection: the checker's log10 p is 1.62 at omega - Omega, 1.10 at its
    reflection and 2.11 at omega + Omega.
- **Note on the parent bundle.** The parent's section 5.5 lists J0908's spin as 312.66 s. Its README does not say that
  the 555.07-s reflection carries the same power in each 200-s sector. But the parent had already settled the choice:
  - its survey table lists the alias ("alias 155.66 c/d = 555.1 s possible"; parent
    `files/data/survey1_erosita/ipsurvey/ipsearch/candidates.csv`, column `interpretation`);
  - its checker applied the same drift test to J0908 and preferred the 276.344-c/d member (chi2 1.3 for 3 degrees of
    freedom; parent `files/data/survey1_erosita/ipsurvey/ipsearch_check/candidates_AB_check.csv`, columns
    `alias_member_test` and `verdict`).

  Our re-run, with new photometry, a pre-stated power criterion and a post-hoc drift test, confirms the parent's
  identification of 312.66 s over 555.07 s. It adds only that power alone cannot decide in the 200-s data. It tested
  only this reflection. The parent's 312.66 s is the period of its survey fit (276.34212 +- 0.00173 c/d; parent
  `candidates.csv`, columns `lc_f` and `lc_P_s` = 312.656 s). The 276.34438 c/d tested here is the parent checker's
  member-test value (312.653 s). The two estimates, 312.66 s (parent fit) and 312.65 s (member test), agree within
  errors. So this addendum corrects no number of the parent. The `period_note` in `r5_reflection.json` calls the
  parent's label "a rounding slip"; that remark is withdrawn. We keep "312.66-s spin" as the name of the candidate.
- **The 6.803-c/d (3.528-h) line** in S8, S9 and S35 (not read by us before): S 105 (z 77, 92 and 83), DETECTED,
  localised (next star worse by dchi2 547). The checker finds log10 p 122.
- **Over seven sectors, 2019-2026:** mean 6.80369 +- 0.00032 c/d (P = 3.5275 h), chi2/dof 2.15, as run. This
  includes our faulty S110 light curve (below), whose weight is negligible: without it the mean is
  6.80370 +- 0.00032 c/d (chi2/dof 2.49). With S110 read correctly (post hoc, below) it is 6.80368 +- 0.00029 c/d
  (P = 3.5275 h), chi2/dof 2.08.
- **Gaia DR3** (post hoc; not part of the declared test) already lists a period close to this line: 6.80414 c/d for Gaia
  DR3 5621307691554972416 in its vari_short_timescale table (Eyer et al. 2023; our VizieR query of 2 Dec 2026,
  `files/data/ipmukai/v2_prep/gaia_vst_query.json`), from 2014-2017 data. Gaia gives no error. The value is
  0.00045 c/d (1.4 sigma) from our seven-sector mean as run, which includes the faulty S110 (without S110: 0.00044 c/d,
  1.4 sigma; with S110 read correctly: 0.00046 c/d, 1.6 sigma). So it is very likely the same line, but this is not
  proven. If it is, the period has kept its value to about 7e-5 from 2014-2017 to 2019-2026, which supports the
  orbital-like reading. The declared clause and the label do not use this.
- **Orbital or superhump?** The declared clause needs a maximum deviation <= 0.01 c/d. Our S110 light curve deviates
  by 0.012 c/d (sigma 0.018), so the frozen run's declared reading is "superhump-like". That light curve is not of the
  target (next bullet). Read correctly (post hoc, below), S110 gives 6.80361 +- 0.00066 c/d, and the declared clause
  reads "orbital-like" (maximum deviation 0.0032 c/d). The checker's own seven-sector fit, with its S110 light curve
  (6.8049 +- 0.0007 c/d), also reads "orbital-like" (maximum deviation 0.0022 c/d in that fit). The label does not
  depend on this, and the frozen reading stays as frozen. Physically, if Schwope et al.'s 3.60 h were the orbit,
  3.53 h would be a 2% period deficit, typical of a negative superhump. But the line keeps its frequency to
  0.003 c/d (0.05%) over seven years, which favours an orbital line.
- **Our S110 light curve of J0908 is not of the target** (found in the v2 re-run; `verdicts.pre_existing_defect` in
  `files/data/ipmukai/v2_prep/r5_reflection.json`). The frozen photometry takes each cube's frame count from a
  cube-metadata cache that was seeded from the parent survey's cache. For S110 camera 4 CCD 2 that cache held 5,212
  frames, from the earlier cube file, which held only the sector's first orbit (the current cube has 5,452 frames in
  the same span; `phot_log.orbit1_match` in `s110_correct.json`); the cube on `s3://stpubdata` now has 10,602.
  `cube_mk.cutout` computes byte offsets from the frame count, so it read the wrong pixels. A post-hoc check (code
  `files/code/ipmukai_v2/s110_cutout_check.py`, output `files/data/ipmukai/v2_prep/s110_cutout_check.json`) read the
  same cutout with both frame counts. The median image read with 5,212 frames correlates -0.02 with the one read with
  10,602 (S109, whose cached count is right: 1.00). Its median flux in the 1-px aperture is -139 e-/s, against +99 e-/s
  with 10,602 frames (S109: +105). This is the "degraded" S110 light curve that the first check reported; a dated line
  in `files/data/records/ipmukai_check.md` now corrects that word. The note `targets.J0908.orbit_vs_superhump_note` in
  `summary.json` is a post-freeze note (added by `update_summary.py` with the 17:16 edits; section 11, step 5), kept as
  written, and carries the same error ("degraded S110 light curve (4,638 of 10,602 frames kept; ..."; in fact 4,638 of
  the 5,212 frames read passed the quality cut). The light curve enters the spin and sideband tests on read data (B5,
  B4) and the seven-sector line fits. No label depends on it. The same fault affects the control HZ Pup (section 6).
- **Scope of the fault** (post hoc; code `files/code/ipmukai_v3/cube_read_record.py`, record
  `files/data/ipmukai/v3_prep/cube_read_record.json`, written at 00:28 UTC on 3 Dec 2026). The record lists every cube
  that a run of this addendum had read by then, with the cached frame count, the frame count in the cube's FITS header
  (NAXIS2), the time the cube file was last written on s3 (S3 Last-Modified) and the time of the read. The reads of the
  main session's cube-cache audit behind the next bullet are not in it: the two audit records describe them in their
  `method` fields. Of the cubes read for light curves, only the two S110 cubes of J0908 and HZ Pup differ: MAST replaced
  them on s3 on 2 Dec 2026 at 06:12 UTC, after the cache was made on 27 Nov, and every other cube matches. The stale
  reads are the frozen run (both stars), the post-hoc rebuild of section 6 (HZ Pup) and the frozen cross-check above
  (J0908). There are also four deliberate stale reads, of both stars in each of two runs: the cutout check above, and
  the run below with a copy of the stale cache entries, which checks that the frozen files are reproduced. Before the
  freeze, the coverage step also took the frame tables and positions of all 16 S110 cubes from this cache
  (`coverage_s56plus_cubewcs.csv` lists 5,212 frames for J0908's S110); it used them only to test whether each star lies
  on the CCD.
- **The parent's S110 reads** (post hoc; records `files/data/audit_cubecache/`,
  `files/data/ipmukai/v3_prep/cubecache_audit_summary.json` and
  `files/data/ipmukai/v4_prep/parent_s110_read_times.json`; code `files/code/audit_cubecache/` and
  `files/code/ipmukai_v4/parent_s110_read_times.py`). The cubes were replaced on s3 on 2 Dec 2026, 06:12-09:33 UTC.
  - Read times. The read-time record was compiled post hoc from the parent's progress logs, its run summaries and file
    times; it reads no pixels. It dates the S110 reads of the parent's two surveys to 27 Nov 2026. Survey 1's search
    run, which made the survey's light curves, ran 06:39:33-07:30:57 UTC by its progress log; its run log was last
    written at 07:27:42, and the light-curve files of its 1,015 targets with S110 data were written 06:39:48-07:27:03.
    Survey 1's vetting files were written 07:44:01-08:22:09. Its checker ran 08:24:33-09:31:25, including the photometry
    behind the parent checker's drift test above; these times are from the progress log (its result files date from
    08:29:58-09:29:08), because its scratch files were deleted. Survey 2's search ran 13:56:56-14:25:51 UTC by its
    progress log (its run log was last written at 14:25:35). The newest file of either survey dates from 18:42:14 UTC on
    27 Nov. That no other part of the parent read S110 cubes rests on the main session's audit notes (not shipped).
  - Re-reads. A post-hoc re-read with the frame count of the current headers covers the four labelled candidates of
    the parent (its sections 5.4-5.5) whose Survey 1 search uses S110: 3eRASS J071955.2-290935, 1eRASS
    J073952.8-220401, J0908 and 3eRASS J070638.3-252733. It also covers all 62 Survey 2 target-sectors with S110 data.
    It reproduces their stored S110 light curves, J0908's throughout (r 1.0; differences at most 0.16 e-/s). The
    exception is about 115 frames of each light curve in cameras 1-3, which the archive has since changed. The main
    session's audit attributes them to all-zero frames in the earlier product (inferred; its records on this are not
    shipped, see the note in `cubecache_audit_summary.json`).
  - S, for these four candidates only. S recomputed from the stored light curves equals the parent's published S. Three
    of the four lie in camera 3 CCDs 1-2, where the changed frames fall in the first 0.4 d after the mid-orbit gap. Read
    from the current (3 Dec 2026) files with the same 5,212 orbit-1 frames, their S would be slightly higher (377.97,
    247.32 and 29.39, against the published 375.37, 244.36 and 28.58). J0908's S would be 32.87 against 32.95. No label
    of these four changes. We computed none of these four Survey 1 S values with all 10,602 frames of the current files.
  - Not re-read. Survey 1 used S110 for 1,015 targets (read-time record). Its `candidates.csv` has 30 rows whose search
    used S110: the four above and 26 others, 10 of them in camera 3 CCDs 1-2 (13 of the 30). We did not re-read the S110
    data of these other targets, and we recomputed none of their statistics. No other Survey 1 or Survey 2 statistic was
    compared with the parent's results (the Survey 2 record lists single-sector peak z values from today's files for
    its 62 target-sectors; they were not compared).
- **J0908 with S110 read correctly** (post hoc, outside the frozen verdicts; code
  `files/code/ipmukai_v3/s110_correct.py` and `run_s110_correct.sh`, records
  `files/data/ipmukai/v3_prep/s110_correct/`). We ran the frozen code unchanged, with a cube cache made from the
  current (3 Dec 2026) cube headers; the fix-1 driver of section 6 gives the same numbers. A run with a copy of the
  stale cache entries reproduces the shipped per-source files exactly, and every light curve other than S110 is the same
  with either cache. With all 10,602 frames (9,114 good):
  - the spin test on read data gives B5 S 17.86 (S110 z 7.88), against 14.80 as run and 15.82 without S110;
  - the sideband test B4 still detects nothing (best p_corr 0.024);
  - the declared clause reads "orbital-like" (maximum deviation 0.0032 c/d; above).

  Keeping only the 5,212 frames of the old S110 cube gives the same readings (B5 S 18.75; maximum deviation
  0.0034 c/d). The frozen label, verdicts and values stay as frozen.
- **Not seen.** Schwope et al.'s 3.60 h (6.667 c/d) is not detected (S 2.4). No sideband of the spin is detected in
  the data read before (best p_corr 0.04 in the checker's original test).

## 6. Controls and a code bug

![Figure 3](files/fig3_controls.png)

**Figure 3.** See the caption in `sci.json`. Numbers: `files/data/ipmukai/summary.json` (`controls`) and
`files/data/ipmukai/posthoc_fix1/summary_controls_fix1.json`.

- **Corrected count: 1 of 15 full recoveries** (V1025 Cen, 17.0173 c/d; omega - Omega sideband p_corr 9e-18). So the
  rule's verdict is "insensitive at this depth (1 of 15)". Among the 6 controls at G >= 17 the procedure recovered 1.
- **A faulty sector in one control** (found in the v2 re-run). HZ Pup's S110 light curve was read from the wrong part
  of its cube file, for the same reason as J0908's (section 5.3): the cache held 5,212 frames for S110 camera 3 CCD 4,
  and the cube has 10,602. Among the controls only HZ Pup's S110 cube is affected (among the targets, J0908's): MAST
  replaced it on 2 Dec 2026 at 06:12 UTC, after the cache was made on 27 Nov, and every other control cube matches its
  header (section 5.3). At HZ Pup's strongest
  low-band line (4.68 c/d), S110 has z 0.23, against 7.4-87 in its five other sectors. The median image of the cutout
  as read correlates 0.01 with the one read with 10,602 frames (post hoc,
  `files/data/ipmukai/v2_prep/s110_cutout_check.json`).
- **HZ Pup with S110 read correctly** (post hoc, outside the frozen verdicts;
  `files/data/ipmukai/v3_prep/s110_correct/`, method in section 5.3). With all 10,602 frames, S110 has z 77.55 at 4.68
  c/d. HZ Pup's 4.682-c/d candidate (S 127.8) then passes the off-target test (p_off 0.02) and is localised. But no
  sideband is detected (best p_corr 0.12), so it is not an accepted orbit, and it lies 0.033 c/d from the published
  4.715 c/d. So HZ Pup is still not a recovery. The threshold stays S_thr = 8. Keeping only the 5,212 frames of the old
  cube gives the same answer (p_off 0.06, best sideband p_corr 0.10). Neither count changes: 1 of 15 with the post-hoc
  overflow fix (below), and 2 of 15 as the frozen run wrote it.
- **The frozen run wrote "2 of 15, SENSITIVE".** It also counted PBC J0927.8-6945. Its accepted 5.0372 c/d was not a
  recovery:
  - it is the first spectral-window sidelobe of the real line at 4.9798 +- 0.0002 c/d;
  - the real line is 0.0306 c/d from the published 5.0104 c/d, outside the 0.03-c/d tolerance.

  The frozen values are kept in `summary.json` under `as_written_by_frozen_run`.
- **The bug: the strongest lines were never candidates.**
  - The statistic used `-log` of the Gamma survival function (`mk_core.S_stat`). That function underflows to zero for
    S above about 310, so S became +inf.
  - The peak finder (`mk_core.local_max`) kept only finite S. So the strongest lines were silently dropped, and their
    sidelobes were promoted instead.
  - Lines dropped: PBC J0927.8-6945 at 4.98 and 9.96 c/d, and IGR J17014-4306 at 3.745 c/d.
  - In fixed tests where S was infinite, the recorded best frequency and the z per sector were also wrong: they come
    from the edge of the infinite plateau, not from the peak (for example V1025 Cen's spin, 40.2403 against
    40.2478 c/d). No verdict or label uses these values.
  - No target result is affected. No target statistic is non-finite. The checker's independent J1033 search finds no
    strong line. The re-run below repairs no J1033 grid point.
  - The parent bundle's Survey 1 code (`ipcore.logp_gamma`) switches to an asymptotic formula for p below 1e-290, so
    this overflow does not occur there.
- **Post-hoc re-run** (labelled post hoc; it does not replace the frozen verdict; `files/code/ipmukai_fix1/`,
  `files/data/ipmukai/posthoc_fix1/`).
  - Only `S_stat` was replaced. Where the frozen value is infinite, the new code uses an exact, overflow-free value.
    It keeps every finite value bit for bit. The driver checks the rule hash and all ten frozen code hashes first
    (on the project files; on the bundle copies this check stops, section 11, step 6).
  - The light curves of the 15 controls and J1033 (76 sectors) were rebuilt with the frozen photometry. All 76 match the
    frozen run in the number of good frames (`n_good`), the target's column on the CCD (`x_ccd`) and the cadence. The
    rebuild used the same cube-metadata cache, so it repeats HZ Pup's S110 fault (removed in the v3 run above). For
    all 16 sources, the threshold S_thr, the shuffle maxima and the off-target maxima equal the frozen values exactly
    (`files/data/records/ipmukai.md`, section 4.1; `posthoc_fix1/comparison.json`).
  - Result: still **1 of 15**. PBC's 4.9798-c/d line is now accepted, with an omega - Omega sideband (p_corr
    1.7e-216), but it misses the tolerance by 0.0006 c/d. IGR J17014's 2-Omega line becomes a candidate, but its
    sideband fails the random-frequency test (p_rand 0.0092 against 0.01/18).
  - J1033 is reproduced exactly. Elsewhere the only changes are infinite S values that become finite (their best
    frequencies move to the peak) and some sideband p_rand values of unchanged candidates in IGR J17014-4306 and
    PBC J0927.8-6945. These move because the random-frequency exclusions depend on the candidate set. No verdict
    changes.
- **Why the other controls fail** (details in `files/data/records/ipmukai.md`, section 4):
  - TX Col: orbit and sideband found, but a G 15.1 star 2.6" (0.12 px) away fits better. The test cannot separate
    stars this close.
  - IGR J16500-3307: orbit and sideband found, but p_off is 0.18 in its crowded field.
  - UU Col and HZ Pup: a line 0.4-0.7% from the orbit, with the sideband only at the published Omega. So the line is
    not the orbit.
  - IGR J17014-4306: orbit and harmonics found; no sideband passes the random-frequency test.
  - CC Scl: orbit line without a sideband.
  - Swift J0717.8-2156 (G 18.0): no candidate above the threshold. IGR J08390-4833 and WX Pyx: their candidates lie
    about 0.9 and 1.3 c/d from the published orbit, and none has a sideband.
  - The four bulge or ecliptic controls at G 16.9-18.4 with 1-2 sectors: no accepted orbit. One of them
    (1RXS J180431.1-273932) has a candidate that is not localised.

## 7. Independent checks

Separate AI agents (same model as the lane; `files/sciscape/agents.json`) checked the lane four times. They can share
errors with it.
- **First check** (2 Dec 2026, 16:20-16:53 UTC; `files/data/records/ipmukai_check.md`, code `files/code/ipmukai_check/`,
  numbers `files/data/ipmukai_check/`). It used its own cube reader, its own PSF-weighted photometry and its own
  spectra.
  - It verified the blind order, the rule hash, the ten code hashes (on the project files) and the coverage finding.
  - It reproduced the three labels.
  - It found the control bug (section 6). This was its one blocking item.
  - Its J0750 caveats are in section 8.
- **Second check** (17:18-17:27 UTC). Two blocking items: three end times in the lane notes that had not been reached
  when they were written, and the wording on Schwope et al.'s period. It also raised several nonblocking items, among
  them clearer wording on the bug, unsaved inline code that had edited `summary.json` (now
  `files/code/ipmukai_fix1/inline_snippets_1716.txt`) and the overwritten frozen `summary.json` (it can be rebuilt,
  section 11 step 5). Its report is not in this bundle. Fixes: `files/code/ipmukai_fix1/update_summary_fix2.py` and
  the correction logs in `files/data/records/ipmukai.md`, which list them.
- **Third check** (17:49:59-17:55:52 UTC; `files/data/ipmukai/check2_20261202T1755Z.json`, named check2 because it
  was the lane's second re-check). One blocking item: another unreached end time ("16:55"; now "16:53"). Four small
  items. Fixes: `files/code/ipmukai_fix3/update_summary_fix3.py`
  (19:12:54 UTC) and the correction logs. Fix 3 ended at 19:14:39 UTC (lane progress log).
- **Fourth check** (a separate agent, after fix 3). It found no blocking item and reported the lane ready at 19:19 UTC.
  One wording item in the lane report stayed open; the builder of this bundle fixed it (change log, 20:10:24). Its
  report is not in this bundle.
- No check changed a target label.

## 8. Limitations

- **"Probable IP" is the rule's label, not a confirmation.**
  - No spin is detected in X-rays. eRASS1 and XRT are too shallow: the same eRASS1 pipeline did not detect
    window-matched known IPs either (lane report, section 7).
  - J0750's 3.735-h period conflicts with the likely 3.20-h orbital period of Schwope et al. 2026. They do not say
    how they derived it (their Table B.2 gives "IP", "cand, soft X" and 3.20 h, with no second period). A TESS origin
    is unlikely:
    - Their TESS light curves (data to S96, from official and community pipelines) covered 24 of their 156 CVs (their
      Sect. 3.2: "Until then, TESS observed 24 of the objects presented here"). We read this as CVs with such light
      curves: TESS images cover most of the sky, J0750 included (S7-S9, S34, S35 and S61, all before S96).
    - MAST holds no pipeline light curve of TIC 268759185 (our query of 2 Dec 2026: code
      `files/code/ipmukai_v2/mast_lc_query.py`, output `files/data/ipmukai/v2_prep/mast_tic268759185_lightcurves.json`).
      The nearest light curves are of stars 28" and 35" away.
    - Our TESS data show F in each of the five new sectors (z 49-115) and nothing at 7.50 c/d (section 5.1).
    - J0750 is not among their 11 objects with MDM time-resolved spectroscopy (their Sect. 4.1.3;
      `files/data/ipmukai/v2_prep/schwope2026_checks.json`).

    So the 3.20 h more likely comes from ground-based data. If so, the 1-day alias of F (about 7.42 c/d, 3.23 h; 1%
    from 3.20 h) is one possible reconciliation. It cannot be tested without their light curve, and we did not read
    their per-object online products. The lane report (section 7) said that the 3.20 h may come from TESS; a dated
    correction line there now says the same as this bullet.
  - The 3.735-h line F may be twice the orbital frequency (orbit 7.47 h) rather than the orbital frequency. The
    absence of power at F/2 does not decide this (section 5.1). A 7.47-h orbit would also differ from Schwope et al.'s
    3.20 h. The spin may also be 2307.6 s (f1 + F), with 2786 s the beat. That reading lies outside the rule's wording
    "spin 2786 s or 3513 s, the other the beat".
  - Read literally, the criteria of section 2 could be met by an orbit inferred from two stable periods. We do not
    use them that way here: the orbit conflicts with Schwope et al., no cycle count links the sectors, and the frozen
    rule never claims "Mukai-confirmed" from optical data.
  - The wording on Mukai's criteria differs in two places. Section 2 restates the parent's criteria, where (3) is a
    coherent period and no X-ray spin is needed; the lane report (`files/data/records/ipmukai.md`, sections 0 and 6)
    instead counts "(3) X-ray spin, not met". And the parent calls systems without an orbital period "probable",
    while here "probable IP" comes with an orbit reading (3.735 h). Either way, "probable IP" is the label of the
    frozen rule (`rule.json`, key `outcomes`), not a class of Mukai's.
- **J0750's evidence is weaker than its S values suggest.**
  - The 3513-s re-detection rests mainly on S34. In S35 its z is 2-4 in every photometry. With a 0.5-day detrend the
    independent checker's p_rand at 600 s is 0.0027 in both of its photometries, above the 0.0025 gate, so it fails
    there. With the rule's 0.3-day detrend the checker gets 0.0017, which passes (section 5.1).
  - The 2019 (1800-s) 3513-s detection is not reproduced by the checker (p_corr 0.04). In 2019, f1 and fp also lie
    above the Nyquist frequency, so the 1800-s rows show only that power persists (section 5.1).
  - The relation f1 - fp = F was seen in S61 before the freeze, so the new data test persistence only.
  - If 3513 s is the spin, then 2786 s is omega + Omega, not the beat.
- **Frequency errors are underestimated.** The two pipelines' F differ by 0.0024 c/d, 3.7 times the quoted error. So
  the per-sector errors miss photometric systematics.
  - "Stable" in section 5.1 rests on the frozen pipeline's six-sector fits (chi2/dof 1.15, 1.21 and 1.39). The checker's
    fits give chi2/dof 0.51 (F), 3.17 (f1) and 2.89 (fp) (`files/data/ipmukai_check/j0750_out.json`, `fits`). So in the
    checker's photometry f1 and fp scatter more than their errors allow.
  - The checker's relation over the five new sectors alone is f1 - fp - F = -0.0034 +- 0.0033 c/d (`relation_new`).
- **The orbit search is insensitive at G about 17.5-18.** It recovered 1 of the 6 controls at G >= 17. The injection
  test of the lane brief (5,000 injections at G 17.5-18; not part of the frozen rule) was not run.
- **Loose tests.** The 0.03-c/d recovery tolerance is about 100 times the frequency precision of a multi-sector stack,
  so it admits lines near the orbit (UU Col's line is 0.029 c/d from its orbit). The sideband test separates system
  lines from noise, but not the orbit from its harmonics (PBC's 14.94 and 19.92 c/d passed it).
- **Localisation** cannot separate stars closer than about 0.5 px (10"). A companion within about 5" cannot be
  excluded.
- **Super-Nyquist lines.** These tests lie above a Nyquist frequency (post-hoc numbers in
  `files/data/ipmukai/v2_prep/r5_reflection.json`):
  - J0750 in S7-S9 (1800 s; Nyquist 24 c/d): f1 and fp and their reflections (16.99 and 23.41 c/d) carry the same
    power, and the reflections also differ by F (section 5.1). The checker agrees: f1 has log10 p 19.33 and its
    reflection 19.75; fp has 1.98 and its reflection 1.96 (`files/data/ipmukai_check/j0750_out.json`, `C2_1800`).
  - J1033 in S37 and S38 (600 s; Nyquist 72 c/d): the spin test is equally a test at the alias near 61.39 c/d
    (section 5.2).
  - J0908 in S62, S89, S109 and S110 (200 s; Nyquist 216 c/d): the spin's reflection near 155.66 c/d carries the
    same power in each sector, so power alone cannot pick the spin. The drift between sectors favours the 312.66-s
    spin (276.344 c/d), as the parent's own checker had found (section 5.3).

  The J0750 label rests on the 600-s tests, where f1 and fp lie below the Nyquist frequency.
- **A wrong statement in our records, not in the rule.** The rule says that super-Nyquist reflections carry the same
  power. The lane report (section 7) and the first check (section 4) called this false for 200-s data, and v1 of this
  bundle repeated that. Their evidence was the first check's J0908 test, which used a wrong sampling frequency
  (section 5.3). With fs = 432 c/d the reflection carries the same power as the line in each 200-s sector. Dated
  correction lines in `files/data/records/ipmukai.md` and `files/data/records/ipmukai_check.md` now say so.
- **J0908's sub-verdict is a data artefact.** "Superhump-like" comes from an S110 light curve that is not of the target
  (section 5.3). With S110 read correctly (post hoc), the declared clause reads "orbital-like". The same fault affects
  one control, HZ Pup, which is still not a recovery when its S110 is read correctly (section 6).
- **X-ray limits are rough.** For J0750 the random-frequency LRT median is 9.95, far above the constant-rate model.
- **A second, small bug** (`mk_core.aliases`) missed some low-band vetoes. No candidate or top-5 peak lies within
  0.05 c/d of them, and vetoes can only remove frequencies, so no outcome changes.
- **Data read before the freeze.** The S56 and later light curves of all three stars were read by the parent bundle's
  survey and its checker. This is disclosed in the rule (`prior_reads_disclosed`). J0908's sideband and spin tests and
  the S61 member of J0750's stability fits use such data.
- **"Not read before" means not read by us.** These FFIs have been public since 2019 and 2021, and we cannot know
  whether anyone else analysed them. Schwope et al. 2026 derived Lomb-Scargle periods from TESS light curves made by
  official and community pipelines, with data up to sector 96 (their sections 3.2 and 4.3). Public pipelines also
  made light curves of nearby, brighter stars from these images. MAST holds no pipeline light curve of J0750 itself
  (the Schwope et al. item above). In the rule (`rule.json`, "never read") the words mean not read by this project.
  The lane report's wording overstated the scope: "data nobody had read" (its section 0, J0750) and "never read
  before" (its section 0, J1033) should say "not read by this project"; a dated correction line in
  `files/data/records/ipmukai.md` says so. Every other "never read" or "never-read" in the shipped rule, lane report
  and check report has the same meaning: not read by this project. Our test was blind to these data. Others may have
  read them.

## 9. Novelty and prior reports

- We did not search ADS again for this addendum. On 2 Dec 2026 the judges of our seventh idea round searched ADS full
  text for the three Gaia DR3 ids and names and found only Schwope et al. 2026. That search covered ids and names,
  not period values. The lane report quotes this and says it was not re-checked (`files/data/records/ipmukai.md`,
  section 7). Schwope et al.'s likely orbital periods (3.20 h for J0750, 3.60 h for
  J0908) differ from our TESS lines.
- **The IP suggestion for J0750 is not new.** Schwope et al. already call J0750 an "IP candidate" (parent bundle,
  section 5.5). By their Sect. 4.5, "IP candidate" means that they found no periodic pulsation. What is new here is
  the TESS test, frozen before the data were read, that its lines and their relation persist in data that we had not
  read before.
- The lane checked the local arXiv metadata to 2026-12-01 (titles and abstracts): no paper on any of the three
  (`files/data/records/ipmukai.md`, section 7).
- **Re-check while this bundle was made** (2 Dec 2026, 20:36 UTC). We searched our local copy of the arXiv metadata
  (newest entry created 2026-12-01, updated 2026-12-02) in titles, abstracts, comments and journal references. Search
  strings: the three eRASS names, short coordinate forms (for example J075023, J0750-4810, 07:50:23), the Gaia DR3
  ids, the TIC ids, and J0750, J1033 and J0908. No paper is on any of the three. The hits on the short strings are
  other objects (for example the pulsar PSR J0908-4913).
- **Earlier catalogue report of a 3.53-h period of J0908** (found for v2 of this bundle). Our earlier searches covered
  papers only. A catalogue check (VizieR I/358/vst on the CfA mirror, 2 Dec 2026; code
  `files/code/ipmukai_v2/vizier_vst_query.py`, record `files/data/ipmukai/v2_prep/gaia_vst_query.json` and the raw
  answers in `files/data/ipmukai/v2_prep/vizier_raw/`) found that Gaia DR3 (vari_short_timescale; Eyer et al. 2023)
  lists a frequency of 6.80414 c/d for J0908 (Gaia DR3 5621307691554972416; G-band data 2014-2017, 56 field-of-view
  transits; the G-band range, 95th minus 5th percentile of all its photometry, is 0.61 mag). Gaia gives no error. The
  value is 0.00045 c/d from our seven-sector mean of 6.80369 +- 0.00032 c/d, which includes our faulty S110 light curve;
  with S110 read correctly (post hoc) the mean is 6.80368 +- 0.00029 c/d and the offset 0.00046 c/d (section 5.3). So it
  is very likely the same line, but this is not proven. So a 3.53-h period of J0908 was public before this addendum. The
  parent's README did not mention it, though its candidates table lists the line (`candidates.csv`, 6.8029 c/d). What we
  add is that the line persists in TESS from 2019 to 2026. Gaia's vari_short_timescale table gives 44.10 c/d for J0750
  and 57.17 c/d for J1033; these match none of our lines.
- **Earlier disclosure by us.** A short summary of the J0750 result, with a figure, appeared on our own progress page
  at 20:08 UTC on 2 Dec 2026, before this README was started. The page is open to anyone with its link but is not
  indexed or announced. The summary gave the label, the S values, the six-sector frequencies, f1 - fp - F, the dchi2
  values and the caveats, but no code or data.
- The Swift XRT observation of J1033 on 2026-09-22 (not requested by us) shows that someone else is interested in
  J1033.
- Nothing here uses Gaia DR4. We have not checked it.

## 10. Data and code availability

- **TESS FFIs**: TESScut cubes in the public AWS bucket `s3://stpubdata`, read anonymously by byte range. The light
  curves were not kept; they can be rebuilt (section 11).
- **Gaia DR3 neighbours** for localisation: the CfA mirror of VizieR (I/355/gaiadr3), set through the astroquery
  configuration of the build machine (section 11, step 3). No ESA or Gaia-archive endpoint was used. In the v2 re-run
  (section 5.3) VizieR was down, so the frozen photometry's neighbour lists were read from astroquery's local cache of
  a CfA answer of 27 Nov 2026 (same catalogue and radius); the re-run reproduced the shipped values exactly.
- **eRASS1 events**: the public eROSITA-DE DR1 files (MPE eRODat). The extracted events are in
  `files/data/ipmukai/xray/erass_J0750.npz` and `erass_J1033.npz`; the catalogue rows are in
  `files/data/ipmukai/xray_step0/erass1_catalog.json`.
- **Swift XRT**: observation 03000445001 from HEASARC.
- **v2 checks** (2 Dec 2026, after the review): the eROSITA-DE DR1 acknowledgement page, the HEASARC FAQ, MAST
  (holdings of TIC 268759185) and VizieR I/358/vst (Gaia DR3 short-timescale table, CfA mirror). Records with URLs,
  times and SHA-256 are in `files/data/ipmukai/v2_prep/`. The raw web pages are not copied; their SHA-256 are in the
  records.
- **v3 checks** (3 Dec 2026, after the review of v2; all post hoc): the ESO, SDSS and XMM-Newton acknowledgement pages
  and five Einstein Probe Science Center pages, fetched 00:15:21-00:17:58 UTC (`date -u`; record
  `files/data/ipmukai/v3_prep/acknowledgements_v3.json`, request log `ack_fetch_log_v3.json`, code
  `files/code/ipmukai_v3/fetch_acknowledgements_v3.py`; raw pages not copied, their SHA-256 are in the record); the S3
  headers of every cube that a run of this addendum had read by 00:28 UTC (`cube_read_record.json`; the reads of the
  cube-cache audit are described in the audit records, section 5.3); the S110 re-runs (`s110_correct/`); and a summary
  of the main session's cube-cache audit (`cubecache_audit_summary.json`; Terms) with two of its records
  (`files/data/audit_cubecache/`, code `files/code/audit_cubecache/`). The audit's raw inventory is not copied, because
  it names private cache folders.
- **v4 checks** (3 Dec 2026, after the review of v3; post hoc): ESO's DOI table, read once at 02:11:50-02:12:11 UTC
  (`date -u`; record `files/data/ipmukai/v4_prep/eso_doi_check.json`, request log `eso_doi_fetch_log.json`, code
  `files/code/ipmukai_v4/fetch_eso_doi.py`; raw page not copied, its SHA-256 is in the record), and the read times of
  the parent's S110 reads (`parent_s110_read_times.json`, code `parent_s110_read_times.py`; section 5.3).
- **Copies**: `files/data/copied_files_manifest.csv` lists every copied file with its source path in the project, the
  SHA-256 of the source and of the copy, the number of path replacements and a note. 31 text copies had local paths
  replaced by project-relative paths or masked with placeholders such as `<session transcript>`, `<workflow run>` and
  `tmp/` (`files/code/bundle/collect_inputs.py`, and for the v2, v3 and v4 copies `collect_v2_inputs.py`,
  `collect_v3_inputs.py` and `collect_v4_inputs.py` in the same folder, list the replacement types). So, for example,
  `inline_snippets_1716.txt`, `check2_20261202T1755Z.json` and `posthoc_diagnostics_inline_1617.txt` are no longer
  verbatim; the manifest gives the SHA-256 of each original. (The header of `posthoc_diagnostics_inline_1617.txt` says
  "Copied VERBATIM" and gives the SHA-256 of the original command text, `f9d25e2e...`; the shipped command text, with 3
  paths replaced, hashes to `9cbd9d99...`.) All other copies are byte-identical. The note column confirms that the
  project files of the ten frozen code files match the hashes in `rule.json`.
- **Frozen code with replaced paths.** Three of these 31 copies are frozen code, so their SHA-256 differs from
  `rule.json` `code_sha256` (section 3). No other line differs. Here `<project root>` and `<scratch root>` stand for
  absolute folders on the build machine:
  - `coverage_mk.py` (1 line): `sys.path.insert(0, '<project root>/code/ipmukai')` became
    `sys.path.insert(0, 'code/ipmukai')`;
  - `cube_mk.py` (3 lines): `sys.path.insert(0, '<project root>/code')` became `sys.path.insert(0, 'code')`;
    `META_DIR = Path('<scratch root>/ipmukai.ubEm/cubemeta')` became `Path('scratch/ipmukai.ubEm/cubemeta')`;
    `SEED_DIR = Path('<scratch root>/ipsearch.G5aN/cubemeta')` became `Path('scratch/ipsearch.G5aN/cubemeta')`;
  - `mk_xray.py` (2 lines): `sys.path.insert(0, '<project root>/code/j0407_xray')` and
    `sys.path.insert(0, '<project root>/code/ipconfirm')` became `'code/j0407_xray'` and `'code/ipconfirm'`.
  We keep these paths private, as in the parent bundle (its `survey.py`). So the hash match of these three files can
  be checked only on the project files.
- **Third-party data** (Gaia, eRASS1, Swift and VizieR extracts) keep their providers' terms and need the providers'
  acknowledgements (next item). The bundle LICENSE covers our own text, figures, data products and code.
- **Acknowledgements.** This work uses data from the TESS mission, public at the Mikulski Archive for Space Telescopes
  (MAST). NASA's Science Mission Directorate funds the TESS mission. The provider texts below are copied word for word
  from the providers' pages or standard wording (records in `files/data/ipmukai/v2_prep/acknowledgements_all.json`).
  This work is based on data from eROSITA, the soft X-ray instrument aboard SRG, a joint Russian-German science mission
  supported by the Russian Space Agency (Roskosmos), in the interests of the Russian Academy of Sciences represented by
  its Space Research Institute (IKI), and the Deutsches Zentrum für Luft- und Raumfahrt (DLR). The SRG spacecraft was
  built by Lavochkin Association (NPOL) and its subcontractors, and is operated by NPOL with support from the Max Planck
  Institute for Extraterrestrial Physics (MPE). The development and construction of the eROSITA X-ray instrument was led
  by MPE, with contributions from the Dr. Karl Remeis Observatory Bamberg & ECAP (FAU Erlangen-Nuernberg), the
  University of Hamburg Observatory, the Leibniz Institute for Astrophysics Potsdam (AIP), and the Institute for
  Astronomy and Astrophysics of the University of Tübingen, with the support of DLR and the Max Planck Society. The
  Argelander Institute for Astronomy of the University of Bonn and the Ludwig Maximilians Universität Munich also
  participated in the science preparation for eROSITA.
  The eROSITA data shown here were processed using the eSASS software system developed by the German eROSITA consortium.
  (We used the DR1 calibrated event files, which are eSASS products, and read them with our own Python code; we did not
  run eSASS tasks ourselves.)
  The signed parent bundle tess-ip-spins also used eROSITA-DE data (DR1 and DR2) and left out the eROSITA-DE text above.
  That text applies to the parent as well. The parent also used Gaia, HEASARC and VizieR data without the texts below;
  they apply to it too.
  This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
  processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
  in particular the institutions participating in the Gaia Multilateral Agreement. We cite the Gaia mission paper (Gaia
  Collaboration, Prusti et al. 2016) and the DR3 paper (Gaia Collaboration, Vallenari et al. 2023).
  This research has made use of data, software and/or web tools obtained from the High Energy Astrophysics Science
  Archive Research Center (HEASARC), a service of the Astrophysics Science Division at NASA/GSFC and of the Smithsonian
  Astrophysical Observatory's High Energy Astrophysics Division. (Swift XRT observation 03000445001.)
  This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI : 10.26093/cds/vizier).
  The original description of the VizieR service was published in 2000, A&AS 143, 23. (Ochsenbein et al. 2000; we used
  its CfA mirror.)

  The parent also used ESO, SDSS-V and XMM-Newton data without the texts that these providers ask for. We copied them
  word for word from the providers' pages on 3 Dec 2026 (`files/data/ipmukai/v3_prep/acknowledgements_v3.json`). They
  apply to the parent; this addendum uses none of these data.
  - ESO (https://archive.eso.org/cms/eso-data-access-policy.html), for the parent's X-shooter frames of
    SWIFT J0407.9-7913 (programme 112.25LU.001) and EFOSC2 frame of J0750 (programme 110.24DX.001). For raw data:
    "Based on observations collected at the European Southern Observatory under ESO programme(s) TP.C-NNNN(R) or
    PPP.AAAA.nnn"

    Filled in for the parent (our filling, not ESO's words): "Based on observations collected at the European
    Southern Observatory under ESO programme(s) 112.25LU.001 and 110.24DX.001". For processed data, which covers the
    parent's three X-shooter phase-3 spectra:
    "Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/NNN"

    Filled in for the parent (our filling, not ESO's words): "Based on data obtained from the ESO Science Archive
    Facility with DOI(s): https://doi.org/10.18727/archive/71". ESO's policy takes NNN from the DOI column of its table
    at https://archive.eso.org/wdb/wdb/doi/collections/query. We read that table once, on 3 Dec 2026 at 02:11 UTC
    (record `files/data/ipmukai/v4_prep/eso_doi_check.json`). It lists 10.18727/archive/71 for the collection
    XSHOOTER, "XSHOOTER ECHELLE pipeline-reduced spectroscopic data", made by ESO. By their headers, the parent's three
    spectra (ADP.2023-10-09T08:12:16.805, .809 and .814) are such products: ORIGIN 'ESO', INSTRUME 'XSHOOTER', PROCSOFT
    'xshoo/3.6.5a' and OBSTECH 'ECHELLE,SLIT,NODDING'. We did not read the ESO release description to which their
    archive rows point (number 70). The table's other collections that name X-shooter (XSL, archive/72; XShootU,
    archive/95; PNe-XSHOOTER, archive/116) are principal investigators' collections. The record's `xshooter_rows` keeps
    only the rows whose cells contain "XSHOOTER", so it omits XSL and XShootU; we read those two rows from the saved
    page (not shipped; its SHA-256 is in the record).
  - SDSS-V (https://www.sdss.org/collaboration/citing-sdss/), for the parent's DR20 spectrum of IGR J14298-6715:
    "Funding for the Sloan Digital Sky Survey V has been provided by the Alfred P. Sloan Foundation, the Heising-Simons
    Foundation, the National Science Foundation, and the Participating Institutions. SDSS acknowledges support and
    resources from the Center for High-Performance Computing at the University of Utah. SDSS telescopes are located at
    Apache Point Observatory, funded by the Astrophysical Research Consortium and operated by New Mexico State
    University, and at Las Campanas Observatory, operated by the Carnegie Institution for Science. The SDSS web site is
    www.sdss.org. SDSS is managed by the Astrophysical Research Consortium for the Participating Institutions of the
    SDSS Collaboration, including the Carnegie Institution for Science, Chilean National Time Allocation Committee
    (CNTAC) ratified researchers, Caltech, the Gotham Participation Group, Harvard University, Heidelberg University,
    The Flatiron Institute, The Johns Hopkins University, L’Ecole polytechnique fédérale de Lausanne (EPFL),
    Leibniz-Institut für Astrophysik Potsdam (AIP), Max-Planck-Institut für Astronomie (MPIA Heidelberg),
    Max-Planck-Institut für Extraterrestrische Physik (MPE), Nanjing University, National Astronomical Observatories of
    China (NAOC), New Mexico State University, The Ohio State University, Pennsylvania State University, Smithsonian
    Astrophysical Observatory, Space Telescope Science Institute (STScI), the Stellar Astrophysics Participation Group,
    Universidad Nacional Autónoma de México (UNAM), University of Arizona, University of Colorado Boulder, University of
    Illinois at Urbana-Champaign, University of Toronto, University of Utah, University of Virginia, Yale University,
    and Yunnan University."
    SDSS also asks SDSS-V papers to cite the SDSS-V overview paper (Kollmeier et al. 2026) and, for Milky Way Mapper
    and Black Hole Mapper data, the papers on the telescopes and spectrographs (Gunn et al. 2006, Bowen & Vaughan 1973,
    Smee et al. 2013; full list in the record). The parent cites none of them.
  - XMM-Newton (https://www.cosmos.esa.int/web/xmm-newton/publication-guidelines), for the parent's observation
    0902370101 of ZTF18abjwsby (2022-07-02) and its XMM-Newton data of six X-ray controls of its IGR J14298-6715 test
    (observations 0601270101, 0551430301, 0601270401, 0305970101, 0721790201 and 0201290201; parent
    `files/code/ipconfirm/datasets.py`), "preferably as a footnote to the title":
    "Based on observations obtained with XMM-Newton, an ESA science mission with instruments and contributions directly
    funded by ESA Member States and NASA"

    For the slew-survey source XMMSL2 J165018.9-555332 (1eRASS J165019.4-555334), the XMMSL2 user guide asks for this
    text if the catalogue helped (its words: "the following acknowledgment would be appreciated"). The guide's
    reference list (its section 13) includes Saxton et al. 2008, the paper on the first slew catalogue (XMMSL1); the
    guide does not ask for it to be cited. The text:
    "This research has made use of data obtained from XMMSL2, the Second XMM-Newton Slew Survey Catalogue, produced by
    members of the XMM SOC, the EPIC consortium, and using work carried out in the context of the EXTraS project
    ("Exploring the X-ray Transient and variable Sky", funded from the EU's Seventh Framework Programme under grant
    agreement no. 607452)."
  - Einstein Probe: the parent's FXT data (observations 8500000374, 8500000377, 8500000379 and 8500000380) came from
    ESA's Einstein Probe archive. The five Einstein Probe Science Center pages that we could read give no
    acknowledgement text. ESA's Einstein Probe pages were not fetched (this step was not allowed to contact them). So
    the Einstein Probe acknowledgement is still missing.

  Still not acknowledged by the parent: the XMM-Newton data of its six X-ray controls (the XMM-Newton text above applies
  to them), its NuSTAR data (observations 30801004002 of ZTF18abjwsby and 30460016002 of the control IGR J16547-1916;
  parent `files/code/ipconfirm/datasets.py`) and other services, for example SIMBAD, the UK Swift Science Data Centre
  (LSXPS), the Chandra Source Catalog 2.2, the XMM-Newton serendipitous source catalogue and AAVSO VSX (list in the
  record). This addendum does not supply a NuSTAR text, and it does not check or supply those of the other services.

## 11. How to reproduce

Environment: Python 3.12 with numpy, scipy, pandas, pyarrow, astropy, astroquery, matplotlib and boto3. pyarrow is
needed because `cube_mk.py` writes and reads its cube-metadata cache as parquet; pandas does not install it. The v2
and v3 query scripts also need httpx (`mast_lc_query.py`, `vizier_vst_query.py`, `fetch_acknowledgements.py`,
`fetch_acknowledgements_v3.py`; project: httpx 0.28.1), and `schwope_checks.py` and `fetch_acknowledgements_v3.py`
need PyMuPDF (`fitz`). The
project environment (checked on 2 Dec 2026) has Python 3.12.15, numpy 2.5.5, scipy 1.18.1, pandas 3.1.1, pyarrow
26.0.1, astropy 8.0.3, astroquery 0.4.11 and boto3 1.44.7. Code paths are relative to a project root that contains
`code/`, `results/` and a local `scratch/` folder. To set it up, copy `files/code/` of this bundle to `code/` and
`files/data/ipmukai/` to `results/ipmukai/`. Then copy, from the parent
bundle, `files/code/tesslib/`, `files/code/j0407_xray/` and `files/code/ipconfirm/` to `code/`. Run the commands of
steps 2-9 from the project root.

1. **Figures** (from the bundle root; numpy and matplotlib):
   ```
   python3 files/code/figures/fig1_j0750.py
   python3 files/code/figures/fig2_j1033_j0908.py
   python3 files/code/figures/fig3_controls.py
   ```
   The shipped PNGs were made with Python 3.12.3, numpy 1.26.4 and matplotlib 3.6.3; with these versions the scripts
   reproduce them byte for byte. Newer matplotlib versions draw the same content with slightly different text.
2. **Rule and code check**: `sha256sum results/ipmukai/rule.json` must give `1554a337...94d4`. For the ten
   files named in the `code_sha256` of `rule.json`, `sha256sum` gives that hash for seven. For `coverage_mk.py`,
   `cube_mk.py` and `mk_xray.py` it gives the `copy_sha256` of the manifest instead (section 10). (`run_many.sh` has
   no `code_sha256` entry.)
3. **Light curves** (the frozen photometry; it reads TESScut cubes from `s3://stpubdata` and Gaia DR3 neighbours
   within 150" through astroquery's VizieR client): `python3 -B code/ipmukai/mk_phot.py results/ipmukai/sources.csv
   scratch/ipm <name> [<name> ...]`. Light curves go to `scratch/ipm/lc/`. With the bundle copy of `cube_mk.py` the
   cube cache goes to `scratch/ipmukai.ubEm/cubemeta/`, which `cube_meta()` creates. The post-hoc rebuild of 76 sectors
   with the same photometry matched the frozen run (section 6). Notes:
   - Check `scratch/ipm/phot_log.csv`: every sector should read "ok ..." or "exists". If an import fails (for example
     when pyarrow is missing), `mk_phot.py` writes an "ERR ..." line for every sector, makes no light curves and
     still exits 0.
   - The VizieR server is the one set in the astroquery configuration. Our build machine sets `[vizier] server =
     vizier.cfa.harvard.edu`; the assignment in `mk_phot.gaia_cone` has no effect, and astroquery's default is
     vizier.cds.unistra.fr. If VizieR returns an empty answer, `mk_phot.py` stops with KeyError 'Source', and
     astroquery may cache the failed reply (`Vizier.clear_cache()` clears it). You can also write
     `scratch/ipm/gaia_nb/<gaia_dr3>.csv` yourself (columns Source, RA_ICRS, DE_ICRS, pmRA, pmDE, Plx, Gmag, BPmag,
     RPmag from Gaia DR3); `mk_phot.py` uses that file when it exists.
   - The frozen run seeded its cube cache from the parent survey's cache (`SEED_DIR` in `cube_mk.py`; not shipped).
     Without it, `cube_meta()` reads the current frame tables, so the S110 light curves of J0908 and HZ Pup will
     differ from the frozen run, whose S110 frame tables were stale (section 5.3). They should then match the post-hoc
     'full' runs of step 10.
4. **Frozen analyses**: `python3 -B code/ipmukai/mk_run.py results/ipmukai/rule.json scratch/ipm <out_dir> <name>` for
   each source. It refuses to run if the rule hash does not match.
5. **Frozen summary**: `python3 -B code/ipmukai/mk_summary.py results/ipmukai/rule.json results/ipmukai/per_source
   <out.json> results/ipmukai/xray`, with `<out.json>` outside `results/`. The shipped `summary.json` differs from
   this rebuild only by the dated edits in its `change_log` (made by `update_summary.py`, the saved inline code in
   `inline_snippets_1716.txt`, `update_summary_fix2.py` and `update_summary_fix3.py`), and by the key
   `targets.J1033.label_note`, which `update_summary.py` added with the 17:16:14 edits.
6. **Post-hoc re-run.** `run_fix1.py`, and so `run_fix1.sh`, first checks all ten frozen files against `rule.json`. On
   the bundle copies it stops with "frozen file changed: coverage_mk.py". So use the wrapper
   `code/bundle/run_fix1_bundle.py`. It makes the same rule check, accepts the three path-replaced copies by their
   manifest `copy_sha256` (whose `source_sha256` must equal `code_sha256`), and then runs `run_fix1.py` unchanged:
   `python3 -B code/bundle/run_fix1_bundle.py <manifest> run <scratch_dir> <out_dir> <name>` for each source, where
   `<manifest>` is the path to this bundle's `files/data/copied_files_manifest.csv` (for example `<bundle
   root>/files/data/copied_files_manifest.csv`; it is not inside the project root) and `<scratch_dir>` holds the light
   curves of step 3. Its output JSON has `frozen_code_sha256_verified` false and a `bundle_copy_check` entry. Then
   `compare_fix1.py` (usage in its docstring).
7. **X-ray**: `code/ipmukai/mk_xray.py` (usage in its docstring). The eRASS1 tests used `erass_lrt.py test --inj` of
   the parent bundle's `j0407_xray` code directly, with the same statistic and criteria.
8. **Independent check** (two photometries, in this order). The output folder must be `scratch/ipmukai_chk.iEND`:
   `chk_ana.py`, `pixmap.py`, `offcheck.py` and the three run scripts read and write that path.
   - (a) Variant A: `python3 -B code/ipmukai_v2/chk_cube_variantA.py scratch/ipmukai_chk.iEND <name> <ra> <dec>
     <sector:cam:ccd>[,...]` for J0750, J1033, J0908 and PBC J0927.8-6945, then `code/ipmukai_check/run_j0750.py`
     and `run_other.py <J1033|J0908|PBC>`. These give `j0750_out.json`, `J1033_out.json`, `J0908_out.json` and
     `PBC_out.json`.
   - (b) Variant B: `code/ipmukai_check/chk_cube.py` with the same arguments, for J0750 only (it overwrites the J0750
     light curves), then `run_j0750b.py <detrend window in days>`, `pixmap.py` and `offcheck.py`.

   The checker did not save variant A. It replaced `phot()` in `chk_cube.py` at 16:35 UTC, after it had photometered
   all four sources, and then re-ran only J0750. We rebuilt variant A from the checker's session log
   (`code/ipmukai_v2/reconstruct_variantA.py`; the log is not shipped). Re-run on J0750
   (`code/ipmukai_v2/run_j0750_variantA.py`, compared by `compare_j0750_variantA.py`), it gives `j0750_out.json` byte
   for byte. The super-Nyquist re-run of section 5.3 (`r5_reflection.py photA`) also made variant-A light curves of
   J0908 and reproduced the five tests of `B4_reflections` in the shipped `J0908_out.json` key for key
   (`r5_reflection.json`, `results.a_J0908.checker_variantA.B4_as_shipped_reproduction`). J1033 and PBC were not
   re-run with variant A. Run against the bundle copies, `reconstruct_variantA.py` prints "equals shipped: False" for
   `chk_ana.py` and `chk_tests.py`. Those two copies differ from the project files only in their replaced local paths
   (`chk_ana.py` line 20, `D`; `chk_tests.py` line 9, `sys.path`). Against the project files all three final files are
   byte-identical, and `chk_cube.py`, which has no local path, prints True either way.
9. **v2 post-hoc checks** (no label depends on them; usage in each docstring; records go to
   `results/ipmukai/v2_prep/`).
   - `code/ipmukai_v2/r5_reflection.py` makes the super-Nyquist tests of sections 5.1-5.3 and 8; it needs network
     access to `s3://stpubdata` and VizieR. The shipped script is the one that ran (its SHA-256 is
     `code_sha256_at_summarise` in `r5_reflection.json`), so it is not changed here. It needs three things that the
     setup above does not give:
     - (i) Its `phot` and `photA` steps start the checker photometries with `.venv/bin/python` under the project root
       (the constant `PY` in the script). So make a Python 3.12 environment named `.venv` there with the packages above,
       or make the folder `.venv` a link to an existing environment. A link of `.venv/bin/python` alone to an
       environment's interpreter loses that environment's packages.
     - (ii) Copy `files/data/ipmukai_check/` of this bundle to `results/ipmukai_check/`. `analyse` compares its
       variant-A test with the shipped `J0908_out.json` there.
     - (iii) Do not re-run `prereg`. It refuses to run while `results/ipmukai/v2_prep/r5_reflection.json` exists, and
       the shipped file keeps the pre-stated block and its SHA-256. `analyse` checks that block by hash and then
       replaces only `run` and `results`; `summarise` rewrites `verdicts`. To write the criteria afresh instead, move
       that file away first.

     Then run `phot <scratch_dir> all`, `photA <scratch_dir>`, `analyse <scratch_dir>` and `summarise`, in that order.
     The frozen cross-check used the parent survey's seed cache (`SEED_DIR`, not shipped; step 3), whose S110 frame
     table was stale. Without it, J0908's S110 light curve is read correctly, `B5_reproduction.reproduced` reads
     false, and the frozen values that include S110 (S 14.80 and 11.14, ratio 0.75) differ. The values a reader will
     reproduce are those without S110: S 15.82 and 12.16 (ratio 0.77), and the drift test's chi2 1.31 against 23.5
     (`without_S110` and `drift_test_without_S110` in `results.a_J0908.frozen`). The cached S62, S89 and S109 frame
     tables match the cubes (`frames_per_sector`). In such a run `summarise` still writes fixed texts that describe the
     shipped run and are false for the reader's: "B5 reproduced exactly, S 14.80" (`verdicts.J0908.frozen`), "This run
     reproduces it because it uses the same cache" (`pre_existing_defect`) and the withdrawn "rounding slip"
     (`period_note`). With S110 read correctly, the frozen cross-check gives S 17.86 and 12.47 (ratio 0.70), and the
     drift test chi2 1.43 against 34.5. These values come from the coordinating agent's review of v3 (finding m8: a
     seed-less run by one of its reviewers, whose `analyse` step ran at 02:02:00 UTC on 3 Dec 2026; not shipped). Only
     B5 S 17.86 is checked against a shipped record: it equals the 'full' run of step 10 (`J0908__full__frozen.json`).
     The values 12.47 (ratio 0.70), 1.43 and 34.5 are in no shipped file, and we did not check them.

     If VizieR does not answer: the frozen `phot` part takes the Gaia DR3 neighbour lists from astroquery's local
     cache, or else queries the CfA VizieR mirror only (40 tries), and stops if that fails. In that case, write
     `<scratch_dir>/frozen/gaia_nb/<gaia_dr3>.csv` for J0908 and J0750 yourself, in the format of step 3's workaround
     (150" cone), before running `phot`; `phot` then uses those files.
   - `r6_posthoc_lines.py` reads the shipped `posthoc_diagnostics.json` and `summary.json`. On the bundle layout its
     numbers reproduce exactly, but its `producer` fields differ from the shipped record. It searches `code/` and
     `notes/` for the producer of `posthoc_diagnostics.json`; in the bundle layout the `code/bundle/` and
     `code/figures/` scripts name that file, and there is no `notes/` folder.
   - `s110_cutout_check.py` reads the S110 cutouts of J0908 and HZ Pup with the cached and the cube-header frame
     count (section 5.3); it needs `s3://stpubdata` and the parent survey's seed cache (`SEED_DIR`, not shipped).
   - `mast_lc_query.py` and `vizier_vst_query.py` query MAST and VizieR. `extract_posthoc_inline.py` copies the 16:17
     inline code (section 5.1) from the lane builder's tool-call log, which is not shipped, into
     `posthoc_diagnostics_inline_1617.txt`; it does not run it. `prep_manifest_r4r6r8r9.py` writes the sha256
     manifest of the R4, R6, R8 and R9 prep records. `fetch_acknowledgements.py` and `schwope_checks.py` also need
     local files that are not shipped (local texts with the standard Gaia/DPAC and VizieR wording; the arXiv PDF of
     Schwope et al. 2026).
10. **v3 post-hoc runs and records** (no label depends on them; usage in each docstring; records go to
    `results/ipmukai/v3_prep/`).
    - `code/ipmukai_v3/s110_correct.py` (`phot`, `lcinfo`, `compare`) and `run_s110_correct.sh` re-ran HZ Pup and
      J0908 with the frozen photometry and analysis code and with the post-hoc fix-1 driver (section 6). They point
      the cube cache at a scratch folder and need `s3://stpubdata` and `.venv/bin/python` (step 9). `phot` takes the
      Gaia DR3 neighbour lists only from astroquery's local cache of a 150" I/355/gaiadr3 cone around each star (it
      stops if there is none; with astroquery's default caching, the queries of step 3 leave one). Its 'stale'
      variant uses the frame counts, and its 'orbit1' variant the frame times, of the parent survey's seed entries
      (`SEED_DIR`, not shipped).
    - These two scripts run only against the project's own files. `phot` and `compare` first check all ten frozen
      files against `rule.json`, and so does `run_fix1.py` in `run_s110_correct.sh`; on the bundle copies they stop
      with "frozen file changed: coverage_mk.py" (as in step 6). From the bundle, the 'full' variant (all 10,602 S110
      frames) can be rebuilt with steps 3 (without the seed cache), 4 and 6 for J0908 and HZ_Pup; they should give
      the values of the `__full__` files in `s110_correct/per_source/`.
    - Two v3 scripts were last written after the steps they ran, and the earlier states were not kept.
      `s110_correct.py` was last written at 00:28:48 UTC (file time), after its `phot` step (00:16:34-00:18:00) and
      the analyses, just before `compare`; `s110_correct.json` holds its SHA-256 at `compare` time only
      (`7420d6d6...`). The 'stale' variant, made by the same `phot` step, reproduces the frozen per-source files
      exactly. `fetch_acknowledgements_v3.py` was last written at 00:22:04, after its fetches (00:15:21-00:17:58) and
      before `extract` (record written 00:22:05); `acknowledgements_v3.json` does not hold its hash (the progress log
      gives `fe4209b2...`, the manifest's `source_sha256`), and the 12 saved pages match the SHA-256 in the request
      log.
    - `code/ipmukai_v3/cube_read_record.py` reads the S3 header of every cube in its list. The read times come from the
      agents' session logs and progress logs, which are not shipped, so the record cannot be rebuilt from the bundle.
    - `code/ipmukai_v3/cubecache_audit_summary.py` summarises the main session's cube-cache inventory (not shipped: it
      names private cache folders) and the two shipped audit records. It also counts how many of the parent's stored
      off-target nulls (kinds N0-N3, 33,240 values) lie at or above each source's published S and its S from the
      current files. The nulls themselves are the stored 27 Nov values and were not recomputed. They come from the
      parent survey's null table (SHA-256 `d0eee8fe...`). The parent bundle ships that table's kind, n and S columns as
      `files/data/survey1_erosita/derived/offtarget_null_S.csv` (its manifest gives the same source SHA-256), so the
      counts can be checked from the parent bundle.
    - `code/audit_cubecache/ipsurvey_s110_effect.py` and `hx_s110_effect.py` (the main session's audit) re-read S110
      with the parent surveys' own code. They need the parent surveys' stored light curves and caches, which are not
      shipped.
    - `code/ipmukai_v3/fetch_acknowledgements_v3.py` fetches the provider pages of section 10; the raw pages are not
      shipped.
11. **v4 post-hoc records** (no label depends on them; usage in each docstring; records go to
    `results/ipmukai/v4_prep/`).
    - `code/ipmukai_v4/parent_s110_read_times.py` compiles the read times of the parent's S110 reads (section 5.3)
      from the parent's progress logs, run summaries and file times. These inputs are not shipped, so the record
      cannot be rebuilt from the bundle.
    - `code/ipmukai_v4/fetch_eso_doi.py` reads ESO's DOI table (`fetch`, one GET) and extracts the rows whose cells
      contain "XSHOOTER" (`extract`, offline; so not XSL or XShootU, section 10; needs astropy and local copies of the
      parent's three ESO phase-3 files, which are not shipped). The `extract` step was extended (the header keywords of
      those files) after the fetch; the fetch code is unchanged, and the record holds the script's SHA-256 at `extract`
      time.

## 12. Files

- `files/fig1_j0750_tess.png`, `files/fig2_j1033_j0908.png`, `files/fig3_controls.png`: figures, made by the scripts
  in `files/code/figures/`.
- `files/data/source_positions.csv`: the three rows of the parent bundle's position table.
- `files/data/ipmukai/`: the frozen rule (`rule.json`, `rule.json.sha256`); the sources and sectors (`sources.csv`);
  the cube coverage (`coverage_s56plus_cubewcs.csv`); the outcome table applied, with the dated corrections
  (`summary.json`); the controls summary written before the targets were read (`summary_controls.json`; its
  "SENSITIVE" is superseded); every statistic per source (`per_source/`, 3 targets and 15 controls); labelled post-hoc
  numbers (`posthoc_diagnostics.json`); the post-hoc re-run (`posthoc_fix1/`); X-ray events, tests and logs (`xray/`,
  `xray_step0/`); the third check (`check2_20261202T1755Z.json`).
- `files/data/ipmukai_check/`: the first checker's numbers.
- `files/data/records/`: the lane report (`ipmukai.md`, with its correction logs), the first check
  (`ipmukai_check.md`) and the lane progress log (`ipmukai_progress.md`).
- `files/data/copied_files_manifest.csv`: provenance of every copied file.
- `files/code/ipmukai/` (the frozen code; 7 files byte-identical, 3 with local paths replaced, so their hashes cannot be
  checked against `rule.json` from the bundle; sections 3 and 10), `files/code/ipmukai_fix1/` and
  `files/code/ipmukai_fix3/` (post-freeze fixes and summary edits), `files/code/ipmukai_check/` (the check),
  `files/code/bundle/collect_inputs.py`, `collect_v2_inputs.py`, `collect_v3_inputs.py` and `collect_v4_inputs.py`
  (how the v1-v4 copies were made),
  `files/code/bundle/run_fix1_bundle.py` (runs the post-hoc driver on the bundle copies; section 11, step 6),
  `files/code/figures/` (figures).
- `files/code/ipmukai_v2/`: the v2 post-hoc code (section 11, step 9), the reconstructed checker photometry
  `chk_cube_variantA.py` with its replay, re-run and comparison scripts, the saved inline code
  `posthoc_diagnostics_inline_1617.txt` (section 5.1; local paths replaced), and `s110_cutout_check.py` (section 5.3).
- `files/data/ipmukai/v2_prep/`: the records of the v2 checks: super-Nyquist re-run (`r5_reflection.json`), variant-A
  reproduction (`r11_variantA_check.json`), J0750 post-hoc lines (`r6_posthoc_lines.json`,
  `posthoc_inline_extract.json`), MAST holdings (`mast_tic268759185_lightcurves.json`), Schwope et al. checks
  (`schwope2026_checks.json`), Gaia DR3 short-timescale rows (`gaia_vst_query.json`, `gaia_vst_request_log.json`,
  `vizier_raw/`), acknowledgement texts (`acknowledgements_all.json`, `erosita_ack.json`), a SHA-256 list of the
  R4/R6/R8/R9 records, and the S110 cutout check (`s110_cutout_check.json`).
- `files/code/ipmukai_v3/` and `files/data/ipmukai/v3_prep/`: the v3 post-hoc code and records (section 11, step 10):
  the provider acknowledgement texts for the parent (`fetch_acknowledgements_v3.py`, `acknowledgements_v3.json`,
  `ack_fetch_log_v3.json`), the record of the cubes read by this addendum's runs up to 00:28 UTC on 3 Dec 2026
  (`cube_read_record.py`, `cube_read_record.json`), the S110 re-runs of HZ Pup and J0908 (`s110_correct.py`,
  `run_s110_correct.sh`, `s110_correct/`: `s110_correct.json`, four summaries and eight per-source files) and the
  summary of the cube-cache audit (`cubecache_audit_summary.py`, `cubecache_audit_summary.json`).
- `files/code/audit_cubecache/` and `files/data/audit_cubecache/`: two records of the main session's cube-cache audit
  on the parent's S110 reads (`ipsurvey_s110_effect`, `hx_s110_effect` / `hxsweep_s110_effect`; local paths
  replaced).
- `files/code/ipmukai_v4/` and `files/data/ipmukai/v4_prep/`: the v4 post-hoc code and records (section 11, step 11):
  the read times of the parent's S110 reads (`parent_s110_read_times.py`, `parent_s110_read_times.json`) and ESO's
  DOI for the parent's X-shooter spectra (`fetch_eso_doi.py`, `eso_doi_check.json`, `eso_doi_fetch_log.json`).
- `files/sciscape/agents.json`: research tools and model.

## 13. How this work was done

AI agents (Claude Code; model in `files/sciscape/agents.json`) ran the tests, the checks and the writing, under a human
owner. The owner's standing rule lets the coordinating AI agent decide on publication of results from public data. Under
that rule, the coordinating session decided that this addendum may disclose all results of the lane, with its caveats.
The rule was frozen with a SHA-256 hash before the target data were read. Each result was attacked by separate AI agents
(same model) told to find errors.

## References (short form)

Bailer-Jones et al. 2021, AJ 161, 147. Eyer et al. 2023, A&A 674, A13 (Gaia DR3 variability). Gaia Collaboration
(Prusti et al.) 2016, A&A 595, A1. Gaia Collaboration (Vallenari et al.) 2023, A&A 674, A1. Merloni et al. 2024, A&A
682, A34 (eROSITA-DE DR1). Mukai, The Intermediate Polars (asd.gsfc.nasa.gov/Koji.Mukai/iphome/iphome.html).
Ochsenbein et al. 2000, A&AS 143, 23 (VizieR). Ricker et al. 2015, JATIS 1, 014003 (TESS). Schwope et al. 2026, A&A
714, A180. Parent bundle:
sci:sha256:fa5738f399886e2ae3d08630ce1ba7c07cedde3d82b548e9286f08e4fe2217aa.

## Change log

Times are UTC on 2026-12-02, from `date -u` or file modification times; the v3 and v4 entries at the end are dated
2026-12-03.

- 20:10:24: before this bundle was built, the open wording item in the lane report (section 0, J0750) was fixed:
  "F (6.423 c/d test) has S 147 over the five new sectors; six-sector fit 6.4249 c/d". A dated line was added to its
  correction log (`files/data/records/ipmukai.md`). No number, verdict or label changed.
- 20:18:28: first draft of this README started, from the lane's draft addendum text.
- 20:22:51: README revised after a fact pass against the bundle files; `sci license` (baseline licence, the same
  bytes as the parent's LICENSE) and `sci check` run on the draft folder. Draft only: not signed, not published,
  not submitted.
- 20:37:51 to 20:44:26: fixes after a review of the draft. Sections 3, 10, 11 and 12 now say that three frozen code
  copies (`coverage_mk.py`, `cube_mk.py`, `mk_xray.py`) have local paths replaced, so their hashes differ from
  `rule.json`; reproduction steps 2, 3, 6 and 8 rewritten; new `files/code/bundle/run_fix1_bundle.py` (tested on a
  scratch copy of the bundle). Section 9: earlier disclosure on our progress page, the source of the ADS claim,
  Schwope et al.'s "IP candidate", an arXiv metadata re-check (the re-check itself ran at 20:36). Section 5.1: a note
  on the checker's detrend. Section 8: the checker's chi2/dof and its five-sector relation, the checker named as the
  source of p_rand 0.0027, the Mukai wording. Section 6: what the 76-sector rebuild matched. Short summary: the 2019
  fp qualifier. Section 5.2: J1033's eRASS1 p_corr, printed as 0.51, is now 0.50 (0.50498 in `erass_J1033.json`; a
  rounding slip). The lane notes got the same fix, and p_mc 0.26 -> 0.25, with a dated line (20:40:50), and
  `files/data/records/ipmukai.md` was copied again (manifest row updated). `sci.json`: abstract wording on the weaker
  candidates and on F; Figure 1 and 3 captions. Two rounding corrections (p_corr in the README and the lane notes;
  p_mc in the lane notes only); no verdict or label changed.
- 20:51:39 (main session, after the final verification): the section 5.1 note, the section 8 bullet and the Figure 1
  caption now say that the checker's variants A and B are photometries, and that the detrend decides fp's pass at
  600 s (values from `files/data/ipmukai_check/j0750b_out_0.5.json` and `j0750b_out_0.3.json`); section 11 step 2
  names the ten `code_sha256` files; the clause "(the re-check itself ran at 20:36)" was added to the entry above;
  this change-log entry. No existing number, verdict or label changed.
- 21:30:39 to 22:32:17 (v2 prep, after the hub's review of the v1 snapshot taken at 20:52; times from the project's
  progress log): post-hoc prep runs whose code and records are now in `files/code/ipmukai_v2/` and
  `files/data/ipmukai/v2_prep/`. They are the reconstruction of the checker's variant A and its exact J0750 reproduction
  (21:30-21:39), the provider acknowledgement texts (21:38-21:39), the J0750 post-hoc lines and their inline code
  (21:40), the MAST holdings and Schwope et al. checks (21:41-21:43), the Gaia DR3 short-timescale rows (21:44-21:59)
  and the super-Nyquist re-run (criterion written at 21:39:56, before any light curve; analysis 22:08-22:30).
- 22:34:02 to 22:53:53 (v2 edits, from `date -u`): new title (R3). "Not read before" is scoped to this project in the
  title, abstract, captions, README and figures; the figures were made again with the shipped scripts (R2).
  Acknowledgements: the eROSITA-DE text word for word, the eSASS sentence, the parent's omission, Gaia/DPAC, HEASARC and
  VizieR/CDS; Prusti et al. 2016 and Ochsenbein et al. 2000 cited (R4). Super-Nyquist disclosure in the abstract, the
  Short summary and sections 5.1, 5.2 and 8; the J0908 reflection re-run and a note on the parent in section 5.3, with
  the 312.65-s rounding (R5, B2) [withdrawn in v3: not a rounding error; see the 2026-12-03 entry]. F = 2 Omega and the
  2307.6-s spin as further readings in sections 5.1 and 8 (R6). The fp caveats in the abstract and Short summary (R7).
  Schwope et al.'s 3.20 h, with the MAST query (R8). Gaia DR3's listing of J0908's line in four places, Eyer et al. 2023
  cited (R9). Schwope et al.'s IP-candidate classification credited (R10). The reconstructed variant A, the corrected
  variant description and step 8 (R11). pyarrow and the ERR behaviour (R12). Plain-English abstract and captions, with
  f1, fp and F defined in the Short summary (R13). Found by the re-run: the frozen S110 light curves of J0908 and of the
  control HZ Pup are not of the target (sections 5.3, 6 and 8). Minors taken: M1, m1, m3-m10, m12-m14, m16-m19, m22-m25
  [v3: m25 was taken only in part], and parts of m11, m15 and m20. Not taken: m2 ("challenges" left out, since section 8
  now finds a ground-based origin of the 3.20 h more likely), m11's superhump argument and m20's "meets their IP
  definition" (not checked by us), and m21 (the archival X-ray names could not be re-checked: VizieR was down). The
  20:37:51 and 20:51:39 entries had been spliced at 20:51:39; they are separate again, and the first one now names its
  rounding correction (R1). The lane records got dated correction lines (22:43:29) and were copied again; the manifest
  has new rows for the v2 code and records (`files/code/bundle/collect_v2_inputs.py`). No verdict or label changed;
  J0908's spin identification is now stated as ambiguous on power [v3: the parent's checker had already settled it by
  the drift test, which our re-run confirms; see the 2026-12-03 entry].
- 23:15:41 to 23:25:37 (v2 fixer, after a check of the v2 edits; times from `date -u`, this entry written at 23:25:37):
  section 8 now says that Schwope et al.'s TESS light curves covered 24 of their 156 CVs, with their words quoted (it
  said "TESS observed 24 of their 156 CVs"). "Very likely" added where Gaia DR3's 6.804-c/d period was stated as
  J0908's line (abstract, Short summary, Gaia DR3 citation reason). Section 11 step 8: the v2 re-run did reproduce the
  checker's J0908 test on variant-A light curves. Sections 5.1 and 10: the copy of the 16:17 inline code has 3 local
  paths replaced, so it is not verbatim and its header hash is of the original (manifest note and
  `collect_v2_inputs.py` updated). Opening, section 1 and the parent citation reason: this addendum corrects one
  rounding in the parent (312.66 s is 312.65 s) and no other result [withdrawn in v3; see the 2026-12-03 entry].
  Abstract: the drift test is now described (it favours the 312.66-s line, 312.65 s) [withdrawn: "312.65 s" there was
  part of the withdrawn rounding claim and v3 removed it from the abstract; see the v4 entry]; Schwope et al. named
  instead of "They"; J1033's spin seen via its 600-s alias; some words cut to stay within 2,500 code points. Caption
  2(b): HZ Pup's faulty light curve and the "sensitive" level. Section 8: the lane report's "data nobody had read" and
  "never read before" overstated the scope; a dated line (23:22:14) and two pointers in `files/data/records/ipmukai.md`
  say so (re-copied; manifest row updated). Sections 5.3 and 6: the S110 cutout numbers now come from a shipped post-hoc
  check (`s110_cutout_check.py`, `s110_cutout_check.json`, run 23:20:37-23:20:43; two new manifest rows). Section 5.3:
  the window note gives the within-sector shift (-0.027 c/d), and the Gaia-to-TESS span is 2014-2017 to 2019-2026. The
  20:37:51 entry now names its two rounding corrections. Not done: a re-run of HZ Pup with a correct S110 light curve
  [done in v3], and a qualifier on the J1033 orbit null in the abstract (no room under 2,500 code points; caption 2,
  section 6 and the Short summary carry it). Figures unchanged. No verdict or label changed.
- 23:33:41 (main session, after the v2 final verification; time from `date -u`): Gaia DR3's 6.80414 c/d is now called
  "a period close to this line" in section 5.3, and section 9's heading and sentence say "a 3.53-h period of J0908"
  (identity is not proven). Blank lines added so that three closing paragraphs (sections 8 and 11) render in the
  right list item. Section 11 step 9 names `extract_posthoc_inline.py` and `prep_manifest_r4r6r8r9.py`. In the
  23:15:41 entry, "a qualifier on the J1033 orbit null in the abstract" means the HZ Pup S110 fault. No number,
  verdict or label changed.
- 2026-12-03, 00:30:53 to 00:50:41 (v3 editor, after the hub's delta review of the v2 snapshot v2-2334; times from
  `date -u`, this entry written at 00:50:41). All new runs and records are post hoc; no frozen verdict, label or count
  changed. Prep runs before the edits (from the project's progress log): provider pages 00:15:21-00:17:58; S110
  re-runs 00:16:34-00:28:51; cube read record 00:28:08-00:28:13.
  - V3. The v2 "rounding correction" of the parent's 312.66 s was wrong. The parent's 312.66 s is the correctly
    rounded period of its own multi-sector fit (276.34212 +- 0.00173 c/d, 312.6559 s, in the parent's
    `candidates.csv`). The 276.34438 c/d used here is the parent checker's member-test estimate (312.653 s), and the
    two agree within errors. The claim is withdrawn in the opening, sections 1, 2 and 5.3, the parent citation reason
    and the abstract; the v2 entries above carry pointers; `r5_reflection.json`'s `period_note` is withdrawn in 5.3; a
    dated line in `files/data/records/ipmukai.md` says the same. The addendum corrects no number of the parent.
  - V2. The opening, the J0908 row of the Short summary, sections 1, 5.3 and 8, the parent citation reason and the
    abstract now say that the parent had already settled J0908's alias: its survey table lists the 555-s alias, and
    its checker preferred the 276.344-c/d member by the same drift test. Our re-run, with a pre-stated power
    criterion and a post-hoc drift test, confirms that identification.
  - V1. Section 10 gives the ESO, SDSS-V and XMM-Newton texts that the parent omitted, word for word from the
    providers' pages (record `acknowledgements_v3.json`; all quotes checked against the fetched pages), with the
    parent's ESO programme ids. Still missing, and said so: the Einstein Probe text (none on the pages we could read;
    ESA's Einstein Probe pages not fetched), the DOI of the parent's ESO phase-3 products, and the parent's other
    services. The opening, section 1 and the parent citation reason name exactly the acknowledgements added.
  - V4. Section 11 step 9 now says how to run `r5_reflection.py` in the bundle layout (`.venv`,
    `results/ipmukai_check/`, no `prereg`) and which frozen values a reader reproduces without the seed cache (15.82 and
    12.16, ratio 0.77; chi2 1.31 against 23.5). The script is byte-identical (SHA-256 `ca2c9ae4...` =
    `code_sha256_at_summarise`).
  - V5. Sections 5.3 and 6: the scope of the stale-cache fault, from a new record of every cube read here
    (`cube_read_record.json`: 296 light-curve reads of 85 cubes, 8 of them stale, 4 of these deliberate
    reproductions), and the parent's S110 reads, from two records of the main session's audit
    (`files/data/audit_cubecache/`) and our summary of its inventory (`cubecache_audit_summary.json`; 18,176 cache
    entries, 193 stale, all on the 16 S110 cubes). The audit's raw inventory is not shipped (private paths). The
    parent's off-target null counts with today's S110 product are in the summary record. The v2 progress log's "all
    other 67 cubes" should read "83 of 85 right, 2 stale" (its output was cut by `tail -70`).
  - V6. HZ Pup and J0908 re-run with the frozen code and a correct S110 (`s110_correct/`): HZ Pup is still not a
    recovery (count 1 of 15); J0908's declared clause reads "orbital-like"; B5 S 17.86. Text in the Short summary,
    sections 5.2, 5.3, 6 and 8, and captions 2 and 3 (they said "not re-run" or "not known").
  - V7. (a) The frozen cross-check ratio 0.75 and the seven-sector J0908 numbers now say that they include the faulty
    S110, with the values without S110 (0.77; 6.80370 c/d, chi2/dof 2.49) and with S110 read correctly. (b) Section
    5.3 says when `r5_reflection.py` was extended and that the variant-A result is not the pre-stated primary. (c)
    Abstract: "via its alias near 61.39 cycles per day in 600-s images". (d) Abstract: "no target result changed".
    (e) Dated line in `files/data/records/ipmukai_check.md` on the "degraded" S110 light curve; section 5.3 flags the
    same error in `summary.json`. (f) httpx and PyMuPDF in the environment. (g) The opening says "We do not call any
    star here a confirmed intermediate polar ... by Koji Mukai's criteria", in line with section 8. (h) Sentences
    over 25 words in the opening, Short summary and citation reasons split.
  - Minors taken: the "new data" in the opening scoped (m2), with a scope sentence for every "never read" in section 8;
    the r6 producer fields (m4); the `chk_cube.py` Files line in `ipmukai_check.md` (m8, dated line); the
    `reconstruct_variantA.py` "equals shipped: False" note (m9, README only); m6, m7, m11, m14, m16, m17 and m22-m25
    (through V6 and V7); the S7-S9 note on the 6e-6 and 1e-6 (m20); Gaia's 0.61 mag is a G-band range (m21);
    7.43 -> 7.42 c/d for 1 + F, a blank line in section 6 and pointers in the v2 entries above (m26); the opening and
    Short-summary splits (m27); new Terms and "too few photons" (m28); caption wording (m29); the Schwope et al. and
    VizieR reasons split (m30); a dated line in `ipmukai.md` that the bundle copy of the 16:17 inline code is not
    verbatim.
  - Not taken: m3 (MAST asks for text "similar to" its own, which the TESS sentence is; a verbatim copy needs a new
    fetch and record); m13 (the parent survey's seed entries are not shipped: the hub chose documentation in V4, and
    the stale frame count and old frame range are in `cube_read_record.json` and `s110_correct.json`); m26(2) as the
    reviewer worded it (we added the dated line instead); a reason in the docstring of `reconstruct_variantA.py`
    (left byte-identical; the README note covers it).
  - Copies: new `files/code/bundle/collect_v3_inputs.py`; 26 new manifest rows (code in `files/code/ipmukai_v3/` and
    `files/code/audit_cubecache/`, records in `files/data/ipmukai/v3_prep/` and `files/data/audit_cubecache/`) and 2
    replaced (`records/ipmukai.md`, `records/ipmukai_check.md`, after dated v3 lines written at 00:38:07 and 00:47:19);
    149 rows, 31 with local paths replaced. Privacy scan of every new file: no private path, key or session id.
    Figures unchanged.
  - Added at 00:51:57 (`date -u`), after the entry above was written: section 11 step 10 now says that the 'orbit1'
    variant of `s110_correct.py` also needs the seed entries (their frame times) and that `phot` takes the Gaia DR3
    neighbour lists only from astroquery's local cache. No number, verdict or label changed.
  - Added at 00:52:40 (`date -u`): `cubecache_audit_summary.json` was made again at 00:52:26 (its own clock) with a
    narrower note on the camera-3 difference of the parent's S110 data (the cause is the audit's attribution, from
    records not shipped); the code and the record were copied again (manifest rows updated). No number changed.
  - Added at 01:18:04 (`date -u`), by the v3 fixer after three reviews of this v3 draft. No number of a result, verdict,
    label or count changed.
    - Section 5.3, note on the parent: "S 30.60 against 32.95" is removed from the quote of the parent's alias. In the
      parent's `candidates.csv`, S_alt 30.60 belongs to the alias family's next member, 708.34 c/d, not to the 555-s
      alias at 155.66 c/d.
    - Sections 1 and 5.3, the parent's S110 reads. They said that the re-read reproduces the stored light curves and
      the stacked S. They now say: the re-read reproduces the stored light curves except about 115 frames of each light
      curve in cameras 1-3, which the archive has since changed; S recomputed from the stored light curves equals the
      published S; with the current files the three camera-3 sources (now named) would have a slightly higher S and
      J0908 32.87 against 32.95. A dated line in `files/data/records/ipmukai.md` (written at 01:16:31) qualifies the
      00:38:07 line the same way and says that its "every other cube read" means every other light-curve read; the
      record was copied again (manifest row updated).
    - Section 5.3: `targets.J0908.orbit_vs_superhump_note` in `summary.json` is a post-freeze note (`update_summary.py`,
      17:16), not a frozen output.
    - Section 11 step 10: `s110_correct.py` and `run_s110_correct.sh` stop on the bundle copies (frozen-file check),
      and steps 3, 4 and 6 rebuild the 'full' variant. `s110_correct.py` and `fetch_acknowledgements_v3.py` were last
      written after the steps they ran (file times 00:28:48 and 00:22:04); step 10 says so.
    - Terms: the S110 cubes were replaced on 2 Dec, before this addendum's first read (they did not change during this
      work), and "main session" is defined. Section 5.3 defines NAXIS2, S3 Last-Modified and the run with a copy of the
      stale cache entries. Section 6: among the controls only HZ Pup's cube is affected. "Today's" is now "the current
      (3 Dec 2026)".
    - V2 also in the opening and the parent citation reason: the parent's checker had chosen J0908's spin by the drift
      test. Section 5.3 names the post-hoc drift test among the confirming tests. The opening and the citation reason
      say that the parent read its S110 data "correctly, before the archive replaced those files" (was "from the right
      pixels"). Caption 2 quotes "orbital-like". Abstract: "find 2 of those 15 orbits, not 1" (was "count 2 of 15
      known IPs, not 1").
    - V7(b), stated here as the hub asked: `r5_reflection.py` was extended after its criteria were written (the
      photometry parts, a cached Gaia-cone fallback, `photA` and the variant-A run, and the cross-check without S110)
      and again after the analysis (`summarise`). The variant-A result is not the pre-stated primary, which is the
      checker's shipped photometry (variant B) with its statistic.
    - In the entry above, "8 of them stale" means 8 of these reads were stale, on 2 cubes (S110 camera 3 CCD 4 and
      camera 4 CCD 2); "today's S110 product" means the product current on 3 Dec 2026; and the prep times come from the
      records and the progress log (the provider pages' 00:15:21 is from `ack_fetch_log_v3.json`).
    - README lines longer than 120 characters re-wrapped (no wording change). Figures unchanged.
    - Not done: the folder stays writable for now (the hub asks for read-only before READY; this step was told not to
      lock it). The note inside `cubecache_audit_summary.json` keeps its camera-3 wording; the README gives the wider
      scope (cameras 1-3).
- 2026-12-03, 01:30:38 (main session, after the v3 final verification; time from `date -u`): section 1 and section 5.3
  now scope the parent Survey 1 claim to the four sources whose S110 S was recomputed (others not recomputed). Section
  5.3: J0908's re-read agreement (r 1.0; differences at most 0.16 e-/s) is stated; the summary.json note is quoted
  exactly; the earlier S110 cube is described as holding only the first orbit (it was a complete orbit-1 file, not one
  being filled); two long sentences are split. No number, verdict or label changed.
- 2026-12-03, 02:07:13 to 02:24:21 (v4 editor, after the hub's delta review of the v3 snapshot v3-0131; times from `date
  -u`, this entry written at 02:24:21). New records are post hoc; no frozen verdict, label or count changed, and no
  number of a result changed.
  - W1. The statements on the parent's S110 data now say what was checked. A new record,
    `files/data/ipmukai/v4_prep/parent_s110_read_times.json` (code `files/code/ipmukai_v4/parent_s110_read_times.py`,
    run 02:15:39-02:15:42), gives the read times from the parent's progress logs, run summaries and file times: on 27
    Nov, Survey 1 run 06:39-07:31 UTC (file times 06:39:33-07:27:42), vetting 07:44-08:22, checker 08:24-09:31 (progress
    log only), Survey 2 run 13:56-14:26; newest file 18:42. The opening, section 1, section 5.3 and the parent citation
    reason now say: the light-curve re-read covered the four labelled candidates with S110 data and 62 of 62 Survey 2
    target-sectors; S was recomputed for the four only, with the same 5,212 orbit-1 frames; the other 26 S110 rows of
    the parent's `candidates.csv` (10 of them on camera 3 CCDs 1-2, 13 of all 30) and the rest of Survey 1 (1,015
    targets with S110 data) were not re-read. "The audit found them all-zero" now follows the shipped record: the audit
    attributes them to all-zero frames in the earlier product (inferred). A dated line in
    `files/data/records/ipmukai.md` (written at 02:20:15) scopes its 00:38:07 and 01:16:31 lines the same way.
  - W2. Section 11 step 10: the parent bundle ships the null table's kind, n and S columns (`offtarget_null_S.csv`), and
    the counts reproduce from them (recounted for v4: 5/5, 5/5, 63/63 and 76/72). Correction to the v3 entry (V5): "the
    parent's off-target null counts with today's S110 product" means the stored 27 Nov null values, counted at or above
    each S recomputed with the product current on 3 Dec 2026; the nulls themselves were not recomputed.
  - W3. Correction to the 2026-12-03, 01:30:38 entry: "it was a complete orbit-1 file, not one being filled" is wrong.
    The earlier S110 object held 5,212 of the 5,452 orbit-1 frames now in the cube: 240 frames inside the mid-orbit gap
    were added later (`phot_log.orbit1_match` in `s110_correct.json`; `frame_map` in `ipsurvey_s110_effect.json`), and
    in cameras 1-3 about 115 frames per light curve have changed since (section 5.3). It was a finished product, not a
    file still being written (the main session's audit notes, not shipped), but not a complete one. Section 5.3 now
    gives the 5,452 frames.
  - W4. Section 9: the parent's README did not mention the 3.53-h line, though its candidates table lists it (6.8029
    c/d). "The parent bundle did not report it" is withdrawn.
  - W5. (a) The v2 fixer entry's "(it favours the 312.66-s line, 312.65 s)" now carries a withdrawal pointer. (b) ESO
    DOI filled in for the parent: 10.18727/archive/71, from one GET of ESO's DOI table at 02:11:50-02:12:11 (record
    `eso_doi_check.json`, request log `eso_doi_fetch_log.json`, code `fetch_eso_doi.py`) and the headers of the parent's
    three spectra. The opening, section 1 and the parent citation reason no longer call it open. The v3 record
    `acknowledgements_v3.json` keeps its "Not determined" note as written. (c) NuSTAR (30801004002 and 30460016002) and
    the XMM-Newton data of six controls are named among what the parent did not acknowledge, and the XMM-Newton item
    names all seven XMM-Newton observations. (d) XMMSL2: Saxton et al. 2008 is only in the guide's reference list; the
    v3 record's "The reference is the one the user guide lists" is kept as written. (e) Section 5.3: "four deliberate
    stale reads, of both stars in each of two runs". (f) The 01:30:38 entry is now dated 2026-12-03, and the header says
    so. That fix also re-wrapped two bullets at 120 characters (README file time 01:31:12), which the entry did not say,
    and the folder was then made read-only; so "the folder stays writable for now" in the v3 block of 01:18:04 no longer
    held. For v4 the folder was made writable at 02:07:18 and is left writable. (g) Blank lines after the three provider
    quotes that end without a full stop (ESO raw data, ESO processed data, XMM-Newton). (h) Section 11 step 9: the fixed
    `summarise` texts that are false without the seed cache, the values with S110 read correctly (17.86 and 12.47, ratio
    0.70; drift chi2 1.43 against 34.5, from a reviewer agent's seed-less run) and the VizieR workaround of step 3. (i)
    Section 5.3: the cube record covers this addendum's runs up to 00:28 UTC on 3 Dec 2026; the audit's own reads are
    described in the audit records.
  - Minors: the review's m1-m16 all fall under W1-W5. Also taken: the B1 verifier's optional note on the earlier S110
    cube (section 5.3 gives the 5,452 frames; "inferred" was not added, because the cached frame table records the
    earlier file's 5,212 frames directly) and "Survey 1 and Survey 2" in Terms. Not taken: the comment "The four
    Survey-1 sources of sci/tess-ip-spins with S110 in their search" in the shipped copy of `ipsurvey_s110_effect.py`
    (m5) and the camera-3 note inside `cubecache_audit_summary.json` stay as they are, because these are copies of
    records whose hashes the manifest holds; the README gives the scope.
  - Copies: new `files/code/bundle/collect_v4_inputs.py`; 5 new manifest rows (2 code files in `files/code/ipmukai_v4/`,
    3 records in `files/data/ipmukai/v4_prep/`; the raw ESO page is not copied) and 1 replaced (`records/ipmukai.md`).
    Figures unchanged. Lines longer than 120 characters re-wrapped (line breaks only, in this entry's paragraphs and
    five older ones, among them the v2 fixer and 01:30:38 entries).
  - Added at 02:26:44 (`date -u`): the parent citation reason was shortened to stay within sci's limit of 1,000 code
    points (the first sci check of v4 failed at 1,137): its two drift-test sentences are merged into one, and the
    sentences on the parent's code and data, the label change, the correction and the services not covered are shorter.
    No claim was removed. sci check then passed.
  - Added at 02:28:47 (`date -u`): small wording fixes in this version's own new text (02:27-02:28): section 5.3 adds
    "(13 of the 30)" and says "part of the parent" instead of "parent lane", and section 11 step 11 says "the parent's
    progress logs", because Terms define the lane as this addendum's analysis. sci check passed again.
  - Added at 02:51:43 (`date -u`; v4 fixer, after two reviews of this version):
    - Section 10, ESO item: "The only other X-shooter collection in the table is one principal investigator's collection
      of planetary-nebula data" (W5(b) above) is wrong and is replaced. The saved DOI page (SHA-256 6d5ae6b6...a178, as
      in the request log) also lists XSL (archive/72, "X-Shooter Spectral Library (XSL)") and XShootU (archive/95,
      "X-SHOOTING ULLYSES: ..."), besides PNe-XSHOOTER (archive/116). The record's filter matched only rows whose cells
      contain "XSHOOTER" (`fetch_eso_doi.py`, `extract`), so `xshooter_rows` in `eso_doi_check.json` holds only the
      XSHOOTER and PNe-XSHOOTER rows; the record is kept as written, and the manifest note "its X-shooter rows" means
      these rows. The editor's progress-log line of 02:13:23 repeats the error. The DOI 10.18727/archive/71 stands.
      Section 10 now names the three other collections, says that the spectra are such products by their headers, and
      says that ESO's release description 70 was not read; section 11 step 11 says what `extract` keeps.
    - Section 9: "The same table gives 44.10 c/d for J0750 and 57.17 c/d for J1033" followed the W4 clause on the
      parent's candidates table, so it read as if that table gave these values. They are Gaia's vari_short_timescale
      frequencies (`gaia_vst_query.json`); the sentence now says so.
    - Times. The Copies bullet above, in the entry written at 02:24:21, describes a step that had not yet run: by file
      times, `collect_v4_inputs.py` was written into the bundle at 02:24:58, and the manifest (5 new rows, 1 replaced),
      the re-copied `records/ipmukai.md` and the 5 new copies date from 02:24:59. So W1's "A dated line in
      `files/data/records/ipmukai.md`" held for the bundle copy only from 02:24:59. In the line added at 02:28:47,
      "(02:27-02:28)" has no `date -u` or file-time source; read "made between 02:26:44 and 02:28:47 (`date -u`)".
    - Wording (the reviews' should-fix items). Opening: what section 5.3 shows on the read times is scoped to the
      parent's two surveys; Survey 2 is defined there; "all 62 Survey 2 target-sectors with such data". The parent
      citation reason says the same without the survey names (993 code points). Section 5.3: read times to the second
      (they had been rounded both up and down), "the parent checker's drift test", "Survey 2's search ran", and "none of
      these four Survey 1 S values" with all 10,602 frames (J0908's B5 S below does use them). Section 10 (v3 checks)
      and section 12 scope the cube record to this addendum's runs up to 00:28 UTC, as section 5.3 does; the v3 entry's
      "a new record of every cube read here" means the same. Section 11 step 9 names the source of the values with S110
      read correctly (the coordinating agent's review of v3, finding m8; not shipped) and says that only B5 S 17.86 is
      checked against a shipped record, and the VizieR workaround reads as one step. One short line in 5.3 re-wrapped.
    - Noted, not changed: in `parent_s110_read_times.json`, `s110_data_by_camera_ccd` counts each target once, by its
      first S110 entry. G2984725266808276864 has S110 data on camera 1 CCD 1 and camera 2 CCD 4 (1,016 target-CCD
      entries for 1,015 targets), so camera 2 CCD 4 has 30 such entries, not 29. Its `survey1_run.what` says the run's
      reads are behind every Survey 1 statistic; the Survey 1 checker's statistics came from its own photometry, which
      the record lists separately (`survey1_checker`). Neither point enters the text above. No number, verdict or label
      changed.
  - Added at 02:52:19 (`date -u`): sci check of the version with the lines above passed at 02:52:05 (169 files). In the
    line above, "No number, verdict or label changed" means no result number; the read times in section 5.3 are now
    given to the second.
- 2026-12-03, 03:03:43 (main session, after the v4 final verification; time from `date -u`): section 5.3 'Not re-read'
  now says that no other Survey 1 or Survey 2 statistic was compared with the parent's results, and that the Survey 2
  record lists single-sector peak z values from today's files that were not compared. No number, verdict or label
  changed.
