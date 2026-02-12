# EMU Baseball Game Tracker - Project Memory Document

**Last Updated:** February 11, 2026  
**Project Status:** Active Development  
**Current File:** `emu-game-tracker-updated.html`

---

## PROJECT OVERVIEW

This is a comprehensive baseball game tracking application for Eastern Michigan University (EMU) baseball team. It's a single-file HTML application with embedded JavaScript that runs entirely in the browser using localStorage for data persistence.

### Core Purpose
- Track live baseball games pitch-by-pitch
- Manage team rosters and opponent data
- Generate advanced sabermetric statistics
- Create professional-looking dashboards with color-coded performance metrics

---

## ARCHITECTURE

### Technology Stack
- **Pure HTML/CSS/JavaScript** - No frameworks, no build process
- **localStorage** - All data persists in browser storage
- **Single File** - Entire app in one `.html` file (~6,800 lines)

### Data Structure

#### Main Storage Object (`store`)
```javascript
{
  roster: [],              // EMU players
  opponents: [],           // Opponent teams with their rosters
  games: [],              // Game metadata
  gameStats: {},          // Live game data (key: gameId)
  overviews: {},          // Pre-game lineup setup (key: gameId)
  season: {}              // Season cumulative stats
}
```

#### Game Stats Structure (`gameStats[gameId]`)
```javascript
{
  status: 'live',
  inningScores: { emu: [], opp: [] },
  emuHitters: [],         // Array of hitter records
  oppHitters: [],
  emuPitchers: [],        // Array of pitcher records
  oppPitchers: [],
  baserunners: { b1: null, b2: null, b3: null },
  paSequence: [],         // Sequential PA tracking (CRITICAL for advanced stats)
  halfInningOuts: {}      // Tracks outs per half-inning
}
```

#### PA Sequence Record (paSequence)
**This is the foundation for all advanced metrics:**
```javascript
{
  seq: number,                    // Sequence number
  side: 'emu' | 'opp',
  playerId: string,               // Batter ID
  pitcherId: string,              // Pitcher ID (added recently)
  inning: number,
  order: number,                  // Batting order position
  code: string,                   // Result code (1B, 2B, HR, K, BB, etc.)
  rbi: number,
  r: number,                      // Runs scored
  pitches: [],                    // Array of pitch objects
  basesBefore: { b1, b2, b3 },   // Bases BEFORE this PA
  basesAfter: { b1, b2, b3 },    // Bases AFTER this PA
  quality: {                      // Quality flags
    hardContact: boolean,
    bf: boolean,                  // Batter's fault
    moveRunner: boolean,
    eightAb: boolean,            // 8+ pitch AB
    bbHbp: boolean
  }
}
```

#### Pitch Object
```javascript
{
  type: string,        // FB, SL, CH, CB, etc.
  result: string,      // Ball, SwK, CalK, Foul, InPlay, HBP
  zone: number | null  // 0-44 zone number (9-35 = strike zone)
}
```

---

## KEY FEATURES BY SECTION

### 1. ROSTER MANAGEMENT
- **Location:** "My Roster" tab
- **Functionality:**
  - Add/edit/delete EMU players
  - Fields: Name, Number, Position, Bats, Throws
  - Import/Export via JSON
  - Manages `store.roster` array

### 2. OPPONENT MANAGEMENT
- **Location:** "Opponents" tab
- **Functionality:**
  - Manage opponent teams
  - Each opponent has their own roster
  - Import/Export opponent rosters
  - Manages `store.opponents` array

### 3. SCHEDULE MANAGEMENT
- **Location:** "Schedule" tab
- **Functionality:**
  - Add games with: Date, Time, Opponent, Location
  - Games stored in `store.games` array
  - Each game has unique ID
  - Shows game status (Setup/Ready)

### 4. GAME OVERVIEW (Pre-Game Setup)
- **Location:** Click game from schedule
- **Functionality:**
  - Select starting pitcher (EMU and opponent)
  - Build batting lineups (9 positions)
  - Assign fielding positions
  - Data stored in `store.overviews[gameId]`

### 5. LIVE GAME TRACKING
- **Location:** "View Lineup & Track Game" from overview
- **Critical Flow:**

#### Pitch Tracking
1. Select pitch type (FB, SL, CH, CB, etc.)
2. Click zone on 45-zone grid (0-44)
3. Select result (Ball, SwK, CalK, Foul, InPlay, HBP)
4. Click "Add Pitch"
5. System calculates count automatically

