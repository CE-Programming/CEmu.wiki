This page describes the various debugging options available from the `Debug Settings` dock.

### _Automatically save and restore debug state_
When debugging this option saves the addresses of the breakpoints, watchpoints, port monitor, equates, and other user debug information and will automatically load it again when CEmu is restarted. This allows you to not have to enter the same data every time you run CEmu.

### _Show Data column_
This checkbox toggles the display of the data column in the disassembly view.

### _Enable software commands_
Use this option in order to enable the execution of various [software commands](https://github.com/CE-Programming/CEmu/wiki/Software-Commands). This option is enabled by default.

### _Open debugger on reset or nmi_
When the calculator resets due to a write to flash or an invalid command, this option will allow you to see where the reset occurred. You can then trace back to see why the reset is happening in order to better debug your program.

### _Opcode / Operand space_
This option adds a space between the operand and the opcode in the disassembly view.

### _Ignore DMA cycles in cycle counter_
Because the calculator uses Direct Memory Access (DMA) in order to move data to the LCD and USB, this results in cycle stealing from the actual CPU. If you do not wish to have these cycle steals interfere with your calculations, simply enable this checkbox.

### _Emulate Pre-Revision I_
Pre-Revision I simply makes interrupt mode 2 (IM 2) function and behave as it should. Currently, all models after hardware revision I treat IM 2 as IM 0. If you find this annoying, feel free to [send an email to TI](mailto:ti-cares@ti.com).

### _Text Size_
This controls the size of text across the different debugging features.