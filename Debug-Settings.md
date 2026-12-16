Open **Docks > Settings > Debugging** to customize the eZ80 debugger.

## Debugger behavior

| Option | When to use it |
| --- | --- |
| **Auto. save and restore debug state** | Keep breakpoints, watchpoints, port monitors, and equate settings across sessions. |
| **Enable software commands** | Allow calculator programs to [write to the console and control the debugger](https://github.com/CE-Programming/CEmu/wiki/Software-Commands). Enabled by default. |
| **Open debugger on reset or nmi** | Stop to investigate a reset or non-maskable interrupt. |
| **Assume normal OS operation** | Enable the OS Variables and OS Stacks views. Clear it when testing code that uses a different memory layout. |
| **Allow any ASIC revision** | Override the revisions offered for the current boot code. An incompatible choice can prevent the calculator from booting. This also unlocks **Emulate Python Edition** on the Emulation tab. |

To keep a named copy of your debugger setup, use **File > Export > Debug state**. Restore it with **File > Import > Debug state** or start CEmu with `--debug-info path/to/debug.ini`.

## Reading disassembly

**Text size** controls debugger text. Under **Disassembly**, choose which address and data columns to show, whether to use implicit mode, and how to format symbols, capitalization, and spacing between opcodes and operands.

## Related controls

- **Settings > Emulation > ASIC/HW revision** selects **Auto**, **pre-A**, **Rev I**, or **Rev M**. Leave it on **Auto** unless you are testing a specific hardware revision.
- **Debug > CPU Status > Include DMA** changes the cycle count. **Settings > Emulation > Emulate DMA to LCD memory** changes the emulation itself.
- **Settings > General > Automatically save and restore state** preserves the emulated calculator's state between sessions.
