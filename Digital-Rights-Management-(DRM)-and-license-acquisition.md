dash.js offers support for playback of DRM protected content. In this context, multiple adjustments can be made

## Different versions of the EME

The [EME](https://www.w3.org/TR/encrypted-media/) is the API that enables playback of protected content in the browser. It provides the necessary function calls to discover and interact with the underlying DRM system. Like any other API, EME changed over time and the current version is a lot different compared to the one in 2013. While desktop and mobile browsers are frequently updated, some embedded devices and set-top boxes are still running on outdated or even customized versions of the EME. For that reason dash.js detects the EME version on the client and triggers the right API functions [1]. 

By default, dash.js ships with support for three different versions of EME:

* **ProtectionModel_01b.js**: initial implementation of the EME, implemented by Google Chrome prior to version 36. This EME version is not-promised based and uses outdated or prefixed events like “needkey” or “webkitneedkey”.
* **ProtectionModel_3Feb2014.js**:  implementation of EME APIs as of the 3 Feb 2014 state of the specification. Implemented by Internet Explorer 11 (Windows 8.1). 
* **ProtectionModel_21Jan2015.js**: most recent EME implementation. Latest changes in the EME specification are added to this model and It supports the promised-based EME function calls.

The detection of the appropriate EME version is done automatically in `Protection.js`:

```javascript
if ((!videoElement || videoElement.onencrypted !== undefined) &&
  (!videoElement || videoElement.mediaKeys !== undefined)) {
   logger.info('EME detected on this user agent! (ProtectionModel_21Jan2015)');
   return ProtectionModel_21Jan2015(context).create();
} else if (getAPI(videoElement, APIS_ProtectionModel_3Feb2014)) {
   logger.info('EME detected on this user agent! (ProtectionModel_3Feb2014)');
   return ProtectionModel_3Feb2014(context).create();
} else if (getAPI(videoElement, APIS_ProtectionModel_01b)) {
   logger.info('EME detected on this user agent! (ProtectionModel_01b)');
   return ProtectionModel_01b(context).create();
} else {
   logger.warn('No supported version of EME detected on this user agent! - Attempts to play encrypted content will fail!');
   return null;
}
```

## References
[1] [dash.js: License acquisition for multiple EME versions](https://websites.fraunhofer.de/video-dev/dash-js-license-acquisition-for-multiple-eme-versions/)