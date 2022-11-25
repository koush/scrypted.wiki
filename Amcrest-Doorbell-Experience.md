Please add and update your experiences to help other users determine 

* `Status` = `Working` (in full), `Partial`, `Not Working` (at all)
* `Firmware Version` = Amcrest device firmware version
* `Settings` = Settings on Amcrest device (`Default` = out of box experience ; `Custom` = you've changed something, please detail in Comments).
* `Plugin Version` = Scrypted Amcrest Plugin version
* `Doorbell Type` = `Amcrest` or `Dahua` Doorbell (as configured in Scrypted device settings)
* `Two-way Audio` = `Amcrest` or `ONVIF` (as  configured in Scrypted device settings)
* `Comments` = Any comments regarding Motion alerts, Button presses, Low speaker volume, etc. (please add your Discord username here or other identifier)

## AD110 Doorbell
|Status|Firmware Version|Settings|Plugin Version|Doorbell Type|Two-way Audio|Comments|
|:------|:------|:------|:------|:------|:------|:------|
|Working|v1.000.00AC006.0.R.200922|Default|0.0.95|Amcrest|Amcrest|No issues and speaker volume normal. (Example item by jjishere)|


## AD410 Doorbell
|Status|Firmware Version|Settings|Plugin Version|Doorbell Type|Two-way Audio|Comments|
|:------|:------|:------|:------|:------|:------|:------|
|Working|1.000.0000000.7.R.210220| Custom|0.0.103|Amcrest|ONVIF (**see below)|FPS=30 Keyframe=120 BitRate=2000 Audio.Compression=AAC Resolution=1440x1080

## Dahua DHI-VTO2211G-WP Doorbell
|Status|Firmware Version|Settings|Plugin Version|Doorbell Type|Two-way Audio|Comments|
|:------|:------|:------|:------|:------|:------|:------|
|Working|4.511.0000000.0.R.211116|Default|0.0.103|Dahua|ONVIF|No issues and speaker volume normal.

## Hikvision DS-KV6113-WPE1(B) Doorbell
|Status|Firmware Version|Settings|Plugin Version|Doorbell Type|Two-way Audio|Comments|
|:------|:------|:------|:------|:------|:------|:------|
|Partial|V2.2.53 build 220713|Default|Hikvision 0.0.101|Hikvision|Hikvision|Onvif broken. Streaming video & audio and 2-way intercom work perfectly using Hikvision plugin. Not reporting events either through Onvif or ISAPI (alertStream endpoint exists but broken - not even giving heartbeat).

** for AD410; whether on ONVIF or Amcrest 2-way audio, if you experience crashes when starting a talk back, you may need to change "Record Audio" to Off/Disabled in Amcrest Smart Home app.  This means local recording of audio will not occur (e.g., onto SD card).

![image](https://user-images.githubusercontent.com/38480370/204055791-87f82a44-518d-46b3-8444-5c47d1e7f66a.png)
