# Blind TESS searches and X-ray pulses show that SWIFT J1857.6-0748 (476.6-s spin) is a probable and IGR J14298-6715 (450.5-s spin) a confirmed intermediate polar, if both accrete onto white dwarfs

**What we found.** We searched public images from the Transiting Exoplanet Survey Satellite (TESS) for white-dwarf
spin periods in X-ray sources and known cataclysmic variables. Archival X-ray data show the same pulses in
SWIFT J1857.6-0748 (476.6 s) and IGR J14298-6715 (450.5 s). If their accreting stars are white dwarfs,
SWIFT J1857.6-0748 is a probable and IGR J14298-6715 a confirmed intermediate polar. Here "confirmed" means that, in
our reading, the source meets Koji Mukai's three criteria (section 2); it is not yet in Mukai's catalogue. Three more
sources are new intermediate-polar candidates, and seven are weaker candidates (section 5).

**First complete public report; not a first disclosure.** Our own progress page gave short, preliminary summaries
earlier (section 8, "Earlier disclosure by us"). The first entries for each source were on 2026-11-27, at these times
(UTC):

- 03:08: 1eRASS J165019.4-555334;
- 09:50: IGR J14298-6715 and 3eRASS J071955.2-290935;
- 14:49: SWIFT J0407.9-7913;
- 18:45: SWIFT J1857.6-0748.

Our own Sciscape pre-registration dr4nova (2 Dec 2026, 08:44 UTC) also gave the spin periods of three of them. It
called SWIFT J0407.9-7913, IGR J14298-6715 and SWIFT J1857.6-0748 intermediate polars (section 8).

This bundle is the first complete, citable record, with positions, code and data. We found no earlier report by others
of these spin, beat or orbital periods. We also found no report by others of the X-ray pulses or of the
intermediate-polar classes of these five sources. We searched ADS, the arXiv metadata, OpenAlex, GCN circulars,
ATels, TNS, SIMBAD and VSX **as of 2026-12-02 06:39 UTC** (section 8). For SWIFT J1857.6-0748 we also read the arXiv
text of Li et al. 2026 (arXiv:2509.25877), the Einstein Probe paper on the same X-ray data. It does not mention this
source; we did not read the journal version (section 8). Gaia DR2 classed IGR J14298-6715 as an RR Lyrae pulsating
star (type RRc, period 0.35586857 d). The TESS data show that this period is wrong (section 5.2). All data are public
archive data. Nothing in this bundle uses Gaia DR4. DR4 was released on 2026-12-02 at 11:00 UTC, after our novelty
search ended (06:39 UTC) and before this bundle was signed. We have not checked it, and it may contain periods or
classifications for these sources.

## Short summary

An intermediate polar (IP) is a binary star in which a magnetic white dwarf accretes (pulls in) gas from a companion
star. The white dwarf spins in minutes. The accretion region makes the light pulse at the spin period (frequency
$\omega$). Light reprocessed in the binary also pulses at the beat frequency $\omega-\Omega$, where $\Omega$ is the
orbital frequency. We ran two blind searches for such pulses in public TESS full-frame images (FFIs, images of a whole
camera field). They covered X-ray sources and known cataclysmic variables. "Blind" means that the searches used no known periods.
We fixed the detection rules before we read target results (exceptions in sections 4.1 and 9). A separate blind
search of 160,022 TESS 20-s light curves found 1eRASS J165019.4-555334 and ZTF18abjwsby (sections 4.5 and 5.4). A
second AI agent (the "checker") then re-measured the main results with new code and tried to refute them. It did not
re-measure a few side results (section 4.4). The first agent of each analysis is called the "lane". All agents ran
the same model (`files/sciscape/agents.json`), so they can share errors. Where a checker corrected a number, this
bundle uses the corrected number. The intermediate-polar labels assume that each accreting star is a white dwarf.
X-ray timing alone cannot exclude a neutron star.

| source | Gaia DR3 / TIC | period(s) found | key evidence | status in this bundle |
|---|---|---|---|---|
| SWIFT J1857.6-0748 | 4204039612851766144 / TIC 35943551 (TIC 8.2 duplicate entry: TIC 1756836507) | spin 476.63 s (TESS S80; Einstein Probe FXT 2025) | blind, pre-registered X-ray test at the TESS frequency: $Z_1^2$ = 338.6 vs maximum 33.9 at 30,000 random frequencies | **probable IP**: X-ray-confirmed spin (white-dwarf nature inferred from the X-ray spectrum, luminosity and pulse); no optical spectrum, no orbital period (a post-hoc 4.7-h X-ray signal is not confirmed); not mentioned in the arXiv text of Li et al. 2026 (same EP data; journal version not read) |
| IGR J14298-6715 | 5849096474744390016 / TIC 360275913 | spin 450.47077 s, beat 455.5578 s, orbit 11.2025 h (TESS) | Swift XRT pulse at the TESS spin in March 2007 (about 6 sigma after trials, window-corrected statistic chosen after the declared test; the X-ray-only maximum, LRT 54.0 at 192.02 c/d, is in the same peak; a Swift-orbit alias at 177.15 c/d reaches LRT 50.6, against 51.9 at the spin); published He II spectrum; 2.2 kpc Gaia distance | **IP** (meets Mukai's three criteria for a confirmed IP in our reading, if the accretor is a white dwarf; not yet in Mukai's catalogue); catalogued until now as a low-mass X-ray binary (LMXB) |
| SWIFT J0407.9-7913 | 4625832751643853696 / TIC 302966121 | 684.97 s; eclipsing orbit 11.249 h (TESS) | spin in 9/9 sectors, lower sidebands, 685-s pulse vanishes in eclipse; X-shooter spectrum with He II and Bowen emission | **strong IP candidate**; first period determination as of 2026-12-02 06:39 UTC (TESS; Gaia DR4, public from 11:00 UTC the same day, not checked); not X-ray-confirmed |
| 1eRASS J165019.4-555334 | 5929222628710472832 / TIC 421057942 | spin 656.526 s, beat 684.566 s, orbit 4.4511 h (TESS, 2019-2026) | blind search of 160,022 public 20-s light curves (section 4.5): S1 = 93.5, none of 160,022 time-shuffled nulls reaches it (maximum 36.3; FAP below about 1.9e-5 per light curve); spin is the highest peak in all four 200-s sectors (z 24-55); spin minus beat equals the orbit (expected for an IP, but also for a pulsating hot subdwarf); localised; hard eROSITA source; Gaia XP H-alpha emission | **strong IP candidate**; no X-ray spin yet; no optical spectrum |
| 3eRASS J071955.2-290935 | 5606485179602100864 / TIC 106618519 | spin 1846.5 s, orbit about 6.94 h from sidebands (TESS) | Survey 1: S = 375.4 in 6/6 sectors, with 2$\omega$, 3$\omega$ and four sidebands; FAP 1.5e-4 per source (off-target null; 8,310 sources, so 1.2 chance lines this strong expected; no time shuffle reaches it); localised | **IP candidate**; no optical spectrum, no X-ray timing |

The last two rest on TESS alone (section 5.4). We also list seven weaker candidates. None of them is claimed as an
IP here.

| weaker candidates | label | significance and trials | section |
|---|---|---|---|
| six TESS periods in eROSITA sources (Survey 1) | two **candidates**, four **weak candidates** | false-alarm probability 1.5e-4 to 2.3e-3 per source (off-target null); 8,310 sources with TESS data, so 1 to 19 chance lines of the same strength are expected | 5.5 |
| ZTF18abjwsby | **candidate**; **probable** spin 321.36 s; not supported in X-rays | 160.68-s line above all 160,022 time-shuffled null light curves of the blind 20-s search (FAP below about 1.9e-5 per light curve); found in all four 20-s sectors | 5.6 |

A seventh Survey 1 line, in 3eRASS J034824.3-110521, is twice the frequency of a 1.669-h period. Inight et al. (2026)
published that period from Zwicky Transient Facility (ZTF) data. It is an orbital harmonic, not a spin candidate
(section 5.5).

Their periods come from public TESS data, and their names from public catalogues (section 5.5). Some further
candidates from these searches are not part of this bundle.

Terms in the tables: S80 is TESS sector 80 (one 27-day pointing). c/d is cycles per day. $Z_1^2$ and LRT
(likelihood-ratio test) measure pulse strength. FAP is the false-alarm probability: the chance that noise alone gives
a signal this strong. S, S1 and z are detection statistics (sections 4.1 and 4.5). Mukai's three criteria are in
section 2. FXT is the Follow-up X-ray Telescope on the Einstein Probe (EP) satellite. XRT and BAT are the X-ray
Telescope and the Burst Alert Telescope on Swift. eROSITA is the X-ray telescope of the SRG mission that made the eRASS
sky surveys. TIC is the TESS Input Catalog. XP spectra are the low-resolution Gaia spectra.

## Source positions

Gaia DR3 positions from the VizieR copy of I/355/gaiadr3 (CfA mirror, queried 2026-12-02; raw rows in
`files/data/catalogue/`). "J2000" below means ICRS axes at epoch J2000.0 (VizieR RAJ2000/DEJ2000, Gaia proper motion
applied); ICRS and FK5 J2000 agree to about 20 mas. Errors are 1 sigma, in milliarcseconds (mas). The Gaia catalogue
position at its own epoch 2016.0 is also given. Distances are Bailer-Jones et al. (2021) geometric distances
(median, 16-84%). Full table: `files/data/source_positions.csv`.

| source | RA, Dec (J2000, epoch J2000.0) | error RA, Dec (mas) | RA, Dec (ICRS, epoch 2016.0) | G | distance (pc) |
|---|---|---|---|---|---|
| SWIFT J1857.6-0748 | 18:57:35.2336, -07:31:55.836 | 1.3, 1.1 | 18:57:35.2323, -07:31:55.916 | 16.84 | 1811 (1611-2123) |
| IGR J14298-6715 | 14:29:59.8143, -67:14:44.863 | 0.6, 0.8 | 14:29:59.8014, -67:14:44.913 | 16.70 | 2247 (2042-2606) |
| SWIFT J0407.9-7913 | 04:08:47.9277, -79:14:05.540 | 0.4, 0.4 | 04:08:47.9157, -79:14:05.618 | 15.23 | 1265 (1234-1302) |
| 1eRASS J165019.4-555334 (strong IP candidate) | 16:50:19.6386, -55:53:33.421 | 1.0, 0.8 | 16:50:19.6380, -55:53:33.417 | 16.30 | 1912 (1748-2142) |
| 3eRASS J071955.2-290935 (IP candidate) | 07:19:55.1850, -29:09:36.817 | 0.8, 1.0 | 07:19:55.1878, -29:09:36.803 | 17.30 | 1953 (1735-2167) |
| ZTF18abjwsby (candidate) | 20:59:15.7041, +43:01:07.295 | 1.8, 1.7 | 20:59:15.7034, +43:01:07.274 | 18.26 | 3241 (2524-4365) |

Close neighbours that matter: SWIFT J1857.6-0748 has Gaia DR3 4204039608531526016 (G 17.12, TIC 1756836494) 2.2"
away and Gaia DR3 4204039608531525888 (G 16.53, TIC 35943564; the 2MASS counterpart named by the BAT 105-month
catalogue) 4.9" away. IGR J14298-6715 has Gaia DR3 5849096474717319936 (G 19.47, TIC 1010189444) 1.67" away at
position angle 189 deg. Their positions are in the same table.

## 1. Question

Do public TESS full-frame images, searched blind and with pre-declared rules, find white-dwarf spin periods in
X-ray-selected sources that are not known intermediate polars? And can archival X-ray data confirm such a period
independently, with the X-ray test fixed before the X-ray data are opened?

## 2. Background

- IP spin periods are typically 1 to 60 minutes. TESS FFIs since sector 56 (September 2022) have a 200-s cadence, so
  their Nyquist period is 400 s. A periodic signal faster than that appears at an alias frequency. The true member
  of a super-Nyquist alias family can be identified because the barycentric time correction shifts the wrong members
  by a different amount in each sector (Wang et al. 2025, A&A 693, A63, used this for gamma Dor stars).
- A "confirmed" IP needs, in the criteria on Koji Mukai's IP pages (admission page updated 2026-08-17): (1) a
  published optical spectrum consistent with a cataclysmic variable; (2) an orbital period that is known or at least
  inferred (an orbit from the difference of two stable periods is allowed); (3) a persistent, coherent period shorter
  than the orbit. Systems without an orbital period are "probable". We use these words in that sense.
- Related prior work, cited as prior art in method:
  - Bruch (2025, ApJS 279, 48): TESS light curves of known IPs.
  - Huang et al. (2026, ApJS 284, 72; arXiv:2605.03323): a blind high-frequency search of the TESS 20-s light curves
    of cycle 7 (sectors 84-96). It looked for signals at 50 c/d or more with FAP <= 1e-4 and found
    3eRASS J075233.1-441349 as an IP.
  - Kepler et al. (2026, arXiv:2607.08727: TESS 120-s and 20-s light curves of 1554 known CVs, sectors 1-102, with
    periods for 1362 of them).
  - Schwope et al. (2026, A&A 714, A180): new CVs from eRASS1.
  - Brink et al. (2026, arXiv:2607.27960): eROSITA CV candidates in SDSS-V DR20.
- Wang & Takata (2025, A&A 698, A321; arXiv:2504.10794) selected Gaia counterparts of X-ray sources between the main
  sequence and the white-dwarf sequence. Our Survey 1 does the same. Their X-ray sources came from eROSITA-DE DR1,
  XMM-Newton, Swift and ROSAT. They searched ZTF and TESS data for orbital modulation, with TESS FFI periodograms at
  1-100 c/d. Of their 444 candidates (267 known CVs, 177 new), they detected orbital modulation in 56 (abstract).
  Their TESS range would also contain spins
  longer than 14.4 min, such as that of J0719, which is not in their tables. None of our sources is in their tables:
  not the five main ones, the seven weaker candidates or J0348 (sections 5.5 and 5.6). Our VizieR requests for these
  tables (J/A+A/698/A321, CfA mirror) completed on 2 Dec 2026 between 11:39:52 and 11:40:01 UTC. We matched by Gaia
  DR3 id and by position within 30". Our notes of 27 Nov 2026 had already found that J1650 is not in them.
- We found no earlier paper that reports a blind spin search of TESS 200-s FFIs of X-ray-selected sources. This
  literature check ran to 2026-12-02 and did not cover conference abstracts. Wang & Takata searched X-ray-selected
  sources for orbital periods. That was their aim, not a limit of their data.

## 3. Data

- **TESS**: all 160,022 public SPOC 20-s light curves of sectors 27-108, including 576 of a special sector numbered
  1751. The blind 20-s search of section 4.5 used them. Also: 200-s FFI cutouts from the public TESScut cubes on AWS
  (`s3://stpubdata`, anonymous access), sectors 56 to 110; earlier 30-min and 10-min FFIs (sectors 1-39) for the SWIFT
  J0407.9-7913 ephemeris; SPOC 20-s and 2-min light curves and 2-min target pixel files of IGR J14298-6715 in sectors
  99, 101 and 102 (TESS Guest Investigator programme G08088, PI A. Schwope; public data); SPOC 20-s data of
  ZTF18abjwsby in sectors 75, 76, 82 and 83; SPOC 20-s and 2-min data of 1eRASS J165019.4-555334 in sector 93 (the
  star is on the public TESS Guest Investigator 20-s target list for S93; the programme is not named in the public
  programme lists, and MAST gives no proposal ID; section 5.4), and its 30-min and 10-min FFIs of sectors 12 and 39.
- **Einstein Probe (EP) FXT**: observations 8500000374 (2025-08-01), 8500000377 (2025-08-07), 8500000379
  (2025-08-14) and 8500000380 (2025-08-18), each about 12 h long with about 23 ks per module, taken to monitor the
  transient EP250702a / GRB 250702B. SWIFT J1857.6-0748 lies 27' off-axis in all four. Public since 2026-09-16 at the
  ESA Einstein Probe archive (product table `einsteinprobe.fxt_product`). The visibility time stamps (2026-09-16
  15:25:53 to 15:27:58 UTC) are in `files/data/swift_j1857/fxttess/fxt_product_tap_20261129.csv`, the 96 rows of the
  frozen product table for these four observations.
- **Swift XRT** (HEASARC): IGR J14298-6715: 00036109001 (2007-03-23, 3831 s) and 00036109002 (2007-03-27, 2578 s).
  SWIFT J1857.6-0748: 25 photon-counting observations with source events, 00046322001-004, 006-010 and
  00085666001-016 (2013-02-19 to 2024-03-07; 431 source events in 20 visits). SWIFT J0407.9-7913: 00049611001-009
  (2013). 3eRASS J071955.2-290935: 03109541001/002 (2018-2019; shorter than one spin cycle).
