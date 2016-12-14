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
