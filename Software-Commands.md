An eZ80 program running in CEmu can print messages, stop in the debugger, and request breakpoints and watchpoints. Enable **Docks > Settings > Debugging > Enable software commands** (on by default). These addresses are specific to the emulator.

## Write to the console

Write the bytes of a string to `$FB0000` for normal output or `$FC0000` for error output. A zero byte flushes the corresponding buffer to the [Console](https://github.com/CE-Programming/CEmu/wiki/Console). Write `1` to `$FD0000` to clear the console.

This example prints `OK` and a newline in ADL mode.

```asm
    ld     hl,$FB0000
    ld     (hl),'O'
    ld     (hl),'K'
    ld     (hl),10
    ld     (hl),0
```

## Control the debugger

Load any required arguments first, then write the command byte to `$FFFFFF`. The numbers below are decimal.

| Command | Effect | Arguments |
| --- | --- | --- |
| 1 | Stop with “Program Aborted” | None |
| 2 | Enter the debugger | None |
| 3 | Set a breakpoint | DE = address |
| 4 | Remove a breakpoint | DE = address |
| 5 | Break on read | DE = start, C = byte count |
| 6 | Break on write | DE = start, C = byte count |
| 7 | Break on read or write | DE = start, C = byte count |
| 8 | Remove a watchpoint | DE = start |
| 9 | Remove all breakpoints | None |
| 10 | Remove all watchpoints | None |
| 11 | Add a watchpoint with reads and writes disabled | See note below |

This example stops execution when the program writes either byte of `value`.

```asm
    ld     de,value
    ld     c,2
    ld     hl,$FFFFFF
    ld     (hl),6
```

Commands 5–7 cover `DE` through `DE + C - 1`. A zero length removes the existing watchpoint at the start without adding a replacement.

**Command 11 has a range limitation.** The current [Qt command handler](https://github.com/CE-Programming/CEmu/blob/master/gui/qt/debugger.cpp) passes C directly as the upper address when C is nonzero. To monitor a normal RAM range without stopping, add it in **Debug > Watchpoints** and leave **Read** and **Write** unchecked.

The [debugger header](https://github.com/CE-Programming/CEmu/blob/master/core/debug/debug.h) defines the command numbers and the [memory handler](https://github.com/CE-Programming/CEmu/blob/master/core/mem.c) routes the writes.