- **XMM-Newton** (HEASARC): ZTF18abjwsby, 0902370101 (2022-07-02).
- **Optical spectra**: SDSS-V DR20 spectrum of IGR J14298-6715 (MJD 60007 = 2023-03-04); ESO VLT/X-shooter raw frames
  and phase-3 products of SWIFT J0407.9-7913 (programme 112.25LU.001, PI Trakhtenbrot, 2023-10-02, 8 x 248 s);
  ESO EFOSC2 frame of 1eRASS J075023.4-481033 (programme 110.24DX.001).
- **Catalogues**: INTEGRAL/IBIS (Bird et al. 2016; Krivonos et al. 2017, 2022), Swift-BAT 105-month (Oh et al. 2018)
  and 157-month (Lien et al. 2025), Imam et al. (2026), 5XMM-DR15, LSXPS, CSC 2.2, eRASS1 main and hard (public
  eROSITA-DE DR1; Merloni et al. 2024), eRASS:3 cumulative main and hard (public eROSITA-DE DR2, catalogue files dated
  27 July 2026; Ramos-Ceja et al. 2026, arXiv:2607.27772), ROSAT All-Sky Survey Faint Source Catalogue (1RXS; Voges
  et al. 2000), XMM-Newton slew survey, Gaia DR3 (with XP spectra), Bailer-Jones et al. (2021), TIC v8.2, VSX, Ritter
  and Kolb, Mukai's IP list.

## 4. Methods

### 4.1 Survey 1: eROSITA-selected sources and known CVs (code `files/code/ipsurvey/ipsearch/`)

- **Targets (8715 Gaia DR3 sources, G < 18.5)**: eROSITA-DE eRASS1 and eRASS:3 counterparts selected by Gaia CMD
  position (between the main sequence and the white-dwarf sequence) or by X-ray to optical flux ratio
  log(Fx/Fopt) > -1 with an astrometric star test (4685 X-ray-only targets); plus known CVs and IP candidates (VSX,
  Ritter-Kolb, Mukai, Schwope et al. 2026, Brink et al. 2026; 3278 CV-only, 752 both). Known IPs with spins are
  positive controls.
- **Photometry**: per-frame weighted fit of a pixel-integrated Gaussian PRF at the Gaia position, with a local
  constant, on 13x13-pixel cutouts; four off-target apertures per cutout get the same fit (nulls).
- **Statistic**: amplitude spectra on a 1/137 c/d grid up to 864 c/d, normalised so that white noise gives an
  exponential distribution; stacked over sectors. The same search also ran on SPOC 2-min PDCSAP light curves where they
  exist (sectors 56 and later; `spoc_search.py`). A positive control counts as recovered if either search finds it.
  With 200-s FFIs alone, the search recovers 42 of the 89 previously published IPs with data (section 6). Peaks are grouped into super-Nyquist alias families. An
  "IP signature" test looks for a partner at $\omega \pm \Omega$, $\omega \pm 2\Omega$ separated by a low-frequency
  peak.
- **Rule**: declared 2026-11-27 07:39:45 UTC from off-target nulls, time shuffles and 5000 injections, before target
  results were read: line threshold S = 13, strong 18, orbital 8, partner L = 10
  (`files/data/survey1_erosita/ipsurvey/ipsearch/rule_declaration.json`). This rule file has no SHA-256; its time is
  recorded by a dated progress-log line. Two exceptions (checker): at 07:35, before the declaration, the V1
  instrumental-line veto was raised from z >= 10 to z >= 15, motivated by an aggregate count of line families that
  included real targets as well as nulls (small effect; Survey 2 inherits this veto); and one target family (survey
  group G479934630799062656) was looked at at 06:52 (disclosed at the time; it ended as a rejected comb).
- **Look-elsewhere (checker correction)**: 0.49% of off-target apertures (163 of 33,240) reach S >= 13, so about 41
  chance lines are expected among the 8310 targets with data, not about 8 as the declared exponential extrapolation
  implied. The excess comes from real field variables and systematics. Only lines that the checker reproduced and
  localised on the target count.

### 4.2 Survey 2: hard-X-ray sources and CV-like X-ray sources (code `files/code/hxsweep/`)

- **Targets (1919)**: tier 1, Gaia DR3 stars (G < 19) at the soft X-ray counterparts of unidentified or
  weakly classified INTEGRAL and Swift-BAT sources (Bird et al. 2016; Krivonos et al. 2017, 2022; BAT 105- and
  157-month; Imam et al. 2026): 1118 targets; tier 2, CV-like 5XMM-DR15, LSXPS and CSC 2.2 sources at Galactic
  longitude l < 180 deg not covered by Survey 1: 801 targets. Sources already in Survey 1 and known IPs were removed.
- **Freeze**: sample frozen 2026-11-27 13:56:22 UTC; TESS rule declared 14:35:47 UTC (sha256
  `1b67da15f49122edbb327280698e865bea37d9b8124905992add922b5fb48949`); X-ray rule declared 13:44:36 UTC, before any
  target was tested in X-rays (sha256 `189aa42f7817c29275f4b90f10932eb281b04757b09f0cf6ae2b1fab00ca01a9`). Same
  pipeline and declared logic as Survey 1, recalibrated on this sample: S_line 13, S_strong 18, S_orb 9, L_pair 20.
- **Look-elsewhere**: 0.477% of off-target apertures reach S >= 13, so 8.75 chance lines were expected among the 1834
  targets with data. Only lines that the checker's independent code reproduced and localised on the target count.

### 4.3 X-ray timing tests

- **Declared fixed-frequency tests** at the TESS frequency and its alias members, written before the X-ray events of
  the target were opened: Survey 2 X-ray rule (exposure-aware likelihood-ratio test, LRT, with a constant-rate Monte
  Carlo); the IGR J14298-6715 rule (`ipconfirm`, sha256 `3bfbd38ae2caed2c6fa516d9c4736504b8f41471b29b9145661f381fc8f713cd`,
  declared 2026-11-27 11:27:59 UTC; raw $Z^2$ at the spin, beat and 2 x spin, 6 trials, detection if
  trial-corrected p <= 2.7e-3); the EP FXT rule for SWIFT J1857.6-0748 (`fxttess`, sha256
  `bd502562e0a199e887a55c6019751ff600b530be610beee6c1cf227abcbbfe22`, frozen 2026-11-29 05:46:46 UTC).
- **EP FXT blind test** (`files/code/fxttess/`): own event extraction (30" circle, PI 50-1000), own barycentring,
  combined $Z_1^2$ over the three observations that nobody in the project had opened (377, 379, 380); decision:
  trial-corrected p < 1e-3 against 30,000 random frequencies in 100-1000 c/d, and the TESS k = 0 alias member must
  beat the other members by at least 9.2. Observation 374 had been opened before the freeze and is reported
  separately. The first byte of 377 was fetched 8.5 min after the freeze (05:55:16 UTC, against 05:46:46 UTC;
  `files/data/swift_j1857/fxttess/http_log.csv`, line 151).
- **Positive controls**, declared in the same rules (section 6).

### 4.4 Independent checks

Each main result was re-measured by a checker with new code (aperture photometry instead of PRF fits, own
periodograms, own alias-member test, own PSF localisation against every Gaia star, own X-ray extraction and
statistics). Not re-checked: the J1857 X-ray spectrum, flux normalisation and luminosity, the EP injection power
curve, the 343-source null, the post-hoc 4.7-h and TESS-sideband tests, the BAT157 fluxes and the J0719 Gaia XP
H-alpha values (values of the first agent, the "lane", only). The checkers' code is in the `*_check` folders and
`files/code/hxsweep/check/`. Section 7 lists what the checkers corrected. A checker also audited the blind 20-s
search of section 4.5 on 26 Nov 2026. It re-measured the two detections (sections 5.4 and 5.6); its code is not in
this bundle.

### 4.5 Blind search of TESS 20-s light curves (code `files/code/wdpulsar/wdp20s/`)

This third search is separate from Surveys 1 and 2. It looked for coherent periods of 40 s to 20 min in every public
20-s light curve, without a target list. It found 1eRASS J165019.4-555334 (sector 93) and ZTF18abjwsby (sectors 75
and 82). In all, 1,922 light curves of 737 stars reached the S1 threshold of 31.68 (below). With the two line-pair
statistics, 2,017 light curves of 786 stars passed the declared rules. Of these 786 stars, 522 have a catalogued type,
most often hot subdwarf (166), white dwarf (155) or cataclysmic variable (91, of them 31 IPs). Vetting left a
shortlist of 97 light curves of 54 stars, 27 of them catalogued IPs. These counts come from the project file
`candidates.csv`, which is not shipped; its SHA-256 is in the two detection summaries named under "Files" below. Other
new candidates from this search are not part of this bundle.

- **Data**: all 160,022 public SPOC 20-s light curves on the AWS archive copy on 26 Nov 2026, with PDCSAP and SAP
  fluxes. They cover sectors 27-108; 576 light curves come from a special sector numbered 1751.
- **Statistic**: the light curves get quality and momentum-dump masks and a 2-h high-pass filter. A power spectrum on
  72-2150 c/d (periods 40 s to 20 min) is computed by non-uniform FFT. It is divided by the local mean noise power, so
  that z follows an exponential distribution for noise. Only lines that stay coherent over 8 segments of the light
  curve count. S1 is the largest z of such a line in one light curve, so the frequency trials are included.
- **Threshold**: a light curve is a candidate if S1 >= 31.68 in PDCSAP or SAP. Two further declared statistics, for
  line pairs, are not used here. The threshold was declared on 2026-11-26 at 21:46:44 UTC, the time stamp in
  `declaration_thresholds.json`. The file was written at 21:46:50. The project-log line of 21:49:40 UTC says "before
  any real_*/peaks_* file was read". Every light curve had three nulls: a time-shuffled copy, a phase-scrambled copy
  and its sky-background flux (SAP_BKG) through the same pipeline. For each null, an exponential was fitted to the
  tail of its S1 values. The fit gives the S1 at which about 1/3 false alarm is expected in the whole search. The
  declared rule (`calibrate.py`) takes the highest of the three values: time shuffle 31.68, phase scramble 28.27 and
  background 26.68. The phase-scramble value uses only the 133,923 light curves with no real line of z >= 15. So the
  time shuffle set the threshold. In fact 2 of the 160,022 shuffled copies reach it (S1 = 32.48 and 36.30).
- **Records and checks**: the project log recorded MD5 sums at the declaration. The threshold file and the project
  files `core.py`, `survey.py` and `calibrate.py` match them. The shipped `core.py` and `calibrate.py` are
  byte-identical to them. The shipped `survey.py` has one local path replaced, so its MD5 differs. The manifest gives
  the SHA-256 of the project file. `post.py` and `classify.py` were changed later by recorded vetting amendments. They
  add flags and do not change S1 or the threshold. Positive controls: AR Sco (sector 91) was recovered blind with the
  declared rule, and J1912-4410 with the same code on 2-min data. A checker (26 Nov 2026, 23:17-23:51 UTC) found no
  breach of the declaration timing. The survey ended at 21:46:19 UTC, and the threshold file used only null and
  injection files. File access times cannot show whether real statistics were read before 21:49:40 UTC. The scratch
  disk does not record them.
- **Weaker points**: the checker also noted three weaker points. First, an unused phase-scramble null over all light
  curves would set the threshold at S1 = 36.67. J1650 (93.5) and ZTF18abjwsby (42.4 and 51.4) are above that too.
  Second, no null tests an instrumental line from a bright neighbour. Only a flag for lines common to one sector
  catches it. Third, a vetting amendment (the instrumental flag counts only peaks with z >= 15) was made because the
  positive control AR Sco triggered the flag. This weakens the instrumental vetting. The checker made a stack test on
  100 other light curves of the same sector. It showed that the J1650 and ZTF18abjwsby lines are not common to the
  sector.
- **Files**: the declared thresholds and null tails are in
  `files/data/related_j1650/wdpulsar/wdp20s/declaration_thresholds.json`. The S1 of the time-shuffled and
  phase-scrambled copy of every light curve (PDCSAP and SAP, without target identifiers) is in
  `files/data/related_j1650/wdp20s_null_S1.csv`. The list of the 160,022 light curves (public S3 keys, sector, TIC and
  file size) is in `files/data/related_j1650/wdpulsar/wdp20s/manifest.csv.gz`. The detection numbers of J1650 and
  ZTF18abjwsby are in `files/data/related_j1650/j1650_detection_summary.json` and
  `files/data/related_ztf18/ztf18_detection_summary.json`.

## 5. Results

### 5.1 SWIFT J1857.6-0748: 476.6-s spin, confirmed blind in X-rays

Also known as PBC J1857.8-0735, 2SXPS J185735.1-073153, LSXPS J185735.3-073156. A hard X-ray source with no published
classification (BAT 105-month class "unknown"; BAT 157-month "Unknown").

- **TESS (Survey 2)**: one sector, S80 (2024-06-18 to 2024-07-14). Line at 181.2717 +/- 0.0008 c/d (survey value);
  the checker's independent 3x3-pixel photometry gives 181.2739 +/- 0.0017 c/d (z 51.8 against a shuffle 95%
  level of 12.8; both halves of the sector agree). The TESS alias members 250.73, 613.27 and 682.73 c/d are equally
  strong in TESS alone; the X-ray data choose 181.27 c/d (below). The field is very crowded (the target gives about
  1% of the light in the 3x3 box). The amplitude map peaks on the target pixel; the centroid cannot separate the
  target from the G 17.12 star 2.2" away. If the target is the source, the semi-amplitude is about 9-12% of its flux.
- **Swift XRT 2013-2024 (declared Survey 2 X-ray rule)**: LRT 87.36 for 40 dof at 181.2717 c/d, single-trial
  p 2.2e-5, 1.8e-4 after 8 trials; 0 of 2400 (checker) and 0 of 8889 (lane) constant-rate simulations reach it.
  The 8 visits of 2023-11 to 2024-03 are phase-coherent at this frequency (empirical p 0.012). The rule is met, but
  the realistic significance is about 3-3.7 sigma, and an X-ray-only peak at 190.56 c/d (LRT 91.1) was never tested
  as a sidelobe. This result motivated the EP test; it is not the confirmation.
- **EP FXT blind test** (Figure 1; `files/data/swift_j1857/fxttess/j1857_joint.json`): at the TESS frequency the
  combined statistic of the three blind observations is $Z_1^2$ = 338.6 (6 dof), $Z_2^2$ = 427.8 (12 dof),
  LRT = 305.8 (6 dof). None of 30,000 random frequencies reaches it (maximum 33.9); trial-corrected p = 5e-4, the
  floor set by the null size. Each blind observation alone gives $Z_1^2$ = 105.7-124.4 against per-observation null
  maxima of 12.4-22.6. The other TESS alias members give $Z_1^2$ = 2.2-6.6, so the k = 0 member is the spin.
  2,000 time scrambles that keep the good-time intervals give a maximum of 25.5. The 343 other sources detected in
  the four observations are consistent with noise at this frequency.
