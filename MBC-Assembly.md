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

Third example of invalid code ("add_numbers" is defined twice):

```
FUNC main
RET

FUNC add_numbers
RET

FUNC add_numbers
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
         ADDI 0 1 1
      ELSE
         ADDI 1 2 2
   ELSE
      ENDIF   # ENDIF is in the wrong spot
      ADDI 2 3 2
   ENDIF
RET
```

Example of valid conditional commands:

```
FUNC main
   IF_EQI 0 1
      ADDI 0 1 3
   ELSE
      IF_EQI 1 2
         ADDI 1 2 2
      ENDIF
   ENDIF
RET
```

#### Loop Commands

Raw MBC does not include specific loop commands, but MBC Assembly emulates them with `WHILE_` commands. The following rules apply:

- Any `WHILE_` command must have a corresponding `ENDWHILE` command
- A loop can have any number of `BREAK` commands inside it, but `BREAK` commands are not allowed outside loops
- Nested loops are allowed, as long as they are properly terminated
- Loops inside of conditional commands are allowed, but must be terminated inside the condition command

Several variations of loop commands are available, see `MbcAsmDefines.h` for an entire list.

Examples of invalid loop commands:

```
FUNC main
   WHILE_LTF 0 1   # no corresponding ENDWHILE
      ADDF 0 1 2
RET
```

```
FUNC main
   WHILE_LTF 0 1
      ADDF 0 1 3
   ENDWHILE

   BREAK  # break is outside of loop
RET
```

```
FUNC main
   WHILE_LTF 0 1
      WHILE_LTF 1 2  # no corresponding ENDWHILE
         ADDF 0 1 1
   ENDWHILE
RET
```

```
FUNC main
   IF_EQI 0 1
      WHILE_LTF 1 2
         ADDF 0 1 2
   ELSE
      ENDWHILE  # this is in the wrong place
      ADDF 1 0 1
   ENDIF
RET
```

Example of a valid loop:

```
FUNC main
   WHILE_LTF 0 1
      IF_EQI 0 3
         WHILE_EQF 1 2
            ADDF 1 0 1
         ENDIF
      ELSE
         BREAK
      ENDIF
   ENDWHILE
RET
```

Under the hood, loop commands simply compile down to a series of `MBCBR_` and `MBCCMD_GOTO` commands, this is just a simple way of visualizing them.

#### Register Commands

MBC Assembly's register commands are very simple. `REG` will place a number in the specified index (zero-based) of the specified register (either `int` or `float` register), and `CLEARREG` will reset all the values of the specified register back to zero. Some examples:

```
FUNC main
   REGI 7 3   # puts the number 3 into the 7th slot of the int register
   REGF 0 3.2 # puts the number 3.2 into the 0th slot of the float register

   CLEARIREG  # resets all the slots of the int register to zero
   CLEARFREG  # resets all the slots of the float register to zero
RET
```

Note that although all register values default to zero, register slots will retain their current value across any calls to `MbcVirtualMachine::Tick()`.

#### Math Commands

Unfortunately MBC Assembly doesn't (currently) support math operations with inline numbers, so you'll need to make use of the registers. Math operations take three arguments:

1) the register index of the left-side number
2) the register index of the right-side number
3) the register index where the result will be stored

The only exception to this is `ABS` commands, which only take two arguments:

1) the register index of the number
2) the register index where the absolute value of the number will be stored

Addition, subtraction, multiplication and division are all supported (see `MbcAsmDefines.h` for all commands).

Some examples:

```
FUNC main
   # number order is: <command> <left number> <right number> <result index>
   SUBF 1 2 3  # (float register 3) = (float register 1) - (float register 2)
   DIVI 4 5 6  # (int register 6) = (int register 4) / (int register 5)

   ABSF 6 8  # (float register 8) = absolute_value( float register 6 )
RET
```

#### Getters And Setters

(fill this out when we actually have getters and setters for something)

### Sample Behavior

(think of something cool to do here)
