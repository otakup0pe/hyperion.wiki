# Time Settings

This section affects the Hyperion devices perception of when people wake up and go to bed. It will affect the ambient behavior of the device.

### Daytime

This should correspond with when people wake up. If it occurs before sunrise, the [Dawn](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dawn) pattern will be active.

### Nighttime

This should correspond with when people go to bed. By this time of evening, the color temperature will be at it's warmest.

### Dawn Grace Period

This controls how many seconds after sunrise before the ambient lights have been dimmed down to off during the [Dawn](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dawn) pattern.

### Dusk Grace Period

This controls how many seconds before sunset the ambient lights will come up during the [Dusk](https://github.com/otakup0pe/hyperion/wiki/Ambient-Lighting-Patterns#dusk) pattern.

## Device Selection

This is where the devices that affect, or are affected by, the Hyperion device are selected.

### Control Devices

These are the devices that the Hyperion device may control. Currently supported are

* HUE Bulbs (non-MiOS plugin)
* Dimmable ZWave devices
* Binary ZWave devices

### Require Devices

If there is anything selected here, these devices will need to be "on" in order for hyperion devices to work. The use case in mind is Virtual Switches which map to the presence of mobile phones on a WiFi network.

### Override Devices

If there is anything selected here, if any of these devices are on the Hyperion device will not work.

## Color Temperature

All of the color temperature settings are defaults selected based on circadian rhythm research. You can, however, change them if you want.

### Daylight

Not currently used but would be the temperature of lights that come on in the day.

### Night

This is the color that lights will be come bed time.

### Evening

This is the color that lights come up at during dusk, and dawn.

### Warm Preset

This is the "warm" color temperature preset.

### Cold Preset

This is the "cold" color temperature preset.

## Features & Configuration

Here you may selectively enable or disable the various ambient patterns, along with adjust other settings.

### Dimming Increment

This affects how much dimming up and down will be affected by the scene integration API.

### Min Brightness

This affects the minimum level of brightness to be set when dimming up with the scene integration API. If the last dimmer level was less than this minimum, it will be adjusted accordingly.