- **Checker** (own code, 40" and 20" circles, 0.5-10 keV, own 40,000-frequency null): $Z_1^2$ = 380.8 (r = 40") and
  254.4 (r = 20"); null maximum 44.4; per observation 108.3-144.7. Confidence that the decision holds: about 0.97.
- **Period**: phase connection of the four EP observations (17.36 d) gives P = 476.6293 +/- 0.0029 s (lane) and
  476.6308 +/- 0.0028 s (checker). Against TESS S80, |Pdot| < 4.0e-10 s/s (2 sigma).
- **Pulse**: deep and single-peaked; (max - min)/(max + min) = 0.85 for the net 10-bin profile. The first-harmonic
  semi-amplitude over the mean net rate falls with energy (blind observations, checker): 1.10 +/- 0.08 at 0.5-1.5 keV,
  1.01 +/- 0.08 at 1.5-3 keV, 0.62 +/- 0.13 at 3-10 keV (constant model p = 0.0066). This is the usual IP pattern
  (photoelectric absorption in the accretion curtain). Figure 1a uses the lane's bands, which are set by PI channel:
  0.37-1.5 keV (PI 50 to 1.5 keV) and 3-11.5 keV (3 keV to PI 1000). In these bands the lane's value of the same ratio
  is 1.16 +/- 0.08 and 0.60 +/- 0.16 (blind observations, background from the 300-600" annulus).
- **Spectrum** (FXT plus BAT 157-month; lane only, not re-checked): bremsstrahlung kT = 19 (13-29) keV is preferred over a power law
  (delta chi2 = 26). The off-axis FXT flux is uncertain by about a factor 2. With the BAT flux (8.3e-12 erg/cm2/s,
  14-195 keV), L(14-195 keV) is about 3e33 erg/s at 1.8 kpc: typical of IPs.
- **Counterpart**: the LSXPS position (r90 = 2.0") lies 1.24" from the target, 2.87" from the G 17.12 neighbour and
  5.12" from the star named by BAT105. X-ray astrometry favours the target. The X-ray and TESS periods are equal, so
  the X-ray source is the TESS pulsator.
- **Optical spectrum**: none exists. Gaia DR3 (ESP-ELS, from the low-resolution XP data) lists H-alpha in emission:
  pseudo-equivalent width -1.05 +/- 0.22 nm. This is weak support.
- **Orbital period: not known.** A 4.7-h modulation of the X-ray flux and two spin sidebands were found post hoc in
  the 12-h EP observations. A TESS S80 sideband test under its own rule (sha256
  `a127393e029e08bf0c22fe173f36116ae603e349d559030a380c065805a95890`, frozen before that lane re-fetched the S80
  pixels; Survey 2 had already searched S80 and found no partner) did **not support** it. **The 4.7-h signal is not confirmed** and red-noise flickering is not excluded.
- **Status**: **probable IP** with an X-ray-confirmed 476.6-s spin. The white-dwarf nature is inferred from the hard
  bremsstrahlung spectrum, L_X about 3e33 erg/s and the energy-dependent pulse; timing alone cannot exclude a neutron
  star. It fails two of Mukai's three criteria for "confirmed" (no optical spectrum, no orbital period). Optical
  spectroscopy is needed most.

### 5.2 IGR J14298-6715: 450.47-s spin, X-ray pulse in 2007, filed as an LMXB

Also known as SWIFT J1430.2-6712, 1RXS J142959.9-671447, 3eRASS J143000.0-671445. Catalogued as an LMXB (Masetti et
al. 2008, A&A 482, 113; Brink et al. 2026) and listed as a candidate in the LMXB catalogue of Fortin et al. (2024,
A&A 684, A124); "LMXB or CV" in
Masetti (2008, ChJAS 8, 124); Gaia DR2 classified it as an RRc star (P = 0.35586857 d). Masetti et al. (2008)
excluded a CV because the reddened continuum implied a large distance ("we can exclude that they are CVs"). The Gaia
distance of 2.2 kpc removes that argument.

- **TESS 200-s FFIs (Survey 1)**: 191.797 c/d in 5/5 sectors (S65 in 2023; S99-S102 in 2026), z 41-114.
- **TESS 20-s data** (S99, S101, S102, 2026-01-05 to 2026-04-21; Figure 2a): coherent spin
  $\omega$ = 191.799347 +/- 0.000115 c/d, **P_spin = 450.47077 +/- 0.00027 s**, S/N 15-21 per sector, with 2$\omega$ (S/N 27)
  and 3$\omega$ (5.4); 4$\omega$ is marginal (S/N 3.4). Beat $\omega-\Omega$ = 189.65762 +/- 0.00047 c/d (**455.5578 +/- 0.0012 s**, combined S/N 7.9);
  $\omega+\Omega$ is absent (S/N <= 2.0). Orbit from the harmonic series $\Omega$ ... 4$\Omega$:
  **P_orb = 11.2025 +/- 0.0005 h** (checker), double-humped. The spin-minus-beat difference agrees with $\Omega$ to
  1.3 sigma. Frequency errors are formal and may be about 10% optimistic. A further 2.27 c/d signal is not coherent
  across the S99-S101 gap; a negative superhump is possible but not established.
- **Gaia DR2 RRc period is wrong**: TESS amplitude at 2.81002 c/d is <= 0.35 e/s, against >= 2.3 e/s expected.
- **Swift XRT, 2007 March 23 and 27** (Figure 2b): 251 counts in 6.4 ks (0.3-10 keV). The pre-declared test (raw
  $Z_1^2$ = 44.76 at the TESS spin, 6 trials, trial-corrected p = 2.7e-8) passed. The original lane then found that
  the chi2 null is miscalibrated for snapshots of 1-4 cycles and quoted 3.3-3.8 sigma from empirical nulls. The checker
  showed that those nulls absorb the exposure-window term and the signal's own sidelobes, and used a window-corrected
  unbinned LRT (statistic chosen after the declared test; frequency fixed in advance): **LRT = 51.9 (4 dof),
  single-trial p = 1.4e-10, about 6 sigma after 6 trials**; 0 of 3000 constant-rate simulations reach it (maximum
  20.5); a window-corrected Rayleigh cross-check gives 52.5. A red-noise-robust phase-coherence test gives
  p of about 0.01-0.02 single-trial, a floor. The pulse is stronger at 0.3-2 keV (LRT 39.8) than at 2-10 keV (15.2);
  pulsed semi-amplitude 0.57 (0.50-0.66). The X-ray-only maximum is LRT 54.0 at 192.02 c/d, inside the same peak as the TESS
  spin (0.22 c/d away). The Swift-orbit alias of that peak, at 177.15 c/d, reaches LRT 50.6 (window-corrected
  Rayleigh 53.0 at 177.13 c/d), against LRT 51.9 at the TESS spin (Figure 2b). The TESS
  frequency, fixed in advance, sets the test frequency.
- **Spin, not beat**: X-ray LRT is 51.9 at 191.80 c/d, 39.2 at 189.66 and 38.0 at 193.94 c/d; 0 of 150 simulations
  with the true X-ray frequency at either alternative reproduce the observed preference. So 450.47 s is the spin and
  455.56 s is $\omega-\Omega$, provided the Swift pulse is real.
- **Spectrum**: SDSS-V DR20 (MJD 60007): EW(He II 4686) = 4.8-7.5 A (continuum-dependent) exceeds EW(H-beta) =
  3.2-3.5 A; Bowen blend in emission; H-alpha about 14 A. Masetti et al. (2008) reported the same lines in 2007.
  He II and Bowen emission also occur in LMXBs, so the spectrum alone does not decide.
- **Distance and luminosity**: parallax 0.434 +/- 0.051 mas, r_geo = 2.25 (2.04-2.61) kpc. Masetti et al.'s 10-kpc
  luminosities scale to L(2-10 keV) = 1.6 (1.3-2.1)e33 and L(20-100 keV) = 7.6 (6.3-10.2)e33 erg/s (distance range
  only): typical of IPs, not of the distant persistent LMXB that Masetti et al. assumed. Tranin et al. (2022) already
  listed a Gaia-distance luminosity; the low luminosity itself is not new.
- **Neighbour**: the G 19.47 star 1.67" away is not the variable. Gaia DR3 catalogue columns imply 13.8% scatter per
  observation for the target and 6.2% for the neighbour (as for constant stars); the neighbour would need 35-80% rms
  to make the TESS signals.
- **Status**: **IP**. In our reading it meets all three of Mukai's 2026 criteria on public evidence. These are a
  published spectrum with He II, an orbit from TESS, and a coherent spin in TESS (2023-2026) and in Swift (2007).
  Criterion 1 asks for a published spectrum "consistent with a CV classification". Mukai specifies "a blue non-stellar
  continuum plus emission lines of hydrogen Balmer series and helium lines, particulary HeII 4686" (his spelling).
  For this source it rests on our reading of the 2007 spectrum of Masetti et al. That spectrum has Balmer, He I and
  strong He II 4686 lines on a reddened continuum. Its authors read it as an LMXB and excluded a CV on distance
  grounds. It is not yet in Mukai's catalogue; whether it enters is
  Mukai's decision. Timing alone cannot exclude a neutron star; the white-dwarf nature is inferred from luminosity,
  spectrum and orbit.
- **Exposure**: the 20-s data belong to GI programme G08088 (PI Schwope). Its public target list includes the source,
  and its abstract describes its targets as "spectroscopically confirmed" accreting white-dwarf binaries. Anyone
  searching those data can find the spin.

### 5.3 SWIFT J0407.9-7913: eclipsing IP candidate, 684.97-s period, 11.249-h orbit

Also known as 3PBC J0408.0-7912, SRGA J040850.8-791418 (Pavlinsky et al. 2022), SRGA J040850.6-791410 (Sazonov et
al. 2024), 2SXPS J040848.1-791405. Published so far without any period:
"CV?" (SRG/ART-XC: Pavlinsky et al. 2022, A&A 661, A38; Sazonov et al. 2024, A&A 687, A183); H-alpha emission (Gaia DR3 ESP-ELS,
pEW -1.000 +/- 0.113 nm; Gaia-HELIX "Be?", Malhotra et al. 2026); Gaia DR2 variable (Mowlavi et al. 2021); an
unvetted TESS eclipse-like flag without period (Kostov et al. 2025, ApJS 279, 50); Swift-XRT counterpart (Kosiba et al.
2024, A&A 692, A147).

- **Spin** (Survey 2, checker photometry): present in 9/9 200-s sectors (S62, S65-S68 in 2023; S89, S93-S95 in
  2025); coherent fits give 126.13749 +/- 0.00013 c/d in 2023 and 126.13711 +/- 0.00015 c/d in 2025, i.e.
  **684.967 +/- 0.001 s and 684.969 +/- 0.001 s**; the cycle count across the 2023-2025 gap is ambiguous. Observed
  semi-amplitude 0.36-0.63%. The 154.8-s alias is excluded (chi2 57.1 against 10.6 for 8 dof).
- **Sidebands** (post hoc): $\omega-\Omega$ and $\omega-2\Omega$ are the strongest (log10 p -6.8 to -9.2 and -8.5
  to -20.4, depending on detrending); upper sidebands also appear in some detrendings, and the spin amplitude varies
  by about +/-35% with orbital phase. The declared survey partner test gave L = 16.4, below its threshold of 20, so
  the formal survey class is B.
- **Eclipses**: primary eclipse 25-34% deep at 200-s cadence, depending on the photometry (dilution); secondary minimum 10-13%, in 19 sectors from 2018 to
  2025 (Figure 3a, 3c). Ephemeris: **BJD_TDB(min I) = 2460219.93378(33) + 0.46872071(15) E** (P_orb = 11.24930 h;
  1 sigma errors include the +/-0.8-min era-to-era timing wander; T0 is the centre of the symmetric eclipse core).
  An independent re-timing gives the same period to better than 1e-8 d. A more conservative period error is
  +/-(1.5-2)e-7 d (checker: a 2-dof era fit; leaving out 2025 moves P by 2.4e-7 d).
- **The pulse is eclipsed** (Figure 3b; checker, post hoc): out of eclipse the 685-s semi-amplitude is 0.4-0.8%, and about 1.0% at |phase| 0.03-0.05; at
  |phase| <= 0.01 it is consistent with zero, with the minimum within 0.004 in phase of mid-eclipse. So the pulsed
  light comes from near the white dwarf, inside the eclipsing binary.
- **Localisation**: differential centroids of the spin and the eclipse signals agree (chi2 13.7 for 18 dof); the only
  close Gaia star (G 20.36 at 10.5") is excluded (chi2 450) and has 0.9% of the target's flux.
- **X-shooter spectrum** (2023-10-02, orbital phase 0.65-0.71; two independent reductions of the raw frames, matching
  the ESO phase-3 products): single-peaked Balmer, Paschen, He I, He II (4686, 10124) and Bowen-blend emission; H-alpha
  EW 25-27 A, FWHM 820-830 km/s; He II 4686/H-beta EW ratio 1.0-1.3, EW(H-beta) about 11 A; a late-G/early-K donor
  (Teff 5000-6000 K, v sin i 129-137 km/s) whose lines drift blueward by -0.30 to -0.44 (+/-0.06-0.09) km/s/min over
  33 min.
- **Open tension**: with conjunction fixed at mid-eclipse, the drift gives K2 = 76-110 (+/-14-20) km/s. A
  synchronised Roche-lobe-filling donor with M2/M1 <= 1.2 needs 149-158 km/s for v sin i = 134.7 +/- 2.4 km/s
  (checker). Either M2/M1 is
  larger or the absorption-line velocities are biased. A full-orbit radial-velocity curve is needed.
- **X-rays**: BAT 157-month flux 6.5e-12 erg/cm2/s (14-195 keV), photon index 3.1 (2.6-3.8); eRASS:3, ART-XC and BAT
  together need a hot, absorbed spectrum (kT >~ 10 keV, N_H about 1e22-1e23 cm^-2; L_X(0.1-100 keV) about 2-3e33 erg/s).
  No archival X-ray data can test the spin: Swift XRT 2013 has 217 source events (spin LRT p = 0.11); eRASS1 cannot,
  because 685 s is almost exactly 1/21 of the 4-h scan period (blind test under a frozen rule, sha256
  `1a17f6c3ab9c07ff7d1484baca0005387bac25b5ad93307641c92019589d8070`).
- **Status**: **strong IP candidate**; first period determination as of 2026-12-02 06:39 UTC (TESS; Gaia DR4, public
  from 11:00 UTC the same day, not checked). Not X-ray-confirmed. The ESO spectra were taken by
  the BASS AGN programme, which may publish them.

### 5.4 Two new IP candidates from TESS alone: 1eRASS J165019.4-555334 and 3eRASS J071955.2-290935

Both periods come from public TESS data, and both X-ray names from the public eROSITA-DE catalogues (found by Gaia DR3
counterpart in the downloaded DR1 and DR2 files). Neither source has an X-ray spin or an optical spectrum. Labels,
statistics, false-alarm probabilities (FAP) and trial counts are in `files/data/candidates_j1650_j0719.csv` (made by
`files/code/bundle/candidate_fap.py`). Both were described earlier on our own progress page (section 8).

**1eRASS J165019.4-555334** ("J1650"; Gaia DR3 5929222628710472832, TIC 421057942, G 16.30, BP-RP 0.38).
**Label: strong IP candidate; no X-ray spin yet.**

- **Blind detection and trials**: the blind search of all 160,022 public SPOC 20-s light curves (section 4.5) found it
  in S93 (2025). The same search found ZTF18abjwsby (section 5.6). Its statistic is S1 = 93.5 at 656.53 s; the
  declared threshold was 31.68. None of the 160,022 time-shuffled null light curves reaches it (maximum 36.3). So the
  FAP per light curve is below about 1.9e-5 (95% upper bound for 0 of 160,022). In 178 of the 160,022 null light
  curves, neither flux type has an S1. For 0 of the 159,844 valid ones, the bound is also 1.9e-5. The exponential fit
  to the tail of the null (`declaration_thresholds.json`) predicts far fewer than one chance detection this strong in
  the search. The null count alone bounds it below 3 (95%). The phase-scramble null over all light curves (a
  diagnostic, not used for the threshold) has none either (maximum 43.0). S1 is a maximum over frequency, so the
  frequency trials are included (`files/data/related_j1650/j1650_detection_summary.json`). Survey 1 later recovered it
  blind as a positive control (S = 41.2 in four sectors, with the IP signature). We knew the period by then.
- **TESS timing** (checker, own photometry of the 200-s FFIs; `files/data/related_j1650/`): in every 200-s sector the
  spin is the highest peak in 50-216 c/d: z = 39.2 (S66, 2023), 55.1 (S93, 2025), 26.3 (S102) and 24.5 (S103, 2026).
  At 1000 random frequencies per sector the maximum is 7.9-9.6. In the S93 20-s data z = 79.1; these data fix the
  true alias member. Spin 131.60174 +/- 0.00122 c/d (**656.526 +/- 0.006 s**); beat $\omega-\Omega$
  **684.566 +/- 0.011 s** (z 18.5-19.3 in S93, S102 and S103; not in S66); orbit **4.45107 +/- 0.00052 h** in six
  sectors from 2019 to 2026 (with the 1800-s and 600-s FFIs of S12 and S39). Spin minus beat equals the orbital
  frequency to 0.85 sigma. The cycle count across the gaps between years is not unique; Pdot = (1.1 +/- 1.7)e-10.
- **Localisation** (checker): the spin signal lies on the target. The neighbours at 5.9" (G 17.99) and 6.1"
  (G 15.62) are excluded (summed delta chi2 59 and 62; 35 and 39 without the sector that contributes most), and the
  orbital signal also sits on the target. The calibration on an eclipsing binary in the same images was chosen after
  a first fitter failed. That fitter left its offsets at the start values and put the signals near the G 14.41 star
  10.8" SW. The checker judged that run void. Both fitters are in `files/code/ipfollow/j1650_check/` (README there).
- **X-rays (public catalogues)**: 1eRASS J165019.4-555334 is in the eRASS1 main catalogue of DR1 (its NWAY Gaia DR3
  counterpart is this star; p_any 0.28). It is also in the DR1 hard catalogue. 3eRASS J165019.5-555334 is in the
  eRASS:3 cumulative main and hard catalogues of DR2, 1.49" from the star (position error 0.75"; p_any 0.29). The DR2
  2.3-5 keV flux (9.7e-13 erg/cm2/s) is larger than the 0.2-2.3 keV flux (7.1e-13): a hard, absorbed spectrum, as in
  IPs; L_X is about 3-4e32 erg/s at 1.9 kpc. The XMM-Newton slew survey (XMMSL2 J165018.9-555332, 2007-02-17) gives
  5.3 +/- 2.7e-12 erg/cm2/s at 2-12 keV. No pointed X-ray observation exists, and the short eRASS1 scans cannot test a
  656-s period: **no X-ray spin yet**.
- **Optical**: in the Gaia DR3 XP spectrum the 660-nm bin is 40% above the continuum (H-alpha emission). None of 36
  field stars of similar G and colour within 2 deg reaches it, and the two 6" neighbours show none. Distance 1912
  (1748-2142) pc. **No optical spectrum exists.**
- **Alternatives**: the main optical mimic is a pulsating hot subdwarf in a 4.45-h binary. The star's only SIMBAD
  reference is the hot-subdwarf candidate list of Culpan et al. (2022). The hard X-ray source on the star and the
  H-alpha emission (a hot subdwarf shows absorption) disfavour it. The spin and beat follow the usual IP convention:
  the higher frequency is the spin. The photometry does not exclude 684.57 s as the spin, with 656.53 s at
  $\omega+\Omega$. Spin minus beat equal to the orbit does not separate the two readings. Consider a pulsating hot
  subdwarf whose rotation is synchronised with a 4.45-h orbit. Rotational splitting of a pulsation mode gives a pair
  about the orbital frequency apart. A reflection effect gives the orbital modulation. The hard X-ray source and the
  H-alpha emission are the evidence that favours the IP reading.
- **Status**: **strong IP candidate**. It has an orbital period and a persistent, coherent spin, but no published
  optical spectrum (Mukai's first criterion) and no X-ray spin yet. The checker's words were "probable
  (strong-candidate) new intermediate polar"; "probable" there is not Mukai's class.
- **Exposure**: TIC 421057942 is on the public TESS Guest Investigator (GI) 20-s target list for S93
  (`GI_targets_20s_S093_v1.csv` at tess.mit.edu, created 5 June 2025). So another team asked for 20-s data of this
  star; the 2-min data come with that request (the star is on the S93 all-target lists, not on the 2-min GI list).
  The programme is not named. The star is in none of the 81 public Cycle 7 and 123 public Cycle 8 and 9 programme
  target files at HEASARC (their sector 93 parts also lack 1,277 of the 2,427 S93 GI 20-s targets), and MAST gives
  no proposal ID. The data have been public since 25 July 2025 (MAST release date), and anyone searching
  them can find the spin. The same check finds IGR J14298-6715 (programme G08088) on the GI 20-s lists of S99, S101
  and S102. MAST has no other 2-min or 20-s data of J1650, and the star is on no GI list of S66, S102 or S103. Every
  list and query of this check (2 Dec 2026, 10:28:08 to 10:31:09 UTC) is in
  `files/data/related_j1650/tess_target_list_check.csv`.

**3eRASS J071955.2-290935** ("J0719"; Gaia DR3 5606485179602100864, TIC 106618519, G 17.30). **Label: IP
candidate.** Also LSXPS J071955.1-290935; the ROSAT source 1RXS J071956.3-290939 lies 14.7" away (SIMBAD, no
references). Do not confuse it with 1eRASS J071912.0-673423, a different source.

- **Blind detection and trials (Survey 1)**: S = 375.4 over six 200-s sectors (S61, S87, S88, S108, S109, S110).
  With the off-target null of section 5.5, 5 of 33,240 off-target apertures reach this S: FAP 1.5e-4 per source, so
  1.2 chance lines this strong are expected among the 8,310 Survey 1 targets. Off-target apertures contain real field
  variables, so this FAP is conservative for a localised line; no time shuffle reaches it (0 of 8,310; maximum S 10.3).
- **TESS** (checker values): the spin is $\omega$ = 46.7905 c/d (**1846.5 s**); the survey had reported 2$\omega$
  (923.26 s) as the spin, and the checker corrected it. Detected: 2$\omega$ (93.581 c/d; coherent, chi2 2.1 for
  5 dof), 3$\omega$, $\omega-\Omega$, $\omega-2\Omega$, 2$\omega-\Omega$ and 2($\omega-\Omega$), with $\Omega$ =
  3.4575 c/d (**P_orb about 6.94 h**, low-band peak 3.452-3.458 c/d). From the six per-sector 2$\omega$ fits,
  2$\omega$ = 93.5804 +/- 0.0009 c/d, so P_spin = 1846.54 +/- 0.02 s (our arithmetic on the checker's fits).
  $\omega$ itself wanders between 46.788 and 46.803 c/d from sector to sector (chi2 49 for 5 dof); this is not
  explained.
- **Localisation**: the target is favoured over the G 19.0 star 4.5" away by delta chi2 = 90-256 (256 at $\omega$,
  90.5 at 2$\omega$).
- **X-rays (public catalogues)**: 3eRASS J071955.2-290935 is in the eRASS:3 cumulative main catalogue of DR2 (its
  NWAY Gaia DR3 counterpart is this star, 1.44" away; p_any 0.78); a soft source. In the eRASS1 main catalogue of DR1,
  1eRASS J071954.9-290932 has the same star as its NWAY counterpart, 5.9" away (p_any 0.22). The Swift XRT snapshots
  of 2018-2019 are each shorter than one spin cycle.
- **Other evidence**: M_G about 5.9 (no extinction correction), 2.7 mag below the main sequence. Gaia XP data suggest
  H-alpha emission (S/N 4.7 in one lane analysis, 2.4 sigma in another; not checked independently). The G 19.0 star
  4.5" away can fall in or near the Gaia XP window in some scans. We did not test its effect on the XP H-alpha value.
  **No optical spectrum exists.**
- **Status**: **IP candidate** only.
- **Exposure**: MAST has no 2-min or 20-s TESS data of TIC 106618519, and the star is on no GI list of its six
  sectors and in no Cycle 7 to 9 programme target file (same check and file as for J1650). The signal is in the
  public 200-s FFIs only.

### 5.5 Weaker candidates from Survey 1 (not claimed as IPs)

Six of these seven TESS lines are labelled **candidate** or **weak candidate**. Their IP nature is not tested. The
seventh, in 3eRASS J034824.3-110521, is an orbital harmonic, not a spin candidate: Inight et al. (2026) published a
1.669-h ZTF period for this star, and our line is at twice that frequency (table, last row). The checker
reproduced each line (sectors as stated); localisation is as noted. Frequencies are on the survey grid (resolution
1/137 c/d). Every period comes from public TESS 200-s FFIs.

- **False-alarm probability (FAP)**: the fraction of the 33,240 Survey 1 off-target apertures whose statistic S
  reaches the S of the line. S is a maximum over all frequencies, so the frequency trials are included. The trial
  count is the 8,310 Survey 1 targets with data, so FAP x 8,310 chance lines of the same strength are expected in the
  survey. Off-target apertures contain real field variables and systematics, so this FAP is conservative for a line on
  the target. No time shuffle reaches any of these lines (0 of 8,310; maximum S 10.3).
- **Names**: each eRASS name was found in a public catalogue file by its Gaia DR3 counterpart. "1eRASS" names come
  from the eRASS1 main catalogue of eROSITA-DE DR1 (Merloni et al. 2024). "3eRASS" names come from the eRASS:3
  cumulative main catalogue of eROSITA-DE DR2 (Ramos-Ceja et al. 2026, arXiv:2607.27772; files dated 27 July 2026).
  NWAY p_any is the probability that the eROSITA source has a counterpart, from the same files. The 1RXS name of
  J0811 comes from the ROSAT All-Sky Survey Faint Source Catalogue (FSC; Voges et al. 2000; VizieR IX/29), by
  position: 8.0" from the Gaia position, inside its 16" error circle, 0.044 +/- 0.013 ct/s. The source is not in the
  ROSAT Bright Source Catalogue (Voges et al. 1999; IX/10A).
- **Other rows in the copied Survey 1 tables**: `ipsearch/candidates.csv` and `ipsearch_check/candidates_AB_check.csv`
  also name 14 other sources with lane class A or B (with periods; the lane text calls some of them "IP candidate" or
  "spin candidate", for example 3eRASS J111431.0-655222, 3eRASS J081141.0-430235, 3eRASS J065903.9-110033 and
  3eRASS J103915.3-490304 = NSV 4926), and 99 rows with lane class C (single lines; 98 of them not localised). They
  are not candidates of this bundle. The checker classed the 14 A and B rows C (5) or rejected them (9; column
  `corrected_class`), and its verdict replaces the lane text. The checker did not re-measure the class C rows. With the same off-target null,
  the FAPs per source are 0 of 33,240 to 4.7e-3 for the 14 rows and 0 of 33,240 to 4.8e-3 for the 99 rows. A low FAP
  shows only that a line is not noise (for example, the strong line of NSV 4926 is not coherent).
- **Files**: positions in `files/data/source_positions.csv`; labels, FAPs, trials and name sources in
  `files/data/weaker_candidates.csv` (made by `files/code/bundle/candidate_fap.py`); checker numbers in
  `files/data/survey1_erosita/ipsurvey/ipsearch_check/candidates_AB_check.csv`.

| label | Gaia DR3 | TIC | X-ray name (public release) | period | S (sectors); checker | FAP per source; expected chance lines in 8,310 | note |
|---|---|---|---|---|---|---|---|
| candidate | 5233150228333079424 | 844283763 | 1eRASS J103302.8-670141 (DR1) | 420.67 s | 246.2 (3); 3/3 sectors, coherent | 1.5e-4; 1.2 | spectroscopically identified CV, nova-like candidate, in Schwope et al. 2026; localised; NWAY p_any 0.73 for the same star as 3eRASS J103302.7-670142 (DR2) |
| candidate | 5618987863753783296 | 781592455 | 1eRASS J073952.8-220401 (DR1) | 448.27 s | 244.4 (5); 5/5 sectors, coherent | 1.5e-4; 1.2 | a G 15.9 star 1.8" away is not excluded; the X-ray match is uncertain (NWAY p_any 0.06) |
| weak candidate | 5726693617627855488 | 422128718 (duplicate entry 835897848) | 3eRASS J081105.4-131418 (DR2) = 1RXS J081104.9-131419 (ROSAT FSC) | 750.6 s, 157.9 s or 88.2 s (alias unresolved) | 47.1 (2); 2/2 sectors | 1.2e-3; 10 | family at 115.12 c/d with sidebands at 6.30 c/d spacing; a G 18.8 star 1.4" away fits equally well; NWAY p_any 0.78 |
| weak candidate | 5518266753197554560 | 268759185 | 1eRASS J075023.4-481033 (DR1) | about 2786 s and 3513 s | 37.9 (1); single sector | 1.7e-3; 14 | spectroscopically identified CV, IP candidate, in Schwope et al. 2026 (likely orbital period 3.20 h); ESO EFOSC2 spectrum: He II/H-beta = 0.74; NWAY p_any 0.89 for the same star as 3eRASS J075023.6-481034 (DR2) |
| weak candidate | 5621307691554972416 | 192079072 | 1eRASS J090802.4-382811 (DR1) | 312.66 s | 33.0 (4); 2/4 sectors | 1.9e-3; 16 | spectroscopically identified CV, magnetic-CV candidate, in Schwope et al. 2026 (likely orbital period 3.60 h); NWAY p_any 0.13 for the same star as 3eRASS J090802.7-382810 (DR2) |
| weak candidate | 5611417618823043200 | 64359193 | 3eRASS J070638.3-252733 (DR2) | 674.1 s | 28.6 (4); 2/4 sectors | 2.3e-3; 19 | NWAY p_any 0.30 |
| not a spin candidate (orbital harmonic) | 5115681159096347904 | 38616042 | 3eRASS J034824.3-110521 (DR2) | 50.07 min (twice the frequency of the published 1.669-h period) | 53.0 (1); single sector | 1.1e-3; 9 | a Dark Energy Spectroscopic Instrument (DESI) CV in Inight et al. 2026 (ancillary table: J034824.57-110516.7, same Gaia DR3 id, P = 1.66905(3) h from ZTF, possibly half the orbit). Our 28.76-c/d line is twice that frequency. So the alias is resolved, and the line is an orbital harmonic, not a spin candidate. NWAY p_any 0.58 |

### 5.6 Related earlier candidate: ZTF18abjwsby

**ZTF18abjwsby** (= SWIFT J2059.6+4301A = 1SXPS J205915.6+430105) is the CV in the field of IGR J20596+4303.
Karasev et al. (2019) suggested from its X-ray luminosity that it is an IP. Gaia DR3 2161857567809570176, TIC
1973288530, J2000 20:59:15.7041, +43:01:07.295 (errors 1.8, 1.7 mas), G 18.26. The name is the one in VSX. **Label:
candidate, with a probable spin of 321.36 s.** Here "probable" means that 321.36 s, not 160.68 s, is probably the
spin; it is not Mukai's class.

- **Blind detection and trials**: the blind 20-s search of section 4.5 found the 160.68-s line in S75 and S82 (2024).
  Its statistic S1 is 42.4 (S75) and 51.4 (S82). The declared threshold was 31.68 (2 of the 160,022 shuffled copies
  reach it; section 4.5). It was set for about 1/3 false alarm in the whole search. S1 is a maximum over frequency, so
  the frequency trials are included. None of the 160,022 time-shuffled null light curves reaches 42.4 (maximum 36.3).
  So the FAP per light curve is below about 1.9e-5 (95% upper bound). The phase-scramble null over all light curves (a
  diagnostic, not used for the threshold) has one light curve at or above 42.4 and none above 51.4 (maximum 43.0).
- **Declared fixed-frequency test** (threshold z >= 9.5, set from nulls before the lines were measured): the 160.68-s
  line is detected in all four 20-s sectors (z 40.2, 15.2, 47.9, 13.1 in S75, S76, S82, S83; null maxima 7.7-11.1);
  the 321.36-s line only in S75 and S82 (z 20.1, 11.3; 3.8 and 3.9 in S76 and S83). Numbers:
  `files/data/related_ztf18/ztf18_detection_summary.json`.

Checker values: 2$\omega$ = 537.71400 +/- 0.00011 c/d
(160.680 s), coherent across S75-S83 with a unique cycle count; $\omega$ = 268.857 c/d (**probable spin 321.36 s**),
seen only in S75 and S82; a 2.61-c/d (9.19-h) modulation in all four sectors, perhaps orbital (unverified); no
sidebands. The pixels cannot separate the target from a G 17.25 star 2.4" away. XMM-Newton 0902370101: no pulse; the
90% upper limit on the pulsed fraction is 8-9% at $\omega$ and about 11% at 2$\omega$ (declared test; lane and
checker). Survey 1 did not recover it as a control (200-s FFI exposures keep only 0.47 of the amplitude at $\omega$ and 0.18 at
2$\omega$; predicted S/N below 1.5). Its magnetic nature was suggested before, without a period. Karasev et al.
(2019) proposed an IP from its X-ray luminosity (>~ 1e33 erg/s). Marchesini et al. (2019, Ap&SS 364, 153) published a
CV spectrum for this BAT source (He II/H-beta about 1.5, "likely ... polar"). Their A/B labels conflict with those of
Karasev et al.: their "A", at this position, is shown as a z = 0.065 Seyfert 1.9 galaxy. Karasev et al. put a
z = 0.0656 Seyfert 2 galaxy at the B position (21:00:00.96 +43:02:09.6). The CV of Marchesini et al. (their "B") has
magnitude 18.4, close to the G 18.26 of ZTF18abjwsby. Mukai's IP catalogue lists "Swift J2059.6+4301 B"
(21:00:01.0 +43:02:11, 8.3' away) as a possible IP that "appears to be a magnetic CV". The entry says "No Gaia
counterpart known". So the labels were probably exchanged, and this entry is probably the same CV. An AAS abstract
(Coughenour et al. 2024) called it an IP candidate. **Status: candidate (probable spin 321.36 s); not supported in
X-rays.** Files: `files/data/related_ztf18/`; code `files/code/ipfollow/j1650_check/ztf18_joint.py` and
`files/code/ipconfirm/check/xmm_ztf18.py`.

## 6. Controls

- **Survey recovery of known IPs (blind)**: Survey 1, 45 of 91 control systems with data recovered as a line, 21
  with the full IP signature (checker value; the lane had 42 and 18 because it matched with 0.03 c/d instead of the
  declared 0.06 c/d and used a wrong reference period for WX Pyx, 1559.2 s instead of the TESS and Ritter-Kolb value
  1557.3 s). The 91 include two of this project's own systems. 1eRASS J165019.4-555334 (section 5.4) was recovered,
  with the IP signature. ZTF18abjwsby, listed with this project's 321.36-s spin, was not recovered. Survey 2's control
  list has neither. Instead it has IGR J14298-6715, added after Survey 1 found it (line recovered, no IP signature).
  It also has 3eRASS J075233.1-441349, published by Huang et al. (2026). Of the 89 previously published IPs with
  data in both surveys, Survey 1 recovered 44 (20 with the IP signature). Survey 2 also recovered 44 (18). With
  3eRASS J075233.1-441349, Survey 2 recovered 45 of 90 (19). With 200-s FFIs alone, each survey recovered 42 of the
  89 (17); both also counted recoveries in SPOC 2-min light curves (section 4.1). Survey 2's control table
  (`hxsweep/controls_summary.json`) has 92 rows with data and 47 recovered. V667 Pup has two Gaia rows (both
  recovered), and IGR J14298-6715 is included. Misses are mostly faint systems, spins longer than about 1 h, and spins
  near the 200-s and 100-s exposure nulls.
- **Injection completeness**: Survey 1, 5000 injected spin + beat + orbit signals: line recovery 27.8%, IP signature
  17.1%; 50% line completeness at semi-amplitude 0.5-1% for T < 15 and 5-10% for T > 17. Survey 2: line recovery 25.0%.
- **X-ray rule controls**: Survey 2's X-ray LRT detected 4/4 IPs at their published spins (IGR J16547-1916,
  IGR J15094-6649, V2069 Cyg, 1RXS J180431.1-273932). It also detected IGR J14298-6715 at its TESS spin (this work). The IGR J14298 rule's seven controls were all
  detected at full depth through XMM-Newton or NuSTAR; in Swift alone only two (IGR J16547-1916, IGR J15094-6649) are
  real detections (the checker showed the other two Swift "recoveries" to be window artefacts).
- **EP FXT controls** (declared in the frozen rule): reproduction of the IGR J14298 Swift statistic ($Z_1^2$ = 44.76);
  the SMC pulsar SXP 146.8 detected in 9 of 14 testable FXT observations; SXP 146.8 degraded to J1857's counts and
  background recovered in 0.983 (lane) and 0.972 (checker) of realisations; injections into J1857's own observations
  give detection power 0.80 at semi-amplitude 0.3 and 0.995 at 0.4; the mean offset of recovered phases is <= 0.01
  cycle.
- **Null tests for J1857**: random frequencies (30,000; checker 40,000), 2,000 GTI-preserving scrambles, 343 other
  field sources, and the 300-600" background annulus ($Z_1^2$ sum 10.9, p = 0.09) are all consistent with noise.

## 7. Independent checks: what the checkers changed

| lane statement | checker's correction (used in this bundle) |
|---|---|
| 3eRASS J075233.1-441349 is a strong new IP | already published as an IP by Huang et al. (2026) |
| IGR J14298-6715 Swift pulse 3.3-3.8 sigma | window-corrected LRT 51.9, about 6 sigma after 6 trials (statistic chosen after the declared test) |
| Survey 1 controls 42/91 | 45/91 at the declared 0.06 c/d tolerance and with the corrected WX Pyx period (1557.3 s) |
| 3eRASS J071955.2-290935 spin 923.26 s | spin 1846.5 s; 923.26 s is 2$\omega$ |
| 1eRASS J165019.4-555334 a "confirmed new intermediate polar" (by optical timing) | strong candidate only: no X-ray spin, no spectrum; a pulsating hot subdwarf in a 4.45-h binary, which the lane did not discuss, is disfavoured by the hard X-rays and the H-alpha emission |
| 1eRASS J165019.4-555334 localisation depends on S102 | the checker's localisation excludes the neighbours without relying on S102 |
| Survey 1: about 8 chance lines expected | about 41 (0.49% of off-target apertures reach S >= 13) |
| Survey 1 rule fixed before any target statistic was read | veto changed at 07:35 using an aggregate count that included targets; one target seen at 06:52 |
| SWIFT J0407.9-7913: 154.8-s alias not excluded | excluded (chi2 57.1 vs 10.6, 8 dof) |
| SWIFT J0407.9-7913: upper sidebands absent | present in some detrendings; spin amplitude modulated by +/-35% |
| SWIFT J0407.9-7913: X-shooter He II/H-beta 1.26 +/- 0.07 | 1.0-1.3 (continuum-dependent) |
| SWIFT J1857.6-0748 Swift phases not coherent (p 0.20) | coherent (p 0.012); the lane script used only the first observation of each visit |
| SWIFT J1857.6-0748 counterpart ambiguous | LSXPS position 1.24" from the target; BAT105's star excluded |
| IGR J14298-6715 orbital "dip"/grazing eclipse | not established as a separate component |
| Survey 2 sample | union-find grouping silently dropped 35 uncertain hard-X-ray sources (22 at l < 180 deg) |

## 8. Novelty and prior reports (as of 2026-12-02 06:39 UTC)

Searched on 2 Dec 2026, 05:40-06:39 UTC: arXiv metadata (two passes, the second after the 06:33 UTC refresh); ADS
(32 alias and period queries); OpenAlex; GCN circulars to #46397; ATels to #18174 (ATel site search returned HTTP 500,
so older ATels were checked through ADS); TNS cone searches (120") at every source position with a working positive control,
and AstroNotes to 2026-344; SIMBAD (Harvard mirror); VSX; Koji Mukai's IP pages; Gaia DR3 H-alpha values through the
CfA VizieR mirror. Earlier, more detailed checks ran on 27 Nov - 1 Dec 2026.

Further checks ran on 2 Dec 2026 after the review of 11:11 UTC, between 11:34:07 and 11:57:24 UTC (request completion
times, from `date -u`). They covered the arXiv full texts of Li et al. 2026 (v1-v3), Karasev et al. 2019,
Marchesini et al. 2019 and Masetti et al. 2008. They also covered the arXiv full texts of Huang et al. 2026, Wang &
Takata 2025 and Kepler et al. 2026. For Kepler et al. we also read the arXiv source files and searched VizieR for
their table. We also read the ancillary table and supplementary file of Inight et al. 2026 and Koji Mukai's catalogue
pages. We queried the Wang & Takata tables (VizieR, CfA mirror) and DOIs (ADS API). These checks answer the points
below. They do not extend the general search beyond 06:39 UTC.

- **SWIFT J1857.6-0748: unreported**, except catalogue rows (BAT 105/157-month, Palermo BAT, 2SXPS/LSXPS, Tranin et al.
  2022 classifier: AGN 0.86, CV 0.13; Mowlavi et al. 2021; Gaia DR3 H-alpha). **Li et al. 2026** (Sci. Bull. 71, 538;
  arXiv:2509.25877; doi:10.1016/j.scib.2025.12.050), the Einstein Probe team's paper on EP250702a, analyses the same
  FXT monitoring. We read its arXiv text in full on 2 Dec 2026, fetched at 11:34:07-11:34:13 UTC. This covers v1
  (30 Sep 2025), v2 (22 Oct 2025) and v3 (23 Dec 2025, posted after acceptance on 12 Dec 2025). The observation log
  (Table S1 in v3; Extended Data Table 1 in v1 and v2) lists FXT observations 08500000374, 377, 379 and 380. It gives
  fluxes of EP250702a only. Its only X-ray timing analysis is of EP250702a. For the power spectra of each FXT
  observation it says "no significant periodic or quasi-periodic signals are observed". For a Lomb-Scargle periodogram
  of the first FXT observation (06800000725, 3 Jul 2025) it says "no significant periodicity was identified". It does not mention SWIFT J1857.6-0748 or any
  other field source by name or position, a 476-s period, pulsations, cataclysmic variables or intermediate polars.
  On other sources in the field it says only that "most X-ray sources in the field lack clear optical counterparts"
  (Chandra astrometry; v2 and v3). We did not read the journal version (publisher page behind a captcha). Two other
  EP250702a papers (O'Connor et al. 2025; Zhang et al. 2026; open access) were read in full, and the 48 GCN circulars
  on the event were scanned; none mentions the source. Swift made 2023-2024 fill-in observations of this BAT source;
  no publication from them was found.
- **IGR J14298-6715: partially reported**: LMXB classification; "LMXB or CV" (Masetti 2008); emission lines (Masetti
  et al. 2008); Gaia counterpart and distance (Fortin et al. 2024); Gaia DR2 RRc period (wrong); Gaia DR3 H-alpha
  emission (pEW -0.48 +/- 0.13 nm); machine-learning class probabilities with P(CV) = 0.34 and an X-ray luminosity at
  the Gaia distance (Tranin et al. 2022); TESS GI Cycle 8 programme G08088 (PI Schwope; not a publication), whose
  public target list includes the source and whose abstract describes its targets as "spectroscopically confirmed"
  accreting white-dwarf binaries; and XMM-Newton AO-21 proposal 090385 (PI M. Clavel; never observed), which aimed to
  discriminate between the LMXB and CV classes. So the suggestion that the source may be a CV is not new, and we do
  not claim it. **Unreported**: spin, beat, orbit, the 2007 X-ray pulse and the IP class.
- **1eRASS J165019.4-555334 and 3eRASS J071955.2-290935: unreported** in the literature (catalogue rows only; for
  J1650 SIMBAD lists only the hot-subdwarf candidate list of Culpan et al. 2022). A re-check of ADS titles and
  abstracts for their names and Gaia and TIC ids on 2 Dec 2026 at 09:39 UTC found nothing. J1650 is on the public
  TESS GI 20-s target list for S93 (TIC, position and magnitude only; programme not named; section 5.4). Its S93
  20-s light curve lies inside the data searched by Huang et al. (2026: all 20-s light curves of sectors 84-96, at
  50 c/d or more). Their 73 reported rapid oscillators do not include it (TIC 421057942; their table was read on
  2 Dec 2026 at 11:39 UTC). Neither source is in the tables of Wang & Takata (2025; section 2).
- **SWIFT J0407.9-7913: partially reported** (see 5.3). **Unreported**: spin, sidebands, orbital period and ephemeris,
  the eclipse of the pulse, the IP class. Gaia DR4 (public since 2 Dec 2026, 11:00 UTC; not checked) may list an
  orbital period; it cannot reach the spin.
- **ZTF18abjwsby**: its magnetic nature was suggested before, always without a period. Karasev et al. (2019) proposed
  an IP from its X-ray luminosity. Marchesini et al. (2019) published a CV spectrum with He II/H-beta about 1.5
  ("likely ... polar"); their A/B labels conflict with those of Karasev et al. Mukai's catalogue lists "Swift
  J2059.6+4301 B" as a possible IP, at the other counterpart's position; it is probably the same CV. An AAS abstract
  (Coughenour et al. 2024) called it an IP candidate. No TESS period was found in the literature (check of 27 Nov
  2026). Kepler et al. (2026) analysed the TESS light curves of 1,554 known CVs (sectors 1-102) and found periods in
  1,362 of them. We did not find their full machine-readable table (kepler26.tsv) on arXiv or VizieR. The part printed
  in their arXiv text does not list this star, so we could not check whether their sample includes it.
- **Weaker candidates (section 5.5)**: J0750, J1033 and J0908 are spectroscopically identified CVs in Schwope et al.
  (2026). Their likely orbital periods of 3.20 h (J0750) and 3.60 h (J0908) differ from our TESS lines. Schwope et al.
  used TESS data to sector 96. J0348 is a new DESI CV in Inight et al. (2026, ancillary table) with a ZTF period of
  1.66905 h. Our TESS line is at twice its frequency, an orbital harmonic, so J0348 is no longer a candidate. VSX
  lists J0811 as a Gaia DR3 variable with P = 0.1041161 d. Apart from J0348, none of our TESS periods has been
  reported for them. This re-check ran on 2 Dec 2026 to 06:39 UTC; the Inight et al. table was read at 11:35 UTC.

**Earlier disclosure by us.** Short, preliminary summaries of these results appeared on our own progress page, which
is open to anyone with its link but is not indexed or announced. They gave periods, labels and some significances,
and for some sources Gaia DR3 or TIC identifiers, but no full analysis, no code and no data. The link is available on
request. The entries that first reported each result (times as posted):

- 2026-11-27 03:08 UTC: 1eRASS J165019.4-555334 (TIC 421057942, G = 16.3) with a 656.53-s spin, a 684.55-s beat and
  a 4.45-h orbital modulation in one sector (S93), called "a probable new intermediate polar".
- 2026-11-27 05:47 UTC (headline): J1650 as "a strong candidate for a new intermediate polar, not published
  anywhere": spin 656.526 +/- 0.006 s in all four 200-s sectors, the beat, the 4.451-h orbit, the localisation, the
  hard eROSITA source and the Gaia H-alpha emission. The same entry gave the probable 321.360-s spin of ZTF18abjwsby.
- 2026-11-27 09:50 UTC (headline): Survey 1, with IGR J14298-6715 (450.5-s spin, 11.2-h orbit) and
  3eRASS J071955.2-290935 (1846.5-s spin, 6.94-h orbit, the sideband pattern, 6 of 6 sectors, localised).
- 2026-11-27 13:13 UTC (headline): the IGR J14298-6715 X-ray pulse of 2007; the entry also said that J1650 and J0719
  have no X-ray timing and gave their Gaia XP H-alpha values.
- 2026-11-27 14:49 UTC: SWIFT J0407.9-7913 (685-s period, eclipsing 11.2-h orbit), in a status line.
- 2026-11-27 18:45 UTC (headline): SWIFT J0407.9-7913 (684.97 s, 11.249 h); the same entry gave SWIFT J1857.6-0748
  (476.6 s in TESS; the Swift photons pulse at that period).
- 2026-12-01 08:49 UTC (headline): the Einstein Probe confirmation of the SWIFT J1857.6-0748 spin.
- 2026-12-02 08:44 UTC: our Sciscape pre-registration dr4nova
  (sci:sha256:15bd7dbd44cbadf433772365cc09cab6a863303f7eb639d7e1d1468b3a3d6358; FreeTSA time stamp 08:43:46 UTC)
  listed SWIFT J0407.9-7913, IGR J14298-6715 and SWIFT J1857.6-0748 as Gaia DR4 spin targets. It called them
  intermediate polars identified by this project and gave their spin periods (684.97 s, 450.47077 s and 476.6 s; its
  `files/inputs/spin_windows.csv`). It also said that two further unpublished spin targets were withheld from it. It
  did not name them; they are 1eRASS J165019.4-555334 and 3eRASS J071955.2-290935.

Other entries named these sources again (follow-ups and status lines; J1650 and J0719 are listed as needing an
optical spectrum until the 2026-11-28 12:41 UTC entry). Some statements there are superseded here. The 03:08 UTC
entry called J1650 "a probable new intermediate polar", and the 09:50 UTC entry said that "with J1650-5553, the
project now has three unpublished intermediate polars"; here J1650 is a strong IP candidate and J0719 an IP
candidate. The 09:50 UTC entry said that Survey 1 "recovered 45 of the 91 known intermediate polars"; the 91 include
J1650 (section 6). The 2026-12-01 entry called SWIFT J1857.6-0748 "a new magnetic white dwarf (intermediate polar)";
here it is a probable IP. dr4nova called SWIFT J0407.9-7913 and SWIFT J1857.6-0748 intermediate polars; here they are
a strong candidate for an eclipsing IP and a probable IP. Where they differ, this bundle is correct.

## 9. Limitations

- **Optical spectroscopy is still needed**, above all for SWIFT J1857.6-0748, 1eRASS J165019.4-555334 and
  3eRASS J071955.2-290935 (no spectrum exists for any of them). IGR J14298-6715 has the SDSS-V DR20 spectrum
  (pipeline field quality "bad", median S/N 10.7) and Masetti et al.'s 2007 spectrum; SWIFT J0407.9-7913 has one
  33-min X-shooter sequence at one orbital phase.
- SWIFT J1857.6-0748: the TESS line is in one sector only. TESS cannot separate the target from the G 17.12 star
  2.2" away (X-ray astrometry favours the target). No orbital period is known, and the 4.7-h hint is unconfirmed. The
  FXT flux normalisation is uncertain by about 2x. We did not read the journal version of Li et al. (2026); its arXiv
  text does not mention the source.
- IGR J14298-6715: the 2007 X-ray detection uses a statistic chosen after the declared test (the declared test also
  passed); the spin/beat assignment depends on that detection; TESS frequency errors may be about 10% optimistic.
  The X-ray-only maximum is LRT 54.0 at 192.02 c/d, inside the same peak as the TESS spin (LRT 51.9); the
  Swift-orbit alias at 177.15 c/d reaches LRT 50.6. The TESS frequency, fixed in
  advance, sets the test frequency.
- SWIFT J0407.9-7913: spin seen only in optical light; the pulse-eclipse test was designed after the fact; the K2
  versus v sin i tension is unresolved; the spin-versus-beat identity rests on the lower-sideband pattern.
- Surveys: completeness is low for faint stars (line recovery about 25-28% of injections overall); 85 Survey 2
  targets had no usable sector; the Survey 2 grouping dropped 35 uncertain sources; the Survey 2 soft X-ray
  counterpart flux cut (>= max(3e-14, 5% of the brightest)) removes faint, absorbed counterparts, which is where IPs
  sit (checker); Survey 1 expects about 41 chance lines (section 4.1); LSXPS-only flux-ratio selections
  were dropped as mostly chance matches; the IP-signature test is not specific (superhumps and other combination
  frequencies mimic it; 39 of 53 Survey 1 IP signatures were such mimics); Survey 1's class definitions were applied
  more loosely than declared (the checker re-classified).
- 1eRASS J165019.4-555334: TESS only; no X-ray spin yet. The cycle count across years is not unique, and the
  spin/beat assignment follows the usual convention. Only the X-ray source and the H-alpha emission disfavour a
  pulsating hot subdwarf; the spin-beat-orbit relation fits it too. The localisation calibration was chosen after a
  first fitter failed.
- 3eRASS J071955.2-290935: TESS only; unexplained wandering of $\omega$ between sectors; its X-ray counterpart rests on
  the eROSITA match (NWAY p_any 0.78 in DR2).
- Weaker candidates (sections 5.5 and 5.6): each rests on TESS alone. With the off-target FAPs (1.5e-4 to 2.3e-3 per
  source, 8,310 sources), several of the weak candidates can be chance lines or field variables. One (J0811) has an
  unresolved alias, and three have a close neighbour that TESS cannot exclude (J0811, J0739, ZTF18abjwsby). The line
  of J0348 is an orbital harmonic of a published period (section 5.5).
- Blind 20-s search (section 4.5): the threshold rests on the time-shuffle null. A phase-scramble null over all light
  curves would give 36.67. File access times cannot show that no real statistic was read before the declaration
  line. No null tests an instrumental line from a bright neighbour. A vetting amendment (the instrumental flag counts
  only peaks with z >= 15) was made because the positive control AR Sco triggered the flag. This weakens the
  instrumental vetting. The checker's stack test shows that the J1650 and ZTF18abjwsby lines are not common to their
  sectors.
- Some side results were not re-checked by a second agent (section 4.4).
- Novelty: conference abstracts, theses, non-indexed talks and papers after 2026-12-02 06:39 UTC are not covered,
  apart from the targeted checks of section 8. Gaia DR4, public since 2026-12-02 11:00 UTC, was not checked.

## 10. Falsifiable predictions and follow-up tests

1. **SWIFT J1857.6-0748**: a pointed X-ray observation (XMM-Newton, NICER) will show a pulse at 476.63 +/- 0.01 s
   (|Pdot| < 4e-10 s/s allows a drift of less than 0.03 s per two years) whose fractional amplitude is larger below
   1.5 keV than above 3 keV. An optical spectrum of Gaia DR3 4204039612851766144 will show accretion emission lines
   (Balmer, He I, He II 4686). A radial-velocity curve will give the orbital period; if it is not near 4.6-5.1 h, the
   4.7-h hint was noise. The claim fails if a pointed observation with at least the EP counts finds no 476.6-s pulse
   (our injections give power 0.995 at semi-amplitude 0.4), or if the optical star shows a normal spectrum without
   emission lines.
2. **IGR J14298-6715**: a pointed X-ray observation will show the pulse at 450.47 s, not at 455.56 s; radial
   velocities will vary with P = 11.2025 h. The IP reading fails if the X-ray pulse is absent at a semi-amplitude
   limit well below 0.5, or if the radial-velocity period differs from 11.20 h.
3. **SWIFT J0407.9-7913**: pointed X-ray timing will detect a pulse at 685 s (or at its 342.5-s harmonic); primary
   eclipses will follow BJD_TDB = 2460219.93378 + 0.46872071 E to about +/-1.1 min; a full-orbit radial-velocity curve
   will resolve the K2 tension. Gaia DR4 was public before this bundle was signed and we did not check it, so this is
   a consistency check, not a prediction. If a DR4 variability or eclipsing-binary table gives a period for Gaia DR3
   4625832751643853696, it agrees with TESS if it is within 0.00005 d of 0.468721 d or of its half, 0.234360 d. Any
   other period disagrees.
4. **1eRASS J165019.4-555334**: a pointed X-ray observation will show a pulse at 656.53 s (or, if the beat dominates
   in X-rays, at 684.57 s); an optical spectrum will show accretion emission lines (Balmer, He II 4686), and radial
   velocities will vary with P = 4.451 h. The IP reading fails if the spectrum is that of a hot subdwarf without
   emission lines.
5. **3eRASS J071955.2-290935**: new TESS sectors will show 46.79 c/d with the same sideband pattern; a spectrum will
   show accretion emission lines.

## 11. Data sources and provenance

- TESS FFIs: TESScut cubes, `s3://stpubdata` (AWS Open Data, anonymous byte-range reads; reader in
  `files/code/wdpulsar/wdpffi/cube.py` and `files/code/tesslib/s3.py`). SPOC light curves and target pixel files from
  the same bucket.
- EP FXT: ESA Einstein Probe data archive (TAP table `einsteinprobe.fxt_product`, single-product downloads); every
  download is logged with UTC times and SHA-256 in `files/data/swift_j1857/fxttess/http_log.csv` and
  `files/data/swift_j1857/fxttess_check/http_log.csv`. The lane and checker fetches are byte-identical.
- Swift XRT and BAT: HEASARC (Xamin tables and FTP); BAT 157-month catalogue and spectra from the Swift BAT survey
  pages.
- eROSITA-DE public catalogues from erosita.mpe.mpg.de, downloaded on 2026-11-27: DR1 eRASS1 main (with the Salvato et
  al. Gaia DR3 counterparts) and hard catalogues, and the DR2 eRASS:3 main and hard Gaia DR3 counterpart tables
  (`eRASSc3_*_GDR3_Public_27Jul2026`). On 2026-12-02 every eRASS name in sections 5.4 and 5.5 was found again in these files by
  its Gaia DR3 counterpart (the names of section 5.4 between 09:41:49 and 09:43:24 UTC; the DR1 hard entry of J1650,
  which has no Gaia column, by name and position). The 1RXS name of J0811 comes from the ROSAT All-Sky Survey Faint Source Catalogue (VizieR
  IX/29/rass_fsc, CfA mirror; 60" cone queried on 2026-12-02 at 09:14:50 UTC): 1RXS J081104.9-131419, 8.0" from the
  Gaia position, inside its 16" error circle. The same cone in the Bright Source Catalogue (IX/10A/1rxs, 09:14:51 UTC)
  returned no source. Both responses are in `files/data/catalogue/rosat_IX29_IX10A_cones.tsv`. INTEGRAL, BAT105, Imam
  et al. 2026, Gaia DR3, Bailer-Jones et al. 2021, TIC v8.2, VSX, Ritter-Kolb through VizieR (CfA mirror); Gaia DR3
  also through the ARI Heidelberg and GAVO TAP services on earlier days (no ESA or Gaia-archive endpoint was used on 2 Dec 2026).
- TESS target lists (tess.mit.edu/public/target_lists, 2-min and 20-s GI and all-target lists), the HEASARC TESS GI
  programme target files of Cycles 7 to 9 (204 files) and MAST CAOM (release dates, proposal IDs) for J1650 and J0719,
  read on 2026-12-02 between 10:28:08 and 10:31:09 UTC; URLs, list headers and results in
  `files/data/related_j1650/tess_target_list_check.csv` (made from those files; the lists themselves are not copied).
- SDSS-V DR20 spectrum (SkyServer and the SDSS science archive); ESO raw frames and phase-3 products (ESO archive).
- Literature: NASA ADS API (token read inside the code, never stored), a local copy of the arXiv metadata, OpenAlex,
  GCN, ATel, TNS and SIMBAD. These gave mostly abstracts and metadata. We read the full texts of the open-access IOP
  papers on EP250702a. On 27 Nov 2026 we read the arXiv versions of Brink et al. 2026, Schwope et al. 2026 and Fortin
  et al. 2024. On 2 Dec 2026, after the review, we read the arXiv texts listed in section 8 and the ancillary files
  of Inight et al. 2026.
- **Acknowledgements.** The TESS 20-s and 2-min data of TIC 421057942 (1eRASS J165019.4-555334) in Sector 93 exist
  because a TESS Guest Investigator team asked for them (public list GI_targets_20s_S093_v1.csv; the public programme
  lists do not name the programme). We thank that team. The 20-s and 2-min data of IGR J14298-6715 in Sectors 99,
  101 and 102 come from TESS Guest Investigator programme G08088 (PI A. Schwope). This work uses data from the TESS
  mission, which are public at the Mikulski Archive for Space Telescopes (MAST). NASA's Science Mission Directorate
  funds the TESS mission.
- Third-party catalogue extracts in `files/data/catalogue/` (Gaia DR3, Bailer-Jones et al. distances, TIC, ROSAT) and the
  archive-derived result files keep their providers' terms and need the providers' acknowledgements; the bundle
  LICENSE covers our own text, figures, data products and code.
- Copies in this bundle: `files/data/copied_files_manifest.csv` lists every copied file with the SHA-256 of the
  source and of the copy. Text files had local paths replaced (number of replacements per file in the manifest); 0
  replacements means byte-identical. Two candidates were withheld from the bundle for a while on 2 Dec 2026 and
  then restored (change log); every affected copy was copied again from the project with the same replacements, and
  `collect_inputs.py` re-made the manifest, so all 498 copies are again exactly what that script writes. For v2 (2 Dec
  2026, 11:45:29 UTC) `collect_inputs.py` ran again with recreated path rules, which reproduce all 498 earlier copies
  byte-identically. It added 17 copies. These are the code of the blind 20-s search (`files/code/wdpulsar/wdp20s/`, 15
  files, local paths replaced in 8) and its `declaration_thresholds.json`. The 17th is the 96 rows of the frozen EP FXT
  product table for observations 8500000374, 377, 379 and 380 (`fxt_product_tap_20261129.csv`). Later in v2, the list
  of the 160,022 light curves of the blind 20-s search (`files/data/related_j1650/wdpulsar/wdp20s/manifest.csv.gz`)
  was added. It was copied unchanged with the copy function of `collect_inputs.py`, and its row was inserted in the
  manifest. The manifest now has 518 rows: these 516 copies and two files written by
  `candidate_fap.py --from-project`. The frozen
  rules `fxttess/rule.json`, `hxsweep/xray_rule.json`, `ipconfirm/rule.json`, `j0407_xray/rule.json` and the
  `checker_rule_addendum1.json` are byte-identical and match their recorded SHA-256, and the copy of
  `fxttess/sources.csv` matches the hash recorded in `fxttess/rule.json`. The copies of `hxsweep/rule.json`,
  `fxttess/posthoc/tess_sideband_rule.json` and `fxttess_check/checker_rule.json` had 1-4 local paths removed, so
  their hashes no longer match the recorded originals (the original hashes are in the `.sha256` files and in the
  manifest). The catalogue rows of the two restored sources were fetched again on 2026-12-02 between 09:41:35 and
  09:41:41 UTC (`fetch_catalogue_rows.py --add`; six lines in the query log); their earlier rows had been removed with
  the withheld candidates.
- Derived inputs for sections 5.4 to 5.6, made by `files/code/bundle/candidate_fap.py --from-project`:
  `files/data/survey1_erosita/derived/offtarget_null_S.csv` (the Survey 1 null statistics with the columns kind, n and
  S only; listed in the manifest with the SHA-256 of its source), `files/data/related_ztf18/ztf18_detection_summary.json`
  and `files/data/related_j1650/j1650_detection_summary.json` (the SHA-256 of their sources are in the files), and
  `files/data/related_j1650/wdp20s_null_S1.csv` (the null S1 columns of the blind 20-s search, no target identifiers;
  listed in the manifest with the SHA-256 of its source).

## 12. Reproduction

Environment: Python 3.12 with numpy, scipy, pandas, astropy, matplotlib, boto3, httpx, pyarrow, finufft (photometry
and periodograms); HEASoft is not needed. Code paths in the copied code are relative to a project root that contains
`code/`, `results/` and a local scratch folder `scratch/`. The ADS token is read from the file named by the environment
variable `ADS_TOKEN_FILE`.

1. **Figures and tables of this bundle** (from the bundle root; numpy, scipy, matplotlib, httpx):
   ```
   python3 files/code/bundle/fetch_catalogue_rows.py   # Gaia DR3, distances, TIC rows (with Disp, m_TIC), ROSAT cones; VizieR (CfA)
   python3 files/code/bundle/make_tables.py            # files/data/source_positions.csv (skips TIC DUPLICATE entries)
   python3 files/code/bundle/igr_swift_scan.py         # Figure 2b: Swift LRT scan 170-210 c/d (about 20 s on 16 cores)
   python3 files/code/bundle/make_figures.py           # files/fig1_*.png, fig2_*.png, fig3_*.png
   python3 files/code/bundle/candidate_fap.py          # files/data/candidates_j1650_j0719.csv, weaker_candidates.csv (5.4-5.6);
                                                       # also re-derives the 20-s null counts and the time-shuffle
                                                       # S1 threshold from wdp20s_null_S1.csv
   ```
   `files/code/bundle/collect_inputs.py` documents how the code and result files were copied into the bundle.
2. **Survey 1**: `files/code/ipsurvey/ipsearch/README.md` (target selection, `run_survey.py`, `calibrate.py`,
   `declare_rule.py`, `post.py`, vetting). Checker: `files/code/ipsurvey/ipsearch_check/README.md`.
3. **Survey 2**: `files/code/hxsweep/README.md` (`build_sample.py`, `launch_survey.sh`, `declare_hx.py`,
   `post_hx.py`, `repro.py`, `xray_lrt.py`). Checker: `files/code/hxsweep/check/README.md`.
4. **SWIFT J1857.6-0748 EP FXT decision** (about 110 MB of downloads). In an empty folder (the project root), copy
   `files/code/` to `code/` and `files/data/swift_j1857/fxttess/` to `results/fxttess/`, and run `mkdir -p notes`.
   `j1857.py` appends a line to `notes/fxttess_progress.md`, and `fetch.py` appends to `results/fxttess/http_log.csv`.
   `fetch_obs.py` takes the file names from `results/fxttess/fxt_product_tap_20261129.csv`. Then:
   ```
   mkdir -p scratch/fxttess_run
   python3 -I -B code/fxttess/fetch_obs.py scratch/fxttess_run 8500000374 8500000377 8500000379 8500000380
   python3 -B code/fxttess/j1857.py load scratch/fxttess_run
   python3 -B code/fxttess/j1857.py decide scratch/fxttess_run --nw 8
   ```
   Checker: `files/code/fxttess_check/README.md`.
5. **IGR J14298-6715**: X-ray timing `files/code/ipconfirm/README.md` and `files/code/ipconfirm/check/README.md`;
   TESS 20-s analysis `files/code/igr20s/README.md`; checker scripts in `files/code/igr20s_check/` (no README; start
   with `timing_check.py`, `spec_check.py`, `swift_disc.py`, `make_fig.py`).
6. **SWIFT J0407.9-7913**: ephemeris `files/code/j0407_ephem/`, `files/code/j0407_ephem_check/`; X-ray tests
   `files/code/j0407_xray/`, `files/code/j0407_xray_check/`; X-shooter reduction `files/code/xshoo/`,
   `files/code/xshoo_check/`; spin, alias, sidebands, localisation `files/code/hxsweep/check/`.
7. **1eRASS J165019.4-555334 and ZTF18abjwsby** (checker): `files/code/ipfollow/j1650_check/README.md`.
   **3eRASS J071955.2-290935**: Survey 1 checker `files/code/ipsurvey/ipsearch_check/` (`analyze.py`, `verdicts.py`,
   `fig_j0719.py`; alias-member fits in `files/data/survey1_erosita/ipsurvey/ipsearch_check/members_J0719.jsonl`).
8. **Blind 20-s search (J1650, ZTF18abjwsby)**: run order (`files/code/wdpulsar/wdp20s/README.md`): `survey.py` on
   the shipped `manifest.csv.gz`, then `calibrate.py`, `post.py` and the vetting scripts. `build_manifest.py` and
   `control2min.py` (the 2-min positive control) read an S3 listing, `data/tess/tpf_index/`, that
   `tesslib/_cov_build.py` makes. `pixel_test.py` needs `tesslib/tpf.py`. The listing and these two modules are not in
   this bundle. `survey.py`
   pauses while less than 40 GB of memory is free (`MEM_FLOOR_GB` in `survey.py`). It streams all 160,022 light
   curves from `s3://stpubdata`. Their list is `files/data/related_j1650/wdpulsar/wdp20s/manifest.csv.gz` (public S3
   keys, sector, TIC and file size; `results/wdpulsar/wdp20s/manifest.csv.gz` in the code). A new S3 listing would
   also contain later sectors. Without a new run, `candidate_fap.py` (step 1) re-derives two results from
   `files/data/related_j1650/wdp20s_null_S1.csv`:
   - the null counts of sections 5.4 and 5.6: 0 of 160,022 time-shuffled light curves at S1 >= 93.51, 42.37 and
     51.39;
   - the time-shuffle threshold, 31.677, with the tail fit of `calibrate.py`. The declared S1 threshold, 31.68, is
     the largest of this value and the phase-scramble and background values (28.27 and 26.68). These two need
     per-light-curve columns that are not shipped; the script reads them from `declaration_thresholds.json`.

Each code README lists its run order and outputs. Result paths named in the code (`results/...`) correspond to
`files/data/<group>/...` in this bundle. Only the files listed in `files/data/copied_files_manifest.csv` are shipped;
project notes (`notes/`) and most intermediate outputs named in the code READMEs are not.

## 13. Files

- `files/fig1_j1857_ep_fxt.png`, `files/fig2_igr_j14298.png`, `files/fig3_swift_j0407.png`: figures.
- `files/data/source_positions.csv`; `files/data/catalogue/` (raw VizieR responses and query log).
- `files/data/swift_j1857/`, `files/data/igr_j14298/`, `files/data/swift_j0407/`, `files/data/survey1_erosita/`,
  `files/data/survey2_hardxray/`, `files/data/related_j1650/`: result files (rules, statistics, nulls, controls).
- `files/data/swift_j1857/derived/blind3_combined_Z1_null.npz`: the 30,000-frequency null of Figure 1b.
- `files/data/igr_j14298/derived/swift_lrt_scan_170_210.npz`: the Swift scan of Figure 2b, computed from
  `files/data/igr_j14298/ipconfirm/check/swift_r47_events.npz` (the 251 barycentred 2007 events and snapshot GTIs).
- `files/data/related_ztf18/`: ZTF18abjwsby TESS joint fit, detection statistics and XMM-Newton limits.
- `files/data/candidates_j1650_j0719.csv` (section 5.4) and `files/data/weaker_candidates.csv` (sections 5.5, 5.6):
  labels, periods, public names and their releases, statistics, false-alarm probabilities and trial counts.
- `files/data/survey1_erosita/derived/offtarget_null_S.csv`: Survey 1 off-target and time-shuffle null statistics.
- `files/code/wdpulsar/wdp20s/`: the blind 20-s search (section 4.5). Its declared thresholds are in
  `files/data/related_j1650/wdpulsar/wdp20s/declaration_thresholds.json`, and the list of its 160,022 light curves is
  in `files/data/related_j1650/wdpulsar/wdp20s/manifest.csv.gz`. The null S1 of every light curve is in
  `files/data/related_j1650/wdp20s_null_S1.csv`.
- `files/data/swift_j1857/fxttess/fxt_product_tap_20261129.csv`: the 96 rows of the frozen EP FXT product table for
  the four observations (read by `files/code/fxttess/fetch_obs.py`).
- `files/data/related_j1650/tess_target_list_check.csv`: the TESS GI target-list, GI programme and MAST check of
  section 5.4 (one row per list or query, with URL, read time and presence of J1650, J0719 and IGR J14298-6715).
- `files/data/copied_files_manifest.csv`: provenance of every copied file.
- `files/code/`: analysis code (lanes and checkers) and `files/code/bundle/` (this bundle's scripts).
- `files/sciscape/agents.json`: research tools and model.

## 14. How this work was done

AI agents (Claude Code; model recorded in `files/sciscape/agents.json`) ran the searches, the checks and the
writing, under a human owner who authorised publication of this work; under the owner's standing instruction, the
coordinating AI agent approved this version. Each main result was attacked by a separate
AI agent (same model) told to find errors and prior publication. The Survey 2, IGR J14298, EP FXT and J0407 X-ray rules were frozen
with SHA-256 hashes before the data they govern were read; the Survey 1 rule is timed by a progress-log line (no hash;
exceptions in section 4.1).

## References (short form)

Bailer-Jones et al. 2021, AJ 161, 147. Bird et al. 2016, ApJS 223, 15. Brink et al. 2026, arXiv:2607.27960. Bruch
2025, ApJS 279, 48. Coughenour et al. 2024, AAS Meeting 243, 225.07. Culpan et al. 2022, A&A 662, A40. Fortin et al. 2024, A&A 684, A124 (arXiv:2401.11931). Gaia Collaboration (Vallenari et al.) 2023,
A&A 674, A1. Huang et al. 2026, ApJS 284, 72 (arXiv:2605.03323). Imam et al. 2026, A&A 709, A12. Inight et al. 2026, MNRAS, doi:10.1093/mnras/stag2061 (arXiv:2607.22836). Karasev
et al. 2019, Astron. Lett. 45, 836 (arXiv:2003.07199). Kepler et al. 2026, arXiv:2607.08727. Kosiba et al. 2024, A&A 692, A147. Kostov et al. 2025, ApJS 279, 50. Krivonos et al.
2017, MNRAS 470, 512; 2022, MNRAS 510, 4796. Li et al. 2026, Sci. Bull. 71, 538 (arXiv:2509.25877). Lien et al. 2025,
ApJS (BAT 157-month). Malhotra et al. 2026, A&A 714, A90 (Gaia-HELIX; arXiv:2606.21420). Marchesini et al. 2019, Ap&SS 364, 153 (arXiv:2007.12609). Masetti 2008, ChJAS 8, 124. Masetti et al. 2008, A&A 482, 113. Merloni et al. 2024, A&A 682, A34 (eROSITA-DE DR1; arXiv:2401.17274). Mowlavi et al. 2021, A&A 648, A44.
Mukai, The Intermediate Polars (asd.gsfc.nasa.gov/Koji.Mukai/iphome/iphome.html; page of Swift J2059.6+4301 B:
asd.gsfc.nasa.gov/Koji.Mukai/iphome/systems/swift2059b.html). O'Connor et al. 2025, ApJL 994,
L17. Oh et al. 2018, ApJS 235, 4. Pavlinsky et al. 2022, A&A 661, A38. Ramos-Ceja et al. 2026, A&A, accepted (eROSITA-DE DR2; arXiv:2607.27772). Sazonov et al. 2024, A&A 687,
A183. Schwope et al. 2026, A&A
714, A180. Tranin et al. 2022, A&A 657, A138. Voges et al. 1999, A&A 349, 389 (ROSAT Bright Source Catalogue). Voges et al. 2000, IAU Circ. 7432, 3 (ROSAT All-Sky Survey Faint Source Catalogue). Wang et al. 2025, A&A 693, A63. Wang & Takata 2025, A&A 698, A321 (arXiv:2504.10794). Zhang et al. 2026, ApJL 997, L45.

## Change log

Times are UTC on 2026-12-02, taken from `date -u` or from file modification times.

- 07:54:06: removed the rows and entries of the withheld candidates (1eRASS J165019.4-555334 and
  3eRASS J071955.2-290935; restored later, see below) from the copied data
  files: Survey 1 candidate, control, X-ray association and localisation tables, the lane control summary,
  `fxttess/sources.csv`, the copy of `ipconfirm/rule.json`, and their VizieR blocks in `files/data/catalogue/`. At
  07:54:13, removed the matching lines from the catalogue query log.
- 07:54:30: deleted the result and code files that were only about the withheld candidates. Moved the four
  ZTF18abjwsby checker files to `files/code/ipfollow/ztf18_check/` (folder names in their code changed to match) and
  `ztf18_joint.json` to `files/data/related_ztf18/ipfollow/ztf18_check/`.
- 07:54:45: added `files/code/ipfollow/ztf18_check/README.md`.
- 07:55:11 to 07:56:07: removed the withheld candidates from copied code files and code READMEs (target lists,
  control lists, comments).
- 07:56:36: updated the bundle scripts `collect_inputs.py` (file lists, note on this step) and
  `fetch_catalogue_rows.py` (source list).
- 07:56:45: made `files/data/source_positions.csv` again with `make_tables.py` from the edited catalogue files.
- 07:57:16: manifest: removed the rows of deleted files, gave the new paths of moved files and the new copy hashes,
  and added the column `withheld_edit`.
- 07:59:51: README: the lead now names the spin, beat and orbital periods, X-ray pulses and IP classes of the three
  main sources and adds the note on the wrong Gaia DR2 period of IGR J14298-6715 (final check). Removed the withheld
  candidates from the summary, the position table and sections 3, 4.4, 5, 7, 8, 9, 10 and 13, and updated the
  section numbers in section 5. Added the Figure 1a band clause in section 5.1 (final check). Section 11 now
  describes the edited copies and their hashes.
- 08:00:05: README section 6: the Survey 1 count of 91 control systems includes one system that has no row in the
  bundle tables, which give 44 of 90.
- 08:00:27: sci.json: removed the withheld candidates from the abstract and the keywords.
- 08:41:30: by the owner's decision, the other project candidates named here may be disclosed as labelled
  candidates. Added the bundle script `candidate_fap.py`. Made its derived inputs
  `files/data/survey1_erosita/derived/offtarget_null_S.csv` and `files/data/related_ztf18/ztf18_detection_summary.json`
  from project files, and `files/data/weaker_candidates.csv` from them. Last re-runs: 08:43:07 (inputs, now with the
  source hashes) and 08:44:44 (table, now with the eROSITA source of each NWAY value).
- 08:42:48: new labels (candidate, weak candidate, probable spin) and public names for the weaker candidates in
  `fetch_catalogue_rows.py` and in the label lines of the three `files/data/catalogue/` files (VizieR rows unchanged);
  `files/data/source_positions.csv` made again with `make_tables.py` (only the labels changed).
- 08:43:11: manifest: added the row of `offtarget_null_S.csv` (derived from the Survey 1 null file).
- 08:43:59 to 08:47:27: README: the short summary now lists the eight weaker candidates with labels, false-alarm
  probabilities and trial counts, and keeps one neutral sentence on the candidates that are not in this bundle;
  position table label; section 3 names the public eROSITA-DE DR1 and DR2 and ROSAT catalogues; section 5.4 has
  labels, FAPs, trial counts, public names with their releases and NWAY values; section 5.5 has the label, the blind
  20-s detection statistics, trials and the declared fixed-frequency test of ZTF18abjwsby; sections 8, 9, 11, 12, 13
  and the references updated to match.
- 08:47:10, 08:47:16 and 08:49:20: sci.json: the abstract lists the eight weaker candidates (two candidates, five weak
  candidates, one probable spin) with their false-alarm range and trial count; to stay within 2,500 code points it no
  longer has the 4.7-h sentence, the closing spectra sentence or the word "small" before "exceptions", and it says
  "other X-ray sources" for Survey 2. Keyword "intermediate polar candidates" added. Citations: Inight et al. reason
  now says "may list" (not verified); Schwope et al. and Karasev et al. reasons updated; Merloni et al. 2024, Ramos-Ceja
  et al. 2026 and Voges et al. 1999 added.
- 08:47:41: `collect_inputs.py` docstring notes the manifest row added at 08:43:11.
- 08:47:59, 08:48:25 and 08:49:25: this change log.
- 08:50:20: section 11: the 1RXS check time is now given as before 08:42 UTC, with five (not four) empty
  repeat queries.
- 09:14:46: correction after a check: 1RXS J081104.9-131419 is in the ROSAT Faint Source Catalogue (IX/29), not in
  the Bright Source Catalogue (IX/10A) as written above. `fetch_catalogue_rows.py` gained the option `--rosat-only`
  (60" cones in IX/29/rass_fsc and IX/10A/1rxs); run at 09:14:50 and 09:14:51 (CfA VizieR):
  `files/data/catalogue/rosat_IX29_IX10A_cones.tsv` (one FSC row at 8.0"; no BSC row) and two query-log lines.
- 09:15:16: `candidate_fap.py` names the FSC for the 1RXS name; `files/data/weaker_candidates.csv` made again (only
  that cell changed).
- between 09:15:16 and 09:16:21 (README edits): sections 3, 5.4 (Names bullet and table), 11, 12 and the references
  name the FSC; the BSC is named only as the catalogue that does not have the source. Section 5.5: the ZTF18abjwsby time-shuffle bound
  is now "0 of 160,022, below about 6.2e-6 (1/160,022)" (was "below 6e-6"). Section 5.4: new bullet on the other
  rows of the copied Survey 1 tables (14 lane class A/B rows that the checker classed C or rejected, 99 lane class C
  rows; not candidates of this bundle; checker verdict replaces the lane text; off-target FAP ranges).
- 09:16:13: sci.json: the ROSAT citation is now the FSC (Voges et al. 2000, IAU Circ. 7432; ADS link), not the BSC.
- 09:16:30 to 09:18:22 (README.md file time at the end of that pass): this change log; line wrapping in sections 5.4
  and 11 (09:16:55, 09:17:00; no change of content).
- 09:40:33: by the owner's decision (recorded in the project log at 09:19 UTC), 1eRASS J165019.4-555334 and
  3eRASS J071955.2-290935 (the "withheld candidates" of the 07:54-08:00 entries) are restored as labelled candidates.
  Every copy that was edited or deleted at 07:54-07:56 was
  copied again from the project with the same path replacements: 29 edited copies, 22 deleted files, and the five
  ZTF18abjwsby files, moved back to `files/code/ipfollow/j1650_check/` and `files/data/related_ztf18/ipfollow/j1650_check/`.
  `files/code/ipfollow/ztf18_check/` (with its README of 07:54:45) was removed. The restored `ipconfirm/rule.json` and
  `fxttess/sources.csv` match their recorded SHA-256 again.
- 09:40:47: `collect_inputs.py`: file lists as before 07:56; the docstring describes the restore.
- 09:41:03: manifest re-made by running `collect_inputs.py` on a scratch copy (498 copies, all byte-identical to the
  bundle files), plus the `offtarget_null_S.csv` row; the column `withheld_edit` is gone.
- 09:41:21: `fetch_catalogue_rows.py`: the two sources added to its list, new option `--add`. Run 09:41:33-09:41:43 (six
  CfA VizieR queries, 09:41:35-09:41:41): their Gaia DR3, distance and TIC blocks are back in `files/data/catalogue/`
  (other blocks unchanged), with six query-log lines.
- 09:41:49: `files/data/source_positions.csv` made again with `make_tables.py` (two rows added; their positions equal
  those of the draft before 07:54). Between 09:41:49 and 09:43:24: the eRASS names of both sources checked by Gaia DR3
  id in the downloaded public DR1 and DR2 files.
- 09:43:24 to 09:43:33: `candidate_fap.py`: rows for the two sources, the J1650 detection summary, and the real folder
  name in the ZTF18abjwsby source-hash key. Run with `--from-project` at 09:43:33: new
  `files/data/related_j1650/j1650_detection_summary.json` and `files/data/candidates_j1650_j0719.csv`;
  `ztf18_detection_summary.json` changed only in that key; `offtarget_null_S.csv` and `weaker_candidates.csv`
  unchanged. A bundle-only re-run at 09:43:42 gave identical files.
- 09:47:52 and 09:48:52 (README): lead (first complete report, not a first disclosure, with the first progress-page
  times); summary table (two rows; the J1857 4.7-h caveat); position table; sections 3 and 4.4; new section 5.4 (J1650
  and J0719 with labels, statistics, FAP, trials and public names); former 5.4 and 5.5 renumbered 5.5 and 5.6;
  ZTF18abjwsby code path; section 6 (the 91 Survey 1 controls include J1650; 44 of 90 known IPs); two section 7 rows;
  section 8 (both unreported in the literature; ADS re-check at 09:39 UTC; new "Earlier disclosure by us"); sections 9
  to 13; reference Culpan et al. 2022. 09:51:03 to 09:51:42: line wrapping in section 9, section 11 wording, "known
  IPs" in section 6, localisation sentence in 5.4.
- 09:49:10: `fetch_catalogue_rows.py` comment: section numbers.
- 09:50:11 and 09:50:27: sci.json: the abstract names both sources with labels, false-alarm probabilities and trials,
  says 44 of 90 known IPs, has the 4.7-h and the spectra sentences again and mentions the progress page (2,489 code
  points); keywords: the two names and their Gaia DR3 ids added, the TIC ids and "Swift XRT" dropped (limit 20);
  citation Culpan et al. 2022 added.
- 09:52:16 to 09:53:31: this change log (09:52:16, 09:52:38, 09:53:01, and this entry); shorter sentences in the lead
  and in section 5.4 at 09:53:31 (no change of content).
- 10:28:08 to 10:31:09: after the review of 10:26 UTC (J1650 is on the S93 GI 20-s target list), checked the public
  TESS GI and all-target lists, the HEASARC GI programme files of Cycles 7 to 9 and MAST for J1650 and J0719. Results
  in the new file `files/data/related_j1650/tess_target_list_check.csv` (10:33:28).
- 10:32:06 (README): section 3 no longer says that MAST lists no GI programme for J1650's S93 data (the star is on the
  public S93 GI 20-s list; the programme is not named; MAST gives no proposal ID). Section 5.4: "Exposure" bullets for
  J1650 and J0719. Section 6: Survey 2 recovered 45 of 90 known IPs (19 with the IP signature) on the Survey 1 basis;
  the earlier "47 of 92" counted V667 Pup twice and included IGR J14298-6715. Section 8: J1650 on the S93 GI 20-s
  list. 10:33:41: references to the new file in sections 5.4, 11 and 13.
- 10:32:20: sci.json abstract: "45 of 90" instead of "47 of 92"; J0719 "false-alarm probability 1.5e-4 per source
  (8,310 sources)" instead of "(8,310 trials)"; "Our own progress page" shortened to "Our progress page" (2,497 code
  points).
- from 10:33:56: this change log. 10:34:26: the J0719 heading line of section 5.4, dropped by mistake in the
  10:32:06 edit, put back unchanged.
- 11:10:50 (main session; README): section 11 has a new "Acknowledgements" bullet, before the third-party terms bullet:
  thanks to the unnamed TESS GI team whose 20-s request produced J1650's Sector 93 data, credit to GI programme
  G08088 for IGR J14298-6715, and the TESS/MAST/NASA acknowledgement. Decision: disclose J1650 despite the
  third-party GI request, because all its data are public (since 25 July 2025) and the owner approved; the request is
  stated in sections 3, 5.4 and 11.

## Changes in v2 (after the 11:11 UTC review)

Times are UTC on 2026-12-02, from `date -u` at each step or from file modification times. Five AI reviewers (same
model; not external peer review) reviewed the version of 11:11 UTC. The coordinating AI agent chose the fixes,
under the owner's standing instruction (2 Dec 2026, 11:10 UTC) to decide such questions without asking. This round
made no request to any ESA or Gaia-archive endpoint and used no Gaia DR4 data.

- 11:34:07 to 11:57:24: literature and catalogue checks of section 8 (request completion times). Li et al. 2026
  arXiv v1-v3 (11:34:07-11:34:13); Inight et al. 2026 ancillary `tabledata.csv` (11:35:11) and supplementary file
  (11:37:02); Karasev et al. 2019 and Marchesini et al. 2019 (11:38:09-11:38:12); Mukai's pages (11:38:14-11:38:16;
  admission page 11:48:00); Huang et al. 2026, Wang & Takata 2025 and Kepler et al. 2026 (11:39:06-11:39:21); the
  Wang & Takata tables, CfA VizieR (11:39:52-11:40:01); DOIs through the ADS API (11:40:55-11:41:12); Masetti et al.
  2008 (11:47:58); the Kepler et al. source files and two VizieR searches for their table (11:40:37, 11:57:23-11:57:24).
- 11:44:13: `collect_inputs.py`: copies the blind 20-s search code, its `declaration_thresholds.json` and the 96 rows
  of the EP FXT product table for the four observations; docstring.
- 11:45:02: `candidate_fap.py`: J0348 relabelled "not a spin candidate (orbital harmonic)" with the Inight et al.
  period; the FAP bound for 0 of 160,022 nulls is now the 95% bound, 1.9e-5 (was 1/160,022 = 6.2e-6);
  `--from-project` also writes `wdp20s_null_S1.csv`; every run re-derives the 20-s null counts from it.
- 11:45:14 to 11:45:16: `candidate_fap.py --from-project`: the three earlier derived inputs are byte-identical; new
  `files/data/related_j1650/wdp20s_null_S1.csv`; `weaker_candidates.csv` (J0348 row, ZTF18abjwsby FAP bound) and
  `candidates_j1650_j0719.csv` (J1650 FAP bound) changed.
- 11:45:29 to 11:45:47: `collect_inputs.py` on a scratch copy with recreated path rules: all 498 earlier copies are
  byte-identical; the 17 new copies were installed; the manifest was re-made (517 rows: 515 copies,
  `offtarget_null_S.csv` and `wdp20s_null_S1.csv`).
- 11:46:08 and 11:46:15 (project notes outside this bundle): the note that gave "9.5 min" now says "8.5 min", and the
  novelty note now gives 06:39 UTC as its end time (was 06:45); both with dated correction markers.
- 11:53:31 (README): title; new opening (findings first, then the disclosure history, with the 06:39 UTC cut-off, the
  reading of Li et al. and the Gaia DR4 wording); short summary (TESS spelled out, the 20-s search, "second AI agent",
  "lane" defined); summary tables (Li et al., "in our reading", J0407 DR4 wording, J1650 FAP bound and hot-subdwarf
  note, seven weaker candidates, J0348 note); a paragraph that explains the terms of the tables.
- 11:54:31: sections 2 (Wang & Takata 2025; details of Huang et al. and Kepler et al.), 3 (the 20-s data; EP
  visibility time stamps), 4.1 (2-min search), 4.3 (8.5 min, was 9.5 min), 4.4 ("lane"; audit of the 20-s search), new
  section 4.5 (blind 20-s search).
- 11:55:13: sections 5.2 (CV exclusion by Masetti et al.; Mukai's criterion 1 in our reading; G08088 wording), 5.3
  (K2 of 149-158 km/s, was "about 140"; DR4 wording), 5.4 (FAP bound; failure of the first fitter; hot-subdwarf
  splitting; J0719 XP window), 5.5 (J0348 orbital harmonic; Schwope et al. rows), 5.6 (reports by Karasev et al.,
  Marchesini et al. and Mukai; FAP bound).
- 11:57:27: sections 6 (control basis: 44 of the same 89 published IPs in each survey; 45 of 90 with J0752; X-ray rule
  controls 4/4 plus IGR J14298-6715), 8 (06:39 UTC; dated line for the checks after the review; the reading of Li et
  al. replaces the "open gap" and the ADS-probe sentence; G08088 and XMM AO-21; Huang et al. and Wang & Takata for
  J1650; DR4 for J0407; earlier reports of ZTF18abjwsby and Kepler et al.; weaker candidates; dr4nova bullet), 9, 10
  (DR4), 11 (full texts read; v2 copies; null file), 12 (step 1 comment, step 4, step 5, new step 8, note on shipped
  files), 13, 14 ("AI agent (same model)"), references; the change-log entry of 07:54:06 now names the withheld
  candidates.
- 11:57:38: section 2 wording.
- 11:57:51: J0348 label in `fetch_catalogue_rows.py` and in the label lines of the three catalogue files (VizieR rows
  unchanged); `make_tables.py` re-made `files/data/source_positions.csv` (only that label changed).
- 11:58:39 (sci.json): title; abstract (from the reviewers' plain-English draft with the v2 changes; 2,498 code
  points; "with exceptions (README 4.1, 9)" replaces "with two small exceptions", although the entry of 08:47-08:49
  said that "small" had been dropped); captions (terms explained; $Z_1^2$); citation reasons (Li et al., Huang et al.,
  Schwope et al., Kepler et al., Inight et al., Karasev et al., Merloni et al., Ramos-Ceja et al.); DOI targets for
  Fortin et al., Huang et al. and Inight et al.; new citations: Marchesini et al. 2019, Mukai's page on Swift
  J2059.6+4301 B, Wang & Takata 2025, Pavlinsky et al. 2022, Sazonov et al. 2024 and Tranin et al. 2022.
- 12:00:59, 12:01:08, 12:02:00 and 12:02:24 (README): long new sentences split (25 words or fewer); the first FXT
  observation named in section 8; the end of the checks after the review corrected to 11:57:24 UTC.
- 12:02:05 to 12:02:07: `make_figures.py`: the three figures are byte-identical. 12:02:11 to 12:02:12:
  `candidate_fap.py` on bundle files only: identical tables; the 20-s null counts re-derive from
  `wdp20s_null_S1.csv`.
- Values that differ from the review's text: the project folder of the 20-s search code has 15 files, not 16 (all
  shipped). Li et al. call the observation log Extended Data Table 1 in v1 and v2 (Table S1 only in v3). The CV table
  of Schwope et al. is Table B.2 in the version we hold (the review said Table 5). For the 20-s threshold, the file was
  written at 21:46:50 and the declaration line logged at 21:49:40, after its time stamp of 21:46:44; 2 of the 160,022
  shuffled light curves reach the threshold.
- Not done in this round: a check of Gaia DR4 for the five Gaia DR3 ids.
- 12:03:14: this section.

### Second pass of v2 (after the checks of the v2 draft)

Times are UTC on 2026-12-02, from `date -u` after each step. No request went to an ESA or Gaia-archive endpoint, and
no Gaia DR4 data were used.

- 12:20:45 to 12:20:46: one CfA VizieR request (J/A+A/687/A183, 120" cone at SWIFT J0407.9-7913). The Sazonov et al.
  (2024) counterpart is SRGA J040850.6-791410, type "CV?", 8.8" from the Gaia position (CName 2SXPS
  J040848.1-791405); SRGA J040850.8-791418 is the name in Pavlinsky et al. (2022).
- 12:23:54 (README): section 2: Kepler et al. now "TESS 120-s and 20-s light curves of 1554 known CVs ... with periods
  for 1362 of them" (was "TESS periods of 1554 known CVs"); prior-work list as sub-items; Wang & Takata: the 1-100 c/d
  range belongs to their TESS FFI periodograms, and that range would also contain the J0719 spin; the read time of
  their tables is now the range of all VizieR requests for them, 11:39:52-11:40:01, as in the change log above
  (which request ended at 11:39:52 is not recorded). Section 3: "including 576" (was "and 576"; the 160,022 include
  them).
- 12:24:26 and 12:24:31 (README 4.5): the threshold rule (largest of the time-shuffle 31.68, clean phase-scramble
  28.27 and background 26.68 values; the time shuffle set it), replacing "came from one time-shuffled copy"; the MD5
  note on the shipped `survey.py` (one local path replaced; `core.py` and `calibrate.py` byte-identical); "three
  weaker points" (was "two"), with the third, the vetting amendment tuned on AR Sco, and the checker's stack test;
  `manifest.csv.gz` in the file list; long sentences split.
- 12:24:44 (README 5.4): FAP sentence: the tail fit, not the bound, predicts far fewer than one chance detection; the
  null count alone bounds it below 3 (95%); 178 null light curves without S1 (bound unchanged for 159,844); "The
  phase-scramble null over all light curves (a diagnostic ...)"; "Alternatives" split.
- 12:24:52 (README): 5.3 adds SRGA J040850.6-791410 (Sazonov et al. 2024) to the names; J0348 table note split.
- 12:25:21 (README 5.6): name paragraph split; "(2 of the 160,022 shuffled copies reach it; section 4.5)"; the
  reasons for "probably the same CV" (the Seyfert 2 of Karasev et al. at the B position, the 18.4-mag CV of Marchesini
  et al., no Gaia counterpart at B in Mukai's entry).
- 12:25:41 (README 8): the sentence on the checks after the review split; Kepler et al. "analysed the TESS light
  curves of 1,554 known CVs (sectors 1-102) and found periods in 1,362 of them" (was "measured TESS periods of 1,554").
- 12:25:51 (README 9): the J1857, J1650 and blind 20-s bullets split; the blind 20-s bullet adds the vetting
  amendment and the stack test.
- 12:26:21: `collect_inputs.py` lists `results/wdpulsar/wdp20s/manifest.csv.gz` (binary suffix .gz added); its
  `copy()` alone copied the file unchanged to `files/data/related_j1650/wdpulsar/wdp20s/manifest.csv.gz` (2,075,723 B;
  sector, TIC, public S3 key and size of the 160,022 light curves), and its row was inserted after
  `declaration_thresholds.json`. The manifest has 518 rows; no other row changed.
- 12:27:02: `candidate_fap.py` also re-derives the time-shuffle S1 threshold from `wdp20s_null_S1.csv` with the tail
  fit of `calibrate.py` (31.677; a = 17.06, b = 0.573) and checks it against `declaration_thresholds.json`. Re-run on
  bundle files: both tables byte-identical.
- 12:27:27 (README): section 12 step 8 replaced (run order from the shipped `manifest.csv.gz`; `build_manifest.py`
  and `pixel_test.py` need unshipped `tesslib` modules; the 40-GB memory pause of `survey.py`; the threshold
  re-derivation); step 1 comment; sections 11 (518 manifest rows; literature sentence split) and 13.
- 12:28:02 (sci.json): abstract "In our reading, its published ionised-helium (He II) spectrum completes ..."; "with
  new code" dropped for space (2,500 code points); Kepler et al. reason "TESS periods for 1,362 of the 1,554 known
  cataclysmic variables they analysed"; Sazonov et al. reason names SRGA J040850.6-791410. "for EP250702a" and the
  42-of-89 FFI count did not fit in the abstract; the README gives both.
- 12:28:06 (project note outside this bundle): a dated correction marker after the suggested wording with 06:45 UTC in
  the novelty note (06:39 UTC applies).
- 12:28:50 to 12:29:24 (README): further long sentences split in sections 2, 3, 4.5, 5.4 and 9; 5.6 "The
  phase-scramble null over all light curves (a diagnostic, ...)"; edited bullets re-wrapped.
- 12:29:50: this section. 12:30:03: its first item now gives the separation from the Gaia position (8.8").
  12:30:41: this entry, the last edit of this file in v2. `sci check`, the time scan and the privacy scan ran after
  it. The project log records their results at 12:30:59 UTC (`sci check` exit 0, 544 files; both scans clean). This
  entry was reworded in v3 (see below).

## Changes in v3 (after the delta review of the v2 snapshot of 12:34 UTC)

Times are UTC on 2026-12-02, from `date -u` right after each edit. Three AI reviewers (same model; not external peer
review) reviewed the v2 snapshot of 12:34 UTC. The coordinating AI agent chose the fixes, under the owner's standing
instruction (2 Dec 2026, 11:10 UTC) to decide such questions without asking. This round changed only `README.md` and
`sci.json`. It made no network request and used no Gaia DR4 data.

- 12:54:34 (README lead): a new paragraph on our pre-registration dr4nova (2 Dec 2026, 08:44 UTC). dr4nova gave the
  spin periods of three of the five sources and called them intermediate polars. "Apart from those summaries, we
  found no earlier report" is now "We found no earlier report by others". The sentence on the X-ray pulses and the
  classes also says "by others".
- 12:54:42 (README section 8): the dr4nova bullet now names the three sources that dr4nova listed. It also gives the
  dr4nova label ("intermediate polars identified by this project") and the spin periods in its
  `files/inputs/spin_windows.csv`. We checked these in the signed dr4nova ZIP. The bullet still names the two
  withheld targets.
- 12:54:45 (README section 8): the list of superseded statements adds the dr4nova IP labels of SWIFT J0407.9-7913 and
  SWIFT J1857.6-0748. "Where the two differ" is now "Where they differ".
- 12:54:49 (README section 14): the human owner authorised publication of this work, and the coordinating AI agent
  approved this version under the owner's standing instruction. The old text was "under a human owner who approved
  this draft for publication".
- 12:54:52 (README, header of "Changes in v2"): the coordinating AI agent chose the v2 fixes, under the owner's
  standing instruction of 11:10 UTC. The old text was "The owner chose the fixes under a standing rule".
- 12:54:55 (README section 10, prediction 3): the Gaia DR4 clause is now a consistency check, not a prediction. A DR4
  period agrees if it is within 0.00005 d of 0.468721 d (the ephemeris period 0.46872071 d, rounded) or of its half,
  0.234360 d.
- 12:54:59 (README short summary): ZTF spelled out (Zwicky Transient Facility) at its first use as a term. 12:55:02
  (README section 5.5 table): DESI spelled out (Dark Energy Spectroscopic Instrument) at its first use.
- 12:55:09 (README section 4.5): how many light curves passed the declared rules, their catalogued types and the
  vetting shortlist. The counts come from the project file `candidates.csv`; its SHA-256 (ae1e6304...) equals the
  value in both shipped detection summaries. 12:57:44: "the S1 threshold of 31.68 (below)"; the ZTF sentence of the
  short summary re-wrapped.
- 12:55:18 (README section 12, step 8): `build_manifest.py` and `control2min.py` read the unshipped S3 listing
  `data/tess/tpf_index/`, made by `tesslib/_cov_build.py`. `pixel_test.py` needs the unshipped `tesslib/tpf.py`.
- 12:55:24 (README, last entry of "Second pass of v2"): it no longer states a `sci check` result before the check
  ran. It now points to the project-log record of 12:30:59 UTC.
- 12:57:22 (sci.json): the abstract has a new sentence on dr4nova. To stay within 2,500 code points (now 2,497), it
  drops "(white-dwarf binaries)", "(spin seen from the companion)" and "; we use its corrections". "(0 of 160,022
  null trials reach it)" is now "(no null reaches it)". "A 4.7-h X-ray signal found later" is now "A later 4.7-h
  X-ray hint". New citations: dr4nova (sci:sha256:15bd7dbd...; relations "supports" and "challenges") and Bruch 2025
  (doi:10.3847/1538-4365/addf41). The Inight et al. reason spells out DESI and ZTF.
- Values that differ from the review's text: 2,017 light curves of 786 stars passed any of the three declared rules
  of the 20-s search; 1,922 light curves of 737 stars passed the S1 rule of section 4.5. Bruch (2025) has no arXiv
  version; its DOI is from the published PDF.
- From 12:58:14: this section, with shorter sentences at 12:59:30 and this last item after that. 12:58:55: line
  wrapping of the "Changes in v2" header edited at 12:54:52 (no change of content). 12:59:30: the 12:30:41 entry of
  v2, edited at 12:55:24, split into shorter sentences (no change of content).
- After the last edit of this file: `sci check`, the time scan and the privacy scan. Their results are in the project
  log, not here.
- 13:05:49 (main session; README section 2, Wang & Takata 2025): "They found 177 new CV candidates, 56 of them with a period"
  overstated the paper; it now follows their abstract: orbital modulation in 56 of 444 candidates (267 known CVs, 177
  new).
