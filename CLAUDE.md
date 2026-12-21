# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Blizzard UI source

Blizzard's UI source is at C:\dev\wow-ui-source. Search it to verify any API, event or mixin before using it. That clone is the `live` (retail) branch; for WoW Forever use C:\dev\wow-ui-source-forever (`forever` branch) instead.

## What this is

DPSReport is a World of Warcraft retail AddOn (Lua) that reports DPS/HPS/stats to chat and displays live meter windows, using Blizzard's built-in `C_DamageMeter` API (no combat log parsing). The entire addon logic lives in a single file: `DPSReport.lua` (~6200 lines). `DPSReport.toc` is the addon manifest; `Textures/` holds the minimap icon.

There is no build step, package manager, or test suite — this is a plain Lua addon loaded directly by the WoW client. "Testing" means loading the addon in-game (`/reload`) and exercising it in a group/raid or via `/dps`.

## Releasing

Releases are tag-driven. Pushing a `v*` tag runs `.github/workflows/release.yml`, which packages the addon with BigWigsMods/packager, uploads it to CurseForge (project `1504877`, read from `## X-Curse-Project-ID` in the TOC) and attaches the zip to a GitHub release. Ordinary pushes to `main` publish nothing.

Two things are easy to get wrong:

- Last shipped: **v1.35**. V1.36 (Xeptor's meter options, `MeterLook` in `DPSReport.lua`) is open in `changelog.txt`; V1.35 is already in the archive. Tag only when the user says.
- `changelog.txt` is uploaded **verbatim** as that release's CurseForge notes, so it must hold only the version being released. Older sections move to `CHANGELOG-ARCHIVE.txt`, which `.pkgmeta` ignores so it never ships. Leaving history in `changelog.txt` makes every release repost the entire backlog.
- What ships is controlled by the `ignore:` list in `.pkgmeta`, not by `.gitignore`. Dev files (`CLAUDE.md`, `README.md`, `.luarc.json`, `.github`, `.claude`, the changelog archive) are excluded there; `LICENSE` and `changelog.txt` deliberately are not.

Before a real release, run the workflow manually from the Actions tab with `dry_run` ticked — it builds the zip and uploads nothing. A CurseForge file goes live to players the instant it uploads, and its version number can't be reused.

**Versioning:** increment the last number — 1.20 → 1.21 → 1.22. The jump from 1.7 straight to 1.20 was deliberate (1.20 is "twenty", not "point two"), so do not "correct" it back to 1.8/1.9. Note this sorts below 1.8 under numeric comparison; CurseForge and addon managers key "latest" off upload recency rather than parsing the string, so it does not matter in practice.

## Linting

A `.luarc.json` configures the Lua language server (Lua 5.1 runtime, matching WoW's Lua version) with WoW/Blizzard API globals declared under `diagnostics.globals`. When adding calls to new Blizzard API functions or globals, add them to that list or the language server will flag them as undefined.

## Slash commands (user-facing)

`/dps` (defined via `SLASH_DPSREPORT1`) is the only slash command, and it **ignores its arguments** — the handler just calls `DPSReport_OpenOptionsPanel()`. Earlier revisions of this file and of the header comment in `DPSReport.lua` documented an argument surface (`dps`, `hps`, `overall`, `whisper <name>`, …) that was never implemented; `/dpsreport` was never registered either. Reporting happens through the meter windows, the quick-report widget, and the end-of-dungeon auto-announce.

### DPS Graph (`DPSReport_Graph.lua`, V1.29, 2026-10-21, UNTESTED in game)

Its own file. The main file only adds the "G" title-bar button (left of "+", calls the global
`DPSReport_ToggleGraph`) and, at its very end, a `do` block exporting `DR_COLORS`, `ApplyDRBackdrop`,
`ResolveSourcePlainName` and the two `ABBREVIATE_OPTS_*` tables on the addon namespace (`ns`).
Built on what `/dpsprobe` measured:

- **In combat:** samples the Current DamageDone and HealingDone sessions every second
  (`PLAYER_REGEN_DISABLED` → `ENABLED`). Sources are told apart by `isLocalPlayer`
  (key `"you"`) or `classFilename:specIconID`, the fields that stay plain. A key seen twice in
  one sample is marked ambiguous and dropped for that fight.
- **Storage:** samples are stored as the raw (secret) values and drawn by
  `StatusBar:SetValue`. Hover prints them through `AbbreviateNumbers` and `SetFormattedText`.
  Nothing reads them.
- **Session only, by necessity:** stored secrets never become plain, so the last 10 fights are
  kept in memory and lost on reload. After combat, `Finalise` reads the plain session (with
  retries) for names and final values; those set the axis — the final value for totals, final
  × 1.5 for rates, which can overshoot early. During combat the axis is a guess from the same
  player's previous fight. The user can scale it with - / +.
- **Limits:** no per-second deltas, peaks or smoothing, because there is no arithmetic on
  secrets. DPS is the game's running `amountPerSecond`.

**Key import (proof of concept, 2026-10-21, CONFIRMED working in game by the user the same day).** `Tools/DPSReportKeyExport.ps1`
(launched by `Tools/Export Last Key.cmd`; `Tools` is in the `.pkgmeta` ignore list, so it does not
ship). It is PowerShell 5.1 loading the C# 5 parser from `Tools/Exporter.cs` (`Add-Type -Path`;
a separate file since 2026-10-23, shared with the tray app — no newer C# syntax). It finds
the last `CHALLENGE_MODE_START` that has a `CHALLENGE_MODE_END` after it, newest log first; 56 MB
takes 1.3s. It counts:

- **Damage:** per player per second, pets credited via `SPELL_SUMMON` and the advanced-log owner
  field, friendly targets (flag 0x10) skipped. The amount is index 31 for spell-prefixed events and
  28 for `SWING_DAMAGE` (not `_LANDED`), plus the absorbed portion 6 fields later.
- **Healing:** amount minus overheal (index 31 − 33), plus `SPELL_ABSORBED`, read from the end of
  the line (absorber GUID at n−10, amount at n−3).
- **Specs:** `COMBATANT_INFO` field 25 is the spec ID (24 is armour).

It writes `DRK1~K^dungeon^level^seconds^success^date~P^i^Name-Realm^spec~B^boss^start^end^kill~D^i^v,v,,v~H^i^…`
(empty = 0) to the clipboard; `-OutFile` writes a file instead, for testing. Against the game's
own saved segment for the same run, totals agree within 1–4%.

In game, `Graph.OpenImport` opens a paste box (OnTextChanged reads the whole paste once). Parsing
is `ParseKey`, exposed as `Graph.ParseKey`, and is tested out of game with fengari against a real
export. An imported fight has `f.imported`: its values are plain, so `Render` smooths (`view.smooth`,
Avg 1/3/5s), buckets, auto-scales, and shades boss pulls (`Graph.DrawBosses`). The hover names the
boss. The local player's row becomes `"you"` by short name.

**Fight history and personal bests (`DPSReport_History.lua`, 2026-10-22, untested in game).** Opened
from the "H" button (left of "T") or `/dpshistory`.

- **Recording (boss pulls):** one second after `PLAYER_REGEN_ENABLED` (retried up to 6 times
  while still secret) it reads the PLAIN end totals (DamageDone, HealingDone, Interrupts) of the
  fight's OWN session BY ID (`FightSession`): the newest session that existed at regen-enabled
  (`f.maxSession`) and is no longer than the fight's wall time + 5s. Duration is that session's
  `durationSeconds`, so DPS matches the game meter's segment.
  ⚠ **Never read `Current` for a finished fight** (user report 2026-10-22, numbers did not match
  the meter): a retry that runs after a chained pull has begun reads THAT pull, and a boss kill
  that completes a key read the key's whole-run session (Zul'jan saved as a 27-minute kill).
  Stored in `DPSReportCharDB.fightHistory` (newest 200), each fight `{when, zone, keyLevel,
  encounter{id, name, difficultyID, size, success}, wall, duration, name, players{n, c, d, h, i,
  me}}`.
- **`Repair()` (PLAYER_LOGIN, once, `DPSReportCharDB.historyRepaired`):** drops runs saved by
  the old summing code (no `v = 2`) and boss pulls whose duration exceeds `wall` + 5, then
  rebuilds the personal bests from what remains (both started 2026-10-22).
- **Encounters:** tracked from `ENCOUNTER_START`/`END`, so a fight overlapping one is named
  "Boss (Difficulty) Kill/Wipe".
- **Personal bests:** kills only, keyed `encounterID:difficultyID` in
  `DPSReportCharDB.personalBests`, storing best DPS (your total / duration), best total and kill
  count; beating the best DPS prints a line.
- **Window:** a fight list (left-click select, right-click compare), a per-player table with %
  changes matched by short name, and a Personal bests tab. Recording and naming were simulated out
  of game (two kills plus a wipe).
- **Only boss pulls and WHOLE M+ runs are kept** (user decision 2026-10-22: trash was noise;
  `Store()` drops older plain-trash entries once per session).
  - **How a run is built:** opened at `CHALLENGE_MODE_START` (dungeon from
    `GetMapUIInfo(GetActiveChallengeMapID())`); 1s later (after the meter's own reset-on-start)
    the Overall totals and `ns.OverallDuration()` are taken as a BASELINE. At the end the run is
    Overall minus that baseline, i.e. exactly the meter's Overall for the key. It used to SUM
    each fight's Current session, which double-counted chain pulls (994M vs the meter's 466M,
    user report 2026-10-22).
  - **When it is saved:** after `CHALLENGE_MODE_COMPLETED`, once no fight is open, no
    `Finalise` is `pending` and Overall is plain (retried every 2s, up to 15 times). Saved as
    `kind = "run", v = 2`. `duration` is COMBAT time (Overall's, ms bug corrected via
    `DPSMeter:OverallDurationSeconds`), so DPS matches the meter; `keyTime` and `onTime` are
    read from `GetChallengeCompletionInfo()` AT the completed event (it clears within seconds).
    The list shows the key time; the detail shows both. Its name is "Dungeon +N (timed)".
  - **Dropped runs:** `CHALLENGE_MODE_RESET` drops the run. A `/reload` mid-key loses the run too
    (not persisted); its boss pulls are still kept.
- **Search:** a box over the list; every typed word must appear in name, zone or date
  (`Filtered`). Simulated out of game with a key (trash, boss, trash), outside-key trash and an
  old trash entry.

**Threat meter (`DPSReport_Threat.lua`, 2026-10-22, CONFIRMED working in game by the user in a follower dungeon).** Opened from the "T" button
(left of "G") or `/dpsthreat`. Built on the `/dpsprobe` result: threat is plain for players and
pets in combat, dungeon Encounter and ChallengeMode (raids unmeasured).

- **Reading:** every 0.3s while shown, `UnitDetailedThreatSituation(unit, target|focus)` for each
  group unit and pet (pets are their own threat entries, named "Owner's pet").
- **Sorting:** ranked on PLAIN copies (`sortTank`, `sortPercent`): tank first, then %. If any value
  is secret, the rows stay in group order and still draw through `SetValue` / `SetFormattedText`.
  Ranking was tested out of game.
- **Your own row:** orange at status 2, red at 3. `UnitIsUnit` is pcall'd and plain-checked, since
  it can be secret in rated PvP.
- **Settings:** `DPSReportDB.threat` holds shown, unit, `hideOOC` (default on), locked and
  position. A `placing` flag keeps the window up out of combat after it is switched on, until
  combat or a drag, so it can be positioned.

**Auto combat logging (`DPSReport_Logging.lua`, 2026-10-22, untested in game).**
`settings.autoCombatLog` (off by default; Mythic+ page; `ns.GetSettings` reaches the profile).
In a dungeon or raid it turns logging on; leaving turns it off — only if WE turned it on
(`DPSReportDB.autoLogOwned`, which survives `/reload`). Logging already on (Archon, `/combatlog`,
another addon) is left alone. Ours found off mid-visit means someone stopped it: ownership is
dropped and logging is not restarted until we leave. It reminds once if `advancedCombatLogging`
is off. `LoggingCombat` is undocumented but live (BigWigs/Details/Blizzard's `/combatlog`).

**Per-ability detail and casts in the export (2026-10-22, untested in game).** New records, skipped
by older parsers:

- **`A^player^D|H^spellID^step^packed`:** the top abilities per player — 8 damage plus 6 healing,
  or 5 healing in groups over 5. Values are summed into `step`-second blocks
  (`step = ceil(seconds/300)`) and sent in THOUSANDS; `_n` = n empty blocks. Melee is spell 6603;
  shields use the absorb spell.
- **`C^player^spellID^tenths,...`:** the player's own `SPELL_CAST_SUCCESS` (not pets'), top 16
  spells by count (10 in groups over 5).
- **`U^player^spellID^from-to,...`** (tenths): when that spell's aura was up — the player's own
  `SPELL_AURA_APPLIED`/`REMOVED`, keyed spell+target, still-open ones closed at the fight's end,
  overlaps merged (`Merged`). Only sent for spells that also have a C record. +8 KB on a 20-man pull.
- **The timeline (`Graph.RenderCasts`, the "Casts" toggle, `view.casts`, saved, wins over By
  ability)** — layout after the user's Rival screenshot (2026-10-22; ideas only, Rival is
  all-rights-reserved):
  - the stacked graph in the top 38% (`RenderAbilities(..., base)` draws at a y offset; plain
    grey if the import has no A records);
  - an axis row, then 18px lanes with icon and name in a 140px column;
  - each lane shows uptime bars (alpha .45) under the cast marks: icons when the window is ≤ 2 min,
    2px ticks otherwise.
  - **The window:** `view.castWindow` (all/15/30/60/120s, default 30, saved, cycled by the
    "Window:" button shown only in Casts) starting at `view.castStart`, shaded on the graph.
  - **Controls:** the wheel scrolls time, or the lanes (`view.laneScroll`) over the names column;
    clicking the graph centres the window (`TimelineWheel`/`TimelineClick`). Both reset when the
    fight or player changes.
  - **Hover (`CastHover`):** the graph's top three, or the lane's spell, casts, nearest cast and
    up/down + uptime %.
  - **Tested out of game:** run through a mocked window in fengari on the Ula'tek pull — render,
    hover, wheel and click.

