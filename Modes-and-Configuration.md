# Modes and Configuration

## In short
Fortify Attribute Fix - NG exposes two settings (`Mode` and `PlayerOnly`), edited either in its INI file or live in game through the optional FLICK menu. Any change in FLICK saves straight back to the INI and applies immediately.

## INI file
Path: `Data/SKSE/Plugins/FortifyAttributeFixNG.ini`

```ini
[Settings]
Mode = 0
PlayerOnly = 0
```

| Key | Values | Default | Behaviour |
|---|---|---|---|
| `Mode` | `0` (Absolute) | `0` | Gaining or losing a fortify leaves current Health, Magicka, and Stamina unchanged (clamped if current would exceed the new maximum). |
| `Mode` | `1` (Ratio) | | Holds current Health, Magicka, and Stamina at the same fraction of maximum whenever a fortify starts or expires. |
| `Mode` | `2` (Off) | | Disables corrections without uninstalling; useful for verifying vanilla behaviour side by side. |
| `Mode` | `3` (Restore) | | Gaining a fortify tops that pool up to its new maximum; losing a fortify still leaves current unchanged. |
| `PlayerOnly` | `0` or `1` | `0` | `0` fixes every actor (player, followers, NPCs); `1` restricts corrections to the player. |

If the INI file is missing, every setting falls back to its default (`Mode = 0`, `PlayerOnly = 0`).

## In-game menu (FLICK)
FLICK is optional. When `FUCK.dll` is present, Fortify Attribute Fix - NG registers a **Settings** page under the **Fortify Attribute Fix - NG** group containing the Mode selector and Player Only toggle; every change writes to `FortifyAttributeFixNG.ini` on the spot. Without `FUCK.dll`, the plugin runs from the INI alone and logs `Menu: FLICK not connected`.

## Reading the log
Log path: `Documents\My Games\Skyrim Special Edition\SKSE\FortifyAttributeFixNG.log`

A clean startup on Skyrim 1.5.97, 1.6.1170, or 1.7.104 prints these five verification lines (`6 of 6` confirms every engine call site hooked cleanly, and `lapse top-up site hooked` confirms stage-1 pre-lapse detection is live):
```text
Fortify: 6 call sites of the modifier function in .text, 5 of them published by the original.
Fortify: 6 of 6 call sites hooked.
Fortify: lapse top-up site hooked.
Fortify: Survival Mode Improved loaded, the player's fortifies are measured above its penalties.
Fortify: mode 0, every actor.
```

On every save load and mode change, Fortify writes a running summary:
```text
Fortify: <seen> modifier changes seen, <corrected> corrected, <restores> left alone, <precompensated> already held by the caller, <deaths> deaths prevented.
```

Read the three counters past `corrected` as diagnostic filters: **left alone** counts ravages and below-baseline writes deliberately left vanilla; **already held by the caller** counts rises preceded by an equal-size damage write from the same caller; **deaths prevented** counts Health expiries where vanilla would have left an actor at or below `0` HP.
