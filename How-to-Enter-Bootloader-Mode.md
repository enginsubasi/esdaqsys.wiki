In bootloader mode, CPU LED starts to fast blinking.

There are two ways.

### Default

* When running your esdaq, you send AT+BFCLR command.
* Get OK response.
* Send AT+RST command.
* Get OK response.
* NOW it must be in the bootloader mode. You can connect with bootloader application.
Note: You can use bootloader program to trig bootloader mode.

### Forced
If you encountered any problem, you can try hardware bootloader mode trigger action.

* Power off esdaq.
* Connect VCC and Tx pins which in the UART header.
* Power on esdaq. Plug to USB.
* NOW it must be in the bootloader mode. You can connect with bootloader application.

![](https://github.com/enginsubasi/esdaqsys/blob/master/img/esdaq3d.PNG)