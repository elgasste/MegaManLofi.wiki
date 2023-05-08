# Overview

This is the full instruction set for MBC Assembly, including all register, program flow, math, conditional, loop, getter, setter, and do-er commands. It also includes a reference sheet to look up values for enums.

Jump to specific sections here:

### Commands

- [Register Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#register-commands)
- [Math Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#math-commands)
- [Program Flow Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#program-flow-commands)
- [Conditional Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#conditional-commands)
- [Loop Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#loop-commands)
- [Getter Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#getter-commands)
   - [Subject Entity](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#subject-entity)
   - [Player Entity](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#player-entity)
   - [Arena Entities](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#arena-entities)
   - [Other](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#other)
- [Setter Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#setter-commands)
- [Do-er Commands](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#do-er-commands)

### References

- [Enum Values](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values)

# Commands

## Register Commands

| Command | Args | Description |
|---|---|---|
| `REGF` | `arg0`: float register index to store the float value<br>`arg1`: float value to store | Sets a float register slot to the specified value |
| `REGI` | `arg0`: int register index to store the int value<br>`arg1`: int value to store | Sets an int register slot to the specified value |
| `CLEARFREG` | (none) | Resets all float register slots to zero |
| `CLEARIREG` | (none) | Resets all int register slots to zero |
| `INCF` | `arg0`: float register index | Increments the contents of the specified float register slot by 1 |
| `INCI` | `arg0`: int register index | Increments the contents of the specified int register slot by 1 |

## Math Commands

| Command | Args | Description |
|---|---|---|
| `ADDF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number<br>`arg2`: float register index to store the result | Adds two floats and stores the result based on the specified float register slots |
| `SUBF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number<br>`arg2`: float register index to store the result | Subtracts two floats and stores the result based on the specified float register slots |
| `MULF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number<br>`arg2`: float register index to store the result | Multiplies two floats and stores the result based on the specified float register slots |
| `DIVF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number<br>`arg2`: float register index to store the result | Divides two floats and stores the result based on the specified float register slots |
| `ABSF` | `arg0`: float register index of target number<br>`arg2`: float register index to store the result | Calculates the absolute value of a float and stores the result based on the specified float register slots |
| `ADDI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number<br>`arg2`: int register index to store the result | Adds two ints and stores the result based on the specified int register slots |
| `SUBI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number<br>`arg2`: int register index to store the result | Subtracts two ints and stores the result based on the specified int register slots |
| `MULI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number<br>`arg2`: int register index to store the result | Multiplies two ints and stores the result based on the specified int register slots |
| `DIVI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number<br>`arg2`: int register index to store the result | Divides two ints and stores the result based on the specified int register slots |
| `ABSI` | `arg0`: int register index of target number<br>`arg2`: int register index to store the result | Calculates the absolute value of an int and stores the result based on the specified int register slots |

## Program Flow Commands

| Command | Args | Description |
|---|---|---|
| `FUNC` | `arg0`: function name (case-insensitive, spaces not allowed) | Defines the starting point of a function |
| `RET` | (none) | Returns from the current function |
| `CALL` | `arg0`: function name to call (case-insensitive) | Calls the specified function |
| `STOP` | (none) | Stops execution of the script |

## Conditional Commands

| Command | Args | Description |
|---|---|---|
| `IF_EQF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the floats in the specified float slots are equal, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_NEQF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the floats in the specified float slots are not equal, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_LTF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the float in the left float slot is less than the float in the right float slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_GTF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the float in the left float slot is greater than the float in the right float slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_LTEF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the float in the left float slot is less than or equal to the float in the right float slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_GTEF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Continues execution if the float in the left float slot is greater than or equal to the float in the right float slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_EQI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the ints in the specified int slots are equal, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_NEQI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the ints in the specified int slots are not equal, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_LTI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the int in the left int slot is less than the int in the right int slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_GTI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the int in the left int slot is greater than the int in the right int slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_LTEI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the int in the left int slot is less than or equal to the int in the right int slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_GTEI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Continues execution if the int in the left int slot is greater than or equal to the int in the right int slot, and jumps to either `ELSE` or `ENDIF` otherwise. |
| `IF_TRUEF` | `arg0`: float register index | Continues execution if the float in the specified float register slot is greater than zero ("true") |
| `IF_FALSEF` | `arg0`: float register index | Continues execution if the float in the specified float register slot is less than or equal to zero ("false") |
| `IF_TRUEI` | `arg0`: int register index | Continues execution if the int in the specified int register slot is greater than zero ("true") |
| `IF_FALSEI` | `arg0`: int register index | Continues execution if the int in the specified int register slot is less than or equal to zero ("false") |
| `ELSE` | (none) | Optional, defines the start of an "else" block for a matching "if" |
| `ENDIF` | (none) | Defines the end of an "if" block |

## Loop Commands

| Command | Args | Description |
|---|---|---|
| `WHILE_EQF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the floats in the specified float register slots are equal |
| `WHILE_NEQF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the floats in the specified float register slots are not equal |
| `WHILE_LTF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the float in the left float register slot is less than the float in the right float register slot |
| `WHILE_GTF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the float in the left float register slot is greater than the float in the right float register slot |
| `WHILE_LTEF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the float in the left float register slot is less than or equal to the float in the right float register slot |
| `WHILE_GTEF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number | Repeats execution of a block of code as long as the float in the left float register slot is greater than or equal to the float in the right float register slot |
| `WHILE_EQI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the ints in the specified int register slots are equal |
| `WHILE_NEQI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the ints in the specified int register slots are not equal |
| `WHILE_LTI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the int in the left int register slot is less than the int in the right int register slot |
| `WHILE_GTI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the int in the left int register slot is greater than the int in the right int register slot |
| `WHILE_LTEI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the int in the left int register slot is less than or equal to the int in the right int register slot |
| `WHILE_GTEI` | `arg0`: int register index of left number<br>`arg1`: int register index of right number | Repeats execution of a block of code as long as the int in the left int register slot is greater than or equal to the int in the right int -register slot |
| `BREAK` | (none) | Breaks out of the current loop block |
| `ENDWHILE` | (none) | Defines the end of a "while" block |

## Getter Commands

### Subject Entity

| Command | Args | Description |
|---|---|---|
| `GET_POSITIONLEFT` | `arg0`: float register index | Gets the left Arena position of the entity and stores it in the specified float register slot |
| `GET_POSITIONTOP` | `arg0`: float register index | Gets the top Arena position of the entity and stores it in the specified float register slot |
| `GET_VELOCITYX` | `arg0`: float register index | Gets the entity's X velocity and stores it in the specified float register slot |
| `GET_VELOCITYY` | `arg0`: float register index | Gets the entity's Y velocity and stores it in the specified float register slot |
| `GET_DIRECTION` | `arg0`: int register index | Gets the entity's [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) and stores it in the specified int register slot |
| `GET_HEALTH` | `arg0`: int register index | Gets the entity's health and stores it in the specified int register slot |
| `GET_MAXHEALTH` | `arg0`: int register index | Gets the entity's maximum health and stores it in the specified int register slot |
| `GET_MOVEMENTTYPE` | `arg0`: int register index | Gets the entity's [movement type](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) and stores it in the specified int register slot |
| `GET_ISINVULNERABLE` | `arg0`: int register index | Gets the  entity's invulnerability status and stores it in the specified int register slot (1 = invulnerable, 0 = not invulnerable) |
| `GET_ISKNOCKEDBACK` | `arg0`: int register index | Gets the entity's knocked-back status and stores it in the specified int register slot (1 = knocked back, 0 = not knocked back) |
| `GET_KNOCKBACKSECONDS` | `arg0`: float register index | Gets the total number of seconds the entity stays in knocked-back status and stores it in the specified float register slot |
| `GET_KNOCKBACKVELOCITY` | `arg0`: float register index | Gets the entity's knock-back velocity and stores it in the specified float register slot |

### Player Entity

| Command | Args | Description |
|---|---|---|
| `GET_PLAYERPOSITIONLEFT` | `arg0`: float register index | Gets the left Arena position of the player entity and stores it in the specified float register slot |
| `GET_PLAYERPOSITIONTOP` | `arg0`: float register index | Gets the top Arena position of the player entity and stores it in the specified float register slot |
| `GET_PLAYERVELOCITYX` | `arg0`: float register index | Gets the player entity's X velocity and stores it in the specified float register slot |
| `GET_PLAYERVELOCITYY` | `arg0`: float register index | Gets the player entity's Y velocity and stores it in the specified float register slot |
| `GET_PLAYERDIRECTION` | `arg0`: int register index | Gets the player entity's [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) and stores it in the specified int register slot |
| `GET_PLAYERHEALTH` | `arg0`: int register index | Gets the player entity's health and stores it in the specified int register slot |
| `GET_PLAYERMAXHEALTH` | `arg0`: int register index | Gets the player entity's maximum health and stores it in the specified int register slot |
| `GET_PLAYERMOVEMENTTYPE` | `arg0`: int register index | Gets the player entity's [movement type](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) and stores it in the specified int register slot |
| `GET_PLAYERISINVULNERABLE` | `arg0`: int register index | Gets the player entity's invulnerability status and stores it in the specified int register slot (1 = invulnerable, 0 = not invulnerable) |
| `GET_PLAYERISKNOCKEDBACK` | `arg0`: int register index | Gets the player entity's knocked-back status and stores it in the specified int register slot (1 = knocked back, 0 = not knocked back) |
| `GET_PLAYERKNOCKBACKSECONDS` | `arg0`: float register index | Gets the total number of seconds the player entity stays in knocked-back status and stores it in the specified float register slot |
| `GET_PLAYERKNOCKBACKVELOCITY` | `arg0`: float register index | Gets the player entity's knock-back velocity and stores it in the specified float register slot |

### Arena Entities

| Command | Args | Description |
|---|---|---|
| `GET_ARENAENTITYCOUNT` | `arg0`: int register index | Gets the total number of entities in the Arena and stores it in the specified int register slot |
| `GET_ARENAENTITYTYPE` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the [EntityType](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) of the Arena entity at the specified int register slot and stores it in the specified int register slot |
| `GET_ARENAENTITYPOSITIONLEFT` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the left Arena position of the arena entity at the specified int register slot and stores it in the specified float register slot |
| `GET_ARENAENTITYPOSITIONTOP` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the top Arena position of the arena entity at the specified int register slot and stores it in the specified float register slot |
| `GET_ARENAENTITYVELOCITYX` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the Arena entity at the specified int register slot's X velocity and stores it in the specified float register slot |
| `GET_ARENAENTITYVELOCITYY` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the Arena entity at the specified int register slot's Y velocity and stores it in the specified float register slot |
| `GET_ARENAENTITYDIRECTION` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) and stores it in the specified int register slot |
| `GET_ARENAENTITYHEALTH` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's health and stores it in the specified int register slot |
| `GET_ARENAENTITYMAXHEALTH` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's maximum health and stores it in the specified int register slot |
| `GET_ARENAENTITYMOVEMENTTYPE` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's movement type and stores it in the specified int register slot |
| `GET_ARENAENTITYDAMAGESECONDS` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the total number of seconds the Arena entity at the specified int register slot stays invulnerable after taking damage and stores it in the specified float register slot |
| `GET_ARENAENTITYISINVULNERABLE` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's invulnerability status and stores it in the specified int register slot (1 = invulnerable, 0 = not invulnerable) |
| `GET_ARENAENTITYISKNOCKEDBACK` | `arg0`: int register index of Arena entity<br>`arg1`: int register index | Gets the Arena entity at the specified int register slot's knocked-back status and stores it in the specified int register slot (1 = knocked back, 0 = not knocked back) |
| `GET_ARENAENTITYKNOCKBACKSECONDS` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the total number of seconds the Arena entity at the specified int register slot stays in knocked-back status and stores it in the specified float register slot |
| `GET_ARENAENTITYKNOCKBACKVELOCITY` | `arg0`: int register index of Arena entity<br>`arg1`: float register index | Gets the Arena entity at the specified int register slot's knock-back velocity and stores it in the specified float register slot |

### Other

| Command | Args | Description |
|---|---|---|
| `GET_FRAMESECONDS` | `arg0`: float register index | Gets the number of seconds that elapsed since the last frame and stores it in the specified float register slot |
| `GET_RANDOMFLOAT` | `arg0`: float register index of minimum number<br>`arg1`: float register index of maximum number<br>`arg2`: float register index to store result | Gets a random number within the specified range (inclusive) and stores the result in the specified float register slot |
| `GET_RANDOMINT` | `arg0`: int register index of minimum number<br>`arg1`: int register index of maximum number<br>`arg2`: int register index to store result | Gets a random number within the specified range (inclusive) and stores the result in the specified int register slot |

## Setter Commands

| Command | Args | Description |
|---|---|---|
| `SET_VELOCITYX` | `arg0`: float register index of the velocity value | Sets the Entity's X-velocity to the value in the specified float register slot |
| `SET_VELOCITYY` | `arg0`: float register index of the velocity value | Sets the Entity's Y-velocity to the value in the specified float register slot |
| `SET_DIRECTION` | `arg0`: int register index of the [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) value | Sets the Entity's [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) to the value in the specified int register slot |

## Do-er Commands

| Command | Args | Description |
|---|---|---|
| `SHOOT` | (none) | Shoots in the [direction](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly-Cheat-Sheet#enum-values) the Entity is currently facing |
| `SHOOTTARGET` | `arg0`: float register index of the target's X-coordinate<br>`arg1`: float register index of the target's Y-coordinate | Shoots at a specific target's X and Y-coordinates from the specified float register slots

# References

## Enum Values

| Enum | Values |
|---|---|
| `Direction` | `0`: Left<br>`1` : Up-Left<br>`2` : Up<br>`3` : Up-Right<br>`4` : Right<br>`5` : Down-Right<br>`6` : Down<br>`7` : Down-Left |
| `MovementType` | `0`: Standing<br>`1` : Walking<br>`2` : Airborne<br>`3` : Knocked Back |
| `EntityType` | `0`: Player<br>`1`: Enemy<br>`2`: Item<br>`3`: Projectile |