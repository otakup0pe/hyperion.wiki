# Time Settings

This section affects the Hyperion devices perception of when people wake up and go to bed. It will affect the ambient behavior of the device.

### Daytime

This should correspond with when people wake up. If it occurs before sunrise, the [Dawn](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dawn) pattern will be active. This defaults to 0700.

### Nighttime

This should correspond with when people go to bed. By this time of evening, the color temperature will be quite warm at the [night](https://github.com/otakup0pe/hyperion/wiki/Configuration#night) level. This defaults to midnight, 0000.

### Dawn Grace Period

This controls how many seconds after sunrise before the ambient lights have been dimmed down to off during the [Dawn](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dawn) pattern. The default is a half hour after sunrise, or 1800 seconds.

### Dusk Grace Period

This controls how many seconds before sunset the ambient lights will begin dimming up during the [Dusk](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dusk) pattern. It defaults to fifteen minutes, or 900 seconds.

# Device Selection

This is where the devices that affect, or are affected by, the Hyperion device are selected. These all default to empty.

### Included Devices

These are the devices that the Hyperion device may control. Currently supported are

* HUE Bulbs (non-MiOS plugin)
* Dimmable ZWave devices
* Binary ZWave devices

### Require Devices

If there is anything selected here, these devices will need to be "on" in order for hyperion devices to work. The use case in mind is Virtual Switches which map to the presence of mobile phones on a WiFi network. Currently only the Virtual Switch plugin is actually supported.

### Override Devices

If there is anything selected here, if any of these devices are on the Hyperion device will not work. Currently only the Virtual Switch plugin is actually supported.

# Color Temperature

All of the color temperature settings are defaults loosely based on circadian rhythms. You can, however, change them if you want.

### Daylight

Not currently used but would be the temperature of lights that come on during the day. It defaults to 5500 kelvin, or approximately the same as outdoors at noon on a sunny, clear day.

### Night

This is the color that lights will be come [night time](https://github.com/otakup0pe/hyperion/wiki/Configuration#nighttime). It defaults to 1500 kelvin, approximately that of fire in a dark room.

### Evening

This is the color that lights come up at during dusk, and dawn. This defaults to 4500 kelvin, approximately what you would get outdoors during a full moon at night.

### Warm Preset

This is the "warm" color temperature preset. The default is 3250 kelvin, which is moderately warmer than typical old-school incandescent lamps.

### Cold Preset

This is the "cold" color temperature preset. It also defaults to 5000 kelvin, or the same as being outside at noon on a clear sunny day.

# Features & Configuration

Here you may selectively enable or disable the various ambient patterns, along with adjust other settings. By default, all the ambient modes are enabled.

### Dimming Increment

This affects how much dimming up and down will be affected by the scene integration API. It defaults to 10 (on a scale of 100).

### Min Brightness

This affects the minimum level of brightness to be set when dimming up with the scene integration API. If the last dimmer level was less than this minimum, it will be adjusted accordingly. This defaults to 50, or medium bright.

### Log Level

The debug setting is quite chatty. Defaults to 'warn'.