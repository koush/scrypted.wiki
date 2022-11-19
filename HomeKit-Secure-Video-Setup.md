1. Install Scrypted and go to the dashboard at https://localhost:10443/ (substitute localhost as appropriate for a remote server).
2. Install the appropriate plugin for your camera. Using the manufacturer branded plugin is recommended. Many manufacturers also whitelabel their products under different brands. For example, Dahua and Amcrest are the same manufacturer, and you can use the Amcrest plugin for both cameras. Many cameras also implemented the ONVIF standard and the ONVIF plugin may be compatible.
   * HKSV requires cameras with motion alerts, and branded (or ONVIF) plugins provide motion alerts.
   * If there's no plugin for your camera, but it supports motion alerts using mail, use the generic RTSP, SMTP plugin, and Dummy Switch plugin to create a motion sensor. Then in camera's HomeKit settings, link the dummy switch motion sensor.
   * If there's no plugin *or* mail support for your camera, you can install the generic RTSP Plugin, Video Analysis Plugin and a motion detection plugin. This will use the processing power on your server to detect camera motion. The following motion detection plugins are available:
     * OpenCV (Higher memory and CPU usage, better results)
     * PAM Diff
3. Install the HomeKit Plugin.
4. Install the Rebroadcast plugin.
    * This is optional but highly recommended. It keeps a short video loop of the stream in memory leading up to the motion.  
5. In the Camera's Scrypted settings, scan the QR code in the HomeKit app on iOS or Mac.
    * Do not use the QR code in the the HomeKit Plugin, this plugin is a bridge for bridging non-camera devices like switches, thermostats, etc. Cameras are run in standalone accessory mode by default, and are not bridged.
6. Enable recording on the cameras in the HomeKit app.
