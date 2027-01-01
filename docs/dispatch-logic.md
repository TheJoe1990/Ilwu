# How dispatch works (and what the model assumes)

Facts below came from a working B man and were checked against real days in `data/outcomes/`.
Each is marked **rule** (how the hall works) or **observed** (seen happen, may not always hold).
Nothing here assumes which job *you* want. Your preferences go in your own agent's config.

## The line

- **rule** A's are dispatched before B's, B's before casuals.
- **rule** Within a class: lowest logged hours goes first; the day's spin number breaks ties.
- **rule** Hours reset Saturday 00:00 (weekend) and Monday 00:00 (weekday). Weekend hours don't count against weekdays.
- **rule** Logged hours on a weekday day shift = hours worked − 2. Hustler: 8 worked, logs 6. Strad/top pick or supervisor: 8 + 2 OT, logs 8. Weekends and longshore holidays log full hours and pay OT.
- **rule** Once you go in, if there's work for you, you take it. So "which days to go in" is the only real choice.
- So a day off lowers your hours relative to everyone who worked, which moves you up the line on later days. Skipping a slow day can buy a better pick on a busy day.

## Who takes what

- **rule** A's can hold a ship job day to day. **rule** Monday is weekly yard hiring: A's take the house/yard strad and top-pick jobs for the week, so few skill jobs reach B's on a Monday.
- **observed** B's fill all skill jobs before unskilled ones (car ships, lashing). Only A's choose car shifts.
- **observed** Trucks (hustlers) at a terminal: B preferences split roughly evenly across WUT / Husky / Matson.
- **observed** Lashers on the board = a ship starting or finishing. Lashing and car ships soak up labor ahead of you, so lots of them improves your odds for other jobs.
- **rule** Reading the board: job counts are jobs open at the hall, already net of men coming "BACK" (A men holding the job from the previous day; B's don't hold). E.g. "10 BACK 6NEW 15 HUST" = 15 new hustler jobs to dispatch.
- "SV" on the board = supervisor. **rule** Supervisor jobs are dispatched at flex pick, before regular pick. **observed** Sometimes the dispatcher sends no B's at flex pick and hands SV jobs out at regular pick instead (2026-10-13). Treat an SV at regular pick as an anomaly; it isn't modeled.

- **rule** PCT (Evergreen) hires 4 strads per working crane. Matches the board: EVER ELITE 10-20 had 4 new gangs and 16 strads.
- **rule** Ships at WUT and Pier 4 (Husky) raise the chance of top-pick jobs.
- `UT` = utility truck: a yard hustler hired for house/yard work, not a ship. Same truck as a ship hustler, so it counts as a truck (skill) job, not a strad/top pick.
- Likely (agreed, not confirmed): `HS` = house, `SK/HS` = skilled house, `T/TAINER` = transtainer (yard crane). None counted as strad/top pick.
- Timebooks may log a UT shift as plain HUSTLER, so "HUSTLER" mixes ship and yard trucks. `STRAD` = strad, `T/PICK` = top pick, `HT`/`HUST` = hustler.

## Turnout

- **observed** Turnout drops on slow days. With 1 ship in port the parking lot was empty, the line went deep, and a 0-hr B with spin 174 of ~296 still got a strad. **Few ships does not mean worse odds.**
- **observed** Military work (e.g. P-7 military rail) lowers turnout: it can be extremely physical and many people avoid it, so more stay home when it is on the board.
- **observed** Light weekday boards run out early: 2026-10-14 (3 vessels at SSAT/WUT/EB1, no PCT or Husky, little house work) jobs ran out around 12 hrs, so a B at 14 hrs with spin 309 got nothing. One data point; that board was unusually light for a Wednesday.
- **observed** In a busy week nearly every B picks up hours: by Fri 10-23 only 2-3 Bs were at 0 and maybe one at 6, so skill reached 28 hrs. Cutoff hours depend on how much everyone else worked that week, not just on the day's board. The sim's flat show rate badly underestimates this (it guessed ~14 hrs).
- **observed** Busy Saturdays can run through the whole B list into casuals: everyone who shows works.
- **observed** PMA sheet (Aug–Sep 2026): active B's average ~30 paid hrs/week; ~10% of B's barely work.

## Terminals (Tacoma)

