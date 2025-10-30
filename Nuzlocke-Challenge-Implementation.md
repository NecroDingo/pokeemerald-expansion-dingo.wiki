# Nuzlocke Challenge Implementation

This guide documents the complete Nuzlocke Challenge system added to pokeemerald-expansion.

**Credits**: Based on [devolov's Nuzlocke Challenge guide](https://github.com/pret/pokeemerald/wiki/Add-Nuzlocke-Challenge) for pokeemerald, adapted for pokeemerald-expansion.

---

<img width="240" height="160" alt="pokeemerald-1" src="https://github.com/user-attachments/assets/fd27236f-9a26-4d8a-a24e-e55bee074284" />
<img width="240" height="160" alt="pokeemerald-4" src="https://github.com/user-attachments/assets/914d648f-959f-4e82-a000-c565f4a73df0" />
<img width="240" height="160" alt="pokeemerald-5" src="https://github.com/user-attachments/assets/f652721b-26a0-49ea-8812-20ebd4a49c0e" />
<img width="240" height="160" alt="pokeemerald-8" src="https://github.com/user-attachments/assets/045da653-0730-4043-9649-3ac0671c42f2" />
<img width="240" height="160" alt="pokeemerald-6" src="https://github.com/user-attachments/assets/a490f7b9-0a2a-4527-9b73-e45bae7305ef" />
<img width="240" height="160" alt="pokeemerald-7" src="https://github.com/user-attachments/assets/26245f92-9d34-4adc-9a90-83a3dca9ad17" />
<img width="240" height="160" alt="pokeemerald-2" src="https://github.com/user-attachments/assets/0020d4c9-f76e-4a00-a56a-e2698a0ada74" />

---

## Overview

Implementation split across **two commits** on branch `nuzlocke-challenge`:

1. **Commit `7ab346f60f`**: Core features (30 files, 940 insertions, 18 deletions)
2. **Commit `893f3bd434`**: Optional trainer card (3 files, 17 insertions, 2 deletions)

### Features

- ✅ First Encounter Rule (one catch per location)
- ✅ Duplicate Clause (skip owned species)
- ✅ Shiny Clause (always catch shinies)
- ✅ Permadeath (fainted = unusable)
- ✅ Visual indicators & battle messages
- ✅ Birch Speech integration
- ✅ Double battle prevention on first encounters

---

## What Changed and Why

### 1. Constants & Data Structures

**Flag** (`include/constants/flags.h`):
```c
#define FLAG_NUZLOCKE 0x20
```
→ Global switch for Nuzlocke mode

**Variables** (`include/constants/vars.h`):
```c
VAR_NUZLOCKE_ENCOUNTERS_1-4  // 0x40F7-0x40FA
VAR_NUZLOCKE_CATCHES_1-4     // 0x40FB-0x40FE
```
→ 128 bits total (8 vars × 16 bits) to track locations

**String IDs** (`include/constants/battle_string_ids.h`):
```c
STRINGID_NUZLOCKEBLOCKEDBALL
STRINGID_NUZLOCKE_FIRST_ENCOUNTER
STRINGID_NUZLOCKE_DUPLICATE
STRINGID_NUZLOCKE_SHINY
```
→ Battle messages explaining encounter status

**Dead Flag** (`include/pokemon.h`):
```c
MON_DATA_IS_DEAD    // Accessor
isDead:1            // Bit in BoxPokemon
```
→ Repurposes unused bit for permadeath tracking

---

### 2. Core Implementation

**New: `src/nuzlocke.c` (463 lines)**

Key functions:

- `IsNuzlockeActive()` - Check if FLAG_NUZLOCKE set
- `GetNuzlockeLocationId()` - Consolidate locations (underwater = surface)
- `HasWildPokemonBeenSeenInLocation()` - Bit flags for 128 locations
- `HasWildPokemonBeenCaughtInLocation()` - Track successful catches
- `PlayerOwnsSpecies()` - Search party + all PC boxes for duplicates
- `NuzlockeHandleFaint()` - Mark dead when HP = 0
- `NuzlockeHandleWhiteout()` - Mark entire party dead
- `NuzlockeCanCatchPokemon()` - Logic:
  1. Always YES if shiny
  2. NO if location used
  3. NO if duplicate (but don't mark location)
  4. YES if new species (mark location)
- `NuzlockeOnBattleEnd()` - Mark location after run/defeat

**New: `include/nuzlocke.h` (46 lines)**
→ Public API declarations

---

### 3. Graphics

**New: `graphics/battle_interface/nuzlocke_indicator.png`**
→ 8×8 Nuzlocke indicator

**Modified: `src/graphics.c`**
→ Include Nuzlocke indicator

**Modified: `src/battle_interface.c`**
→ Display indicator during catchable encounters

---

### 4. Birch Speech Integration

**Modified: `src/main_menu.c` (+87 lines)**
→ Yes/No dialog during new game

**Modified: `data/text/birch_speech.inc` (+43 lines)**
→ Explain rules in Birch's speech

**Modified: `src/new_game.c`**
→ Save FLAG_NUZLOCKE choice

---

### 5. Battle System

**Modified: `src/battle_main.c` (+39 lines)**
→ New intro state: `BATTLE_INTRO_STATE_NUZLOCKE_MESSAGE`

**Modified: `src/battle_message.c`**
→ String handlers for 3 messages

**Modified: `src/strings.c`**
```c
gText_NuzlockeFirstEncounter[] = "Alright, here's the first POKéMON..."
gText_NuzlockeDuplicate[] = "We've already caught this POKéMON..."
gText_NuzlockeShiny[] = "Oh wow, a Shiny!..."
```

---

### 6. Wild Encounters (Most Complex)

**Modified: `src/wild_encounter.c`**

Changes:
1. Added `#include "constants/pokemon.h"` and `#include "nuzlocke.h"`
2. New static variable:
   ```c
   static bool8 gWildPokemonIsCatchableInNuzlocke = FALSE;
   ```
2. **`CreateWildMon()` refactor**:
   - Removed early return
   - Changed to else block structure
   - Added Nuzlocke check AFTER Pokémon created (needs personality/OT ID)
   - Calculates shiny: `((personality >> 16) ^ (personality & 0xFFFF)) ^ ((otId >> 16) ^ (otId & 0xFFFF))`
   - Sets the indicator only for catchable first encounters

3. **`TryDoDoubleWildBattle()` modification**:
   ```c
   if (IsNuzlockeActive() && IsFirstEncounterInArea())
       return FALSE;
   ```
   → Prevents double battles on first encounters

---

### 7. Catch Handling

**Modified: `src/battle_script_commands.c` (+70 lines)**

In `Cmd_handleballthrow()`:
- Check `NuzlockeCanCatchPokemon()` before throw
- Block with `BattleScript_NuzlockeBallBlock` if not allowed
- Mark the location on successful catch

**Modified: `src/item_use.c` (+25 lines)**

In `GetBallThrowableState()`:
- Check Nuzlocke restrictions
- Return `BALL_THROW_UNABLE_NUZLOCKE` if blocked
- Also blocks reviving dead Pokémon

**Modified: `data/battle_scripts_2.s`**
- Added `BattleScript_NuzlockeBallBlock`

---

### 8. Permadeath

**Modified: `src/pokemon.c` (+25 lines)**
- Call `NuzlockeHandleFaint()` in `SetMonData()` when HP changes
- Add `MON_DATA_IS_DEAD` case handler

**Modified: `src/overworld.c`**
- Call `NuzlockeHandleWhiteout()` after party healed

**Modified: `src/battle_util.c`**
- Call `NuzlockeOnBattleEnd()` on teleport

**Modified: `src/battle_controller_player.c`**
- Call `NuzlockeOnBattleEnd()` at battle end

---

## Commit 2: Optional Trainer Card

**Modified: `src/trainer_card.c` (+17 lines)**

```c
bool8 nuzlockeActive = FlagGet(FLAG_NUZLOCKE);
const u8 *label = nuzlockeActive ? 
    gText_TrainerCardNuzlockePokedex : 
    gText_TrainerCardPokedex;
```
→ Shows "NUZLOCKE POKéDEX" label

**Modified: `src/strings.c` & `include/strings.h`**
→ Add string definition

**Why separate commit?** Easy to exclude if you don't want cosmetic changes

---

## Technical Details

### Location Tracking

8 variables × 16 bits = 128 locations:
- Variables 1-4: Track encounters
- Variables 5-8: Track catches
- Bit operations: `(varValue & (1 << bitPosition))`

### Location Consolidation

Merged for consistency:
- Underwater Route 124 → Route 124
- Underwater Route 126 → Route 126
- Meteor Falls floors → Meteor Falls
- Etc.

→ Prevents same location counting multiple times

### Shiny Detection

Official formula:
```c
u32 shinyValue = ((personality >> 16) ^ (personality & 0xFFFF)) 
                 ^ ((otId >> 16) ^ (otId & 0xFFFF));
bool8 isShiny = (shinyValue < 8);
```

### Data Storage

`isDead` bit repurposes unused space:
- No save compatibility issues
- No extra storage needed
- Persists through PC

---

## Testing Checklist

1. ✅ Start new game, select Nuzlocke
2. ✅ Route 101 first encounter shows indicator + message
3. ✅ Catch duplicate → see Duplicate Clause message
4. ✅ Encounter shiny → see Shiny Clause message + can catch
5. ✅ Let Pokémon faint → becomes unusable
6. ✅ White out → entire party dead
7. ✅ Try ball on non-catchable encounter → blocked
8. ✅ Run from first encounter → location marked
9. ✅ No double battles on first encounters

---

## Files Changed Summary

### Commit 1: Core (30 files)
**New**:
- graphics/battle_interface/nuzlocke_indicator.png
- include/nuzlocke.h
- src/nuzlocke.c

**Modified**:
- data/battle_scripts_2.s
- data/text/birch_speech.inc
- include/battle_interface.h
- include/battle_main.h
- include/battle_scripts.h
- include/constants/battle_string_ids.h
- include/constants/flags.h
- include/constants/vars.h
- include/item_use.h
- include/main_menu.h
- include/pokemon.h
- include/strings.h
- include/wild_encounter.h
- src/battle_controller_player.c
- src/battle_interface.c
- src/battle_main.c
- src/battle_message.c
- src/battle_script_commands.c
- src/battle_util.c
- src/graphics.c
- src/item_use.c
- src/main_menu.c
- src/new_game.c
- src/overworld.c
- src/pokemon.c
- src/strings.c
- src/wild_encounter.c

### Commit 2: Trainer Card (3 files)
- include/strings.h
- src/strings.c
- src/trainer_card.c

---

## ROM Impact

- **Size**: ~3-4KB added
- **Compatibility**: No conflicts with expansion
- **Performance**: Negligible (bit checks only)

---

## Credits

**Original Implementation**: [devolov](https://github.com/pret/pokeemerald/wiki/Add-Nuzlocke-Challenge) - Nuzlocke Challenge guide for base pokeemerald

**Adaptation**: Modified and enhanced for pokeemerald-expansion by NecroDingo

---

## Future Ideas

- Evolution line duplicate checking
- Per-route encounter statistics
- Nuzlocke stats screen
- Rule preset options (hardcore, randomizer, etc.)

