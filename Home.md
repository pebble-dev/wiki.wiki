# Development & Reference

* [Pebble Build Tools](https://developer.rebble.io/developer.pebble.com/build/index.html)
* [Pebble Color Picker Tool](https://developer.rebble.io/developer.pebble.com/guides/tools-and-resources/color-picker/index.html)
* [Pebble System Fonts](https://developer.rebble.io/developer.pebble.com/blog/2013/07/24/Using-Pebble-System-Fonts/index.html) and [`#define`s](https://gist.github.com/jneubrand/699995a2196a76ab80cf5eea80625f50)
* [List of Pebble Fonts (jneubrand)](https://jneubrand.github.io/pebble-font-list/)
* [Mockup tool (NiVZ78)](https://github.com/NiVZ78/Mockup)
* [Pebble Appstore Dev Settings](https://apps.getpebble.com/en_US/dev-settings?dev_settings=true) (unavailable)
* [Sublime Text Package (James Brooks)](https://packagecontrol.io/packages/Pebble)
* [Atom Packages (jneubrand)](https://jneubrand.github.io/pb-package-list/)
* [How to Develop for Pebble on Windows 10 using WSL](https://gist.github.com/thomasstoeckert/98567adaca27de20d4487d989a4ac5b0)
* [Preparing a new app for the Rebble App Store](https://github.com/pebble-dev/wiki/wiki/Preparing-a-new-app-for-the-Rebble-App-Store)
* [Installing an App in RebbleOS](https://github.com/pebble-dev/wiki/wiki/Install-App-Watchface-in-RebbleOS-emulator)
# Miscellaneous Tools

* [GPath.svg](https://github.com/ardnejar/GPath.svg)
* [svg2pdc](https://github.com/pebble-examples/cards-example/blob/master/tools/svg2pdc.py)
* [pdc.js](https://jneubrand.github.io/pdc-js/)

# Testing

* [App Message Bridge for Android](https://github.com/finebyte/AppMsgBridge)

# Hardware
* [Comparison of Pebble Watch Hardware (PebbleA2)](https://github.com/PebbleA2/wiki/wiki/Watch-Comparison)
* [RePhone Smartstrap Wiki (ishotjr)](https://github.com/ishotjr/rephone-smartstrap/wiki)
* [Pebble Rocks Boulder smartstrap projects](https://www.hackster.io/hackathons/pebble-rocks-boulder/a-pebble-hackathon/projects)
* [DIY Pebble hardware fixes](https://rebble.io/2019/07/29/the-shiny-rebble-future.html#pebble-life-support-you-can-save-your-pebble-now)

# Resources

* Official PDC files: [Weather (MIT)](https://github.com/pebble-examples/cards-example/tree/master/resources); [Animations (MIT)](https://github.com/pebble-examples/pdc-sequence/tree/master/resources); [Alarm Clock (MIT)](https://github.com/pebble-examples/pdc-image/tree/master/resources/commands); [Icons (WARNING: UNLICENSED.)](http://developer.rebble.io/developer.pebble.com/tutorials/advanced/vector-animations/index.html#pdc-icons)

# Style Guide

* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)  
* [Pebble's modifications](https://pebbledev.slack.com/archives/pebble/p1466223137001497)
	* 100 character lines
	* Two space indents
	* Braces go on the same line as their associated statement
	* Spaces before parentheses except for function calls (e.g. `if (foo)` but `malloc(4)`)
	* Static variables are prefixed `s_`, static functions are prefixed `prv_`
	* Break all the formatting rules if it makes your code more legible