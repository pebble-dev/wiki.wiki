# JTAG, SWD and USART
Snowy board has test pins on the top edge of the board.
(Thanks to @Joshua)
```
Board edge \/   (xxx is a gap)
---------------------------
1 2 3 4 5 xxxxx 6 7 8 9
```
| |Function | Attributes|
|---|-------|------|
|1. |TDI    |PU 1.8|
|2. |?      |PU 1.8|
|3. |UART   |1.8V 230400 baud|
|4. |TCK    |PD gnd (SWCLK)|
|5. |?      |PD? gnd|
|   |xxxxx  | |
|6. |TMS    | PU 1.8 (SWDIO)
|7. |TDO    |flt .2V
|8. |TRSTn  |PU 1.8
|9. |SRSTn? |strong PU 1.8 (1.6v with 10k to 0; shorting to ground resets board)

top side of capacitor to the right of pin 5 is ground, bottom side of that
cap is 1.2v (Vdd_core); big capacitor directly below that, top side is 1.8V
(Vdd_io), bottom side is ground


***

## 6-pin header:

This header is situated below the screen flex connector

| | Pins | Pins | |
|---|-------|------|---|
|Vbat+   |5  |6    |4.48v?|
|Gnd     |3  |4    | |
|        |1  |2    | | 

## SWD Workflow
**It goes without saying that messing with the flash, internal or external is EXTREMELY dangerous.**
**Do not do this unless you know what you are doing with openocd and are willing to brick your device**

This requires arm gdb and openocd. It assumes familiarity with these tools and the openocd commands

You need to flash the resource pack to external flash, and the os to the internal flash

## Dumping the OS and flash

Before you begin, dump the existing flash memory

````
arm-none-eabi-gdb flashrd/fw.elf \
-ex 'target extended-remote localhost:3333' \
-ex 'monitor arm semihosting on' \
-ex 'monitor reset init' \
-ex 'monitor reset halt' \
-ex 'load' \
-ex 'break main.c:164' \
-ex 'c' \
-ex 'call hw_flash_init()' \
-ex 'call xflashrd("fw.qemu_spi.bin")'
````

## Flashing the OS
````
arm-none-eabi-gdb build/snowy/tintin_fw.elf \
-ex 'target extended-remote localhost:3333' \
-ex 'monitor arm semihosting on' \
-ex 'monitor reset init' \
-ex 'monitor reset halt' \
-ex 'monitor init' \
-ex 'monitor flash write_image erase build/snowy/tintin_fw.bin 0x8004000' 
````

## Flashing the resource pack to flash

(note at this time, the semihosting branch is not merged into master. Please check on #firmware on Discord)

````
arm-none-eabi-gdb build/snowy/tintin_fw.elf \
-ex 'target extended-remote localhost:3333' \
-ex 'monitor arm semihosting on' \
-ex 'monitor reset init' \
-ex 'monitor reset halt' \
-ex 'break hw_flash_init' \
-ex 'c' \
-ex 'finish' \
-ex 'print hw_flash_backdoor_load_respack()'
````

### Useful links
[nrf52 Asterix OpenOCD](https://github.com/pebble-dev/RebbleOS/blob/master/docs/nrf52_build.md#getting-started-on-asterix-family-devices)
