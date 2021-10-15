HomeKit Secure Video requires a camera, a motion sensor, homekit, and the prebuffer-mixin VideoCamera Rebroadcaster plugin.

You can use either cameras with built in motion alerts (Unifi, Hikvision, Amcrest) or can use an RTSP camera with the OpenCV plugin.

1. Install the camera plugin appropriate for your camera (Unifi, Amcrest, Hikvision) or RTSP.
2. Add a camera. Name it, and put in the user, password, and either IP or RTSP:// address.
3. If using an RTSP camera, install the OpenCV plugin. At the bottom in MixinProvider, check the box to enable OpenCV for your RTSP camera.
4. Install the prebuffer-mixin VideoCamera Rebroadcast plugin. Check the camera to enable it for that camera.
5. Install the HomeKit plugin.
6. On the Camera's Scrypted page, check the box for homekit, no audio if it has no audio, transcode streaming and recording if it doesn't already work in h.264.
7. In the Home app, add accessory, using the 8 digit code in HomeKit plugin, or the barcode in HomeKit plugin's console.
8. Add the Scrypted bridge.
9. Wait for Home to add the camera.
10. Tap on the camera.
11. Tap on the gear at the top of the screen to go to camera settings in Home, and set recording options for Home and Away.

You may not see the recording timeline immediately, or for some time. If you had triggered motion and nothing recorded, HomeKit decided the motion wasn't worth recording. Set your HomeKit Recording Options > More Options to "Any Motion is Detected" when testing.

## Camera settings
* resolution: 1920 x 1080
* I Frame interval: The I frame is the initial frame, and then the interval that it captures changes to that initial frame. The lower the number, the smaller the interval between initial/I frames. experimenting with this number may make your cameras appear in Home faster. It should be 4x your fps. If 30fps, 120 I frame. If 15 fps, 60 I frame.
* encoding: h.264
* audio: aac if you can, otherwise use audio transcoding as above
