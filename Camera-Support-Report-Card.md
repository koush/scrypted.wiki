This report card is intended to help guide your purchasing decisions.
* Do not buy cloud cameras if you want smooth HomeKit streaming or NVR support.
* Cameras with a B Codec rating or lower are non-configurable and not recommended.

|Manufacturer|Local|Codecs|Motion|Two Way Audio|Snapshots|Doorbell|HKSV|Notes                                             |
|------------|-----|------|------|-------------|---------|--------|----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Unifi       |Local|    A+|     A|            A|        B|       Y|   A| This is the only local camera known to support the Opus audio codec, which is the ideal codec for streaming. Snapshots are only refreshed every 10 seconds. Offers 3 streams.|
|Amcrest     |Local|     A|  A   |            B|A        |       Y|   A|Amcrest Two Way Audio is buggy. If the camera supports ONVIF Two Way Audio, use that.                                                  |
|Hikvision   |Local|     A|  A   |            A|         A|      N|   A|Audio codec must be set to G711ulaw (PCM-ulaw) for two way audio to work.|
|ONVIF       |Local|     A| A    |            A|         A|      Y|   A|ONVIF Profile T supports motion notifications, which is not supported by all ONVIF cameras. Not all cameras support ONVIF Two Way Audio.|
|Reolink     |Local|    A-| A    |            F|         A|      Y|   A|Offers 6 streams. 3 RTMP and 3 RTSP. RTSP is preferred by Scrypted but the Reolink implementation has been observed to be buggy.|
|Synology    |Local|    A-| A    |            F|         A|      N|   A|Setup can be finicky with the web hooks.|
|Ring        |Cloud|     D|     D|            A|         D|      Y|   C|Camera can not be pre buffered because motion events will not be delivered while viewing. SIP stream contains SEI information, requiring bitstream processing which adds latency. Motion is cloud delivered and slow/buggy. Snapshots must be pulled from a live stream, which can be expensive and use excessive bandwidth. **Ring Edge supports local video streaming**. Unable to configure codecs which may be unsuitable for remote streaming due to high bandwidth, and requires transcoding.|
|Arlo        |Cloud|    C|     D|            F|         D|      N|    C|Camera can not be pre buffered because motion events will not be delivered while viewing. Two Way Audio is not implemented. Motion is cloud delivered and slow/buggy. Snapshots must be pulled from a live stream, which can be expensive and use excessive bandwidth.|
|Google Gen 2|Cloud|     C|     F|            F|         F|      Y|   D|Camera can not be pre buffered because motion events will not be delivered while viewing. Spotty motion events. Difficult setup. No snapshots. Do not buy.|
|Nest        |Cloud|     F|     D|            F|         D|      Y|   D|Camera can not be pre buffered because motion events will not be delivered while viewing. Spotty motion events. Difficult setup. Spotty snapshots. Do not buy.|
