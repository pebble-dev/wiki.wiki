# Mobile Application URI Bootstrap

## Notes
* When the Android or iOS mobile applications first load, they contact [https://boot.getpebble.com/api/config](https://boot.getpebble.com/api/config) to get a list of API endpoints.
* Sample request from Android: [https://boot.getpebble.com/api/config/android/v3/4?app_version=4.3](https://boot.getpebble.com/api/config/android/v3/4?app_version=4.3)
* The bootstrap URI is configurable by editing the Android resource file: `./smali/com/getpebble/android/config/a.smali`
* A default copy of the of the bootstrap response is stored here: `./assets/default_boot_config.json', but the online version takes precedence.
* This implies that all web API endpoints can be changed without modifying any Bytecode!**
