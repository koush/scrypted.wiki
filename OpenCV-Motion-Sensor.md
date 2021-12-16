HomeKit Secure Video requires a motion sensor to trigger recordings on the Home Hub (AppleTV, HomePod, etc). If a camera is not supported by a plugin, OpenCV can be used with the generic RTSP plugin to analyze the video for motion.

# OpenCV Plugin Setup

1. Install the RTSP/FFMpeg camera plugin.
2. Install the Rebroadcast Plugin.
3. Add and configure your camera.
 * Configure all the RTSP streams, including the low resolution sub streams if they are available.
 * Enable the Rebroadcast plugin on the high resolution stream you want to use for streaming and recording.
4. Install the Video Analysis Plugin.
5. Install the OpenCV Plugin.
6. Enable the OpenCV on the low resolution sub stream. It is not important to process the high resolution stream, as decoding this video for only motion will be detrimental.
7. Install and Enable the HomeKit plugin on the camera. This should be the last step. Do not add the camera to HomeKit until the camera has a functional OpenCV Motion sensor.
