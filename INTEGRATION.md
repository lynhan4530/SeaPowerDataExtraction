# INTEGRATION — presets.json → Saturation Planner

> How the **Saturation Planner** (`SeaPowerSaturationCalc`) consumes `presets.json`.
> The contract is the JSON schema only (see `src/schema.ts`); the parser writes raw
> game facts, the app derives tactical numbers. This doc pins the field mapping and the
> **Option B (time-windowed)** derivation of `engagementsPerChannel`, decided 2026-06.

## Why the parser does NOT emit `engagementsPerChannel`

`engagementsPerChannel` is **not a Sea Power stat** — the game never exposes it. It is a
*derived modeling parameter* that depends on the **raid geometry** (launch range, missile
speed → how long targets stay in range), which is a **planner input**, not game data.

Putting it in `presets.json` would bake one assumed raid window into static data and make
it wrong for every other engagement. So the parser emits the **raw facts** below and the
app derives engagements per channel at calc time from the user's chosen engagement window.

## Phase-2 `weaponSystems` field mapping

The app's target shape and where each field comes from in `presets.json`:

| App field              | Source in presets.json                                  | Notes |
|------------------------|---------------------------------------------------------|-------|
| `name`                 | `missiles[].name` (or `illuminators[].name`)            | localized; falls back to prettified id |
| `guidance`             | `missiles[].guidance`                                   | `SARH \| ARH \| IR \| ARM \| Laser \| TV \| ActiveSonar \| PassiveSonar \| WakeHoming \| None \| Unknown` |
| `channels`             | `ships[].weaponChannels` (headline) **or** per-director `illuminators[].weaponChannels` | simultaneous missiles a hull/radar can guide — the saturation cap |
| `pk`                   | `missiles[].killProbability`                            | base hit/kill prob [0,1]; `null` if the game doesn't specify |
| `minRangeNm`           | `missiles[].minRangeNm`                                 | |
| `maxRangeNm`           | `missiles[].maxRangeNm`                                 | |
| `engagementsPerChannel`| **derived in the app** (see below)                      | NOT in presets.json |

For **CIWS** (gun-based last-ditch), `pk` comes from the launcher instead of a missile:
`launchers[].missileInterceptChance` (literal intercept %; divide by 100 for [0,1]).

## Deriving `engagementsPerChannel` (Option B)

```
engagementsPerChannel = floor(raidWindowSec / timePerEngagementSec)
totalIntercepts       = channels × engagementsPerChannel
leakers               ≈ max(0, N − round(totalIntercepts × pk))
```

- **`raidWindowSec`** — planner input. How long the inbound salvo is within the
  defender's engagement envelope. Drive this from your attack geometry, e.g.
  `(maxEngageRangeNm − minEngageRangeNm) / closingSpeedKnots × 3600`.

- **`timePerEngagementSec`** — estimate per channel from presets.json fields:
  ```
  flightTimeSec   = (interceptRangeNm / sam.speedKnots) × 3600
  cycleSec        = launcher.reloadTimeS ?? (60 / launcher.fireRatePerMin)
  timePerEngagement ≈ flightTimeSec + cycleSec      // fly-out + re-aim/reload before next shot
  ```
  Pick `interceptRangeNm` from your geometry (often mid-envelope, or `sam.maxRangeNm`).
  `cycleSec` falls back to `fireRatePerMin` when `reloadTimeS` is null; if both are null,
  treat the channel as single-shot (`engagementsPerChannel = 1`) and surface a warning.

### Resolving the chain for a given hull

Everything needed is cross-linked on the `ShipPreset`:

1. **channels** — sum `directors[]` where `type === 'Targeting'` (already pre-summed into
   `ships[].weaponChannels`). `DirectedSearch` directors (e.g. Aegis SPY-1) are kept in
   `directors[]` but **excluded** from the headline so you can model command guidance yourself.
2. **the SAM** — walk `loadouts[].ammo[]` where `isMissile`, look up `missiles[]` by `ammoId`,
   filter to `role === 'AAW'` → that missile's `speedKnots`, ranges, `killProbability`.
3. **the launcher** — `mounts[]` (matched to the SAM's weapon system) → `launchers[]` by
   `launcherId` → `reloadTimeS` / `fireRatePerMin`.

## Null / fallback rules

- Unknown numerics are `null`, never omitted. Always null-check before arithmetic.
- Missing `killProbability` → pick an app-side default per guidance family (document it);
  do **not** assume 0.
- Mod-sourced entities may be unlocalized (`name` is a prettified id) — that's expected,
  mods ship no language files.

## Producing the file

```bash
npm run parse          # auto-discovers the Steam install + honors mod load order
# or pin paths explicitly:
node src/cli.ts --game "<Sea Power dir>" --mods "<workshop/1286220 dir>" --out presets.json
```

Output also writes `presets.warnings.log` (unresolved links, override collisions). Both are
gitignored — regenerate per machine. Verified end-to-end against game **v0.7.10**.
