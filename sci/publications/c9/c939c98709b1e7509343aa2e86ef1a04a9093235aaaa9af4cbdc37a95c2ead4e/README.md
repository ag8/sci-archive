# Code release of de487d9a (plan v1.6): parts 01 to 18

This is data record 1 of the 12 data records of the code release of pre-registration record
`sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5` (plan v1.6). Section 7 of that record promised to publish its original
files unchanged by 1 January 2027; the first-version results record
`sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2` repeats the promise. The index record of the release, titled
"Frozen code and data tree of pre-registration de487d9a (plan v1.6) and the originals it binds: the code release", is published after the 12 data records; search for that title to find it. It cites each of them and holds the full list of files (`RELEASE_MANIFEST.csv`), the held list (`HELD.csv`), the third-party notice (`THIRD_PARTY_NOTICE.md`), the frozen manifest (`manifest.json`) and the check script `verify_release.py`.

## What this record holds

18 upload files under `files/parts/`, 36,919,593 bytes in all. Each is a part: a gzip-compressed tar file of unchanged original files. Together they hold 2,153 files (56,041,250 bytes before compression). Parts 01 to 18 hold 2,153 files of the frozen tree, one manifest group per part, in the order of the frozen manifest's `spec` map.

The columns files inside, uncompressed bytes and manifest group are from `PARTS.csv` of the index record.

| file | bytes | sha256 | files inside | uncompressed bytes | manifest group |
|---|---:|---|---:|---:|---|
| `part_01_code-twoclock.tar.gz` | 237,099 | `68f8620fd4a14fdb4ab50d03a2afd7f4e7fa23e379776b6e8125866e7298a382` | 72 | 791,334 | `code/twoclock` |
| `part_02_code-wp_ephem2.tar.gz` | 21,027 | `d98921d98ab6da6feff8f203209999b838f49f97402f758efdcc28e6f88c1013` | 3 | 65,268 | `code/wp_ephem2` |
| `part_03_code-wp_tgv62.tar.gz` | 456,706 | `b77de8b8b2cd5b4fdd5e89a59cf938e6c3df30eb7755f0603c8f1149f964b428` | 50 | 915,939 | `code/wp_tgv62` |
| `part_04_code-release.tar.gz` | 253,060 | `758f47c596c3adeee4015add14706975d4c6c721ebd877e0e6441fb43c579ede` | 59 | 885,008 | `code/release` |
| `part_05_code-ephemeris_dispatch.tar.gz` | 13,019 | `acba7df3c92016f209fc5e4d18ac97021cacf52377d26119e5659cfe5fe2b4c6` | 3 | 35,699 | `code/ephemeris_dispatch` |
| `part_06_code-imported_by_twoclock.tar.gz` | 21,571 | `735ad774ffc687cb846a8ca3c231b2c8a5c239b532c9efc70a87c309027dc8e4` | 1 | 64,360 | `code/imported_by_twoclock` |
| `part_07_code-controls_and_report.tar.gz` | 69,221 | `bd616b00508cb400491e6621ae44e82e6da3a09c9309885cf5a768a055affae4` | 13 | 213,938 | `code/controls_and_report` |
| `part_08_code-fetch.tar.gz` | 13,093 | `c36c5788c8ee10916e804e5cd51df7fdac388f8d5d4172a064f4e5167532ce6f` | 2 | 41,688 | `code/fetch` |
| `part_09_inputs-fetch_positions.tar.gz` | 22,471 | `4f2b401882a7b0c3f2ccfec0da3ac581765b819acb00c753f40eb5c90c6ded3a` | 4 | 55,154 | `inputs/fetch_positions` |
| `part_10_code-prereg.tar.gz` | 119,785 | `fddd3287aae9494607b5ae8985130461f164de01705425eae92cae1ed3b5fd5b` | 18 | 404,962 | `code/prereg` |
| `part_11_inputs-forecast.tar.gz` | 36,932 | `45be3ae46a3684e22b14d9046a597f2f6dae019bbaf2dd7d09f01b1fb5d8c99f` | 13 | 205,748 | `inputs/forecast` |
| `part_12_inputs-ephemerides.tar.gz` | 17,066,683 | `89b2dc4c31692993fc8811b9d04aa221dfd49261d61b80bae5d4cb447d4b3258` | 1,511 | 24,708,315 | `inputs/ephemerides` |
| `part_13_inputs-scanlaw.tar.gz` | 2,769,744 | `09078c459edbc8c1dcd1d9a81180baf59c4e9e8863e30a184517eb715ce19fca` | 281 | 8,096,532 | `inputs/scanlaw` |
| `part_14_inputs-controls.tar.gz` | 1,995,685 | `0048abfd45fd715b4c5718831e9e5d519fee732931bfd8a51b468db9dc35744f` | 61 | 5,013,688 | `inputs/controls` |
| `part_15_inputs-tgv62_prediction.tar.gz` | 13,658,594 | `eb13e213c161a9984e025225942dd3d45eb0df928f31c6d1e27630a8382e4bba` | 12 | 13,915,960 | `inputs/tgv62_prediction` |
| `part_16_inputs-prereg_tables.tar.gz` | 56,509 | `088343539e8bfffcda5a69bb27949501376bb0044c69dd8d0a7348975184bc46` | 11 | 192,908 | `inputs/prereg_tables` |
| `part_17_inputs-paper.tar.gz` | 25,596 | `39096325c8afaa5fa01d9f5a0c5727c32bd2f31f674d738fa8448cc55b29ac40` | 5 | 178,395 | `inputs/paper` |
| `part_18_code-secondary_v14.tar.gz` | 82,798 | `ff393d9e7ccd1107045e3f5a1613ceda0b4f162d44caf1ce0a5dedc2605fbc7c` | 34 | 256,354 | `code/secondary_v14` |

