# Overview

With this guide, you will be able to build a device to measure air quality by using a Honeywell HPMA115SO sensor, which measures PM 2.5 and PM 10 particles and then if you want, publish it to CanAirio cloud or a personal server using [CanAirIO App](https://play.google.com/store/apps/details?id=hpsaturn.pollutionreporter)

# Materials Needed

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/collage_v2.jpg" target="_blank"><img src="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/collage_v2.jpg" align="center" width="1024" ></a>


## Hardware parts

| Description  | Store link |
|----------------------------|-------------------------------|
| ESP32 main board D1 mini v2    |[http://bit.ly/2wKBZnf](http://bit.ly/2wKBZnf) |
| Honeywell Sensor HPMA 115S0XX        |[http://bit.ly/2wOtDLL](http://bit.ly/2wOtDLL) |
| OLED Display Module D1 mini          |[http://bit.ly/2wFVo8W](http://bit.ly/2wFVo8W) |
| DC-DC Power Supply Converter Booster |[http://bit.ly/2XsyEFr](http://bit.ly/2XsyEFr) |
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

| Tools      |      Details |
|------------|--------------|
| Soldering iron | ~25w or similar |
| Solder wire  | 0.7mm or similar |
| Hot Gun Glue | |
| Side cutter  | |
|||

# Guide

## Overview Video

Please watch the next video to get a general idea of how to build your device:

## General Steps 

According to the video these are the main steps to follow:

- [ ] Step 1: ESP32 - Soldering Female Headers
- [ ] Step 2: Display - Soldering Break Away Headers
- [ ] Step 3: Honeywell wire - cutting and preparing
- [ ] Step 4: Connecting DC-DC boost module
- [ ] Step 5: Connecting sensor and boost to display module
- [ ] Step 6: Battery connector adjustment
- [ ] Step 7: Testing connections
- [ ] Step 8: Introducing electronic parts into the box
- [ ] Step 9: Upload firmware
- [ ] Step 10: Using CanAirIO app

## Considerations

1. Always keep in mind that OLED display is very delicate, and can easyly get broken
2. General connection diagram:  

<a href="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/connections_v2.png" target="_blank"><img src="https://github.com/kike-canaries/esp32-hpma115s0/blob/master/images/connections_v2.png" align="center" width="512" ></a>

3. If you wish to fix the display into the box you can use `hot gun glue`