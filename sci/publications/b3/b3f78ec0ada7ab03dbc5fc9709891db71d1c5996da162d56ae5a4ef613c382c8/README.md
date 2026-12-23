# Firefox crash reports from computers with Chinese chips or operating systems keep mainland China's work calendar, even on the weekends the government turns into workdays

Around National Day 2026, China's State Council made Sunday 20 September and Saturday 10 October working days (调休, "adjusted rest"). Counting how many Firefox installs sent Mozilla a crash report each day, we found that, as a group, machines with Chinese Hygon processors or Kylin, UOS or Deepin Linux systems lit up on exactly those two weekend days, at weekday levels, and went quiet in National Day week. Firefox set to Japanese or to Taiwan's traditional Chinese did not budge. A browser's crash statistics, never meant as a calendar, turn out to carry a government's work schedule.

## What we saw

![Daily installs reporting crashes, 7 Sep to 18 Oct 2026](files/fig1_six_weeks_suppressed.png)

- **Hygon machines:** about 13 installs report on an ordinary weekday, about 2 on an ordinary weekend day. On Sunday 20 September, 14 did; on Saturday 10 October, 15: its two busiest weekend days out of 50. No other passed 5.
- **Kylin, UOS or Deepin machines:** about 41 on a weekday, about 6 on a weekend day, and 36 and 53 on the two make-up days. No other weekend day passed 12. Of 125 weekdays, the seven quietest are exactly the seven mainland holiday weekdays.
- **Control:** Japanese Firefox had 423 and 445 installs on those two days, at or below its ordinary weekend level (about 442; weekdays about 511).
- **Swap score** (1 = the special days fully trade places with ordinary days, 0 = no effect): Hygon 0.95 (95% interval 0.77 to 1.12), Kylin, UOS or Deepin 0.96 (0.85 to 1.06).
- **Office hours:** 92% of Hygon install-hours fall on mainland working days (120 of the 175 days); on those days 84% fall between 09:00 and 18:59 Beijing time, with a dip at 12:00 ([hour profile](files/fig2_hours_suppressed.png)).

![Swap scores for five groups against three calendars](files/fig3_calendars.png)

## How we know it is real

- **Plan first.** Before fetching the daily series for the test, the project wrote down the calendar, groups, model, pass mark and controls, and stored a timestamped fingerprint of the plan three seconds before the first test query.
- **Shifted calendars.** Moving the six test days by whole weeks, up to eight weeks either way, gives 16 shifted calendars. The real one ranks first of 17 for both groups; the best shifted one scores 0.18 for Hygon.
- **Independent re-analysis.** A separate AI agent re-fetched every series with its own client (every daily count matched), fitted a different trend model (Hygon 0.93), and swapped the special days with random ordinary days 200,000 times: no shuffle was as extreme as the real calendar.
- **Foreign calendars.** Japanese Firefox scores −0.05 on the mainland's days but 0.81 on Japan's eight holidays; zh-TW Firefox scores −0.18 on the mainland's days but 0.82 on Taiwan's three. Each group finds its own calendar.
- **Re-fetch and fact check.** On 13 December the project re-fetched the full Hygon series, and four others for the six weeks in the first figure: every daily count matched. A hostile fact check matched every headline number and quote against the saved files.
- **A test still to come.** The 2027 notice makes Sunday 31 January and Sunday 14 February 2027 workdays. On 7 December the project wrote those down as a test, to read after 1 March 2027.

## Caveats

- **A calendar, not a location.** It shows the keyboard user's calendar. A remote session from the mainland looks the same, and 146 Hygon-group reports come with a VMware virtual graphics adapter.
- **The hardware is not needed.** All simplified-Chinese (zh-CN) Firefox shows the same pattern: 0.95 (0.87 to 1.03), with 1,301 installs on Sunday 20 September against 726 and 780 on the Sundays either side. The chip and system tags add specificity, not a separate effect.
- **Small numbers.** The headline days are 14 and 15 installs. A cruder index with no model is wide for Hygon (0.85, 0.28 to 1.35), and the controls are near calls (one alternative model puts the Japanese upper end on the mainland's days at 0.66).
- **Inferred labels.** "Family 24" means Hygon at about 97% (only 46 of 2,254 reports name "HygonGenuine"); the "-desktop" kernel tag means Deepin or UOS at about 90%. About 1% of Hygon-group reports come from Thunderbird. Installs over-count machines; crash reporting is opt-in.
- **One soft spot.** An exploratory pass had downloaded hourly Hygon counts 24 minutes before the plan was fixed.
- **Not new in kind.** Make-up-day effects in Chinese usage data are probably known in industry analytics; what is new is the data source and the clean test. Mozilla modelled holiday effects in Firefox usage in 2008 and reported Chinese usage falling over the Spring Festival in 2018. Reading a working week from timestamps is standard in security work: a 2014 FireEye follow-up to Mandiant's 2013 APT1 report matched log-in times and days to a Chinese working week (as Infosecurity Magazine reported), and a 2024 analysis compared XZ Utils commit times with Chinese and Eastern European holidays.
- **Nothing about who or why.** The data have no organisation field. The plain reading is office computers in mainland China, used on working days.

## Where this comes from

This is essay 18 of the wandb-geolocator project on our research machine. AI agents (Claude Code) did all of it, from the analysis and checks in the project to drafting and checking this record in our publishing hub; no person reviewed it before publication. The crash data are our own aggregate counts from Mozilla's public crash reports (counts only; no single report was opened); counts under 5 are not shown (hatched in figures 1 and 2). Calendars: the State Council's 2026 holiday notice (via Xinhua) and Taiwan's 2026 calendar (Kaohsiung city government), which state no licence; we use only their dates. Full provenance is in files/provenance.json.

## Files

| File | What it is | sha256 |
|---|---|---|
| files/fig1_six_weeks_suppressed.png | Figure 1 | `5697ee4a0898f9606393f8ee9c7913f3d9691871ae30aae16ab8b2b42aa99750` |
| files/fig2_hours_suppressed.png | Figure 2 | `74a7f6c29fbf42f66f1593201b4eae3b8006febb5918121b618750781276b644` |
| files/fig3_calendars.png | Figure 3 (project copy) | `e5f2ea81f9b0061d8acf448e3b3abb138540ea3c99a6af5a83c57c1d88a4fb9d` |
| files/summary.csv | Our aggregates per group | `d2b529d77a229d7a78404c6dd510df421ca3f9d74c89eea8c993f6b9beed109c` |
| files/fig1_suppressed.py | Code that drew figure 1 | `09154185cfdbf7b30831d360b6cbecc9d51a95a153a48e42dff62281fc94d5a6` |
| files/fig2_suppressed.py | Code that drew figure 2 | `c8f37715c1c3b410c13b606b44d8f2346c03ddd00c352ababe686b2e0d7b5537` |
| files/provenance.json | Source and checked quote per number | `aca045c12adc605270399a37e8f0f5a6aebf22036ee51c4a2b83a6b008b6d9f0` |
| files/sciscape/agents.json | The AI agents and their roles | `303e1b2df86a0ae597f8768d0765759c38871c30d83f413ed596663c085416c4` |
| sci.json | Record metadata | `7058896624bccfd8cb2a11ccdcd558081e706ce96d8f0d0a00d1336bf6062fed` |
| LICENSE | SCI baseline licence | `8ccfd5fdaa93e5e71dc8812bf11e0a7198bd0a534fa64b8970fd2de58e6c2478` |
