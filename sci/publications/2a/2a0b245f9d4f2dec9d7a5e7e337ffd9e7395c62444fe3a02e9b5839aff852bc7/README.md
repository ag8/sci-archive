# TESS 2022-25: no persistent Kordylewski cloud at Earth-Moon L4/L5 above 0.07-0.14 S10 (0.14-0.81 near opposition; 95%, +25% calibration); sigma 10,000-40,000 km; if equally bright at L4, L5, any phase

**Summary.** (The list after this summary defines the terms.) Some observers report faint dust clouds at the L4 and
L5 Lagrange points of the Earth-Moon system. These are the Kordylewski clouds. Other observers do not find them.
Since 2018, a group at Eötvös Loránd University (ELTE) in Budapest has reported such clouds from the polarization of
sky light. We searched the full-frame images of the TESS space telescope (Transiting Exoplanet Survey Satellite) from
2022 to 2025. TESS orbits far from Earth. So it sees L4 and L5 in a different direction than an observer on Earth.
A real cloud must appear where TESS sees L4 or L5.

We wrote the method and the detection rule before the main analysis read any TESS image. One passage had been looked
at before. About 14 hours earlier, the idea-stage pilot of this project fitted a cloud model to one passage (sector
58, L4). It found no cloud. That result was in the brief of the main analysis (section 3.4). Later changes to the
method, made before any on-track result of the main analysis was printed, are listed in section 3.4.

L4 or L5 came within 12 degrees of a TESS camera centre in 29 passages. 17 of these passages passed the quality cuts,
and none of them showed a cloud. The other 12 failed the cuts. In 7 of them, Earth came within 30 degrees of the
camera centre. A second run of the same AI model, in the same project, then tried to find errors. It used separate
code and separate images. It also found no cloud. This is an internal check, not an independent replication.

We modelled a bell-shaped (Gaussian) cloud with a width (sigma) of 10,000, 20,000 or 40,000 km. The 95% upper limits
on its peak brightness are 0.045, 0.051 and 0.089 S10 with the errors of the main analysis. The check found larger
errors in some cameras. With those errors the limits are 0.056, 0.075 and 0.114 S10. With a 25% allowance for
calibration they are 0.07, 0.09 and 0.14 S10. The darkest natural night sky is about 200 S10. So 0.05 S10 is about
1/4,000 of it.

These limits combine L4 and L5. So they apply to a cloud that is equally bright at both points. For a cloud at L4
alone the limits are 0.06 to 0.12 S10 (0.08 to 0.15 with the allowance). For a cloud at L5 alone they are 0.08 to
0.22 S10 (0.10 to 0.27 with the allowance). The limits also combine phase angles of 13 to 107 degrees. They assume
that the cloud brightness does not change with phase angle. Near opposition (phase angle below 30 degrees) the
limits are weaker: 0.11, 0.64 and 0.31 S10 (0.14, 0.81 and 0.39 with the allowance).

With the allowance, the combined limits are 10 to 21 times below the best earlier limit (1.5 S10 at L4, Takahashi et
al. 2002). That limit was measured near opposition. There, the margin with the allowance is only 2 to 10 times, and
1.3 to 7 times for a cloud at L4 alone. In 1975, Roach reported clouds of 20 S10 from the OSO-6 satellite, also near
opposition. Our near-opposition limits with the allowance are 25 to 140 times lower. For a cloud of his size (sigma
20,000 km) the margin with the allowance is 25 times, or 17 to 21 times at one point alone. We read the 2019 ELTE
paper in full,
but the 2024 and 2026 papers only through web-fetch extracts, not checked against the PDFs. In them we found no cloud
brightness. TESS did not see L4 or L5 on the dates of the ELTE detection claims (2021 to 2024), and the 2017 dates
came before TESS. It saw L4 once during a 2023 ELTE campaign (sector 67), but that passage failed our quality cuts.
TESS also measures brightness, not polarization. So the ELTE detections are not tested directly.

The limits in the title are the 95% upper limits with the larger errors of the internal check and the 25%
calibration allowance. They assume a Gaussian cloud with the same peak brightness at L4 and L5 and at all phase
angles.

Terms used in this document:

- **Lagrange points L4 and L5.** Two points on the orbit of the Moon, 60 degrees ahead of (L4) and 60 degrees
  behind (L5) the Moon. Each forms an equilateral triangle with Earth and Moon. The gravity of Earth and Moon can hold
  small particles near these points for a long time. In this document L4 and L5 are always the Earth-Moon points,
  not the Sun-Earth points.
- **TESS.** Transiting Exoplanet Survey Satellite, a NASA space telescope launched in 2018. It has four cameras, each
  with a 24 x 24 degree field.
- **ELTE.** Eötvös Loránd University, Budapest. Its group (Slíz-Balogh, Horváth and co-workers) reports Kordylewski
  clouds from the polarization of sky light.
- **S10.** A unit of surface brightness (brightness per area of sky). One S10 is the light of one star of
  magnitude 10, with the colour of the Sun, spread evenly over one square degree. Magnitude is the brightness scale
  of astronomers: a larger number means a fainter star, and 5 magnitudes are a factor of 100. A magnitude-10 star is
  about 40 times fainter than the faintest stars that the unaided eye can see (about magnitude 6). One square degree
  is about five times the area of the full Moon. The darkest natural night sky is about 200 S10, so 0.05 S10 is about
  1/4,000 of it. For specialists: 1 S10 is about 27.8 V magnitudes per square arcsecond, or about 4.5e-16 of the mean
  surface brightness of the Sun's disk.
- **Gaussian cloud, sigma, s10k / s20k / s40k.** A cloud whose brightness falls off from the centre like a bell
  curve. Sigma is its width: at one sigma from the centre the brightness is 61% of the peak. s10k, s20k and s40k
  mean clouds with sigma 10,000, 20,000 and 40,000 km.
- **FWHM.** Full width at half maximum: the diameter at which the brightness is half the peak (2.35 sigma). For the
  three cloud sizes it is 3.5, 7 and 14 degrees as seen from Earth.
- **z.** The measured brightness divided by its error. With noise only, z is 3 or more about once in 740 tries.
- **95% upper limit.** A brightness that the data exclude with 95% confidence.
- **Zodiacal light, gegenschein.** Sunlight scattered by dust between the planets. The gegenschein is the faint glow
  of this light opposite the Sun.
- **Parallax.** The change in the apparent direction of an object when the observer moves. TESS orbits 107,000 to
  375,000 km from Earth (2022-2025), so its view of L4/L5 differs by about 3 to 71 degrees from the view from
  Earth.
- **FFI (full-frame image).** A calibrated image of all four CCDs (charge-coupled devices, the light detectors) of
  one TESS camera. In sectors 56 and later TESS records one FFI every 200 s.
- **SPOC, MAST.** The TESS Science Processing Operations Center, which calibrates the images, and the Mikulski
  Archive for Space Telescopes, which stores them.
- **Sector.** One TESS pointing of about 27 days (two orbits of about 13.7 days).
- **Phase angle.** The angle Sun-cloud-observer. Near 0 degrees (opposition: the Sun is almost behind the observer)
  dust is usually brightest. In this document "near opposition" means a phase angle below 30 degrees.
- **Camera-event.** One crossing of L4 or L5 through one camera in one sector, within 12 degrees of the camera
  centre.
- **Passage.** All crossings of L4 or of L5 through the cameras in one sector, within 12 degrees of a camera centre
  (three sector-points have two separate crossings; the code numbers 32 crossings in 29 passages). Cameras of the
  same passage do not count as independent.
- **Persistent cloud.** A cloud that is present at L4 or L5, with the same peak brightness, on every TESS passage
  date used for its size (14 to 17 dates in 2022-2025). The joint limits apply only to such clouds. For a cloud that
  comes and goes, use the per-passage limits (section 4.1).
- **Null track.** The same measurement made where no cloud can be: a rotated position in the camera, another time,
  or the other orbit of the sector. The spread of the null results gives the error.
- **Injection.** An artificial cloud added to the real image data, to measure how much of a cloud the analysis
  recovers.
- **Kill criterion.** The rule, written before the main analysis read any image, that decides if the result is a
  detection.
- **OSO-6.** Orbiting Solar Observatory 6, a NASA satellite in low Earth orbit.

## 1. Question

Do dust clouds collect at the Earth-Moon L4 and L5 points, as claimed since 1961? The claims are photographic or
visual (Kordylewski 1961; Simpson 1967; Roach 1975 from the OSO-6 satellite; Mercer et al. 1979 from Apollo 15;
Winiarski 1989) and, since 2018, polarimetric (Slíz-Balogh, Horváth and co-workers at ELTE, Budapest). Searches by
other groups found nothing (Wolff et al. 1967; Roosen 1968; Bruman 1969; Schlosser et al. 1975; Takahashi et al.
2002).

The specific test: is there excess diffuse light that follows the direction of L4 or L5 *as seen from TESS*, in the
TESS full-frame images of sectors 56 to 97, for a Gaussian cloud centred on L4/L5 with a physical sigma of 10,000,
20,000 or 40,000 km?

## 2. Background and prior claims

All values below were checked against the ADS and OpenAlex abstracts and metadata on 2026-12-02. With the owner's
approval, we also read three ELTE papers on 2 December 2026, between 08:41 and 08:58 UTC (`date -u`): the 2019
paper in full, and the 2024 and 2026 papers only through extracts returned by a web-fetch tool. For Slíz-Balogh, Barta
& Horváth 2019 we read the arXiv version (arXiv:1910.07471). Slíz-Balogh et al.
2024 and 2026 are open access at academic.oup.com and are not on arXiv. The publisher pages could not be downloaded
directly (HTTP 403). So we read the 2024 and 2026 papers through a web-fetch tool. A language model in that tool
selects the extracts and quotes that it returns. These quotes were not checked against the PDF. A second set of
fetches, made by a separate check run on 2 December 2026 (09:18-09:32 UTC), gave the same quotes and values. We read
no other prior-art paper beyond its abstract and metadata. Page numbers for 2019 are those of the arXiv version. For
2024 and 2026 we give section and figure numbers. Conversions to S10 marked "ours" are our arithmetic.

| reference | platform, target | value | status |
|---|---|---|---|
| Kordylewski 1961, Acta Astron. 11, 165 (1961AcA....11..165K) | visual and photographic, L5 | claimed cloud; "1-2 mag fainter than the gegenschein", i.e. tens of S10, as summarised by the primary analysis | record has no abstract; value not verified |
| Simpson 1967, NASA SP-150, 97 (1967NASSP.150...97S) | photographs ("Lunar-Libration-Cloud Photography") | claimed clouds; a later paper quotes 20.5 mag arcsec^-2, about 800 S10 (ours), probably the total sky or a misquote | no abstract; value not verified; not used |
| Wolff, Dunkelman & Haughney 1967, Science 157, 427 | aircraft photographs | < 1e-9 cd/cm^2, about 12 S10 (ours, approximate) | abstract |
| Roosen 1968, Icarus 9, 429 | ground, L5 | no cloud, "more than 30 times fainter" than the brightness reported by Kordylewski and Simpson | abstract; no S10 value |
| Bruman 1969, Icarus 10, 197 | Palomar Schmidt, lunar eclipse, L4 | no cloud; limit set by night-sky glow | abstract; no number |
| Roach 1975, Planet. Space Sci. 23, 173 | OSO-6 satellite (low Earth orbit), L4 and L5 | claimed clouds, average 20 S10, about 6 degrees | abstract (an uncertainty of +-10 S10 is not in the abstract) |
| Schlosser, Maitzen & Hablick 1975, A&A 45, 197 | ground wide-angle photographs, L4 | < 3 S10 | abstract (the cloud size used is not in the abstract) |
| Munro et al. 1975, Planet. Space Sci. 23, 1313 | Skylab coronagraph, near the Sun | < 2.5e-11 of the solar radiance | abstract; forward scattering at small elongation, not comparable |
| Mercer, Dunkelman, Klinglesmith & Alvord 1979, Space Research XIX, 467 | Apollo 15, lunar orbit, one 4-min exposure, L4 region | claimed 16 x 12 degree brightening of 3.3e-14 solar surface brightness, about 73 S10 (ours) | abstract; does not say if this is an excess or the total sky |
| Winiarski 1989, Earth Moon Planets 47, 193 | ground photographs, L5 | title implies a detection | no abstract; no number |
| Takahashi, Ishiguro et al. 2002, COSPAR Colloq. Ser. 15, 368 | cooled CCD, Mauna Kea, 1999 Nov 17-18, L4 | "No significant enhancement of brightness larger than 1.5S10" | abstract; no cloud size and no confidence level given; L4 was near opposition (phase about 7-17 degrees, our computation) |
| Slíz-Balogh, Barta & Horváth 2019, MNRAS 482, 762 (arXiv:1910.07471) | ground imaging polarimetry, Hungary; green channel (550 nm; also 450 and 650 nm); 7.5 x 5 degree field; 3 x 180 s; L5 on 2017 Aug 17 23:29 UT and Aug 19 01:14 UT, phase angles 73.0 and 87.3 degrees; field centres RA 2h12m, Dec +8.1 deg and RA 3h11m, Dec +12.4 deg (Fig. 2) | claimed cloud at L5; **no cloud brightness quoted**. Clusters with "10 % ≤ p ≤ 20 %" around L5 (p. 4); most frequent p in the field 6% and 7% (p. 5); control field without L5: p "very low (< 10 %)" (p. 6). Brightness only in words: the cloud light "can also be discerned in the colour photographs and the patterns of radiance I" (p. 11). No sky brightness and no cloud size are given | full text read on 2 December 2026 with the owner's approval |
| Slíz-Balogh et al. 2024, MNRAS 530, 3570 | portable imaging polarimeter, Namibia (Khomas Highland); 15.26 x 10.18 degree field; 360 s exposures; no passband stated; L5 on 2023 Aug 12 02:24 UT, phase angle 77.5 degrees (75.5 in Sec. 3 and the Fig. 2 caption); field centre RA 1h54m, Dec +12.1 deg | claimed cloud at L5; **no cloud brightness in the extracts**. "seven diffuse conglomerata of black pixels with 5 per cent ≤ p ≤ 20 per cent" (Sec. 3); most frequent p 6%, maximum about 20%; control field (2023 Aug 13, L5 not in the field): most frequent p 2% (Sec. 3, Fig. 3). Night-sky brightness from a Sky Quality Meter: "∼20.00 mag arcsec−2" for their earlier Hungarian measurements ("rarely ∼20.80"; Sec. 2.1) and 21.82 mag arcsec^-2 during the Namibian measurement (Sec. 4); that is about 620-1,300 S10 and 240 S10 (ours). "even there it was not possible to detect the KDCs with photometry" (Sec. 4). Extent of both clouds "at least 15° × 15°" (Sec. 1) | read on 2 December 2026 with the owner's approval, through extracts from a web-fetch tool, not checked against the PDF (see above) |
| Slíz-Balogh et al. 2026, MNRAS 550, stag1348 | same instrument and site as 2024; 15.26 x 10.18 degree field; L4 on 2024 Jul 5, 6 and 7 at 19:15-19:31 UT, phase angles 127.6, 112.6 and 100.9 degrees; field centres RA 10h55m to 12h32m (Fig. 2); the extract gave Dec +3.0 to +9.6 deg, not checked (our geocentric L4 is at Dec +9.2, +3.2 and -2.9 deg on Jul 5, 6 and 7, so the Jul 7 centre is probably near Dec -3 deg) | claimed cloud at L4 that changed in 3 days; **no cloud brightness in the extracts**. Most frequent p 4-5%, maximum about 8%, uncertainty about ±1% (Sec. 2.4 and 3); "low polarization degree of p ≤ 5–6 %" (Sec. 4.7); no number for the background polarization. Sky "between 21.85 and 21.95 magnitude/arcsec2" (Sec. 2.1), about 215-235 S10 (ours). Sec. 2.3 says that its "signal-to-noise ratio" in reality "represents the relative brightness of the object compared to the local (and effectively noise-free) sky background". The S/N values of Sec. 3 (3.2 to 7.5) are distributions over all pixels of each sky window (Fig. 5), from the dark-subtracted image divided by the dark image pixel by pixel. They are not values for the cloud alone, so we do not use them as a cloud brightness. Read as a cloud-to-sky ratio, they would mean about 700 to 1,800 S10 (ours), far above every TESS limit. Extent "larger than ~15°" and "~20o × 20o" (Sec. 4.1, 4.4) | read on 2 December 2026 with the owner's approval, through extracts from a web-fetch tool, not checked against the PDF (see above) |
| Slíz-Balogh, Barta & Horváth 2018 (MNRAS 480, 5550); Slíz-Balogh et al. 2022 (Icarus 374, 114814), 2023 (MNRAS 518, 5236) | 2018: simulation only; 2023: ground imaging polarimetry | 2023: polarization signals attributed to a cloud at L4 (2022-07-03) and L5 (2021-10-31); phase angles 72.4 degrees (L4; 2026 paper, Sec. 4.5.2) and 73.1 degrees (L5, 23:02:52 UT; 2024 paper, Fig. 4 caption) | abstracts only; no intensity in the abstracts; full texts not read |

