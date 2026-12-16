Run `CEmu --help` to see the options available in your build. In these examples, replace `CEmu` with the path to your executable if necessary. On macOS, the executable is inside `CEmu.app/Contents/MacOS/`.

## Examples

Start an instance with a distinct ID, then send commands to it from another terminal. Wait for the calculator home screen before sending keys.

```sh
CEmu --id Demo --rom my.rom
```

```sh
CEmu --id Demo --ipc-only --keys "clear,1,+,2,enter"
```

Wait until the result is visible, then save the screen.

```sh
CEmu --id Demo --ipc-only --screenshot result.png
```

With `--ipc-only`, a typo in the ID produces an error without starting another instance.

For scripted tests without a window, see the separate [cemu-headless protocol](https://github.com/CE-Programming/CEmu/blob/master/tests/autotester/headless_protocol.md).

## Run a test

Open **Debug > AutoTester** to load a [JSON test configuration](https://github.com/CE-Programming/CEmu/blob/master/tests/autotester/json_file_documentation.txt). Use **Browse** to choose a file, **(Re)Load** after editing it, and **Launch test** to run it. The **Get CRC** section can calculate an expected hash for a memory region. Choose a preset such as **All VRAM (LCD set in 16bpp)** or enter a start address and size, then click **Refresh**.

To repeat a test from the command line, run `CEmu --auto-test test.json --no-test-dialog`. See `--no-reset` below if the test needs an existing calculator state.

## Switches

    -s <file>, --send <file>

Sends the file to the emulator. By default CEmu resets the calculator before sending. Repeat the switch to send multiple files.

    -s <file 1> -s <file 2> -s <file n>

---

    -a <file>, --send-arch <file>

Behaves just like the `-s` switch, but forces files to be stored in the archive.

---

    -m <file>, --send-ram <file>

Behaves just like the `-s` switch, but forces files to be stored in RAM.

---

    -r <rom file>, --rom <rom file>

Loads the specified calculator ROM.

---

    -t <autotester file>, --auto-test <autotester file> [--no-test-dialog]

Runs an AutoTester configuration. By default CEmu resets the calculator first. Add `--no-test-dialog` to suppress the results dialog.

---

    --lua-script <script>

Runs a [Lua script](https://github.com/CE-Programming/CEmu/wiki/Lua-Scripting) after the emulator is initialized. This switch may be repeated to run multiple scripts and can also be sent to an existing CEmu process with `--id`.

---

    --arm-gdb-port <port>

Starts the [ARM GDB server](https://github.com/CE-Programming/CEmu/blob/master/docs/arm-gdb.md) on `127.0.0.1` at startup. The port must be between 1 and 65535. This option is available in builds with coprocessor debugging enabled. For a running instance, use **Debug > ARM GDB Server**.

---

    -g <settings file>, --settings <settings file>

Uses an external `ini` file to load the configured settings. This switch is ignored when sending commands to an existing CEmu process.

---

    --no-settings

Does not restore or save settings for this run.

---

    -i <image file>, --image <image file>

CEmu uses the supplied image file to begin emulation.

---

    -d <debug file>, --debug-info <debug file>

Imports the debugger settings file at startup.

---

    --speed <percentage>

Sets the emulation speed percentage. The value is clamped to the range 0 through 500. The command-line help recommends increments of 10.

---

    -u, --unthrottled

Sets CEmu to run at unthrottled speed after boot.

---

    -n, --no-state

Does not load the saved image state from disk.

---

    --reload-rom

Forces a ROM reload.

---

    --no-reset

Does not reset before sending files or starting an AutoTester run. This may cause emulated crashes if the calculator is not at the home screen.

---

    -c <id>, --id <id>

Routes commands to the instance named in the window title, or starts one with that ID. For example, `CEmu | Calculator` has the ID `Calculator`. Startup-only settings such as `--settings`, `--debug-info`, `--fullscreen`, and `--arm-gdb-port` are not forwarded.

---

    --ipc-only

Sends commands only to an existing CEmu process with the selected id. If that process is not running, CEmu reports an error instead of creating a new emulator instance. The default id is `Calculator` when `--id` is omitted.

---

    --screenshot <file>

Saves a PNG screenshot of the calculator display to the given path. This is an IPC-only command for an already-running process; it is normally used with `--id` and `--ipc-only`.

---

    --launch <prgm>

Types the calculator program name using the PRGM menu. Use uppercase letters, digits, and `@` for θ. Start from the calculator home screen.

---

    --keys <sequence>

Presses physical calculator keys from a comma-separated sequence.

Examples:

    --keys clear,clear,clear,1,2,3,+,4,5,6,enter
    --keys 2nd,mode,delay:250,enter
    --keys down:right,delay:100,up:right

The sequence parser is exact and case-sensitive. It does not trim spaces.

Supported sequence steps:

* `keyName` or `press:keyName`: press and release a key
* `delay:<ms>`: wait for the specified number of milliseconds
* `hold:keyName:<ms>`: hold a key for the specified number of milliseconds, then release it
* `down:keyName`: press and hold a key
* `up:keyName`: release a key

Accepted key names:

    graph, trace, zoom, window, wind, y=, yequ, 2nd, mode, del,
    on, sto, ln, log, ^2, sq, -1, inv, math, alpha,
    0, 1, 4, 7, comma, sin, apps, xton, xtn,
    dot, 2, 5, 8, lpar, cos, prgm, stat,
    (-), neg, 3, 6, 9, rpar, tan, vars,
    enter, +, add, -, sub, *, mul, /, div, ^, pow, clear, clr,
    down, left, right, up

The literal punctuation key names `,`, `.`, `(`, and `)` are also accepted, but `,` cannot be used directly in `--keys` because comma separates sequence steps. Use `comma` instead.

When used with `--id`, the key sequence is sent to the matching running CEmu process.

---

    --usb <selector|disconnect>

Connects a [physical USB device](https://github.com/CE-Programming/CEmu/wiki/USB-Devices) selected by `VID:PID` or `bus#address`. Pass `disconnect` to disconnect the current physical USB device. This can also be sent to an existing CEmu process with `--id`.

---

    --fullscreen <mode>

Selects the startup display mode. Use `0` for a normal window, `1` for the full application in fullscreen, or `2` for the calculator LCD in fullscreen. Other values are ignored.

---

    --reset

**Deletes CEmu's configuration directory** before startup. To run once with default settings while preserving your configuration, use `--no-settings`.

---

    -v, --version

Prints the CEmu version and Git revision, then exits.

---

    -?, -h, --help

Lists all available command line arguments, then exits. `-?` is available on Windows.

---

    --help-all

Includes the generic Qt options in the help output.
