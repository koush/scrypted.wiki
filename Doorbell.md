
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

If you're using a Shelly device as the MQTT switch, here's how to set it up:
1. Navigate to the web page at the local IP of your device. (The app doesn't have this setting exposed.)
2. In the device's Internet/Security settings,
3. Advanced Developer Settings,
4. Check 'Enable MQTT' and put in the IP address of Scrypted, so that Scrypted can be the MQTT broker. Scrypted uses port 1883 for Matt. Scrypted does not use a User and Password for matt at this time.
5.