- PCT (Evergreen): a ship there runs lots of strads/top picks. The strongest single signal for skill jobs.
- Husky (P3/P4): some skill jobs. WUT: mostly hustlers. Matson/WST, EB1, T7, Blair: few skill jobs reaching B's.
- PCT rail / NIM train days also run strads without a ship.
- **rule** TOTE works Wednesday and Friday nights and basically never day shift, so it's left out of day-shift ship counts (it still adds night work).
- **rule** A ship that doesn't appear on the day board isn't hiring longshore work that day. When the schedule lists a ship that the board doesn't, the forecast overcounted (see `board_backtest.py`).
- **observed** A container ship leaving before ~3pm usually isn't worked on day shift that day: a day gang would get half a shift minus untie time but be paid for a whole one, so it gets finished on the night before. Tying up on arrival takes time too, so a ship due after ~noon gets no day hire.
- **rule** Grain ships (grain elevators, e.g. "C.G" on the board) don't count when counting ships for the day: they hire few longshore and no skill jobs. Wed 10-21 board: 5 ships + 1 grain.

## The model in this repo

- `sim.py`: Monte Carlo over the B line for a Sat–Fri pay period. Rolls ship delays and misses, gives every B their own attendance habit, ranks by hours then spin, and searches every combination of days in for a weekly goal. `params.json` holds the tuned numbers. `--calibrate` rescales job counts to match one person's timebook rates.
- `outlook.py`: quick per-day heuristic table (ships by terminal × spin position).
- **Known gaps:** turnout is a flat show rate (it should drop with ship count); the share of B's qualified for skill jobs is a guess (0.3); other B's hours are unknown beyond your own; board job codes for strad/top pick/hustler aren't decoded yet; weekend send-home risk isn't modeled.
- `params.json` and `sim.py` still contain the original author's preferences (pay goal, terminal preference, avoiding Matson, the PCT lean). Copy `preferences.example.json`, change it, and adapt before trusting the output for yourself.