**Analysis-window layout (2026-10-22, after the same screenshot; untested in game).**

- **Filled area chart** (`Graph.RenderAbilities`, now used for every imported rate graph that is
  not comparing):
  - points every 4px, and each segment × layer is ONE texture skewed with `SetVertexOffset` into a
    trapezoid (1 UL, 2 LL, 3 UR, 4 LR; offsets measured from the anchored bounding box);
  - a 1px `CreateLine` along each layer's top;
  - `opts`: `list`/`totals`/`otherColour`/`otherLabel`/`noLegend`.
  - **Where it applies:** the plain imported graph is one layer in class colour. Live fights and
    comparisons keep the StatusBar bars, because live values are secret and only a StatusBar can
    draw them.
  - **Hover:** picks the NEAREST point (`+ 0.5`).
  - `SetVertexOffset` is `AllowedWhenUntainted` for secrets, which is irrelevant here: imported
    values are plain.
- **Sidebar** (`Graph.BuildSidebar`/`RenderSidebar`, 150px left of the plot):
  - "Find a character" search, then "All characters" (imported only) and the fight's players, with
    spec icons (`GetSpecializationInfoByID`, `p.spec` from the P record) or a `classicon-<class>`
    atlas;
  - click selects; the wheel scrolls (`view.sideScroll`).
  - **All characters** (`view.all`, not saved) = `Graph.RenderAll`: the top 8 players by the
    metric in class colours, the rest as "Others".
