To install an application into RebbleOS emulator, you first need to install it in pebble emulator.

The below instructions assume Pebble Time "Snowy" and a working RebbleOS env. See Readme.md for more

`pebble install /path/to_your_favourite.pbw --emulator basalt`

Once this is completed and the app is installed, close the emulator. You may need to Ctrl-C out of the console.

Now all you need to do is copy the watches flash image from your SDK path to the Resources folder. 

In my case it is in:-

`cp ~/.pebble-sdk/4.3/basalt/qemu_spi_flash.bin Resources/snowy_spi.bin`

All being well, upon starting `snowy_qemu` you should have the application listed in the Watchfaces/Apps menus