#### Count Logic (IMPORTANT)
- **Balls:** Ball result adds to ball count
- **Strikes:** SwK, CalK add strike (unless already 2 strikes)
- **Fouls:** Add strike ONLY if < 2 strikes (stay at 2 with foul)
- **Strikeout:** SwK or CalK with 2 strikes BEFORE that pitch
- **Walk:** 4th ball
- **Terminal Pitch Detection:** Auto-shows "Quick Result" when PA ends

#### PA Result Entry
After terminal pitch (K, BB, InPlay, HBP):
1. Quick Result section appears
2. Select result code (1B, 2B, 3B, HR, GO, FO, etc.)
3. Mark quality attributes (Hard Contact, BF, Move Runner, etc.)
4. System auto-advances baserunners
5. Can manually adjust bases
6. Click "Log PA"

#### Data Flow on PA Completion
```javascript
// 1. Create PA record
const paRecord = { code, rbi, r, pitches, basesBefore, basesAfter, quality }

// 2. Add to paSequence with pitcherId
gs.paSequence.push({
  seq, side, playerId, pitcherId, inning, order,
  code, rbi, r, pitches, basesBefore, basesAfter, quality
})

// 3. Update hitter stats
hitter.absByInning[inning] = [paRecord]
updateSeasonHitter(playerId, code, rbi, r)

// 4. Update pitcher stats
curPitcher.pitches += pitchCount
curPitcher.strikes += strikeCount
// ... etc
```

### 6. DASHBOARDS

#### Hitter Dashboard
**View Modes:**
1. **Season Stats** - Full sabermetrics
   - Columns: PA, AB, H, R, HR, RBI, BB, K, SB, AVG, OBP, SLG, OPS, Hard%, ISO, BABIP, wOBA, wRC+, P/PA
   - Color-coded cells (green=great, yellow=good, red=bad)

2. **Situational Hitting**
   - 4 sections: Bases Empty, Runners On, RISP, 2 Outs RISP
   - Each: PA, AVG, OBP, SLG, QAB%, Hard%

3. **RISP**
   - PA, AB, H, HR, RBI, BB, K, AVG, OBP, SLG, OPS, QAB%, Hard%

4. **2 Strike Hitting**
   - Filters PAs that reached 2-strike count
   - PA, AB, H, HR, BB, K, AVG, OBP, SLG, OPS, K%, QAB%, Hard%

5. **2 Out Hitting**
   - Filters PAs with 2 outs before PA started
   - PA, AB, H, HR, RBI, BB, K, AVG, OBP, SLG, OPS, QAB%, Hard%

#### Pitcher Dashboard
**View Modes:**
1. **Season Stats** - Traditional pitching
   - IP, H, R, ER, BB, K, HR, ERA, WHIP, K/9, BB/9, etc.

2. **Pitching KPI** - Advanced pitch metrics
   - Pitches, Strikes, Strike%, BF, 1PK, 1PK%, Q.BF, Rt2, Rt2%, K, K%, BB+HBP, BB+HBP%, Swings, Whiff, Whiff%

3. **Pillars of Pitching** - NEW (grouped metrics)
   - **High Pressure:** Pitch Count, Strikes, Zone%, Chase%
   - **We're NASTY:** Whiff%, IZ Whiff%, OZ Whiff%
   - **Thumb Collection:** Hard%, wOBA, xwOBA

---

## CRITICAL CALCULATIONS & FORMULAS

### Sabermetrics

#### wOBA (Weighted On-Base Average)
```javascript
wOBA = (0.69×BB + 0.72×HBP + 0.89×1B + 1.27×2B + 1.62×3B + 2.10×HR) / PA
```

#### wRC+ (Weighted Runs Created Plus)
```javascript
// League average wOBA = 0.320
wRC+ = ((wOBA - 0.320) / 1.157 + 0.320) / 0.320 × 100
```

#### ISO (Isolated Power)
```javascript
ISO = SLG - AVG
```

#### BABIP (Batting Average on Balls In Play)
```javascript
BABIP = (H - HR) / (AB - K - HR + SF)
```

### Pitcher Metrics

#### Strike Zone Definition
```javascript
// Zone grid is 0-44
// Strike zone = zones 9-35
const isStrikeZone = zone >= 9 && zone <= 35
```

#### Zone% (equals Strike%)
```javascript
Zone% = strikes / totalPitches × 100
```

#### Chase%
```javascript
// ANY swing on pitch outside zone
Chase% = ozSwings / ozPitches × 100
where ozSwings = SwK + Foul + InPlay outside zone (zones <9 or >35)
```

#### Whiff%
```javascript
Whiff% = SwK / totalSwings × 100
where totalSwings = SwK + Foul + InPlay
```