- **Event log** (`view.log`, saved; exclusive with Timeline via `SetMode`):
  - lists the player's casts plus aura Applied (with duration) / Removed, built from the C/U
    records (`LogEvents`, cached per player);
  - its own filter box (`Graph.logBox`); the wheel scrolls 3 rows (`view.logScroll`).
  - **No individual hits:** the export doesn't carry them; that would be several MB for a raid.
- **Window size:** default 900×460, minimum 820×340.
- **Test hooks:** `Graph.view` and `Graph.ShowFight` are exposed for the fengari harness.
- **Tested out of game:** every mode rendered and hovered through the mock (plain, By ability,
  Timeline, log scrolled and filtered, All, HPS); about 3.7k regions at most.
- **Why coarse:** per-second exact ability data made a 20-player 9.5-minute pull 452 KB; coarse
  brought it to 277 KB, of which the exact D/H totals are 126 KB. Top 5 damage abilities covered
  only 34% of a raider's damage, top 8 covers 51%; the rest is "Other".
- **In game:** `ParseKey` expands A back to per-second (`p.abilities.D/H`) and keeps casts
  (`p.casts`). The "By ability" toggle (`view.byAbility`, saved) makes `Render` hand off to
  `Graph.RenderAbilities`: stacked textures per column (min 5px columns), Other = total − abilities,
  a legend on the summary line, and `Graph.AbilityHover` for the top three at the cursor. Parsing
  and coverage were checked out of game on a real Heroic raid pull.

