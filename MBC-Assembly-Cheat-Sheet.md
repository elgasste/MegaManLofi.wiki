# Overview

This is the full instruction set for MBC Assembly, including all register, program flow, math, conditional, loop, getter, setter, and do-er commands. Jump to specific sections here:

- Register Commands
- Math Commands
- Conditional Commands
- Loop Commands
- Getter Commands
- Setter Commands
- Do-er Commands

## Register Commands

| Command | Args | Description |
|---|---|---|
| `REGF` | `arg0`: float register index to store the float value<br>`arg1`: float value to store | Sets a float register slot to the specified value |
| `REGI` | `arg0`: int register index to store the int value<br>`arg1`: int value to store | Sets an int register slot to the specified value |
| `CLEARFREG` | (none) | Resets all float register slots to zero |
| `CLEARIREG` | (none) | Resets all int register slots to zero |

## Math Commands

| Command | Args | Description |
|---|---|---|
| `ADDF` | `arg0`: float register index of left number<br>`arg1`: float register index of right number<br>`arg2`: float register index to store the result | Subtracts two numbers in the float register and stores the result in the specified float register slot |
| `SUBF` | | |
| `MULF` | | |
| `DIVF` | | |
| `ABSF` | | |
| `ADDI` | | |
| `SUBI` | | |
| `MULI` | | |
| `DIVI` | | |
| `ABSI` | | |

## Conditional Commands

## Loop Commands

## Getter Commands

## Setter Commands

## Do-er Commands