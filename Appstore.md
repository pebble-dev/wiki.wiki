# **NEW!** Host your own app appstore in the Pebble iOS app

* [Video Demo](https://www.youtube.com/watch?v=Qe-Q9wDhvUI)  (sorry for the low quality)

* I wrote a boot proxy that leaves all Pebble endpoints in place except those for the App Store:

* On iOS the URI is: [https://santoku.adamfourney.com/boot-staging/ios/v3/1/1?app_version=4.3&store_uri=https%3A%2F%2Fsantoku.adamfourney.com](https://santoku.adamfourney.com/boot-staging/ios/v3/1/1?app_version=4.3&store_uri=https%3A%2F%2Fsantoku.adamfourney.com)

* You can customize the address of the storefront by changing the `store_uri` parameter (URI encoded)

* To install the custom boot, paste the above URL (or your own modified version) into the `Debug Settings` of the [secret settings menu](https://github.com/pebble-dev/wiki/wiki/Mobile-Application-URI-Bootstrap). 

* The source code of the proxy is available here [https://gist.github.com/afourney/82e6c6f28b67d1ef5a50d537b1b87ac6](https://gist.github.com/afourney/82e6c6f28b67d1ef5a50d537b1b87ac6)


# Additional Notes

* See notes on [[Reverse Engineering the Official App Store]] for info on how to install apps from a webpage within the App Store Web View.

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

When sending a request, the Timeline API will return a JSON object that consists of a list of updates to the timeline. The timeline pin/notification format is described in the [Pebble documentation](https://developer.rebble.io/developer.pebble.com/guides/pebble-timeline/timeline-public/index.html).

The response will contain an array of updates, `response["updates"]`. Each update entry is an object consisting of two keys, `"type"` and `"data"`. `type` can be one of the following events: `timeline.topic.subscribe`, `timeline.topic.unsubscribe`, `timeline.pin.create`, `timeline.pin.delete`.

### `timeline.topic.subscribe`
Some app or service has subscribed the user to a new topic. As far as I know, the companion app does not need to do anything with this information. The update data consists of two elements, `"topicKey"` and `"subDate"`.

### `timeline.topic.unsubscribe`
This event occurs when the user gets unsubscribed from a topic. The update data consists of one element, `"topicKey"`. The companion app should remove all existing timeline pins with this topicKey from the watch timeline.

### `timeline.pin.create` and `timeline.pin.delete`
These two events insert and delete pins and reminders on the timeline. In both cases, the update data consists of a full timeline pin object, as described in the [Pebble documentation](https://developer.rebble.io/developer.pebble.com/guides/pebble-timeline/timeline-public/index.html).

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
