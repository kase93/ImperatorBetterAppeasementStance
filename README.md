# ImperatorBetterAppeasementStance

A stronger `appeasement_stance`: faster aggressive-expansion decay and cheaper relation repair.

**Game:** Imperator: Rome 2.0.5 · **Workshop ID:** `3482921451`

## What it changes

`common/diplomatic_stances/BAS_default.txt` redefines `appeasement_stance`:

| Effect | Value |
| --- | --- |
| `agressive_expansion_monthly_decay` | `0.03` |
| `improve_relation_cost_modifier` | `-0.25` (−25 % cost) |

`ai_will_do` makes the AI pick the stance when the country has aggressive expansion and is at
peace, so AI nations recover from conquests instead of staying hated.

## Notes

- The name `agressive_expansion_monthly_decay` (one `g`) is the engine's own spelling, not a
  typo introduced here.
- Conflicts with any other mod that redefines the same stance file.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Imperator\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