**Raid pulls, saving and comparing (2026-10-22, untested in game).**

- **Raid pulls, exporter side:** `-Mode auto|key|raid|boss`; auto takes whichever finished
  last, a key or a raid pull. A raid pull is an `ENCOUNTER_START`/`_END` pair whose difficulty is
  in `RaidDifficulty` (14–17, legacy 3–7/9, 33); `boss` takes any pull. The K record gains a 7th
  field, kind (`mplus` | `raid`); for a raid, level is the difficulty name and success is the
  kill flag. `ParseKey` labels it "Boss (Heroic) Kill/Wipe"; older exports with no kind read as
  `mplus`.
- **Reading the log:** the log is read SHARED (`FileShare.ReadWrite|Delete`) — WoW holds the
  live log open, and an exclusive open threw IOException while the game was running. It is
  STREAMED in two passes (find the span, then count), because a raid night's log was 663 MB;
  that took 7s.
- **The user's Logs folder is pruned by Raider.IO / Warcraft Logs archivers**, so older logs
  disappear into `RaiderIOLogsArchive`/`warcraftlogsarchive`. The exporter only looks in `Logs`.
- **Saved imports:** in `DPSReportCharDB.importedKeys`, as `{id, text, saved, zone, clock,
  seconds, pinned}`, where id is the K record so a re-import replaces. The newest 20 unpinned
  are kept, pinned are never trimmed. Parsed lazily (`LoadSaved`) from the Keys menu
  (`MenuUtil.CreateContextMenu`: Open / Keep forever / Delete).
- **Compare:** `view.compare` holds a fight object (not added to the fights list); there is a
  Compare menu. `Render` buckets both runs over `max(n1, n2)` (`Graph.Bucket`/`BucketValue`:
  a rate averages and is 0 past its end, a running total holds its final value). Bars split each
  column, left this run and right the other in grey. `Graph.ComparePlayer` matches `"you"` to
  `"you"`, else by short name. `Graph.CompareSummary` gives totals, % and averages; hover shows
  both values. The comparison maths was tested out of game.

### `/dpsprobe` -- a TEMPORARY diagnostic (2026-10-21)

`DPSReport_Probe.lua` (its own file and `.toc` line, so the main file is untouched). It measures two
wishlist ideas taken from the Forever addon "Rival" before anything is built on them. Unlisted --
`/dps` still ignores arguments.

1. **Threat:** for each group member AND their pet (counted separately, fields prefixed "pet ") against the target, is each of
   `UnitDetailedThreatSituation`'s five returns, `UnitThreatPercentageOfLead` and
   `UnitThreatSituation(unit, "target")` plain, secret or nil? Does a secret percentage still draw
   through `StatusBar:SetValue` and `SetFormattedText`? As a control it samples
   `UnitThreatSituation(unit)`, the call SquizzFrames' aggro border makes, which the user has seen
   working in keys and raids.
2. **Graph samples:** every second in combat it reads the Current DamageDone session (session,
   totals, duration, `GetSessionDurationSeconds`, the first five sources) and keeps up to 40 raw
   values. At +0.5s, +3s and +10s after combat it tests those STORED values for secret, `tostring`
   and arithmetic.

Counts are saved in `DPSReportDB.probe`, bucketed by `C_RestrictedActions` restriction plus
instance type. Commands: `on | off | report | clear`; it stays on across reloads. Remove the file
and its `.toc` line once answered. Tests 3 (addon messages) and 4 (`SetTradeMoney`) were
deliberately NOT built (user decision).

## Architecture

The file is organized top-to-bottom into sections separated by `-- ====...====` banners. Reading it roughly in order:

