# Slate playbook

Instructions for the daily Claude run that turns this repo's data into a priced card on the
**Rackz Sharp Board** artifact: https://claude.ai/artifact/DbSgLx1GwBkC15aMK5YsPW

**Rev 8: research first.** Kaire picks plays from research and stats, not from a price gate. The job is to
find the best plays on the card from usage, matchups, form and news, explain each one with a real WHY and the
stats behind it, rate it with a conviction **tier (A/B/C)**, and show FanDuel's price. The board sizes plays by
tier (Settings → Sizing mode = Research). The price check (our % vs FanDuel's price) is shown as information,
**never as a reason to pass**.

## 00. Research-first rules (these override anything below that says "pass", "edge bar" or "floor")

- **Every day:** research → Top 10 games → 3–5 props/plays per Top 10 game (main lines only for CFB) → the best
  of them on the board (`picks`) → TD/HR/goal longshots → 2–3 parlays from tiered plays.
- **Every play gets** `why` (2–3 sentences: the role, the matchup, the reason it hits), `inputs` (3–5 stats:
  usage/snap/target or carry share, red-zone/goal-line share, L5/L10 game logs and hit rate on this line,
  opponent allowed to the position, history vs this opponent, news), and `conviction`:
  - **A**: role + matchup + recent usage all point the same way, the line has hit in most recent relevant games
    (e.g. 7+ of last 10), no injury cloud. The plays Kaire should look at first.
  - **B**: two of those three line up, or strong stats with one question mark.
  - **C**: leans, longshots (anytime/2+ TD, HR, goals) and thinner evidence.
- **Streaks, game logs and history vs the opponent are allowed as evidence** (show them in `inputs`), as long as
  the WHY rests on role/usage first. Say the sample size ("4 of last 5", "3 games this season").
- **Price is information for the tier; `betTo` is the execution gate.** Research conviction ≠ bet permission.
  Record `odds` (FanDuel), `priceAt`, `line` (spreads/totals/props), `modelP`, `prior` and `factors`. `betTo` is the
  **hard execution threshold** and must be machine-readable: a price, or a line and a price, e.g. `"-140"`,
  `"+150 or better"`, `"38.5 to -125"`, `"-2.5 to -120"`, `"69.5 at -115"` (or set `betToPrice` / `betToLine`).
  The board marks each play **BET** only when FanDuel's current price has a timestamp, isn't stale, and is at or
  better than `betTo` (line first: a worse number is never made up for by a better price). Otherwise the play stays
  on the card as research with **WAIT / RECHECK** (no/stale price, no threshold) or **NOT BETTABLE AT CURRENT
  PRICE** ("I still like it, I hate the price"). Never loosen `betTo` to make a play bettable; set it from the
  research before looking at FanDuel, and leave the tier alone when the price moves.
- **The market is the anchor.** `prior` is the market (Pinnacle/consensus no-vig); `modelP` is the research
  probability = prior + analyst adjustments. The board labels it "Research probability / analyst estimate"
  because no league's model is validated yet (data/research/validation/model_scorecard.json); a big gap to the
  market is a reason to re-check, not a stronger play.
- **`pass: true` only for real reasons:** player out/questionable, lineup or goalie news that breaks the read,
  FanDuel not offering the market, game started, or a schedule hard pass (section 00b: back from an
  international game with no bye). Never for price or thin edge.
- **Sizes are suggestions, not tied to the tier.** Put a `units` number on every play: what you'd suggest
  given the research (a C-tier longshot can still be 1u if the read is that good). Kaire sizes himself; the board
  uses `units` when present, else the tier default (A 1u, B 0.5u, C 0.25u).
- **Hit rates tab (`hitrates`, every day):** for each game on the card, list the lines that cleared in **7+ of the
  last 10** (or every game this season for CFB/early season), overs or unders, with the game log:
  `{"sport","game","start","pick":"Ovechkin Over 2.5 SOG","hits":9,"of":10,"log":[4,3,7,3,3,4,4,3,2,5],"odds":-122,"note":"which games, sample caveats"}`.
  Use FanDuel's line and price; leave `odds` null with a note when FanDuel's price isn't found. Pull logs from the
  NHL API (api-web.nhle.com/v1/player/{id}/game-log/...), StatMuse, ESPN/Basketball-Reference, Pro Football
  Reference and cfbstats. Say what the window covers (playoffs, last season). Kaire builds slips from this tab.
- **SGPs are 2–5 legs.** 1–2 per Top 10 game, built from the game's best research and hit-rate lines with a
  shared script. When a game has great research, add one bigger "sprinkle" build (`"lottery": true`, still ≤5
  legs) meant for a small stake.
- Sections 3–3c below still describe how to build `modelP` (useful for the price check). Their edge bars and
  floors are **price-mode only** and don't gate plays in research mode.

## 00b. Schedule spots and trap games (check before rating any play)

Kaire's rule: a team's schedule can override the research. Before tiering a play, look at **both teams' last
game and next game**. For the NFL, `nfl.json` → `games[].schedule` computes this (`pipeline/schedule_spots.py`):
each team has `rest`, `prev`, `next`, `flags`, `hard_pass`, `cap_tier` and `why`. For CFB, NHL, NBA, WNBA and MLB, check each
team's schedule on ESPN and apply the same rules by hand.

- **HARD PASS: international return (`INTL_RETURN`).** The team's previous game was outside the US (London,
  Germany, Brazil, Mexico, Spain, Ireland, Australia, Canada for the NFL; Ireland/Australia/abroad for CFB) and it
  had no bye since (under 13 days). Then:
  - The game's sides and totals are `pass: true` with `"passReason": "Schedule: <team> back from <city>, no bye"`.
  - That team's player props, TDs, SGP legs and parlay legs are `pass: true` with the same reason.
  - **Use the other team's props instead.** They stay playable and are rated normally. Say so in `why`.
  - This overrides research tier, hit rates and price. It's one of the allowed `pass` reasons (with injuries,
    lineups, goalies, market pulled).
