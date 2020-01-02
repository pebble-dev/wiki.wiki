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