- **Guess basis (2026-10-23):** guess.py labels each day "Before board" (vessel schedule only) or "After board" (the posted day board's ship list replaces the schedule for that day and for earlier days in the period). After the board posts, its skill-3 count (board_jobs.py) is used as-is: in `guess_backtest.py` that put 10-21/22/23 at 12/18/24 hrs vs reported 12/18/28; the old per-ship guess gave 6/8/16. Making turnout follow today's or yesterday's work made it worse. To refine later (user): the day before should inform the guess much more, e.g. yesterday's reported cutoff as the starting point for today's.
- **Board job counts (rule, user 2026-10-23):** UNITS "N NEW" = N newly hired gangs, one gang per crane (BACK = A men holding). PCT: 4 strads per gang. WUT: 5-6 trucks and at least one top pick per gang. Husky: wild card, up to 8 trucks per gang. Reach stacker and side pick (S/PICK) = top pick. T/TAINER (transtainer) needs crane training: A men only. H/LIFT = forklift, POWER = mechanic, DRIVERS/AUTOS = car ship, STRYKER = military equipment with its own certification (none are skill 3 or trucks). `board_jobs.py` counts skill-3 and truck jobs per board with these rules.
- **Observed, week of 10-19:** board skill-3 counts Wed 26 / Thu 29 / Fri 29 (+65 trucks Fri) vs reported last skill 3 at ~12/94, 18+/283, ~28/185.
- **Earlier days set the line (user, 2026-10-23):** the biggest driver of where jobs go is how much work the earlier days of the period had. A light day means fewer B's pick up hours, so the next day's jobs don't go as deep; a run of heavy days pushes the typical B's hours up by Friday. The sim carries hours forward day by day. Tested 2026-10-23: replacing earlier days' job totals with board strad+truck counts made guesses shallower (the board's truck/strad lists leave out lashing, X-men, PD/SK etc. that B's also fill), so the sim's own day totals stay until all board columns are understood.
- **Casuals can't do skill 3 (rule, user 2026-10-28).** Strads/top picks stay with A and B men; only other skill (trucks etc.) can reach casuals.
- **Weekend 10-24/25 (observed, flex pick):** jobs hanging Sat (a spin-292 B got a flex SK on a ro-ro); strads hanging Sun. The model said skill 3 would run out at 0 hrs on Sunday, so weekend skill-3 demand or turnout is off.

## PMA 70% hours sheet (observed)
- Aug 22 – Sep 18 2026 (4 weeks): 235 of 263 Tacoma B's counted, average 120.5 paid hrs (~30.1/wk), 70% bar 84.
- Posted 10-30-2026 (likely Sep 19 – Oct 23, 5 weeks): 236 of 261 counted (25 excluded), 36,503.75 total hrs, average 154.68 (~30.9/wk), 70% bar 108.27 → 108.
- These are paid hours (strad = 10, truck = 8), not lineup hours. B's with zero hours (medical, school) are excluded.

## Target earners (user idea, 2026-10-31; tested, not adopted yet)
- Idea: B's have a weekly money goal. After a run of heavy days many have hit it and stay home, so the line is thin; after slow days everyone shows for the big day.
- sim.py has it behind `earn_target_shifts` (weekday-shift equivalents, weekend 1.5x, skill 3 1.45x) and `met_show_factor` (show-rate multiplier once met). Off by default.
- Tested 2026-10-31 against six reported skill-3 cutoffs (10-21, 10-22, 10-23, 10-28, 10-30, 10-31), with and without a lower weekday job volume and a Monday house-job discount. Nothing beat the current settings. Every variant guesses Wed 10-28 at 14 hrs vs the real 8. Retest as reports come in.

## Yesterday's report steers today's guess (adopted 2026-10-31)
- guess.py weights the simulated runs by how close each run's earlier-day cutoffs came to the reported ones (same hours period). Tested on the 6 reported days: 15.1 hrs total off vs 16.8 unweighted; Fri 10-30 went from 14 to 8 hrs (real ~10).
- Catch-up turnout (B's who skipped recent days come in more; `catchup_per_rest_day`, `worked_yesterday_factor` in sim.py) was tested in the same run and made things worse in every variant. Off by default.
- PMA daily dispatch summaries would give a turnout count every day, but pmanet.org now serves a Cloudflare bot check, so they can't be fetched automatically.
- Every variant still guesses Wed 10-28 at 14 hrs vs the real 8. No reports came in for Mon/Tue that week, so nothing could steer it. More form reports fix this.
- **"Hanging" (user, 2026-10-31)** = jobs still unfilled at the end of dispatch, after A men, B men and casuals. Trucks hanging means they went through all three. The model can't predict that, so the app never says "hanging". It says a job type "makes it past every B man" (skill 3) or "makes it to casuals" (skill). In the sim, None = left after every B; "none" = no such jobs that day.

## Board skill-3 share refit (2026-11-07)
- 11 reported days (exact cutoffs plus form "I got skill 3 at H/S" lower bounds). Share of the board's skill-3 jobs that reach the B line: **0.75 weekdays, 0.4 weekends/holidays**. Total error 31.7 vs 37.1 with 1.0 for both.
- Why weekends are lower: Sat 11-07 had 16 skill-3 jobs on the board and only 3 went to B men (the last at spin 17). A men turn out for OT and take most of them.

## Holiday pay (rule, user 2026-11-11)
- Some holidays are OT-only (work = OT pay). Others are **paid holidays**: you're paid for the day even without working it, if you work **two straight-time days** in that pay week. Weekend days and the holiday itself don't count toward the two.
- Working a paid holiday gets the OT pay plus the holiday pay (if qualified).
- **2026 paid holidays (longshore, from the ILWU/PMA calendar in docs/refs/, revised 2025-12-17)** → pay date: MLK 1-19 → 1-30; Washington's 2-16 → 2-27; Cesar Chavez 3-31 → 4-10; Memorial 5-25 → 6-5; Juneteenth 6-19 (no work) → 6-26; Independence 7-6 → 7-17; Harry Bridges 7-28 → 8-7; Labor Day 9-7 (no work) → 9-18; Veterans 11-11 → 11-20; Thanksgiving 11-26 (no work) → 12-4; Christmas Eve 12-24 → 1-1-27; Christmas 12-25 (no work) → 1-1-27; New Year's Eve 12-31 → 1-8-27; New Year's 1-1-27 (no work) → 1-8-27.
- **OT-only for longshore** (no holiday pay): Lincoln's Birthday 2-12, Bloody Thursday (observed 7-6). Columbus Day, Diwali and Lunar New Year are watchmen only.
- The OT and no-work dates match outlook.py's OT_DAYS / NO_WORK.
- Amount: 8 hrs **basic** (straight-time base, same as dock/lashing; shows as "OTHER - BASIC" in the timebook), not truck pay. $470.80 since July 2026 ($454.80 before).
- **Waiver** (PCLCD 5.3131, calendar footnote 1): if you qualified for a 2-week basic vacation in the prior payroll year (workers say 1,300 hours), the two-shift rule (5.313) is waived "on paid holidays which are normal work days". Footnote (1) marks only MLK, Washington's, Chavez, Memorial, Independence, Harry Bridges and Veterans. It's unclear for the no-work holidays (Thanksgiving, Christmas, New Year's, Juneteenth, Labor Day) and for Christmas Eve / New Year's Eve: ask at the hall, and plan two weekday shifts in those weeks to be safe.
- A holiday shift logs full hours (8 for a truck), like a weekend; already in the model.
- **Veterans Day 11-11 (observed):** huge turnout ("a ton of people"). Board had 6 skill-3 and 37 trucks. Last strad 0/114; trucks ran out ~12/110 (Thomas). The after-board guess had strads right (0/93) but said trucks would reach casuals every time. Weekday holiday OT probably draws more B's than a weekend (weekend_show_boost is applied to both). One data point; revisit after the next weekday holiday (Thanksgiving week).
- **Holiday weeks are unusual (user, 2026-11-20):** expect abnormal turnout around Thanksgiving week (11-21..27). People chase the two qualifying shifts, take time off around the holiday, or want OT. Flag those weeks' cutoffs as holiday-week, and leave them out of share refits unless several holiday weeks show the same pattern.
- **Mon 11-30 (observed):** the board had 62 skill-3 (EVER MAGIC at PCT 8 strads + big weekly house hiring), and the after-board guess said skill 3 would reach every B. It ran out well before 0/323 (user report). guess.py now uses `board_skill3_share_monday` 0.35 (a guess, not fitted) because A men take Monday's weekly house hires.
- **PCLCD text (user photo of the book, 2026-12-21):** 5.31 holiday pay requires (5.311) registration on the holiday's date and (5.312) enough hours last payroll year for a 1-week vacation. 5.313: dispatch-hall workers must be **available for at least 2 of the 5 days, Mon–Fri (excluding the holiday), in the payroll week** (user, 2026-12-21: in practice "available" means worked; the only exception is when there were literally no jobs left for you, not just none you wanted). 5.3131 waives 5.313 for 2-week-vacation qualifiers, on holidays that are normal work days. 5.23: when work stops at 3pm (Dec 24 and Dec 31), the day-shift guarantee is 6 hours on an 8am start. Christmas Day: no work from 3pm Dec 24 to 7am Dec 26. The user verified (2026-12-21) they get holiday pay for both Christmas Eve and Christmas Day in 2026 without working two shifts (5.3131 waiver applies).

## Payroll year (from the user's PMA pay stubs, 2026-12-26)
- Stubs carry "Pay Period # NN-YYYY". Counting back: period 1 of 2026 = **Sat 12-20-2025 – Fri 12-26-2025**; period 1 of 2025 = Sat 12-21-2024. So the payroll year starts with the **Saturday payroll week that contains Christmas**, and 2027's started **Sat 12-19-2026**.
- The stubs' YTD "Total Hours Paid For Work" and "Other Paid/Credited Hours" follow that payroll year. Which of them count toward vacation / the 1,300-hour holiday waiver isn't confirmed.
- **New Year's 2026–27 (user, 2026-12-28):** the user only gets the NYE + NYD holiday pay ($941.60) if they work Tuesday or Wednesday on top of Monday, i.e. the two-shift rule applies this week (Mon–Wed are the only non-holiday weekdays). The waiver did not cover it.

## Why PCT predictions missed (board check 2026-11-01 .. 2027-01-01)
- ~17 Evergreen calls; 5 never appeared on a day board. Three were the **second of two overlapping PCT calls** (EVER MATCH with EVER SIGMA 12-01, EVER MEMO with EVER SHINE 12-12, EVER SMILE with EVER ELITE 12-28): only one PCT ship is ever on the day board at a time. The model now keeps one PCT ship per day (the first in; outlook.one_pct_ship).
- The other two were holiday-week calls (EVER MEED over Christmas Eve, EVER MACH 12-29..31 over New Year's Eve), still "In transit" the day before. Treat PCT calls near 6-hour holiday days as doubtful. `pct_miss_prob` 0.15 for PCT calls not yet at berth.
- Calls that did work often ran about a day off the schedule: EVER MAGIC and EVER STEADY started a day late, and EVER MAGIC and EVER ELITE worked a day past their listed ETD. An "At berth" status was reliable; "In transit" wasn't.
- Rule of thumb: believe a PCT day when the ship is At berth or on the posted board; otherwise it's a maybe.