**No ELTE cloud brightness.** The 2019 paper (read in full) gives no value for the brightness, surface brightness
or intensity of a cloud. In the extracts of the 2024 and 2026 papers we found no cloud brightness in S10, magnitudes
or physical units either; the 2026 S/N values are discussed in the table above. The ADS full-text index had matched
"S10" or "mag arcsec" in the 2024 and 2026 papers. Asked where "S10" occurs, the web-fetch tool returned only the DOI
of one reference (Salnikova, Stepanov & Shuvalova 2016, Dokl. Phys. 61, 243; 10.1134/S1028335816050104); we have not
confirmed this in the PDFs. The only magnitude-per-area values in the extracts are the night-sky values in the table
above (2024: "mag arcsec−2", Sec. 2.1 and 4; the 2026 paper writes "magnitude/arcsec2", Sec. 2.1). So every ELTE
cloud brightness in this document, in S10 or mag arcsec^-2, is our own estimate of the implied minimum (below), not
an ELTE value.

Other searches, with no diffuse-light number in their abstracts: Hodgson 1962 (visual, negative); Roosen & Wolff 1969
(Nature 224, 571) and Weinberg, Beeson & Hutchison 1969 (no abstracts); Freitas & Valdes 1980 and Valdes & Freitas
1983 (discrete objects only, to magnitude 14 and 17-19); the Hiten dust counter (in situ, 1991-92); Roach 1976 (colour
follow-up). A 2026 ELTE paper on the polarization of the zodiacal light (Slíz-Balogh et al. 2026, Adv. Space Res.)
reports negative polarization near the anti-Sun point; it is relevant to the "polarization from other sources"
limitation (section 7).

**What the ELTE polarization implies for intensity (our estimate).** A polarization excess dp of the total sky light
I_sky needs a cloud brightness I_c >= dp x I_sky / P_c, where P_c is the polarization of the cloud light (P_c <= 1).
If the background light is itself polarized (P_bg), or its angle of polarization differs from that of the cloud
light, a larger I_c is needed (dp x I_sky / (P_c - P_bg) for equal angles), so the bound still holds. We treat the
Sky Quality Meter readings as V magnitudes (1 S10 = 27.78 V mag arcsec^-2), so the sky values in S10 are
approximate. The inputs below come from the 2019 full text and the 2024 and 2026 web-fetch extracts (re-checked on 2
December 2026):

- **2019, L5 (phase 73-87 degrees).** The clusters have p of 10% or more. The most frequent p in the same field is 6%
  and 7%. So dp >= 3%. Our earlier reading was dp >= 5%, against a background "< 10%". The paper does not support
  it: the "< 10%" is the control field, and the paper gives no typical value for it. It gives no sky brightness. The 2024 paper
  gives about 20.0 mag arcsec^-2 for the group's Hungarian measurements, rarely 20.8. That is about 1,300 S10, and
  at least 620 S10 (ours), not the 200 S10 that we used before. So I_c >= 0.03 x 620 = 19 S10 for P_c <= 1, and
  about 60 S10 for P_c = 0.3.
- **2024, L5 (phase 77.5 degrees).** The most frequent p is 6% in the cloud field and 2% in the control field. So dp
  is about 4%. The sky was 21.82 mag arcsec^-2, about 240 S10. So I_c >= 0.04 x 240, about 10 S10, for P_c <= 1
  (with the 5% lower edge of the clusters instead of the 6% mode, dp >= 3% and I_c >= 7 S10), and about 32 S10 for
  P_c = 0.3.
- **2026, L4 (phase 101-128 degrees).** The most frequent p is 4-5% (maximum about 8%, uncertainty about ±1%). The
  paper gives no number for the background. We take dp = 1% (the uncertainty) to 3% (against the 2% control value of
  the 2024 paper). With a sky of 21.85-21.95 mag arcsec^-2 (215-235 S10), I_c >= 2 to 7 S10 for P_c <= 1.

The earlier estimate (I_c >= 10 S10, from dp >= 5% and I_sky >= 200 S10) used the 2019 inputs as read on
2026-11-22. The re-check raises the 2019 value to >= 19 S10. Below, we use
>= 10 S10 for L5 (the smaller of the two L5 values; 7 S10 with the lower cluster edge of the 2024 paper) and 2-7
S10 for L4 (the 2026 value). We did not read the 2023
paper, so we have no inputs for its observations of 2021-10-31 (L5) and 2022-07-03 (L4).

