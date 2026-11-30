# Engine Pre-Lapse Top-Up (ValueModifierEffect)

## In short
Right before a fortify expires at low Health, Magicka, or Stamina, vanilla Skyrim quietly injects hidden restore points so the drop leaves the player at 1 HP or lands Magicka and Stamina on 0. A fortify fix that simply holds the current value it sees at expiry preserves that hidden restore and hands out free healing (for example, unequipping a +30 Health necklace at `5 / 145` jumps you to `31 / 115`). Fortify Attribute Fix - NG strips both hidden engine top-ups on all three pools for every actor while never dropping anyone lower than vanilla would leave them.

## Is this your issue?
Without pre-lapse detection, taking off a +30 Fortify Health item at `5 / 145` in Mode 0 (Absolute) jumps Health to `31 / 115`, and losing a +30 Fortify Stamina effect at `5 / 145` jumps Stamina to `30 / 115`.

When Fortify Attribute Fix - NG removes a pre-lapse top-up, `FortifyAttributeFixNG.log` prints both your preserved value (`5.0 -> 5.0`) and the hidden lift the engine tried to inject (`31.0`):
```text
Player av 24: max 145.0 -> 115.0, current 5.0 -> 5.0, the engine had topped it up to 31.0 first.
```

## What is going on
Before a fortify's own removal call reaches the modifier function, vanilla Skyrim runs up to two hidden safety restores. On every actor and all three pools, the expiring effect fires a direct damage-slot restore: on Health it adds `+1` whenever current Health is at or below `lapse + 1`, and on Magicka or Stamina it restores enough that the coming lapse lands on `0`.

Immediately after that stage, if the target is the player and the effect is a Health ability, constant-effect enchantment, or non-poison potion with the Recover flag and no conditions, the engine runs a second check. Whenever the coming lapse would still drop the player to `0` Health or below, Skyrim restores `1 - (current - lapse)` so the player finishes on exactly `1` Health.

Because both restores execute *before* the `-30` subtraction arrives, unequipping a +30 Health necklace at `5` Health first lifts you to `31` (`+1` from stage 1, `+25` from stage 2) and only then subtracts `30` to leave `1`. Any plugin that reacts solely to the `-30` call reads `31` as your pre-expiry Health and locks it in, turning a gear swap into a free 26-point heal.

## When it happens and what makes it more likely
- Unequipping Fortify Health, Magicka, or Stamina gear while your current pool sits near or below the enchantment's magnitude.
- Fortify potions or abilities expiring at low Health, Magicka, or Stamina.
- Running **Absolute (Mode 0)** or **Ratio (Mode 1)**, where preserving the engine's temporary lift would grant free Health, Magicka, or Stamina.

## How Fortify Attribute Fix - NG fixes it
Fortify Attribute Fix - NG catches both stages separately and subtracts their temporary lift before calculating the corrected damage slot. Stage 1 always arrives through one dedicated engine call site that performs no other write; Fortify tags that site by identity at install time and verifies its shape before removing it.

Stage 2 enters through the generic `ActorValueOwner::ModActorValue` thunk on player Health, so Fortify recognizes it by its exact arithmetic (`current + delta == 1.0` where `current - lift + delta <= 0.0`) and strips the exact restored delta.

To protect every edge case below zero (such as an active ravage or survival penalty), the final damage write is floored with `max(wanted, damage)`. That floor guarantees Fortify never leaves an actor lower than vanilla Skyrim would.

## Appendix

| Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 (AE id) |
|---|---|---|
| Stage 1 caller: `ValueModifierEffect::Func31` | `34284` (site 0 at `+0x9E`) | `35084` (site 0 at `+0x9E`) |
| Stage 1 clamp helper | `34289` | `35089` |
| Stage 1 Health reader | `19775` | `20170` |
| Stage 2 caller: `ValueModifierEffect::Func32` | `34286` (lift at `+0x113..+0x13E`) | `35086` (lift at `+0x110..+0x138`) |
| Stage 2 restore helper: `Actor::RestoreActorValue` | `37513` | `38455` |

- Site 0 (`34284+0x9E` on SE, `35084+0x9E` on AE) passes `kDamage` (`edx = 2`) exclusively for the stage-1 restore. Fortify matches it against `g_publishedSites[0]` at install and stores its delta in `t_topUp` rather than `t_lastDamage`, preventing stage 1 and stage 2 from colliding or double-counting.
- Stage 2 passes four engine gates before restoring: target equals the player singleton, base `EffectSetting` has `kRecover`, `ActiveEffect` lacks `kHasConditions`, and the spell is an Ability, ConstantEffect Enchantment, or non-poison Potion.
- Both stages match across 1.5.97, 1.6.1170, and 1.7.104 (differing only in register encoding and `ActorValueOwner` offset `+0xB0` vs `+0xB8`).
- Accepted edge cases (absent from vanilla records; both fall back safely to holding the lifted value): a dual `ValueAndConditionsEffect` altering a second pooled actor value first consumes `t_topUp`, and a dual effect with Health second causes `35086` to restore from `0`.
