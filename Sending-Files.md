Open **Docks > Variables** to move files between your computer and the emulated calculator. For peripherals or a real calculator connected to your computer, see [USB Devices](https://github.com/CE-Programming/CEmu/wiki/USB-Devices).

## Send a program or variable

- Drag a supported file onto CEmu, or choose **File > Open** or **Send files to calc** in the Variables dock.
- To choose the destination yourself, drag the file onto the calculator screen. Drop it on the **left half for Archive** or the **right half for RAM**.
- For a rebuild, check the files in the recent transfers list and click **Resend selected** or press **Ctrl+X** (**⌘X** on macOS). Enable **Save transferred file paths on exit** to keep the list across sessions.

CEmu can extract supported files from CE bundles (`.b83` and `.b84`). The [Console](https://github.com/CE-Programming/CEmu/wiki/Console) shows transfer progress and errors.

## Send a list from the clipboard

Copy a comma-separated list such as `1,2.5,-3,4` and click **Send clipboard list to L₁** or press **Ctrl+Shift+L** (**⌘⇧L** on macOS). CEmu sends a real list to L₁ in RAM. Save the original L₁ first if you need to keep it.

## Inspect, edit, or launch a variable

1. Click **View Calculator Variables**. Use **Refresh** after changing variables on the calculator.
2. Right-click a program and choose **Launch program** to run it. **Set alias** gives a variable a descriptive name in CEmu while preserving its calculator name.
3. Double-click a supported variable to open the viewer. For TI-BASIC programs, try **Highlight**, **Wrap lines**, and **Reformat**. Ctrl-click (⌘-click on macOS) a `Goto` target to jump to its `Lbl`, then right-click and choose **Go back**.

For editable variables, **Save changes** sends the edited value back to the calculator. **Archived** controls its destination. Finish any active transfer and resume the debugger before saving. For breakpoints and variable watches, see [TI-BASIC debugging](https://github.com/CE-Programming/CEmu/wiki/TI-Basic-Debugging).

## Save variables to the computer

Check the boxes beside the variables you want to keep. **Save selected** writes individual files to a directory. **Save group** combines two or more checked variables into one `.8cg` file. For groups larger than 64 KiB, individual files have better compatibility with older tools.
