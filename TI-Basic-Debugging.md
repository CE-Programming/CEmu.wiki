Use **Debug > TI-Basic Debug** to follow a TI-BASIC program as the calculator OS executes it. To read or edit a program without running it, double-click it in [Variables](https://github.com/CE-Programming/CEmu/wiki/Sending-Files).

## Stop on a line

1. Check **Enable TI-Basic Debugging** in the dock. Turn on **Show Live Execution** to follow the current line as the program runs.
2. Launch your program on the calculator. For a first test, choose one with a loop or a `Pause` so you have time to inspect it. Use **Stop** to pause emulation if needed.
3. In **Program Debug**, click beside an executable line in the line-number margin, or right-click the line and choose **Add source breakpoint**. Click the marker again to remove it.
4. Click **Run**. When the line is reached, use **Step** to follow execution or **Step Next** to target the next source line. A branch can skip that line. For a one-time stop while paused, right-click a line in the current program and choose **Run Until**.

**Show Fetches** switches from lines to individual token fetches. **Highlight Source** controls highlighting, and **Show Temp Parser** exposes the temporary parser view.

## Find the statement that changes a variable

Open **Docks > Variables**, click **View Calculator Variables**, and right-click a variable. Use **Set alias** to give it a descriptive name, then enable **Break on BASIC value change**. Keep TI-BASIC debugging enabled and run the program.

CEmu checks watched values as the BASIC parser advances. **Debug Trigger** names the changed variables when execution stops. **Show Live Execution** can stay off while you use watches. To catch individual memory reads or writes, use an [eZ80 watchpoint](https://github.com/CE-Programming/CEmu/wiki/Basic-Debugging-Features) instead.

## Follow labels

In the variable viewer, Ctrl-click (⌘-click on macOS) a `Goto A` to jump to `Lbl A`. The context menu also offers **Go to label** and **Go back**. This changes where you are reading, without moving the calculator's program counter.
