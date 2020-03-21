# Hardware & Firmware Resources (and Backups!)

* [@ardaozkal/PebbleArchive - Firmware](https://github.com/ardaozkal/PebbleArchive/tree/master/Firmware)
* [@ardaozkal/PebbleArchive - PebbleDev.org](https://github.com/ardaozkal/PebbleArchive/tree/master/SiteDumps/www.pebbledev.org)
* [Public pebble Repo backups](https://github.com/Pebble-Backup)
* [PebbleDev.org - Firmware Updates](http://www.pebbledev.org/wiki/Firmware_Updates/)
* [@xndcn/pebble-firmware-utils](https://github.com/xndcn/pebble-firmware-utils)
* [@Hexxeh/libpebble](https://github.com/Hexxeh/libpebble)

# Firmware hacking and ground up replacement
* [@ginge/FreeRTOS-Pebble](https://github.com/ginge/FreeRTOS-pebble)
* [@joshua/ufw](https://github.com/pebble-dev/ufw/)

## Subpages on this wiki

* [Firmware: Flashing from a computer](https://github.com/pebble-dev/wiki/wiki/Firmware:-Flashing-from-a-computer)
* [Firmware: Communicating with the bootloader](https://github.com/pebble-dev/wiki/wiki/Firmware:-Communicating-with-the-bootloader)

## Example firmware enumeration JSON

e.g. [http://pebblefw.s3.amazonaws.com/pebble/spalding/release-v3.8/latest.json](http://pebblefw.s3.amazonaws.com/pebble/spalding/release-v3.8/latest.json)  
```json
{
	"normal": {
		"url": "https://pebblefw.s3.amazonaws.com/pebble/spalding/release-v3.8/pbz/Pebble-4.3-spalding.pbz",
		"timestamp": 1479829116,
		"notes": "Bugs? Squashed a bunch. Stability improvements for all watches? Of course. See heart rate zones with compatible 2-Series watches. Unlock Kickstart, a brand new watchface. Update your watch and phone app to 4.3 and learn more at blog.getpebble.com.",
		"friendlyVersion": "v4.3",
		"sha-256": "9987fdb3336be15ff795ab8c2a15e7baa7cd4fca18bb86c4ec5b62e3529672f8"
	}
}
```

[http://pebblefw.s3.amazonaws.com/pebble/bigboard/release/latest.json](http://pebblefw.s3.amazonaws.com/pebble/bigboard/release/latest.json)  
```json
{
	"recovery": {
		"url": "https://pebblefw.s3.amazonaws.com/pebble/bigboard/release/pbz/recovery_bigboard_v1.4.pbz",
		"timestamp": 1354827516,
		"notes": "Bigboard Recovery Firmware",
		"friendlyVersion": "v1.4",
		"sha-256": "61f59c29b7e1c72c2e4de6848affb56ddd1f4c79512bfb9325aa99a650105d19"
	},
	"normal": {
		"url": "https://pebblefw.s3.amazonaws.com/pebble/bigboard/release/pbz/normal_bigboard_v1.9.1.pbz",
		"timestamp": 1364322574,
		"notes": "In 'n Out for Bigboards",
		"friendlyVersion": "v1.9.1",
		"sha-256": "9702a3852a41dcad9a6e8dcd828c4062cdc1da649c6ad882531d63baf06e1503"
	}
}
```

# Blog Posts

* [FreeRTOS™ Code Revisions from Pebble](https://developer.rebble.io/developer.pebble.com/blog/2014/05/23/FreeRTOS-Modifications-From-Pebble/index.html)
* [FreeRTOS™ Code Revisions - Background Worker Edition](https://developer.rebble.io/developer.pebble.com/blog/2014/10/10/FreeRTOS-Modifications-From-Pebble-v2/index.html)
* [Pebble Emulator 1/2 - QEMU for Pebble](https://developer.rebble.io/developer.pebble.com/blog/2015/01/30/Development-Of-The-Pebble-Emulator/index.html)
* [Pebble Emulator 2/2 - JavaScript and CloudPebble](https://developer.rebble.io/developer.pebble.com/blog/2015/01/30/Pebble-Emulator-JavaScript-Simulation/index.html)
