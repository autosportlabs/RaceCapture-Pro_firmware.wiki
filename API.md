This page contains descriptions about the RaceCapture & RaceCapture/Pro JSON APIs.  It is a work in progress.
# Overview
TODO

# APIs
## Auto Logger
* Since: 2.10.0

The Auto Logger Subsystem is responsible for enabling/disabling logging automatically based on speed and time parameters.
Starting occurs when speed is kept above a user defined value for a user defined period of time.  Stopping occurs when speed
is kept below a user defined value for a user defined period of time.

### Objects
#### SpeedTime
The speed time object contains the speed and time parameters that will be used to start or stop logging.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| speed | float | KPH | The speed that must be maintained to start logging. |
| time | uint | Seconds | The time that must be reached to stop logging. |

```json
{
"speed": 23.4,
"time": 3
}

```
### Actions
#### getAutoLoggerCfg
This call will return the configuration of the auto logger. Here is what to expect

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Whether or not the subsystem should be active. Applies instantly. |
| start | object | SpeedTime | An speed time object containing all information about the start config. |
| stop | object | SpeedTime | An speed time object containing all information about the stop config. |

##### Example
###### Request
```json
{
"getAutoLoggerCfg":1
}

```
###### Response

```json
{
"autoLoggerCfg":
	{
	"active": true,
	"start":
		{
		"speed": 23.4,
		"time": 3
		},
	"stop":
		{
		"speed": 3.4,
		"time": 30
		}
	}
}
```
#### setAutoLoggerCfg
This call will set the configuration of the auto logger. Here is what to supply

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Whether or not the subsystem should be active. Applies instantly. |
| start | object | SpeedTime | An speed time object containing all information about the start config. |
| stop | object | SpeedTime | An speed time object containing all information about the stop config. |

##### Example
###### Request
```json
{
"setAutoLoggerCfg":
	{
	"active": true,
	"start":
		{
		"speed": 23.4,
		"time": 3
		},
	"stop":
		{
		"speed": 3.4,
		"time": 30
		}
	}
}

```
###### Response

```json
{
"setAutoLoggerCfg": 1
}
```

## WiFi
* Since: 2.10.0

This page describes the JSON commands for controlling WiFi settings in firmware.

### Objects
Below is a list of all objects that will be encountered when using this API along with descriptions about them.

#### Client
A client object represents info about client wifi settings.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Boolean that tells wheter or not client should be active |
| ssid | string | N/A | The SSID of the client wireless network.  Max 24 characters |
| password | string | N/A | Password to access the client wireless network.  Max 24 characters |

#### AP
An ap object represents info about the ap settings on for this wifi unit.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Boolean that tells wheter or not ap should be active |
| ssid | string | N/A | The SSID of the ap wireless network.  Max 24 characters |
| password | string | N/A | Password to access the ap wireless network.  Max 24 characters |
| channel | number | uint | What channel should the AP reside on.  Valid values are 1 - 11 |
| encryption | string | N/A | What type of encryption should be used. Only the following strings are valid: "none,wpa,wpa2,wpa/wpa2"|

### Actions
This section describes what calls you may invoke to get/set information.

#### getWifiCfg
This call will return all the WiFi configuraiton information in an object named "wifiCfg". Here is what to expect

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Whether or not the WiFi subsystem should be active. Applies on boot. |
| ap | object | ap | A AP object containing all information about the AP config. |
| client | object | client | A Client object containing all information about the client config. |

##### Example
###### Request
```json
{
"getWifiCfg": 1
}
```
###### Response

```json
{
"wifiCfg":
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

| Name | Type | Units | Description |
|------|------|-------|-------------|
| active | boolean | true/false | Whether or not the WiFi subsystem should be active. Applies on boot. |
| ap | object | ap | A AP object containing all information about the AP config. |
| client | object | client | A Client object containing all information about the client config. |

##### Example
###### Request
```json
{
"setWifiCfg":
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
{
"setWifiCfg": 1
}
```