**ELTE phase angles.** The 2019 and 2024 L5 observations were at 73-87 degrees (the papers' values; our geocentric
computation gives 69-83 degrees). The 2024 paper gives 73.1 degrees for the L5 observation of 2021 Oct 31 at
23:02:52 UT (Fig. 4 caption). This value is also in the list of phase angles in Sec. 3. The 2026 paper gives 72.4
degrees for the 2022 L4 observation (Sec. 4.5.2). The 2026 paper calls these values beta and defines its own phase
angle as 180 degrees minus beta (Fig. 2 caption). As scattering angles, they would give phase angles of 107-108
degrees. Our geocentric computation gives 67 degrees on 2021-10-31 at 23:03 UT. For 2022-07-03 we have no observing
time; at 20-22 UT our value is 67-68 degrees. So these values are phase angles in the usual sense. As on the other
dates, they are 3-6 degrees above our values. So the ELTE observations of 2017 to 2023 were at 72-87 degrees (the
papers' values) or 67-83 degrees (our computation). The TESS phase angles in this document are our computation, so
we compare them with 67-83 degrees. The 2026 L4 observations were at 101-128 degrees (ours: 98-122 degrees). The usable TESS L4 passages have phase angles of 16
to 72 degrees, so no TESS limit matches the phase of the 2026 observations.

**Prior space-based views.** OSO-6 and Skylab were in low Earth orbit, so they saw L4/L5 from essentially the
geocentric direction. (A Gemini experiment is also mentioned in the literature, but we found no record of it.) Hiten
crossed L4/L5 with a dust counter (in situ, no imaging). Mercer et al. 1979 report one Apollo 15 exposure from lunar
orbit. The quoted field centre (23h14m, -1.8 deg) matches, to about 0.1 degree, the direction of L4 as seen from the
Moon on 1971 Jul 31 near 10-11 UT, 60 degrees from the geocentric direction (our computation from the abstract). So
that exposure was probably, but not certainly, pointed for the observer's position. It was a single exposure with a
positive result and no parallax test.

## 3. Methods

### 3.1 Data

- **Pixels.** TESS SPOC calibrated full-frame images (`*-s_ffic.fits`, electrons per second) from the
  MAST/STScI archive copy in the public AWS bucket `s3://stpubdata` (us-east-1), read anonymously by byte range
  (headers plus row bands, no full-frame download).
- **Camera-events.** Every (sector, L point, camera) in sectors 56-107 where the TESS-centric L4 or L5 came within 12
  degrees of a camera boresight. (The pre-registration said "on silicon"; section 3.4 lists this change and the 5
  passages through the field corners that it left out.) The TESS orbit table ends on 2026-11-01, and the last
  camera-event is in sector 97. There are 44 camera-events (973 camera-hours) in 29 passages (sector and L point) and
  36 sector-camera pairs of 22 sectors (table in section 9).
- **Sampling (primary analysis).** Every 18th FFI (1-h cadence) of both orbits of each sector, all four CCDs; 8
  bands of 16 rows per CCD (rows 120 + 256 k); the 25th percentile of each 64-column block. That gives 1024 sky
  blocks per camera and hour. The orbit that holds the passage is the "on" window; the other orbit of the same
  sector (same pointing) is a control.
- **Geometry.** TESS position: JPL Horizons vectors of target -95 (geocentric, hourly). Moon and Sun: astropy
  built-in ephemeris. L4/L5: the geocentric Moon vector rotated by +-60 degrees about the instantaneous lunar orbit
  normal. For each hour, the code computes the unit vector and distance from TESS to L4/L5 and the geocentric
  direction.

### 3.2 Signal model

The cloud is an optically thin, isotropic 3-D Gaussian with physical sigma s = 10,000, 20,000 or 40,000 km (FWHM 3.5,
7 or 14 degrees as seen from Earth), centred on L4 or L5, with a uniform phase function across the cloud. Seen from
TESS in sky direction n, the template is

$$
T = \exp\left(-\frac{b^2}{2 s^2}\right) \frac{1 + \mathrm{erf}\left(d \cos\theta / (\sqrt{2} s)\right)}{2}, \quad b = d \sin\theta
$$

where d is the TESS-L distance and theta the angle between n and the TESS-centric L direction. T = 1 at the centre
for a distant observer, so the fitted amplitude A is the peak surface brightness. Units: 1 S10 = 0.87 e-/s/px
(T = V - 0.57 for solar colours, from T = G - 0.43 in the TIC-8 relations of Stassun et al. 2019 and G - V = -0.14
for the Sun from the Gaia DR2 photometric relations of Evans et al. 2018; T = 10 gives 15,000 e-/s, from the TESS
Instrument Handbook; a pixel is 21 x 21 arcsec), with a +-15% systematic. Only these published colour relations
were used; no Gaia data or service.

### 3.3 Estimator

Per sky block and data segment, a Legendre polynomial in time (degree 3) plus K common temporal modes (top-K SVD
modes of the detrended residuals of all blocks; K = 0, 4 or 8) model stars, scattered light and zodiacal light.
The template is projected through the same nuisance model, so A = <r, T'> / <T', T'> is unbiased for a cloud of
the template shape. Point outliers (> 8 robust sigma from a 3 x 3 spatial median) are clipped in data and template.
Cadences with Earth or Moon less than 30 degrees from the boresight or with DQUALITY bits 1, 2, 4, 8, 32, 128 or
1024 set get zero weight.

The error of each camera-event is empirical: the formal error times a factor k = max(RMS of null z over rotated
tracks, RMS over swap tracks, 1). Calibrated amplitude A_c = A / slope, where slope is the recovery of an injected
1-S10 cloud (whole pipeline rerun). Cameras of one passage are combined by inverse variance; passages are combined
the same way. The joint 95% upper limit is max(A, 0) + 1.645 x max(formal joint sigma, RMS of 41 joint null values).
The same definition is used for every subset of passages in this document (L4 only, L5 only, phase-angle bins;
`code/check_kordylewski/subset_limits.py`). The check's own script `impact.py` uses A + 1.645 x max(...) without the
max(A, 0); this matters only for its s10k value, where A is -0.001 S10 (0.040 as computed, 0.041 with max(A, 0)).

### 3.4 Pre-registration and kill criterion

The primary analysis wrote its pre-registration in its analysis log at **2026-11-21 23:51 UTC** (time of the file
write in the agent's session record; the log entry is labelled 23:55 UTC). That was 11 minutes before it read its
first FFI pixel (2026-11-22 00:02:49 UTC, a 32-FFI read test of sector 58 camera 3). These times come from the
project's local records on the analysis machine and are not externally certified. An automatic snapshot (commit time
23:57:24 UTC, recorded on the machine; snapshots are copied off the machine) holds the pre-registration text unchanged
(SHA-256 of the 58-line log at that time: 87dc0ace0aa87b9ab91259a7a32ce0d37a125858ebb3f1733f465941aa9fd42b). A
verbatim copy of the pre-registration and of all later pre-unblinding entries, with three local paths redacted, is in
`files/prereg/primary_prereg.md`. In this document every log time is given as the session-record time with the log
label.

**Data seen before the pre-registration.** On 2026-11-21, the idea-stage agent that proposed this test (an earlier
agent run that scoped it) read 24 FFIs of sector 58 camera 3 around the L4 passage (its files are dated 10:14 UTC;
an automatic snapshot with commit time 10:26 UTC holds them). It fitted a moving Gaussian cloud with a per-CCD quadratic
nuisance: A = -0.10 +- 0.08, -0.14 +- 0.09 and -0.44 +- 0.19 e-/s/px for an angular sigma of 6, 10 and 15 degrees
(formal errors; 2-sigma limits 0.21, 0.26 and 0.53 S10), with an injection test. It noted that systematics, not
photons, set the floor. A verification agent of that stage (files dated 13:25 UTC) found no excess within 6 degrees
of L4 in one sector 58 FFI-pair difference. Both results were in the brief of the primary analysis, which read them
at 23:45 UTC, 6 minutes before it wrote the pre-registration. S58 L4 is one of the 17 passages here. Its weight in
the joint limit is small (sigma 0.24 S10 at s10k, against 0.016 for S60 L4). The sector 58 controls also fixed the
Legendre degree in the 00:27 UTC entry. "Before it read any FFI pixel" refers to the primary analysis only.

The kill criterion, quoted verbatim:

> ### Kill criterion (fixed in advance)
> A detection claim ("go") requires ALL of:
>  (a) >= 2 independent events with A_on/sigma_null >= 3 for the same cloud size;
>  (b) the inverse-variance combination over all events >= 5 sigma_null-units after a x3 trials factor (sizes)
>      (i.e. one-sided p < 1e-6/... equivalently z_comb >= 5.2);
>  (c) in those events, A_on exceeds >= 95% of the rotated-track nulls, and the orbit-swap |A_swap/sigma| < 2;
>  (d) injection slope 0.8-1.2 in those events;
>  (e) where testable, the TESS-centric template is preferred over the geocentric-direction template.
> Anything else -> KILL as a detection; report the joint 95% upper limit on peak surface brightness per size
> (in S10, with sigma_null as the error and the phase angle of each event), and compare with Schlosser+1975
> (< 3 S10, L4, 7-deg cloud), Roach 1975 (20 +/- 10 S10, ~6 deg) and the ELTE polarimetric claims (no intensity).
> If sigma_null of the combined estimate exceeds 1 S10, the result is "inconclusive / not deeper than 1975".

The pre-registered controls, quoted verbatim:

> ### Controls (computed and inspected BEFORE the on-track amplitude is printed)
> 1. Rotated-track null: the same template track rotated about the camera boresight by 20,40,...,340 deg (and
>    mirrored), same timing, different pixels -> empirical sigma_null (robust std of A over rotations).
> 2. Orbit swap: the true template (as a function of orbital phase) applied to the other orbit of the same
>    sector (same pointing, near-identical Earth geometry, L point elsewhere) -> A_swap.
> 3. Injection: a 1-S10 cloud of each size added to the real data -> recovered A (slope must be 0.8-1.2).
> 4. Parallax discriminant: the same cloud placed at infinite distance in the GEOCENTRIC L direction
>    (where a ground observer predicts it) when that direction is on silicon.

The signal model, units, data selection and estimator were also fixed in that entry, with the changes listed below
(sections 3.1-3.3 describe the final code). The entry named every 6th FFI (20-min cadence), all 4 CCDs, 16 bands x 8
rows per CCD, the 25th percentile per 64-column block, the passage orbit plus the other orbit as control, Legendre
degree 3 by default, and K fixed blind on controls. Changes made after reading pixels but **before any on-track
amplitude of the primary pipeline was printed**:

- Event selection (coded at 00:05:55 UTC, session record; no log entry): the pre-registration named every camera
  with the TESS-centric L point "on silicon (tess-point)". The code uses the hours when it is within 12 degrees of a
  camera boresight. This circle leaves out passages through the corners of the 24 x 24 degree field (12 to 17
  degrees from the centre). On the same 20-minute samples, tess-point places L4 or L5 on silicon in 5 passages that
  the circle left out entirely: S73 L4, S80 L5, S83 L5, S85 L5 and S106 L4 (1.3 to 13 hours each). It also left out
  4 camera-events of the 29 analysed passages (S60 L4 camera 1, S72 L4 camera 2, S82 L4 camera 2, S91 L4 camera 3;
  2.3 to 15 hours each) and 263 hours on silicon beyond 12 degrees in the 44 analysed camera-events (which have 973
  hours within 12 degrees). None of these data were analysed (`code/kordylewski/corner_passages.py`,
  `data/derived/corner_passages.csv`; geometry only, added on 2026-12-02). The other way round, tess-point places the
  L point itself off silicon in 79 of the 973 analysed hours (in 40 of the 44 camera-events, up to 8.7 hours each).
  Then the L point is in the gaps between the four CCDs of the camera, or just outside a CCD edge. These hours were
  analysed, because the fit uses the sky blocks on the CCDs around the L point. (In `corner_passages.csv` these hours
  are `hours_within12` minus (`hours_on_silicon` minus `hours_silicon_beyond12`).) The change came after the first pixel
  reads (the read test and the start of the sector 58 camera 3 extraction) but before any fit; the visibility table
  was written at 00:15 UTC (file time).
- Outlier clipping (no log entry): the pre-registration named "> 8 robust sigma from the per-block nuisance fit
  (iteratively)". The code clips points more than 8 sigma from a 3 x 3 spatial median, and gives zero weight to
  cadences with DQUALITY bits 1, 2, 4, 8, 32, 128 or 1024.
- 2026-11-22 00:27 UTC (log label 00:30; addendum): 1-h cadence (every 18th FFI), 8 bands x 16 rows per CCD,
  Legendre degree 3 (degrees 2 and 5 gave 2-4x larger rotated-track scatter on the sector 58 controls), candidate
  models deg3_K0, deg3_K4, deg3_K8; model choice rule: per size, the model with the smallest joint calibrated null
  sigma among models with median injection slope >= 0.8; if no model qualified, the size was to be reported as
  limit-only with deg3_K0. deg3_K4 qualified for s40k with a median slope of 0.806. With the fallback, the s40k limit
  would have been 0.137 S10 instead of 0.089.
- 00:32 UTC (log label 00:35): null widths changed from standard deviations to the RMS about zero (conservative),
  and a joint empirical null added (each null-track label combined across events with the same weights; 41 values).
- Rotated-track nulls: the pre-registration named rotations of 20, 40, ..., 340 degrees. The code uses 13
  rotations of 60 to 300 degrees (20-degree steps) and 7 mirrored copies at 60 to 300 degrees (40-degree steps).
  This set is first recorded in the 00:32 UTC entry ("13 rotations, 7 mirrors"). The change itself has no separate
  log entry.
- 00:57 UTC (log label 00:55): template-only validity cuts added, applied identically to true and null tracks
  (f_keep = template power that survives the nuisance projection >= 1e-2; >= 20 usable block-hours with T > 0.5);
  event usable if the true track is valid, >= 8 valid nulls, injection slope in [0.5, 1.5] and >= 30% of block-hours
  unmasked (detection still needs 0.8-1.2).
- 01:11:48 UTC (log label 01:12): final calibration: each null amplitude divided by its own formal error;
  k = max(RMS_rot(z), RMS_swap(z), 1). Pooled null z after this (all usable events): deg3_K4 n = 1906, std 0.85, max
  |z| 2.8; deg3_K8 n = 1692, std 0.88, one value at -5.8; deg3_K0 n = 2285, std 0.87, max |z| 2.8 (reproduced by
  `aggregate.py controls`).
- 01:11:48 UTC (same entry), frozen from controls only (`controls_model_ranking_final.csv`): s10k -> deg3_K8 (joint
  null sigma 0.0134 S10, median slope 0.93); s20k -> deg3_K4 (0.0203, 0.89); s40k -> deg3_K4 (0.0453, 0.81). deg3_K0
  is the no-SVD cross-check for every size.
- Unblinded: the first on-track amplitudes were printed at 2026-11-22 01:11:52 UTC (log label 01:12). `aggregate.py`
  was then edited twice (01:13:13 and 01:13:48 UTC: an option for the displaced-cloud runs and four extra output
  columns), and the tables were written again at 01:13:49-53 UTC. The joint values printed at 01:11:52 are the same
  as in the shipped tables.

## 4. Results

### 4.1 Decisive test

**Kill criterion (a) fails: with the error model fixed before unblinding, no passage reaches z >= 3 for any cloud
size or any nuisance model.** The result is a null, not a detection. The maximum passage z is 2.38 (s10k), 1.28
(s20k) and 0.96 (s40k) for the frozen models, and 2.26, 1.83 and 1.68 for the no-SVD model deg3_K0. The chi2 of the
passage amplitudes about zero is 15.9/17, 7.6/14 and 1.6/8. The first two are consistent with noise. The s40k value
is unusually low (P about 0.01), so the centred s40k errors are probably about 2x too large (conservative). The
displaced s40k runs give 42.8/21 (errors too small; section 4.2). So the error model for 14-degree clouds is
unstable.

The decision does not depend on the null statistic. With the literally pre-registered null width (the robust
standard deviation of the rotated-track amplitudes, 1.4826 x MAD), the null tracks themselves reach |z| >= 3 in 9-22%
of cases for the frozen models (up to 46% for deg3_K0 at s40k), so that statistic is not calibrated. Under it, one
passage per size reaches z >= 3 for the frozen s20k and s40k models (S72 L5 at z 3.3 and 6.9), and deg3_K0 gives two
passages at s10k (S60 L4 3.5, S72 L5 4.1) and four at s40k. So criterion (a) would be met for the cross-check model
deg3_K0 under that statistic. Criterion (b) fails in every case: the largest joint z is 3.7, below 5.2. The rotated
nulls are offset from the true track in some events: the on-track amplitude lies above all rotated nulls in 8 of 49
deg3_K4, 4 of 47 deg3_K8 and 11 of 57 deg3_K0 usable camera-events, against about 2-3 expected by chance. Centring
the joint estimate on the mean of the joint nulls changes the frozen joint limits by at most 6.4% (s40k 0.089 ->
0.095).
(Literal null: `code/check_kordylewski/literal_null.py`; rank counts: rows with ok = True and rank_rot = 0 in
`primary/unblind_*_events.csv`; centred limits: `joint_null_vals` in `primary/unblind_*_summary.json`, no shipped
script (section 7); the 07:10 UTC review (section 13) reports the same passages.)

L4 or L5 crossed a camera (within 12 degrees of its boresight) in 29 passages; 5 more passages crossed only the
corners of a camera field and were not analysed (section 3.4). After the validity cuts, 21 camera-events in 17
passages (s10k), 17 in 14 (s20k) and 10 in 8 (s40k) are usable. The 12 passages that are not usable for any size are
S57 L4, S59 L5, S60 L5, S67 L4, S68 L4, S69 L4, S69 L5, S72 L4, S86 L4, S91 L5, S96 L4 and S97 L5 (section 9). The
usable passages span 2022-09 to 2025-07, mean TESS-L distances of 129,000 to 407,000 km and phase angles of 13 to 107
degrees.

Joint 95% upper limits on the peak surface brightness (S10) of a Gaussian cloud centred on L4/L5. The rows "L4 and
L5" assume the same brightness at both points; the rows "L4 only" and "L5 only" use only the passages of one point.
"Check errors" inflates each camera-event that the check re-analysed by the check's time-shift factor, using only
the check runs that pass the check's own usability cuts (see below). "Larger" is the larger of the primary and check
limits; "with allowance" multiplies it by 1.25 (a calibration allowance of about 1 sigma, see below).
All numbers are in `data/derived/subset_limits.csv`.

| cloud sigma (FWHM from Earth) | points | model | passages (camera-events) | joint A +- formal sigma (primary) | joint-null RMS | 95% UL, primary | 95% UL, check errors | with allowance (x 1.25 the larger) | no-SVD model UL |
|---|---|---|---|---|---|---|---|---|---|
| 10,000 km (3.5 deg) | L4 and L5 | deg3_K8 | 17 (21) | +0.023 +- 0.013 | 0.009 | 0.045 | **0.056** | **0.070** | 0.097 |
| 20,000 km (7 deg) | L4 and L5 | deg3_K4 | 14 (17) | +0.018 +- 0.020 | 0.013 | 0.051 | **0.075** | **0.093** | 0.094 |
| 40,000 km (14 deg) | L4 and L5 | deg3_K4 | 8 (10) | +0.015 +- 0.045 | 0.019 | 0.089 | **0.114** | **0.143** | 0.137 |
| 10,000 km | L4 only | deg3_K8 | 10 (12) | +0.035 +- 0.016 | 0.012 | 0.061 | 0.062 | 0.077 | |
| 20,000 km | L4 only | deg3_K4 | 8 (9) | +0.030 +- 0.030 | 0.016 | 0.079 | 0.078 | 0.099 | |
| 40,000 km | L4 only | deg3_K4 | 3 (4) | +0.024 +- 0.060 | 0.022 | 0.123 | 0.123 | 0.154 | |
| 10,000 km | L5 only | deg3_K8 | 7 (9) | -0.008 +- 0.026 | 0.026 | 0.043 | 0.080 | 0.100 | |
| 20,000 km | L5 only | deg3_K4 | 6 (8) | +0.008 +- 0.028 | 0.023 | 0.054 | 0.136 | 0.170 | |
| 40,000 km | L5 only | deg3_K4 | 5 (6) | +0.002 +- 0.069 | 0.039 | 0.116 | 0.215 | 0.269 | |

The internal check (section 6) found that time-shifted nulls scatter more than the rotated nulls in some cameras.
Its script `impact.py` inflates the error of each re-analysed camera-event by the ratio of the two, and gives 0.040,
0.074 and 0.117 S10. That script uses every check run, including runs that fail the check's own injection cut. The
s10k value 0.040 is lower than the primary 0.045 only because it down-weights S60 L4 camera 2 by a factor 2.29 from
such a run (injection slope 0.47). With only the check runs that pass the check's cuts, the limits are 0.056, 0.075
and 0.114 S10 (joint A +0.031 +- 0.015, +0.031 +- 0.027 and +0.028 +- 0.052 S10), still with no passage at z >= 3.
This document uses these values and calls them "check errors". The same rule lowers some subset limits. Near
opposition at 40,000 km the limit falls from 0.40 to 0.31 S10, and for a cloud at L4 alone there from 0.86 to 0.38
S10, because the check's S93 L4 run (injection slope 0.38) fails its cuts and is dropped. Both columns
(`UL95_tshift_all`, `UL95_tshift_usable`) are in `subset_limits.csv`. The calibration allowance covers the zero point
(+-15%) and the lower injection efficiency at 0.1 S10: in the four linearity tests (section 5) the recovery at 0.1
S10 is 0.83-1.04 times the recovery at 1 S10. Combined in quadrature this is about 23%, so the 25% allowance is about
1 sigma, not a 95% bound; at 1.645 sigma the factor would be about 1.4.

For a cloud at one point only, the limits are up to 1.9 times weaker than the joint limits (L5, s20k and s40k). The
point-specific comparisons in section 4.4 use these per-point limits.

Phase-angle subsets (frozen models, both points; 95% UL in S10; same definition as the joint limits, including the
joint-null term):

| cloud sigma | phase subset | passages | A +- sigma (primary errors) | UL, primary | UL, check errors | with allowance |
|---|---|---|---|---|---|---|
| 10,000 km | < 30 deg (13-27 deg) | 8 | -0.006 +- 0.053 | 0.087 | **0.114** | **0.143** |
| 10,000 km | >= 30 deg (35-107 deg) | 9 | +0.025 +- 0.014 | 0.048 | 0.061 | 0.077 |
| 10,000 km | ELTE range (S58 L4, S59 L4: 70-72 deg) | 2 | -0.23 +- 0.22 | 0.357 | 0.616 | 0.769 |
| 20,000 km | < 30 deg (13-26 deg) | 6 | +0.20 +- 0.22 | 0.564 | **0.645** | **0.806** |
| 20,000 km | >= 30 deg (32-107 deg) | 8 | +0.017 +- 0.020 | 0.050 | 0.073 | 0.091 |
| 20,000 km | ELTE range (S58 L4, S59 L4: 70-72 deg) | 2 | -0.11 +- 0.50 | 0.821 | 0.821 | 1.027 |
| 40,000 km | < 30 deg (13-26 deg) | 4 | -0.003 +- 0.16 | 0.312 | **0.312** | **0.390** |
| 40,000 km | >= 30 deg (32-107 deg) | 4 | +0.016 +- 0.047 | 0.094 | 0.124 | 0.155 |

The phase >= 30 deg subsets are dominated by 35, 55 and 107 degrees. This document quotes the near-opposition limits
with the check errors (0.11 / 0.64 / 0.31 S10) and with the allowance (0.14 / 0.81 / 0.39 S10) for 10,000 / 20,000 /
40,000 km clouds. The primary-error values (0.09 / 0.56 / 0.31 S10) are always labelled as such. The ELTE phase angles
of 2017 to 2023 are 67-83 deg in our computation (72-87 deg in the papers; section 2). Only two passages match them:
S58 L4 (72 deg) and S59 L4 (70 deg). No usable passage
matches the 2024 L4 observations of the 2026 paper (101-128 deg). Combined, they give 95% limits of 0.36
S10 (s10k) and 0.82 S10 (s20k) with primary errors, and 0.77 and 1.03 S10 with the allowance; no s40k event is usable
there. For one point near opposition the limits are 0.16 / 0.92 / 0.38 S10 at L4 and 0.16 / 0.77 / 0.49 S10 at L5
(check errors; 0.21 / 1.15 / 0.47 and 0.20 / 0.97 / 0.61 with the allowance).

The joint limits are dominated by three quiet passages: S60 L4 (2022-12-30 to 2023-01-02), S72 L5 (2023-12-04 to
12-07) and S92 L5 (2025-05-22 to 05-23). For a persistent cloud that is correct. For a cloud that may come and go,
use the per-passage limits (frozen models; A +- sigma (95% UL) in S10; dates, distance and phase of the s10k
passage):

| passage | UTC dates | cameras | TESS-L distance (km) | phase angle (deg) | sigma 10,000 km | sigma 20,000 km | sigma 40,000 km |
|---|---|---|---|---|---|---|---|
| S56 L4 | 2022-09-09 to 2022-09-11 | 1 | 278,221 | 21 | +0.198 ± 0.427 (< 0.90) | +0.169 ± 0.624 (< 1.20) | – |
| S58 L4 | 2022-11-02 to 2022-11-07 | 3 | 200,088 | 72 | -0.032 ± 0.238 (< 0.39) | +0.173 ± 0.532 (< 1.05) | – |
| S59 L4 | 2022-11-30 to 2022-12-04 | 3 | 206,398 | 70 | -1.218 ± 0.529 (< 0.87) | -2.196 ± 1.448 (< 2.38) | – |
| S60 L4 | 2022-12-30 to 2023-01-02 | 3,2 | 128,743 | 55 | +0.039 ± 0.016 (< 0.066) | +0.028 ± 0.030 (< 0.078) | +0.025 ± 0.063 (< 0.128) |
| S70 L5 | 2023-10-03 to 2023-10-05 | 3 | 406,878 | 26 | -0.502 ± 0.857 (< 1.41) | +0.050 ± 1.212 (< 2.04) | -0.002 ± 0.240 (< 0.40) |
| S71 L4 | 2023-10-16 to 2023-10-28 | 1,2 | 261,615 | 21 | -0.001 ± 0.068 (< 0.113) | +0.075 ± 0.224 (< 0.44) | +0.058 ± 0.515 (< 0.91) |
| S72 L5 | 2023-12-04 to 2023-12-07 | 1,2 | 219,951 | 35 | +0.016 ± 0.037 (< 0.076) | +0.070 ± 0.055 (< 0.160) | +0.160 ± 0.166 (< 0.43) |
| S73 L5 | 2023-12-30 to 2023-12-31 | 1 | 155,297 | 27 | -0.081 ± 0.100 (< 0.164) | – | – |
| S82 L4 | 2024-08-14 to 2024-08-19 | 3 | 254,112 | 57 | -0.089 ± 0.266 (< 0.44) | -0.708 ± 0.685 (< 1.13) | – |
| S83 L4 | 2024-09-15 to 2024-09-16 | 1 | 248,962 | 16 | -0.008 ± 0.207 (< 0.34) | +0.361 ± 0.389 (< 1.00) | – |
| S84 L5 | 2024-10-17 to 2024-10-21 | 2,3 | 268,503 | 55 | -0.140 ± 0.417 (< 0.69) | -0.008 ± 1.048 (< 1.72) | – |
| S91 L4 | 2025-04-11 to 2025-04-13 | 4 | 159,378 | 52 | -0.029 ± 0.118 (< 0.194) | – | – |
| S92 L4 | 2025-05-09 to 2025-05-11 | 1 | 160,085 | 43 | +0.090 ± 0.328 (< 0.63) | – | – |
| S92 L5 | 2025-05-22 to 2025-05-23 | 4 | 329,469 | 107 | -0.025 ± 0.039 (< 0.065) | -0.014 ± 0.032 (< 0.053) | -0.032 ± 0.081 (< 0.133) |
| S93 L4 | 2025-06-03 to 2025-06-15 | 1 | 207,373 | 19 | +0.473 ± 0.324 (< 1.01) | +0.178 ± 0.364 (< 0.78) | +0.014 ± 0.222 (< 0.38) |
| S93 L5 | 2025-06-17 to 2025-06-29 | 1 | 337,176 | 13 | +0.233 ± 0.513 (< 1.08) | +0.023 ± 0.514 (< 0.87) | -0.054 ± 0.564 (< 0.93) |
| S94 L5 | 2025-07-13 to 2025-07-14 | 1 | 312,421 | 19 | +0.628 ± 0.927 (< 2.15) | -1.557 ± 3.620 (< 5.96) | -1.828 ± 2.995 (< 4.93) |

At s20k, 13 of 14 passages have UL95 < 2.4 S10. These per-passage values use the primary errors; the check showed
that single cameras can move by 2-3x under time-shifted nulls (section 6). They also bound how often a bright cloud
can be present (our estimate). Even with single-camera errors 3 times larger, every s10k per-passage limit stays below
10 S10 (worst: S94 L5, 0.63 + 1.645 x 3 x 0.93 = 5.2 S10). If a 10,000 km cloud of 10 S10 or more were present at
each passage independently with probability f, no such cloud on 17 passages gives f < 16% (95%). At L4 alone (10
passages) f < 26%; at L5 alone (7 passages) f < 35%.

![TESS 95% upper limits against published limits and claims](files/figures/fig1_limits.png)

### 4.2 Clouds displaced from the equilateral points (secondary test)

Roach (1975) and the ELTE papers describe clouds whose position wanders or is offset from L4/L5. The same pipeline
and the frozen models were run for clouds displaced by +-10 degrees along the lunar orbit (about +-67,000 km): 88
more runs on the same 44 camera-events. No displaced-cloud passage reaches z >= +3 (31/30/21 passages for
s10k/s20k/s40k with deg3_K4). Two passages fall below z = -3: S60 L4+10 camera 3 at s40k (deg3_K4, z = -5.7, an
over-subtraction artefact) and S94 L5+10 at s20k (deg3_K8, z = -3.0). For s40k (deg3_K4) chi2/dof = 42.8/21, so
the error model for 14-degree clouds is too small by about 1.4x there. The limits below are inflated by the
sqrt(chi2/dof) of each variant where that exceeds 1 (L4+10: 10.9/9 at s10k and 35.7/4 at s40k). They use the
primary errors only; the check's time-shift inflation (section 6) is not applied. Only displacements of 0 and +-10
degrees along the lunar orbit were run (section 7).

| variant | 10,000 km | 20,000 km | 40,000 km |
|---|---|---|---|
| L4 + 10 deg | 0.047 | 0.056 | 0.23 |
| L4 - 10 deg | 0.067 | 0.16 | 0.40 |
| L5 + 10 deg | 0.055 | 0.061 | 0.11 |
| L5 - 10 deg | 0.046 | 0.043 | 0.23 |

(95% UL in S10; deg3_K8 for s10k, deg3_K4 otherwise; `offset_variant_limits.csv`, written by
`code/kordylewski/limit_tables.py`.)

### 4.3 A sub-threshold positive offset (not a detection)

The joint on-track amplitude is positive in every model (+0.015 to +0.056 S10). For the frozen s10k model
(deg3_K8) it lies above all 41 joint-null values (empirical z 2.49; p < 1/42, not corrected for trials; models and
sizes are strongly correlated). One camera of one passage carries it: S60 L4 camera 2 (camera window
2022-12-31 15:38 to 2023-01-02 09:38 UTC; mean TESS-L4 distance 118,000 km;
+0.050 +- 0.017 S10, z 2.88, injection slope 0.69, which fails the 0.8 detection requirement). The other camera of
the same passage gives -0.050 +- 0.049 S10. Without the S60 L4 passage the s10k joint amplitude is
-0.008 +- 0.023 S10. On disjoint frames the internal check could not test this excess: its E1 estimator gives
+0.001 +- 0.13 S10 (an error 8 times the primary's), and its E2 run for this camera fails the check's injection cut
(slope 0.47). With the check errors (usable runs only) the joint s10k amplitude is +0.031 +- 0.015 S10 (z 2.0). The
check's E2 estimator also keeps a positive offset of the true track relative to its own nulls (section 6). We treat
the excess as noise or residual scattered light, zodiacal light or gegenschein in one camera, but the data do not
exclude a faint signal at the 0.03 S10 level.

### 4.4 Comparison with published values

The joint limits assume equal brightness at L4 and L5. Each published value refers to one point or to both, so the
comparisons below use the matching limits. "Check errors" and "allowance" are as in section 4.1.

- **Takahashi et al. 2002 (< 1.5 S10, L4, ground CCD, 1999).** This is the best earlier published photometric limit.
  The abstract does not state the cloud size or the confidence level of the 1.5 S10 limit. The joint TESS limits are
  13 to 33 times lower (primary: 17-33x; check errors: 13-27x), and 10 to 21 times lower with the allowance. For a
  cloud at L4 alone they are 10 to 19 times lower with the allowance (12 to 24 times with the check errors). The 1999
  data were taken near opposition. At matched geometry
  (TESS phase < 30 deg) the joint margin is only 2 to 10 times with the allowance (0.14 / 0.81 / 0.39 S10), and 2 to
  13 times with the check errors (0.11 / 0.64 / 0.31 S10). For a cloud at L4 alone near opposition it is 1.3 to 7
  times with the allowance (0.21 / 1.15 / 0.47 S10), and 1.6 to 9 times with the check errors (0.16 / 0.92 / 0.38
  S10). For 20,000 km clouds at L4 near opposition the margin is only 1.3 times with the allowance (1.6 with the
  check errors, 2 with the primary errors).
- **Schlosser et al. 1975 (< 3 S10, L4).** For a 20,000 km cloud at L4 alone the TESS limit is 0.079 S10 (0.099 with
  the allowance): about 38 times lower (30 times with the allowance). The match to 20,000 km rests on the "7-deg
  cloud" in the pre-registration, which is not in the Schlosser abstract (unverified). Over all three sizes at L4 the
  margin is about 19 to 39 times with the allowance (24 to 49 times with the larger limits).
- **Roach 1975 (claimed 20 S10 at L4 and L5, about 6 degrees).** Roach saw the clouds "in the anti-Sun line of
  sight", so the fair comparison uses the near-opposition limits. For a cloud of Roach's size (sigma 20,000 km, 7
  degrees FWHM) at both points these are 0.64 S10 (check errors; 0.56 S10 with the primary errors) and 0.81 S10 (with
  the allowance): 25 times below 20 S10 with the allowance (31 times with the check errors, 35 times with the
  primary errors). For a cloud at one point only they are 0.92 S10 at L4 and 0.77 S10 at
  L5 (1.15 and 0.97 with the allowance): 17 to 21 times below 20 S10 with the allowance (22 to 26 times with the
  check errors). Over the three sizes the joint near-opposition
  limits with the allowance (0.14 to 0.81 S10) are 25 to 140 times below 20 S10 (up to 175 times with the check
  errors). Over all phases the joint 20,000 km limits (0.051-0.075
  S10) are about 215 times lower with the allowance (270 times with the check errors, 390 times with the primary
  errors). A 20 S10 cloud present during the passages would
  give at least about 3 to 5.5 sigma in every usable passage: the worst passage (S94 L5, s20k) gives 5.5 sigma with
  linear recovery and about 2.9 sigma if the 52% recovery at 20 S10 seen in S58 camera 3 (section 5) applied there. It
  would give at least 21 sigma in all 17 s10k passages and more than 20 sigma in 10 of 14 s20k and 7 of 8 s40k
  passages, so it would pass the two-passage detection rule easily.
- **Mercer et al. 1979 (claimed about 73 S10, 16 x 12 degrees, L4).** This extent is close to the 40,000 km template.
  It is also at the edge of the "wider than about 14-20 degrees" limitation (section 7). The phase angle for an
  observer on the Moon was about 41 degrees (our computation). If the 73 S10 is an excess (the abstract does not say),
  the TESS limit for a cloud at L4 alone at phase >= 30 deg (0.128 S10 with both error sets, from S60 L4 and S71 L4
  only) is about 570 times lower, and about 460 times lower with the allowance (0.160 S10), for a persistent cloud
  centred on L4. The s40k error model is unstable (chi2 1.6/8 centred, 42.8/21 displaced; section 4.1), so this margin
  is approximate.
- **Kordylewski 1961 (L5, tens of S10, value not verified).** Tens of S10 (plotted as 10-100 S10 in Figure 1) is at
  least 37 times above the L5-only limits (0.04-0.22 S10; 0.10-0.27 with the allowance), and at least about 10 times
  above the L5-only near-opposition limits (0.16-0.77 S10; up to 0.97 with the allowance), for a cloud present during
  the passages. The value and the observing geometry are not verified.
- **ELTE polarization claims.** No ELTE cloud brightness was found in the texts we read (section 2). So we compare
  with
  our implied minima (section 2). At L5 they are >= 10 S10 (2024 paper) and >= 19 S10 (2019 paper). At L4 the
  minimum from the 2026 paper is 2 to 7 S10. For L5 (the 2019 and 2024 papers), the L5-only TESS limits at phase >=
  30 degrees are 0.11, 0.14 and 0.26 S10 with the check errors. With the primary errors they are 0.04, 0.05 and 0.12
  S10; with the allowance, 0.13 to 0.32 S10. The ELTE papers describe clouds at least 15 x 15
  degrees (2024) and about 20 x 20 degrees (2026) across, so only the 20,000 and 40,000 km templates match them. For
  these, the limits are 39 to 73 times below 10 S10 (31 to 58 times with the allowance); for 40,000 km alone, 39
  times (31 times). Clouds wider than about 14-20 degrees FWHM are not constrained (section 7), so a cloud of the
  reported size is excluded only if its brightness profile is no wider than our 40,000 km template. For the 2019
  value of 19 S10 these factors are about 1.9 times larger, and for the 7 S10 from the lower cluster edge of the 2024
  paper (section 2) 0.7 times as large. These bins are dominated by 35, 55 and 107 degrees, so
  this comparison assumes that the cloud brightness changes little between 30 and 107 degrees. For L5 there is no
  direct limit at the ELTE phase angles (73-87 deg in the papers, 67-83 deg in our computation). For L4 (the 2026
  paper) the observations were at 101-128
  degrees, beyond every usable TESS L4 passage (16-72 degrees). The nearest L4-only limits, at phase >= 30 degrees
  (32-72 degrees), are 0.064, 0.076 and 0.128 S10 with the check errors (0.08 to 0.16 with the allowance). For the
  20,000 and 40,000 km templates the 2026 minimum of 2 to 7 S10 is 16 to 92 times above them (13 to 74 times with
  the allowance); for 40,000 km alone, 16 to 55 times (13 to 44 times). This assumes that the
  cloud is not much fainter at 101-128 degrees than at 32-72 degrees. For the 2022 L4 observation (2023 paper, not
  read) we have no implied minimum. The 2017-2023 ELTE phase angles are 67-83 deg in our computation (72-87 deg in
  the papers). There, only S58 L4 and S59 L4 give a direct limit (L4 only): 0.36 S10
  (s10k) and 0.82 S10 (s20k) with primary errors (0.77 and 1.03 S10 with the allowance). For dp = 1% and
  I_sky = 200 S10 the minimum is 2 S10: still about 6 times (L5) and 13 times (L4) above the phase >= 30 deg limits
  with the allowance, but only about 2 times above the phase-matched L4 limit for 20,000 km clouds.
  TESS did not see the TESS-centric L point on the two ELTE dates given in the 2023 abstract (2021-10-31, 2022-07-03;
  `data/derived/elte_dates_visibility.csv`, `code/kordylewski/elte_dates.py`; geometry only). From two days before to
  two days after 2021-10-31 (sector 44), the TESS-centric L5 was 57 to 71 degrees from the nearest camera boresight.
  From two days before to two days after 2022-07-03 (sector 53), the TESS-centric L4 was 46 to 61 degrees from it,
  with TESS 624,000 to 656,000 km from L4. Neither was on silicon (tess-point). In sector 44 the geocentric L5
  direction (the field that a ground observer points at) was on TESS cameras 2 to 4 for 84 of these 97 hours, so TESS
  images of that sky field exist. No L5 camera-event fell in the 2023 Namibia campaign (2023 Jul 18 to Aug 15; the
  only camera-event in that time, S67 L4 on 2023-07-27, was not usable). The 2024 and 2026 papers give the other
  dates: 2023 Aug 12 (L5, 2024 paper; sector 68) and 2024 Jul 5-7 (L4, 2026 paper; sector 80). On these dates the
  TESS-centric L
  point was neither on silicon nor within 12 degrees of a boresight. (`corner_passages.csv` has no S68 L5 row and no
  S80 L4 row.)
  The 2019 observations (2017 Aug 17-19) came before the TESS launch in 2018. So the TESS result does not test the
  ELTE detections directly. Every per-passage UL (primary errors) is below 6 S10, so a centred cloud of the tested sizes
  with >= 10 S10 is excluded at 95% (primary errors) on each TESS passage date. One caveat: the S94 L5 limit at s20k
  (UL 5.96, sigma 3.62 S10) can pass 10 S10 if its error grows by 1.7 times or more (single cameras moved by 2-3x
  under time-shifted nulls, section 6); the S94 L5 limit at s40k (UL 4.93, sigma 3.00) passes 10 S10 at just over 2x.
  The s10k worst case (S94 L5, UL 2.15, sigma 0.93) stays below 10 S10 even at 3x. A persistent cloud at L5 with the
  implied minimum of 10 S10 is excluded by about 39 to 73 times (31 to 58 times with the allowance) at phase >= 30
  degrees. A persistent cloud at L4 with 2 to 7 S10 is excluded by about 16 to 92 times (13 to 74 times with the
  allowance) at phase angles of 32-72 degrees (20,000-40,000 km templates; the
  reported 15-20 degree extents are at the edge of what we can constrain, section 7). This is not the phase range of
  the 2026 observations. The polarization route does not remove the need for intensity.

**Optical depth and mass (order of magnitude, our arithmetic).** For an optically thin cloud,
I / B_sun = Omega_sun x tau x w x p / (4 pi), so tau x w x p is about 8e-11 per S10 (Omega_sun = 6.80e-5 sr;
1 S10 = 4.3-4.5e-16 B_sun depending on the adopted solar V magnitude). With
w x p = 0.1 (albedo times phase function, zodiacal-dust-like), the joint s20k limit of 0.075 S10 (check errors) gives
a central geometric optical depth tau_0 < 6e-11. The total cross-section 2 pi s^2 tau_0 is then < 1.5e5 m^2, which is
< 5 t of grains of 10-micrometre radius or < 50 t of 100-micrometre grains (density 2500 kg/m^3). For a cloud at L5
alone (0.136 S10) these numbers are 1.8 times larger. The albedo and phase function are unknown, so these numbers
scale with 0.1 / (w x p).

### 4.5 Novelty, stated with care

As far as the published abstracts show (ADS, OpenAlex and arXiv metadata, searched up to 2026-12-02; Zenodo was not
searched directly, and the Zenodo records that OpenAlex lists are theory or numerology papers without data):

- The joint limits are the deepest published surface-brightness limits on Kordylewski clouds. The earlier best is
  Takahashi et al. 2002 (1.5 S10 at L4). At matched near-opposition geometry the gain is smaller (with the
  allowance, 2 to 10 times jointly and 1.3 to 7 times for a cloud at L4 alone).
- This is the first multi-epoch, multi-vantage search with templates computed for the position of the observing
  spacecraft, and the first surface-brightness upper limit from beyond low Earth orbit. It is not the first view of
  L4 from far outside low Earth orbit: Mercer et al. (1979) report a single Apollo 15 exposure from lunar orbit,
  probably pointed at L4 as seen from the Moon.
- No other TESS search was found. No other multi-epoch imaging search from beyond low Earth orbit was found either.
  The earlier space-based work is OSO-6 photometry and the Skylab coronagraph from low Earth orbit, plus one Apollo
  15 exposure from lunar orbit. No new work since 2026-11-21 was found. Indexes lag by days to weeks, so a very
  recent paper could be missing.

## 5. Controls

Figure 2 summarizes the kill criterion, the null tests and the injections.

- **Rotated and mirrored tracks (null).** 13 rotations (60 to 300 degrees) and 7 mirrored-and-rotated copies of the
  true track about the camera boresight: same times, other pixels. After the final calibration the pooled null z has
  std 0.85-0.88 (n = 1692-1906); only one value has |z| > 3 (deg3_K8, -5.8). So the error model is adequate on
  average. The per-event inflation factor k (null RMS over formal error) is 2.6-15 (s10k), 3.5-31 (s20k) and 1.7-50
  (s40k) in the usable events: systematics, not photon noise, set the errors.
- **Orbit swap.** The same templates at the same orbital phase in the other orbit of the sector (same pointing, L
  point elsewhere); used in k when the other orbit holds less than 20% of the template weight.
- **Joint null.** Each null-track label combined across events with the on-track weights: 41 joint null values per
  size (Figure 2b).
- **Injection.** A 1-S10 cloud of each size added to the real data, whole pipeline rerun (including outlier clipping
  and SVD). Median slopes in the usable events: 0.93 (s10k, deg3_K8), 0.89 (s20k, deg3_K4), 0.81 (s40k, deg3_K4);
  ranges 0.50-1.12. Amplitudes are divided by the slope.
- **Linearity (post-unblinding, labelled as such).** deg3_K4, whole pipeline rerun per injection, recovered/injected
  S10: S58 camera 3 s10k 0.1 -> 0.09, 1 -> 0.96, 3 -> 2.80, 20 -> 17.1; s20k 0.08, 0.82, 2.35, 10.4. S60 camera 2 s10k
  0.07, 0.67, 1.91, 16.8; s20k 0.06, 0.72, 2.45, 17.5. The deg3_K0 model recovers 0.82-1.00 at every amplitude. At
  20 S10 the s20k recovery in S58 camera 3 drops to 52% (the cause was not investigated), but the recovered signal
  is still far above the errors. These numbers are in `data/derived/injection_linearity.csv`
  (recorded in the analysis log with two significant digits at 0.1 S10, so the faint-end ratios carry about 10%
  rounding error; the script for this test was not kept). The worst faint-end ratio (0.83, S60 camera 2 at s20k) is in
  a camera that dominates the s20k joint limit.
- **Parallax discriminant.** The geocentric-direction template (a cloud where Earth sees L4/L5) was on silicon in 10
  of 21 usable s10k camera-events. The normalised overlap between the geocentric and the TESS-centric templates is at
  most 0.15 (s10k), 0.34 (s20k) and 0.58 (s40k), so the two hypotheses give nearly orthogonal signals for the smaller
  clouds. Criterion (e) was not needed, because criterion (a) already failed.
- **Parallax size.** Per passage, the median angle between the TESS-centric and the geocentric direction is 9 to 71
  degrees. This range covers all cameras of the used passages, including cameras that are not usable. In the usable
  s10k camera-events the angle is 6.3 to 71 degrees. The smallest single value in the used passages, 3.6 degrees (S71
  L4 camera 4), is from a camera-event that is not usable. The three dominant passages: S60 L4 42 and 59 degrees
  (cameras 2 and 3); S72 L5 13 degrees (passage median; 6 and 19 degrees in the two used cameras); S92 L5 23 degrees
  (passage median over cameras 1 and 4; 40 degrees in the used camera 4). For a 10,000 km cloud the offset is at least
  about 2 cloud sigmas in every usable camera-event (smallest 1.98, S91 L4 camera 4); for 20,000 km at least 1.1; for
  40,000 km it falls to 0.55 in one camera-event (S72 L5 camera 1). See Figure 3.

![Kill criterion, null tracks and injection recovery](files/figures/fig2_tests.png)

![Parallax: TESS-centric and geocentric directions of L4/L5](files/figures/fig3_parallax.png)

## 6. Internal adversarial check

After the unblinding, a second agent run of the same model in the same project tried to refute the result. It used
its own code (`files/code/check_kordylewski/`), its own pixel reader on **disjoint frames**, and its own
pre-registration. That was written at **2026-11-22 01:42 UTC** (session record; labelled 01:45 UTC in the check's
log). This is before the check's first FFI read at 01:43:53 UTC and before it ran any estimator. Its geometry
comparison for R1 ran at 01:42:30-01:42:55 UTC, after the entry. These times come from the project's local records
and are not externally certified. A verbatim copy is in `files/prereg/check_prereg.md`. This is an internal
adversarial check, not an independent replication: the same model ran both analyses in the same project, and the
checker had already seen the primary's unblinded per-event tables when it wrote that pre-registration (the
pre-registration says so). Its refutation criteria, quoted verbatim:

