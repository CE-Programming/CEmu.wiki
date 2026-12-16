Use the **Debug** menu to open individual tools. This page covers the eZ80 CPU. For source-level debugging, see [TI-BASIC debugging](https://github.com/CE-Programming/CEmu/wiki/TI-Basic-Debugging). The [Python coprocessor](https://github.com/CE-Programming/CEmu/wiki/Python-Edition) has its own debugger.

## Stop at an instruction

1. Open **Debug Control**, **Disassembly**, and **CPU Status**. Press **F10** to pause the calculator.
2. In Disassembly, use **Goto** to enter an address. **Load** accepts `.inc`, `.lab`, and `.map` files so you can also use named equates. **Autoload** picks up these files from a program's directory during transfer.
3. Right-click an instruction. Choose **Run Until** for a single stop or **Toggle Breakpoint** to stop each time execution reaches it. For a breakpoint, press **F10** to resume.
4. At the stop, check **Debug Trigger** to see why execution paused. Inspect the registers, flags, stack, and interrupt state in **CPU Status**.

### Shortcuts

| Key | Action |
| --- | --- |
| F10 | Stop or resume emulation |
| F6 | Step |
| F7 | Step Over |
| F8 | Step Next |
| F9 | Step Out |
| Shift+F9 | Until RET |
| Alt+Left / Alt+Right | Go back / forward in disassembly history |
| Pause | Type the calculator's `Asm(` token |

## Find what changed

| Question | Tool |
| --- | --- |
| Which instruction runs here? | Add an address in **Breakpoints** to stop execution there. Use **Disassembly** to see the surrounding instructions. |
| Who reads or writes these bytes? | In **Watchpoints**, add a range with **Low** and **High** addresses and select read, write, or both. Use the same address for both ends to watch one byte. |
| Which ports does my routine access? | **Port Monitor** lets you monitor reads and writes. **Freeze** holds a port value while you test. |
| What is in Flash or RAM? | **Memory** has separate Flash and RAM views. Use **Goto** or **Search**. Enable **Live refresh** to update the visible bytes during execution. Pause before editing and use **Sync changes** to apply edits. |
| Where is a calculator variable stored? | **OS Variables** shows the Variable Allocation Table (VAT) and OP registers. **OS Stacks** shows the OP and floating-point stacks. |
| What is the hardware doing? | **Timers** shows the general-purpose timers and real-time clock. **Miscellaneous** shows LCD and battery state. **LCD Controller & Driver** exposes the PL111 and ST7789 controls. |

Enable **Docks > Enable UI edit mode** to add more views with **Debug > Add memory view** or **Debug > Add memory visualizer**. A [Memory Visualizer](https://github.com/CE-Programming/CEmu/wiki/Memory-Visualizer) interprets bytes as pixels.

## Measure a routine

**Count executions.** In **Watchpoints**, enter the instruction address in **Low** and enable **Count**. The **# Hits** column counts executions at that address without stopping on each visit. This mode clears the row's read/write options and locks **High** to **Low**. Right-click the hit count and choose **Reset Hit Count** to start a new measurement.

**Count cycles.** Stop at the start of the routine, click **Zero** in **CPU Status**, then run to a breakpoint at the end. Use **Include DMA** to choose whether the total includes cycles used by DMA. Keep this setting consistent when comparing runs.

## Repeat a test

Choose **Calculator > Save state** before running the test and **Calculator > Restore state** to return to that point. **Docks > State** provides multiple slots. Save the [debugger configuration](https://github.com/CE-Programming/CEmu/wiki/Debug-Settings) separately to reuse your breakpoints and equates.
