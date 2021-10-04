
You can create a device group that acts as a HomeKit Secure Video doorbell.

## Requirements:
1. a camera with hardware motion alerts (or an RTSP camera with openCV plugin installed)
2. a hardware switch that can send messages to Scrypted (zwave or mqtt)

## Steps

1. Go to Device Groups
2. Create device group
3. Name the device group
4. Assign it type: doorbell
5. Select grouped devices:
camera (VideoCamera)
the switch (zwave or mqtt)

To test without an mqtt switch, you can add the plugin Dummy Binary Sensor and group it with the camera(VideoCamera) instead of the mqtt switch, and when you trigger it on the dummy binary sensor device page in the browser, it will cause the Homepod doorbell to ring and iOS devices to display the doorbell notification.