> REFUTATION criteria (any one makes holds = false):
>  R1 geometry: my TESS-centric L4/L5 direction differs from the claimant's by > 1.0 deg at any checked epoch, or the
>     camera/CCD placement disagrees.
>  R2 detection: with E1 (z calibrated on MY empirical nulls, injection slope 0.5-1.5) >= 2 of my analysed independent
>     passages have z >= 3 for the same size, OR the joint E1 amplitude over my passages has z_emp >= 4.
>  R3 error model: on the along-orbit or time-shifted nulls, the claimant-style estimator (E2) scatters >= 2x more
>     than the rotated-track sigma it is calibrated with, in the passages that dominate the joint limit (then the
>     quoted ULs are overstated by >= 2x and the "deepest limit" numbers fail as stated).
>  R4 units: my 1 S10 conversion differs from 0.87 e-/s/px by > 30%.
>  R5 bookkeeping: the claimant's summary/passage files do not reproduce the quoted n_pass_z3 = 0, chi2 and ULs.

("Claimant" means the primary analysis.) What the check did and found:

- **Geometry (R1: pass).** TESS (-95) and Moon (301) vectors from JPL Horizons in the ICRF frame, no astropy, no
  ecliptic rotation. The TESS-centric L direction agrees with the primary geometry to 0.002-0.013 degrees over six
  passages (2-h steps); the Moon positions differ by up to 41 km (astropy apparent against Horizons geometric),
  which does not matter at sigma >= 10,000 km. tess-point places the tracks on the same cameras.
