## Overview

MegaMan Bytecode (or "MBC") is an intermediate language intended to define certain AI aspects, such as enemy behavior. Rather than hard-code the game's AI, it's more dynamic to store it as data that can be consumed at runtime, so it can be changed without having to re-compile the game. It also allows for a wide range of AI mannerisms with only minor updates to the source code (such as allowing certain data to be accessed by an MBC script).

As the name suggests, MBC is simply a series of bytes (specifically `int`s) representing instructions, that are fed into an `MbcVirtualMachine` that executes the instructions until it either reaches the end of the bytestream or reads a "stop" instruction. The VM will run the bytestream once on every frame via the `Tick()` method.

An `MbcVirtualMachine` contains two arrays of data known as "registers", one being a `float` array and the other an `int` array. These registers keep their values between `Tick()` calls, so you can think of them as a virtual memory of sorts. The size of these registers can be altered by changing the value of `MBC_REGISTERS`.

## MBC Instruction Breakdown

### Structure

A single instruction in MBC is stored in an `mbc_instruction` value, which is simply a `typedef int`. This means one instruction has 32 bits of data, which are arranged as such:

```
 8 bits    6 bits  6 bits  6 bits  6 bits
00000000   000000  000000  000000  000000
[command]  [arg0]  [arg1]  [arg2]  [arg3]
```

The 8 left-most bits of the instruction are the "command", and the bits to the right of the command are "args". The args are 6 bits each, ordered from left to right. Args are always interpreted as `int`s.

### Special Cases

There are some special cases as to how an `mbc_instruction` is interpreted, depending on whether the instruction needs an argument larger than 6 bits:

1) `REGI` and `REGF` instructions expect the next instruction in the bytestream to be an `int` or a `float` respectively, which will be stored in a register.
2) `GOTO` and `SUBR` instructions expect the next instruction in the bytestream to be an `int`, which will be interpreted as the position in the bytestream to jump to.
3) Branch instructions (`BR_EQF`, `BR_LTI`, etc) expect the next instruction in the bytestream to be an `int`, which will be interpreted as the position in the bytestream to jump to if the condition is false.

This is a bit hacky, I know, but some arguments simply have to be larger than 6 bits. I considered making instructions 8 bytes instead of 4, but it felt like a waste of memory. This is kind of a compromise.

### Example

Let's say I want to add `4.5` to `3.2` and store the result in a float register. That will require five instructions:

1) `MBCCMD_REGF` instruction, with `arg0` being the register location to store 4.5 (let's put it in register 3).
2) the float value `4.5`, but encoded as an `mbc_instruction` (typically using `memcpy`).
3) `MBCCMD_REGF` instruction, with `arg0` being the register location to store 3.2 (let's put it in register 4).
4) the float value `3.2` (see step 2)
5) `MBCCMD_ADDF` instruction, with `arg0` being 0, `arg1` being 1 (the register locations where we stored 4.5 and 3.2, respectively), and `arg2` being the register location to store the result (let's put it in register 5).

So what do these instructions actually look like in bytecode? Let's go through them.

#### MBCCMD_REGF

The file `MbcDefines.h` has some helpful `#define`s for building instructions, specifically some bitshift values. To build a REG instruction, we can start with the command:

`mbc_instruction instruction = MBCCMD_REGF << MBC_CMD_SHIFT;`

This will put the command in its proper place in the leftmost 8 bits. Next is the argument, which in this case is the register we want to store the float value (let's say register 3). We can add the argument like so:

`instruction |= 3 << MBC_ARG0_SHIFT;`

When all is said and done, the instructions hex value will be:

`0x000C0000`

#### MBCCMD_ADDF

Just like the REG instruction above, we can start with the command:

`mbc_instruction instruction = MBCCMD_ADDF << MBC_CMD_SHIFT;`

This command takes three arguments: `arg0` is the register location of the left-side float, `arg1` is the register location of the right-side float, and `arg2` is the register location to store the addition result. Going with our example above, we can set up the args like so:

`instruction |= ( 3 << MBC_ARG0_SHIFT ) | ( 4 << MBC_ARG1_SHIFT ) | ( 5 << MBC_ARG2_SHIFT );`

This instruction's hex value will be:

`0x100C4140`

#### Put It All Together

In our example above, the resulting bytestream will look like this (remember that the second and fourth instructions are simply `float` values stored as `mbc_instruction`s):

```
0x000C0000
0x40900000
0x00100000
0x404CCCCD
0x100C4140
```

If you feed this bytestream into an `MbcVirtualMachine` and call `Tick()`, the registers will end up containing the following values:

- float register 3 will contain 4.5
- float register 4 will contain 3.2
- float register 5 will contain 7.7

### Branching And Subroutines

From what you've read so far, it sounds like this is just a really difficult way to do math, right? How does that help us with AI? That's where logic and subroutines come in. MBC has the capability of comparing two register values (using any one of the `MBCBR_` instructions) and branching to different sections of code based on the result (think of these as `if/else` statements). Furthermore, MBC has a rudimentary "call stack", whereupon you can use an `MBCCMD_SUBR` to branch to a subroutine, which will return to the current line of bytecode upon a `MBCCMD_RET` call.

I also haven't mentioned that the crux of using MBC for AI is using functions to retrieve data about the game world. For example, MBC for an enemy behavior will have access to the player's location/velocity/health/etc, as well as its own location/velocity/health/etc, data about other entities in the arena, frame information, the list goes on. With access to this information, MBC for a very simple enemy might look something like this:

- get the player's X location
- if the player is to the left of us, face left, otherwise face right
- get the elapsed time since the last frame, and add it to a counter
- if the counter has reached 2 seconds...
   - shoot our gun
   - reset the counter

This is a very simple behavior, but it has the potential to become a very complex bytestream that defines our enemy's behavior. Of course, the more complex the bytestream, the more difficult it becomes to write, which brings us to...

## MBC Assembly

Naturally, writing bytecode by hand is HARD. That's why I put together a SECOND language to hopefully make it easier to write AI behavior. It's called "MBC Assembly", [see the wiki page](https://github.com/elgasste/MegaManLofi/wiki/MBC-Assembly) for more information.