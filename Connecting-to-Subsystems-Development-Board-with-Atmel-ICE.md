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

# Programming the board
The methods described above will allow code to be run while the Atmel ICE is connected but will not save code on the board after it restarts.

To save code on the board's flash memory open Tools->Device Programmer or Ctrl+Shift+P. Make sure the board is connected like in the instructions above. Then select Memories and under Flash open the file browser and find the .hex file output from your Atmel Studio project build. Make sure erase before programming and verify flash after programming are selected. Click program and it should say Programming Flash...OK and Verifying Flash...OK.