- **Units (R4: pass).** Re-derived 0.864 e-/s/px per S10 against 0.87.
- **Bookkeeping (R5: pass).** The shipped tables reproduce 0 passages at z >= 3 for all nine model-size
  combinations, the chi2 values and the upper limits.
- **Detection (R2: pass).** Own reader: FFI positions 9, 27, 45, ... (the primary used 0, 18, 36, ...), 16 bands of 6
  rows at rows 56 + 128 k, 30th percentile per block; a sky cut removes unflagged scattered-light episodes (camera
  median up to 2,300 e-/s/px with Earth 36-75 degrees from the boresight). Two estimators: E1, a spatial model
  (per-block constant plus a per-cadence per-CCD offset and a camera-wide quadratic, different from the primary
  model), and E2, a re-implementation of the primary temporal model. 17 camera-events in 14 passages (14 of the 17
  primary s10k passages, including the three dominant ones; 13 are usable with E1). E1: 0 of 13 passages at z >= 3
  for s10k and s20k; joint +0.020 +- 0.078 S10 (UL 0.15) and +0.10 +- 0.10 (UL 0.27); E1 is nearly blind to 14-degree
  clouds (s40k: 4 passages, UL 3.1). E2 (errors from the largest of the rotated, time-shifted, along-orbit and swap
  nulls): 0 of 11, 0 of 9 and 0 of 5 passages at z >= 3; joint +0.036 +- 0.039 (UL 0.10), +0.059 +- 0.046 (UL 0.13),
  +0.028 +- 0.067 (UL 0.14). Two passages differ by more than 2 combined sigma from the primary: S59 L4 s10k
  (primary -1.22 +- 0.53 S10; E1 +0.14 +- 0.24, 2.3 sigma; E2 +0.07 +- 0.22, 2.2 sigma) and S93 L4 s10k (primary
  +0.47 +- 0.32, E1 -0.54 +- 0.36, 2.1 sigma). They differ in opposite directions, and none is significant on its
  own (`passage_comparison.csv`).
- **Error model (R3: the literal test was met in two of the three dominant passages; the check judged R3 by its
  stated consequence, which was not met).** Time-shifted nulls (the same detector track at other times of the orbit)
  scatter more than rotated nulls in many cameras. In S92 L5 camera 4 the E2 time-shifted nulls scatter 3.3, 2.8 and
  2.1 times more than the rotated nulls (s10k, s20k, s40k), and in S72 L5 camera 1 2.0 and 2.1 times (s10k, s20k).
  R3 asked for >= 2x "in the passages that dominate the joint limit". The third dominant passage, S60 L4, has no
  usable E2 run. The check scored R3 by its parenthetical consequence ("quoted ULs overstated by >= 2x"): the joint
  limits change by x0.88, x1.44 and x1.31 with every E2 run, and by x1.24, x1.45 and x1.28 with only the usable runs
  (to 0.056, 0.075 and 0.114 S10), still with no passage at z >= 3. Over the 24 camera-event-sizes with a finite ratio
  that pass the check's cuts, the E2 ratio has a median of 1.47 (>= 2 in 10, < 1 in 9); over all 35 with a finite
  ratio, including unusable runs, the median is 1.08 (>= 2 in 12, < 1 in 16). Along-orbit nulls (clouds at L +-20 to
  120 degrees) agree with the rotated nulls (median ratio 0.78, 7 cases). So the joint limits move by less than 2x,
  but single cameras move by 2-3x.
- **Injection.** E1 slopes 0.60-0.99 (median 0.93 over 35 usable camera-event-sizes); the 0.2-S10 slopes equal the
  1-S10 slopes (linear).
- **A diagnostic flagged in the check's pre-registration (after the primary unblinding, before the check read
  pixels).** Relative to its own rotated nulls, the primary on-track z sits about
  0.5-0.8 null-std high on average (sum of passage z_rel / sqrt(n): deg3_K0 2.9/3.5/2.8, deg3_K4 1.5/2.0/2.4,
  deg3_K8 0.0/1.85/0.8 for s10k/s20k/s40k; usable events). The primary deg3_K4 z_rel correlates with phase angle
  (Spearman rho -0.48 and -0.58 for s10k and s20k; 45 tests, so not significant after trials). With all 13 passages
  the E1 trend vanishes (-0.01 / -0.24 for s10k / s20k). The check's E2, a re-implementation of the primary estimator
  on disjoint frames, keeps it: +1.13 / +2.06 / +1.54 (s10k / s20k / s40k). E1 is 3-10 times less sensitive per
  camera. All six joint amplitudes of the check are positive (E1 +0.020 / +0.10 / +1.3; E2 +0.036 / +0.059 / +0.028
  S10), as are all nine primary ones. None reaches a pre-registered threshold. A positive bias from zodiacal-light or
  gegenschein gradients that follow the L-point geometry is the leading explanation, and the empirical nulls do not
  remove it. A backscattering cloud would also fit.

**Verdict of the check:** the null holds (R3 met literally in single dominant cameras; not met at the joint-limit
level). Corrections that this README applies: the limits with the check errors (0.056 / 0.075 / 0.114 S10, usable
runs only; 0.07 / 0.09 / 0.14 S10 with the calibration allowance); Schlosser et al. 1975 as a smaller margin than
"about 60 times"; parallax offsets of 9-71 degrees (passage medians) instead of 41-73 degrees; Takahashi et al. 2002
as the earlier limit to compare with; and the S60 camera 2 excess as untested by the check.

## 7. Limitations: what this result does NOT exclude

- **L4 and L5 combined.** The joint limits assume the same brightness at L4 and L5. For a cloud at one point only,
  use the per-point limits (section 4.1), which are up to 1.9 times weaker (L5: 0.08 / 0.14 / 0.22 S10 with the check
  errors).
- **Clouds that come and go.** The joint limits assume a persistent cloud: present, with the same brightness, on
  all 14-17 passage dates. A cloud absent on all passage dates is not excluded. The per-passage limits (section 4.1)
  apply to single dates. A 10,000 km cloud of 10 S10 or more that is present at random times is present on fewer than
  about 16% of the dates (95%; 26% at L4 alone, 35% at L5 alone), even with 3 times larger single-camera errors.
- **Passages through the field corners.** Only the hours within 12 degrees of a camera centre were analysed. Five
  passages that crossed only the corners of a camera field (S73 L4, S80 L5, S83 L5, S85 L5, S106 L4; 1.3 to 13 hours
  on silicon each), 4 camera-events of the analysed passages and 263 corner hours of the analysed camera-events were
  not used (section 3.4). The selection depends on geometry only, so it does not bias the limits, but these dates
  are not covered by the per-passage limits.
- **Large clouds.** Clouds wider than about 14-20 degrees FWHM (sigma above about 40,000 km) are partly absorbed by
  the per-block nuisance model (s40k injection slopes in the usable events: median 0.81, range 0.63-1.12; only 8
  usable passages) and are not constrained. The s40k error model is unstable (section 4.1). The frozen s40k model
  passed the slope rule by only 0.006; with the pre-registered fallback the s40k limit would be 0.137 S10. The ELTE
  papers describe clouds at least 15 x 15 degrees (2024) and about 20 x 20 degrees (2026) across (section 2), at the
  edge of this range. Such a cloud is excluded only if its brightness profile is no wider than the 40,000 km
  template (section 4.4).
- **Displaced clouds.** Only displacements of 0 and +-10 degrees along the lunar orbit were tested. For 10,000 km
  clouds each template covers only about +-1.5-3 degrees. So clouds displaced by about 3-7 degrees (as in Roach's
  reported wander of about +-6 degrees along the ecliptic and +-2 degrees across it), or displaced out of the lunar
  orbital plane, are not constrained at the quoted level. For 20,000 km clouds a 5-degree displacement weakens the
  limit by about 2x (our estimate from the template overlap). Clouds more than about 10-15 degrees from the
  equilateral points are not excluded. Gimeno, Jorba, Jorba-Cuscó & Nicolás (2024, CeMDA 136, 23) place stable
  regions "at some distance" from the triangular points.
- **Other shapes.** The template is a smooth 3-D Gaussian with a uniform phase function. Clumpy clouds made of
  several agglomerations (as described by ELTE in 2024) match the template only in part.
- **Polarization not from cloud light.** A polarization signal from another source is not tested. For example,
  interstellar cirrus (reflection nebulae) imaged by the same group in Libra in 2023 (Tóth, Slíz-Balogh et al. 2025)
  lay 4.8 degrees from the geocentric L4 on 2023 Jul 21 (our computation; an inference, not a claim in either paper).
- **The ELTE dates.** TESS did not see the TESS-centric L point on 2021-10-31, 2022-07-03, 2023-08-12 or 2024-07-05
  to 07-07, and the 2017 dates came before TESS (section 4.4). So the ELTE detections are not tested directly.
- **The 2026 ELTE phase angles.** The 2026 paper's L4 observations were at phase angles of 101-128 degrees. The
  usable TESS L4 passages cover only 16-72 degrees, so there is no phase-matched TESS limit for them.
- **Moon-locked scattered light.** Scattered light from the Moon shares part of the L-point motion, because L4 and
  L5 keep a fixed angle from the Moon as seen from Earth. The rotated nulls do not share this geometry, and only 7
  along-orbit null sets of the check test it. The swap nulls share the Earth geometry but not the Moon's.
- **Phase function.** The joint limits combine phase angles of 13-107 degrees and assume that the cloud brightness
  does not change with phase angle. They are dominated by S60 L4 (55 degrees), S72 L5 (35 degrees) and S92 L5 (107
  degrees). Near opposition the limits are weaker (0.11 / 0.64 / 0.31 S10 with the check errors; 0.14 / 0.81 / 0.39
  S10 with the allowance; 0.09 / 0.56 / 0.31 S10 with the primary errors). So a cloud with a strong opposition surge
  is not excluded at the joint level. The ELTE phase angles of 2017 to 2023 are 67-83 degrees in our computation
  (72-87 degrees in the papers). There, only S58 L4 and S59 L4 give a direct limit: 0.36 / 0.82 S10 (s10k / s20k, primary errors; 0.77 / 1.03 S10 with the allowance).
