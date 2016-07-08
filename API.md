This page contains descriptions about the RaceCapture & RaceCapture/Pro JSON APIs.  It is a work in progress.

## WiFi 
This page describes the JSON commands for controlling WiFi settings in firmware.

### Objects
Below is a list of all objects that will be encountered when using this API along with descriptions about them.

#### Client
A client object represents info about client wifi settings.

| Name | Type | Description |
|------|------|-------------|
| active | boolean | Boolean that tells wheter or not client should be active |
| ssid | string | The SSID of the client wireless network.  Max 24 characters |
| password | string | Password to access the client wireless network.  Max 24 characters |

#### AP
An ap object represents info about the ap settings on for this wifi unit.

| Name | Type | Description |
|------|------|-------------|
| active | boolean | Boolean that tells wheter or not ap should be active |
| ssid | string | The SSID of the ap wireless network.  Max 24 characters |
| password | string | Password to access the ap wireless network.  Max 24 characters |
| channel | number | What channel should the AP reside on.  Valid values are 1 - 11 |
| encryption | string | What type of encryption should be used. Only the following strings are valid: "none,wpa,wpa2,wpa/wpa2"|

### Actions
This section describes what calls you may invoke to get/set information.

#### getWifiCfg
This call will return all the WiFi configuraiton information in an object named "wifiCfg". Here is what to expect

| Name | Type | Description |
|------|------|-------------|
| active | boolean | Whether or not the WiFi subsystem should be active. Applies on boot. |
| ap | object | A AP object containing all information about the AP config. |
| client | object | A Client object containing all information about the client config. |

##### Example
###### Request
```json
{"getWifiCfg":1}

```
###### Response

```json
{ "wifiCfg":
	{
	"active": true,
	"client":
		{
		"active": true,
		"ssid": "FooBar",
		"password": "BazBiz"
		},
	"ap":
		{
		"active": false,
		"ssid": "Some AP Name",
		"password": "NotPassword",
		"channel": 3,
		"encryption": "wpa2"
		}
	}
}
```

#### setWifiCfg
This is the object you would pass into to set various WiFi configurations. Here is what the contents
of the object need to contain:

| Name | Type | Description |
|------|------|-------------|
| active | boolean | Whether or not the WiFi subsystem should be active. Applies on boot. |
| ap | object | A AP object containing all information about the AP config. |
| client | object | A Client object containing all information about the client config. |

##### Example
###### Request
```json
{"setWifiCfg":
	{
	"active":true,
	"ap":
		{
		"active":true,
		"ssid":"AnRCP",
		"password":"driveitlikeyoustoleit",
		"channel": 3,
		"encryption":"wpa2"
		},
	"client":
		{
		"active":true,
		"ssid":"madworks",
		"password":"reallyreallymad"
		}
	}
}

```
###### Response

```json
{"setWifiCfg":1}
```

