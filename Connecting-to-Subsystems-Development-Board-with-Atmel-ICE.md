# JTAG
Pin1 (pink wire) lines up with the JTAG label on the board.

The other end of the JTAG connector must go into the SAM port on the Atmel ICE.

## Atmel Studio
To test whether you have connected correctly open up Device Programmer in Atmel Studio (Tools->Device Programmer or Ctrl+Shift+P).

![devboard_atmel_ice](https://user-images.githubusercontent.com/24203103/40890088-2b238a18-6736-11e8-8d36-f4d0806dcf10.PNG)

* Select the correct device (AT32UC3C2512C) and interface (JTAG).
* Click 'Apply'.
* In JTAG clock replace the default value with 2 MHz and click 'Set' at the bottom.
* Finally under JTAG ID click 'Read'. This should produce a hexadecimal ID and a voltage reading of 3.3V.