- **Calibration.** The zero point carries +-15%, and the faint-end injection efficiency adds up to about 17% (the
  recovery at 0.1 S10 is 0.83-1.04 times the recovery at 1 S10 in four tests). Combined, about 23%; the 25% allowance
  is therefore about a 1-sigma allowance, not a 95% bound (that would be about x1.4).
- **Error model.** Errors come from empirical nulls with inflation factors up to 50. The joint limit rests on three
  quiet passages. Single cameras change by 2-3x under time-shifted nulls. The s40k error model is unstable
  (chi2/dof 1.6/8 centred, 42.8/21 displaced). The positive offset of the true track relative to its nulls (section
  6) is not explained.
- **Parallax power varies.** In some camera-events the TESS-centric and geocentric directions are only 0.55-2 cloud
  sigmas apart (s40k, S72 L5 camera 1: 6 degrees, 0.55 sigma), so for those events a fixed sky feature and a cloud
  are harder to tell apart.
- **Literature.** Most prior-art statements come from abstracts and metadata. With the owner's approval, we read
  only three ELTE papers (2019 in full; 2024 and 2026 through web-fetch extracts) on 2 December 2026 (section 2). A
  language model in the web-fetch tool selected the extracts, and they were not checked against the PDF. We found no
  cloud brightness in these texts. So the ELTE values in this document are our implied minima. They rest on our
  reading of the
  polarization and sky values. The following are not verified, because we did not read the full texts: the cloud
  size and the confidence level of the Takahashi et al. 2002 limit, the cloud size of Schlosser et al. 1975, the
  +-10 S10 of Roach 1975, the Kordylewski 1961 value, and the polarization values of the ELTE 2023 paper.
- **Reproducibility gaps.** The FFI index files are included, but the tool that built them from the bucket listing
  and FFI headers is not. The linearity test script was not kept (its numbers are in `data/derived/`). The two
  tables `per_passage_limits.csv` and `offset_variant_limits.csv` were made by inline commands in the original run;
  `code/kordylewski/limit_tables.py` repeats that code and reproduces both byte for byte. Some numbers have no shipped
  script. These are the geocentric ELTE phase angles and L4 positions (section 2; astropy built-in ephemeris and the
  L-point definition of `geom.py`), the joint-null centring (section 4.1; from `joint_null_vals` in
  `primary/unblind_*_summary.json`), and the other geometry marked "our computation" in sections 2, 4.4 and 7
  (Takahashi et al. 2002, Mercer et al. 1979, the 2023 cirrus field).

## 8. Predictions (falsifiable)

1. **Later TESS passages.** In TESS FFIs taken from sector 108 through 2028-12-31, the same pipeline (code and frozen
   models unchanged; only the input tables extended: TESS orbit ephemeris, sector pointings and orbit times, and the
   FFI index) will find fewer than two independent passages
   with z >= 3 for any one cloud size. Two such passages for one size falsify this prediction. Separately, a joint
   excess over the later usable passages at phase angles of 30 degrees or more, with a 95% lower bound above 0.077 /
   0.091 / 0.155 S10 (10,000 / 20,000 / 40,000 km; the 2022-2025 limits at phase >= 30 degrees with the allowance),
   would contradict the 2022-2025 persistent-cloud limits.
2. **Intensity at the ELTE positions.** Photometry that tracks L4 or L5 (about 13 degrees per day across the stars),
   measured on at least two nights at least three days (72 hours) apart, will not find, on every night, a peak excess
   with a one-sided 95% lower bound above 0.16 S10 (L4) or 0.32 S10 (L5) at phase angles of 30-107 degrees, or above
   1.15 S10 (L4) or 0.97 S10 (L5) near opposition, for a 10,000-40,000 km Gaussian cloud centred on L4/L5 (TESS
   per-point limits with the allowance; for each point and phase range, the largest of the three sizes). Such an
   excess on every night falsifies this prediction; an excess on some nights only is a cloud that comes and goes,
   which this prediction does not cover. Nights at phase angles above 107 degrees are not scored and do not count: the
   two nights at least three days apart, and every night, mean nights at phase angles of 107 degrees or less on which
   one instrument reports a measurement of the same L point; every such night of that instrument counts, and none may
   be left out. A night's phase angle and time are those at the mid-time of its observations; the phase angle is
   computed from the observer's position and the L point as defined in this document, not taken from the observers'
   report. The 30-107 degree values assume that the cloud brightness changes little between 30 and 107 degrees (the
   bins are dominated by 35, 55 and 107 degrees; the TESS L4 limits come only from phase angles of 32-72 degrees). The
   2017-2023 ELTE phase angles are 67-83 degrees in our computation (72-87 degrees in the papers). There, only S58 L4
   and S59 L4 give a direct limit, and it is weaker: 0.36 S10 (s10k) and
   0.82 S10 (s20k) with the primary errors, 0.77 and 1.03 S10 with the allowance, and no s40k limit. If a
   polarization excess is seen again at phase angles of 30-107 degrees, its L-point-tracking part must be below
   dp = P_c x I_c / I_sky, that is below about 0.08% (L4) or 0.16% (L5) of the sky light for P_c <= 1 and I_sky >= 200
   S10 (about 0.5% with the direct ELTE-phase L4 limit of 1.03 S10; near opposition below about 0.6% (L4) or 0.5%
   (L5)). A tracking polarization excess of 1% or more (I_c >= 2 S10) would contradict the TESS limits for 10,000 or
   20,000 km clouds of this kind, even at the direct ELTE-phase limits.
3. **Sky-fixed against L-point-fixed.** The reported polarization patterns will stay fixed to the stars or to the
   anti-solar/ecliptic geometry and will not move with L4/L5. It is scored only from published reports, one L point at
   a time (L4 and L5 separately). A qualifying pair is two nights in one report: on the earlier night the observers
   claim a pattern at the L point, and on the later night, whose observation mid-time is 48 to 120 hours later, they
   report that they imaged two fields with the same instrument and exposure as on the earlier night: the sky field of
   the earlier night, and the field at the same offsets (in ecliptic longitude and latitude) from the new position of
   the L point. If a report claims more than one pattern at the L point on the earlier night, each gives its own pair.
   In 48 to 120 hours L4/L5 moves at least about 24 degrees among the stars (22 degrees relative to the anti-solar
   direction), more than the reported 15-20 degree extents, and the anti-solar direction moves at most about 5 degrees
   among the stars. Pattern centres are as the observers report them. Positions of L4/L5 and of the anti-solar point
   are those seen by the observer at the mid-time of each night's observations, with the L-point definition of this
   document. On the later night of each pair, ask two questions. A: does the report place the centre of a claimed
   pattern within 3 degrees of the earlier night's centre, either among the stars or at the same ecliptic offsets from
   the anti-solar point? B: does it place the centre of a claimed pattern within 3 degrees of the earlier night's
   offset from the new position of the L point? The pair is sky-fixed if only A holds, L-fixed if only B holds, mixed
   if both hold, and absent if neither holds. The prediction is supported if at least one qualifying pair is sky-fixed
   and none is L-fixed. It is contradicted if at least one qualifying pair is L-fixed and none is sky-fixed. Mixed
   pairs do not change either result. If the pairs include both sky-fixed and L-fixed pairs, or include mixed pairs
   but no sky-fixed or L-fixed pair, it is undecided. If there is no qualifying pair, or every pair is absent, it is
   untested. Scoring uses all qualifying pairs published at the time of scoring. Sequences that image only the moving
   L4/L5 field, such as the 2024 Jul 5-7 sequence of the 2026 paper, have no qualifying pair.
4. **A spacecraft beyond low Earth orbit** that images L4 or L5 from a third vantage point, on at least two nights at
   least three days (72 hours) apart, will not find, on every night, a peak excess (as in Prediction 2) at the
   position where that spacecraft sees L4/L5 with a one-sided 95% lower bound above 0.16 S10 (L4) or 0.32 S10 (L5) at
   phase angles of 30-107 degrees; such an excess on every night falsifies this prediction; an excess on some nights
   only is not covered, and a night near opposition is scored with 1.15 S10 (L4) or 0.97 S10 (L5) instead. Nights are
   counted as in Prediction 2 (nights above 107 degrees do not count; every other reported night of that spacecraft at
   that L point counts). For a spacecraft, a night is one UTC day of its observations. A night's phase angle and time
   are those at the mid-time of its observations; the phase angle is computed from the spacecraft's position and the L
   point as defined in this document. This assumes that the cloud brightness changes little between 30 and 107
   degrees. The 2017-2023 ELTE phase angles are 67-83 degrees in our computation (72-87 degrees in the papers). There,
   the direct TESS limits (S58 L4 and S59 L4 only) are 0.36-0.82 S10 with the primary errors and 0.77-1.03 S10 with
   the allowance; near opposition the per-point limits with the allowance are 0.20-1.15 S10.

(An earlier draft had a fifth prediction about TESS on the ELTE dates. TESS did not see the TESS-centric L point on
those dates (section 4.4), so it was removed.)

## 9. Data sources and provenance

- **TESS FFIs.** TESS SPOC calibrated full-frame images (`ffic`), MAST at STScI, read from the AWS Open Data copy
  `s3://stpubdata` (prefix `tess/public/ffi/`). Byte-range reads only. The exact object keys are in
  `files/data/inputs/ffi_index/`. The primary analysis read every 18th FFI from index position 0; the check read
  every 18th FFI from position 9 (disjoint frames).
- **Camera-events (sector: L point, camera, hours within 12 degrees, parallax offset; * = usable for at least one
  cloud size).**

| sector | camera-events |
|---|---|
| S56 | L4 cam1 38 h 64°* |
| S57 | L4 cam2 33 h 67° |
| S58 | L4 cam3 62 h 71°* |
| S59 | L4 cam3 55 h 68°*; L5 cam1 22 h 27° |
| S60 | L4 cam2 19 h 42°*; L4 cam3 22 h 59°*; L5 cam2 36 h 49° |
| S67 | L4 cam1 17 h 7° |
| S68 | L4 cam1 24 h 16° |
| S69 | L4 cam1 8 h 22°; L5 cam1 9 h 18° |
| S70 | L5 cam1 8 h 10°; L5 cam2 13 h 13°; L5 cam3 20 h 22°* |
| S71 | L4 cam1 18 h 31°*; L4 cam2 19 h 25°*; L4 cam3 22 h 14°; L4 cam4 20 h 4° |
| S72 | L4 cam1 21 h 3°; L5 cam1 15 h 6°*; L5 cam2 1 h 19°*; L5 cam3 22 h 13° |
| S73 | L5 cam1 10 h 15°* |
| S82 | L4 cam3 44 h 62°* |
| S83 | L4 cam1 19 h 38°* |
| S84 | L5 cam2 35 h 60°*; L5 cam3 14 h 62°* |
| S86 | L4 cam1 35 h 30° |
| S91 | L4 cam1 6 h 14°; L4 cam2 32 h 11°; L4 cam4 12 h 7°*; L5 cam2 18 h 17°; L5 cam3 30 h 8°; L5 cam4 16 h 3° |
| S92 | L4 cam1 22 h 12°*; L4 cam4 21 h 28°; L5 cam1 2 h 6°; L5 cam4 20 h 40°* |
| S93 | L4 cam1 30 h 17°*; L5 cam1 16 h 9°* |
| S94 | L5 cam1 23 h 26°* |
| S96 | L4 cam1 13 h 10° |
| S97 | L5 cam1 30 h 20° |

  Camera-events that are not usable failed the pre-registered cuts (template almost entirely absorbed by the
  nuisance, too few valid nulls, injection slope outside 0.5-1.5, or less than 30% of block-hours unmasked, mostly
  because of Earth or Moon glare). S57 L4 is usable only with models that were not frozen for that size (deg3_K0 at
  s10k and s20k, deg3_K4 at s10k), so it is not among the 17 passages of the frozen models.
- **TESS orbit.** JPL Horizons API, target -95, geocentric vectors, hourly, fetched 2026-11-21. The shipped file
  `files/data/inputs/tess_orbit_horizons_ecliptic.csv` is the 2022-08-01 to 2026-11-01 part of a table that starts in
  2020-07 (the `r_re` column is dropped). `tess_orbit_horizons_ecliptic_2021_2022.csv` holds the rows of the same
  table around the two ELTE dates (2021-10-27 to 11-05 and 2022-06-29 to 07-08), for `elte_dates.py`. The check
  fetched -95 and the Moon (301) separately in the ICRF frame.
- **Moon and Sun (primary).** astropy 8.0.3 built-in ephemeris.
- **Pointings and orbit dates.** `files/data/inputs/sectors.csv` and `orbits.csv` (TESS mission pointing tables and
  FFI headers). Camera and CCD placement in the check, and the sector 44 and 53 pointings: tess-point 0.9.5.post1.
- **Literature.** ADS and OpenAlex abstracts and metadata, and the arXiv metadata, for the prior-art statements. With
  the owner's approval, three ELTE papers (2019 in full; 2024 and 2026 through web-fetch extracts) were read on 2
  December 2026, 08:41-08:58 UTC. The 2019 paper was read from arXiv (arXiv:1910.07471). The 2024 and 2026 papers are
  open access at academic.oup.com. Their
  pages could not be downloaded directly (HTTP 403), so we read them through a web-fetch tool. A language model in
  that tool selects the extracts and quotes that it returns. These quotes were not checked against the PDF. A second
  set of fetches on 2 December 2026 (09:18-09:32 UTC) gave the same quotes and values (section 2). The bundle holds
  only short quotes from them, with page, section or figure numbers (section 2).
  We read no other prior-art paper beyond its abstract and metadata. No ESA or Gaia service or data and no NEOWISE
  data were used (only the published Gaia DR2 colour relation for the unit conversion, section 3.2).
- **Software.** Python 3.12 with numpy 2.5.5, scipy 1.18.1, pandas 3.1.1, astropy 8.0.3, boto3 1.44.7 (analysis);
  numpy 1.26.4, pandas 2.1.4, matplotlib 3.6.3 (figures and `subset_limits.py`).
- **Who did the work.** The analysis, the internal adversarial check, the literature check and this draft were done
  by AI agents (Claude Code; see `files/sciscape/agents.json`). The check was a second agent run of the same model
  in the same project, with separate code and disjoint frames. It is not an independent replication.

## 10. How to reproduce

Details are in `files/code/README.md`. In short:

1. **Tables from the shipped per-event results (about 1 minute, no network).** Run `aggregate.py controls`,
   `aggregate.py unblind deg3_K8 | deg3_K4 | deg3_K0`, the offset runs, `limit_tables.py`, and the check's `agg.py`,
   `impact.py`, `compare.py` and `rank_diagnostic.py` on `files/data/primary/events2/` and
   `files/data/check/events/`. On 2026-12-02 this reproduced all 38 original tables byte for byte, and
   `limit_tables.py` reproduced `per_passage_limits.csv` and `offset_variant_limits.csv` byte for byte.
   `python files/code/check_kordylewski/subset_limits.py files/data out.csv` remakes
   `data/derived/subset_limits.csv` (joint, per-point and phase-angle limits with the primary and check errors).
2. **Geometry.** `python files/code/kordylewski/geom.py` rebuilds `visibility_events.csv` from the shipped inputs
   (checked on 2026-12-02: same 44 camera-events and hours; other columns agree to 1e-14 relative).
   `python files/code/kordylewski/elte_dates.py` writes `elte_dates_visibility.csv` (identical to
   `data/derived/elte_dates_visibility.csv`) in the current folder (needs tess-point).
   `python files/code/kordylewski/corner_passages.py` writes `corner_passages.csv` (identical to
   `data/derived/corner_passages.csv`) in the current folder (needs tess-point).
3. **From the pixels.** `skyblocks.py` for each of the 36 sector-cameras (anonymous S3 byte ranges), then `batch.py`,
   `aggregate.py controls`, `aggregate.py unblind ...`, `batch_off.py` and the offset aggregation. For the check:
   `geomcheck.py`, `reader.py`, `run_check.py`, `agg.py`, `impact.py`, `compare.py`, `rank_diagnostic.py`.