1. **Profile/roster/nickname state** (~L30–220) — per-character active profile, roster name caches (`rosterNameCache`, `specNameCache`, `guidNameCache`, `seenNameCache`), and an out-of-combat inspection queue (`ProcessInspectQueue`/`QueueGroupInspections`) used to resolve player specs/names since `NotifyInspect` is blocked in combat. `RefreshRosterCache` also fills `specIconToRole` (specIconID → TANK/HEALER/DAMAGER, never wiped) and `roleByName` (short name → assigned role, wiped with the roster); the MVP score reads them, preferring `specIconToRole` because snapshot entries carry `specIconID` and so stay resolvable after the group disbands.
2. **Settings** (~L223–480) — `DEFAULT_SETTINGS`, `LoadSettings`/`SaveSettings`, per-character profile switching (`SwitchProfile`), and meter layout persistence (`SaveMeterLayoutToSettings`/`ApplyMeterLayoutFromSettings`).
3. **Chat report building** (~L780–900) — `BuildReport`/`BuildSegmentReport` turn a `C_DamageMeter` session into chat lines; `SendLine(s)` picks the right chat channel.
4. **End-of-dungeon announce** (~L900–1230) — `BuildMythicAnnounce` picks the format from `settings.autoReportFormat`: `"summary"` builds the highlight reel via `BuildMythicSummaryReport` (helpers `CollectSummaryPlayers`, `TopBy`/`LowestBy`, `ComputeMVP`; `MVP_WEIGHTS` holds the role weighting), `"single"` delegates to `BuildSegmentReport` with a nil `topCount`, which means "whole group". Both the real announce and the Tools preview button call `BuildMythicAnnounce`, so the preview can't drift from what gets posted. All of it reads only the segment `SnapshotMythicRun` already captured, so every value is plain Lua and none of the taint rules below apply.
5. **Main event frame** (~L1290–1620) — registers `MAIN_EVENTS` (group/inspect/challenge-mode events), the `CHALLENGE_MODE_COMPLETED` snapshot-and-announce chain, and the minimap button.
6. **Options panel** (~L1620–2640) — a hand-rolled settings UI (`DPSReport_OpenOptionsPanel`) built from custom widget helpers (`CreateDRButton`, `CreateDRSlider`, `CreateDRCheckbox`, `CreateDRDropdown`, `ShowDRConfirm`), not Blizzard's Settings API. Split into sidebar categories by a local `NewPage(label)` helper: it opens a nav entry plus its own scroll frame, then reassigns the `content` and `yOffset` upvalues so the section code that follows lays widgets onto whichever page is current. `FinishPage` sets each page's scroll-child height. To add a category, call `NewPage` where the section starts — nothing else needs to change.
7. **Report widget** (~L2640–3300) — a small floating "quick report" frame (`CreateReportWidget`, `DPSReport_ToggleWidget`).
8. **Meter snap system** (~L3300–3600) — `MeterSnapSystem`: drag-to-snap alignment between meter frames (edge detection, snap-line overlays, anchor persistence).
9. **DPSMeter / MeterProto** (~L3600 onward) — the core live meter windows. `DPSMeter` is the manager (`NewMeter`, `RemoveMeter`, `ResetAll`, `SaveAllMeters`/`LoadAllMeters`); `MeterProto` is the per-meter-instance prototype covering frame creation, bar rendering, tooltips, the breakdown window (per-spell/per-target drill-down), chat reporting from a meter, and position persistence.

Two mode-name namespaces exist and are easy to confuse: `TYPE_MAP` keys (`dtaken`, `edamage`, …) name report types, while `METER_MODE_MAP` keys (`taken`, `avoidable`, …) name meter modes *and* the keys under `seg.modes` that `SnapshotMythicRun` writes. Anything reading a segment must use the `METER_MODE_MAP` spelling — `WIDGET_TO_SEG_MODE` in the report widget translates, and the Auto Report metric dropdown sidesteps the problem by storing `METER_MODE_MAP` keys directly. `METER_MODE_MAP` has no `EnemyDamageTaken` entry, so enemy damage is never captured into a segment and that metric is deliberately absent from the auto-report dropdown.

`BuildSegmentReport` sorts a *copy* of `modeData.entries` before ranking. The entry list is shared with the live meter, so sorting it in place would reorder bars underneath the user.

### Deaths

Deaths is the one metric where `C_DamageMeter` is not the source of truth, and `AggregateDeathEntries` (~L4395) is the single choke point every reader goes through: `MeterProto:LoadFromAPI`, `SnapshotMythicRun`, `BuildEntriesFromSessionID`, and the deaths branch of `BuildReport`. Anything new that reads deaths must go through it too.

It gets the list wrong in two ways. The session returns **one `combatSource` per death event**, each with `totalAmount` 0 — a player who died twice appears twice and the count is the number of rows, not any value on them. And it counts **Feign Death as a real death**, so a hunter who never died reports five or six.

Nothing in the session data separates a feign from a death afterwards, so `DeathTracker` (~L259–535) keeps its own tally instead: a 0.5s ticker over group units, edge-detecting `UnitIsDeadOrGhost` false→true. A feigning hunter reads as *alive* there, which is the whole point — `UnitIsFeignDeath` is kept as a second check but is not what does the work. Polling is also the only option left: the combat log is gone from the addon API in 12.0, and `UNIT_DIED` never fired reliably for off-screen members. Squizzumables' M+ death tally works the same way and is where the approach was proven.

**The tracker substitutes the whole list rather than correcting rows.** `AggregateDeathEntries(entries, scope)` calls `DeathTracker:BuildEntries(scope)` first and returns it if it is non-nil, folding the API's rows only as a fallback. Row-by-row correction was tried and cannot work: mid-key the API's rows carry no readable name or GUID to match a tally against, while unit APIs stay plain throughout. An empty list from the tracker is a real answer ("nobody died"), so callers must test it for nil, never for `#`.

`BuildEntries` emits **short** names in `name` (full name in `plainName`). `SnapshotMythicRun` stores every mode under a short name and `CollectSummaryPlayers` keys its rows off it — a "Bob-Realm" here would not merge with the damage list's "Bob", and the summary would rank a phantom player who did nothing but die.

