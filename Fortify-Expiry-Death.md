# Fortify Expiry Death (ActorValue Modifier Arithmetic)

## In short
When a Fortify Health, Magicka, or Stamina effect ends in vanilla Skyrim, the engine subtracts that bonus from both your maximum and your current pool. If your current pool is at or below the expiring bonus, you slam to 0 Magicka or Stamina, drop to 1 Health, or watch a wounded NPC die on the spot. Fortify Attribute Fix - NG recalculates the damage slot before Skyrim applies the expiry so losing a fortify never pushes an actor below zero; **Mode 0 (Absolute)** is active by default.

## Is this your issue?
You lose a Fortify Health potion or unequip fortified gear while injured and drop to 1 HP, or an injured follower dies the moment their buff wears off. On Magicka and Stamina, losing a fortify while drained wipes the remaining pool to 0.

When Fortify Attribute Fix - NG catches a lethal Health expiry, `Documents\My Games\Skyrim Special Edition\SKSE\FortifyAttributeFixNG.log` records the exact drop it prevented (`vanilla would give` shows the negative Health vanilla would have computed):
```text
<Actor>: max 145.0 -> 115.0, current 5.0 held, vanilla would give -25.0. Death prevented.
```

## What is going on
Skyrim never stores current Health, Magicka, or Stamina directly; it computes each pool from four slots:

`current = base + permanent + temporary + damage`

Here `damage` is always zero or negative. Taking 80 damage on a 100 Health pool sets `damage` to `-80`, leaving `current` at `20`.

When a fortify starts, Skyrim raises a modifier slot (`permanent` on the player, `temporary` on NPCs) while leaving `damage` untouched. Because `current` sums all four slots, a +50 Fortify Health effect raises both your maximum and your current Health by 50.

When that fortify expires, Skyrim subtracts 50 from the modifier slot and still leaves `damage` untouched. If you took 110 damage during the fight on a 100 base pool, removing the fortify drops you from `40 / 150` straight to `-10 / 100`. Only Health, Magicka, and Stamina carry a damage modifier that can exceed their maximum, so no other actor value suffers this arithmetic bug.

## When it happens and what makes it more likely
- Fortify Health, Magicka, or Stamina potions expiring mid-combat before you heal.
- Unequipping enchanted Fortify gear while injured or drained.
- Spells, shouts, perks, shrines, or mod effects adding and later removing a pooled fortify on the player or an NPC.
- Survival and damage-over-time mods that keep pools below full make the drop far more common. None of these mods are broken; they merely expose Skyrim's modifier arithmetic.

## How Fortify Attribute Fix - NG fixes it
Before Skyrim executes a modifier write on Health, Magicka, or Stamina, Fortify Attribute Fix - NG computes the new `damage` slot for your chosen mode: **Absolute (Mode 0, default)** holds current steady; **Ratio (Mode 1)** preserves your percentage of maximum; **Restore (Mode 3)** refills on gain while holding steady on expiry; **Off (Mode 2)** leaves vanilla untouched for side-by-side testing.

That adjustment only fires on movement **above zero** in the modifier slot. A Ravage effect pushes a modifier below zero, and returning those points when a Ravage ends is intended vanilla behaviour; Fortify leaves ravages alone.

Because writing the `damage` slot directly bypasses Skyrim's cached derived value and regeneration trigger, Fortify invalidates the actor's cached value immediately. Once the engine's original call returns, it sends a `0.05`-point round-trip nudge (`+0.05`, then `-0.05`) through `ModActorValue` so natural regeneration resumes without re-entering the hook mid-fix.

## Appendix

| Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 (AE id) |
|---|---|---|
| Actor modifier writer (target) | `37523` | `38468` |
| Invalidate cached actor value | `37534` | `38483` |
| Call site 0: `ValueModifierEffect::Func31` (pre-lapse top-up) | `34284+0x9E` | `35084+0x9E` |
| Call site 1: `ValueModifierEffect::Func31` | `34284+0x117` | `35084+0x119` |
| Call site 2: `ValueModifierEffect::Func32` (NPC / effect write) | `34286+0x2D1` | `35086+0x2CC` |
| Call site 3: `Actor::DoDamage` | `36345+0x11D` | `37335+0x151` |
| Call site 4: modifier caller | `37633+0x601` | `38586+0x70C` |
| Call site 5: `ActorValueOwner::ModActorValue` (`VTABLE_Actor_6` slot 6, scan-only) | `37522+0x14` | `38467+0x14` |

- Rather than hooking the prologue of `37523` / `38468`, Fortify scans `.text` in memory at `kDataLoaded` for every 5-byte `0xE8` relative `call` targeting that function and installs a `write_call<5>` on each site (6 direct callers exist on 1.5.97, 1.6.1170, and 1.7.104).
- If another plugin already hooked a call site before Fortify loads, the scan comes up short and Fortify falls back to the 5 published addresses after confirming each byte is `0xE8`; VR skips the fallback because four published entries hold SE IDs in `VariantID`'s VR slot.
- Pooled modifier offsets on `RE::Actor`: Health `+0x228` (SE) / `+0x230` (AE), Magicka `+0x234` / `+0x23C`, Stamina `+0x240` / `+0x248`; `ActorValueOwner` sits at `+0xB0` (SE) / `+0xB8` (AE).
- `ARM_NUDGE` (`0.05f`) heals first and subtracts second after the original call returns, so the actor never dips lower mid-call.
- When a caller alters `damage` by the exact same magnitude immediately before raising a modifier (`|previous.delta| == |a_delta|`), Fortify treats that caller as self-compensating and skips adjusting the rise twice.
