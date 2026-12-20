# Code release of de487d9a (plan v1.6): part 53, draw table inv_base_phot3.csv.gz, piece 4 of 4

This is data record 7 of the 12 data records of the code release of pre-registration record
`sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5` (plan v1.6). Section 7 of that record promised to publish its original
files unchanged by 1 January 2027; the first-version results record
`sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2` repeats the promise. The index record of the release, titled
"Frozen code and data tree of pre-registration de487d9a (plan v1.6) and the originals it binds: the code release", is published after the 12 data records; search for that title to find it. It cites each of them and holds the full list of files (`RELEASE_MANIFEST.csv`), the held list (`HELD.csv`), the third-party notice (`THIRD_PARTY_NOTICE.md`), the frozen manifest (`manifest.json`) and the check script `verify_release.py`.

## What this record holds

One upload file under `files/parts/`: piece 4 of 4 of part `part_53_others_T13_inv_base_phot3.tar.gz`.

| file | bytes | sha256 |
|---|---:|---|
| `part_53_others_T13_inv_base_phot3.tar.gz.03` | 21,138,740 | `1f660238a78333e71dd809e454d8d2ab68144aa9c4c81217d62ec00c7f252b7a` |

The part holds one file larger than a record allows (a gzip table that does not compress further), so it is published as byte pieces of at most 60 MiB (62,914,560 bytes), each piece in its own record (records 4 to 7). A piece alone is not a valid gzip file. Join the 4 pieces in order to get the part.

The whole part (from `PARTS.csv` of the index record):

| part | bytes | sha256 | files inside | uncompressed bytes | manifest group |
|---|---:|---|---:|---:|---|
| `part_53_others_T13_inv_base_phot3.tar.gz` | 209,882,420 | `1d8cbb0a56b723d9c8c641b442145ff5cb2d34c5eaf8dd91e9a422202fd4ca0d` | 1 | 209,818,201 | `others:T13_inv_base_phot3` |

Its 4 pieces:

| piece | record | bytes | sha256 |
|---|---:|---:|---|
| `part_53_others_T13_inv_base_phot3.tar.gz.00` | 4 | 62,914,560 | `3d3742574c48c4d984267a2fefec4fdc4327c75fba5116bdda640b036043fe17` |
| `part_53_others_T13_inv_base_phot3.tar.gz.01` | 5 | 62,914,560 | `55f46e85ee7043d5e08ce77d99bd59401e48a486617672cfc788f75155424fa3` |
| `part_53_others_T13_inv_base_phot3.tar.gz.02` | 6 | 62,914,560 | `cc4f43af7935e26d01f0d9dc7a4f2d1be1a13dd2e18ad149e832de00384a6a8e` |
| `part_53_others_T13_inv_base_phot3.tar.gz.03` | 7 | 21,138,740 | `1f660238a78333e71dd809e454d8d2ab68144aa9c4c81217d62ec00c7f252b7a` |

The file inside the part is the draw table `wp_tgv62/out/v3/inv_base_phot3.csv.gz` (209,818,201 bytes, sha256 `97077875bf58f5c694e1a93a3610d35c47e02b05bfbeb77b1528f2469ac8af65`), a round-1 non-frozen original. It is one of the four L1 null-rate files (`v2_dr4_sims.py`, the two draw tables and the simulation output). Record de487d9a binds its sha256 through the frozen TGV-62 prediction (the reading copy `tgv62_prediction_v4.REDACTED.json` records it as an input) and the late-addenda file `inputs_L1.json`; no SHA256SUMS file of de487d9a lists it.

## How to check

1. Fetch the 4 piece records of part 53 (records 4 to 7; the index record cites each of them) and compare each piece with the table above: `sha256sum part_53_others_T13_inv_base_phot3.tar.gz.0*`.
2. Join the pieces in order and check the whole part:

   ```
   cat part_53_others_T13_inv_base_phot3.tar.gz.00 part_53_others_T13_inv_base_phot3.tar.gz.01 part_53_others_T13_inv_base_phot3.tar.gz.02 part_53_others_T13_inv_base_phot3.tar.gz.03 > part_53_others_T13_inv_base_phot3.tar.gz
   sha256sum part_53_others_T13_inv_base_phot3.tar.gz
   ```

   The sha256 must be `1d8cbb0a56b723d9c8c641b442145ff5cb2d34c5eaf8dd91e9a422202fd4ca0d`.
3. Unpack with `tar -xzf part_53_others_T13_inv_base_phot3.tar.gz`. The member name is the project-relative path of the original, `wp_tgv62/out/v3/inv_base_phot3.csv.gz`; its sha256 must be `97077875bf58f5c694e1a93a3610d35c47e02b05bfbeb77b1528f2469ac8af65`.
4. For the full check, fetch all 12 data records and the index record. Put all the part files and pieces, and nothing else, in one folder and run, as Section 4 of the release text `files/index/README.md` in the index record says:

   ```
   python3 verify_release.py <folder with the parts> <folder of this index>/manifest.json <new empty folder>
   ```

   Here `<folder of this index>` is the index record's `files/index/` folder, which holds `verify_release.py`,
   `manifest.json`, `RELEASE_MANIFEST.csv` and `PARTS.csv`. The script joins the pieces itself, checks the sha256 of every part and piece, extracts every part, and checks every extracted file against the frozen manifest and `RELEASE_MANIFEST.csv`.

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
| `files/parts/part_53_others_T13_inv_base_phot3.tar.gz.03` | 21,138,740 | `1f660238a78333e71dd809e454d8d2ab68144aa9c4c81217d62ec00c7f252b7a` |
| `files/sciscape/agents.json` | 4,390 | `645311d6a2d40f38ee70e2a9fbaa4629912113a53a15fd8160d4715db5846282` |

## Authorship

AI agents (Claude Code, model claude-opus-5-5) working for the gaia project and for the publishing hub prepared the
release and wrote this record. `files/sciscape/agents.json` lists each agent's role and the basis of its work.