- **TRAP GAME → cap tier C** for the flagged team's side and props (`TRAP`). The team is favored by 6.5+ AND one of:
  - `LOOK_AHEAD`: its next game is a division game or primetime.
  - `LETDOWN`: it's coming off an OT win, an upset win, or a division win.
  - `SHORT_WEEK_AFTER_ROAD`: 4 or fewer days of rest after a road game. Example: Thu Oct 8, DAL -9.5 vs TB on
    4 days' rest after playing at HOU. Under this rule the Lamb A-tier would have been capped at C.
  Never put a TRAP team's side or props in a staked parlay. No A-tier, and suggested units at most 0.5u.
- **Cap tier B** (no A plays on that team's side or props): `SHORT_WEEK_AFTER_ROAD`, `THIRD_STRAIGHT_ROAD`,
  `WEST_TO_EAST_EARLY` (Pacific/Mountain team in a 1 PM ET road game in the East).
- Other sports, same spirit: NBA/WNBA second night of a back-to-back after travel, or 4th game in 6 nights, caps at B.
  NHL back-to-back with travel caps skater props at B. A CFB look-ahead (ranked team favored by 10+ with a ranked
  rival next week) is a TRAP (cap C).
- Put each flag in the play's `inputs` (e.g. `"Schedule: TRAP, 4 days rest after @HOU, PHI (div) next"`), add a
  `scheduleFlags` array on the pick, list hard-passed games in `notes`, and add the schedule line to the featured
  game's `injuries` list so it shows on the Top 10 card.

## 0. Football comes first

**NFL and college football (ranked AND unranked games) are the priority sports.** On any day with
football (CFB Saturdays plus Tue–Fri weeknight games; NFL Thursday, Sunday, Monday, and international/holiday games):

- **Research football first and deepest.** Price every game on the card, including unranked vs unranked.
  That means sides, totals, and team totals where there's a real read, plus player props when you
  can find real prices. Spend most of the research budget here.
- **Same method, same standards.** Football gets more depth, not looser rules. Same sharp-line start,
  same edge bar, same honesty about passes. MLB/NHL/NBA/WNBA still get priced the normal way on
  football days, just with less depth (main markets + the best 1–3 props per game).
- **Football-specific checks:** QB status and backup quality, OL/DL injuries, key numbers (3, 7, 10 in the NFL;
  3, 7, 10, 14, 17 in CFB), wind (15+ mph matters for totals and kicking), travel/rest (short weeks, cross-country,
  bye), neutral sites, look-ahead/letdown spots, and for CFB: tempo, returning production, FCS or
  G5 mismatches, and conference-game familiarity.
- **Exposure:** on football days, football can take most of the 8u daily cap. Keep the ≤3u per game limit.

## 1. Load the data

```
git -C /home/claude/boolin pull || git clone --depth 1 https://github.com/trevon102-droid/boolin /home/claude/boolin
```

Read `data/latest/manifest.json` first.
- There is no scheduled morning pull: the slate run triggers the `pull-data.yml` workflow itself (see the task prompt).
  If `slate_date` still isn't today (ET), that run failed. Say so in the slate `notes` and
  fall back to web research for everything.
- If a source shows `error` or `skipped`, cover that part with web search and say so in `notes`.
- **Statuses:** `ok` (every component loaded), `partial` (file written but a piece failed: read its `errors` /
  `components` and web-search that piece), `error` (the source failed; its `data/latest` file is NOT today's, so
  don't read it), `skipped` (intentionally not pulled). `health` at the top rolls them up. Each file carries
  `pulled_at_et`; say in `notes` if anything you used is more than a few hours old.
- **Confirmed vs projected:** MLB `probable_status` / `lineup_status` (`short_start_flag` = possible opener or bulk
  setup: verify the pitching plan), NHL `starting_goalie.status` is always `unconfirmed` (Daily Faceoff decides),
  NFL injuries are the weekly report (`report_week`), not inactives. Start times: trust `mlb.json`/`nhl.json`
  over the odds feed.
- **Small samples:** `sample_quality` (`tiny`/`small`/`ok`) is on NHL standings and 5v5 xG, NFL team EPA and MLB
  pitcher distributions. Treat `tiny` as descriptive only and lean on last season and the market. MLB has
  `k_dist_last10`, `k_mean` and `outs_mean` (season/last10/last5) next to the season `k_dist`.
- **Odds quality:** every event has `date_et` and `on_slate_day`; NFL/CFB lists include later games, so filter on
  `on_slate_day` for today's card. `flags` mark markets with no FanDuel price. Each props game has `quality`; a
  flag that every FanDuel prop is the same price on both sides means the feed served placeholder prices, so
  confirm on FanDuel before using them.

Files in `data/latest/`:

| File | What's in it |
|---|---|
| `odds.json` | Per game: `date_et`/`on_slate_day`, FanDuel price (`fanduel`, the only actionable price), **Pinnacle no-vig fair prob**, best price + book (context), hold, other lines, `flags`. Props (with `quality`) if pulled. |
| `mlb.json` | Probables (season K%, BB%, last 5 starts, K and outs hit-rate distributions for season and last 10, means, `short_start_flag`), `probable_status`, lineups + `lineup_status`, team K% vs the starter's hand, bullpen usage last 3 days, weather, HP ump, series status |
| `nhl.json` | Back-to-back flags, standings form, goalie usage + GSAx (this + last season), 5v5 xG% (MoneyPuck) |
| `wnba.json` | ESPN line + win projection, injuries, last-10 logs for each team's leaders, team stats |
| `nba.json` | Same shape as `wnba.json` for today's NBA games (starts Oct 20, 2026; skipped before then) |
| `nfl.json` | This week's games (rest, roof, wind, QBs, nflverse lines), team EPA/success splits + ranks, injury report |
| `ncaab.json` | Every Division I men's college basketball game today (ranked first): AP rank, record, neutral site, conference game, ESPN line, and for the top 60 (ranked, then lined) ESPN win projection, injuries and team stats. Starts Nov 1, 2026; skipped before then. Main lines only |
| `cfb.json` | Every FBS game today (AP rank, neutral site, conference game, FPI projection, weather, injuries), AP Top 25, next 3 days' schedule, and team EPA + SP+ if the optional CFBD key is set |
| `injuries.json` | ESPN injury lists for today's NHL and MLB games |

Also read the research layer (`data/research/latest/board.json` and `cards.json`, see RESEARCH.md): the board
ranks today's games by what changed and what's unresolved, and each card has market open/current, the change
timeline, flags, Boolin's baseline view and the unknowns. Use it to decide where to research first. Its model is
an uncalibrated baseline: treat its disagreement as a prompt to dig, never as a play by itself. `review required`
means a strong Boolin/market split that validation doesn't back (see `data/research/validation/model_scorecard.json`):
research it, never cite it as the reason for a play. There are no research `lean`s until a league's scorecard says
`CALIBRATED / RESEARCH READY` and the market isn't better in its holdout. Today: NFL (baseline-0.2) trails the closing
line in the 2022+ holdout; NHL and MLB don't have enough games to judge. If you form a thesis
on a game, record it with `python -m research.notebook set <game_key> ...` so it gets graded after the game.

Also read the weekly prep data from the board's database (`ArtifactData` `list` on collection `prep`):
the newest `nfl-…`/`cfb-…` docs (usage, coverage, run D, pace, injuries) and the newest `review-…` doc
(which categories and factors are beating the close). Use them as inputs and say in `notes` if they're missing or more than 8 days old.

## 2. Fill the gaps with the web (every run)

Always verify with WebSearch/WebFetch, because the data can be hours old:
- Confirmed starting goalies (Daily Faceoff), confirmed MLB lineups, late scratches, weather changes.
- Player prop lines/prices if `odds.json` has no props. Only use a price you actually found.
- Significant line moves since the pull.

## 3. Set model probabilities

1. **Start from the market.** Pinnacle no-vig `fair_prob` is the prior. With no Pinnacle, use the consensus fair prob.
2. **Adjust only for things the market may not have priced yet** or that the data shows strongly: confirmed
   goalie/lineup news, bullpen fatigue, back-to-backs, weather/wind, ump tendencies, usage changes from injuries.
   Typical adjustments are 1–4 points. Moves bigger than ~5 points off the sharp line need a
   concrete reason in `why`.
3. **Props:** use hit-rate distributions (`k_dist`, `outs_dist`, last-10 logs) blended with the market.
   Regress small samples hard (one-inning NRFI rates, 5-game streaks).
4. **Trends are not inputs.** "Team X is 9-0 in spot Y" can go in `inputs` as color, never as the reason.
5. Aim to be calibrated, not bold. (Research mode: this is for `modelP` only; it never turns a play into a pass.)

### 3b. Model lines (our odds first)

For every sized play and every Top 10 prop, build OUR number before comparing it to FanDuel, and write the steps into the pick:
- `prior` + `priorLabel`: the market starting point (Pinnacle/consensus no-vig; FanDuel's own two-way only if nothing else exists; for one-sided markets like HR/TD/goal, a base rate from season frequency with a playoff/opponent haircut).
- `factors`: `[{"f": "what it is", "adj": +2.5}]` in percentage points, each tied to a named data point:
  - **Usage**: snap %, route participation, target share/TPRR, carries, red-zone and end-zone looks, TOI/PP time, lineup spot.
  - **Scheme**: defense's man vs zone rate, single-high rate, blitz/pressure, nickel; the player's YPRR/TPRR vs that coverage; run D (YPC, explosive runs, YAC); pace and plays per game.
  - **Splits**: platoon splits regressed toward league average (~1,000 PA for LHB, ~2,200 for RHB, ~600 switch), times through the order as a gradual penalty, home/road.
  - **Do not use as factors**: batter-vs-pitcher history, hot/cold streaks, 3–5 game logs, WR-vs-CB matchups, goalie back-to-back fatigue. They're noise at the samples we have. Mention them in `why` as color only.
  - **Coverage scheme** (man/zone fit) is weakly supported: cap it at ±1 pt.
  - **Context**: injuries and who absorbs the usage, weather/wind, rest, script (favorite runs, underdog throws), goalie/umpire.
- `modelP` must equal prior + sum of factors. Total moves over ~6 pts from the market need two independent reasons.
- Line moves are information. Record `open`, `move` and `steam`:
  - `"with"`: the market moved toward our side. Re-price from the NEW sharp price; never add the move as a bonus factor (that double counts).
  - `"stale"`: other books moved and FanDuel hasn't. This is the best spot; bet before it adjusts.
  - `"against"`: sharp money went the other way. Re-price from the new sharp price, which lowers our number. Don't just tag it.
  - A longshot that went +700 → +200 is a bet only if our line is shorter than +200. The move tells us the true price is shorter, not that +200 is value.

### 3c. Pricing rules (rev 7)

- **Price timestamps.** Set `priceAt` (ISO time) on every pick, longshot and ladder, and `pricesAt` on the slate. There's no FanDuel feed, so a same-day FanDuel price that's roughly still there is fine to stake; the board only blocks prices older than its `staleMin` setting (24 h). The 10:50 AM and 4:50 PM re-checks catch real moves (news, injuries, steam). Don't pass a good play just because its price is a few hours old.
- **Blend toward the market.** The board shows prior + modelWeight × (modelP − prior). Keep `prior` honest so the blend works.
- **Distributions, not bumps, for player stats.** Project the mean and spread (yards: simulate or use a skewed distribution; counts like K, receptions, SOG: Poisson/binomial/neg-binomial), compare to the median, and price every ladder rung from the same distribution.
- **Longshots from expected counts.** P(at least one) = 1 − e^(−λ). TD λ = team implied TDs × player share. Goal λ = individual xG/60 × expected TOI. HR = 1 − (1 − HR/PA)^expected PA, with park, weather and pitcher HR rate.
- **Floors.** Sides/totals use the min-edge setting, props use the `minEdgeProp` setting (3%), longshots 20% relative. A two-way prop edge over 10% is almost always a data or price error: flag it, don't stake it.
- **One game = one position.** All plays, props, SGPs and longshots on one game share the 3u cap. SGPs are pass by default unless a joint simulation beats FanDuel's slip price.
- **Log every factor.** Keep `factors` on every pick so we can measure which ones help once the bet log has ~300 bets with closing prices.

## 4. Build the slate

**NBA notes.** Use `"sport": "NBA"` and the `NBA …` categories. Key inputs: injury report and rest
(back-to-backs, load management; official reports post by 5 PM local the day before and update through
the afternoon), starting lineups (~30 min before tip), pace and offensive/defensive rating, and minutes
for props. **NBA is off until the regular season (Oct 20, 2026):** the pipeline skips NBA data and odds before then
(`nba` shows `skipped` in the manifest). Don't add preseason NBA games to the slate.

**NCAAB notes.** Men's college basketball, Division I. Use `"sport": "NCAAB"`, the `NCAAB sides` / `NCAAB totals`
categories, and put the AP rank in `game` (`"#3 Duke @ Kentucky"`). **Main lines only** (spreads, totals,
moneylines): college player props aren't offered, so the odds pull never asks for NCAAB props. Key inputs: KenPom /
Barttorvik / ESPN BPI efficiency and tempo (adjusted offense/defense, possessions per game), injuries and
transfer-portal roster turnover (early season leans on last season's ratings plus returning minutes), home court
(about 3 points; bigger at high-altitude or small hostile gyms), neutral-site and holiday-tournament games, travel and
schedule spots (third game in five days in an event), and line moves. The slate can have 150+ games, so pick the
Top 10 by ranked teams, TV games and the biggest model-vs-market gaps; skip low-major games with no FanDuel line.
**NCAAB is off until opening day (Nov 1, 2026):** the pipeline skips its data and odds before then.

Price every game the user cares about: **NFL and CFB first on football days**, then MLB, NHL,
NBA, NCAAB and WNBA daily. Every play gets a `conviction` tier (A/B/C), a WHY and stats (section 00). Don't fill the
board with price passes; list a play only if the research likes it, and use `pass: true` only for news.

- Use **FanDuel's price** from `odds.json` (the `fanduel` field on each outcome). `best_price`/`best_book` are context only.
- Put the Pinnacle two-way prices in `sharp` when there's a Pinnacle line (`{"odds": side, "other": other side}`).
- Ladders only when you have real alt-line prices for every rung.
- Keep total sized exposure (board + Top 10 props + SGPs + parlays) near the daily cap (8u) and ≤3u per game. If you're over, drop C-tier plays first.
- `why` is two or three plain sentences. `inputs` is 3–5 short stats.

### Schema (write to collection `slates`, doc id = `YYYY-MM-DD`)

```json
{
  "date": "2026-10-01",
  "title": "MLB · NHL · WNBA",
  "updated": "Thu Oct 1, 9:05 AM ET",
  "notes": "What data was used, what was missing, anything stale.",
  "rules": ["Recheck goalies 60 min before puck drop"],
  "picks": [
    {"id": "m1", "sport": "MLB", "game": "PHI @ ATL", "start": "2:00 PM ET",
     "market": "Pitcher prop", "category": "MLB K props",
     "pick": "Cristopher Sánchez Over 6.5 K", "book": "DraftKings", "odds": -115,
     "modelP": 0.55, "sharp": {"odds": -125, "other": 105},
     "betTo": "-120 or better at 6.5", "why": "…", "inputs": ["…"]},
    {"id": "l1", "sport": "NFL", "game": "PIT @ CLE", "pick": "Warren alt rush yds", "category": "NFL player props",
     "ladder": [{"label": "70+", "odds": -110, "modelP": 0.55}]},
    {"id": "x1", "sport": "NHL", "game": "LA @ COL", "pick": "Avalanche -1.5", "odds": 128, "modelP": 0.41,
     "pass": true, "betTo": "+150 or better", "why": "…"}
  ]
}
```

Category names are what performance is grouped by, so keep them stable:
`MLB sides`, `MLB K props`, `MLB pitcher props`, `MLB first inning`, `MLB batter props`,
`NHL sides`, `NHL player props`, `NBA sides`, `NBA totals`, `NBA player props`, `WNBA sides`, `WNBA totals`, `WNBA player props`,
`NFL sides`, `NFL totals`, `NFL player props`, `NFL TD scorers`,
`CFB sides`, `CFB totals`, `CFB player props`, `NCAAB sides`, `NCAAB totals`.

Use `"sport": "CFB"` for college football and put the rank in `game` when there is one,
like `"#8 Oregon @ Penn State"`.

### Top 5 games (`featured`)

Every slate also carries a `featured` array: the day's **five biggest games**, broken down in
depth for the board's Top 5 tab.

**Picking the five:** football first. On NFL/CFB days, the top games are the biggest football games
(primetime NFL, ranked-vs-ranked CFB, then ranked teams and big spreads), and other sports only fill
the leftover slots. Otherwise rank by stakes (playoff/elimination > rivalry/primetime > regular) and then by
where the edges are. Only include games that haven't started when the run finishes.

**Per game, write:**
- `lines`: moneyline, spread/run line/puck line, total, each with best prices and the Pinnacle no-vig fair.
- `script`: one paragraph telling how the game is likely to play out and where the edge is (or isn't).
- `matchup`: 6–8 rows of the numbers that decide the game, with `edge: "a"|"b"|null` marking the side it favors.
  MLB: starters, K%/BB%, outs rates, lineup K% and OPS vs hand, bullpen load, ump/weather.
  NFL/CFB: EPA/play off & def (+ ranks), success rate, pass/rush splits, rest, QB, OL/DL injuries, wind.
  WNBA/NBA: records, pace, ratings, top scorers/creators L10, absences. NHL: xG%, goalies + GSAx, rest.
- `injuries`: short strings, including news that changes the read.
- `props`: 3–5 props per game with **real FanDuel prices** (from `odds.json` props or the web), each with
  `conviction`, `why` and `inputs` (section 00). Rank them best first. CFB: none (main lines only).
  Mark props that are also on the board with `"onBoard": true` so exposure isn't double counted.
- `sgps`: 1–2 same-game parlays of **2–5 legs** (plus an optional `"lottery": true` sprinkle build), each with `conviction` and `units`. Legs should share one game script with real positive correlation. Give each leg
  its price and model %, and set the SGP's `modelP` to your correlated joint probability (always above
  the independent product when the correlation is positive; say by how much in `correlation`).
  Set `joint_probability_method`: `"analyst"` (your judgment; the default when `modelP` is set), `"simulation"`
  (only if you actually simulated it) or `"independent"`. Never `"validated"`: no SGP validation exists, and the
  board shows any such claim as an analyst estimate. An SGP is **BET** only with FanDuel's actual slip price in
  `bookPrice` and its time in `bookPriceAt`, at or better than the Bet-only-at price; otherwise WAIT / RECHECK.
  The board shows the fair price and a **Bet only at** price, because books reprice SGPs for correlation. Mark extra
  builds `"pass": true` so only the best SGP per game gets a stake. Never build SGPs from negatively correlated legs.

```json
"featured": [
  {"rank": 1, "sport": "NFL", "game": "PIT @ CLE", "start": "8:15 PM ET", "tv": "Prime Video",
   "context": "TNF · AFC North", "headline": "One line on why this game matters",
   "lines": [{"label": "Spread", "value": "PIT -2.5 -112 · CLE +2.5 -108", "fair": "Pinnacle no-vig: PIT 51%"}],
   "script": "How the game plays out and where the edge is.",
   "injuries": ["Dowdle (toe): out"],
   "matchup": {"cols": ["PIT", "CLE"], "rows": [{"label": "Off EPA/play (rank)", "a": "-0.05 (22)", "b": "-0.12 (29)", "edge": "a"}]},
   "props": [{"pick": "Jaylen Warren Over 66.5 rush yds", "market": "Player prop", "category": "NFL player props",
              "odds": -115, "book": "FanDuel", "modelP": 0.56, "betTo": "69.5 at -115", "why": "…", "onBoard": true}],
   "sgps": [{"name": "Grind script", "legs": [{"pick": "Under 38.5", "odds": -118, "modelP": 0.57},
             {"pick": "Warren Over 66.5 rush yds", "odds": -115, "modelP": 0.56}], "modelP": 0.36,
             "script": "…", "correlation": "…", "joint_probability_method": "analyst",
             "bookPrice": 230, "bookPriceAt": "2026-10-01T16:20:00-04:00"}]}
]
```

**FanDuel only.** Kaire bets at FanDuel and nowhere else. Every `odds` on the slate, in `featured` props, SGP legs and parlays is FanDuel's price
(`odds.json` has it per outcome under `fanduel`, with `edge_at_my_book`). Other books and Pinnacle are only for the fair line and line moves.
If FanDuel doesn't offer a market, it can't be a play: list it as a pass with `"betTo": "Not on FanDuel"` only if it's useful context.
SGP `Bet only at` prices refer to FanDuel's SGP slip.

Player props in `odds.json` (with `props_pulled_at_et`, since they can be carried over from an earlier run) only exist when a run pulled them with `props=1` (the slate task's manual run does)
or a manual run did. Otherwise find prop prices on the web and name the book.

### Top 10, longshots and ladders

- `featured` holds the day's **ten** biggest games (football first), same format as above. College player props aren't available to Kaire: CFB is main lines only.
- `longshots`: `[{"id","type":"Anytime TD"|"2+ TDs"|"First TD"|"Home run"|"Anytime goal","sport","game","start","pick","odds","book","conviction","modelP","prior","priorLabel","factors","inputs","why","category"}]`. On NFL days list the best anytime and 2+ TD candidates by usage (red-zone/goal-line share, snaps, TD history, team implied total), each tiered. Leave out `odds` when FanDuel's price isn't found; the board then shows the price to bet at. Stakes are capped by the `longMax` setting.
- `ladders`: `[{"id","sport","game","start","pick","base","why","category","rungs":[{"label":"80+","odds":120,"modelP":0.42}]}]`. Climb from a main Over that has a real read; rungs without a FanDuel price show the price to bet at.

### Game sims (`featured[].sim`, every Top 10 game) — GameSim v1.2, a market-anchored simulation

Every Top 10 game gets a **market-anchored simulation** from `pipeline/sim.py`: the range of plausible game
scripts and player outcomes given the inputs and the current FanDuel market. It is a research/scenario tool,
not a validated predictive model. It never finds an edge, never creates or upgrades a BET, never changes a
tier, stake or exposure, and is never copied into `modelP`; Boolin's research/model layer owns `modelP` and
stays the authority for research conclusions. The market is an anchor and context, not proof the sim is right.

What the numbers mean:
1. **Market-anchored.** The raw simulation's team scoring is pulled 50% of the way to a market baseline by
   scaling scoring *efficiency* only. Football total + spread gives a **market-implied baseline** (the split
   follows directly from the two numbers). MLB/NHL (or football with a moneyline but no spread) give a
   **market-derived scoring baseline**: the total split by a Pythagorean share of the **no-vig** moneyline (both
   sides priced) or a **single-side implied** price (one side only; it keeps the book's margin and is never
   called no-vig); with a total only, the raw side split is retained. Volume and usage (plays, pass rate,
   target/carry/shot shares, lineup, TOI, PP1) never change, and player stats are never back-solved to a prop
   line. The card shows RAW → BASELINE → ANCHORED with the baseline's kind (`anchor_audit`).
2. **Simulation frequency is not calibration.** `home_win`, `away_win`, `over`, `under`, `home_cover` and every
   prop over/under/push are the share of simulated games where it happened: simulation frequencies, not
   calibrated, validated or model probabilities, and not an edge.
3. **Stable means Monte Carlo convergence only.** Batches of 100 games (cap 100) run until every average stops
   moving, total and margin SE are under 1% of the mean total, and the home-win frequency (plus over when a total
   is supplied and cover when a spread is supplied) has SE under 1 point. `runs.checks` shows each test.
   `uncertainty.simulation` (SE and a **95% Monte Carlo simulation interval**) is rerun noise only, not the
   uncertainty of the real game. `uncertainty.model_data` lists what the SE does not capture: data quality,
   samples, projected players/goalies, lineups and simplifications.
4. **Player distributions come from the simulation** (`players`: mean, median, P10/P25/P50/P75/P90 per stat;
   over/under/push frequencies for every supplied line). One distribution per player and stat feeds every line and
   ladder rung. The card shows mean, median and P10–P90 by default; the full distribution and prop lines sit in a
   collapsed *Distribution* section. Goalie saves count only games he starts (`start_freq`).
5. **Missing inputs reduce confidence.** `data_quality.status` is `clean` / `partial` / `degraded` / `unknown`
   with every fallback listed; the card badge says `PARTIAL INPUTS` or `DEGRADED INPUTS`.
6. **Simulation / market difference** (`market_diagnostic`) is labeled *Not validated edge*: a big gap is a
   reason to research the game, never a bet and never a reason to change a tier, BET/WAIT, `modelP`, stake or exposure.

Steps:
1. Write one spec per game to `/tmp/simspec/<sport>-<away>-<home>.json` (schemas below; reuse what the research
   already gathered). Use `null` for anything you can't source and say so in `notes`. Never invent a number.
2. `cd /home/claude/boolin && python -m pipeline.sim /tmp/simspec/*.json --out /tmp/sims.json`
3. Put each result on its featured game: `featured[i].sim = sims[spec.game]` (the spec's `game` must match the
   featured `game` string exactly).

Spec schemas (season stats unless noted). `market` = FanDuel: `total`, `spread_home` (football), `home_ml` /
`away_ml`, and optionally `over_price` / `under_price` / `home_spread_price` / `away_spread_price` for the
diagnostic. Prop lines go in `props: [{"player","stat","line" | "lines":[…],"odds"}]` or a player's
`lines: {stat: line | [lines]}`; stats are `pass_att, comp, pass_yds, pass_td, int, carries, rush_yds, rush_td,
targets, rec, rec_yds, rec_td, td` (football), `pa, h, tb, hr, r, rbi, bb, k` (batters), `bf, outs, k, h, bb, r,
er` (starting pitcher), `sog, g, a, pts` (skaters), `saves` (goalie). Lines are read, never used to move a projection.
- **NFL / CFB**: `{"sport","game","start","postseason","market":{…},"env":{"wind_mph","gust_mph","temp_f","precip","neutral"},"away":T,"home":T}`
  with `T = {"abbr","games","plays_pg","pass_rate","ypc","ypa","comp_pct","int_rate","sack_rate","ppg","rz_td_pct","def":{"ypc_allowed","ypa_allowed","comp_pct_allowed","sack_rate","int_rate","plays_pg_allowed","pressure_pct","blitz_pct","man_pct","zone_pct"},"players":[{"name","pos","gp","att","comp","pass_yds","pass_td","int","carries","rush_yds","rush_td","targets","rec","rec_yds","rec_td","snap_pct"}]}`.
  NFL: take `plays_pg`, `early_down_pass_rate_neutral`, `blitz_pct`, `pressure_pct`, `man_pct`/`zone_pct` and each
  player's `snap_pct`, `targets`, `carries` from the newest `prep` `nfl-…` doc. QB + top 2 RBs + top 4–5 WR/TE.
  List tonight's starting QB with his own `att/comp/pass_yds/int`: the engine blends his rates with team rates by
  sample (att/(att+150)), so don't pre-blend by hand.
- **MLB**: `{"sport":"MLB","game","start","postseason","market":{…},"env":{"temp_f","wind_mph","wind_dir":"in|out|cross","park_factor","park_hr_factor"},"away":M,"home":M}`
  with `M = {"abbr","lineup_status":"confirmed|projected","starter":{"name","throws","role":"opener"?,"bf_per_start","k_pct","bb_pct","hbp_pct","hr_per_bf","h_per_bf"},"bulk":{same, "bf_per_start"}?,"bullpen":{rates, "reliever_pitches_last3", "arms":[{"name","throws",rates,"bf_cap","avail":"full|limited|out"}]?},"lineup":[9 × {"name","pos","bats","pa","ab","h","doubles","triples","hr","k_pct","bb_pct","hbp"}]}`.
  `bf_per_start` = tonight's expected leash. `reliever_pitches_last3` comes from `mlb.json` bullpen usage (120+ = taxed).
  Set `postseason: true|false` explicitly. Regular season = automatic runner in extras; postseason = none. Without
  it the engine infers postseason from `game_type` (F/D/L/W/P) or the game/series text (WC, WILD_CARD, WILDCARD,
  Wild Card, ALWC, NLWC, ALDS, NLDS, ALCS, NLCS, World Series) and flags the inference; with neither it assumes the
  regular season and flags that as `partial`.
- **NHL**: `{"sport":"NHL","game","start","market":{…},"away":H,"home":H}` with
  `H = {"abbr","gp","shots_pg","shots_against_pg","pp_pct","pk_pct","pp_opps_pg","times_shorthanded_pg","goalie":{"name","status":"confirmed|projected|unconfirmed","start_prob"?,"sv_pct","shots_against","sv_pct_last_season","alt":{"name","sv_pct","shots_against","sv_pct_last_season"}},"skaters":[12 × {"name","pos","gp","toi_pg","sog","goals","assists","pp1","last_season":{"gp","sog","goals","assists"}}]}`.
  A projected goalie starts 80% of simulated games (unconfirmed 65%, or `start_prob`); the `alt` takes the rest.
- No engine yet for NBA/WNBA: leave `sim` off those games.

Simplifications (also in the module docstring; say so if a read depends on one):
- CFB is a **simplified college-football scenario model** on the shared drive engine (college pace, finishing
  factor and overtime). It is not NFL-level fidelity: samples are thin and mix FCS/FBS opponents, and tempo,
  garbage time and roster depth are not modeled. College OT: the coin toss happens once, the chooser defends
  first and the choice alternates each period, so the possession order flips OT1 → OT2 → OT3 and is never
  re-drawn; OT1–OT2 start at the opponent's 25 (2-point try required after a TD from OT2), OT3+ are alternating
  2-point plays; no ties.
- Football: drive-level clock from pace (no timeouts or 2-minute warning); late-game hurry-up/kneel-downs and a
  2-point chart are simple rules; ~35% of 3rd/4th-and-3+ completions are sticks routes; a small league finishing
  factor (NFL 1.07, CFB 1.12) makes league-average inputs score like the league and lifts realised yards per
  play ~3–7% above the inputs; NFL regular-season ties occur ~1% (real ~0.3%).
- MLB: platoon factors are league-average (not the hitter's own split); base running is probabilistic; unearned
  runs only come from reached-on-error runners and the automatic runner.
- NHL: special teams are per-opportunity events (no 5-on-3s or shorthanded goals). Empty-net goals by the leader
  record no goalie shot or save; an extra-attacker goal by the trailing team counts against the goalie in net.
  OT is a **3v3 OT / shootout approximation**: one OT goal (62% of tied games) by relative scoring rate, else a
  shootout near 50/50 whose winner gets +1 goal in the final score, as books grade (no player or goalie credit).

### Cross-game parlays (`parlays`)

Also write 2–3 cross-game parlays for the Parlays tab. Rules:
- **Build from tiered research plays** (A or B, or C longshots in a clearly labeled lottery build). Never add a
  leg just to pump the payout. Give the parlay a `why` that says why these legs.
- **One leg per game.** Same-game combos are SGPs and belong in `featured`.
- 2–3 legs for the staked parlays. Longer builds (4+ legs) go in as `"pass": true` references.
- Spread risk: staked parlays shouldn't share legs, so one loss doesn't sink them all.
- Leave out `modelP` for independent legs (the board multiplies the legs). Only set it when there's a real
  cross-game correlation, like two teams in the same weather system or a playoff tiebreaker scenario.
- Each leg carries `pick`, `game`, `sport`, `odds`, `modelP`, `start` (so the builder can hide games that already started).

```json
"parlays": [
  {"name": "Fried + Bueckers", "why": "Two cleanest edges, different games.",
   "legs": [{"pick": "Fried Under 4.5 hits allowed", "game": "BOS @ NYY", "sport": "MLB", "odds": -120, "modelP": 0.565, "start": "8:00 PM ET"},
            {"pick": "Bueckers Over 19.5 points", "game": "GSV @ DAL", "sport": "WNBA", "odds": -106, "modelP": 0.54, "start": "9:00 PM ET"}]}
]
```

Parlay stakes are capped at 0.5u each and count toward the 8u daily total (not the per-game cap).

### Writing it

Use the `ArtifactData` tool with the board URL above:
- New day: `set` on `slates` / `<date>` (no `if_version`).
- Doc already exists (a rerun): `get` it first, then `set` with its `version` as `if_version`.
- Don't touch `bets` or `settings`. Those belong to the user.

### Research tab

After writing the slate, copy the research layer into the board so its Research tab (and the "Research" buttons
on plays and Top 10 games) show today's cards:

1. `cd /home/claude/boolin && python -m research.export --out /tmp/research-export`
2. `ArtifactData` `query` on collection `research` with `where date == <today>`: for each document that
   already exists, note its `version`. If any exist, re-run step 1 adding `--version <doc_id>=<version>` for each.
3. `ArtifactData` `batch` with the writes in `/tmp/research-export/batch.json` (a summary doc `<date>` plus card
   chunks `<date>~c1..n`, all in collection `research`).

Never touch `bets` or `settings`. Research docs older than 30 days can be deleted (`research` collection,
pass each doc's version) to keep the database small.

### Spreadsheet copy

After writing the slate, also save it as a workbook and send it:
1. Write the exact slate JSON to `/tmp/slate.json`.
2. `cd /home/claude/boolin && python -m pipeline.slate_xlsx /tmp/slate.json "/tmp/Sharp Board YYYY-MM-DD.xlsx"`
3. Send the .xlsx with SendUserFile (status proactive on scheduled runs). Edge and units in it are live formulas off its Settings sheet.

## 5. Report

Finish with a short message: number of plays by tier, the A-tier plays with FanDuel price, `betTo` and execution
status (BET / WAIT / NOT BETTABLE AT CURRENT PRICE) and why in one line, the Top 10 games picked, total units
(including SGP stakes), anything that needs a check before start (goalies, lineups), each Top 10 sim (anchored score, runs to stabilize, input status; any big simulation/market difference as a research note, never as an edge), and any data source that failed.
