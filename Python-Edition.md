On Python Edition calculators, the eZ80 runs the calculator OS and the Python App talks to a separate SAMD21 ARM coprocessor. CEmu emulates both processors.

## Start the Python App

1. [Load your calculator ROM](https://github.com/CE-Programming/CEmu/wiki#running). For normal use, leave **Settings > Emulation > ASIC/HW revision** on **Auto**.
2. Open **Apps** on the calculator and start the Python App. If it is missing, [transfer the appropriate Python App](https://github.com/CE-Programming/CEmu/wiki/Sending-Files) for your model and OS.
3. Allow the initial firmware installation to finish. CEmu supplies a [built-in bootloader](https://github.com/CE-Programming/CEmu/blob/master/core/arm/bootloader/README.md) for empty coprocessor flash. The calculator's Python App supplies the Python firmware.

You can send a Python AppVar (`.8xv`) to the calculator, view it in **Docks > Variables**, then run it from the Python App. Try the [rose example](https://github.com/CE-Programming/CEmu/wiki/Lua-Scripting#draw-the-rose-from-the-readme) to generate one directly in CEmu.

### Optional ARM flash override

Under **Settings > Emulation > File Locations**, **ARM flash override** lets you select an external flash image for testing. Normal use requires no separate ARM dump. If you load an override and the Python App flashes firmware, quit and relaunch the Python App before using it. **Clear override** stops applying that file on future image loads.

## Inspect the ARM processor

Open **Debug > ARM Coprocessor Debugger**. The coprocessor keeps running when the window opens. **Click Halt to populate the views.**

- Inspect the CPU registers and Thumb instructions. Right-click an instruction to toggle a virtual breakpoint or open the address in **Memory**.
- Use **Step** for one instruction or **Continue** to resume. To time a routine, click **Zero** while halted, continue to a breakpoint, then read **Cycles**. This measures ARM cycles, including modeled wait states.
- Use **Peripherals** to search the modeled SAMD21 registers.

For an external debugger, open **Debug > ARM GDB Server** and use the connection command shown there. Disconnect one client before using the other. See the [ARM GDB guide](https://github.com/CE-Programming/CEmu/blob/master/docs/arm-gdb.md) for symbols, ports, and the differences between the built-in debugger and an external GDB connection.

These debugging tools are optional at build time. You can also inspect the coprocessor from Lua with [coprocessor_inspector.lua](https://github.com/CE-Programming/CEmu/blob/master/scripts/examples/coprocessor_inspector.lua).
