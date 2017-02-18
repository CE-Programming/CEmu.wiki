# Command Line Arguments

To run CEmu from the command line, use the name of the CEmu program followed by the various switches. Some switches require an additional argument; see below for the various types of available switches.

> __`CEmu [SWITCHES]`__

# Switches

> __`-s [FILE]` | `--send [FILE]`__

> Sends _FILE_ to the emulator. This may force a calculator reset. To specify multiple files, simply add a switch before the argument, i.e:

> `-s [FILE1] -s [FILE2] -s [FILEN]`

***

> __`-a [FILE]`__ | __`--send-arch [FILE]`__

> Behaves just like the _-s_ switch, but forces files to be stored in the archive.

***

> __`-m [FILE]`__ | __`--send-ram [FILE]`__

> Behaves just like the _-s_ switch, but forces files to be stored in RAM.

***

> __`-r [ROMFILE]`__ | __`--rom [ROMFILE]`__

> Forces CEmu to load _ROMFILE_ rather than the configured ROM image.

***

> __`-t [AUTOTESTFILE]`__ | __`--auto-test [AUTOTESTFILE]`__

> CEmu forces a calculator reset and runs _AUTOTESTFILE_ using the AutoTester.

> __`--no-test-dialog`__

> Suppresses the output of the test statistics from the AutoTester

***

> __`-g [FILE]`__ | __`--settings [FILE]`__

> Uses `FILE` to load the configured settings. This is stored inside an _ini_ configuration file.

***

> __`-i [IMAGE]`__ | __`--image [IMAGE]`__

> CEmu uses the image file _IMAGE_ to begin emulation

***

> __`-d [FILE]`__ | __`--debug-info [FILE]`__

> Imports the debugging information from _FILE_ and places it in the CEmu debugger

***

> __`-u`__ | __`--unthrottled`__

> Sets CEmu to run at unthrottled speed after boot

***

> __`-n`__ | __`--no-state`__

> Do not load the saved image state from the settings

***

> __`--reload-rom`__

> Force a rom reload

***

> __`--no-reset`__

> Do not reset when sending files (Might cause emulated crashes if not at homescreen)

***

> __`--id [STRING]`__

> Command line arguments are routed to the `STRING` id. This allows you to send commands directly to a current CEmu process. The id is specified in the title of the window; i.e. `CEmu | STRING`.

***
