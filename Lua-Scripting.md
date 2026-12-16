Open **Docks > Scripting** to automate CEmu with Lua 5.4. Lua runs on your computer. It can inspect the emulator, send variables, and press calculator keys, even on calculator models without Python.

## Try a script

- **REPL** — Enter `==cpu.registers.PC` to print the eZ80 program counter. This tab has its own Lua state.
- **Editor** — Paste a script and click **Run**. Use **Ctrl+Space** for completion. Running the editor starts a fresh script state. Look in **Docks > Console** for printed output.
- **Scripts** — Select `hello_cemu.lua` and click **Run selected**. Use **Open folder** to add your own `.lua` files and **Refresh** to list them. Check scripts to load them automatically at startup.

Lua activates on demand. To stop scripts, timers, and event handlers in both states, uncheck **Enable Lua scripting for this session** in **Scripts**. Uncheck autoload entries separately to keep them from running next time. Leave the unsafe filesystem, OS, and debug functions disabled unless you trust the scripts and need those functions.

## Draw the rose from the README

This example uses the [Python App](https://github.com/CE-Programming/CEmu/wiki/Python-Edition) on a TI-84 Plus CE Python. Lua generates a Python program called `ROSE`, registers two one-shot transfer callbacks, and sends the program to RAM. Python draws the flower on the calculator.

Start at the calculator home screen and save any existing `ROSE` variable first. The two `keys.sequence` calls assume the Python App is at shortcut **0** and **Y=** runs the selected script. If your menu or startup time differs, omit both calls and open `ROSE` manually in the Python App after the transfer.

```lua
local petals = 7
local src = string.format([[
import ti_plotlib as p
from math import sin, cos, pi
p.cls(); p.window(-1.6, 1.6, -1.1, 1.1)
p.pen("medium", "solid")
ink = [(42,35,220), (0,115,255), (0,194,201),
       (10,180,90), (255,171,0), (255,75,0), (218,0,85)]
for k, rgb in enumerate(ink):
    p.color(*rgb)
    x, y = 0, 0
    for i in range(113):
        t = i*pi/112
        r = (1-k/10)*sin(%d*t)
        a, b = r*cos(t), r*sin(t)
        p.line(x, y, a, b, ""); x, y = a, b
p.show_plot()
]], petals)
local py = tivars.create("PythonAppVar", "ROSE", src)

cemu.on("transfer-start", function()
    print("Sending " .. py.name)
end, { once = true })
cemu.on("transfer-complete", function()
    print("Running " .. py.name .. " in Python")
    keys.sequence("clr,delay:250,apps,delay:700,0")
    keys.sequence("delay:22000,yequ")
end, { once = true })
assert(py:send("ram"))
```

Try another odd value for `petals`. To see the image in memory, open a [Memory Visualizer](https://github.com/CE-Programming/CEmu/wiki/Memory-Visualizer) and enter `D44B00,320x210,565bpp,bgr`. This skips the 30 rows above the plot in this example.

## Automate a running instance

Run `CEmu --id Calculator --ipc-only --lua-script myscript.lua` to send a script to an existing instance. At startup, CEmu loads checked scripts in filename order, followed by any `--lua-script` arguments in command-line order.

See the [Lua API and event reference](https://github.com/CE-Programming/CEmu/blob/master/docs/lua-scripting.md) and [bundled examples](https://github.com/CE-Programming/CEmu/tree/master/scripts/examples). Good starting points are [monitoring transfers](https://github.com/CE-Programming/CEmu/blob/master/scripts/examples/transfer_monitor.lua), [creating a TI-BASIC program](https://github.com/CE-Programming/CEmu/blob/master/scripts/examples/create_program.lua), and [using a conditional breakpoint](https://github.com/CE-Programming/CEmu/blob/master/scripts/examples/conditional_breakpoint.lua).
