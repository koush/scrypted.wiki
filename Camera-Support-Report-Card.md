# Table of Contents 

* [Buyer's Guide](https://github.com/koush/scrypted/wiki/Camera-Support-Report-Card/#buyers-guide)
* [Report Card](https://github.com/koush/scrypted/wiki/Camera-Support-Report-Card/#report-card)
* [Codec Settings](https://github.com/koush/scrypted/wiki/Codec-Settings)
  * The codec settings advise these grades and recommendations.

# Buyers Guide

For optimal Scrypted performance in HomeKit, Alexa, Google Home, and [Scrypted NVR](https://demo.scrypted.app/#/demo), look for:
  * Local RTSP
  * Wired connection (power over ethernet). Use wireless sparingly.
  * 2-3 (sub)streams. More sub streams provides Scrypted with the flexibility to provide the best stream for any connection.
  * Configurable bitrate.

I strongly recommend buying Unifi cameras, but this Buyer's Guide will focus on cameras that do not require adoption into the Unifi ecosystem. One can generally find better cameras at lower prices and more flexibility in choices.

None of these links are affiliate links. The links are ones that [@koush](https://github.com/koush) has personally purchased and tested. Please verify that the link corresponds with the given model number, as the listing under the link may change. 

## Doorbell

[Amcrest AD410](https://www.amazon.com/Amcrest-Doorbell-Detection-Weatherproof-Wide-Angle/dp/B091KMT9GB/ref=sr_1_1?crid=1Y6SVFORAH6GS&keywords=ad410&qid=1669356288&s=electronics&sprefix=ad410%2Celectronics%2C145&sr=1-1&ufe=app_do%3Aamzn1.fos.18ed3cb5-28d5-4975-8bc7-93deae8f9840) is the only good choice besides the Unifi G4 Doorbells.
Using a two way audio camera and combining it with a smart button to create a device group doorbell in Scrypted is a flexible and reliable solution. Within HomeKit, Google Home, and Alexa, the doorbell group will behave exactly like any other Doorbell. See the [DIY Doorbell](https://github.com/koush/scrypted/wiki/Do-It-Yourself-Doorbell).

## 8MP/4K Cameras

  * One Way Audio
    * [Amcrest IP8M-T2669EW-AI](https://www.amazon.com/gp/product/B08CWGJY37/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1): At $100, this has 3 streams, and seems to be mispriced?
    * Hivkision models with 3 streams such as DS-2CD2086G2-IU are highly recommended, but 2 streams is totally fine too.
    * Reolinks are cheap but only have 2 streams. Verify that they support h264 on the 4k stream before purchasing.
  * Two Way Audio
    * [Hikvision (Hitosino) DS-2CD2386G2-ISU/SL](https://www.amazon.com/Outdoor-AcuSense-Security-Detection-DS-2CD2386G2-ISU/dp/B09H2T93W5/ref=sr_1_5?crid=30V71OA4O3K4W&keywords=DS-2CD2386G2-ISU%2FSL&qid=1669360972&sprefix=ds-2cd2386g2-isu%2Fsl%2Caps%2C106&sr=8-5&ufe=app_do%3Aamzn1.fos.18ed3cb5-28d5-4975-8bc7-93deae8f9840&th=1): Stunning picture quality.

## 4MP/2K Cameras

  * PoE
    * One Way Audio
      * [Amcrest IP5M-T1179EW](https://www.amazon.com/Amcrest-5-Megapixel-NightVision-Weatherproof-IP5M-T1179EW-28MM/dp/B083G9KT4C/ref=sr_1_2_sspa?crid=3GF8K377TKHYI&keywords=amcrest+4mp&qid=1669361597&sprefix=amcrest+4mp%2Caps%2C156&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)
      * Any Amcrest, Hikvision (Hitosino), or Reolink is fine really.
    * Two Way Audio
      * [Hikvision DS-2CD2346G2-ISU/SL](https://www.amazon.com/HITOSINO-Acusense-Darkfighter-Camera-Built/dp/B092MGTHNS/ref=sr_1_10?crid=1SNGDCXTCUTQ7&keywords=hitosino%2Btwo%2Bway&qid=1669354931&s=electronics&sprefix=hitosino%2Btwo%2Bway%2Celectronics%2C105&sr=1-10&ufe=app_do%3Aamzn1.fos.18ed3cb5-28d5-4975-8bc7-93deae8f9840&th=1)
  * Wireless
    * One Way Audio
      * [Tapo C310](https://www.amazon.com/security-camera-wireless-outdoor-tapo/dp/B08LHG2W7Y/ref=asc_df_B08LHG2W7Y/?tag=hyprod-20&linkCode=df0&hvadid=600153859656&hvpos=&hvnetw=g&hvrand=18132377741092454297&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9033320&hvtargid=pla-1129824239938&th=1)
      * Reolink is a good option for wireless cameras.
    * Two Way Audio
      * [Amcrest IP4M-1041](https://www.amazon.com/Amcrest-UltraHD-Security-4-Megapixel-IP4M-1041W/dp/B095XD17K5/ref=sr_1_1_sspa?crid=27ASRHBUE0BM4&keywords=4mp+amcrest&qid=1669355229&s=electronics&sprefix=4mp+amcrest%2Celectronics%2C107&sr=1-1-spons&ufe=app_do%3Aamzn1.fos.18ed3cb5-28d5-4975-8bc7-93deae8f9840&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1): Indoor only. Have not found a good outdoor wireless two way audio camera besides the Unifi G4 Instant.

## 1080P/2MP

The price point difference between 1080p and 2K is minimal, just get a 2K camera and run it at 1080p if you must. The same brand recommendations as 2K apply.

# Report Card

This report card is intended to help guide your purchasing decisions.
* **Do not buy cloud cameras if you want smooth streaming or NVR support.**
* Cameras with a B Codec rating or lower are non-configurable and not recommended.
* Notes per plugin are included after the report card.

|Manufacturer|Local|Codecs|Bitrate|Motion|Two Way Audio|Snapshots|Doorbell|HKSV|
|------------|-----|------|-------|------|-------------|---------|--------|----|
|Unifi       |Local|    A+|      B|     A|            A|        C|       Y|   A|
|Amcrest     |Local|     A|      A|     A|            A|        A|       Y|   A|
|Hikvision   |Local|     A|      A|     A|            A|        A|       N|   A|
|ONVIF       |Local|     A|      A|     A|            A|        A|       Y|   A|
|Reolink     |Local|    A-|      A|     A|            F|        A|       Y|   A|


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

## Hikvision

Audio codec must be set to G711ulaw (PCM-ulaw) for two way audio to work.

## Onvif

Not all ONVIF cameras support motion events and two way audio. For example, Hikvision and Amcrest support both, but Reolink only supports Motion.

## Reolink

Offers 5 streams. 3 RTMP and 2 RTSP. RTSP is preferred by Scrypted but the Reolink implementation has been observed to be buggy on some models. This may be resolved with firmware updates, possibly. Reolink does not provide an API for two way audio. If this were resolved, Reolink would be a strong recommendation for cameras and doorbells.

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
