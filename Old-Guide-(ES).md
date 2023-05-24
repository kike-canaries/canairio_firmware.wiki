<a href="https://www.canair.io/docs" target="_blank"><img src="images/devices.jpg"></a>

**!! W A R N N I N G !!**

This wiki pages was moved to the official CanAirIO documentation portal, please visit it for the lastest guides and docs:

<a href="https://www.canair.io/docs" target="_blank"><img src="images/canairio_docs.jpg"></a>

[http://canair.io/docs](http://canair.io/docs)

# Overview

CanAirIO es una red de monitoreo de calidad del aire y un proyecto de ciencia ciudadana con sensores móviles y fijos para medir la calidad del aire (PM 2.5) usando sensores de bajo costo y celulares.

Con esta guía podrás construir un dispositivo para medir la calidad del aire, por medio de un sensor Honeywell HPMA115s0 que mide partículas PM 2.5 y PM 10 y asi compartir estos datos desde tú celular a la nube de CanAirIO o a un servidor personal por medio de la [app CanAirIO](https://play.google.com/store/apps/details?id=hpsaturn.pollutionreporter)

# Materials Needed

<a href="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/collage_v2.jpg" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/collage_v2.jpg" align="center" width="960" ></a>


## Hardware parts

| Description  | Store link |
|----------------------------|-------------------------------|
| ESP32 main board D1 mini v2    |[http://bit.ly/2wKBZnf](http://bit.ly/2wKBZnf) |
| Honeywell Sensor HPMA 115S0XX        |[http://bit.ly/2wOtDLL](http://bit.ly/2wOtDLL) |
| OLED Display Module D1 mini          |[http://bit.ly/2wFVo8W](http://bit.ly/2wFVo8W) |
| DC-DC Power Supply Converter Booster |[http://bit.ly/37uc6Jy](http://bit.ly/37uc6Jy) |
| Battery connector (PH 2.0mm 2pin leadwire)|[http://bit.ly/2HumSUZ](http://bit.ly/2HumSUZ)|
| Lipo Battery 3.7 500mAh ** |[https://amzn.to/2FtzE5c](https://amzn.to/2FtzE5c)|
|      |      |
| **[Optional]** Heat Shrink Tubing kit	   |[http://bit.ly/34kvZRL](http://bit.ly/34kvZRL)|  


** For reference only, please choose any similar **battery** with same dimensions:
```
8.8x47x19.7 mm ~500mAh
```  

**AliExpress Notes**:
- For all Aliexpress items please choose "Ali Express Standard Shipping" method always
- Some shipments are cheaper in big quantities or with the same seller and same shipping service.

## Tools

| Tools          |      Details |
|----------------|--------------|
| Soldering iron | ~25w or similar |
| Solder wire  | 0.7mm or similar |
| Hot Gun Glue | or UHU glue |
| Side cutter  | for electronic tasks or similar |
| Pc |Linux, Windows or Mac are supported|
| Android device | with Bluetooth 4 or above |

# Guide

## Overview Video

Please watch the next [video](http://www.youtube.com/watch?feature=player_embedded&v=Q0qj1P34uQ4) to get a general idea of how to build your device:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=Q0qj1P34uQ4" target="_blank"><img src="https://img.youtube.com/vi/Q0qj1P34uQ4/0.jpg" alt="CanAirIO v2 video guide" width="384" border="5" /></a>

### General Steps 

According to the video these are the main steps to follow:

- [ ] Step 1: ESP32 - Soldering Female Headers
- [ ] Step 2: Display - Soldering Break Away Headers
- [ ] Step 3: Honeywell wire - cutting and preparing
- [ ] Step 4: Connecting DC-DC boost module
- [ ] Step 5: Connecting sensor and boost to display module
- [ ] Step 6: Battery connector adjustment
- [ ] Step 7: Testing connections
- [ ] Step 8: Introducing electronic parts into the box
- [ ] Step 9: [Upload firmware](#upload-firmware)
- [ ] Step 10: [Using CanAirIO app](#using-canairio-app)

## Steps Considerations

### Display Handling

Always keep in mind that OLED display is very delicate, and can easyly get broken

### General connection diagram:  

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/connections_v2.png" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/connections_v2.png" width="640" ></a>

<a href="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/box_oled_board_fix00.jpg" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/images/box_oled_board_fix00.jpg" align="right" width="200" ></a>


### Box

#### Laser cut wood box

With this [file](https://github.com/kike-canaries/esp32-hpma115s0/blob/master/box/d1mini/laser_d1mini_v2/d1_laser_closed_box_v2.pdf) you can make a lasercut box. Also in the same [directory](https://github.com/kike-canaries/esp32-hpma115s0/blob/master/box/d1mini/laser_d1mini_v2/) we have a `svg` file for put multiple boxes at the same print file.

For do a box you only need assemble it. If you wish to fix the display into the box you can use `hot gun glue`.

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/box/d1mini/3dprint" target="_blank"><img src="https://raw.githubusercontent.com/kike-canaries/esp32-hpma115s0/master/box/d1mini/3dprint/photo_box_collage.jpg" align="right" width="200" ></a>

#### 3d printing box

The current state is `experimental` but you can test the last `3d printing box` development [here](https://github.com/kike-canaries/esp32-hpma115s0/blob/master/box/d1mini/3dprint). 

---

# Upload Firmware

### Linux and MacOSx

You can download the last firmware version in [releases](https://github.com/kike-canaries/esp32-hpma115s0/releases) section. Download the last release from `assets` section in releases and please uncompress zip file, connect your device and execute the next command for your model board (D1Mini, WemosOLED, Heltec) like this:

``` bash
unzip canairio_rev414_20190829.zip
cd canairio_installer
./install.sh canairio_d1mini_rev414_20190829.bin

```

**Note**: you need python2 or python3 with pyserial in your system.  
**Tip**: if you want clear all preferences and flash variables, please execute before:

``` bash
esptool.py --port /dev/ttyUSB0 erase_flash
```

### Windows

Please read procedure on our [HacksterIO Guide](https://www.hackster.io/114723/canairio-red-ciudadana-para-monitoreo-de-calidad-del-aire-96f79a#toc-firmware-y-software-3) for details for load firmware via oficial **Espressif Download Tool**

### [Optional] Compiling and installing

You can rebuild complete firmware flavors for different boards like is described in the source code [documentation section](https://github.com/kike-canaries/esp32-hpma115s0#optional-compiling-and-installing).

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