Three scopes, because they answer to different resets: `current` (per-fight, reset on `PLAYER_REGEN_DISABLED`), `overall` (reset with `DPSMeter:ResetAll()`, which is what resets the Overall session), and `run` (reset on `CHALLENGE_MODE_START`, matching Blizzard's own key scope). Inside a key `run` stands in for `overall`, since they cover the same thing.

When the tracker declines to answer, that is deliberate — a tally that started late must not be trusted, because reporting zero for a player we never watched deletes real deaths rather than feigns:

- `runFromStart` is set at `CHALLENGE_MODE_START`. With it, the run tally is used unconditionally. It is deliberately **not** re-checked against `GetDeathCount()`, which can lead the poll by up to one tick and would flicker the list back to the API's on every death.
- Without it (logged in or reloaded mid-key) `C_ChallengeMode.GetDeathCount()` is the tiebreak. It is plain even mid-key and feign-free by construction — it is what adds the timer penalty — but has no per-player breakdown, so it serves only as proof that our breakdown is complete. It stops answering once the key ends, so it is captured at `CHALLENGE_MODE_COMPLETED` into `keyDeaths` alongside the other completion data, and cleared when a non-key fight starts.
- Outside a key there is no such total, so `CoversOverallByDuration` compares watched wall-clock against the session's combat time. Note `durationSeconds` is on the secret list and **comparing a secret throws** — thrown from there it took `MeterProto`'s refresh ticker down with it, which presented as a meter that silently stopped updating rather than as an error.

`UnitIsPlayer` gates the poll, so pets never enter the tally. `IsGroupPlayerEntry` (~L1200) does the same job on the *summary* side for the API-sourced modes: `C_DamageMeter` lists a mage's water elemental as its own source, and since a pet takes no avoidable damage it won "Least Avoidable DMG" outright. The test is the GUID prefix (`Player-` vs `Pet-`/`Creature-`), falling back to `specIconID` for segments saved before GUIDs were stored. It gates `CollectSummaryPlayers` only — the live meters still show pet damage, which is what people want there.

**A past fight's death times** (V1.31, 2026-11-05, untested in game). Each Deaths row carries `deathTimeSeconds` (-1 on Overall, which Blizzard shows no time for). `ReadSessionDeaths(sessionID)` reads them for `sid:` views and `DPSReport_History.lua`, which saves them as `f.deaths = {{n, c, t}}`. Whole runs have no per-row time, so `SnapshotSession` keeps `DeathTracker:BuildTimeline`'s rows as `modes.deaths.timeline` for `seg:` views, and history saves the same list. This session path is display and history only: it can include a Feign Death, and counts still go through `AggregateDeathEntries`.

**A death's hits come from its recap** (V1.27, `ReadDeathHits`). The Deaths session has no spell breakdown, so the bar tooltip and the breakdown's spell list used to be empty for it. `ReadDeathHits(entry, session, allDeaths)` collects the player's rows in the session's Deaths list (matched on GUID, else realm-stripped name, else `isLocalPlayer`; recap IDs count up, so the highest is newest), reads `C_DeathRecap.GetRecapEvents` and returns a `combatSpells`-shaped table, killing blow first, each hit carrying `hpText` -- shown in the `%` column, retitled **HP** -- and `rank` (its place within its death). **A player's deaths are folded into ONE meter row with a count** (`AggregateDeathEntries`), so: the tooltip shows the newest death and its title says "last of N deaths" (`deathCount`); the breakdown passes `allDeaths` and gets every death, newest first, each under an `isHeader` row. Bars for a death scale to its biggest hit, not the first row, since hits run in time order. Confirmed in game 2026-10-02, including the tooltip's "last of N deaths", and inside a Mythic+ key: read out of combat, the Deaths rows matched players there too, despite the "mid-key rows carry no readable name or GUID" note under Deaths above. Melee hits drop their spell ID so the rows say "Melee", not the stand-in spell's own name "Attack". Saved `seg:` runs keep no recap IDs, so they show a note instead. The tooltip's click line is the existing `tip.footer` with its text swapped; a separate hint line drawn there overlapped it (user screenshot 2026-10-02).

**Clicking a Deaths bar opens that player's death in Squizzcap** (V1.27, `OpenDeathInSquizzcap`, forward-declared at the top; CONFIRMED in game 2026-10-02, including after leaving the raid, since Squizzcap opens its SAVED deaths). It calls Squizzcap's one public global, `Squizzcap_OpenDeathOf(guid, name, isPlayer)`, which opens the newest death Squizzcap saved for that player (GUID match, else realm-stripped name) and returns true. Squizzcap saves group members' deaths itself from the meter's `deathRecapID`s, so nothing passes between the addons but this call. A `"?"` from `SafeStr` is passed as nil, never as an identity. Without Squizzcap, or when it has nothing saved for that player, the click falls through to the normal breakdown (with a chat line in the second case), and the bar tooltip shows a "Click: open this death in Squizzcap" hint only while the global exists.

`DeathTracker:PrintDiagnostics()` — the "Death Tracking Diagnostics" button under Tools — prints per unit whether `guid`/`dead`/`feign` came back readable or restricted, plus both totals. Which units the game lets an addon read is not documented and cannot be reasoned about from outside the game.

### The taint/secret-value constraint (critical, non-obvious)

As of WoW 12.0, `C_DamageMeter` values (names, numbers) returned **during combat** are tainted/"secret" Lua values — they cannot be read, concatenated, or converted to plain numbers/strings by addon Lua. This shapes large parts of the code:

- **In the live meter UI**, secret values can only be *displayed* via Blizzard's C-side formatting entry points: `AbbreviateNumbers(secretNum, opts)` produces a tainted-but-renderable string, and `FontString:SetFormattedText("%s", taintedStr)` renders it. They cannot be laundered to plain Lua numbers for arithmetic/sorting during combat.
- **Names** are resolved through `ResolveSourcePlainName` using the strongest available identifier first: `sourceGUID` (when itself not secret) → `seenNameCache`/`guidNameCache` (persisted, GUID-keyed, safe even when the live name is secret) → fall back to `Ambiguate(apiName, "short"|"none")` directly on the raw (possibly secret) API name, which is always safe to call. Do **not** fall back to the class/spec caches for name resolution — they map one name per class/spec slot and will misattribute names when two players share a class/spec.
- **Out of combat**, `SafeStr`/`LaunderNumber`/`FormatSecret` use `pcall(tostring, ...)` to convert secret values to plain Lua, which only succeeds outside combat. Chat report building (`BuildReport`) relies on this.
- When touching any code path that reads `C_DamageMeter.*` results, check whether it can run during combat and use the correct laundering strategy for that context — mixing them up either throws taint errors or silently fails to render.

### Theming

`DR_COLORS` is the palette every custom widget reads. `accent` and `accentDim` are overwritten **in place** with the player's class colour by `ApplyClassAccent()`, which runs at file load and again on `PLAYER_LOGIN` (the first point `UnitClass` is guaranteed to answer). In-place mutation is the whole trick: all ~35 accent call sites copy `DR_COLORS.accent[1..3]` at widget-creation time, and every frame is built after login, so nothing else has to know the colour changed. The gold literal left in the table is only the fallback when the class can't be resolved. Don't replace those tables with new ones — that breaks the mutation.

Blizzard's `UIPanelScrollFrameTemplate` scrollbar isn't part of `DR_COLORS`; `SkinDRScrollBar(scrollFrame)` tints it and probes for both the modern (`.Track`/`.Thumb`) and legacy (`ThumbTexture` + up/down buttons) shapes, skipping whatever it doesn't find. The two breakdown-window scroll frames deliberately hide their scrollbars, so the settings panel's is the only one that needs it.

### Persistence model

`DPSReportDB` (SavedVariables) holds: `profiles` (account-wide, keyed by profile name, each holding a full settings table cloned from `DEFAULT_SETTINGS`), `charData` (per-character active profile pointer and live meters, keyed by `charDataKey`), `nicknames` (account-wide), and `seenNames` (account-wide GUID → name cache). `LoadSettings()` also handles one-time migrations (legacy account-wide `activeProfile` → per-character, legacy `settings` → `profiles.Default`, `"raid"` channel → `"instance"`, and `autoReportType` from `TYPE_MAP` spellings to the `METER_MODE_MAP` ones the segment is keyed by).

⚠ **`charData` is keyed by `charDataKey`, not `charKey`** (V1.32, 2026-11-12). On retail they
are equal ("Name-Realm"). On WoW Forever `UnitName`'s second return is the character's SURNAME
(not a realm), and two characters may share a first name on one realm, so "Name-Realm" made them
share one entry: each loaded the other's meters and saved fight (user report). There
`charDataKey` is "First Surname-Realm"; on first login a character is seeded with a copy of the
old shared entry minus `segments` and every meter's `entries`. `charKey` stays "Name-Realm"
because nickname code matches it against other players' names (so same-first-name characters
still share a nickname, accepted). Anything new stored per character in `DPSReportDB` must use
`charDataKey`. Per-character SavedVariables are fine: Forever's WTF folders are
`<Realm>/<First>-<Surname>`, already distinct.

