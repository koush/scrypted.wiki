HomeKit Secure Video has strict codec requirements. If the camera sends streams that are not to spec, the video may be ignored by HomeKit.

You can use the admin page provided by your camera manufacturer to set the optimal codec settings as required by HomeKit:

* h264 video with aac audio (Do NOT use H.264+, "Super" H.264, H.264B or any other fancy variant. TURN IT OFF.)
* 1920x1080
* 2 Mbit variable bitrate (though up to 6Mbit may work)
* 4 second keyframe interval 
