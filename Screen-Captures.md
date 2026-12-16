## Save or copy the calculator display

Open **Docks > Capture** for **Save PNG** and **Copy PNG**. You can also use the **Capture** menu.

- Press **Ctrl+Shift+C** (**⌘⇧C** on macOS) to copy the display to the clipboard.
- Drag from the powered-on LCD to a folder or an application that accepts images.
- For a different view, drag an image from a [Memory Visualizer](https://github.com/CE-Programming/CEmu/wiki/Memory-Visualizer).

## Record an animated PNG

1. In the Capture dock, choose **Frame skip** before recording. Use a low value for smoother motion or increase it to capture fewer frames. **Optimize** enables extra compression when saving.
2. Click **Record** or choose **Capture > Start Recording Animated PNG**.
3. Perform the actions you want to show. Choose **Capture > Stop Recording and Save** and pick a `.png` filename.

**Ctrl+Shift+X** (**⌘⇧X** on macOS) starts and stops recording. Resume emulation and let file transfers finish before starting or stopping. If the file looks like a still image, open it in a browser with APNG support.

Recording requires [APNG support in libpng](https://github.com/CE-Programming/CEmu/wiki/Building-libpng-apng), included in the standard builds. Ordinary PNG screenshots work independently.

## Capture from a script

This command saves a screenshot from a running CEmu instance named `Calculator`.

```sh
CEmu --id Calculator --ipc-only --screenshot screen.png
```

The [command-line reference](https://github.com/CE-Programming/CEmu/wiki/Command-Line-Arguments) explains how to select a different instance.
