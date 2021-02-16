dash.js offers support for playback of DRM protected content. In this context, multiple adjustments can be made:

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

## Licenser server settings
In order to specify the license server for a specific key system dash.js defines the following API:

```javascript
const protData = {
   "com.widevine.alpha": {
       "serverURL": "https://drm-widevine-licensing.axtest.net/AcquireLicense"
     },
   "com.microsoft.playready": {
       "serverURL": "https://drm-playready-licensing.axtest.net/AcquireLicense"
     }
};

player.setProtectionData(protData);
```

## Key system priority
In some cases the underlying platform supports multiple DRM systems, for instance Widevine and Playready. In order to prioritize a specific system in the players selection process the `priority` attribute can be used:

```javascript
{
    "com.widevine.alpha": {
        "serverURL": "someurl",
        "priority": 1
    },
    "com.microsoft.playready": {
        "serverURL": "someurl",
        "priority": 2
    }
}
```
In this case, dash.js checks for the support of Widevine before Playready.

## DRM specific headers
License servers might require custom headers in order to provide a valid license. dash.js allows the addition of custom headers:

```javascript
const protData = {
   "com.microsoft.playready": {
        "serverURL": "https://drm-playready-licensing.axtest.net/AcquireLicense",
        "httpRequestHeaders": {
             "custom-header": "data"
        }
    }
};
player.setProtectionData(protData)
```


## Modifying the license payload
In addition, dash.js allows the modification of the license request payload and the license response body.

### License request modification
In order to modify the license request, filter functions can be added and removed dynamically.

Note: The filter functions are reset when calling `player.destroy()`. 

```javascript
const player = dashjs.MediaPlayer().create();
const callback = (payload) => {
   return new Promise((resolve,reject) => {
    resolve(payload)
  })
}
player.initialize(video, url, false);
player.registerLicenseRequestFilter(callback)
```

```javascript
player.unregisterLicenseRequestFilter(callback)
```

The registered functions are called within the `ProtectionController` class before the license request is send to the license server

```javascript
let licenseRequest = new LicenseRequest(url, reqMethod, responseType, reqHeaders, withCredentials, messageType, sessionId, reqPayload);
applyFilters(licenseRequestFilters, licenseRequest).then(() => {
   doLicenseRequest(licenseRequest, LICENSE_SERVER_REQUEST_RETRIES, timeout, onLoad, onAbort, onError);
});
```

### License response modification
In order to modify the license response, filter functions can be added and removed dynamically:

```javascript
const player = dashjs.MediaPlayer().create();
const callback = (payload) => {
   return new Promise((resolve,reject) => {
    resolve(payload)
  })
}
player.initialize(video, url, false);
player.registerLicenseResponseFilter(callback)
```

```javascript
player.unregisterLicenseResponseFilter(callback)
```

## Examples
Multiple samples implementing the functionalities described in this documentation can be found [here](http://reference.dashif.org/dash.js/nightly/samples/) in the DRM section.


## References
[1] [dash.js: License acquisition for multiple EME versions](https://websites.fraunhofer.de/video-dev/dash-js-license-acquisition-for-multiple-eme-versions/)