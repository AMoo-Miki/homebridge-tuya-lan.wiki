I would love to add support for all the devices you have. If your device type isn't supported yet, follow the instructions here.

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