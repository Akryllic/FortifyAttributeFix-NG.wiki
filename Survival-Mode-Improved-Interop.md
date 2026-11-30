# Survival Mode Improved Interop

## In short
Survival Mode Improved - SKSE (SMI) writes its cold, hunger, and fatigue penalties into the exact same `permanent` modifier slot that Skyrim uses for the player's Fortify Health, Stamina, and Magicka effects. Without interop, any active survival penalty pushes player fortifies below zero so they stop being corrected, and SMI's own penalty resizes or warming ticks can drop or kill a low-Health player. When `SurvivalModeImproved.dll` is loaded, Fortify Attribute Fix - NG tracks SMI's penalties automatically and measures player fortifies above them; no INI setting is required.

## Is this your issue?
You run Survival Mode Improved and notice Fortify Health potions or gear failing to protect you while cold, hungry, or tired, or warming up by a fire dropping current Health unexpectedly.

On startup, `FortifyAttributeFixNG.log` confirms whether interop engaged (`loaded` activates penalty tracking):
```text
Fortify: Survival Mode Improved loaded, the player's fortifies are measured above its penalties.
```

## What is going on
On the player, Skyrim places Fortify potions, enchantments, and abilities into the `permanent` modifier slot. Survival Mode Improved writes its cold (Health), hunger (Stamina), and fatigue (Magicka) penalties into that same `permanent` slot as negative numbers. Because Fortify normally treats only movement above `0` as a fortify (leaving ravages below `0` vanilla), a `+20` Fortify Health under a `-30` cold penalty moves `permanent` from `-30` to `-10` and looks indistinguishable from a ravage.

That shared slot creates a second collision whenever a fortify raises your maximum. SMI calculates each survival penalty as a percentage of your fortified maximum (counting both `permanent` and `temporary` modifiers), so drinking a `+20` Fortify Health potion while cold causes SMI's next tick to enlarge the cold penalty to match the new maximum. Without interop, that sudden resize registers as ordinary cold growth and cuts current Health, which can kill a player already near zero.

Warming creates the opposite problem. Older SMI builds warm by issuing a damage write followed by a permanent raise, while newer builds update their tracking variable and permanent modifier in sequence; without recognizing SMI's own writes, Fortify mistakes a warming raise for a new fortify and double-compensates it.

## When it happens and what makes it more likely
- Drinking Fortify potions or equipping Fortify gear while carrying any cold, hunger, or fatigue penalty in Survival Mode Improved.
- Warming near a fire, eating, or sleeping while a Fortify effect is active.
- Saving and reloading within half a second of applying a Fortify effect under a survival penalty.

Neither mod is broken on its own; both legitimately operate on Skyrim's `permanent` modifier slot.

## How Fortify Attribute Fix - NG fixes it
When `SurvivalModeImproved.dll` is present, Fortify shifts the player's `permanent` fortify baseline from `0` down to `-penalty`, reading SMI's tracked penalty variables directly so fortifies remain visible even under deep survival penalties.

To separate SMI's own ticks from potions and gear, Fortify exploits SMI's write order: SMI updates its tracked variable right before calling `ModActorValue` on `permanent`. Fortify remembers the last variable value it observed; whenever the variable moved by the exact size of the incoming call, Fortify identifies that write as SMI's own update, letting natural cold growth and warming follow SMI without double-compensation.

Whenever a player fortify lands while a survival penalty is active, Fortify flags that attribute so SMI's very next penalty growth step is held as part of the fortify instead of cutting current Health. Across every save load and mode switch, Fortify conservatively assumes a resize may still be pending so a quick save-reload cannot drop that protection.

## Appendix

| Item | Detail | Source |
|---|---|---|
| Detection | `GetModuleHandleA("SurvivalModeImproved.dll")` at `kDataLoaded` | `src/Fortify.cpp` (`Install`) |
| Health penalty variable | `RE::ActorValue::kVariable04` | `colinswrath/Survival-Mode-Improved-SKSE/include/Settings/FormLoader.h:63-64` |
| Stamina penalty variable | `RE::ActorValue::kVariable02` | `colinswrath/Survival-Mode-Improved-SKSE/include/Settings/FormLoader.h:139-140` |
| Magicka penalty variable | `RE::ActorValue::kVariable03` | `colinswrath/Survival-Mode-Improved-SKSE/include/Settings/FormLoader.h:211-212` |
| SMI write order | Updates `Variable02/03/04`, then calls `ModActorValue(kPermanent, ...)` | `colinswrath/Survival-Mode-Improved-SKSE/include/AvPenaltyManager.h:275,281-282` |
| SMI max calculation | Includes both `kPermanent` and `kTemporary` modifiers | `colinswrath/Survival-Mode-Improved-SKSE/include/AvPenaltyManager.h:232-236,257,272` |

- `Mode = 2` (Off) still reads `SurvivalPenalty` on player `kPermanent` calls (updating only Fortify's own atomics, never game state), keeping the baseline current if you re-enable the fix mid-session.
- On `kPostLoadGame`, Fortify seeds its tracked values from `Variable04`, `Variable02`, and `Variable03` because a loaded save already holds SMI's saved penalty inside `permanent` and SMI only applies deltas from that saved variable (`AvPenaltyManager.h:271,275,282`).
- **Accepted edge cases:**
  - Applying and removing a fortify inside a paused menu before SMI ticks leaves the pending-resize flag set; it harmlessly holds one real 1-point cold step.
  - A foreign mod or console write directly to `Variable02/03/04` between SMI ticks breaks the match check for that single tick.
  - If a future SMI release applies `permanent` before writing its variable, the match check stops firing and must be updated.
