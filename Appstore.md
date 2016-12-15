# **NEW!** Host your own app appstore in the Pebble iOS app

* I wrote a boot proxy that leaves all Pebble endpoints in place except those for the App Store:

* On iOS the URI is: [https://santoku.adamfourney.com/boot-staging/ios/v3/1/1?app_version=4.3&store_uri=https%3A%2F%2Fsantoku.adamfourney.com](https://santoku.adamfourney.com/boot-staging/ios/v3/1/1?app_version=4.3&store_uri=https%3A%2F%2Fsantoku.adamfourney.com)

* You can customize the address of the storefront by changing the `store_uri` parameter (URI encoded)

* To install the custom boot, paste the above URL (or your own modified version) into the `Debug Settings` of the [secret settings menu](https://github.com/pebble-dev/wiki/wiki/Mobile-Application-URI-Bootstrap). 

* The source code of the proxy is available here [https://gist.github.com/afourney/82e6c6f28b67d1ef5a50d537b1b87ac6](https://gist.github.com/afourney/82e6c6f28b67d1ef5a50d537b1b87ac6)


# Additional Notes

* In the official store, it has been suggested that installing an app is done by calling `loadAppToDeviceAndLocker` in JavaScript. Custom stores should duplicate this.  (sirlantis: "_Try to look for loadAppToDeviceAndLocker in the JS which is called on installing an app._")

* While the Safari Web Inspector looks like it can be turned on in the secret settings menu, it appears to be disabled in production builds?


# Appstore Resources (and Backups!)

* [`appstore-api` `docs` endpoint (Route Documentation)](https://appstore-api.getpebble.com/docs)
* [`timeline-sync` `docs` endpoint (Route Documentation)](https://timeline-sync.getpebble.com/docs)
* [`cohorts` `docs` endpoint (Route Documentation)](https://cohorts.getpebble.com/docs)
* [`health-write-api` `docs` endpoint (Route Documentation)](http://health-write-api.getpebble.com/docs)
* [`pipeline-api` `docs` endpoint (Route Documentation)](http://pipeline-api.getpebble.com/docs)
* [`boot` `docs` endpoint (Route Documentation)](https://boot.getpebble.com/api/docs)
* [`lp` `docs` endpoint (Route Documentation)](https://lp.getpebble.com/docs)
* [@fletchto99's Pebble API documentation](https://gist.github.com/fletchto99/0be62d09c7b993fdd8ec)
* [@fletchto99/Pebble-Appstore-Stats](https://github.com/fletchto99/Pebble-Appstore-Stats)
* [@ardaozkal/PebbleArchive - Appstore apps](https://github.com/ardaozkal/PebbleArchive/tree/master/PebbleAppStore/apps)
* [@ardaozkal/PebbleArchive - Appstore Archival Code](https://github.com/ardaozkal/PebbleArchive/tree/master/PebbleAppStore/code)

## Rsync mirror backup
There is a public rsync mirror containing a fair amount of backups from above. As more content gets released, they will generally end up within the rsync backup. Running the following rsync command on a regular basis should allow for the creation of a secondary mirror. Feel free to add it to a cron to pull the latest data from the server on a regular basis. If anyone would like to share their rsync mirrors (that are pulling from the one listed below), it'd be great to have those mirrors listed as well in order to spread out the bandwidth usage a bit.

    /usr/bin/rsync --bwlimit=400 -rlptv --delete --delete-delay rsync://pebble.frostyfrog.net/pub/pebble/ pebble

# API info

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

## [Authentication](#Authentication)

Pebble uses an authentication URL for all apps. No apps store the username or password, just the authentication token and refresh token. The following url can be opened in a browser / webview, which will show the pebble login page:
```
https://auth-client.getpebble.com/en_US/?platform=ios&release_id=11&ap_version=3.11&mid=&pid=&platform=ios&redirect_url=pebble
```

After logging in, it redirects to:

```
pebble://login#access_token={access_token}&refresh_token={refresh_token}&expires_in=null&signed_eula=2015-05-01&signed_privacy_policy=2015-11-18
```

after login. A header "Authorization: Bearer {access_token}" is used on the other calls.

See [Example HTTP Requests](https://github.com/pebble-dev/wiki/wiki/Example-HTTP-Requests#Example-OAuth2-Exchange) for an example exchange.

*WARNING:*  Don't share your bearer token. It doesn't expire, and cannot be revoked. It remains unclear if changing your password also changes the bearer token. (verify)

## Account data
```
https://appstore-api.getpebble.com/v2/locker
```

Returns a list of locker apps, using the same format as the store applications.

```
GET https://appstore-api.getpebble.com/v2/locker/{guid}
```

Returns the app in the locker that matches the guid.


```
PUT https://appstore-api.getpebble.com/v2/locker/{guid}
```

Adds the app to the locker. The request body should be everything in the "application" key returned by the store API.

```
DELETE https://appstore-api.getpebble.com/v2/locker/{guid}
```

Removes the app from the locker. **Note**: This URL could theoretically change, you should send the DELETE request to the URL in "links" => "remove" returned by the locker API. 

## Timeline sync
The basic loop for the companion apps works the following way:

1. Set nextQueryUrl to `https://timeline-sync.getpebble.com/v1/sync`
2. Query nextQueryUrl, and store it in a variable `response`.
3. If `response["mustResync"]` is true, go to 1.
4. Parse all updates in the `response["updates"]` array
5. If `response["nextPageURL"]` exists and is a string, set `nextQueryUrl = response["nextPageURL"]` and go to 2.
6. set `nextQueryUrl = response["syncURL"]`
7. Wait a fixed amount of time (the official apps wait ~11 minutes)
8. Go to 2.

When sending a request, the Timeline API will return a JSON object that consists of a list of updates to the timeline. The timeline pin/notification format is described in the [Pebble documentation](https://developer.pebble.com/guides/pebble-timeline/timeline-public/).

The response will contain an array of updates, `response["updates"]`. Each update entry is an object consisting of two keys, `"type"` and `"data"`. `type` can be one of the following events: `timeline.topic.subscribe`, `timeline.topic.unsubscribe`, `timeline.pin.create`, `timeline.pin.delete`.

### `timeline.topic.subscribe`
Some app or service has subscribed the user to a new topic. As far as I know, the companion app does not need to do anything with this information. The update data consists of two elements, `"topicKey"` and `"subDate"`.

### `timeline.topic.unsubscribe`
This event occurs when the user gets unsubscribed from a topic. The update data consists of one element, `"topicKey"`. The companion app should remove all existing timeline pins with this topicKey from the watch timeline.

### `timeline.pin.create` and `timeline.pin.delete`
These two events insert and delete pins and reminders on the timeline. In both cases, the update data consists of a full timeline pin object, as described in the [Pebble documentation](https://developer.pebble.com/guides/pebble-timeline/timeline-public/).

When the event is a `delete` event, the pin should be deleted from the watch timeline. The `create` event can either add a new pin to the timeline, or update an existing pin. (When updating, the UUID will be the same as one of the previous UUIDs). The `"updateNotification"` will only be sent if `newItem.Updated > item.Updated`. The `createNotification` will only be sent if the UUID is new.

## Cohorts
Not sure what all the possible uses of this endpoint are, but one used by the official iOS app is to check for firmware updates. One example request is:

```
https://cohorts.getpebble.com/cohort?hardware=ev2_4&mobilePlatform=ios&mobileVersion=mv&mobileHardware=apple&pebbleAppVersion=3.11&select=fw
```

Which returns:

```
{
    "fw": {
        "3.x-migration": {
            "friendlyVersion": "v3.8-mig10",
            "notes": "Pebble 3.X Migration Firmware",
            "sha-256": "46b19b1b25bfc71f59229f6b4552652b75dbcece7ac47c9d2e66e279cce1c4ad",
            "timestamp": 1449968598,
            "url": "https://pebblefw.s3.amazonaws.com/pebble/ev2_4/release-v3.8/pbz/3.x-migration_ev2_4_v3.8-mig10.pbz"
        },
        "normal": {
            "friendlyVersion": "v3.12.3",
            "notes": "Fixed various timezone bugs for Classic-Series Pebble watches. Learn more at blog.getpebble.com.",
            "sha-256": "8b7badccf5085255f04bdef926a18a23f015c808f549252561ab607de1f4e3e6",
            "timestamp": 1479505803,
            "url": "https://pebblefw.s3.amazonaws.com/pebble/ev2_4/release-v3.8/pbz/Pebble-3.12.3-ev2_4.pbz"
        }
    }
}
```

The possible values for `select` are (possibly incomplete list): `fw`, `health-insights`, `lp`, `linked-services`, `pipeline-api`

An example `health-insights` response:

```
{
    "health-insights": {
        "url": "https://cohorts-production.s3.amazonaws.com/pebble-health/insights/v11/insights.pbhi",
        "version": 11
    }
}
```

For some reason, authentication is needed for this as well.

## Other URLs
```
https://apps.getpebble.com/en_US/manifest.appcache
```

Not sure what it does, but it's accessed by the app. Possibly to load fonts?

```
https://dev-portal.getpebble.com/api/users/{id}
```

Returns user account information, consisting of a list of appids in the locker, flagged & liked apps and some other info.

`id` can be set to `"me"` to get the user account info of the user identified by the authentication token.

```
https://pebble-onboarding-data.s3-us-west-2.amazonaws.com/production/{companion_platform}/{pebble_platform}.json
```

The initial apps installed on any new pebble.

* `companion_platform` can be `android` or `ios`.
* `pebble_platform` can be `aplite`, `basalt`, and possibly some other values. (`chalk` does not exist)

```
https://lp.getpebble.com/v1/languages?firmware=3.11.1&mobileVersion=3.11&hardware=ev2_4&mobilePlatform=ios&isoLocal=nl
```
Returns a list of available language packs for the hardware.

## Pebble Health
```
POST https://health-write-api.getpebble.com/v1/settings
```

Stores a JSON object containing information about the user (SI units):
```
{
    "age": 28,
    "weight": 60,
    "gender": "male",
    "height": 1.75
}
```

`gender` can be `male`, `female` and `other`.