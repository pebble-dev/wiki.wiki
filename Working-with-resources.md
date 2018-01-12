``` sh

# download and unzip the firmware to a directory (yes it's a zip file)
path/to/pebble-firmware-utils-master/unpackFirmware.py system_resources.pbpack
cd res
rm 001_*
cp ~/splash screen ./001_splash
../../../pebble-firmware-utils-master/calculateCrc.py 001_splash
    Checksum for 001_splash:
    Hex: 0x836EF6AB
    Dec: 2205087403

mv 001_splash 001_836EF6AB

/path/to/pebble-firmware-utils-master/packResources.sh -o modsys_res.pbpack res/*

# Copy the resource pack into snowy_spi.bin in RebbleOS
dd if=system_resources.pbpack of=/path/to/RebbleOS/Resources/snowy_spi.bin bs=1 seek=3670016 conv=notrunc

```