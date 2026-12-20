# Code release of de487d9a (plan v1.6): parts 20 to 52

This is data record 3 of the 12 data records of the code release of pre-registration record
`sci:sha256:de487d9ae7d6256d8b88e23fe5eed1ad80eeca897f10613bcfb220514d9823a5` (plan v1.6). Section 7 of that record promised to publish its original
files unchanged by 1 January 2027; the first-version results record
`sci:sha256:63d506861c806860868d35ad342e54c5a67ec5a6a066116502734b6365672ed2` repeats the promise. The index record of the release, titled
"Frozen code and data tree of pre-registration de487d9a (plan v1.6) and the originals it binds: the code release", is published after the 12 data records; search for that title to find it. It cites each of them and holds the full list of files (`RELEASE_MANIFEST.csv`), the held list (`HELD.csv`), the third-party notice (`THIRD_PARTY_NOTICE.md`), the frozen manifest (`manifest.json`) and the check script `verify_release.py`.

## What this record holds

33 upload files under `files/parts/`, 45,825,070 bytes in all. Each is a part: a gzip-compressed tar file of unchanged original files. Together they hold 498 files (62,008,443 bytes before compression). Parts 20 to 41 hold 487 files of the frozen tree, one manifest group per part (part 20 is the second part of the group `inputs/secondary_v14`). Parts 42 to 52 each hold one round-1 non-frozen original: the deviation log `prereg/deviations_log.csv` as de487d9a bound it (1,204 bytes, 2 December 2026; part 42), six release-tool shell scripts (parts 43 to 48), three release-tool Python scripts (parts 49 to 51) and the L1 simulation script `v2_dr4_sims.py` (part 52). Section 6 of the release text `files/index/README.md` in the index record gives each original's path, bytes, sha256 and what in de487d9a binds it.

The columns files inside, uncompressed bytes and manifest group are from `PARTS.csv` of the index record.

