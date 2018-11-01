I would love to add support for all the devices you have. If your device type isn't supported yet, follow the [instructions here](#adding-supported-for-new-devices).

The `type` of devices available are:

|Device  |Type|Notes  |
|:---|:---:|:---|
|Smart Plug|`Outlet`|Smart plugs that just turn on and off| 
|Smart Light Bulb Socket|`SimpleLight`|Light sockets that just turn on and off|
|Simple Light Bulb|`SimpleLight`|Light bulbs that just turn on and off|
|White and Color Light Bulb|`RGBTWLight`|Colored bulbs with tunable white and dimming functionality|
|Smart Power Strip|`MultiOutlet`<sup>[1](#smart-power-strips)</sup>|Smart power strips that allow each outlet to be turned on and off individually <small>([instructions](#smart-power-strips))</small>|
|Slightly Smart Power Strip|`Outlet`|Smart power strips that don't allow individual control of the outlets|


## Additional Parameters
### Smart Power Strips
These device can have any number of controllable outlets. To let the plugin know how many your device supports, add an additional parameter named `outletCount`.

```json5
{
    "name": "My Power Strip",
    "type": "MultiOutlet",
    "manufacturer": "GeekBee",
    "model": "Smart Wifi Power Strip",
    "id": "032000123456789abcde",
    "key": "0123456789abcdef",
    /* This device has 3 outlets and 2 USB ports, all individually controllable */
    "outletCount": 5
}
```

## Adding Supported for New Devices
My hope is to be able to grow the list of device types that this plugin can support. It would be hard to get my hands on every possible type of device but you can help by sending me the "signature" your device uses and I could add support for it. If you are comfortable coding, you could even raise a pull request.

To get the signature of your device, after getting its `id` and `key`, configure it as a `SimpleLight`. After restarting Homebridge, check the logs and look for `Ready to handle <your device name> with signature <a JSON string>`. Then raise an [issue](https://github.com/AMoo-Miki/homebridge-tuya-lan/issues) and put in (a) the name and type of your device, (b) the signature, and (c) if you find one, a link to its description or where it is sold online.