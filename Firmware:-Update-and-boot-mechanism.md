Needs cleanup and more information!

On a forceful reboot (boot bits in RTC backup registers indicate non-clean boot), the bootloader overwrites PRF with a version from the SPI Flash ("0xfe50450x, for some x I forget.").
If it can't find a valid PRF image, it will display the "sadwatch" screen.