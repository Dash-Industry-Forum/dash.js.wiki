## Description

During playback of dynamic presentations, a wall wall clock is used as the timing reference for DASH client decisions. This is a synchronized clock shared by the DASH client and service [1].

It is critical to synchronize the clocks of the DASH client and service when using a dynamic presentation because the MPD timeline of a dynamic presentation is mapped to wall clock time and many playback decisions are clock driven and assume a common understanding of time by the DASH client and service [1].

Clock synchronization mechanisms are described by UTCTiming elements in the MPD ([DASH] 5.8.4.11) [1].

For further information please check the References [1] and [2].

## Clock synchronization in dash.js
dash.js supports multiple schemeIdUri and value combinations for clock synchronization:

```javascript
    'urn:mpeg:dash:utc:http-head:2014': _httpHeadHandler,
    'urn:mpeg:dash:utc:http-xsdate:2014': _httpHandler.bind(null, _xsdatetimeDecoder),
    'urn:mpeg:dash:utc:http-iso:2014': _httpHandler.bind(null, _iso8601Decoder),
    'urn:mpeg:dash:utc:direct:2014': _directHandler,

    // some specs referencing early ISO23009-1 drafts incorrectly use
    // 2012 in the URI, rather than 2014. support these for now.
    'urn:mpeg:dash:utc:http-head:2012': _httpHeadHandler,
    'urn:mpeg:dash:utc:http-xsdate:2012': _httpHandler.bind(null, _xsdatetimeDecoder),
    'urn:mpeg:dash:utc:http-iso:2012': _httpHandler.bind(null, _iso8601Decoder),
    'urn:mpeg:dash:utc:direct:2012': _directHandler,
```

The default timing source in dash.js uses the following schemeIdUri/value combination:
```javascript
 defaultTimingSource: {
   scheme: 'urn:mpeg:dash:utc:http-xsdate:2014',
   value: 'http://time.akamai.com/?iso&ms'
}
```
`UTCTiming` elements in the MPD take precedence over the default timing source specified in the settings.

### Regular synchronization
By default, dash.js performs a clock synchronization at playback start and after each MPD update. 

#### Synchronization at startup
At playback start an initial request to the timing server is issued. The offset between the client and the server clock is calculated as described in Section _Offset calculation_.

In addition, dash.js performs a predefined number of background requests to verify the initially calculated offset. The number of background attempts can be adjusted in the settings:

```javascript
player.updateSettings({
  streaming: {
    utcSynchronization: {
      backgroundAttempts: 2
    }
  }
})
```

For further details on background synchronization check the Section _Background synchronization_

#### Synchronization after MPD updates
By default, dash.js initiates a synchronization request after each MPD update. This behavior is modified by certain settings parameters. The general workflow is as follows:

An MPD update triggers an event to attempt a clock synchronization. The `TimeSyncController` handles the event and checks if a synchronization request is to be made:

```javascript
    function _shouldPerformSynchronization() {
        try {
            const timeBetweenSyncAttempts = settings.get().streaming.utcSynchronization.timeBetweenSyncAttempts;

            if (!timeOfLastSync || !timeBetweenSyncAttempts || isNaN(timeBetweenSyncAttempts)) {
                return true;
            }

            return ((Date.now() - timeOfLastSync) / 1000) >= timeBetweenSyncAttempts;
        } catch (e) {
            return true;
        }
    }
```

`_shouldPerformSynchronization()` compares the current wallclock time against the time of the last sync attempt. If the difference is larger than `timeBetweenSyncAttempts` a synchronization request is issued.

The initial time between the sync attempts can be configured the following way:

```javascript
player.updateSettings({
  streaming: {
    utcSynchronization: {
      timeBetweenSyncAttempts: 30
    }
  }
})
```
#### Post-synchronization parameter adjustment
After each regular synchronization attempt dash.js adjusts the `timeBetweenSyncAttempts` parameter based 

### Synchronization after download errors
In addition to regular synchronization attempts dash.js triggers a background synchronization in case requests to media segments result in errors (e.g 404 errors). This is to make sure that the client clock is still synchronized and the request error is not caused by an erroneous offset.

This feature can be enabled/disabled by adjusting the settings:
```javascript
player.updateSettings({
  streaming: {
    utcSynchronization: {
      enableBackgroundSyncAfterSegmentDownloadError: true
    }
  }
})
```

### Background synchronization

### Offset calculation

### Configuration example

## References
* [1] [DASH-IF Implementation Guidelines](https://dashif-documents.azurewebsites.net/Guidelines-TimingModel/master/Guidelines-TimingModel.html#clock-sync)
* [2] [DASH-IF IOP Guidelines](https://dash-industry-forum.github.io/docs/DASH-IF-IOP-v4.3.pdf)