**Since V1.25 (2026-09-26):**

- **Saved M+ segments are PER CHARACTER**, in `DPSReportCharDB.segments`
  (`## SavedVariablesPerCharacter: DPSReportCharDB`). In `charData[charKey].segments` every
  character loaded every other character's ten runs, per-spell breakdowns included — most of a
  2.6 MB file. Each character's runs move across on its first login after the update
  (`LoadAllMeters`). ⚠ **The move only happens once the client is proven to save that
  variable** (`DPSMeter.segmentsPerChar`): a new `SavedVariablesPerCharacter` line is read at
  client start, not on `/reload`, and until a restart `DPSReportCharDB` is an unsaved global —
  moving runs into it then would lose them at logout. Proof is either the TOC metadata naming it
  or a `DPSReportCharDB.saved` marker that survived a round trip to disk. `SaveAllMeters` writes to
  whichever store `segmentsPerChar` chose.
- **`seenNames` expires**: entries unseen for 30 days are dropped at login. Last-seen stamps live
  in `DPSReportDB.seenNamesAt`; the out-of-combat source pass (~L4945) re-stamps everyone in the
  current fight, so regulars never age out. Legacy integer keys are removed there too.
  `seenNameCache` now IS `DPSReportDB.seenNames` (the local is reassigned at load; every closure
  captures the variable) instead of a full copy of it.
- `mythicRuns` was written by an old version and read by nothing; it is deleted at load.

**Since V1.26 (2026-09-29):**

- **Segments have a `kind`**: `"mplus"` (default, absent on old runs) or `"raid"`. Raid boss pulls are
  saved from `ENCOUNTER_END` (`saveRaidPulls`, on) and named "Boss (Heroic) - Wipe #3"; a pull already
  saved for the same `encounterID` is updated rather than duplicated, because ENCOUNTER_END can land
  before combat ends. **Each kind has its own cap** (`MAX_SEGMENTS` 10 keys, `DPSMeter.MAX_RAID_PULLS`
  20) so a raid night can never push saved keys out. Every "Last Run" feature skips `kind == "raid"`:
  it means your last KEY.