4. **Figures.** `python files/figures/make_figures.py` (numpy, pandas, matplotlib; reads only `files/data/`).

## 11. Files

| path | content |
|---|---|
| `files/code/` | Primary analysis (`kordylewski/`), internal adversarial check (`check_kordylewski/`), S3/FFI helpers (`tesslib/`), `README.md`, `requirements.txt` |
| `files/prereg/` | Verbatim copies of the pre-registrations and pre-unblinding entries of both analyses (local paths redacted), with session-record write times |
| `files/data/inputs/` | TESS orbit (Horizons; main table and the rows around the ELTE dates), sector pointings, orbit dates, FFI index (object keys) |
| `files/data/primary/` | Visibility table, per-event JSONs, unblinded event/passage/summary tables, displaced-cloud limits, model ranking, per-passage limits |
| `files/data/check/` | Geometry check, per-event JSONs, controls, unblinded tables, time-shift impact, passage comparison, rank diagnostic |
| `files/data/derived/` | Published values used in Figure 1; linearity test numbers; joint, per-point and phase-angle limits; TESS geometry on the ELTE dates; L4/L5 on silicon beyond 12 degrees (corner passages) |
| `files/figures/` | `make_figures.py` and the three figures |
| `files/sciscape/agents.json` | Research tools and model IDs |

## 12. References

- Astropy Collaboration 2022, ApJ 935, 167. doi:10.3847/1538-4357/ac7c74
- Bruman 1969, Icarus 10, 197. 1969Icar...10..197B, doi:10.1016/0019-1035(69)90021-9
- Burke et al. 2020, tess-point, Astrophysics Source Code Library. 2020ascl.soft03001B
- Evans et al. 2018 (Gaia DR2 photometric content), A&A 616, A4. doi:10.1051/0004-6361/201832756
- Freitas & Valdes 1980, Icarus 42, 442. doi:10.1016/0019-1035(80)90106-2
- Gimeno, Jorba, Jorba-Cuscó & Nicolás 2024, Celest. Mech. Dyn. Astron. 136, 23. 2024CeMDA.136...23G,
  doi:10.1007/s10569-024-10188-1
- Hodgson 1962, The Strolling Astronomer 16, 99. 1962StAst..16...99H
- Jenkins et al. 2016 (TESS Science Processing Operations Center), Proc. SPIE 9913, 99133E. doi:10.1117/12.2233418
- Kordylewski 1961, Acta Astron. 11, 165. 1961AcA....11..165K
- Mercer, Dunkelman, Klinglesmith & Alvord 1979, Space Research XIX, 467. 1979spre.conf..467M
- Munro, Gosling, Hildner, MacQueen, Poland, Ross & Hopfield 1975, Planet. Space Sci. 23, 1313. 1975P&SS...23.1313M,
  doi:10.1016/0032-0633(75)90155-5
- Ricker et al. 2015 (TESS), J. Astron. Telesc. Instrum. Syst. 1, 014003. doi:10.1117/1.JATIS.1.1.014003
- Roach 1975, Planet. Space Sci. 23, 173. 1975P&SS...23..173R, doi:10.1016/0032-0633(75)90077-X
- Roach 1976, Lecture Notes in Physics 48, 68. 1976LNP....48...68R, doi:10.1007/3-540-07615-8_460
- Roosen 1968, Icarus 9, 429. 1968Icar....9..429R, doi:10.1016/0019-1035(68)90037-7
- Roosen & Wolff 1969, Nature 224, 571. doi:10.1038/224571a0
- Schlosser, Maitzen & Hablick 1975, A&A 45, 197. 1975A&A....45..197S
- Simpson 1967, NASA SP-150, 97. 1967NASSP.150...97S
- Slíz-Balogh, Barta & Horváth 2018, MNRAS 480, 5550. doi:10.1093/mnras/sty2049, arXiv:1910.07466
- Slíz-Balogh, Barta & Horváth 2019, MNRAS 482, 762. doi:10.1093/mnras/sty2630, arXiv:1910.07471
- Slíz-Balogh et al. 2022, Icarus 374, 114814. doi:10.1016/j.icarus.2021.114814
- Slíz-Balogh et al. 2023, MNRAS 518, 5236. doi:10.1093/mnras/stac3429
- Slíz-Balogh et al. 2024, MNRAS 530, 3570. doi:10.1093/mnras/stae1062
- Slíz-Balogh et al. 2026, MNRAS 550, stag1348. 2026MNRAS.550g1348S, doi:10.1093/mnras/stag1348
- Slíz-Balogh, Mádai et al. 2026, Adv. Space Res. 78, 4069. doi:10.1016/j.asr.2026.06.062
- Stassun et al. 2019 (TIC-8), AJ 158, 138. doi:10.3847/1538-3881/ab3467
- Takahashi, Ishiguro, Fujii, Urakawa, Yoshishita, Mukai & Nakamura 2002, COSPAR Colloquia Series 15, 368.
  2002COSPA..15..368T, doi:10.1016/S0964-2749(02)80368-7
- TESS Instrument Handbook (Vanderspek et al. 2018, MIT and NASA; distributed by MAST; not in ADS)
- Tóth, Slíz-Balogh et al. 2025, A&A 701, A281. doi:10.1051/0004-6361/202554534
- Valdes & Freitas 1983, Icarus 53, 453. doi:10.1016/0019-1035(83)90209-9
- Winiarski 1989, Earth Moon Planets 47, 193. 1989EM&P...47..193W, doi:10.1007/BF00058142
- Weinberg, Beeson & Hutchison 1969, BAAS 1, 368. 1969BAAS....1S.368W
- Wolff, Dunkelman & Haughney 1967, Science 157, 427. 1967Sci...157..427W, doi:10.1126/science.157.3787.427

## 13. Changes after the 07:10 UTC review, and later corrections

On 2026-12-02 a snapshot of this draft (newest file dated 07:04 UTC; the reviewers' list of file hashes is dated 07:10
UTC) was reviewed by four AI agents of the same model (Claude Code), run by another project on the same machine for
the same operator. Their report is dated 07:30 UTC. It is not external peer review. It listed 4 blocking, 21 major and
26 minor findings. This revision was made between 07:31 and 07:55 UTC on 2026-12-02 (`date -u`). A further internal
check of that revision ran from 07:58 to 08:10 UTC. The corrections after it were made between 08:15 and 08:29 UTC
(file times). The changes after the owner allowed us to read three ELTE papers were made between 09:08 and 09:16
UTC (fifth-to-last bullet). A check of them ran from 09:17 to 09:37 UTC. The corrections after it were made between
09:42 and 09:46 UTC (fourth-to-last bullet). A snapshot taken at 09:52 UTC was then reviewed by three AI agents of the
same model, run by the same other project for the same operator (not external peer review; report file dated 10:24
UTC). The text-only corrections after that review are in the third-to-last bullet. An internal check of these
corrections ran from 10:44 to 10:52 UTC; the 10:53 item came from it. A second internal check ran from 10:54 to 11:00
UTC and led to no edit. A snapshot taken at 11:01 UTC was reviewed in the same way (report file dated 11:13 UTC); the
text-only corrections after that review are in the second-to-last bullet. An internal check of these corrections ran
from 11:20 to 11:24 UTC; the 11:24-11:25 item came from it. A snapshot taken at 11:26 UTC was reviewed in the same way
(report file dated 11:42 UTC); the text-only corrections after that review are in the last bullet. An internal check
of these corrections ran from 11:50 to 12:02 UTC; the 12:05-12:07 items came from it. All times are `date -u` times or
file times on 2026-12-02. Every changed number was recomputed from the shipped data files; some
have no shipped script (the geocentric ELTE phase angles and L4 positions and the joint-null centring; see
"Reproducibility gaps" in section 7).
Changes:

- **Times (blocking).** All pre-registration and log times are now the session-record write times, with the log
  labels in brackets (section 3.4, section 6, `files/prereg/`). The check's pre-registration was written at 01:42 UTC,
  before its first pixel read at 01:43:53 UTC; the old text gave the label 01:45, which is after that read.
- **Per-point limits (blocking).** The joint limits assume equal brightness at L4 and L5. This is now stated in the
  title, the abstract and section 7, and the L4-only and L5-only limits are given (section 4.1) and used in the
  point-specific comparisons (section 4.4).
- **Pilot disclosed (blocking).** The idea-stage pilot fit of S58 L4 (camera 3), seen before the pre-registration,
  is described in the summary, the abstract and section 3.4. The claim "before we looked at the result" was removed.
- **Prediction 3 (blocking).** It is now a checkable sky-fixed against L-point-fixed test.
- **Check errors.** The time-shift inflation now uses only the check runs that pass the check's own cuts. The limits
  with the check errors change from 0.040 / 0.074 / 0.117 to 0.056 / 0.075 / 0.114 S10, and with the allowance from
  0.06 / 0.09 / 0.15 to 0.07 / 0.09 / 0.14 S10. Subset limits now include the joint-null term, as the joint limits
  do; the near-opposition limits change from 0.11 / 0.63 / 0.33 to 0.11 / 0.64 / 0.31 S10. New script
  `subset_limits.py` and table `subset_limits.csv` replace `phase_subsets.py` and `phase_subset_limits.csv`.
- **R3 wording, E1 and E2 offsets, undisclosed deviations** (12-degree selection, 3 x 3 median clipping, DQUALITY
  veto, the deg3_K0 fallback for s40k), "29 passages within 12 degrees, 17 usable", the literal null statistic, the
  S60 camera 2 excess as untested by the check, and the 1-sigma nature of the 25% allowance (sections 3.4, 4.1, 4.3,
  6, 7).
- **ELTE dates.** New geometry computation for sectors 44 and 53: TESS did not see the TESS-centric L point on
  2021-10-31 or 2022-07-03. Prediction 5 was removed (section 4.4).
- **Predictions 1, 2 and 4** now have a scoring window or a definition of persistence. "Persistent" is defined in
  the terms list.
- **Plain language.** New title with "Earth-Moon L4/L5"; summary, abstract and figure captions rewritten with
  sentences of at most 25 words; new terms (TESS, ELTE, s10k, FWHM, z and others); an everyday scale for S10; a
  200 S10 night-sky line and per-point markers in Figure 1; "detection threshold" in Figure 2.
- **Citations.** A machine-readable citations list in `sci.json` (DOIs and bibcodes checked against ADS metadata on
  2026-12-02); new references for the unit conversion, TESS, SPOC, astropy and tess-point.
- **Files.** New: `files/prereg/`, `limit_tables.py` (reproduces two tables that had no script), `elte_dates.py`,
  `literal_null.py` (the literal pre-registered null width, section 4.1), `subset_limits.py`, the 2021-2022 orbit
  rows, `subset_limits.csv`, `elte_dates_visibility.csv` (`corner_passages.py` and `corner_passages.csv` came with the
  08:15-08:29 corrections). In `make_figures.py`, besides the Figure 1 and Figure 2 changes listed above, Figure 2b
  now uses the check errors of the usable runs and the Figure 3 x-axis label was reworded. A comment in `run_event.py`
  and the
  `aggregate.py` docstring now describe the stored `sig_formal` and the final error model correctly (no change in
  behaviour).
- **Corrections after a further internal check (the check ran 07:58 to 08:10 UTC; the corrections were made 08:15
  to 08:29 UTC on 2026-12-02, file times and `date -u`).** The count of passages is now
  stated as "29 passages within 12 degrees of a camera centre" (summary, abstract, terms). A new geometry script,
  `corner_passages.py`, counts what the 12-degree circle left out: 5 passages through the field corners, 4
  camera-events and 263 corner hours, none analysed (sections 3.4 and 7). Two remaining "before the result was seen"
  phrases were replaced (terms list, Figure 2 caption). The snapshot times are now stated as commit times recorded on
  the machine. Also: the factor (1.7) at which the S94 L5 s20k limit passes 10 S10; the ELTE dates named; the
  omitted section 1 of the primary log noted in `files/prereg/primary_prereg.md`; the Figure 2 labels no longer
  overlap; "external" removed from this heading.
- **Not done.** The frozen pipeline was not run on sectors 44 and 53, because the L point was not on silicon there.
  Zenodo was not searched directly. Prior-art papers other than the three ELTE papers below were read only as
  abstracts and metadata.
- **ELTE full texts, title and wording (2 December 2026; each time is the `date -u` time of the edit).** The owner
  approved the reading of three ELTE papers (2019, 2024, 2026). We read them from 08:41 to 08:58 UTC (the 2024 and
  2026
  papers only through web-fetch extracts) and found no cloud brightness. Edits:
  - 09:08 UTC. Title: one limit basis (95% limits with the check errors and the 25% allowance: 0.07-0.14 S10, and
    0.14-0.81 S10 near opposition), with the equal-brightness and phase assumptions. Summary: the ELTE dates of
    2021-2024, no ELTE cloud brightness, and the basis of the title limits.
  - 09:08-09:09 UTC. Section 2: the full-text reading recorded; the ELTE row split into the 2019, 2024 and 2026 papers
    (polarization, sky, phase, date, field and extent, with page or section numbers) and the other ELTE papers; a
    paragraph on the ADS "S10" and "mag arcsec" matches. The implied-minimum estimate corrected: the 2019 inputs give
    dp >= 3% (not 5%) and a sky of at least 620 S10 (not 200), so >= 19 S10; new values >= 10 S10 (2024, L5) and 2-7
    S10 (2026, L4); the ELTE phase angles (2026: 101-128 degrees).
  - 09:09 UTC. Section 3.4: one sentence on the 79 analysed hours when tess-point puts the L point in a CCD gap or
    just outside a CCD edge (`corner_passages.csv`).
  - 09:10 UTC. Section 4.4 (ELTE): comparison with the new implied minima, the 2026 L4 phase angles, and TESS
    geometry on 2023-08-12 and 2024-07-05 to 07-07. Section 4.1: the 2026 phase angles. Section 7: "The ELTE dates",
    a new "2026 ELTE phase angles" item, "Phase function" and "Literature" (the 'full texts not read' caveat removed
    for the three papers). Section 9: "Literature". Section 7 ("Phase function") and Prediction 2: "2017-2023 ELTE
    phase angles".
  - 09:11 UTC. This section: heading, introduction (times of the check and of the corrections), the wording of the
    08:15-08:29 item, and "Not done".
  - 09:12 UTC. `sci.json`: title, abstract (one basis per range, the ELTE dates of 2021-2024; 2,500 code points),
    Figure 1 caption, and the reasons of the three ELTE citations.
  - 09:12-09:13 UTC. `files/data/derived/published_values.csv`: the ELTE row replaced by three rows (2019, 2024, 2026), with
    inputs and sources.
  - 09:13 UTC. `files/figures/make_figures.py` and Figure 1: three ELTE rows with their implied minima and a legend
    entry; Figures 2 and 3 regenerate byte for byte. `files/data/README.md` (published values; the hours off silicon
    in `corner_passages.csv`; "cross-tabulated") and `files/code/README.md` ("that camera's boresight";
    "cross-tabulated").
  - 09:15 UTC. Long new sentences split (sections 2, 3.4, 4.4, 7, 9) and one Figure 1 caption sentence; this list.
  - 09:16 UTC. Figure 1 caption in `sci.json` shortened to 1,988 code points (`sci check` limit: 2,000).
- **Corrections after a check of the ELTE reading (the check ran 09:17 to 09:37 UTC on 2026-12-02; each time is the
  `date -u` time of the edit).**
  - 09:42 UTC. Section 2 table, 2024 row: 75.5 degrees is in Sec. 3 and in the Fig. 2 caption.
  - 09:43 UTC. Reading record (summary, section 2 text and table, sections 7 and 9, `sci.json` citation reasons,
    `published_values.csv`, `files/data/README.md`). The publisher pages returned HTTP 403, so we read the 2024 and
    2026 papers through a web-fetch tool. Its quotes were not checked against the PDF. A second set of fetches
    (09:18-09:32 UTC) gave the same quotes and values. "Read in full" removed from the summary.
  - 09:43 UTC. Section 2, "No ELTE cloud brightness": the ADS index had matched "S10" or "mag arcsec". "S10" occurs
    only in the DOI of one reference (Salnikova, Stepanov & Shuvalova 2016). The 2026 paper writes
    "magnitude/arcsec2".
  - 09:43 UTC. Section 4.4 (ELTE): "the 2021 observation" removed from the L5 comparison, because we have no inputs
    for it. The long sentence split. "The minimum from the 2026 paper" replaces "the 2026 paper gives". Section 2: no
    inputs for the 2023 paper's observations of 2021-10-31 (L5) and 2022-07-03 (L4).
  - 09:44-09:45 UTC. Section 2, "ELTE phase angles": the papers' values for 2021-10-31 (73.1 degrees, 2024 paper)
    and 2022-07-03 (72.4 degrees, 2026 paper), the 2026 definition of beta, and our values (67 and 67-68 degrees;
    astropy built-in ephemeris and the L-point definition of `geom.py`). Section 2 table, 2023 row: these phase
    angles. The ELTE range of 2017 to 2023 is now 67-83 degrees in our computation and 72-87 degrees in the papers.
    It replaces 65-87 degrees in sections 4.1, 4.4 and 7 and in Predictions 2 and 4. S58 L4 (72 degrees) and S59 L4
    (70 degrees) are still the only matching passages. New long sentences split.
  - 09:46 UTC. This section: the 09:10 and 09:11 items (section 7 "Phase function" was edited at 09:10:41 UTC and
    Prediction 2 at 09:10:56 UTC, session record, not at 09:11); the introduction; this list.
