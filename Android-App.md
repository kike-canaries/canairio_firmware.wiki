<a href="https://www.canair.io/docs" target="_blank"><img src="images/devices.jpg"></a>

**!! W A R N N I N G !!**

This wiki pages was moved to the official CanAirIO documentation portal, please visit it for the lastest guides and docs:

<a href="https://www.canair.io/docs" target="_blank"><img src="images/canairio_docs.jpg"></a>

[http://canair.io/docs](http://canair.io/docs)

# Using CanAirIO app

For now you need any Android device with Bluetooth 4 or above. You can download the CanAirIO app from [GooglePlay](https://play.google.com/store/apps/details?id=hpsaturn.pollutionreporter), keep in mind that it is in continuos development then please any feedback, report errors, or any thing please let us knowed it via our [contact form](http://canair.io/#three) or on our [Telegram chat](https://t.me/canairio)

You have **two configuration options** of your CanAirIO device from the app:

## Mobile Station Mode

For record tracks on your device (Sdcard) or publish it to the cloud (share), please follow the next steps:

### Connection to device

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/device_connection.jpg" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/device_connection.jpg" width="640" ></a>

### Recording track and share

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/app_track_record.jpg" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/app_track_record.jpg" width="640" ></a>

**NOTE**: Also all recorded tracks will be saved in the `/sdcard/canairio/` directory on `json` format.

---

## Static Station Mode

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/influxdb00.jpg" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/influxdb00.jpg" width="840" ></a>

Also, you can connect your CanAirIO device to the WiFi and leave this like a static station. For this you need configure it in `settings` section:

<a href="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/app_settings_tools.png" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/app_settings_tools.png" align="right" width="256" ></a>

- **Station Name**: for example: `PM25_Berlin_Pankow`
- **Wifi Name and Password**: Your credentials for connecting to your Wifi network
- **CanAirIO Cloud**: For configure the `CanAirIO API`, you can get a **username** and **password** doing registration in this [link](http://canairiofront.herokuapp.com/register) and view captures [here](http://gblabs.co:8888/sources/1/dashboards/1). For details please see the firmware documentation [CanAirIO API](https://github.com/kike-canaries/esp32-hpma115s0#canairio-api-configuration) section.

Some optional fields:

- InfluxDb Cloud fields: Your personal instance of InfluxDB server
- Current Location: The current position of your static station

## Tools

- Reboot device: Only for restart your CanAirIO device
- Factory Reset: For set all settings to default on your CanAirIO device

# Feedback

Please let us know about your questions on our [forum](https://foro.canair.io/), [contact](http://canair.io/#three) form or on our [Telegram](https://t.me/canairio) chat.
