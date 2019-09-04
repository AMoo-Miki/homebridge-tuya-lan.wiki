### Failed to discover ... 
* When the plugin starts, it invites all Tuya accessories to respond; this is how the plugin discovers devices on your network. Some devices don't reply to a discovery request and you would see a message in your logs about it. To mitigate this, configure a static IP for the device in your router and add a parameter named `ip` with the IP address of the device to your config file.
    ```json5
    {
        ...
        "id": "032000123456789abcde",
        "key": "0123456789abcdef",
        "ip": "10.10.10.10",
        ...
    }
    ```
* Some devices respond on an encrypted channel which will be added to the plugin soon.
* Some devices do respond but a mistyped `key` could be to blame. If you see `Discovered a device that has not been configured yet` in the logs, its a hint at this misconfiguration.
* If the Tuya, Smart Life, or similar app is running on your phone, it prevents the devices from talking to the plugin. Make sure the app is killed on your phone and not just minimized or hidden.

### Odd message from _name_ with command 8
This is an indicator of an unknown API. Create an issue if none is there and I will try to figure it out or find someone who has.