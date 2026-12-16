CEmu emulates the TI-84 Plus CE and TI-83 Premium CE families, including Python Edition models. It also supports TI-82 Advanced Edition Python ROMs.

## Download

Choose the [latest stable release](https://github.com/CE-Programming/CEmu/releases/latest) for your operating system and processor. The [nightly builds](https://github.com/CE-Programming/CEmu/releases/tag/nightly) follow `master`. This wiki covers CEmu 3.0, so some features may be missing in older releases.

## Running

You need a ROM image from your own calculator. On first launch, choose one of the two options in **CEmu Setup**.

- **Browse my computer for a ROM image** opens an existing `.rom` file.
- **Create a ROM image from your calculator** starts the dump wizard. Click **Save Program**, transfer the dumper to the calculator, and follow the instructions for your OS version. Copy the `ROMData` variables back to your computer, drop the segments into the wizard, and choose where to save the ROM.

You can reopen the wizard from **Calculator > Rom setup wizard**. For the Python App and ARM coprocessor, see [Python Edition](https://github.com/CE-Programming/CEmu/wiki/Python-Edition).

## Arrange the window

Use **Docks** for everyday tools such as the keypad, variables, and screen capture. **Debug** contains the debuggers and hardware views.

1. Check **Docks > Enable UI edit mode**.
2. Drag a dock by its title bar. Drop it beside another dock to split the space, or on top to group them as tabs.
3. Turn off edit mode to lock the layout. Use **File > Export > Window configuration** to save it and **File > Import > Window configuration** to switch back later.

If a dock goes missing, reopen it from its menu. **Extras > Reset GUI docks** restores the default layout.

## Try it out

- Click the keypad or [use your computer keyboard](https://github.com/CE-Programming/CEmu/wiki/Keybindings).
- [Transfer a program](https://github.com/CE-Programming/CEmu/wiki/Sending-Files) and launch it from the Variables dock.
- [Take a screenshot or record an animation](https://github.com/CE-Programming/CEmu/wiki/Screen-Captures).
- Explore [Neat Features](https://github.com/CE-Programming/CEmu/wiki/Neat-Features) for shortcuts and debugging tips.
