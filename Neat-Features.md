Here are a few things worth trying once you have CEmu running. On macOS, use ⌘ in place of Ctrl and Option in place of Alt for the shortcuts below.

## Shortcuts you might miss

| Try this | What happens |
| --- | --- |
| Right-click an on-screen key | Hold it down while you press another. Click it again to release it. |
| **Pause** | Type `Asm(` on calculator OS versions that support it. |
| **F11** | Show the full application in fullscreen, then just the LCD, then return to windowed mode. |
| **Ctrl+X** | Resend the checked files in **Variables** after rebuilding a program. |
| **Ctrl+Shift+L** | Send a clipboard list such as `2,3,5,7` to L₁ in RAM. This replaces the existing list. |
| **Ctrl+Shift+C** | Copy the calculator screen. You can also drag the LCD into an image editor. |
| **Ctrl+Shift+X** | Start or stop an [animated PNG recording](https://github.com/CE-Programming/CEmu/wiki/Screen-Captures). |
| **Ctrl+click** an address | Follow it in **Disassembly** from the console, stack, register fields, or disassembly itself. |
| **Ctrl+Shift+click** an address | Follow it in **Memory** instead. |
| **Alt+Left** / **Alt+Right** | Go back or forward through disassembly locations. |

In **CPU Status**, click a green register label such as **HL** to open memory at that address. To catch code that changes a register, right-click its field and choose **Watch writes** for the pair or one of its component registers.

## Show someone how to use a program

In **Settings > General > Key bindings**, select the CEmu preset and click **Reveal** to put computer-key labels on the keypad. Open **Extras > Show key history** so someone watching can follow the sequence. **Print Vertically** works well beside the LCD.

For a repeatable demonstration, use **Calculator > Save state** just before the interesting part. **Restore state** takes you back there. Save your dock arrangement separately with **File > Export > Window configuration**.

## Find a bug without stepping through every line

- **TI-BASIC** — In **Variables**, right-click a variable to give it a descriptive alias and enable **Break on BASIC value change**. Launch the program from its context menu. With [TI-BASIC debugging](https://github.com/CE-Programming/CEmu/wiki/TI-Basic-Debugging) enabled, CEmu stops when the value changes.
- **eZ80** — Want to know how often a loop runs? Add the loop's first instruction to **Watchpoints** and select **Count**. Right-click **# Hits** to reset it. See [measuring a routine](https://github.com/CE-Programming/CEmu/wiki/Basic-Debugging-Features#measure-a-routine).
- **Python** — Open **Debug > ARM Coprocessor Debugger** and click **Halt** to inspect the [ARM registers and Thumb code](https://github.com/CE-Programming/CEmu/wiki/Python-Edition#inspect-the-arm-processor). The coprocessor keeps running until you halt it.

## Compare the framebuffer with the panel

1. Save a calculator state so you can restore the original settings. Under **Settings > Emulation**, enable **Emulate LCD gamma**.
2. Open a [Memory Visualizer](https://github.com/CE-Programming/CEmu/wiki/Memory-Visualizer) with the **Current LCD State** preset. Put it beside the calculator screen.
3. Press **F10** to pause. Open **Debug > LCD Controller & Driver > ST7789** and select the positive or negative gamma curve. Drag a control point or use the arrow keys for fine adjustments.
4. Resume with **F10** and compare the panel colors with the pixels in memory. To check a particular pixel, right-click it in the visualizer and copy its address.

## Try Lua without writing a script file

In **Docks > Scripting > REPL**, enter `=cpu.cycles` to print the cycle count or `==cpu.registers.PC` to show the program counter in hexadecimal. A single `=` prints an expression and `==` formats an integer as hexadecimal.

For a longer example, [generate and transfer the Python rose from the README](https://github.com/CE-Programming/CEmu/wiki/Lua-Scripting#draw-the-rose-from-the-readme). The transfer callbacks print messages in the [Console](https://github.com/CE-Programming/CEmu/wiki/Console).
