The bootloader has a bunch of ways to talk to it, and a bunch of ways it talks to you.  The following is from analysis of the Tintin first stage bootloader, from qemu.

# Tintin

## Bootloader to firmware communication

A bunch of state is stored in the RTC's backup registers.  Backup register 0 contains "boot bits", which is set of flags or'ed together:

* 0x001: set in extremely early boot path (before turning on osc)
* 0x002: FWUPD_PENDING
* 0x004: FWUPD_INPROGRESS
* 0x008: STRIKE_1
* 0x010: STRIKE_2
* 0x020: PRF_STRIKE_1
* 0x040: PRF_STRIKE_2
* 0x080: FORCE_SAD_WATCH
* 0x100: checked in very early boot path ('enter standby?')
* 0x200: SOFTWARE_FAILURE (also set during failure to load recovery firmware)
* 0x800: ? (seen in late boot path)
* 0x1000: ? (seen in late boot path)
* 0x2000: ? (seen in late boot path)
* 0x4000: BOOT_GOOD
* 0x8000: FWUPD_COMPLETE ?
* 0x20000: FORCE_PRF

Backup register 1 is a "stuck button register" (don't touch it), and backup register 2 is the bootloader version.

## Sad watch codes

Here's a list of sad-watch codes I've found in the bootloader:

* 0xFE504501: stuck button (more than 4 boots with button pressed)
* 0xFE504502: SPI flash failure
* 0xFE504503: sad-watch forced by boot bits (including PRF boot failure)
* 0xFE504504: reset loop (seen in late-boot code)
* 0xFE504511: LSE oscillator failure

