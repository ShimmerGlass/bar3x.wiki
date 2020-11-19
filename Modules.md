Here is a list of built-in modules in `bar3x`
Parameters are used as XML attributes, example: 
```xml
<DateTime Timezone="EST" />
```

# Table of content
* [DateTime](#datetime)
* [CPU](#cpu)
* [RAM](#ram)
* [DiskUsage](#diskusage)
* [DiskBandwidth](#diskbandwidth)
* [Interface](#interface)
* [VPN](#vpn)
* [Volume](#volume)
* [Weather](#weather)
* [Music](#music)
* [Workspaces](#workspaces)
* [Cmd](#cmd) - Custom command

# Modules 

## DateTime
![image](https://user-images.githubusercontent.com/1712219/86261345-bac6ea00-bbbe-11ea-84ae-209be087a177.png)

Display the current date and/or time.

Example: `<DateTime />`

### Parameters
* `Timezone` _(string)_: **Default:** system timezone
* `Format` _(string)_:  date/time format, in Golang format. **Default:** `Mon Jan 2 3:04 PM`, see below for formating options
* `OnLeftClick` _(handler)_: **Default:** open `gnome-calendar`
* `OnRightClick` _(handler)_: **Default:** do nothing

Type|Options
----|--------
Year|`06` `2006`
Month|`01` `1` `Jan` `January`
Day|`02` `2` `_2` (width two, right justified)
Weekday|`Mon` `Monday`
Hours|`03` `3` `15`
Minutes|`04` `4`
Seconds|`05` `5`
am/pm|`PM` `pm`
Timezone|`MST`
Offset|`-0700` `-07` `-07:00` `Z07:00`

## CPU
![image](https://user-images.githubusercontent.com/1712219/86246100-bf81a300-bbaa-11ea-97e6-1145ea3ec8ee.png)

Display CPU usage, process using the most CPU and per-core usage

Example: `<CPU />`

### Parameters
* `ShowPerCoreBars`: _(bool)_: Display per core bars. **Default:** `true`
* `ShowMaxProcess`: _(bool)_: Display the name of the process using the most CPU. **Default:** `true`
* `ShowAvgBar`: _(bool)_: Display overall CPU usage bar. **Default:** `true`
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## RAM

![image](https://user-images.githubusercontent.com/1712219/86484149-e03a2c00-bd55-11ea-885d-5ef0f2a2329b.png)

Display RAM usage and process using the most RAM

Example: `<RAM />`

### Parameters
* `Format`: _(enum)_: How do to display usage value. **Default:** `free`
  * `free`: Show available (free + cached) RAM in bytes
  * `used`: Show used (total - free - cached) RAM in bytes
  * `used-percent`: Show used RAM in percent
* `ShowBar`: _(bool)_: Display RAM usage Bar. **Default:** `true`
* `ShowMaxProcess`: _(bool)_: Display the name of the process using the most RAM. **Default:** `true`
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## DiskUsage

![image](https://user-images.githubusercontent.com/1712219/86485058-05c83500-bd58-11ea-9a86-b6fb1f3a62e6.png)

Display the usage of a given mountpoint

Example: `<DiskUsage MountPoint="/" />`

### Parameters
* `MountPoint`: _(string)_: Mountpoint the show the usage for. **Default:** `/`, can
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## DiskBandwidth

![image](https://user-images.githubusercontent.com/1712219/86485935-4f198400-bd5a-11ea-927a-1bc78c0ad09c.png)

Display block device(s) throughput. RX on the left, TX on the right.

Example: `<DiskBandwidth Dev="sda2,sdb1" />`

### Parameters
* `Devs`: _(string list)_: Devices to watch. **Required**
* `ShowLabel`: _(bool)_: Show the device name(s)
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## Interface

![image](https://user-images.githubusercontent.com/1712219/86493338-7af43400-bd71-11ea-953b-8129c008897b.png)

Display a network interface throughput. RX on the left, TX on the right.

Example: `<Interface Iface="enp3s0" />`

### Parameters
* `Iface`: _(string)_: Interface to watch. **Required**
* `ShowLabel`: _(bool)_: Show the interface name. **Default:** `true`
* `Unit`: _(enum:_ `bits` / `bytes`_)_: Unit to use for the counters. **Default:** `bytes`
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## VPN

![image](https://user-images.githubusercontent.com/1712219/86493828-4ed9b280-bd73-11ea-9a30-4bc9e6dff18d.png)

Display an icon when a VPN connection is active. Supports: NetworkManager

Example: `<VPN />`

### Parameters

* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## Volume

![image](https://user-images.githubusercontent.com/1712219/86493625-7ed48600-bd72-11ea-80a0-3db58e6adc3c.png)

Display the sound volume. Supports: Pulseaudio.

Example: `<Volume />`

### Parameters

* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## Weather

![image](https://user-images.githubusercontent.com/1712219/86493980-e4754200-bd73-11ea-9602-1e731f20c538.png)

Display the weather as an icon and the temperature from OpenWeatherMap

Example: `<Weather ApiKey="<your_api_key>" Location="London, GB" />`

### Parameters
* `ApiKey`: _(string)_: OpenWeatherMap API key. **Required**. Get your API key here: https://openweathermap.org/appid
* `Location`: _(string)_: Location. **Required**. Get the location name by going to https://openweathermap.org/ and copying the text from "Weather in ..."
* `Unit`: _(enum:_ `C` / `F`_)_: Celcius or Fahrenheit. **Default:** `C`
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## Music

![image](https://user-images.githubusercontent.com/1712219/86494498-a8db7780-bd75-11ea-9eb1-5632764231c5.png)

Display current playing music. Supports: Spotify

Example: `<Music SpotifyKeyID="<your_key_id>" SpotifyKeySecret="<your_key_secret>" />`

### Parameters
* `SpotifyKeyID`: _(string)_: Spotify API ID. **Required**. Get it here: https://developer.spotify.com/documentation/general/guides/app-settings/#register-your-app
* `SpotifyKeySecret`: _(string)_: Spotify API Secret. **Required**. Get it with you API ID above
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing

## Workspaces

Display workspace indicators. Supports: i3

Example: `<Workspaces MaxWidth="100" />`

### Parameters
* `MaxWidth`: _(int)_: Max width of each indicator. **Default:** no limit


## Cmd

Create your own custom modules 

### Examples 

#### External script 
```xml
<Cmd>my_script.sh</Cmd>
```

#### Docker container counter
```xml
<Cmd><![CDATA[
  count=$(docker ps | sed 1d | wc -l)
  echo -e "<Row><Sizer PaddingRight=\"{h_padding}\"><Icon>\uf308</Icon></Sizer><Text>$count</Text></Row>"
]]></Cmd>
```

#### Plain text
```xml
<Cmd Format="plain" Interval="15m">curl -4 -sf ifconfig.co</Cmd>
```

### Parameters
* `Interval`: _(duration)_: Interval to run the command at. **Default:** `1s`. Examples: `30s`, `2m15s`, `300ms`
* `Format`: _(enum)_: How to parse the command output. **Default:** `markup`
  * `plain`: Output is used as simple text
  * `markup`: Output is parsed using `bar3x` markup language. See [Markup documentation](https://github.com/ShimmerGlass/bar3x/wiki/Markup) for more details
* `OnLeftClick` _(handler)_: **Default:** do nothing
* `OnRightClick` _(handler)_: **Default:** do nothing