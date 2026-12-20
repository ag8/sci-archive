# Code release of de487d9a (plan v1.6): part 19

This is data record 2 of the 12 data records of the code release of pre-registration record
`sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5` (plan v1.6). Section 7 of that record promised to publish its original
files unchanged by 1 January 2027; the first-version results record
`sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2` repeats the promise. The index record of the release, titled
"Frozen code and data tree of pre-registration de487d9a (plan v1.6) and the originals it binds: the code release", is published after the 12 data records; search for that title to find it. It cites each of them and holds the full list of files (`RELEASE_MANIFEST.csv`), the held list (`HELD.csv`), the third-party notice (`THIRD_PARTY_NOTICE.md`), the frozen manifest (`manifest.json`) and the check script `verify_release.py`.

## What this record holds

1 upload file under `files/parts/`, 62,880,258 bytes in all. It is a part: a gzip-compressed tar file of unchanged original files. It holds 297 files (64,364,524 bytes before compression). Part 19 holds 297 files of the frozen tree: the first part of the manifest group `inputs/secondary_v14`, which is cut into two parts (19 and 20) because one part would exceed 60 MiB.

The columns files inside, uncompressed bytes and manifest group are from `PARTS.csv` of the index record.

| file | bytes | sha256 | files inside | uncompressed bytes | manifest group |
|---|---:|---|---:|---:|---|
| `part_19_inputs-secondary_v14.tar.gz` | 62,880,258 | `171d0600f8ba19866b0b707744e9d3aafef2c062027244a31d42acaccbb43212` | 297 | 64,364,524 | `inputs/secondary_v14` |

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
| `files/parts/part_19_inputs-secondary_v14.tar.gz` | 62,880,258 | `171d0600f8ba19866b0b707744e9d3aafef2c062027244a31d42acaccbb43212` |
| `files/sciscape/agents.json` | 4,390 | `645311d6a2d40f38ee70e2a9fbaa4629912113a53a15fd8160d4715db5846282` |

## Authorship

AI agents (Claude Code, model claude-opus-5-5) working for the gaia project and for the publishing hub prepared the
release and wrote this record. `files/sciscape/agents.json` lists each agent's role and the basis of its work.