- **Corrections after the delta review of the 09:52 UTC snapshot (2 December 2026; text only: no code, figure or
  table value changed, and in `published_values.csv` only the status text of two rows; changed numbers in the text
  were recomputed from the shipped tables, the cited papers and, for the L4 declinations, `geom.py`; each time is
  the `date -u` time of the edit; the review item numbers N1-N22 are in brackets).**
  - 10:33 UTC. Title (line 1 and `sci.json`) [N2, N3, N8]: "...; sigma 10,000-40,000 km; if equally bright at L4, L5,
    any phase", 200 code points; the numbers are `UL95_allowance` in `subset_limits.csv` (0.070 / 0.093 / 0.143, and
    0.143 / 0.806 / 0.390 near opposition).
  - 10:33 UTC. Summary [N1, N5, N11, N12, N13, N20]: with the allowance, 10 to 21 times below Takahashi et al.; near
    opposition 2 to 10 times with the allowance and 1.3 to 7 times at L4 alone; Roach
    25 to 140 times. The 2019 ELTE paper read in full, the 2024 and 2026 papers only through web-fetch extracts; "we
    found no cloud brightness". The ELTE detections are untested because TESS did not see L4/L5 on the claim dates
    and measures brightness, not polarization; the S67 L4 passage during the 2023 ELTE campaign failed the cuts.
  - 10:33 UTC. Section 2, introduction: what was read in full and what only through extracts [N5].
  - 10:33 UTC. Section 2 table, 2024 and 2026 rows [N1, N5, N15]: "no cloud brightness in the extracts"; status
    "through extracts from a web-fetch tool, not checked against the PDF"; the 2026 Sec. 2.3 definition of S/N and
    its reading as a cloud-to-sky ratio (215-235 S10 x 3.2-7.5 = about 700 to 1,800 S10); the 2026 Dec values marked
    as unchecked, with our geocentric L4 Dec on 2024 Jul 5, 6 and 7 at 19:15-19:31 UT (+9.2, +3.2, -2.9 deg).
  - 10:34 UTC. Section 2, "No ELTE cloud brightness" [N1, N5]: the 2019 paper and the 2024 and 2026 extracts
    separately; the "S10" location is what the web-fetch tool returned, not confirmed in the PDFs.
  - 10:34 UTC. Section 2, implied intensity [N9]: the (P_c + P_bg) sentence replaced (a polarized background or a
    different angle needs a larger I_c, so the bound holds); 2024 with the 5% lower cluster edge: dp >= 3%, I_c >= 7
    S10.
  - 10:34 UTC. Section 4.1 [N10, N19]: sources of the rank counts (8/49, 4/47, 11/57) and of the centred limits
    (0.044 / 0.052 / 0.095 S10); "at most 6%" corrected to 6.4% (0.0894 to 0.0951); the usable-run rule also lowers
    two subset limits (0.40 to 0.31 and 0.86 to 0.38 S10).
  - 10:34 UTC. Sections 4.4 and 4.5 [N4, N5, N9, N11, N12]: ELTE margins for the 20,000 and 40,000 km templates only
    (L5: 39 to 73 times, 31 to 58 with the allowance; 40,000 km 39 and 31 times. L4: 16 to 92 times, 13 to 74 with the
    allowance; 40,000 km 16 to 55 and 13 to 44 times), the 15-20 degree ELTE extents, the 7 S10 case (0.7 times);
    "12 times (L4)" corrected to 13 (2 / 0.160); Takahashi and Roach margins on one basis per range.
  - 10:34 UTC. Section 7 [N4, N5, N18]: ELTE extents in "Large clouds"; "Literature" reading wording; numbers without
    a
    shipped script listed under "Reproducibility gaps".
  - 10:35 UTC. Section 8 [N6, N7, N21]: 95% lower-bound falsification rules in Predictions 2 and 4 (0.16 S10 at L4,
    0.32 S10 at L5, 1.15 S10 near opposition, the table value that replaces the rounded "about 1.2"); Prediction 3
    given support and contradiction rules (these did not score every outcome; replaced at 11:16 UTC, second-to-last
    bullet); Prediction 1 names all input tables to extend.
  - 10:35 UTC. Terms, "Passage" [N16]; section 9, "Literature" [N5]; section 10, step 2 output paths [N14]; section
    12, the 2026 reference with volume 550, as in its ADS bibcode 2026MNRAS.550g1348S [N22].
  - 10:36 UTC. `sci.json`: abstract [N12, N20; 2,500 code points; "With the allowance, the combined limits are 10-21
    times below"; "ELTE claim dates (2021-2024)"; to fit, five ranges written with hyphens (2-10, 1.3-7, 25-140,
    14-20, 3-7), "had found" shortened to "found" and "a signal of at least" to "a signal at least"]; Figure 1
    caption [N1; 1,994 code points]; reasons of the 2024 and 2026 ELTE citations [N1, N5].
  - 10:36 UTC. `files/data/README.md` and the status of the 2024 and 2026 rows of `published_values.csv` [N5]; the
    figures do not use these fields and regenerate byte for byte.
  - 10:39 UTC. This section: introduction (the delta review; numbers without a shipped script [N18]), "Files" bullet
    [N17], the reading wording of the "ELTE full texts" bullet [N5].
  - 10:39-10:41 UTC. This list; the bullet heading; changed lines longer than 118 characters wrapped; the summary
    margin sentence shortened to the wording of N11 (25 words or fewer); three long new sentences split (sections 4.1
    and 7); "sections 2, 4.4 and 7" in "Reproducibility gaps".
  - 10:53 UTC. This bullet's heading ("no code, number or figure changed" was wrong: the text changed numbers);
    the `sci.json` item (five ranges, not four; the dropped "of"; the orphan "to" joined); this item.
- **Corrections after the delta review of the 11:01 UTC snapshot (2 December 2026; text only, in this README only: no
  code, figure, table or `sci.json` change; changed numbers were recomputed from `subset_limits.csv`; each time is the
  `date -u` time of the edit; the review item numbers N1-N14 of that review are in brackets).**
  - 11:16 UTC. Section 8, Prediction 3 [N1, N2, N3]: replaced. Each later night is at least two days after the first
    (L4/L5 has moved at least about 26 degrees) and is classed as sky-fixed, L-fixed, mixed or absent. The prediction
    is supported if at least one later night is sky-fixed and none is L-fixed, and contradicted if at least one is
    L-fixed and none is sky-fixed; two nights in all are enough for either result. Both kinds, or mixed nights with
    neither kind (corrected at 11:24-11:25 UTC, below), leave it undecided; only absent nights leave it untested.
    This text was replaced at 11:47 UTC (last bullet).
  - 11:17 UTC. Section 8, Prediction 2 [N4, N8, N10]: near opposition 1.15 S10 (L4) or 0.97 S10 (L5)
    (`UL95_allowance`, s20k: 1.146 and 0.965); each threshold is the largest of the three sizes; nights at phase
    angles above 107 degrees are not scored; the TESS L4 limits come only from phase angles of 32-72 degrees.
    Prediction 4 [N11]: an excess on some nights only is not covered, and near opposition the same rule applies with
    1.15 S10 (L4) or 0.97 S10 (L5).
  - 11:17 UTC. One limit basis per range [N6, N7, N12]. Summary, Roach size: 25 times with the allowance, or 17 to 21
    times at one point (20 / 0.806, 20 / 1.146, 20 / 0.965). Section 4.4: Takahashi at L4 alone 10 to 19 times with
    the allowance (12 to 24 with the check errors); Schlosser 19 to 39 times with the allowance (24 to 49 with the
    larger limits); Roach 25 times with the allowance (31 with the check errors, 35 with the primary errors), and at
    one point 17 to 21 times with the allowance (22 to 26 with the check errors); ELTE L5 39 to 73 times (31 to 58
    with the allowance) and L4 16 to 92 times (13 to 74 with the allowance). The 10:34 item had missed these ranges.
  - 11:17 UTC. Section 2, section 9 "Literature" and "Not done" in this section [N5, N14]: other papers were read only
    as abstracts and metadata ("no other full texts" implied that the 2024 and 2026 full texts were read); two changed
    lines rewrapped to 118 characters or fewer.
  - 11:17 UTC. This section, the 10:35 item: "Prediction 3 scores every outcome" corrected.
  - 11:18 UTC. This section, introduction [N13]: the internal check of 10:44-10:52 UTC and the 10:53 item; the 11:01
    UTC snapshot and its review; the positions of the bullets.
  - 11:18 UTC. This bullet.
  - 11:24-11:25 UTC. Section 8, Prediction 3, and the 11:16 item: "or are all mixed" replaced by "or include mixed
    nights but no sky-fixed or L-fixed night". Later nights that were mixed and absent only (for example a mixed
    second night and an absent third night) were scored no way; they are now undecided. This clause departs from the
    Prediction 3 text that the reviewing project sent after its review of the 11:01 UTC snapshot. An internal check of
    this bullet's corrections found the gap.
  - 11:26 UTC. This section, introduction: a second internal check ran from 10:54 to 11:00 UTC and led to no edit
    (session record 10:54:13 to 11:00:52 UTC).
- **Corrections after the delta review of the 11:26 UTC snapshot (2 December 2026; text only, in this README only: no
  code, figure, table or `sci.json` change; changed numbers were recomputed from `subset_limits.csv` and, for the
  motion of L4/L5, with `geom.py`; each time is the `date -u` time of the edit; the review item numbers N1-N15 of that
  review are in brackets).**
  - 11:47 UTC. Section 8, Prediction 3 [N1, N2, N3, N9, N15]: replaced by the text that the reviewing project sent.
    The first night is the first night with a pattern at L4 or L5; a later night counts only if it is 2 to 5 days
    after it and images both the first-night sky field and the new position of the same L point; patterns are compared
    by their centres, and each counted night is classed by two 3-degree questions (A: among the stars or relative to
    the anti-solar/ecliptic geometry; B: relative to the L point), so it has exactly one class. The motion figures
    were checked with `lpoint` and `sun_dir` of `geom.py` (astropy built-in ephemeris) for first nights every hour
    from 2026-01-01 to 2030-12-31 and later nights 2.0 to 5.0 days after them: L4/L5 moves at least 23.6 degrees among
    the stars and 21.6 degrees relative to the anti-solar direction (at most 75.7 and 70.7 degrees), and the
    anti-solar direction moves at most 5.1 degrees among the stars. The "at least about 26 degrees" of the 11:16 item
    was the median 2-day motion (26.1 degrees).
  - 11:47 UTC. Section 8, Predictions 2 and 4 [N4, N7, N12]: nights at phase angles above 107 degrees are not scored
    and do not count toward the two nights or every night. Prediction 2, polarization: near opposition below about
    0.6% (L4) or 0.5% (L5) (1.146 / 200 and 0.965 / 200).
  - 11:47 UTC. Section 4.4 [N8, N11]: Roach, all phases, about 215 times lower with the allowance (270 times with the
    check errors, 390 times with the primary errors; 20 / 0.0933, 20 / 0.0746 and 20 / 0.0515, s20k "all"); Takahashi,
    20,000 km at L4 near opposition, 1.3 times with the allowance (1.6 with the check errors, 2 with the primary
    errors; 1.5 / 1.146, 1.5 / 0.917 and 1.5 / 0.738).
  - 11:47 UTC. Section 2, section 9 "Literature" and "Not done" in this section [N14]: the reading statement now
    covers prior-art papers only (section 3.2 takes values from other sources); changed lines rewrapped to 118
    characters or fewer.
  - 11:48 UTC. This section [N5, N10, N13]: the 11:26 line is now a sub-item of the second-to-last bullet; in the
    11:24-11:25 item, "the wording that the review of the 11:01 UTC snapshot gave" is now "the Prediction 3 text that
    the reviewing project sent after its review of the 11:01 UTC snapshot".
  - 11:48 UTC. This section, introduction [N6, N10, N13]: the internal check of 11:20 to 11:24 UTC (session record
    11:20:07 to 11:24:15 UTC) and the 11:24-11:25 item; the 11:26 UTC snapshot and its review; the bullet positions
    (one bullet more). The 10:35 item now points to the second-to-last bullet, and the 11:16 item to this bullet.
  - 11:49 UTC. This bullet.
  - 12:05 UTC. Section 8, Prediction 3: positions are now the centres of the pattern at a place (all the pixels above
    the detection threshold within 10 degrees of it), and the first-night centre is that of the pattern at the L
    point. This departs from the Prediction 3 text that the reviewing project sent after its review of the 11:26 UTC
    snapshot, because separate clusters could be read as one pattern or as several, which made one night sky-fixed or
    L-fixed. Replaced at 12:32 UTC (last item of this bullet).
  - 12:05 UTC. Section 8, Prediction 3, question B: the offsets from the L point are in ecliptic longitude and
    latitude. This departs from that text, because the RA/Dec and ecliptic offset frames at L4/L5 turn by up to 29.7
    degrees (L4) and 30.2 degrees (L5) in 2 to 5 days (`geom.py`, 2026-2030), which moves the place that B tests by
    2.6 to 5.2 degrees for a first-night centre 5 to 10 degrees from the L point. Replaced at 12:32 UTC (last item of
    this bullet).
  - 12:05 UTC. Section 8, Prediction 3: "within about 3 degrees" (questions A and B) and "more than about 3 degrees"
    are now "within 3 degrees" and "more than 3 degrees". This departs from that text, because with "about" a pattern
    3.2 degrees off could be classed L-fixed or absent. Replaced at 12:32 UTC (last item of this bullet).
  - 12:05 UTC. Section 8, Prediction 3: a later night counts only if the mid-time of its observations is 2 to 5 days
    (48 to 120 hours) after that of the first night. This departs from that text, because calendar nights and elapsed
    time could count different nights; the minimum motions of 23.6 and 21.6 degrees hold from 48 hours on (22.6 and
    20.7 degrees at 46 hours, `geom.py`). Replaced at 12:32 UTC (last item of this bullet).
  - 12:06 UTC. Section 8, Predictions 2 and 4: "A night's phase angle and time are those at the mid-time of its
    observations." added. This departs from the Prediction 2 and 4 sentences that the reviewing project sent (it adds
    a sentence), because the phase angle of L4/L5 changes by about 0.5 degrees per hour (`geom.py`), so one night
    could cross 107 or 30 degrees, and "at least three days apart" could mean calendar nights or elapsed time.
    Replaced at 12:32 UTC (last item of this bullet).
  - 12:06 UTC. This bullet, the 11:47 Prediction 3 item: "70.8" corrected to "70.7" (the maximum 5-day motion relative
    to the anti-solar direction is 70.7466 degrees for L4 and 70.7465 for L5; 70.75 had been rounded a second time).
  - 12:07 UTC. This section, introduction: the internal check of 11:50 to 12:02 UTC (session record 11:50:54 to
    12:02:32 UTC) and the items from 12:05 UTC on that came from it.
  - 12:07 UTC. This bullet: the items from 12:05 UTC on.
  - 12:32 UTC. Section 8, after the review of the 12:09 UTC snapshot: P3 switched to report-based scoring, to end
    two-way readings that pixel-level definitions kept creating; P2/P4 night counting fixed. Also "one-sided" 95%
    lower bound and "three days (72 hours)" in P2 and P4. The 12:05 and 12:06 departure items above are replaced by
    this change.
