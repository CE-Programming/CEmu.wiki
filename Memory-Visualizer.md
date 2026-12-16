A Memory Visualizer draws calculator memory as pixels. Use it to compare a back buffer with the visible LCD, inspect a sprite, or check a palette while a program runs. It reads memory directly, so you can examine an image before it passes through the LCD controller and panel.

## Compare two buffers

1. Enable **Docks > Enable UI edit mode** and choose **Debug > Add memory visualizer** twice.
2. Click **Preset Configurations** (the LCD icon) and choose **8bpp Buffer 1** in one view and **8bpp Buffer 2** in the other.
3. Run a program that uses two 320×240 indexed buffers. Watch which buffer changes while the screen displays the other one.
4. Right-click a pixel to see its source coordinates and choose **Copy Address**. Paste the address into **Goto** in the Memory dock to inspect the bytes.

Other presets include **Current LCD State** and **Palette View**. Drag an image out of a visualizer to save a PNG, including any rotation or reflection.

## Enter a configuration

Use **Change Configuration** to set the base address, dimensions, format, scale, and refresh rate. You can also paste a comma-separated configuration into the text field and press Enter or click **Apply changes**.

| Configuration | View |
| --- | --- |
| `D40000,320x240,8bpp,bgr` | First indexed buffer |
| `D52C00,320x240,8bpp,bgr` | Second indexed buffer |
| `D40000,320x240,565bpp,bgr` | Full 16-bit framebuffer in 5:6:5 format |
| `E30200,32x8,1555bpp,bgr,1100%` | Enlarged 256-entry LCD palette |
| `D40000,16x16,8bpp,bgr,800%,grid,10fps` | A magnified 16×16 block of contiguous bytes |

Use six hexadecimal digits for the base address. Width determines the number of pixels per row. To skip complete rows of a 320-pixel-wide, 16-bit framebuffer, add 640 bytes per row to the base address. For example, `D44B00,320x210,565bpp,bgr` skips the top 30 rows of the [Python plot](https://github.com/CE-Programming/CEmu/wiki/Lua-Scripting#draw-the-rose-from-the-readme).

## Adjust the image

- **Color and order** — `bgr` swaps red and blue. `bebo` and `bepo` select the LCD controller's byte and pixel ordering modes.
- **Orientation** — Add `rotate90`, `rotate180`, `rotate270`, `fliph`, `flipv`, `transpose`, or `transverse`. The visualizer applies transforms in the listed order. In the dialog, use **Move up** and **Move down** to change the order.
- **Pixel inspection** — Scale up with a percentage and add `grid`. Right-clicking a transformed image still gives the original pixel's coordinates and address.

For panel timing and gamma curves, use **Debug > LCD Controller & Driver**. See [Neat Features](https://github.com/CE-Programming/CEmu/wiki/Neat-Features) for a quick experiment.
