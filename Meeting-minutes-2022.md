## Meeting minutes 10.11.2022
Participants: Stephan Schreiner, Torbjörn Einarsson, Will Law, Gwendal Simon, Cise Midoglu, Casey Occhialini, Daniel Silhavy

## Version 4.5.0

- Released: 28.09.2022

### Main changes  (complete release notes can be found at the link below)

- Features
  - Add support for content steering as defined in the [IOP specification](https://dashif.org/docs/DASH-IF-CTS-00XX-Content-Steering-Community-Review.pdf)
  - New playback catchup seeking/pausing logic: Adjust the liveDelay when the user seeks/pauses. Then catchup mode is applied with the new live delay as target value.By calling player.seekToLive() the app can jump back to this original live delay
  - Allow requests to be modified in an async manner.
  - Matcher" for the XML parser; it checks @lang attributes read from MPDs and normalizes them into a BCP-47 compliant format. In addition, normalize language tags provided through dash.js' setInitialMediaSettingsFor()-API as Strings, while using RegExp through this API is maintained.
- Improvements/ Bugfixes
  - Fixes the selection of a key system with parameters specified by the application. As an example, the robustnessLevel can be specified individually for audio and video tracks. Before this PR, only one of the provided values was used, either audio or video.
  - Lower minPlaybackRateChange for non-Safari browsers depending on the maximum catchup rate. Otherwise the target live delay is not reached for low catchup rates.

### Release information

- Complete Release notes: [https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.5.0](https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.5.0)
- Reference Player: [https://reference.dashif.org/dash.js/v4.5.0/samples/dash-if-reference-player/index.html](https://reference.dashif.org/dash.js/v4.5.0/samples/dash-if-reference-player/index.html)
- Samples: [https://reference.dashif.org/dash.js/v4.5.0/samples/index.html](https://reference.dashif.org/dash.js/v4.5.0/samples/index.html)

## Version 4.5.1

- [https://github.com/Dash-Industry-Forum/dash.js/milestone/51](https://github.com/Dash-Industry-Forum/dash.js/milestone/51)
- Release date: Tomorrow, 2022-11-11

### Done

- Fix a bug that lead to wrong selection of initial WebVTT track
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4086](https://github.com/Dash-Industry-Forum/dash.js/pull/4086)
- This PR adds an example which shows how a dash.js player can be connected to a TimingObject.
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4064](https://github.com/Dash-Industry-Forum/dash.js/pull/4064)
  - See Demuxed Talk
  - What happens when player buffers
  - Is there a master
    - How is the master selected? Always the first one
- Separate settings matcher functions to work on each of the properties provided by the application individualy
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4018](https://github.com/Dash-Industry-Forum/dash.js/pull/4018)
- Separate playbackRate into a min and max value. This means the application of rates can be the same between ServiceDescription and dash.js settings.
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4054](https://github.com/Dash-Industry-Forum/dash.js/pull/4054)
- Add settings attribute to define manifest request timeout value
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4082](https://github.com/Dash-Industry-Forum/dash.js/pull/4082)
- Fix buffer pruning range for buffer ahead: Use continuous buffer to not introduce gaps.
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4056](https://github.com/Dash-Industry-Forum/dash.js/pull/4056)
- Fix Typescript typing in MediaPlayer.on() method
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4058](https://github.com/Dash-Industry-Forum/dash.js/pull/4058)
- Limit the seek range to the duration of the content
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4057](https://github.com/Dash-Industry-Forum/dash.js/pull/4057)
- Add min width to video time of Controlbar to overcome issues when seeking between a time less than one hour and a time larger than one hour
  - [https://github.com/Dash-Industry-Forum/dash.js/commit/2a398d841796c36c451ca96a75d61d002e7a6151](https://github.com/Dash-Industry-Forum/dash.js/commit/2a398d841796c36c451ca96a75d61d002e7a6151)
- Fix rounding issue when finding right time to seek over gaps
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4068](https://github.com/Dash-Industry-Forum/dash.js/pull/4068)
- Some platforms provide changeType as a function but actually using it causes problems when switching between tracks with different codecs. This PR adds a settings flag to disable the usage of changeType even when it is available on the platform.
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4069](https://github.com/Dash-Industry-Forum/dash.js/pull/4069)
- Only run Github actions if we are on the official repository
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4079](https://github.com/Dash-Industry-Forum/dash.js/pull/4079)
- Add supplementalProperties to index.d.ts and MediaInfo.js
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4080](https://github.com/Dash-Industry-Forum/dash.js/pull/4080)
- Catch errors when applying styles ob WebVTT cue
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4081](https://github.com/Dash-Industry-Forum/dash.js/pull/4081)
- Fix an issue that causes an exception when calling extendedFilter an empty string
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/4085](https://github.com/Dash-Industry-Forum/dash.js/pull/4085)
- Set minimum catchup rate in LL testplayer to -0.1
  - [https://github.com/Dash-Industry-Forum/dash.js/commit/b63d175ad85c0c622a4af466560895b54b067788](https://github.com/Dash-Industry-Forum/dash.js/commit/b63d175ad85c0c622a4af466560895b54b067788)

## Version 4.6.0

- Improved XML parsing
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/3412](https://github.com/Dash-Industry-Forum/dash.js/pull/3412)

## Backlog

- Support for adaptation-set-switching \<SupplementalProperty\>
- Content Steering
  - Optimizations: [https://github.com/Dash-Industry-Forum/dash.js/issues/4034](https://github.com/Dash-Industry-Forum/dash.js/issues/4034)
  - Compare to next iteration of specification
  - Use LiveSim as a steering server?
    - Different encodings for the n CDNs
    - Different subtitles
  - Content Steering Server spec coming from CTA WAVE
    - Will to reach out to Zach and discuss with Apple
  - Steering Content from Will
    - [https://dash.akamaized.net/akamai/tos/tears-live-steering-2.mpd](https://dash.akamaized.net/akamai/tos/tears-live-steering-2.mpd)
- Support for CMSD
- ABR optimizations
  - [https://github.com/Dash-Industry-Forum/dash.js/pull/3776](https://github.com/Dash-Industry-Forum/dash.js/pull/3776)
- Multiperiod improvements
  - Consistent track selection
  - CBS doing some stuff
- ARI track
  - Parse track information and dispatch them via event
  - Discussion in Live TF
- PRFT box parsing
  - Additional logic required to use this information
- MSE in webworkers
- Preload functionality
  - Prebuffer segments in virtual buffer before appending them via MSE
  - Enables ad insertion on HbbTV devices that typically only have one decoder
- Custom rendering of WebVTT instead of native rendering
  - [https://github.com/Dash-Industry-Forum/dash.js/tree/fix/webvttHbbtv](https://github.com/Dash-Industry-Forum/dash.js/tree/fix/webvttHbbtv)
  - [https://github.com/Dash-Industry-Forum/dash.js/issues/4032](https://github.com/Dash-Industry-Forum/dash.js/issues/4032)
- Textrack Optimizations?
  - See Dan Sparacios talk from Demuxed
- Improve developer documentation
- New reference UI
- New/Improved controlbars
  - Export as a module
  - React, Vue?
  - Student project?
  - Mux MediaChrome project, web component based UI can be used with dash.js
- ABR testbed
  - Collect test results of open-source players to test against
  - Competing clients in same limited network
  - Discussing synergies and cooperation in SVTA - Players and Playback Study Group Call
- New documentation based on Github pages
  - Current draft: [https://github.com/dsilhavy/dashjs-jekyll-documentation](https://github.com/dsilhavy/dashjs-jekyll-documentation)

## Other items

- dash.js awards
  - Extend deadline to May or say no submissions achieve the criteria
    - Hand out at F2F meeting in May
  - Use money for challenge or other related task
    - [https://2023.acmmmsys.org/participation/challenges/](https://2023.acmmmsys.org/participation/challenges/)
    - No clear solution
    - Dashboards and quality assessment tool required
    - @Daniel: Create thread on Github
- Move to Akamai CDN
  - Example:
    - [https://cdn.dashjs.org/dash.js/nightly/samples/dash-if-reference-player/index.html](https://cdn.dashjs.org/dash.js/nightly/samples/dash-if-reference-player/index.html)
    - [http://reference.dashif.org/dash.js/nightly/samples/dash-if-reference-player/index.html](http://reference.dashif.org/dash.js/nightly/samples/dash-if-reference-player/index.html)
  - Adjust CNAME, @Daniel to send mail to Angela
- Presentations
  - Will: DASH Content Steering - [https://www.facebook.com/atscaleevents/videos/413100761015390/](https://www.facebook.com/atscaleevents/videos/413100761015390/)
  - Daniel: Streamlining WebRTC and DASH for Near-Real-Time Media Delivery
  - Demuxed
    - Recordings to be published
    - Will, Ali, Cise, Chris

## Meeting minutes 11.08.2022
Participants:  Ali Begen, Casey Occhialini, Daniel Silhavy

### 4.4.1

-   Released: 25.07.2022

#### Main changes (complete release notes can be found at the link below)

-   Add support for specifying the start time of the stream as part of
    the initialize or the attachSource call. A demo can be found here

-   Fix errors when dispatching inline and inband events after manifest
    refreshes

-   ABR: Fix bugs in abandon request workflow and enable the rule by
    default

-   Check for keyPairs in clearkeys object before updating the key
    session

 

#### Release information

-   Complete
    Release notes: <https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.4.1>

-   DASH-IF Hosted
    Player:  <https://reference.dashif.org/dash.js/v4.4.1/samples/dash-if-reference-player/index.html>

-   Samples
    Page: <https://reference.dashif.org/dash.js/v4.4.1/samples/index.html>

 

### Next release (4.5.0)

-   <https://github.com/Dash-Industry-Forum/dash.js/milestone/50>

#### Done

-   Fix: Initialize DRM with robustnessLevel settings

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4023>

-   Implement new catchup seeking/pausing logic as discussed during the
    F2F

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4003>

    -   Adjust live delay when user seeks and pauses the video and then
        apply catchup mechanism at this new target delay

    -   Save the original live delay and allow the app to seek back to
        this initial value by calling *player.seekToLive*

    -   *latencyThreshold* has been removed

-   Lower minPlaybackRateChange for non Safari browsers depending on the
    maximum catchup rate

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4020>

-   Add user agent parser to enable reliable browser name and version
    parsing

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4001>

-   Fix stalling when using buffer.fastSwitchEnabled. 

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4004>

-   Pass URL info to modifyRequestHeader

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/3996>

-   Add hashtag mechanism to sample sections

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4002>

    -   Example: <https://reference.dashif.org/dash.js/nightly/samples/index.html#LiveLowLatency>

-   Add popup notification to low latency testplayer page

    -   <https://github.com/Dash-Industry-Forum/dash.js/commit/09c5016b69cd8eaf2d69a9b2a5839646ce8a4aa1>

-   Fix wrong call to \_abortBeforeAppend

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4019>

#### In Progress (might be part of this release)

-   Looking into throughput and ABR

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/3776>

    -   Fix for
        AbandonRequestRule: <https://github.com/Dash-Industry-Forum/dash.js/pull/3944>

    -   Implemented Resource Timing API for XHR

        -   <https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API>

    -   Found an issue with current XHR throughput calculation

        -   Progress event is used, "firstByteDate" is set to timestamp
            of first progress event. By then already some bytes have
            been received. The timestamp does not account for those
            bytes since firstByteDate is used as the starting timestamp.
            See slides for detailed
            explanation: <https://members.dashif.org/wg/dash_js/document/4682>

    -   Currently, reworking code structure for throughput calculation
        and adding new calculation methods

        -   Split storing of traces and concrete calculation into
            ThroughputModel and ThroughputController classes 

        -   Harmonic mean (new), Arithmetic mean, Exponential Weighted
            Moving Average

        -   Any other method? LSTM (Long short-term memory)?

    -   Timeout should be relative to segment duration

    -   Abandon segment download before running into an empty buffer

    -   Related issues

        -   Separate project board for related
            issues: <https://github.com/Dash-Industry-Forum/dash.js/projects/3> 

        -   Abandon request rule
            : <https://github.com/Dash-Industry-Forum/dash.js/issues/3840>

        -   Stability at high
            bitrates: <https://github.com/Dash-Industry-Forum/dash.js/issues/3853>

        -   CMCD mtp
            field: <https://github.com/Dash-Industry-Forum/dash.js/issues/3740>

        -   Low latency throughput
            calculation: <https://github.com/Dash-Industry-Forum/dash.js/issues/3538>

-   CMCD Whitelisting

### Future topics

-   Improved track selection

    -   PRs from Dolby incoming

    -   <https://github.com/Dash-Industry-Forum/dash.js/issues/3976>

    -   <https://github.com/Dash-Industry-Forum/dash.js/issues/3961>

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4015>

    -   <https://github.com/Dash-Industry-Forum/dash.js/pull/4018>

-   Multiperiod improvements

    -   Consistent track selection

    -   CBS doing some stuff

-   ARI track

    -   Parse track information and dispatch them via event

    -   Discussion in Live TF

-   PRFT box parsing

-   Content Steering

    -   Server needed, but could easily be added

    -   Document: <https://onedrive.live.com/edit.aspx?resid=D699C028F8104923!42739&ithint=file%2cdocx&authkey=!AGAGj2Ol2gjLgS4>

    -   F2F discussion item

-   Support for adaptation-set-switching \<SupplementalProperty>

-   MSE in webworkers

-   Improve developer documentation

-   New reference UI

-   New/Improved controlbars

    -   Export as a module

    -   React, Vue?

    -   Student project?

    -   Mux MediaChrome project, web component based UI can be used with
        dash.js

-   Improved XML parsing

    -   Push up in priority

    -   Compare the object model

    -   Discuss in the F2F

    -   Might improve the existing library

        -   update

        -   remove unused non "\_asArray" representation

-   ABR testbed

    -   Collect test results of open-source players to test against

    -   Competing clients in same limited network

    -   Discussing synergies and cooperation in SVTA - Players and
        Playback Study Group Call

-   New documentation based on Github pages

    -   Current
        draft: <https://github.com/dsilhavy/dashjs-jekyll-documentation> 

### Other items

-   Reference page incident: Company used dash.js in a way that kills
    our EC2 instances. Linked directly
    to <https://reference.dashif.org/dash.js/v3.2.2/dist/dash.all.debug.js> from
    their production app. Reference client hosted on GoDaddy was not
    available anymore.

    -   Conclusion/Plan: We move the reference client to
        cdn.dashjs.org/dashjs and use CNAME record to map to this URL.

    -   Daniel to upload all the relevant files and then do a check.


## Meeting minutes 14.07.2022
Participants: Stephan Schreiner, Will Law, Nicolas Weil, Daniel Silhavy

### Face to Face meeting

* 20th June : 13:00 - 18:00 
* Registration open: https://www.eventbrite.com/e/dashjs-face-to-face-meeting-2022-tickets-311628327717
* Meeting minutes: https://github.com/Dash-Industry-Forum/dash.js/wiki/European-2022-face-to-face-meeting,-June-20th

### 4.4.1 release
* Release candidate date: 15.07.2022
* Release date 22.07.2022

#### Features

* Add support for specifying the start time of the stream as part of the initialize or the attachSource call
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3988
  * VoD: Start time relative to first period
  * Live:
    * Option A: Start time relative to AST
    * Option B: Start time relative to DVRWindow.start
    * Option C: Start time relative to first period
    * Option D: Start time: UTC time
      * Use this one, aligns with posix attribute from MPD anchor
      * See annex C of 23009-1

#### Improvements
* JSDoc cleanup 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3968
* Dispatch volumechange from the native video element via dedicated MediaPlayerEvent
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3969
* Extends the License Request Complete event to include the original server response when DRM errors are reported
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3963
* Add example for multi audio tracks with initial track selection
  * https://github.com/Dash-Industry-Forum/dash.js/commit/b98673e661cd93dd5cd379a624b091a5160c8b77

#### Bugfixes

* Do not trigger inline and inband events multiple times after a manifesh refresh.
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3980
* Account for events defined in different periods in the EventController.js
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3984
  * In general: Increasing complexity for event handling
    * Inline & Inband events
    * Same IDs in different periods
    * Version 0 vs. Version 1 events
    * onReceive and onStart mode
    * Handling after MPD updates
      * Update events vs. ignore identical IDs
      * Do not dispatch onReceive again
    * Would be good to define test content for all the different variants with concrete expectations regarding client behavior.
      * Reach out to Rufael, Nicolas
        * AWS might have version 0 and version 1 events 
      * Extend EMSG sample player to allow users to specify own urls
        * http://reference.dashif.org/dash.js/nightly/samples/advanced/listening-to-SCTE-EMSG-events.html
* Fix for a rounding error not allowing BUFFERING_COMPLETED to get fired
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3985
* Fix _checkPortalSize and initialRatio caluculation for unsorted Representations in an AS
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3970
* Fix text track enabling for MSS live streams
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3966
* Fix bug in abandon request workflow. Also enable rule by default
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3944
* Use lastBitrateCachingInfo.enabled and lastMediaSettingsCachingInfo.enabled
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3953
* Check for keyPairs in clearkeys object before updating the key session
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3939
* Fix/clearkey from ref UI: Check for initData in protData before overwriting
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3942
* Fix SegmentTimeline's segment getter from requested time
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3928
* Fix wrong description of PLAYBACK_LOADED_DATA event
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3978
* Fix a bug that lead to undefined customParametersModel after calling Mediaplayer.reset()
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3979 

#### Open

* Fix d trace httpList metric reporting
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3986
* Overwrite manifest mediaPresentationDuration if duration mismatch
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3971
  * Only applied if enabled via settings and if mediaPresentationDuration is longer than Period durations. Any concerns with this?
 

### Next releases

#### In Progress

* ABR testbed
  * Collect test results of open-source players to test against
  * Competing clients in same limited network
  * Discussing synergies and cooperation in SVA - Players and Playback Study Group Call
* New documentation based on Github pages
  * Current draft: https://github.com/dsilhavy/dashjs-jekyll-documentation 
* Looking into throughput and ABR
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Fix for AbandonRequestRule: https://github.com/Dash-Industry-Forum/dash.js/pull/3944
  * Implemented Resource Timing API for XHR
    * https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API
  * Found an issue with current XHR throughput calculation
    * Progress event is used, "firstByteDate" is set to timestamp of first progress event. By then already some bytes have been received. The timestamp does not account for those bytes since firstByteDate is used as the starting timestamp. See slides for detailed explanation: https://members.dashif.org/wg/dash_js/document/4682
  * Currently, reworking code structure for throughput calculation and adding new calculation methods
    * Split storing of traces and concrete calculation into ThroughputModel and ThroughputController classes 
    * Harmonic mean (new), Arithmetic mean, Exponential Weighted Moving Average
    * Any other method? LSTM (Long short-term memory)?
  * Timeout should be relative to segment duration
  * Abandon segment download before running into an empty buffer
  * Related issues
    * Separate project board for related issues: https://github.com/Dash-Industry-Forum/dash.js/projects/3 
    * Abandon request rule : https://github.com/Dash-Industry-Forum/dash.js/issues/3840
    * Stability at high bitrates: https://github.com/Dash-Industry-Forum/dash.js/issues/3853
    * CMCD mtp field: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
    * Low latency throughput calculation: https://github.com/Dash-Industry-Forum/dash.js/issues/3538
  * CMCD Whitelisting

### Future topics

* Improved track selection
  * PRs from Dolby incoming
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3976
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3961
* Multiperiod improvements
  * Consistent track selection
  * CBS doing some stuff
* ARI track
  * Parse track information and dispatch them via event
  * Discussion in Live TF
* PRFT box parsing
* Adjusted catchup logic
  * See discussion at f2f
  * set the target live delay to the seek target. Catchup mechanism is applied at this “new” live delay. We need to maintain the original live delay if the user wants to seek back to the initial live edge.
* Content Steering
  * Server needed, but could easily be added
  * Document: https://onedrive.live.com/edit.aspx?resid=D699C028F8104923!42739&ithint=file%2cdocx&authkey=!AGAGj2Ol2gjLgS4
* Support for adaptation-set-switching <SupplementalProperty>
* MSE in webworkers
* Improve developer documentation
* New reference UI
* New/Improved controlbars
  * Export as a module
  * React, Vue?
  * Student project?
* Improved XML parsing
  * Push up in priority
  * Compare the object model
  * Discuss in the F2F
  * Might improve the existing library
    * update
    * remove unused non "_asArray" representation

### Other items

* Content Steering questions
  * BaseURLs can have same serviceLocation:
    * This attribute specifies a relationship between Base URLs such that BaseURL elements with the same @serviceLocation value are likely to have their URLs resolve to services at a common network location, for example a common Content Delivery Network.
    * DASH_pathway might report value of a BaseURL that is currently blacklisted. Is this ok?
    * Will to file update to spec: Adjust content steering spec to have unique serviceLocation element. No similar serviceLocation element for multiple BaseURLs
    * Nicolas: Different steering for ad and primary content. How to differentiate?
  * Might use different ServiceLocations for audio and video. What to report as DASH_pathway?
  * How to steer MPD location?
    * Location element needs an identifier like @serviceLocation
    * Or use full location as the id
      * Problems with query strings and token, strip them off in the player?
  * What to report as DASH_throughput? Segments might be coming from different BaseURLs/CDNs. Differentiate between audio and video?
    * Video preferred, only use audio if audio only manifest
## Meeting minutes 10.06.2022

Participants: Stephan Schreiner, Ali Begen, Casey Occialini, Nabajeet, Nicolas Weil, Daniel Silhavy

### Face to Face meeting
* 20th June : 13:00 - 18:00 
* Registration open: https://www.eventbrite.com/e/dashjs-face-to-face-meeting-2022-tickets-311628327717
* Proposed agenda: https://github.com/Dash-Industry-Forum/dash.js/discussions/3912
* Check remote participation
* Currently 21 registrations
* Stephan might have a discussion topic regarding audio, text processing, accessibility implementation in dash.js

### 4.4.1 / 4.5.0 release
Release date: tbd

#### Minor issues

##### Closed
* Check for keyPairs in clearkeys object before updating the key session
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3939
* Fix/clearkey from ref UI: Check for initData in protData before overwriting
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3942
* Fix SegmentTimeline's segment getter from requested time
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3928

##### Open
* Invalid frames using videos at 29.97fps and Smooth Streaming
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3933

#### Major issues

##### In Progress
* ABR testbed
  * Collect test results of open-source players to test against
  * Competing clients in same limited network
* New documentation based on Github pages
  * Current draft: https://github.com/dsilhavy/dashjs-jekyll-documentation 
* Looking into throughput and ABR
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Fix for AbandonRequestRule: https://github.com/Dash-Industry-Forum/dash.js/pull/3944
  * Implemented Resource Timing API for XHR
    * https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API
  * Found an issue with current XHR throughput calculation
    * Progress event is used, "firstByteDate" is set to timestamp of first progress event. By then already some bytes have been received. The timestamp does not account for those bytes since firstByteDate is used as the starting timestamp. See slides for detailed explanation: https://members.dashif.org/wg/dash_js/document/4682
  * Currently, reworking code structure for throughput calculation and adding new calculation methods
    * Split storing of traces and concrete calculation into ThroughputModel and ThroughputController classes 
    * Harmonic mean (new), Arithmetic mean, Exponential Weighted Moving Average
    * Any other method? LSTM (Long short-term memory)?
  * Timeout should be relative to segment duration
  * Abandon segment download before running into an empty buffer
  * Related issues
    * Separate project board for related issues: https://github.com/Dash-Industry-Forum/dash.js/projects/3 
    * Abandon request rule : https://github.com/Dash-Industry-Forum/dash.js/issues/3840
    * Stability at high bitrates: https://github.com/Dash-Industry-Forum/dash.js/issues/3853
    * CMCD mtp field: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
    * Low latency throughput calculation: https://github.com/Dash-Industry-Forum/dash.js/issues/3538

#### Future topics
* ARI track
  * Parse track information and dispatch them via event
  * @Daniel: Ask Thomas about slide deck explaining usage and use cases
* PRFT box parsing
* Content Steering
  * Server needed, but could easily be added
  * Document: https://onedrive.live.com/edit.aspx?resid=D699C028F8104923!42739&ithint=file%2cdocx&authkey=!AGAGj2Ol2gjLgS4
  * F2F discussion item
* Support for adaptation-set-switching <SupplementalProperty>
* MSE in webworkers
* Improve developer documentation
* New reference UI
* Improved XML parsing
  * Push up in priority
  * Compare the object model
  * Discuss in the F2F
  * Might improve the existing library
  *  update
  *  remove unused non "_asArray" representation

#### Other items
* Casey/CBS planning to do some contributions regarding multiperiod 

## Minutes 14th April 2022

Participants: Ali Begen, Nabajeet Barman, Will Law, Daniel Silhavy

### Version  4.4.0
* RC date set to 22nd April to finalize some open PRs
* Extended testing period due to changes in numerous classes
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/48

#### Closed
* Service Description and Catchup logic
  * Changed 62 files, extend RC testing period to two weeks: https://github.com/Dash-Industry-Forum/dash.js/pull/3831
  * Move catchup logic to a separate `CatchupController` class
  * Move ServiceDescription logic to a separate class `ServiceDescriptionController`
  * Remove `minDrift`, always apply catchup logic if enabled. Catchup can explicitly be disabled in Settings.js
    * Collect options and come back to DASH-IF
  * Remove `enableLowLatency` from `Settings.js`. Switch to low latency mode internally based on MPD parameters `availabilityTimeComplete=false`
    * Update documentation based on new features
  * Do not overwrite `Settings.js` parameters when applying the ServiceDescription logic.
  * Use `MediaPlayerModel` as a proxy between classes and Settings.js if additional logic needs to be applied and the settings can not be used 1:1
  * Add new class `CustomParametersModel` to save all callback functions and additional parameters defined by the app
  * Calculate the live latency at a central place `PlaybackController.computeAndSetLiveDelay`. Add notification to recalculate once settings are changed, see bullet below
  * Add `DISPATCH_KEY_MAP` to `Settings.js` to trigger events once a specific setting is updated
  * Fix minor bugs when applying catchup mechanism
  * Added support for <OperatingBandwidth>, using "minBitrate", "maxBitrate" and "initialBitrate" of settings objects
* CMCD whitelist
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3893
  * Whitelist implemented and merged, custom key/value pairs as part of next release
* Trigger event when AS is removed due to unsupported capabilities
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3910
* ECP: JSON stringify the license request payload to Clearkey servers
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3894
* Fix BOLA rule on track switch - empty audio buffer can lead to switch to lowest video quality
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3884
* Remove non-standard t metric from HttpList 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3883
* DVB Metrics reporting "withCredentials"
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3898
  * withCredentials: indicates whether or not cross-site Access-Control requests should be made using credentials such as cookies, authorization headers or TLS client certificates
* Update manifest url without re-initializing the player
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3900
  * Background:  Refresh CDN token on the manifest URL
* Fix concurrent internal seeks
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3903

#### In Progress
* Reduce export settings url length
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3918
* Playready UTF-8 vs UTF-16 encoded keymessage - Auto detection
  * Derive license request headers and license request challenge from key message. Automatically detect if UTF-16 or UTF-8
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3899
* Producer Reference Time - Adds calculation of liveDelay described in TS 103 285 Clause 10.20.4
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3895
  * Discussion on the usage of the PRFT values. agreed on additional change to account for Latency@min values
  * Rebase on top of current dev branch
* Bugfixes/Improvements
  * Gap jumping on Samsung devices
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3887
  * Long duration playback on Samsung - Playback stalling
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3888
  * Fix liniting errors - No consistent indent
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3921
### Next release

#### In Progress
* Looking into throughput and ABR
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Implemented Resource Timing API for XHR
    * https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API
    * Does not work for SegmentBase because no mapping to range, only to url
      * Add query parameters to identify the urls, could match the range
      * Could be used to tune default algorithm
    * Add relevant headers to livesim
    * Standard Akamai ll-livestream: https://cmafref.akamaized.net/cmaf/live-ull/2006350/akambr/out.mpd
  * Found an issue with current XHR throughput calculation
    * Progress event is used, "firstByteDate" is set to timestamp of first progress event. By then already some bytes have been received. The timestamp does not account for those bytes since firstByteDate is used as the starting timestamp. See slides for detailed explanation: https://members.dashif.org/wg/dash_js/document/4682
    * Might be useful to calculate the values individual for all the parts
    * Does XHR gets dispatched at specific time cadence of when buffer is filled
  * Related issues
    * Abandon request rule : https://github.com/Dash-Industry-Forum/dash.js/issues/3840
    * Stability at high bitrates: https://github.com/Dash-Industry-Forum/dash.js/issues/3853
    * CMCD mtp field: https://github.com/Dash-Industry-Forum/dash.js/issues/3740 
    * Low latency throughput calculation: https://github.com/Dash-Industry-Forum/dash.js/issues/3538

#### Other items
* MWS dash.js face to face
  * 20th June : 13:00 - 18:00 
  * Registration open: https://www.eventbrite.com/e/dashjs-face-to-face-meeting-2022-tickets-311628327717
  * Attend remotely?
    * Keep it offline
* DASH-IF f2f
  * Advanced capabilities of DASH. How to advertise this?
  * How to extend the environment/background (always the same people)
* NPM download numbers: Latest version exceeds 3.2.2 and 2.9.3 for the first time --> Majority of the users on latest version


## Minutes 18th March 2022
Participants: Will Law, Nabajeet Barman, Ali Begen, Michael Dolan, Stephan Schreiner, Matthew Juggins, KV Pasupuleti, Daniel Silhavy

### Version 4.3.0
* Released on 25th February
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/47
* Release: https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.3.0

#### Main changes

##### Features
* Add support for multiple system strings for a single key system, e.g "com.microsoft.playready.recommendation" and "com.microsoft.playready" for the Playready DRM
* Add an "export settings" feature to reference UI to share all settings via a generated URL

##### Improvements
* Fix live seeking for embedded devices on which we can't set video element time at unavailable range in audio AND video buffers
* Solve situations in which there is a gap at the start of a period in a dynamic MPD with <SegmentTimeline>.

##### Bugfixes
* Fix calculation of thumbnail timestamps for SegmentTimeline
* Load the last remaining segment when the user seeks to the very end currentTime = duration

### Version 4.3.1 or 4.4.0
* RC date set to 15th April 
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/48

#### In Progress
* Service Description and Catchup logic
* See presentation: https://members.dashif.org/wg/dash_js/document/4644
* https://github.com/Dash-Industry-Forum/dash.js/pull/3831
* Catchup logic
  * Moved to separate controller class: CatchupController, reduces size of PlaybackController
  * Cleaned up the existing code.
  * Discussed with DASH-IF
    * Decided to remove minDrift
  * Catchup mode can be deactivated using the "enableCatchup" setting
  * Single point of live delay calculation. Right now two parts where liveDelay is calculated: playbackController and mediaplayerModel
  * Discussion items
    * When to automatically enable/disable catchup?
      * Suggestion: Enable once at playback start for low latency stream. If a user seeks disable it in the application not in the player. The logic when to enable/disable can then be controlled by the application
      * Remove threshold parameter from settings
      * @Daniel: Collect all the different combinations and make a suggestion
    * enableLowLatency flag. Should be enabled automatically and handled internally in the player
      * Do we need a flag to disable chunk appending mode for incompatible MSE implementations?
  * Service Description
    * Moved to separate controller class: ServiceDescriptionController, reduces size of PlaybackController
    * Changed code architecture to easily distinguish between different DASH profiles. For instance, apply different default settings for min/max catchup drift parameters for DVB-DASH vs. other profiles.
    * Added support for <OperatingBandwidth>, using "minBitrate", "maxBitrate" and "initialBitrate" of settings objects
* Lots of great new pull requests
  * Producer Reference Time - Adds calculation of liveDelay described in TS 103 285 Clause 10.20.4
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3895
    * Questions / Comments
      * Teststreams available?
        * Matt: To check if streams can be make available
      * Support for parsing of prft boxes from media segments?
        * Matt: Currently not supported 
      * We can use the PR #3831 from above to apply this for the DVB DASH profile
  * CMCD whitelist
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3893
  * Bugfixes/Improvements
    * Fix BOLA rule on track switch - empty audio buffer can lead to switch to lowest video quality
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3884
    * Remove non-standard t metric from HttpList 
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3883
    * Gap jumping on Samsung devices
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3887
    * Long duration playback on Samsung - Playback stalling
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3888
    * DVB Metrics reporting "withCredentials"
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3898
      * withCredentials: indicates whether or not cross-site Access-Control requests should be made using credentials such as cookies, authorization headers or TLS client certificates
    * Update manifest url without re-initializing the player
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3900
      * Background:  Refresh CDN token on the manifest URL
    * Fix concurrent internal seeks
      * https://github.com/Dash-Industry-Forum/dash.js/pull/3903

#### Upcoming versions
* See dash.js roadmap planning
  * https://github.com/Dash-Industry-Forum/dash.js/discussions/3863

#### Other items
* Finding optimal latency target
* Mike - Problems with specific streams
  * IMSC1
    * Error in conformance server, can not download MPD 
    * @Daniel: To check MPD
* dash.js awards
  * @Daniel: Send email to DASH-IF 
* MWS dash.js face to face
  * 20th June : 13:00 - 18:00 
* MHV Video dash.js presentation
  * Add link here when recordings available


## Minutes 10th Feb 2022
Participants: Ali Begen, Nabajeet Barman, Will Law, Daniel Silhavy

### Version 4.2.2 or 4.3.0
* RC date set to 11th February
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/47

#### Closed
* Throw new error in case of invalid settings
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3843
* Fix live seeking for embedded devices on which we can't set video element time at unavailable range in audio AND video buffers.   
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3837
* Load the last remaining segment when the user seeks to end
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3847
*This PR fixes a memory leak for inline events without id, presentation time and duration.
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3851
* Add support for multiple system strings for a single key system
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3859
* Additional bugfixes
  * Exclude text StreamProcessor when checking buffer level for initial playback
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3857
  * Set default fragment request timeout to 10 seconds
    * Might need to change this to a lower value in case there is no response at all 
    * https://github.com/Dash-Industry-Forum/dash.js/commit/13a8c23a5ce48f2b07a71191cb4cacebf24a7935
  * Improve special character escaping in CMCD string values
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3866
  * Add types definition for custom initial track selection function
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3867
  * Fix issue in GapController when reset playback
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3868
  * Fix issue after a track switch if enableSeekDecorrelationFix is enabled
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3874
  * Fix VideoModel currentTime and seeking
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3872

#### In Progress
* Service Description and Catchup logic
  * See presentation: https://members.dashif.org/wg/dash_js/document/4644
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3831
    * Already changed > 40 files, probably move to next release
  * Catchup logic
    * Moved to separate controller class: CatchupController, reduces size of PlaybackController
    * Cleaned up the existing code.
    * Discussed with DASH-IF
      * Decided to remove minDrift
    * Daniel decided to also remove
      * enableLowLatency flag. Should be enabled automatically and handled internally in the player
      * catchup mode can be deactivated using the "enableCatchup" setting
      * Single point of live delay calculation. Right now two parts where liveDelay is calculated: playbackController and mediaplayerModel
    * Discussion items
      * When to automatically enable/disable catchup?
        * Suggestion: Enable once at playback start for low latency stream. If a user seeks disable it in the application not in the player. The logic when to enable/disable can then be controlled by the application
        * Remove threshold parameter from settings
        * @Daniel: Collect all the different combinations and make a suggestion
  * Service Description
    * Moved to separate controller class: ServiceDescriptionController, reduces size of PlaybackController
    * Changed code architecture to easily distinguish between different DASH profiles. For instance, apply different default settings for min/max catchup drift parameters for DVB-DASH vs. other profiles.
    * Added support for <OperatingBandwidth>, using "minBitrate", "maxBitrate" and "initialBitrate" of settings objects
    * Skipped OperatingQuality because we do not support @qualityRanking attribute of Representation yet. Should we add this as well? We would be feature complete regarding the ServiceDescription elements defined in Annex K of 23009-1. Requires changes in the ABRController and possible other classes.
      * @qualityRanking: specifies a quality ranking of the Representation relative to other Representations in the same Adaptation Set. Lower values represent higher quality content.
      * Test vectors required, ignore for now
  * Reference UI
    * Adding "export settings" function to the current reference UI since new UI is delayed.
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3865
  * Improved functional tests. Account for timeouts in browserstack by splitting the tests into different jobs.
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3870

#### Upcoming versions
* See dash.js roadmap planning
  * https://github.com/Dash-Industry-Forum/dash.js/discussions/3863
* CMSD
  * Throughput estimate from server
    * Ali + team has some code available
      * Open source Nginx implementation
      * Unified: Packager/Origin
      * Akamai: CDN
      * dash.js: Client
  * Dispatch information to application
   * Select starting bitrate

#### Other items
* Work on LiveSim might continue, Ali has a student interested in doing some work
* Ali, May
  * Throughput calculation problems with 4.2.1?
* dash.js awards
  * @Daniel: Send email to DASH-IF 
* MWS dash.js face to face
  * Pick a time slot
  * Maybe start 14:00 - 18:00 or similar

## Minutes 14th Jan 2022

Participants: Ali Begen, Will Law, Daniel Silhavy

### Version 4.2.1
* Released on 23.12.2021
* Release notes: https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.2.1
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/46
* Minor improvements and bugfixes 
  * Wait for video element ready state to change to HAVE_METADATA before triggering STREAM_INITIALIZED 
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3824
  * New test streams from Axinom 
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3803
  * Fix autoplay parameter provided via url parameter to the reference UI 
    * https://github.com/Dash-Industry-Forum/dash.js/issues/3826
  * Fix seek 0 for cases in which there is no valid segment defined at position 0 (gap) 
    * https://github.com/Dash-Industry-Forum/dash.js/issues/3808
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3823
  * Enable gap seek fix by default 
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3832
  * Apply a minor offset when using MPD anchors with #t=0 for dynamic streams when calcFromSegmentTimeline is enabled 
    * https://github.com/Dash-Industry-Forum/dash.js/pull/3833

### Version 4.2.2 or 4.3.0
* RC date set to 11th February
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/47

#### Closed
* Throw new error in case of invalid settings 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3843
* Fix live seeking for embedded devices on which we can't set video element time at unavailable range in audio AND video buffers.    
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3837
* Load the last remaining segment when the user seeks to end 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3847
* This PR fixes a memory leak for inline events without id, presentation time and duration. 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3851

#### In Progress
* Service Description and Catchup logic 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3831
  * Catchup logic 
    * Moved to separate controller class: CatchupController, reduces size of PlaybackController
    * Cleaned up the existing code.
    * Checking specifications and preparing discussion slides for DASH-IF: https://members.dashif.org/wg/dash_js/document/4644 . Current implementation not optimal.
    * Ali: Testing playback rate adoption on different devices 
      * Best performance on Desktop browsers
      * Different behavior on SmartTVs like LG, worse than in Desktop browser
      * Ali going to share results
  * Service Description 
    * Moved to separate controller class: ServiceDescriptionController, reduces size of PlaybackController
    * Changed code architecture to easily distinguish between different DASH profiles. For instance, apply different default settings for min/max catchup drift parameters for DVB-DASH vs. other profiles.
    * Added support for <OperatingBandwidth>, using "minBitrate", "maxBitrate" and "initialBitrate" of settings objects
    * Skipped OperatingQuality because we do not support @qualityRanking attribute of Representation yet. Should we add this as well? We would be feature complete regarding the ServiceDescription elements defined in Annex K of 23009-1. Requires changes in the ABRController and possible other classes. 
      * @qualityRanking: specifies a quality ranking of the Representation relative to other Representations in the same Adaptation Set. Lower values represent higher quality content.
      * Test vectors required, ignore for now
* Reference UI 
  * Adding "export settings" function to the current reference UI since new UI is delayed.

#### Open
* PlayReady SL3000 support requires com.microsoft.playready.recommendation key system 
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3852
* When seeking to position where's a gap - stream freezes 
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3808#event-5858741006
* PlaybackController.getBufferLevel() continually returns 0 due to inactive text track 
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3850
* What to prioritize despite bugfixes and user issues? See upcoming versions below. 
  * @Daniel : Distribute a list of suggestions ordered by priority. Let IOP group decide.
* High bitrates cause problems in dash.js  
  * @Will: Create an issue about high bitrate playback (up to 100 Mbit/s)
  * Related to 8k streaming 

### Upcoming versions
* Improved XML parsing
  * Either new lib: https://github.com/Dash-Industry-Forum/dash.js/pull/3412 or update existing library. We are using an outdates version of x2js: Version 1.20 vs. 3.2.3
* ABR/ Throughput estimation improvements: https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Currently refactoring and cleaning the code to improve structure: HTTPLoader, XHRLoader, FetchLoader, Throughput History
  * Next:
    * Addition of other W3C APIs https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API 
    * Add additional throughput estimation options Harmonic mean, tbd: identify other means
      * Switching down / up: Take the buffer into account, extrapolate last throughput compared to buffer level
      * Different APIs for the different mean calculation
    * Test ABR algorithms with different trajectories and new throughput estimation options
* CMCD enhancements
  * mtp field not sent as an aggregated throughput value: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
  * Support for whitelist and custom key/value pairs : https://github.com/Dash-Industry-Forum/dash.js/issues/3761
* MSE in webworkers
* New reference UI
  * Link from current UI to the new UI
  * Higher priority than webworker
* Low latency improvements
  * PRFT support 
  * Potential new algorithms
  * Improved scheduling
* Virtual buffer for HbbTV
  * Instead of having a virtual buffer download the segments before the "real" player start
  * When player starts, segments are coming from the cache
* Improved settings
  * Distinguish between app, MPD and default player settings: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
* Thumbnail fixes: https://github.com/Dash-Industry-Forum/dash.js/issues/3795

### Other items
* @Daniel: Send email regarding dash.js award organization 

