# Appstore Resources (and Backups!)

* [`appstore-api` `docs` endpoint (Route Documentation)](https://appstore-api.getpebble.com/docs)
* [`timeline-sync` `docs` endpoint (Route Documentation)](https://timeline-sync.getpebble.com/docs)
* [`cohorts` `docs` endpoint (Route Documentation)](https://cohorts.getpebble.com/docs)
* [@fletchto99's Pebble API documentation](https://gist.github.com/fletchto99/0be62d09c7b993fdd8ec)
* [@fletchto99/Pebble-Appstore-Stats](https://github.com/fletchto99/Pebble-Appstore-Stats)
* [@ardaozkal/PebbleArchive - Appstore apps](https://github.com/ardaozkal/PebbleArchive/tree/master/PebbleAppStore/apps)
* [@ardaozkal/PebbleArchive - Appstore Archival Code](https://github.com/ardaozkal/PebbleArchive/tree/master/PebbleAppStore/code)

# API info
## Authentication 
```
https://auth-client.getpebble.com/en_US/?platform=ios&release_id=11&ap_version=3.11&mid=&pid=&platform=ios&redirect_url=pebble
```

Redirects to

```
pebble://login#access_token={access_token}&refresh_token={refresh_token}&expires_in=null&signed_eula=2015-05-01&signed_privacy_policy=2015-11-18
```

after login. A header "Authorization: Bearer {access_token}" is used on the other calls.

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


# Cohorts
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