## How to check

1. Compare each file with the table above: `sha256sum part_*.tar.gz`.
2. Unpack a part with `tar -xzf <part file>`. Member names are relative to the tree root (for originals, the project-relative path of the original).
3. For the full check, fetch all 12 data records and the index record. Put all the part files and pieces, and nothing else, in one folder and run, as Section 4 of the release text `files/index/README.md` in the index record says:

   ```
   python3 verify_release.py <folder with the parts> <folder of this index>/manifest.json <new empty folder>
   ```

   Here `<folder of this index>` is the index record's `files/index/` folder, which holds `verify_release.py`,
   `manifest.json`, `RELEASE_MANIFEST.csv` and `PARTS.csv`. The script checks the sha256 of every part and piece, joins the pieces of the two split parts, extracts every part, and checks every extracted file against the frozen manifest (tree files) and `RELEASE_MANIFEST.csv` (all files).

## What is not here

This record holds only the upload files named above. Of the 4,790 rows of `RELEASE_MANIFEST.csv`, 3,034 files ship (3,033 in the 58 parts and the frozen manifest in the index record). 1,576 files are held: 1,560 for the licence reason or because they name the machine's private snapshot repository, and 16 for the project lead's decision (14 with account identifiers, the decision log and the current deviation log). 180 files are listed, not shipped again, because they are byte-identical to files that de487d9a already publishes. `HELD.csv` of the index record names each held
file with its sha256, its reason and a route to fetch it again where there is one. Section 5 of the release text
`files/index/README.md` in the index record says what is held and why, and which outcomes cannot be re-run from these records alone; Section 3 says where
the release differs from the promise of de487d9a.

## Licence

This record carries the SCI baseline licence (`LICENSE`): CC BY 4.0 for text, figures and data, and MIT for code.
`LICENCE.txt` of the index record states these terms for the release.

Third-party data are not covered by these grants. They stay under their providers' terms, as licence notice
`sci:sha256:a0f1963300ee888067f4c1e1871f899f80763b44e2bc2dfd361df4484aab0544` states them. `THIRD_PARTY_NOTICE.md` of the index record lists them by provider (with the providers'
terms pages and the files that quote values) and `FILE_NOTICES.csv` by file. Material that cannot be distributed under the licence's terms is not included:
files carrying third-party values that the CC BY 4.0 grant cannot cover are held, not shipped (the SCI licence's
publisher assurance).

Every shipped file is an unchanged original. Its sha256 is in the frozen manifest `prereg/manifest.json` (sha256
`436c5345595c3a80e5daa1214e85e67e3066c4dd440ae64c1875fdd9ae5c2b04`) or is bound by de487d9a. Private absolute paths and the machine's user name inside the files are
kept unchanged, as Section 7 of de487d9a said the originals would contain them.

## Acknowledgements

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. This work includes data from the TESS Input Catalog and TESS mission, obtained from MAST at the Space Telescope Science Institute. Further credits per source are in `THIRD_PARTY_NOTICE.md`.