| file | bytes | sha256 | files inside | uncompressed bytes | manifest group |
|---|---:|---|---:|---:|---|
| `part_20_inputs-secondary_v14.tar.gz` | 13,389,033 | `9297198ccf1d264dcd7e39c3272d47f0faa9cbfa8e5a0af13717bcebc2c6f90c` | 47 | 13,436,557 | `inputs/secondary_v14` |
| `part_21_code-binding_v15.tar.gz` | 92,221 | `cdc4bf6a2ea00cf5930465ad44a882f8731cd3b2ec52b2aed60a6491c3e246db` | 19 | 274,848 | `code/binding_v15` |
| `part_22_inputs-binding_v15.tar.gz` | 880,713 | `3cf690126cb72d076cdc22889f679f3317726b5173d88c45d12dddfc922c2ae4` | 134 | 2,899,879 | `inputs/binding_v15` |
| `part_23_inputs-h9_v15.tar.gz` | 176,684 | `9848562ee9690d63db596333a256e37173a8462089a5aa7c508f90af04de97a4` | 35 | 688,323 | `inputs/h9_v15` |
| `part_24_code-h8_v15.tar.gz` | 51,290 | `d04802fff0dad082437fd5aa2d7a427740339f045fa1dcf1e7336be3f92df3a8` | 19 | 160,939 | `code/h8_v15` |
| `part_25_inputs-h8_forecasts_v15.tar.gz` | 147,853 | `311743ee0b80f77e207b28218a20442945af9e887ba8d7f6896626a9a9758c31` | 31 | 527,534 | `inputs/h8_forecasts_v15` |
| `part_26_code-ebcensus_release_v15.tar.gz` | 484,368 | `48dc71b22f8598c2a0dfbe13114c495249266340f46548b947b5c2d99e0efaaf` | 47 | 806,139 | `code/ebcensus_release_v15` |
| `part_27_code-ebcensus_frozen_lane.tar.gz` | 4,269 | `4f8070f2e74db4a839146d157c1adb0ecc0f33d39b84a7a8614f2fdfce065bac` | 2 | 9,642 | `code/ebcensus_frozen_lane` |
| `part_28_code-census_calib_sim.tar.gz` | 9,938 | `77cfd775bb84b4ef6809bdb08514d3080e6babbec37b141d9deed4efe0f53398` | 2 | 28,923 | `code/census_calib_sim` |
| `part_29_inputs-ebcensus_v15.tar.gz` | 158,066 | `f4d8a5f0da438026c919bb0295f800c59fd2fd58c0ec66f9235e35dc7da686c9` | 20 | 371,440 | `inputs/ebcensus_v15` |
| `part_30_code-wp_census.tar.gz` | 36,085 | `893d81abbf82c83ae4169f179115474af50dd2c113cfebed0fa14049ce69434b` | 16 | 115,164 | `code/wp_census` |
| `part_31_code-darkscreen.tar.gz` | 14,049 | `ba0ed874cb467cf6c57a3ad4ebd7c349dee5ca19f0e32e4f75cf65d16e4aff39` | 2 | 39,763 | `code/darkscreen` |
| `part_32_inputs-darkscreen.tar.gz` | 1,079 | `1d47d12cfed2a90f27145db0e95f890434941296c5da8b65a15973b53e481750` | 1 | 2,744 | `inputs/darkscreen` |
| `part_33_code-secondary_v15.tar.gz` | 46,576 | `ae88c527c3623b6afabc239ba2af675e23f4cba90abab33d5d9708d9d0b49156` | 18 | 137,243 | `code/secondary_v15` |
| `part_34_inputs-secondary_v15.tar.gz` | 10,177 | `79527d8e7002b1b20244add263b3d67beb7a777e2bc55d20f3244b8cf87181b7` | 7 | 32,295 | `inputs/secondary_v15` |
| `part_35_dataplan_v15.tar.gz` | 23,187,778 | `2aa7e0973c12be4fc935fa4fd409335d7e845301f3b3f43390eae11b366e6568` | 31 | 29,442,007 | `dataplan_v15` |
| `part_36_inputs-integrate_v15.tar.gz` | 2,783 | `8a091fbb7a0868ae130723eacbb2f9fe98765f00147eceaadc8be98388019c0d` | 1 | 5,810 | `inputs/integrate_v15` |
| `part_37_secondary_quasar_v15.tar.gz` | 7,024,697 | `b55a191a7a18525bc6791a48312fc3f1af4460c75375dd0335e3d07850446be8` | 45 | 12,730,605 | `secondary_quasar_v15` |
| `part_38_inputs-lane_base_texts_v15.tar.gz` | 16,991 | `e5b5bf7779e94c82cb89cef144e97adeaf34d82e79c552e2b349993fc6225627` | 5 | 36,780 | `inputs/lane_base_texts_v15` |
| `part_39_inputs-fix_v15.tar.gz` | 2,910 | `ff716f467642d26bf97ed7e274c4b9c76c13e774450d6959ef197de40b2274a1` | 1 | 6,036 | `inputs/fix_v15` |
| `part_40_code-secondary_v16.tar.gz` | 3,624 | `e00483cea3f076aff8114a20c03def992fe60ecb2d756b092b47ed306571067d` | 1 | 8,537 | `code/secondary_v16` |
| `part_41_inputs-v16.tar.gz` | 10,692 | `d47c7d8c2b0fc0feaa717d10ce4a2e4fea4a5040394537baac4a5059c45691d2` | 3 | 31,383 | `inputs/v16` |
| `part_42_others_T01_deviations_log.tar.gz` | 885 | `2adf35b1f4cda63d9d14d2046b01533b2adc5b70563d88bbd606837eb5df2d67` | 1 | 1,204 | `others:T01_deviations_log` |
| `part_43_others_T02_census_split.tar.gz` | 1,600 | `4725275f401f48e10dd5de8a255c2ff7517e89312d257a24b2075070aafa1f68` | 1 | 2,871 | `others:T02_census_split` |
| `part_44_others_T03_chain_binding.tar.gz` | 3,833 | `876713c849de543340c89fa96d25dd1a6f733affdbd8f7c7fafc76028dfbb22d` | 1 | 9,066 | `others:T03_chain_binding` |
| `part_45_others_T04_h8_release.tar.gz` | 1,876 | `ee521689ea9e9a79f851aa0dfc6132d4a5d8c87625f5a78beda3c34556bc5b29` | 1 | 3,408 | `others:T04_h8_release` |
| `part_46_others_T05_h9_release.tar.gz` | 2,082 | `5aad480ef010712dc1e07cdbeb14feb4722d6e6d76d7b7182a42e9bb572040a5` | 1 | 4,518 | `others:T05_h9_release` |
| `part_47_others_T06_import_binding.tar.gz` | 4,715 | `39aa3aaa177f7029c3687fafba6b656489f00cca16ae751e5e35abdb7c8937b3` | 1 | 12,306 | `others:T06_import_binding` |
| `part_48_others_T07_stage09.tar.gz` | 2,647 | `73f06a12126299ac2a5915582f5ef4e169f3927e4b5dd5661980b700908192c0` | 1 | 5,790 | `others:T07_stage09` |
| `part_49_others_T08_linklist_follow.tar.gz` | 21,552 | `a0b01ab3f2ac70b631426506af56facd7dc36212fb23946b6a46f44ad730a1a5` | 1 | 70,497 | `others:T08_linklist_follow` |
| `part_50_others_T09_linklist_detect.tar.gz` | 10,175 | `0ecbeaf19639a50b206f534de0736da325be20334bb31c2d58bc20fd7d988138` | 1 | 30,094 | `others:T09_linklist_detect` |
| `part_51_others_T10_ph6_ops.tar.gz` | 18,667 | `ecb89ad2cb14b274a86d7bb65e26a66b43c447a234e15b8b0ad713d7ef319317` | 1 | 63,673 | `others:T10_ph6_ops` |
| `part_52_others_T12_v2_dr4_sims.tar.gz` | 5,162 | `967556c8d0f45f69ba153f4bd39060b0bfe4e7b019d37822e1d6ca2023560b18` | 1 | 12,425 | `others:T12_v2_dr4_sims` |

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
| `files/parts/part_20_inputs-secondary_v14.tar.gz` | 13,389,033 | `9297198ccf1d264dcd7e39c3272d47f0faa9cbfa8e5a0af13717bcebc2c6f90c` |
| `files/parts/part_21_code-binding_v15.tar.gz` | 92,221 | `cdc4bf6a2ea00cf5930465ad44a882f8731cd3b2ec52b2aed60a6491c3e246db` |
| `files/parts/part_22_inputs-binding_v15.tar.gz` | 880,713 | `3cf690126cb72d076cdc22889f679f3317726b5173d88c45d12dddfc922c2ae4` |
| `files/parts/part_23_inputs-h9_v15.tar.gz` | 176,684 | `9848562ee9690d63db596333a256e37173a8462089a5aa7c508f90af04de97a4` |
| `files/parts/part_24_code-h8_v15.tar.gz` | 51,290 | `d04802fff0dad082437fd5aa2d7a427740339f045fa1dcf1e7336be3f92df3a8` |
| `files/parts/part_25_inputs-h8_forecasts_v15.tar.gz` | 147,853 | `311743ee0b80f77e207b28218a20442945af9e887ba8d7f6896626a9a9758c31` |
| `files/parts/part_26_code-ebcensus_release_v15.tar.gz` | 484,368 | `48dc71b22f8598c2a0dfbe13114c495249266340f46548b947b5c2d99e0efaaf` |
| `files/parts/part_27_code-ebcensus_frozen_lane.tar.gz` | 4,269 | `4f8070f2e74db4a839146d157c1adb0ecc0f33d39b84a7a8614f2fdfce065bac` |
| `files/parts/part_28_code-census_calib_sim.tar.gz` | 9,938 | `77cfd775bb84b4ef6809bdb08514d3080e6babbec37b141d9deed4efe0f53398` |
| `files/parts/part_29_inputs-ebcensus_v15.tar.gz` | 158,066 | `f4d8a5f0da438026c919bb0295f800c59fd2fd58c0ec66f9235e35dc7da686c9` |
| `files/parts/part_30_code-wp_census.tar.gz` | 36,085 | `893d81abbf82c83ae4169f179115474af50dd2c113cfebed0fa14049ce69434b` |
| `files/parts/part_31_code-darkscreen.tar.gz` | 14,049 | `ba0ed874cb467cf6c57a3ad4ebd7c349dee5ca19f0e32e4f75cf65d16e4aff39` |
| `files/parts/part_32_inputs-darkscreen.tar.gz` | 1,079 | `1d47d12cfed2a90f27145db0e95f890434941296c5da8b65a15973b53e481750` |
| `files/parts/part_33_code-secondary_v15.tar.gz` | 46,576 | `ae88c527c3623b6afabc239ba2af675e23f4cba90abab33d5d9708d9d0b49156` |
| `files/parts/part_34_inputs-secondary_v15.tar.gz` | 10,177 | `79527d8e7002b1b20244add263b3d67beb7a777e2bc55d20f3244b8cf87181b7` |
| `files/parts/part_35_dataplan_v15.tar.gz` | 23,187,778 | `2aa7e0973c12be4fc935fa4fd409335d7e845301f3b3f43390eae11b366e6568` |
| `files/parts/part_36_inputs-integrate_v15.tar.gz` | 2,783 | `8a091fbb7a0868ae130723eacbb2f9fe98765f00147eceaadc8be98388019c0d` |
| `files/parts/part_37_secondary_quasar_v15.tar.gz` | 7,024,697 | `b55a191a7a18525bc6791a48312fc3f1af4460c75375dd0335e3d07850446be8` |
| `files/parts/part_38_inputs-lane_base_texts_v15.tar.gz` | 16,991 | `e5b5bf7779e94c82cb89cef144e97adeaf34d82e79c552e2b349993fc6225627` |
| `files/parts/part_39_inputs-fix_v15.tar.gz` | 2,910 | `ff716f467642d26bf97ed7e274c4b9c76c13e774450d6959ef197de40b2274a1` |
| `files/parts/part_40_code-secondary_v16.tar.gz` | 3,624 | `e00483cea3f076aff8114a20c03def992fe60ecb2d756b092b47ed306571067d` |
| `files/parts/part_41_inputs-v16.tar.gz` | 10,692 | `d47c7d8c2b0fc0feaa717d10ce4a2e4fea4a5040394537baac4a5059c45691d2` |
| `files/parts/part_42_others_T01_deviations_log.tar.gz` | 885 | `2adf35b1f4cda63d9d14d2046b01533b2adc5b70563d88bbd606837eb5df2d67` |
| `files/parts/part_43_others_T02_census_split.tar.gz` | 1,600 | `4725275f401f48e10dd5de8a255c2ff7517e89312d257a24b2075070aafa1f68` |
| `files/parts/part_44_others_T03_chain_binding.tar.gz` | 3,833 | `876713c849de543340c89fa96d25dd1a6f733affdbd8f7c7fafc76028dfbb22d` |
| `files/parts/part_45_others_T04_h8_release.tar.gz` | 1,876 | `ee521689ea9e9a79f851aa0dfc6132d4a5d8c87625f5a78beda3c34556bc5b29` |
| `files/parts/part_46_others_T05_h9_release.tar.gz` | 2,082 | `5aad480ef010712dc1e07cdbeb14feb4722d6e6d76d7b7182a42e9bb572040a5` |
| `files/parts/part_47_others_T06_import_binding.tar.gz` | 4,715 | `39aa3aaa177f7029c3687fafba6b656489f00cca16ae751e5e35abdb7c8937b3` |
| `files/parts/part_48_others_T07_stage09.tar.gz` | 2,647 | `73f06a12126299ac2a5915582f5ef4e169f3927e4b5dd5661980b700908192c0` |
| `files/parts/part_49_others_T08_linklist_follow.tar.gz` | 21,552 | `a0b01ab3f2ac70b631426506af56facd7dc36212fb23946b6a46f44ad730a1a5` |
| `files/parts/part_50_others_T09_linklist_detect.tar.gz` | 10,175 | `0ecbeaf19639a50b206f534de0736da325be20334bb31c2d58bc20fd7d988138` |
| `files/parts/part_51_others_T10_ph6_ops.tar.gz` | 18,667 | `ecb89ad2cb14b274a86d7bb65e26a66b43c447a234e15b8b0ad713d7ef319317` |
| `files/parts/part_52_others_T12_v2_dr4_sims.tar.gz` | 5,162 | `967556c8d0f45f69ba153f4bd39060b0bfe4e7b019d37822e1d6ca2023560b18` |
| `files/sciscape/agents.json` | 4,390 | `645311d6a2d40f38ee70e2a9fbaa4629912113a53a15fd8160d4715db5846282` |

## Authorship

AI agents (Claude Code, model claude-opus-5-5) working for the gaia project and for the publishing hub prepared the
release and wrote this record. `files/sciscape/agents.json` lists each agent's role and the basis of its work.
