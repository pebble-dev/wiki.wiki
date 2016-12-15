## [Example OAuth2 Exchange](#Example-OAuth2-Exchange)

### Request (step 1)
	GET https://auth-client.getpebble.com/en_US/?platform=ios&release_id=207&ap_version=4.3.1&mid=$$phone_id$$&pid=$$pebble_id$$&platform=ios&redirect_uri=pebble%3A%2F%2Flogin HTTP/1.1
	Host: auth-client.getpebble.com
	Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
	Cookie: access_token=
	User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 10_1_1 like Mac OS X) AppleWebKit/602.2.14 (KHTML, like Gecko) Mobile/14B100
	Accept-Language: en-us
	Accept-Encoding: gzip, deflate
	Connection: keep-alive


### Response (step 1)
	HTTP/1.1 200 OK
	Accept-Ranges: bytes
	Content-Type: text/html
	Date: Wed, 14 Dec 2016 06:35:01 GMT
	ETag: "5819d8f0-4d37"
	Last-Modified: Wed, 02 Nov 2016 12:15:44 GMT
	Server: nginx
	Strict-Transport-Security: max-age=31536000; includeSubDomains
	X-Frame-Options: DENY
	Content-Length: 69621
	Connection: keep-alive

	<!doctype html>
	<html class="en_US">
	    ... HTML for the Login Page ...
	</html>

### Request (step 2)
	POST https://auth-client.getpebble.com/oauth/token HTTP/1.1
	Host: auth-client.getpebble.com
	X-Analytics-PID: $$pebble_id$$
	Accept: */*
	Accept-Language: en-us
	Accept-Encoding: gzip, deflate
	Content-Type: application/json
	X-Analytics-MID: $$phone_id$$
	Origin: https://auth-client.getpebble.com
	X-Analytics-Platform: ios
	User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 10_1_1 like Mac OS X) AppleWebKit/602.2.14 (KHTML, like Gecko) Mobile/14B100
	Referer: https://auth-client.getpebble.com/en_US/?platform=ios&release_id=207&ap_version=4.3.1&mid=$$phone_id$$&pid=$$pebble_id$$&platform=ios&redirect_uri=pebble%3A%2F%2Flogin
	Content-Length: 102
	Connection: keep-alive
	Cookie: access_token=
	
	{
		"grant_type": "password",
		"username": "REDACTED",
		"password": "REDACTED",
		"locale": "en_US"
	}


### Response (step 2)
	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	Date: Wed, 14 Dec 2016 06:36:10 GMT
	Server: nginx
	Content-Length: 473
	Connection: keep-alive

	{
		"access_token": "REDACTED",
		"refresh_token": "REDACTED",
		"expires_in": null,
		"scope": "public dev_portal_apps_api",
		"signed_eula": "2015-05-01",
		"latest_eula": "2015-05-01",
		"date_eula_signed": "2016-09-10T03:12:17.183Z",
		"signed_privacy_policy": "2015-11-18",
		"date_privacy_policy_signed": "2016-09-10T03:12:17.183Z",
		"latest_privacy_policy": "2015-11-18",
		"token_type": "bearer"
	}

## [Adding a Heart](#Adding-a-Heart)

*NOTE*: `access_token` is the same as the OAuth2 Bearer Token

### Request
	POST https://dev-portal.getpebble.com/api/applications/561960c8a1dd2652af00000d/add_heart?access_token=OAUTH_TOKEN_REDACTED HTTP/1.1
	Host: dev-portal.getpebble.com
	Origin: https://apps.getpebble.com
	Content-Length: 0
	Connection: keep-alive
	Accept: application/json, text/plain, */*
	User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 10_1_1 like Mac OS X) AppleWebKit/602.2.14 (KHTML, like Gecko) Mobile/14B100
	Accept-Language: en-us
	Referer: https://apps.getpebble.com/en_US/application/561960c8a1dd2652af00000d?native=false&query=Snowy&section=watchapps
	Accept-Encoding: gzip, deflate

