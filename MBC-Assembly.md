## Overview

If you haven't already, you might want to brush up on [MegaMan Bytecode](https://github.com/elgasste/MegaManLofi/wiki/MegaMan-Bytecode-(MBC)) before diving into this page.

While testing the `MbcVirtualMachine` class, it became apparent very quickly just how difficult it is to write MBC by hand. "MBC Assembly" organically grew out of the need to do more solid testing without going completely insane. MBC Assembly is simply a more human-readable, assembly-like language that compiles down to raw MBC.

When I say "human-readable", take it with a grain of salt, because in the end it still reads like assembly. It's still a thousand times easier than writing MBC by hand though.

## Syntax

MBC Assembly is line-based, meaning you write the code in a text file where each line is one command. The following rules apply for each line:

- Blank lines are allowed
- Lines that contain only comments are allowed
- Commands may contain any number of spaces or tabs between tokens
- Comments may be appended to the end of any line
- Commands are case-insensitive
- Function names are case-insensitive

#### Functions

MBC Assembly expects the code to be broken up into functions, denoted by the `FUNC` command, every function must have a name, and every function must end with a `RET`. Furthermore, there must be a "main" function (not case sensitive, see above), which is the entry point of the code.

Example of invalid code (some code is outside of a function):

```
FUNC main
RET

ADDI 0 1 2
```

Another example of invalid code (main function doesn't exist):

```
FUNC add_numbers
   ADDI 0 1 2
RET
```

Example of valid code:

```
FUNC add_numbers
   ADDI 0 1 2
RET

FUNC main
   CALL add_numbers
RET
```

Notice the `CALL` command in the last example, naturally that's the command to call another function. Also notice that the "main" function doesn't need to be the first function in the code, it can be placed anywhere. The `ADDI` command used in these examples will be explained below.

#### Comments

MBC Assembly comments, just like regular assembly, must begin with a `#`. Anything after the `#` will be ignored by the compiler. As stated above, comment-only lines are allowed.

Example of valid code:

```
#########################
# describe the code here
#########################

FUNC main # entry point
   ADDI 0 1 2 # add register 0 to register 1, store result in register 2
RET

# this can just be done in-line, no need for a whole function
#FUNC add_numbers
#   ADDI 0 1 2
#RET
```

As in any language, comments are useful not only for describing code, but also commenting out anything not being used.

#### Conditional Commands

While raw MBC uses "branch" commands, MBC Assembly simplifies these into more standard "if/else"-style commands. The following rules apply:

- Every "if" command must have a corresponding "endif" command
- An "if" command can have one "else" command, but only one
- Nested "if" commands are allowed, as long as they are properly terminated (see examples below)

Several variations of conditional commands are available, see `MbcAsmDefines.h` for an entire list.

Examples of invalid conditional commands:

```
FUNC main
   IF_EQI 0 1   # no ENDIF command
RET
```

```
FUNC main
   IF_EQI 0 1
      ADDI 0 1 2
   ELSE
      ADDI 1 2 3
   ELSE   # too many ELSE commands
      ADDI 2 3 4
   ENDIF
RET
```

```
FUNC main
   IF_EQI 0 1
      IF_EQI 1 2
         ADDI 0 1
      ELSE
         ADDI 1 2
   ELSE
      ENDIF   # ENDIF is in the wrong spot
      ADDI 2 3
   ENDIF
RET
```

Example of valid conditional commands:

```
FUNC main
   IF_EQI 0 1
      ADDI 0 1
   ELSE
      IF_EQI 1 2
         ADDI 1 2
      ENDIF
   ENDIF
RET
```

#### Loop Commands

(WIP)

#### Register Commands

(WIP)

#### Math Commands

(WIP)