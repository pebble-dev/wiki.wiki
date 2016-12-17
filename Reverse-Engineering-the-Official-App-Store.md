**NOTE:** The URIs mentioned below are assigned by a [URI bootsrapping process](https://github.com/pebble-dev/wiki/wiki/Mobile-Application-URI-Bootstrap), and are user configurable (by changing one entry in a resource file), making a 3rd party app store a real possibility.

## Notable endpoints for the store

	"appstore/watchapps": "https://apps.getpebble.com/en_US/watchapps?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/watchfaces": "https://apps.getpebble.com/en_US/watchfaces?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/developer_apps": "https://apps.getpebble.com/en_US/developer/$$id$$?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/application": "https://apps.getpebble.com/en_US/application/$$id$$?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/application_changelog": "https://apps.getpebble.com/en_US/changelog/$$id$$?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/application_share": "https://apps.getpebble.com/applications/$$id$$",
	"appstore/search": "https://apps.getpebble.com/en_US/search?platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
	"appstore/search/query": "https://apps.getpebble.com/en_US/search/$$search_type$$?native=true&query=$$query$$&platform=android&release_id=4&app_version=4.3&pebble_color=$$pebble_color$$&hardware=$$hardware$$&uid=$$user_id$$&mid=$$phone_id$$&pid=$$pebble_id$$&$$extras$$",
		
## Example Watchfaces Request

Here is an example of a request for the watchfaces storefront. Note that it is heavily cached by the mobile app. You likely won't see it in a traffic sniff unless you reinstall the Pebble app:

[https://apps.getpebble.com/en_US/watchfaces?platform=ios&release_id=207&app_version=4.3.1&pebble_color=11&hardware=basalt&jsv=28&uid=REDACTED&pid=REDACTED&$$extras$$](https://apps.getpebble.com/en_US/watchfaces?platform=ios&release_id=207&app_version=4.3.1&pebble_color=11&hardware=basalt&jsv=28&uid=REDACTED&pid=REDACTED&$$extras$$)

This request is for a white Pebble Time. 

The *color* is as defined in `pebble.h' in the C SDK. The color changes the app preview when viewing individual watchfaces.  Note that the preview watch is always white, but the device type is determined from the color id as follows:

    WATCH_INFO_COLOR_UNKNOWN = 0, //!< Unknown color
    WATCH_INFO_COLOR_BLACK = 1, //!< Black
    WATCH_INFO_COLOR_WHITE = 2, //!< White
    WATCH_INFO_COLOR_RED = 3, //!< Red
    WATCH_INFO_COLOR_ORANGE = 4, //!< Orange
    WATCH_INFO_COLOR_GRAY = 5, //!< Gray

    WATCH_INFO_COLOR_STAINLESS_STEEL = 6, //!< Stainless Steel
    WATCH_INFO_COLOR_MATTE_BLACK = 7, //!< Matte Black

    WATCH_INFO_COLOR_BLUE = 8, //!< Blue
    WATCH_INFO_COLOR_GREEN = 9, //!< Green
    WATCH_INFO_COLOR_PINK = 10, //!< Pink

    WATCH_INFO_COLOR_TIME_WHITE = 11, //!< Time White
    WATCH_INFO_COLOR_TIME_BLACK = 12, //!< Time Black
    WATCH_INFO_COLOR_TIME_RED = 13, //!< Time Red

    WATCH_INFO_COLOR_TIME_STEEL_SILVER = 14, //!< Time Steel Silver
    WATCH_INFO_COLOR_TIME_STEEL_BLACK = 15, //!< Time Steel Black
    WATCH_INFO_COLOR_TIME_STEEL_GOLD = 16, //!< Time Steel Gold

    WATCH_INFO_COLOR_TIME_ROUND_SILVER_14 = 17, //!< Time Round 14mm lug size, Silver
    WATCH_INFO_COLOR_TIME_ROUND_BLACK_14 = 18, //!< Time Round 14mm lug size, Black
    WATCH_INFO_COLOR_TIME_ROUND_SILVER_20 = 19, //!< Time Round 20mm lug size, Silver
    WATCH_INFO_COLOR_TIME_ROUND_BLACK_20 = 20, //!< Time Round 20mm lug size, Black
    WATCH_INFO_COLOR_TIME_ROUND_ROSE_GOLD_14 = 21, //!< Time Round 14mm lug size, Rose Gold

    WATCH_INFO_COLOR_PEBBLE_2_HR_BLACK = 25, //!< Pebble 2 HR, Black / Charcoal
    WATCH_INFO_COLOR_PEBBLE_2_HR_LIME = 27, //!< Pebble 2 HR, Charcoal / Sorbet Green
    WATCH_INFO_COLOR_PEBBLE_2_HR_FLAME = 28, //!< Pebble 2 HR, Charcoal / Red
    WATCH_INFO_COLOR_PEBBLE_2_HR_WHITE = 29, //!< Pebble 2 HR, White / Gray
    WATCH_INFO_COLOR_PEBBLE_2_HR_AQUA = 30, //!< Pebble 2 HR, White / Turquoise

    WATCH_INFO_COLOR_PEBBLE_2_SE_BLACK = 24, //!< Pebble 2 SE, Black / Charcoal
    WATCH_INFO_COLOR_PEBBLE_2_SE_WHITE = 26, //!< Pebble 2 SE, White / Gray

    WATCH_INFO_COLOR_PEBBLE_TIME_2_BLACK = 31, //!< Pebble Time 2, Black
    WATCH_INFO_COLOR_PEBBLE_TIME_2_SILVER = 32, //!< Pebble Time 2, Silver
    WATCH_INFO_COLOR_PEBBLE_TIME_2_GOLD = 33, //!< Pebble Time 2, Gold

The *hardware* are the usual suspects: 

* aplite
* basalt
* chalk 
* diorite 
* emery

I'm not sure what *jsv* is (javascript version?)

*uid* is the user identifier

*pid* is the Pebble serial number (printed on the back of the device)

## Protocol URIs

The HTML loaded within the mobile app can also calls various protocol URIs to get the native application to take certain actions. For example, Javascript calls:

```
pebble-method-call-js-frame://?method=setNavBarTitle&args=%7B"methodName"%3A"setNavBarTitle"%2C"callbackId"%3A-1%2C"data"%3A%7B"title"%3A"Watchfaces"%7D%7D
```

The args is just a URI encoded JSON object:

    {
	    "methodName": "setNavBarTitle",
	    "callbackId": -1,
	    "data": {
	        	"title": "Watchfaces"
	    }
    }

This appears to be a generic IPC protocol used in a number of locations.