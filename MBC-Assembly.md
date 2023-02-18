## Overview

If you haven't already, you might want to brush up on [MegaMan Bytecode](https://github.com/elgasste/MegaManLofi/wiki/MegaMan-Bytecode-(MBC)) before diving into this page.

While testing the `MbcVirtualMachine` class, it became apparent very quickly just how difficult it is to write MBC by hand. "MBC Assembly" organically grew out of the need to do more solid testing without going completely insane. MBC Assembly is simply a more human-readable, assembly-like language that compiles down to raw MBC.

When I say "human-readable", take it with a grain of salt, because in the end it still reads like assembly. It's still a thousand times easier than writing MBC by hand though.

## Syntax

MBC Assembly is line-based, meaning you write the code in a text file where each line is one command. The following rules apply for each line:

- Multiple commands on a single line are not allowed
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
##############################
# code description goes here
##############################

FUNC main   # entry point
   ADDI 0 1 2   # add register 0 to register 1, store result in register 2
RET

# as always, comments can be used to temporarily disable functions
#FUNC add_numbers
#   ADDI 0 1 2
#RET
```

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

   BREAK   # break is outside of loop
RET
```

```
FUNC main
   WHILE_LTF 0 1
      WHILE_LTF 1 2   # no corresponding ENDWHILE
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
      ENDWHILE   # this is in the wrong place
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
   REGI 7 3     # puts the number 3 into the 7th slot of the int register
   REGF 0 3.2   # puts the number 3.2 into the 0th slot of the float register

   CLEARIREG   # resets all the slots of the int register to zero
   CLEARFREG   # resets all the slots of the float register to zero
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
   SUBF 1 2 3   # (float register 3) = (float register 1) - (float register 2)
   DIVI 4 5 6   # (int register 6) = (int register 4) / (int register 5)

   ABSF 6 8   # (float register 8) = absolute_value( float register 6 )
RET
```

#### Getters And Setters

These commands are the meat of `Behavior` classes, such as `EntityBehavior`. They allow MBC Assembly code to access actual game data and send commands to update that data as necessary. A full list of getters and setters can be found in `MbcAsmDefines.h`, but here are a few examples of things you can access/update:

```
FUNC main

   GET_velocityX 3       # get the entity's X-velocity and store it in float register 3
   GET_direction 4       # get the entity's direction (as an int) and store it in int register 4
   GET_playerHealth 1    # get the player's health and store it in int register 1

   SET_velocityY 3       # set the entity's Y-velocity to whatever is stored in float register 3
   SET_direction 0       # set the entity's direction to whatever is stored in int register 0

RET
```

## Compilation

Once your code is ready to go, it's as simple as calling `MbcAsmCompiler::Compile()`. The compiler should detect any syntax errors and throw an `std::exception` with a message explaining what went wrong, as well as the problematic line (if available). If compilation is successful, you'll receive a `std::vector<mbc_instruction>`, which is a bytestream that can be fed directly into an `MbcVirtualMachine`!

## Sample Behavior

Just for fun, here's a sample enemy behavior that might be close to something you'd actually write (remember that commands are case-insensitive and can be mixed and matched, like I'm doing here).

#### The Code

```
##################################################################################
# Float Registers:
# [0] : elapsed seconds
# [1] : seconds to wait before shooting
# [2] : last frame's seconds elapsed
# [3] : player's X location
# [4] : enemy's X location
#
# Int Registers:
# [0] : first run value (if it matches int register 1, this is the first run)
# [1] : first run checker (set to 1 after first run)
# [2] : the direction the enemy is facing (0 = left, 1 = right)
##################################################################################

FUNC init
   regf 1 2   # wait 2 seconds before shooting
RET

FUNC main

   # if it's our first run, initialize stuff
   if_eqi 0 1
      call init
      regi 1 1
   endif

   get_playerPositionX 3

   call updateDirection
   call incrementShotTimer

   # if it's time to shoot, shoot and reset the timer
   if_gtef 0 1
      shoot
      regf 0 0
   endif

RET

FUNC updateDirection

   get_positionX 4

   if_ltf 3 4
      # player is to the left of the enemy
      regi 2 0   # face left (Direction::Left is 0)
   else
      # player is to the right (or on the same coordinate) of the enemy
      regi 2 4   # face right (Direction::Right is 4)
   endif

   set_direction 2

RET

FUNC incrementShotTimer
   get_frameSeconds 2
   addf 0 2 0
RET
```

#### What's It Do?

Here's what this is doing on every call to `MbcVirtualMachine::Tick()`:

- If we haven't run this script yet, initialize the shot timer.
   - We can tell if it's the first run by comparing int register slot 0 to slot 1 (both will be 0 initially), and if it is the first run, setting slot 1's value to 1.
   - Float register slot 1 is where we store how many seconds to wait before shooting, so we set its value to 2.
- Get the player's X location and store it in float register 3.
- Call the `updateDirection` function, which gets the enemy's location and compares it to the player, then faces whichever direction the player is located.
   - Note that `set_direction 1` means "set the enemy's direction to whatever is stored in int register slot 1", it does NOT mean "set the enemy's direction to 1", this can be confusing. Assembly is great.
- Get the number of seconds elapsed over the last frame and store it in float register slot 2.
- Increment our counter by adding the current total elapsed time to the last frame's elapsed time.
- Check if the total elapsed time is over 2 seconds. If it is, shoot, and then reset our elapsed time counter.

All in all, this basically says "our enemy should face toward the player and shoot a bullet every 2 seconds". Yes, it's a little difficult to follow, but imagine writing all of that in raw MBC!

#### Compilation

If we did everything correctly, this code should compile down to 37 MBC instructions (it would be 35 if the "main" function was at the top), meaning this enemy's AI will be entirely encapsulated in only 148 bytes of memory.

## Upsides, Downsides and Takeaways

### Upsides

- Even though assembly is tough, it's not nearly as tough as writing MBC by hand.
- Having a compiler with error handling makes it much easier to avoid bad bytecode.
- Compilation is done before runtime, so all the bytecode is can be stored in files and loaded very quickly.
   - NOTE: compilation actually is done at runtime at the moment, but only because I haven't set up a game data file structure yet.

### Downsides

- It's still assembly. Using registers instead of variables is really confusing.
- The compiler is not complex, so it's still easy to get into situations like infinite loops and register slot out-of-bounds exceptions.
- The list of getters and setters could become very long, so adding them might get tedious.

### Takeaways

I'll have more insight into whether MBC Assembly is a great idea or doesn't work at all once I use it to actually program and enemy's AI. I get the feeling more complex things (like bosses) might end up with hundreds of lines of code, but I guess that's to be expected? I'm sure the compiler isn't bug-free either, and could definitely be more structured.