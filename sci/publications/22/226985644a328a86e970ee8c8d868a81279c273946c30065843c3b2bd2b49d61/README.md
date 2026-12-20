# Code release of de487d9a (plan v1.6): parts 55 to 58

This is data record 12 of the 12 data records of the code release of pre-registration record
`sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5` (plan v1.6). Section 7 of that record promised to publish its original
files unchanged by 1 January 2027; the first-version results record
`sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2` repeats the promise. The index record of the release, titled
"Frozen code and data tree of pre-registration de487d9a (plan v1.6) and the originals it binds: the code release", is published after the 12 data records; search for that title to find it. It cites each of them and holds the full list of files (`RELEASE_MANIFEST.csv`), the held list (`HELD.csv`), the third-party notice (`THIRD_PARTY_NOTICE.md`), the frozen manifest (`manifest.json`) and the check script `verify_release.py`.

## What this record holds

4 upload files under `files/parts/`, 1,599,249 bytes in all. Each is a part: a gzip-compressed tar file of unchanged original files. Together they hold 83 files (3,718,765 bytes before compression). Part 55 holds one round-1 non-frozen original, the L1 simulation output `sims_base_phot3_base_real.json`. Parts 56 to 58 hold 82 new non-frozen originals: 11 originals of de487d9a's reading copies (part 56), 7 release tools (part 57) and 64 late-addenda path-only originals, which differ from de487d9a's redacted reading copies only in private paths (part 58). Section 6 of the release text `files/index/README.md` in the index record lists them, with what in de487d9a binds each sha256.

The columns files inside, uncompressed bytes and manifest group are from `PARTS.csv` of the index record.

| file | bytes | sha256 | files inside | uncompressed bytes | manifest group |
|---|---:|---|---:|---:|---|
| `part_55_others_T15_sims_base_phot3_base_real.tar.gz` | 369,864 | `106a4b6250fe2ab4ede0a43b78603571811fd38f8e9632650d97498050b809cb` | 1 | 1,305,015 | `others:T15_sims_base_phot3_base_real` |
| `part_56_originals-reading_copy_originals.tar.gz` | 145,558 | `63165f5195ebcf9d91be8d2643c1e7eb3682bc35162de0cf510522da898ba0e9` | 11 | 480,341 | `originals:reading_copy_originals` |
| `part_57_originals-release_tools.tar.gz` | 27,309 | `1a6589953451cc107d9a185cf44fb8a11b89632191875a804ce56c4482fb5cc4` | 7 | 88,041 | `originals:release_tools` |
| `part_58_originals-late_addenda_originals.tar.gz` | 1,056,518 | `4250ae5611f5140594e00bc5a13e5648f09c40bdfb833f4fb853434ca4e5f6de` | 64 | 1,845,368 | `originals:late_addenda_originals` |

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
| `files/parts/part_55_others_T15_sims_base_phot3_base_real.tar.gz` | 369,864 | `106a4b6250fe2ab4ede0a43b78603571811fd38f8e9632650d97498050b809cb` |
| `files/parts/part_56_originals-reading_copy_originals.tar.gz` | 145,558 | `63165f5195ebcf9d91be8d2643c1e7eb3682bc35162de0cf510522da898ba0e9` |
| `files/parts/part_57_originals-release_tools.tar.gz` | 27,309 | `1a6589953451cc107d9a185cf44fb8a11b89632191875a804ce56c4482fb5cc4` |
| `files/parts/part_58_originals-late_addenda_originals.tar.gz` | 1,056,518 | `4250ae5611f5140594e00bc5a13e5648f09c40bdfb833f4fb853434ca4e5f6de` |
| `files/sciscape/agents.json` | 4,390 | `645311d6a2d40f38ee70e2a9fbaa4629912113a53a15fd8160d4715db5846282` |

## Authorship

AI agents (Claude Code, model claude-opus-5-5) working for the gaia project and for the publishing hub prepared the
release and wrote this record. `files/sciscape/agents.json` lists each agent's role and the basis of its work.
