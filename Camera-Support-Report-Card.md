# Table of Contents 

* [Buyer's Guide](https://github.com/koush/scrypted/wiki/Camera-Buyer's-Guide#buyers-guide)
* [Report Card](https://github.com/koush/scrypted/wiki/Camera-Support-Report-Card/#report-card)
* [Codec Settings](https://github.com/koush/scrypted/wiki/Codec-Settings)
  * The codec settings advise these grades and recommendations.

# Report Card

This report card is intended to help guide your purchasing decisions.
* **Do not buy cloud cameras if you want smooth streaming or NVR support.**
* Cameras with a B Codec rating or lower are non-configurable and not recommended.
* Notes per plugin are included after the report card.

|Manufacturer|Local|Codecs|Bitrate|Motion|Two Way Audio|Snapshots|Doorbell|HKSV|
|------------|-----|------|-------|------|-------------|---------|--------|----|
|Hikvision   |Local|     A|      A|     A|            A|        A|       N|   A|
|Amcrest     |Local|     A|      A|     A|            A|        A|       Y|   A|
|Unifi       |Local|     A|      B|     A|            A|        C|       Y|   A|
|ONVIF       |Local|     A|      A|     B|            A|        A|       Y|   A|
|Reolink     |Local|    A-|      A|     C|           A*|        A|       Y|   A|
|Tapo        |Local|    A-|      A|     C|            A|        F|       Y|   A|


### DO NOT BUY

|Manufacturer|Local|Codecs|Bitrate|Motion|Two Way Audio|Snapshots|Doorbell|HKSV|
|------------|-----|------|-------|------|-------------|---------|--------|----|
|Ring        |Cloud|     D|      F|     D|            A|        D|       Y|   C|
|Tuya        |Cloud|     C|      F|     B|            F|        D|       N|   C|
|Arlo        |Cloud|     C|      F|     D|            F|        D|       N|   C|
|Google Gen 2|Cloud|     C|      F|     F|            F|        F|       Y|   D|
|Nest        |Cloud|     F|      F|     D|            F|        D|       Y|   D|

## Unifi

This is the only local camera known to support the Opus audio codec, which is the ideal codec for streaming. Snapshots are only refreshed every 10 seconds. Offers 3 streams. Unifi does not support per stream configurable bitrate. This leaves Scrypted NVR's adaptive bitrate feature a bit crippled.

## Amcrest

The `Amcrest Two Way Audio` option can be buggy. If the camera supports `ONVIF Two Way Audio`, use that. Do not buy Amcrest Smart Home `ASH-` models. Those are not compatible with Scrypted. The `AD-` models work great.                                                

Refer to [Codec Settings](https://github.com/koush/scrypted/wiki/Codec-Settings) for how to set audio codecs

## Hikvision

Audio codec must be set to G711ulaw (PCM-ulaw) for two way audio to work.

## Onvif

Not all ONVIF cameras support motion events and two way audio. For example, Hikvision and Amcrest support both, but Reolink only supports Motion.

## Reolink

Offers 5 streams. 3 RTMP and 2 RTSP. RTSP is preferred by Scrypted but the Reolink implementation has been observed to be buggy on some models. This may be resolved with firmware updates, possibly. Motion detection seems spotty. Two way audio is only supported on the Doorbell.

## Tapo

Motion detection seems spotty. The camera does not have a snapshot url. That means snapshots are decoded from the video stream, and this causes additional CPU load.

## Ring

Camera can't be prebuffered because motion events will not be delivered while viewing. SIP stream contains SEI information, requiring bitstream processing which adds latency. Motion is cloud delivered and slow/buggy. Snapshots can't be requested while someone is viewing the stream and must be pulled from a live stream. This can be expensive and will use excessive bandwidth. **Ring Edge supports local video streaming**. Unable to configure codecs which may be unsuitable for remote streaming due to high bandwidth, and requires transcoding.

## Arlo

Camera can't be prebuffered because motion events will not be delivered while viewing. Two Way Audio is not implemented. Motion is cloud delivered and slow/buggy. Snapshots can't be requested while someone is viewing the stream and must be pulled from a live stream. This can be expensive and will use excessive bandwidth.

## Google Camera Gen 2

Camera can't be prebuffered because motion events will not be delivered while viewing. Spotty motion events. Difficult setup. No snapshots. Do not buy. Throw in garbage.

## Nest

Camera can't be prebuffered because motion events will not be delivered while viewing. Spotty motion events. Difficult setup. Spotty snapshots. Do not buy. Throw in garbage.

## Tuya

No notes yet. Seems better than other cloud cameras, but still severely limited.
