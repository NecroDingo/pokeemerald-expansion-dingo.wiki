This guide documents the complete Nuzlocke Challenge system added to pokeemerald-expansion.

**Credits**: Based on [devolov's Nuzlocke Challenge guide](https://github.com/pret/pokeemerald/wiki/Add-Nuzlocke-Challenge) for pokeemerald, adapted for pokeemerald-expansion.

---

<img width="240" height="160" alt="pokeemerald-1" src="https://github.com/user-attachments/assets/fd27236f-9a26-4d8a-a24e-e55bee074284" />
<img width="240" height="160" alt="pokeemerald-4" src="https://github.com/user-attachments/assets/914d648f-959f-4e82-a000-c565f4a73df0" />
<img width="240" height="160" alt="pokeemerald-5" src="https://github.com/user-attachments/assets/f652721b-26a0-49ea-8812-20ebd4a49c0e" />
<img width="240" height="160" alt="pokeemerald-8" src="https://github.com/user-attachments/assets/045da653-0730-4043-9649-3ac0671c42f2" />
<img width="240" height="160" alt="pokeemerald-6" src="https://github.com/user-attachments/assets/a490f7b9-0a2a-4527-9b73-e45bae7305ef" />
<img width="240" height="160" alt="pokeemerald-7" src="https://github.com/user-attachments/assets/26245f92-9d34-4adc-9a90-83a3dca9ad17" />

---

## Overview

Implementation split across **three commits** on branch `nuzlocke-challenge`:

1. **Commit `7ab346f60f`**: Core features (30 files, 940 insertions, 18 deletions)
2. **Commit `893f3bd434`**: Optional trainer card (3 files, 17 insertions, 2 deletions)
3. **Commit `e121adc253`**: Whiteout handling (4 files, 149 insertions)

### Features

- ✅ First Encounter Rule (one catch per location)
- ✅ Duplicate Clause (skip owned species)
- ✅ Shiny Clause (always catch shinies)
- ✅ Permadeath (fainted = unusable)
- ✅ Visual indicators & battle messages
- ✅ Main menu integration
- ✅ Double battle prevention on first encounters
- ✅ **Whiteout handling with option to disable Nuzlocke mode**

---

## What Changed and Why

### 1. Constants & Data Structures

**Flag** (`include/constants/flags.h`):
```c
#define FLAG_NUZLOCKE 0x20
```
→ Global on/off switch for Nuzlocke mode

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
→ 8×8 Pokéball sprite

**Modified: `src/graphics.c`**
→ Include sprite data

**Modified: `src/battle_interface.c`**
→ Display indicator during catchable encounters

---

### 4. Main Menu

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
   - Sets indicator only for catchable first encounters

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
- Mark location on successful catch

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

**Note**: Whiteout handling moved to separate commit (see Commit 3 below)

---

## Commit 2: Optional Trainer Card

<img width="240" height="160" alt="pokeemerald-2" src="https://github.com/user-attachments/assets/fd248b49-1ce4-4a70-bcce-9fc2b180048d" />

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

## Commit 3: Implement Nuzlocke Whiteout Handling

<img width="240" height="160" alt="pokeemerald-9" src="https://github.com/user-attachments/assets/87936fe5-e29a-419e-b9b7-402819e4c37b" />
<img width="240" height="160" alt="pokeemerald-10" src="https://github.com/user-attachments/assets/d57f033e-3793-405b-a1c6-03935470c1ec" />
<img width="240" height="160" alt="pokeemerald-11" src="https://github.com/user-attachments/assets/a39fae35-6bf8-455c-9d4c-60de95b10096" />
<img width="240" height="160" alt="pokeemerald-12" src="https://github.com/user-attachments/assets/0afb06b7-79a8-4180-b8c2-4a13970b2619" />

### Changes (4 files, 149 insertions)

**Modified: `data/event_scripts.s` (+137 lines)**

New event scripts for Pokémon Center:
- `EventScript_AfterWhiteOutHeal` - Main entry point with Nuzlocke checks
- `EventScript_AfterWhiteOutHeal_AskDisableConfirm` - Disable confirmation
- `EventScript_AfterWhiteOutHeal_AskContinueConfirm` - Continue confirmation
- `EventScript_AfterWhiteOutHeal_DisableNuzlocke` - Handles disabling + auto-save
- `EventScript_AfterWhiteOutHeal_ContinueNuzlocke` - No healing path
- `EventScript_AfterWhiteOutHeal_Normal` - Standard heal flow

New event scripts for Mom's House:
- `EventScript_AfterWhiteOutMomHeal` - Entry point for home whiteout
- `EventScript_AfterWhiteOutMomHeal_AskDisableConfirm` - Disable confirmation
- `EventScript_AfterWhiteOutMomHeal_AskContinueConfirm` - Continue confirmation
- `EventScript_AfterWhiteOutMomHeal_DisableNuzlocke` - Handles disabling + auto-save
- `EventScript_AfterWhiteOutMomHeal_ContinueNuzlocke` - No healing path
- `EventScript_AfterWhiteOutMomHeal_Normal` - Mom's normal healing
- `EventScript_AfterWhiteOutNuzlockeDisabled` - Mom's post-disable healing

New text strings:
- `gText_NuzlockeWhiteOut` - Explains situation and offers choice
- `gText_ContinueNuzlockeMode` - Encouragement message
- `gText_NuzlockeDisabled` - Failure message  
- `gText_ConfirmDisableNuzlocke` - Disable confirmation
- `gText_ConfirmContinueNuzlocke` - Continue confirmation
- `gText_NuzlockeDisabledSave` - Save confirmation
- `gText_HadQuiteAnExperienceTakeRest` - Mom's whiteout greeting
- `gText_NuzlockeDisabledRest` - Mom's post-disable message ("It's ok honey...")
- `gText_MomExplainHPGetPotions` - Mom's normal explanation

**Modified: `src/nuzlocke.c` (+8 lines)**

New function:
```c
void NuzlockeSilentSave(void)
{
    TrySavingData(SAVE_LINK);  // Fast save, skips PC
}
```

**Modified: `include/nuzlocke.h` (+3 lines)**
- Added function declaration and include guard for `save.h`

**Modified: `data/specials.inc` (+1 line)**
- Added `def_special NuzlockeSilentSave`

### Why This Commit?

Provides graceful failure handling for Nuzlocke runs:
- Prevents frustration when all Pokémon die
- Option to disable mode with permanent auto-save
- Option to continue with PC box swaps
- Double confirmation prevents accidents
- Fast save (SAVE_LINK) makes disabling quick

---

## Whiteout Handling Feature

When your entire party faints during Nuzlocke mode, you receive special handling at the Pokémon Center or at your home with Mom:

### Locations

**Pokémon Center**: 
- Nurse Joy handles the whiteout
- Uses Pokémon Center healing animations if you disable
- Nurse bows if you continue

**Player's House**:
- Mom handles the whiteout
- Mom faces down to talk to you
- Uses Mom's healing style (out-of-center heal) if you disable
- Mom's dialogue preserved for normal healing

### Flow Diagram

```
Player whites out with Nuzlocke active
         ↓
Nurse: "Oh dear! Your whole team fainted..."
         ↓
"Would you like me to disable Nuzlocke Mode?" [YES/NO]
         ↓
    ┌────┴────┐
   YES       NO
    ↓         ↓
Confirm?   Confirm?
    ↓         ↓
  Disable   Continue
    ↓         ↓
Auto-save  No heal
    ↓         ↓
  Heal    Exit
```

### Choice 1: Disable Nuzlocke

When you choose to disable:
1. Shows "You have Failed the Nuzlocke Challenge"
2. Clears FLAG_NUZLOCKE (permanent)
3. **Auto-saves immediately** using fast save (SAVE_LINK)
4. Shows "PLAYER saved the game. Nuzlocke Disabled"
5. Proceeds to normal healing flow
6. All Pokémon restored to full health

**Why auto-save?** Prevents players from resetting to undo the choice. Once disabled, it's permanent for that save file.

### Choice 2: Continue Nuzlocke

When you choose to continue:
1. Shows encouragement message
2. Nurse bows
3. **No healing occurs** - fainted Pokémon stay dead
4. Player must use PC to swap in healthy Pokémon
5. Can retry with new team composition

### Confirmation System

Both choices require double confirmation:
- First prompt: "Would you like to disable?" [YES/NO]
- Second prompt: "Are you sure?" [YES/NO]
- If NO on second prompt: returns to first choice
- Prevents accidental selections

Player can change mind:
```
Disable? → YES → Confirm Disable? → NO → Continue? → YES → Confirmed!
```

### Technical Implementation

**Fast Save System**:
```c
void NuzlockeSilentSave(void)
{
    TrySavingData(SAVE_LINK);  // Skips PC storage for speed
}
```

Benefits:
- Near-instant save (< 1 second)
- Only writes essential data (player, party, flags, vars)
- Same method used by Battle Frontier
- PC data saved on next full save

**Script Structure (Pokémon Center)**:
- `EventScript_AfterWhiteOutHeal` - Main entry point
- `EventScript_AfterWhiteOutHeal_AskDisableConfirm` - First disable prompt
- `EventScript_AfterWhiteOutHeal_AskContinueConfirm` - First continue prompt  
- `EventScript_AfterWhiteOutHeal_DisableNuzlocke` - Handles disabling + save
- `EventScript_AfterWhiteOutHeal_ContinueNuzlocke` - No healing path
- `EventScript_AfterWhiteOutHeal_Normal` - Standard heal (non-Nuzlocke)

**Script Structure (Player's House)**:
- `EventScript_AfterWhiteOutMomHeal` - Main entry point (mom faces down first)
- `EventScript_AfterWhiteOutMomHeal_AskDisableConfirm` - First disable prompt
- `EventScript_AfterWhiteOutMomHeal_AskContinueConfirm` - First continue prompt
- `EventScript_AfterWhiteOutMomHeal_DisableNuzlocke` - Handles disabling + save
- `EventScript_AfterWhiteOutMomHeal_ContinueNuzlocke` - No healing path
- `EventScript_AfterWhiteOutMomHeal_Normal` - Mom's normal healing dialogue
- `EventScript_AfterWhiteOutNuzlockeDisabled` - Mom's post-disable healing

**Routing Logic** (`src/field_screen_effect.c`):
```c
if (gTasks[taskId].tIsPlayerHouse)
    ScriptContext_SetupScript(EventScript_AfterWhiteOutMomHeal);
else
    ScriptContext_SetupScript(EventScript_AfterWhiteOutHeal);
```

**Conditions Checked**:
1. FLAG_NUZLOCKE must be set
2. FLAG_SYS_POKEDEX_GET must be set (post-tutorial)
3. Party must have whited out

If conditions not met, uses normal whiteout healing.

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
bool8 isShiny = (shinyValue < SHINY_ODDS);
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
10. ✅ **Whiteout with Nuzlocke → nurse offers to disable mode**
11. ✅ **Disable Nuzlocke → game auto-saves and heals party**
12. ✅ **Continue Nuzlocke → Pokémon stay dead, no healing**
13. ✅ **Confirmation prompts for both choices**
14. ✅ **Can change mind between confirmations**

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

### Commit 3: Whiteout Handling (4 files)
- data/event_scripts.s (+137 lines)
- data/specials.inc (+1 line)
- include/nuzlocke.h (+3 lines)
- src/nuzlocke.c (+8 lines)

---

## ROM Impact

- **Size**: ~4-5KB added (across all 3 commits)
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
- Optional resurrection item (like Sacred Ash for one revival per save)
- Nuzlocke journal to track lost Pokémon
- Hall of Fame special entry for completed Nuzlocke runs