#### IZ Whiff%
```javascript
IZ_Whiff% = SwK_in_zone / swings_in_zone × 100
```

#### OZ Whiff%
```javascript
OZ_Whiff% = SwK_outside_zone / swings_outside_zone × 100
```

#### Hard%
```javascript
// Uses quality.hardContact flag from PA tracking
Hard% = hardContactPAs / ballsInPlay × 100
```

### Quality AB (QAB)
A PA counts as QAB if ANY of these are true:
- Hard Contact clicked
- BF (Batter's Fault) NOT clicked AND reached base
- Move Runner clicked
- 8+ pitch AB
- BB or HBP

---

## RECENT FIXES & UPDATES (Session History)

### 1. Count Logic Fix (Feb 11, 2026)
**Problem:** SwK and CalK were counting as automatic strikeouts
**Fix:** 
- SwK/CalK only add 1 strike
- Only strikeout when there are 2 strikes BEFORE the SwK/CalK
- Fouls stay at 2 strikes (don't add 3rd strike)

### 2. Walk Detection (Feb 11, 2026)
**Problem:** Count reaching 4 balls wouldn't trigger Quick Result
**Fix:** Added walk detection - 4th ball triggers BB auto-fill

### 3. Pitcher Selection (Feb 11, 2026)
**Problem:** Pitcher selected in overview wasn't appearing in game view
**Fix:** Updated `goToLineup()` to properly sync pitcher arrays

### 4. Dashboard Enhancements (Feb 11, 2026)
**Added:**
- QAB% and Hard% columns to: Situational, RISP, 2 Strike, 2 Out hitting tabs
- Pillars of Pitching tab with grouped metrics

### 5. Pillars of Pitching Data Fix (Feb 11, 2026)
**Problem:** Only showing Pitch Count and Strikes
**Root Cause:** `pitcherId` and `hardHit` weren't being saved to paSequence
**Fix:**
- Added `pitcherId` to paSequence records
- Changed Hard% to use `quality.hardContact` (already saved)
- Updated logic to use KPI aggregated data for pitch/strike counts
- Made backward compatible with old data

---

## DATA PERSISTENCE

### localStorage Keys
```javascript
'gametracker-roster'      // EMU roster
'gametracker-opponents'   // Opponent teams
'gametracker-games'       // Schedule
'gametracker-gamestats'   // Live game data
'gametracker-overviews'   // Pre-game setups
'gametracker-season'      // Season stats
```

### Import/Export
- Click "Import Data" / "Export Data" buttons
- JSON format
- Can selectively import roster, opponents, or full data

---

## CODE ORGANIZATION

### Main Sections (Line Numbers Approximate)
- **Lines 1-1400:** HTML Structure & CSS
- **Lines 1400-2100:** Data Management (save/load/init)
- **Lines 2100-2500:** Schedule & Overview UI
- **Lines 2500-4400:** Dashboard Rendering (Hitters & Pitchers)
- **Lines 4400-5000:** Stat Calculations
- **Lines 5000-5500:** Deep Stats & Sabermetrics
- **Lines 5500-6500:** Live Game Tracking (PA Entry)
- **Lines 6500-6800:** Utilities & Helpers

### Key Functions

#### Data Management
- `saveAll()` - Save entire store to localStorage
- `loadData()` - Load store from localStorage
- `initStore()` - Initialize empty data structure

#### Stats Calculations
- `calcHitterStats(abs)` - Basic hitting stats
- `calcDeepHitterStats(abs)` - Advanced metrics (QAB%, Hard%, etc.)
- `aggregatePitcherRecords(records)` - Sum pitcher stats
- `getPitcherRecordsForPlayer(id, gameIds, side)` - Get pitcher data

#### Dashboard Building
- `buildHitterTable()` - Season stats table
- `buildSituationalTable()` - Situational hitting
- `buildRISPTable()` - RISP stats
- `buildTwoStrikeTable()` - 2-strike hitting
- `buildTwoOutTable()` - 2-out hitting
- `buildPitcherTable()` - Traditional pitching
- `buildPitcherKPITable()` - KPI metrics
- `buildPitcherPillarsTable()` - Pillars of Pitching

#### Game Tracking
- `goToLineup()` - Enter game view
- `startPA()` - Begin new PA
- `addPitch()` - Log pitch
- `undoPitch()` - Remove last pitch
- `logPA()` - Complete PA and save
- `advanceRunners()` - Calculate base advancement

---

## KNOWN ISSUES & LIMITATIONS

### Current Limitations
1. **No actual pitcherId on old data** - PAs before Feb 11 don't have pitcherId, so Pillars metrics show all opponent PAs (not pitcher-specific)
2. **xwOBA = wOBA** - No exit velocity data, so expected wOBA equals actual wOBA
3. **2-Out tracking simplified** - Uses paSequence to calculate outs, may not be 100% accurate for edge cases
4. **Single pitcher per half-inning** - Doesn't track pitcher changes mid-inning (uses last pitcher)

### Edge Cases
- **Pinch hitters:** System allows changing batter, but order stays same
- **Defensive substitutions:** Manual position changes supported
- **Extra innings:** Automatically extends beyond 9 innings
- **Undo:** Can undo last PA, but doesn't restore baserunners perfectly

---

## TESTING CHECKLIST

When making changes, verify:
1. ✅ Count logic (balls, strikes, strikeouts, walks)
2. ✅ PA logging (saves to paSequence with all fields)
3. ✅ Pitcher tracking (pitcherId saved correctly)
4. ✅ Quality flags (hardContact, bf, moveRunner, etc.)
5. ✅ Dashboard rendering (all view modes work)
6. ✅ Color coding (thresholds working)
7. ✅ Data persistence (save/load/refresh)
8. ✅ Import/Export (JSON format valid)

---

## DEVELOPMENT WORKFLOW

### Making Changes
1. Edit `emu-tracker-fresh.html` in `/home/claude/`
2. Test changes
3. Copy to `/mnt/user-data/outputs/emu-game-tracker-updated.html`
4. User downloads from outputs

### Common Tasks

#### Adding a New Stat Column
1. Calculate stat in appropriate function (e.g., `calcDeepHitterStats`)
2. Add column header in table builder (e.g., `buildHitterTable`)
3. Add data cell with formatting
4. Add color coding if needed

#### Adding a New Dashboard View
1. Add option to dropdown (HTML section ~line 1300)
2. Create builder function (e.g., `buildNewTable()`)
3. Add case to view switcher (e.g., `buildEmuHitterSheet`)
4. Implement calculations using paSequence data

#### Fixing a Bug
1. Search for relevant function using grep
2. Check data flow (paState → paRecord → paSequence → dashboard)
3. Verify calculations against paSequence structure
4. Test with existing game data

---

## FILE STRUCTURE REFERENCE

### Working File Location
- **Current file:** `/home/claude/emu-tracker-fresh.html`
- **Output file:** `/mnt/user-data/outputs/emu-game-tracker-updated.html`

### How to Access
```bash
# View file
view /home/claude/emu-tracker-fresh.html

# Search for function
grep -n "functionName" /home/claude/emu-tracker-fresh.html

# Copy to output
cp /home/claude/emu-tracker-fresh.html /mnt/user-data/outputs/emu-game-tracker-updated.html
```

---

## CONTACT & HANDOFF NOTES

### For Next Session
1. **Main file is:** `emu-tracker-fresh.html` (~6,800 lines)
2. **Current state:** Fully functional with all recent fixes
3. **Data location:** Browser localStorage (user's local machine)
4. **No backend:** Pure client-side application

### If User Reports Issues
1. Ask which dashboard/view mode
2. Check if using old game data (pre-Feb 11) - may not have pitcherId
3. Verify they refreshed after downloading new file
4. Check browser console for errors (F12)

### Priority Features (If Requested)
- [ ] Pitcher change mid-inning tracking
- [ ] Export to CSV/Excel
- [ ] Print-friendly reports
- [ ] Mobile responsive improvements
- [ ] Undo improvements (multi-level undo)

---

## QUICK REFERENCE

### Result Codes
- **Hits:** 1B, 2B, 3B, HR
- **Outs:** K, KL, GO, FO, LO, PO, FC, SF, SH
- **Non-outs:** BB, HBP, CI, E, ROE

### Zone Grid
```
Strike Zone = 9-35
Outside Zone = 0-8, 36-44

Grid Layout (0-44):
 0  1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31 32 33 34
35 36 37 38 39 40 41
42 43 44
```

### Pitch Types
FB, SL, CH, CB, CT, SP, KN, other

### Quality Flags
- **HH** - Hard Contact
- **BF** - Batter's Fault (productive out)
- **MR** - Move Runner
- **8AB** - 8+ pitch at-bat
- **BB+HBP** - Walk or hit by pitch

---

## END OF MEMORY DOCUMENT

**Version:** 1.0  
**Created:** February 11, 2026  
**Purpose:** Complete project context for seamless continuation in Claude Code

This document contains everything needed to understand, modify, and extend the EMU Baseball Game Tracker application.
