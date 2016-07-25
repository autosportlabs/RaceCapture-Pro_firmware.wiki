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

<a name="Capabilities" href="#Capabilities"></a>
## Capabilities
* Since: before 2.8.0

The capabilities API provides information about what the current hardware is
capable of doing.

### Objects

#### Flags
The flags array contains a collection of strings that indicate certain functionality or support.  The presence of such a flag indicates that support is available on this device.  Otherwise the programmer assumes that support is not available.

##### Descriptions
| Name |  Description |
|------|--------------|
| activetrack | Support setting the active track in non-volatile fashion |
| adc | Analog to digital converter support |
| bt | Bluetooth support |
| can | CAN bus support |
| cell | Cellular support |
| gpio | General purose input/output support |
| gps | Global Positioning Satellite support |
| imu | Inertia Measurement Unit support |
| lua | Lua scripting support |
| pwm | Pulsw width modulation generation output support |
| telemstream | Supports telemetry streaming API |
| timer | Timed pulse fprequency measurement support |
| tracks | Track DB support |
| usb | USB connectivity support |
| wifi | WiFi support |

##### Example JSON
```json
["bt","lua","usb"]
```

#### Channels
The channels object contains information on how many channels are available on any one
given input/output interface.  All values are integers.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| analog | uint | count | The number of analog input channels.  |
| can | uint | count | The number of CAN busses available for use |
| gpio | uint | count | The number of general purpose input/output channels  |
| imu | uint | count | The number of inertial input channels.  |
| pwm | uint | count | The number of pulse width modulation output channels  |
| timer | uint | count | The number of timer (pulse measurement) channels  |

g##### Example JSON
```json
{
"analog": 7,
"can": 2,
"gpio": 3,
"imu": 6,
"pwm": 3,
"timer": 3
}
```

#### Sample Rates
The sample rates object tells the program of the maximum sample rates available on a given interface.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| gps | uint | count | The maximum sample rate the GPS unit can sustain. |
| sensor | uint | count | The maximum sample rate sustainable by our analog input. |

##### Example JSON
```json
{
"gps": 50,
"sensor": 1000,
}
```

#### Database Info
The Database Info object contains information on how much capacity each internal
database is capable of handling.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| script | uint | bytes | The number of bytes can be sent to the Lua Script area. |
| sectors | uint | GPS Points | The number of sectors (including start and finish points) that may be sent with any one given track data object. |
| tracks | uint | count | The maximum number of tracks that may be stored in the database  |

##### Example JSON
```json
{
"script": 8192,
"sectors": 42,
"tracks": 3
}

```

### Actions
#### getCapabilities
This call will return the capabilities of the device.

| Name | Type | Units | Description |
|------|------|-------|-------------|
| db | object | Database Info Object | Information about the database capabilities. |
| channels | object | Channels Object | Information about channel availability. |
| flags | array | Flags Array | An array of strings providing information about what features are available on this device. |

##### Example JSON
###### Request
```json
{
"getCapabilities":1
}

```

###### Response

```json
{
"capabilities":
	{
	"flags":
		[
		"activetrack",
		"adc",
		"can",
		"gps",
		"imu",
		"obd2",
		"telemstream",
		"usb",
		"wifi"
		],
	"channels":
		{
		"analog":1,
		"imu":7,
		"can":1
		},
	"sampleRates":
		{
		"sensor":50,
		"gps":50
		},
	"db":
		{
		"tracks":0,
		"sectors":20
		}
	}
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
