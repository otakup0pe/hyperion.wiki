This API exists to enable easy interactions with the plugin from external controls. The primary use case is to support scene controllers such as the Aeontech [Minimote](http://aeotec.com/small-z-wave-remote-control) in an intuitive fashion.

### `hyperion_scene.dim_up(device_id)`

This function takes the ID of a Hyperion device. It will increase the dimming level according to it's [configuration](https://github.com/otakup0pe/hyperion/wiki/Configuration#dimming-increment). If the dimming level is currently set to zero, it will be set to the [minimum](https://github.com/otakup0pe/hyperion/wiki/Configuration#min-brightness). As well, if the Hyperion device is currently _disabled_, it will be turned on.

### `hyperion_scene.dim_down(device_id)`

This function takes the ID of a Hyperion device. It will decrease the dimming level according to it's [configuration](https://github.com/otakup0pe/hyperion/wiki/Configuration#dimming-increment). If the dimming level is currently set to zero, it will instead adjust to the _last non zero_ level. As with dimming up, if the Hyperion device is currently _disbled_, it will be turned on.

### `hyperion_scene.temp_toggle(device_id)`

This function takes the ID of a Hyperion device. It will toggle between the two preset temperatures. If the Hyperion device is currently _disabled, it will be turned on. As well, if ambient mode is enabled, it will be switched to preset. If the current dimmer level is set to zero, it will instead be set to the last non-zero level.

### `hyperion_scene.mode_toggle(device_id)`

This function takes the ID of a Hyperion device. It will toggle between dimming to zero, ambient mode, and preset mode. Each invocation of the function will toggle _in order_, going back to the zero dimming after preset mode. If the Hyperion device is _disabled_, it will be turned on.