### Response
	HTTP/1.1 200 OK
	Access-Control-Allow-Headers: *, X-Requested-With, X-Prototype-Version, X-CSRF-Token, Content-Type
	Access-Control-Allow-Methods: POST, GET, PUT, DELETE, OPTIONS
	Access-Control-Allow-Origin: *
	Access-Control-Max-Age: 1728000
	Cache-Control: no-cache
	Content-Type: text/html; charset=utf-8
	Date: Wed, 14 Dec 2016 07:05:22 GMT
	Server: nginx/1.9.15
	Set-Cookie: request_method=POST; path=/; secure
	Status: 200 OK
	Strict-Transport-Security: max-age=31536000
	Surrogate-Control: no-cache
	X-Content-Type-Options: nosniff
	X-Frame-Options: SAMEORIGIN
	X-Request-Id: 519c4d9f-607a-41bb-9e4d-09ae37dd8c58
	X-Runtime: 0.049783
	X-UA-Compatible: chrome=1
	X-XSS-Protection: 1; mode=block
	Content-Length: 1
	Connection: keep-alive

## [Removing a Heart](#Removing-a-Heart)

### Request
	POST https://dev-portal.getpebble.com/api/applications/561960c8a1dd2652af00000d/remove_heart?access_token=OAUTH_TOKEN_REDACTED HTTP/1.1
	Host: dev-portal.getpebble.com
	Origin: https://apps.getpebble.com
	Content-Length: 0
	Connection: keep-alive
	Accept: application/json, text/plain, */*
	User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 10_1_1 like Mac OS X) AppleWebKit/602.2.14 (KHTML, like Gecko) Mobile/14B100
	Accept-Language: en-us
	Referer: https://apps.getpebble.com/en_US/application/561960c8a1dd2652af00000d?native=false&query=Snowy&section=watchapps
	Accept-Encoding: gzip, deflate

### Response
	HTTP/1.1 200 OK
	Access-Control-Allow-Headers: *, X-Requested-With, X-Prototype-Version, X-CSRF-Token, Content-Type
	Access-Control-Allow-Methods: POST, GET, PUT, DELETE, OPTIONS
	Access-Control-Allow-Origin: *
	Access-Control-Max-Age: 1728000
	Cache-Control: no-cache
	Content-Type: text/html; charset=utf-8
	Date: Wed, 14 Dec 2016 07:06:10 GMT
	Server: nginx/1.9.15
	Set-Cookie: request_method=POST; path=/; secure
	Status: 200 OK
	Strict-Transport-Security: max-age=31536000
	Surrogate-Control: no-cache
	X-Content-Type-Options: nosniff
	X-Frame-Options: SAMEORIGIN
	X-Request-Id: 5a9fd80a-6709-4071-8637-afdf15c38678
	X-Runtime: 0.163645
	X-UA-Compatible: chrome=1
	X-XSS-Protection: 1; mode=block
	Content-Length: 1
	Connection: keep-alive

## [Getting the Locker](#Getting-the-Locker)

### Request
	GET https://appstore-api.getpebble.com/v2/locker HTTP/1.1
	Host: appstore-api.getpebble.com
	Cookie: access_token=REDACTED
	Connection: keep-alive
	If-None-Match: "16761-rVwkZWUJyFmyzgUA++dMKQ"
	Accept: application/json
	User-Agent: PebbleTime/4.3.1 (iPhone; iOS 10.1.1; Scale/2.00)
	Accept-Language: en-US;q=1
	Accept-Encoding: gzip, deflate
	Authorization: Bearer REDACTED


### Response
        HTTP/1.1 200 OK
	Access-Control-Allow-Methods: GET,HEAD,PUT,POST,DELETE
	Access-Control-Allow-Origin: *
	Content-Type: application/json; charset=utf-8
	Date: Wed, 14 Dec 2016 07:02:56 GMT
	ETag: "16761-AEGNhcicwsSFq3OHGxH6Rg"
	Vary: Origin
	Content-Length: 92001
	Connection: keep-alive

	{
		"applications": [
			{
			"id": "5551c537c60fc8732d000006",
			"uuid": "02bcfe10-4862-4a11-8099-54b841c1c528",
			"user_token": "U0E8PO93HSiwaQXQAukpozX45ZFyq66h",
			"title": "Simple.Watch",
			"type": "watchface",
			"category": "Faces",
			"version": "1.5",
			"hearts": 202,
			"is_configurable": false,
			"is_timeline_enabled": false,
			"links": {
				"remove": "https://appstore-api.getpebble.com/v2/locker/02bcfe10-4862-4a11-8099-54b841c1c528",
				"href": "https://appstore-api.getpebble.com/v2/locker/02bcfe10-4862-4a11-8099-54b841c1c528",
				"share": "https://apps.getpebble.com/applications/5551c537c60fc8732d000006"
			},
			"developer": {
				"contact_email": "app_dev_5551c537c60fc8732d000006@pebble-mail.com",
				"id": "541aa6121e9035d1b4000006",
				"name": "Gian-Luca Mateo"
			},
			"pbw": {
				"file": "https://www.filepicker.io/api/file/FXoZwwhQqtunG8GnaJZQ",
				"icon_resource_id": 2,
				"release_id": "5602d7b25de85be1c7000059"
			},
			"hardware_platforms": [{
				"sdk_version": "5.19",
				"pebble_process_info_flags": 1,
				"name": "aplite",
				"description": "A beautifully simple yet clever analogue watch.\r\n\r\nThings it does:\r\n-Show you the time\r\n-Show minute markers only where relevant\r\n-Indicate lost Bluetooth connection\r\n-Reduce second hand refresh interval to 15 seconds below 30% battery\r\n-Give you a remaining battery life estimate when battery gets low\r\n\r\nThings it doesn't do (yet?):\r\n-Flashy animations\r\n-Weather info\r\n-Make you coffee\r\n\r\nColorcodes for second hand (Pebble Time/ Time Steel only):\r\n-Red: Battery low\r\n-Blue: Bluetooth connection lost\r\n-Cyan: Battery charging\r\n-Green: Battery charged",
				"images": {
					"list": "https://assets.getpebble.com/api/file/ZsEgcsZXQDqdCQjXIfTa/convert?cache=true&fit=crop&w=144&h=144",
					"screenshot": "https://assets.getpebble.com/api/file/ZsEgcsZXQDqdCQjXIfTa/convert?cache=true&fit=crop&w=144&h=168"
				}
			}, {
				"sdk_version": "5.60",
				"pebble_process_info_flags": 1,
				"name": "basalt",
				"description": "A beautifully simple yet clever analogue watch.\r\n\r\nThings it does:\r\n-Show you the time\r\n-Show minute markers only where relevant\r\n-Indicate lost Bluetooth connection\r\n-Reduce second hand refresh interval to 15 seconds below 30% battery\r\n-Give you a remaining battery life estimate when battery gets low\r\n\r\nThings it doesn't do (yet?):\r\n-Flashy animations\r\n-Weather info\r\n-Make you coffee\r\n\r\nColorcodes for second hand:\r\n-Red: Battery low\r\n-Blue: Bluetooth connection lost\r\n-Cyan: Battery charging\r\n-Green: Battery charged",
				"images": {
					"list": "https://assets.getpebble.com/api/file/zG1oHxERdCN8zCT1RDjy/convert?cache=true&fit=crop&w=144&h=144",
					"screenshot": "https://assets.getpebble.com/api/file/zG1oHxERdCN8zCT1RDjy/convert?cache=true&fit=crop&w=144&h=168"
				}
			}],
			"compatibility": {
				"ios": {
					"supported": true,
					"min_js_version": 22
				},
				"android": {
					"supported": true
				},
				"aplite": {
					"supported": true,
					"firmware": {
						"major": 2
					}
				},
				"basalt": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				},
				"chalk": {
					"supported": false,
					"firmware": {
						"major": 3
					}
				},
				"diorite": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				},
				"emery": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				}
			},
			"companions": {
				"android": null,
				"ios": null
			}
		}, 

		... MORE FACES AND APPS ...
		
		{
			"id": "562eb6ebd2c136c34a00000b",
			"uuid": "197ee6f6-398b-4bf6-8f1b-86f8856eb8a5",
			"user_token": "Uu4opVczatIpAUKMZD9spy59n5accuS3",
			"title": "Notes",
			"type": "watchapp",
			"category": "Daily",
			"version": "0.1",
			"hearts": 620,
			"is_configurable": false,
			"is_timeline_enabled": true,
			"links": {
				"remove": "https://appstore-api.getpebble.com/v2/locker/197ee6f6-398b-4bf6-8f1b-86f8856eb8a5",
				"href": "https://appstore-api.getpebble.com/v2/locker/197ee6f6-398b-4bf6-8f1b-86f8856eb8a5",
				"share": "https://apps.getpebble.com/applications/562eb6ebd2c136c34a00000b"
			},
			"developer": {
				"contact_email": "app_dev_562eb6ebd2c136c34a00000b@pebble-mail.com",
				"id": "52d8a44faef8d590d3000029",
				"name": "Pebble"
			},
			"pbw": {
				"file": "https://www.filepicker.io/api/file/gwGNLDCJRlaRZj257Yuc",
				"icon_resource_id": 0,
				"release_id": "5631647c2c90c872f000001b"
			},
			"hardware_platforms": [{
				"sdk_version": "5.72",
				"pebble_process_info_flags": 8,
				"name": "basalt",
				"description": "The quickest and simplest way to take a note. Just open the app, say what you want and come back to it later. See all your notes in your timeline right when they were created.",
				"images": {
					"icon": "https://assets.getpebble.com/api/file/5UW0P6ENTuGxT8yy7fsp/convert?cache=true&fit=crop&w=48&h=48",
					"list": "https://assets.getpebble.com/api/file/RvrZDDarSzCzGuOraI1n/convert?cache=true&fit=crop&w=144&h=144",
					"screenshot": "https://assets.getpebble.com/api/file/43Yryv1kRuOCGekzyb5S/convert?cache=true&fit=crop&w=144&h=168"
				}
			}, {
				"sdk_version": "5.72",
				"pebble_process_info_flags": 8,
				"name": "chalk",
				"description": "The quickest way to take a note. Just open the app, say whatever you want and come back to it later. See all your notes in your timeline right when they were created.",
				"images": {
					"icon": "https://assets.getpebble.com/api/file/5UW0P6ENTuGxT8yy7fsp/convert?cache=true&fit=crop&w=48&h=48",
					"list": "https://assets.getpebble.com/api/file/RvrZDDarSzCzGuOraI1n/convert?cache=true&fit=crop&w=144&h=144",
					"screenshot": "https://assets.getpebble.com/api/file/HCGIfOgBQRi6GZe613kM/convert?cache=true&fit=crop&w=180&h=180"
				}
			}],
			"compatibility": {
				"ios": {
					"supported": true,
					"min_js_version": -1
				},
				"android": {
					"supported": true
				},
				"aplite": {
					"supported": false,
					"firmware": {
						"major": 3
					}
				},
				"basalt": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				},
				"chalk": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				},
				"diorite": {
					"supported": false,
					"firmware": {
						"major": 3
					}
				},
				"emery": {
					"supported": true,
					"firmware": {
						"major": 3
					}
				}
			},
			"companions": {
				"android": null,
				"ios": null
			}
		}],
		"nextPageURL": null
	}

## [Firmware Check?](#Firmware-Check) 

*NOTE:* The ???? are non-ASCII characters that were removed by my editor when I saved to a .txt

### Request

	GET https://lp.getpebble.com/v1/languages?firmware=4.3.0&mobileVersion=4.3.1&hardware=snowy_dvt&mobilePlatform=ios&isoLocal=en HTTP/1.1
	Host: lp.getpebble.com
	Accept: application/json
	Cookie: access_token=REDACTED
	User-Agent: PebbleTime/4.3.1 (iPhone; iOS 10.1.1; Scale/2.00)
	Accept-Language: en-US;q=1
	Accept-Encoding: gzip, deflate
	Connection: keep-alive


### Response


	HTTP/1.1 200 OK
	Content-Type: application/json; charset=utf-8
	X-Request-Id: 23616ac7-0a05-4400-868d-af2f4ce5bf0c
	Content-Length: 2419
	Accept-Ranges: bytes
	Date: Wed, 14 Dec 2016 07:00:49 GMT
	Via: 1.1 varnish
	Age: 144
	Connection: keep-alive
	X-Served-By: cache-sjc3650-SJC
	X-Cache: HIT
	X-Cache-Hits: 2
	X-Timer: S1481698849.152115,VS0,VE0
	Vary: Accept-Encoding

	{
		"languages": [{
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 19,
			"localName": "Português",
			"name": "Portuguese",
			"file": "https://language-packs.s3.amazonaws.com/KRlZrUS-pt_PT.pbl",
			"ISOLocal": "pt_PT",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be41d05f8363001b305603"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 38,
			"localName": "Français",
			"name": "French",
			"file": "https://language-packs.s3.amazonaws.com/PEFAq6m-fr_FR.pbl",
			"ISOLocal": "fr_FR",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be412f5fe5b7001ab59165"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 1,
			"localName": "English",
			"name": "English",
			"file": "https://language-packs.s3.amazonaws.com/CJEDY8M-en_US.pbl",
			"ISOLocal": "en_US",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be40ab5fe5b7001ab59162"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 3,
			"localName": "English + ?????????",
			"name": "English+Russian",
			"file": "https://language-packs.s3.amazonaws.com/ATH6w2K-ru_RU.pbl",
			"ISOLocal": "ru_RU",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57c4b92e852fe4001b3b5b20"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 34,
			"localName": "Deutsch",
			"name": "German",
			"file": "https://language-packs.s3.amazonaws.com/4lMwAEP-de_DE.pbl",
			"ISOLocal": "de_DE",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be41932c68e6001b192811"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 21,
			"localName": "Italiano",
			"name": "Italian",
			"file": "https://language-packs.s3.amazonaws.com/IXdfvsf-it_IT.pbl",
			"ISOLocal": "it_IT",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be41b35f8363001b305600"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 2,
			"localName": "English + ????",
			"name": "English+SimplifiedChinese",
			"file": "https://language-packs.s3.amazonaws.com/3TZWD3X-en_CN.pbl",
			"ISOLocal": "en_CN",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57c4b96c852fe4001b3b5b22"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 34,
			"localName": "Español",
			"name": "Spanish",
			"file": "https://language-packs.s3.amazonaws.com/7T8wvUU-es_ES.pbl",
			"ISOLocal": "es_ES",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57be3f3c287571001a4c5824"
		}, {
			"mobile": {
				"version": "2.6.0",
				"name": "ios"
			},
			"version": 1,
			"localName": "English + ????",
			"name": "English+TraditionalChinese",
			"file": "https://language-packs.s3.amazonaws.com/XnZkJE5-en_TW.pbl",
			"ISOLocal": "en_TW",
			"hardware": "snowy_dvt",
			"firmware": "4.0.0",
			"id": "57c4b943774b7d001b4717b4"
		}]
	}