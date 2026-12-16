Open **Debug > USB** to use the emulated calculator as a USB host. For ordinary `.8xp` transfers from your computer, use [Variables](https://github.com/CE-Programming/CEmu/wiki/Sending-Files) instead.

## Connect a physical device

1. Plug the device into the computer. If it does not appear in the USB dock, click **Refresh**.
2. Check the manufacturer, product, serial number, and vendor/product IDs (VID and PID). Click the button in the **Plug** column for the device you want.
3. Use the device from the calculator OS or a calculator program that supports it. Click the same button again to disconnect it.

Only one device can be connected at a time. **Refresh** rebuilds the physical device list and can disconnect the current device. If a device is missing, check that your OS allows libusb to access it and close other applications using it.

Examples tested with CEmu include the TI-Innovator Hub, TI-Bluetooth module, TI CBR 2 / Vernier Go! Motion sensor, and a USB keyboard. You can also connect a compatible calculator to send variables **from the emulated calculator to the physical one**. Put the physical calculator in receive mode and initiate the transfer on the emulated calculator.

## Use a disk image

Click **Virtual Flash Drive**, select an existing writable disk image, then click **Plug** on the new row. Calculator software that supports USB mass storage can now access the image. Writes go to the image file, so use a copy if you need the original. Disconnect the drive before opening the image in another tool.

## Control the connection from the command line

Use `--usb` with a hexadecimal `VID:PID` pair or a decimal `bus#address` selector. A bus and address let you distinguish devices with the same IDs. This example connects the device on bus 1 at address 5 to a running CEmu instance with the default ID.

```sh
CEmu --id Calculator --ipc-only --usb "1#5"
```

When finished, run `CEmu --id Calculator --ipc-only --usb disconnect`. See [Command Line Arguments](https://github.com/CE-Programming/CEmu/wiki/Command-Line-Arguments) for more options.