`THIRD_PARTY_NOTICE.md` is in the index record (`files/index/`). The Gaia mission, Gaia DR3 and Gaia DR4 papers are
cited in `sci.json`.

## Files

Every file under `files/`, with its bytes and sha256:

| file | bytes | sha256 |
|---|---:|---|
| `files/parts/part_01_code-twoclock.tar.gz` | 237,099 | `68f8620fd4a14fdb4ab50d03a2afd7f4e7fa23e379776b6e8125866e7298a382` |
| `files/parts/part_02_code-wp_ephem2.tar.gz` | 21,027 | `d98921d98ab6da6feff8f203209999b838f49f97402f758efdcc28e6f88c1013` |
| `files/parts/part_03_code-wp_tgv62.tar.gz` | 456,706 | `b77de8b8b2cd5b4fdd5e89a59cf938e6c3df30eb7755f0603c8f1149f964b428` |
| `files/parts/part_04_code-release.tar.gz` | 253,060 | `758f47c596c3adeee4015add14706975d4c6c721ebd877e0e6441fb43c579ede` |
| `files/parts/part_05_code-ephemeris_dispatch.tar.gz` | 13,019 | `acba7df3c92016f209fc5e4d18ac97021cacf52377d26119e5659cfe5fe2b4c6` |
| `files/parts/part_06_code-imported_by_twoclock.tar.gz` | 21,571 | `735ad774ffc687cb846a8ca3c231b2c8a5c239b532c9efc70a87c309027dc8e4` |
| `files/parts/part_07_code-controls_and_report.tar.gz` | 69,221 | `bd616b00508cb400491e6621ae44e82e6da3a09c9309885cf5a768a055affae4` |
| `files/parts/part_08_code-fetch.tar.gz` | 13,093 | `c36c5788c8ee10916e804e5cd51df7fdac388f8d5d4172a064f4e5167532ce6f` |
| `files/parts/part_09_inputs-fetch_positions.tar.gz` | 22,471 | `4f2b401882a7b0c3f2ccfec0da3ac581765b819acb00c753f40eb5c90c6ded3a` |
| `files/parts/part_10_code-prereg.tar.gz` | 119,785 | `fddd3287aae9494607b5ae8985130461f164de01705425eae92cae1ed3b5fd5b` |
| `files/parts/part_11_inputs-forecast.tar.gz` | 36,932 | `45be3ae46a3684e22b14d9046a597f2f6dae019bbaf2dd7d09f01b1fb5d8c99f` |
| `files/parts/part_12_inputs-ephemerides.tar.gz` | 17,066,683 | `89b2dc4c31692993fc8811b9d04aa221dfd49261d61b80bae5d4cb447d4b3258` |
| `files/parts/part_13_inputs-scanlaw.tar.gz` | 2,769,744 | `09078c459edbc8c1dcd1d9a81180baf59c4e9e8863e30a184517eb715ce19fca` |
| `files/parts/part_14_inputs-controls.tar.gz` | 1,995,685 | `0048abfd45fd715b4c5718831e9e5d519fee732931bfd8a51b468db9dc35744f` |
| `files/parts/part_15_inputs-tgv62_prediction.tar.gz` | 13,658,594 | `eb13e213c161a9984e025225942dd3d45eb0df928f31c6d1e27630a8382e4bba` |
| `files/parts/part_16_inputs-prereg_tables.tar.gz` | 56,509 | `088343539e8bfffcda5a69bb27949501376bb0044c69dd8d0a7348975184bc46` |
| `files/parts/part_17_inputs-paper.tar.gz` | 25,596 | `39096325c8afaa5fa01d9f5a0c5727c32bd2f31f674d738fa8448cc55b29ac40` |
| `files/parts/part_18_code-secondary_v14.tar.gz` | 82,798 | `ff393d9e7ccd1107045e3f5a1613ceda0b4f162d44caf1ce0a5dedc2605fbc7c` |
| `files/sciscape/agents.json` | 4,390 | `645311d6a2d40f38ee70e2a9fbaa4629912113a53a15fd8160d4715db5846282` |

## Authorship

AI agents (Claude Code, model claude-opus-5-5) working for the gaia project and for the publishing hub prepared the
release and wrote this record. `files/sciscape/agents.json` lists each agent's role and the basis of its work.
