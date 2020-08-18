# Test vectors having issues:

* DRM (modern) / [Wowza] Widevine Static SegmentTemplate:
    * Last audio and video segments are not available, at index 66 (10 sec duration segments, for a mediaPresentationDuration of PT10M58.028S)


* LIVE (Dynamic MPD) / [Wowza] Clear Dynamic SegmentList:
* DRM (modern) / [Wowza] Widevine Dynamic SegmentList:
    * Playback not starting (issue with SegmentList and startNumber attribute)


* Thumbnails / SegmentNumber:
    * The last audio segment at index/number 184 is not available (the attribute "endNumber=183" is set for the audio segment template, but not supported by dash.js)

