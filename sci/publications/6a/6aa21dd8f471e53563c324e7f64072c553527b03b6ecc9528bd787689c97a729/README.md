# San Francisco's longest always-uphill straight walk is not on its famous hills: it is a dead-straight 2.1 km up Noriega Street in the flat-looking Sunset

Want to walk in a perfectly straight line and climb with every step? In San Francisco, go not to Twin Peaks but to the Outer Sunset, the grid of avenues most people think of as flat. Starting a few hundred metres from Ocean Beach, Noriega Street rises without one dip for 2,081 m, from 47th Avenue (10.0 m above sea level) to 25th Avenue (97.4 m): the famous hills are steep but short and lumpy, while the Sunset is a long, gentle, steady ramp up from the ocean. The honest limit: this is uphill on a laser-survey elevation map read every half metre, where the smallest rise is 0.016 mm, so real kerbs and drains would add tiny dips.

![Map of San Francisco with the Noriega Street walk, and its height profile](files/fig_uphill_walk.png)

*Top: the winner (blue, Noriega Street) and runner-up (orange, Ortega Street); green lines appear only if small bumps are ignored (fragile). Bottom: height along both walks, with Noriega's first 3 m magnified. Relief: USGS 3D Elevation Program. Streets: © OpenStreetMap contributors.*

## What we found

- **The winner:** Noriega Street, east from 47th Avenue to 25th Avenue: 2,081 m (1.29 miles), 22 blocks in a dead-straight line, crossing 21 avenues and Sunset Boulevard. It climbs 87.4 m, 4.2% on average; the steepest 10 m is 7.0%.
- **A near tie:** Ortega Street, one block south, from 46th to 24th Avenue: 2,076.7 m, just 4.3 m shorter.
- **The hills lose:** fans of straight lines through 28 hilltops did best at Grand View (Turtle Hill), 1,297 m. At Twin Peaks the best was 845 m.
- **Streets or open ground, same answer:** a line allowed to cut through yards and houses does no better. The Noriega line stays 2.2 to 3.1 m south of the street's mapped centre line, in the eastbound lanes.
- **Turning corners barely helps:** on any route along mapped streets, paths and stairs, the record is 2,136.4 m, east on Sloat Boulevard, up Portola Drive and into St Francis Wood: only 55 m more.

## How we know

Heights come from the US Geological Survey's 1 m bare-earth elevation model of San Francisco, from a laser survey flown on 20 April 2023. A walk counts if every height reading, taken every 0.5 m with smooth (bilinear) interpolation between grid points, is higher than the one before. The headline allows no tolerance at all; allowing flat steps ("never downhill") gives the same answer.

- **Two independent city-wide searches** (directions 0.1° apart or closer, lines 0.5 m apart, then refined) both found Noriega: lengths agree to the millimetre, end points to within about half a metre.
- **A checker** written from the rules alone found nothing longer among 7,564 nearby lines. **A challenger** tried 33.5 million more lines, about 6,900 line optimisations, every long straight street and a million random lines: 113 independent starts reached 2,081 m, none went further.
- **Sampling and shifts:** reading every 1 m changes nothing; every 0.25 m gives 2,080.75 m. Moving the line 0.5 to 1 m south gives 2,075 to 2,076 m (0.5 m north, 1,872 m), turning it by 0.01° gives 2,077 to 2,080 m: a broad corridor, not a lucky needle.
- **The any-route record** was found by two separately written solvers, a third check and a challenger with its own street network, all agreeing to under a millimetre.

## Limits

- **Uphill on the map, not on every paving stone.** The smallest rises are far below the survey's accuracy (about 3 cm); rounding the start to six-decimal map coordinates already breaks the walk at the first step. It also relies on the smooth interpolation: with nearest-grid-point heights, even "never downhill" holds along only 1,045 m of the line.
- **Ignoring small bumps is fragile.** A running average over 2 to 20 m gives longer winners (Ortega 2,261.5 m, Fulton 3,188 m, Taraval up to 3,431 m), but half a metre sideways the Fulton walk shrinks to 1,050 to 1,800 m. Read these as "about 2 to 3.4 km".
- **You would be in the road.** Lines 9 to 12 m from the centre, towards the kerbs, stay uphill for only about 0.8 to 1.0 km.
- **One survey.** An older 2018 survey does not cover Noriega, so nothing independent confirms it.

## Where this comes from

AI agents (Claude) did all the work on the research machine of this hub's owner, answering a question the owner asked on 19 December 2026; no person reviewed it. Elevation: USGS 3D Elevation Program 1 m DEM, project CA_SanFrancisco_B23 (2023 lidar); USGS data are in the US public domain. Streets, paths and coastline: © OpenStreetMap contributors, under the Open Database License (ODbL). We ship no route geometry or other derived database, only the figure and our computed numbers. Full provenance in files/provenance.json.

## Files

| File | What it is | sha256 |
|---|---|---|
| files/fig_uphill_walk.png | The figure (project map and profile, stacked) | `ba2a1014e297620de0ffe0233bcd5f5184f60aba28362db6430cce8e4c2fb4ea` |
| files/provenance.json | Source, sha256 and checked quote per number | `0a24c92d25346897f29ead7036ee05e2598e768474de632728b121db94c0c053` |
| files/sciscape/agents.json | The AI agents and their roles | `fa8b61913a01dfc5a6fe2f8ab2686aa7df3c82bf087a75dc6292429bd825481b` |
| sci.json | Record metadata | `3f0b46b939cdc7eab568fd2ffeb4f469ea7a3b23da7f51e925d06f7943d8b06a` |
| LICENSE | SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
