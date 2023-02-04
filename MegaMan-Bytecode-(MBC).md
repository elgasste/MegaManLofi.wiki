## Overview

MegaMan Bytecode (or "MBC") is an intermediate language intended to define certain AI aspects, such as enemy behavior. Rather than hard-code the game's AI, it's more dynamic to store it as data that can be consumed at runtime, so it can be changed without having to re-compile the game.

## MBC Instruction

A single instruction in MBC is an `mbc_instruction`, which is a `typedef unsigned int` underneath, meaning one instruction has 32 bits of data. Those 32 bits are arranged as such:

```
00000000  000000 000000 000000 000000
[command] [arg0] [arg1] [arg2] [arg3]
```