- **`PrintRunComparison`** (after a key, own chat only, never the group): your DPS, HPS (only when HPS
  >= half your DPS, so a DPS's leech never shows) and deaths vs the most recent saved run of the SAME
  dungeon, any level. M+ segments now carry `dungeon`/`level`/`date`; older ones fall back to parsing
  "Dungeon +N" from the name. **`compareLastRun` is OFF by default** (user decision 2026-09-29, before
  release) and every read is `== true`, so nil means off. The user's own profile may still hold `true`
  from the pre-release default; no migration was written since no player ever had it.

Note the shallow fill loop in `LoadSettings` (`if prof[k] == nil then prof[k] = v end`) copies by reference, so a nested table in `DEFAULT_SETTINGS` would be shared across every profile. That is why the summary line toggles are flat `autoSummary*` booleans rather than one table.

Meter window layout (position, size, mode, session, snap relationships) is stored per-profile in `settings.meterLayout` and reapplied via `ApplyMeterLayoutFromSettings`, separate from `DPSMeter:SaveAllMeters()/LoadAllMeters()` which persists the meter list itself.

These two stores update on very different schedules, and that is deliberate. `SaveAllMeters` writes `charData[charKey].meters` on every drag, resize, mode change and logout — it is the live position. `SaveMeterLayoutToSettings` writes `settings.meterLayout` **only** when the user clicks "Save Current" or creates a profile — the profile is a snapshot you explicitly take, and "Load Profile" restoring it is the user's recovery path when the live position goes wrong. Do not wire layout saving into the live events; that removes the recovery path.

`DPSMeter.metersLoaded` guards `SaveAllMeters` against writing before `LoadAllMeters` has run. `LoadAllMeters` is deferred ~2s after `PLAYER_LOGIN`, so between login and that call `DPSMeter.meters` is empty — and any save in that window persists an empty list, destroying every saved meter and position. The next login then takes the "first run" branch and rebuilds one default meter at the default position. `PLAYER_REGEN_ENABLED` → `DoCombatEnd` → `SnapshotSegment` → `SaveAllMeters` is the path that actually triggers it, which is why it presented as "reloading during combat loses my layout". Any new `SaveAllMeters` caller inherits the guard; do not bypass it.

### Addon inter-communication

Uses `C_ChatInfo.RegisterAddonMessagePrefix("DPSReport")` + `CHAT_MSG_ADDON` to broadcast/receive nicknames between group members running the addon (`BroadcastNickname`/`OnAddonMessage`), populating the shared `nicknameCache`.

**Exporter watch mode (2026-10-22): `-Watch` / `Tools\Watch And Copy.cmd`.** It polls the newest
log every 2s and reads only the bytes appended since the last poll. Two starting cases: a log that
is already open at start begins at its current end; a log created later is read from the start.
It reads shared, complete lines only.

- **Triggers:** a `CHALLENGE_MODE_END` exports with mode `key`. An `ENCOUNTER_END` exports with
  mode `boss` only when the watcher has not seen a `CHALLENGE_MODE_START` (dungeon bosses inside a
  key wait for the whole key).
- **Dedupe:** each export is compared with the last one copied by its K record, so a repeat is
  skipped. This matters because the game logs a reset `CHALLENGE_MODE_END` just before a key
  starts, which would otherwise re-copy the previous key.
- **Each export re-reads the whole file:** about 3s for 120 MB; longer on a raid night's
  600 MB log.
- **Tested** by replaying the Ula'tek pull's tail into a scratch folder while it ran: the pull
  was copied 2.9s later.

**Tray app (2026-10-23): `Tools/TrayApp.cs` -> `DPS Report Exporter.exe`, built by `Tools/Build.cmd`.**
The watch mode above without a console window. `Build.cmd` uses the .NET Framework 4 `csc.exe` that
ships with Windows (so C# 5 only: no `$""`, `?.` or `=>` members), compiles twice (pass 1 runs the
exe with `--write-icon icon.ico`, which DRAWS the icon as a PNG-in-ICO; pass 2 embeds it), and
kills a running copy first. The `.exe` and `icon.ico` are gitignored; `Tools` is not packaged.

- **Same logic as `-Watch`** (`ReadNewLines`, triggers, K-record dedupe), polled on a 2s
  `System.Threading.Timer` guarded by an `Interlocked` busy flag. Exports run off the UI thread and
  results are `Post`ed back: the clipboard needs the STA UI thread (`SetDataObject` retries 10x).
- **Menu:** Show recent exports (also double-click), Copy last key, Copy last boss pull, Pause
  watching, Start with Windows (`HKCU\...\Run`, value "DPS Report Exporter"), Open / Change log
  folder, Exit. Notifications are balloon tips (toasts on Windows 10/11).
- **Recent exports:** the last 20, in memory only, each re-copyable from the window (closing the
  window only hides it).
- **Settings:** `%AppData%\DPSReportExporter\settings.txt` (`logFolder`, `paused`, `welcomed`).
  The default log folder is the first that exists of: four levels up from the exe, the launcher's
  registered `InstallPath` (HKLM WOW6432Node Blizzard Entertainment\World of Warcraft) + `Logs`, then
  the two usual install folders -- the downloaded exe runs from anywhere. A single-instance mutex
  stops a second copy.
- **Distribution (2026-10-23):** `release.yml`'s `exporter` job builds it on `windows-latest` with
  the same `Build.cmd` (its `pause`s are skipped when `CI` is set) and attaches it to the tag's release
  as `DPS-Report-Exporter.exe` -- hyphens, because GitHub turns spaces in asset names into dots, and
  the download page matches that exact name. `docs/` is the download page, published by `pages.yml`
  to https://squizzcheeze.github.io/DPS-Report/ on any push touching it (Pages source = GitHub
  Actions); its Download button asks the API for the newest release carrying the exe, falling back to
  the releases page. `docs` is in `.pkgmeta`'s ignore list. Version info comes from the `[assembly:]`
  attributes at the top of `TrayApp.cs`; bump `AssemblyVersion` when the app changes.
- **Tested** by pointing it at a scratch folder and appending the Ula'tek tail: copied 4.8s later,
  the same export the script makes.
