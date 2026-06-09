# Sample: How SaturationCalc consumes presets.json

`sample-presets.json` is a realistic fixture showing the full `presets.json` structure.
This guide walks through the **Option B derivation** of `engagementsPerChannel` using
the Ticonderoga cross-link as an example.

## The data: Ticonderoga engaging an incoming AAW salvo

From `sample-presets.json`:

```json
{
  "id": "usn_cg_ticonderoga",
  "name": "Ticonderoga-class",
  "maxSpeedKnots": 32,
  "weaponChannels": 4,          // ← headline saturation cap
  "directors": [
    {
      "illuminatorId": "SPG-62",
      "weaponChannels": 2,
      "maxRangeNm": 48.6
    },
    {
      "illuminatorId": "SPG-62",
      "weaponChannels": 2,
      "maxRangeNm": 48.6
    },
    {
      "illuminatorId": "SPY-1A",    // excluded from headline; command guidance
      "weaponChannels": 24,
      "type": "DirectedSearch"
    }
  ],
  "mounts": [
    {
      "launcherId": "MK13",          // look up in launchers[]
      "weaponType": "Missile"
    }
  ],
  "loadouts": [
    {
      "name": "Default",
      "ammo": [
        {
          "ammoId": "usn_rim-66c",   // look up in missiles[]
          "count": 32,
          "isMissile": true
        }
      ]
    }
  ]
}
```

## Step 1: Extract the defense parameters

```javascript
const ship = presets.ships[0];                    // Ticonderoga
const missile = presets.missiles[0];              // RIM-66C
const launcher = presets.launchers[0];            // MK13

// Headline channels (Targeting directors only)
const channels = ship.weaponChannels;             // 4
  // = sum of directors where type === 'Targeting'
  // = 2 (SPG-62 #1) + 2 (SPG-62 #2) = 4
  // (SPY-1A DirectedSearch is excluded from headline)

// SAM performance
const pk = missile.killProbability;               // 0.8
const missileSpeedKnots = missile.speedKnots;    // 600
const missileMaxRangeNm = missile.maxRangeNm;    // 70

// Launcher cycle
const reloadTimeS = launcher.reloadTimeS;         // 4.5 seconds
const fireRatePerMin = launcher.fireRatePerMin;  // 13.33 (fallback if reload is null)
```

## Step 2: Compute time per engagement

The user sets an **engagement geometry**, e.g.:
```javascript
const attackerSpeedKnots = 450;           // incoming raid
const closingSpeed = attackerSpeedKnots + ship.maxSpeedKnots;  // 482 kt
const contactRangeNm = 80;                // detected at 80 nm
const interceptRangeNm = 50;              // pick a defensive range (half max)
const rangeToTraverse = contactRangeNm - interceptRangeNm;     // 30 nm
const raidWindowSec = (rangeToTraverse / closingSpeed) * 3600; // ≈ 224 seconds
```

Then derive the engagement cycle:
```javascript
const flightTimeS = (interceptRangeNm / missileSpeedKnots) * 3600;
  // (50 nm / 600 kt) * 3600 = 300 seconds = 5 minutes
  // (High altitude interception; closer range would be faster)

const cycleSec = reloadTimeS ?? (60 / fireRatePerMin);
  // 4.5 seconds (reload) + 2 seconds (re-aim) = 6.5 sec assumed
  // (The game gives reloadTimeS only; re-aim time is your estimate)

const timePerEngagementSec = flightTimeS + cycleSec;
  // 300 + 6.5 = 306.5 seconds per SAM
```

## Step 3: Derive engagements per channel

```javascript
const engagementsPerChannel = Math.floor(raidWindowSec / timePerEngagementSec);
  // Math.floor(224 / 306.5) = Math.floor(0.73) = 0
  // ← Oops! No complete engagement cycle fits in 224 seconds.
  // The raid is too short (or intercept range too shallow).
```

**Adjustment:** If you use **max range** instead:
```javascript
const interceptRangeNm = missileMaxRangeNm;   // 70 nm
const rangeToTraverse = 80 - 70;              // 10 nm
const raidWindowSec = (10 / 482) * 3600;      // ≈ 75 seconds

const flightTimeS = (70 / 600) * 3600;        // 420 seconds = 7 minutes
// Still doesn't fit! Long-range interception is a single shot per channel.
```

**Better scenario:** Close-range intercept (shorter flight time):
```javascript
const interceptRangeNm = 30;
const rangeToTraverse = 50;
const raidWindowSec = (50 / 482) * 3600;      // ≈ 374 seconds

const flightTimeS = (30 / 600) * 3600;        // 180 seconds
const cycleSec = 6.5;                          // (reload + re-aim)
const timePerEngagementSec = 186.5;

const engagementsPerChannel = Math.floor(374 / 186.5);  // 2
```

## Step 4: Compute total intercept capacity

```javascript
const totalIntercepts = channels × engagementsPerChannel;
  // 4 × 2 = 8 simultaneous intercepts across all channels

const missilePoolAvailable = 32;               // loadout count
const leakers = Math.max(0, N - Math.round(totalIntercepts × pk));
  // If N = 12 inbound: 12 - round(8 × 0.8) = 12 - 6 = 6 leakers
  // If N = 20 inbound: 20 - round(8 × 0.8) = 20 - 6 = 14 leakers
  // If N = 6 inbound: max(0, 6 - 5) = 1 leaker
```

## Key points for implementation

1. **`weaponChannels` is pre-computed:** It's the sum of `directors[]` where
   `type === 'Targeting'`. Don't re-sum; just read the ship's headline.
   Exclude `DirectedSearch` directors (those go into command-guidance modeling separately).

2. **`reloadTimeS` is privileged:** Prefer it over `fireRatePerMin`. If both are null,
   flag it and treat as single-shot (`engagementsPerChannel = 1`).

3. **Flight time dominates:** The game has high-altitude engagement envelopes (missiles
   fly 5+ minutes even at close range). Most raid windows are shorter, so you often get
   0–1 engagements per channel. The saturation advantage comes from width (many channels)
   and pool depth (reload capacity), not re-engagement cycles.

4. **Null values:** Always null-check `killProbability` before arithmetic. Missing values
   are intentional (mod data, incomplete game specs) — pick sensible defaults per guidance
   family, document them, and let the user override.

5. **SPY-1A (DirectedSearch):** Kept in `directors[]` but **excluded** from the headline
   `weaponChannels`. Model it separately if your planner wants to simulate Aegis command
   guidance (simultaneous guidance without dedicated channels).

6. **CIWS:** For last-ditch, ignore `engagementsPerChannel` and use the launcher's
   `missileInterceptChance` directly (it's a literal %). Reload time is irrelevant
   (continuously spinning).

---

**Real run:** To test against your Sea Power install:
```bash
npm run parse  # → presets.json
```
Compare the cross-link structure, null patterns, and coverage counts against this sample.
