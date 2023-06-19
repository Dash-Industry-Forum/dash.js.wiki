# dash.js Face-to-Face 2023


## Participants

Björn Altmann, Krzysztof Konopko, Alexis Ashley, Gunnar Adler, Olga Kornienko, David Eisenbacher, Bertrand Berthelot, Torbjörn Einarsson, Iraj Sodagar, Pieter-Jan Speelmans, Bernd Czelhan, Moritz Fuchs, Antonio Morell, Babak Taraghi, Stephan Schreiner, Stefan, Dominik Busse, Philip Nys, Jan Outters, Will Law, Daniel Silhavy


## Agenda



* Timeslot: 12.06.2022 - 13:00 - 18:00


## Welcome session 13:00 - 13:30 (all)



* Introductions (all)
* Agenda/Prioritization (Daniel)


## Overview session 13:30 - 14:00 (Daniel, all)



* Status and numbers
* The latest features and additions
* Related projects & activities
* Request modification for subtitles
    * @Daniel: Check if this possible
* PRFT discussion
    * Use this to calculate the latency
    * Expose prft latency to the application
* ARI track still relevant, specified in AMD.1
    * Related to low latency discussions. Switching on chunk boundary
    * SIDX replacement for live, all information about tracks
* Mux controlbar
    * Include in sample section
* MPD parsing potentially in a webworker
    * Student project: Benefit of parsing in a webworker
* MSE in webworkers
    * Student project: Impact of load on the main thread on the number of dropped frames
* XLink on Request
    * Nicolas: 
        * Used for ads in the DVR window
        * If the user seeks back in time then the period is resolved
* Managed Media Source
    * Currently, not working, isTypeSupported always returns false
    * Check WWDC talks
        * [https://developer.apple.com/videos/play/wwdc2023/10122](https://developer.apple.com/videos/play/wwdc2023/10122) 
* DRM reference content
    * Livesim2 can use this, only hosted version
    * People who check it out themselves must provide their credentials
* Robustness level
    * Start with Hardware DRM and then go down to Software DRM
    * Device list, public link by Google


## Features & Demos : Session - 1 (14:00 - 15:00) (all)


### Preloading of media segments (Daniel)



* Why do we need it?
* Demo
* @Daniel: Upload slides


### Content Steering (Daniel)



* Introduction to content steering
* Implementation in dash.js
* Demo
* @Daniel: Upload slides


### WebVTT on HbbTV (Daniel)



* @Daniel: Upload slides
* Good item for Common Media Player Library
* @Daniel: Bug in current WebVTT implementation


### Common Media Server Data ([@bbert](https://github.com/bbert) , Dominik)



* Introduction to CMSD
* Implementation in dash.js
    * Support for etb and mb
* Ali:
    * Server provides ETP to client
    * Client sends mtp based on what is used in the ABR decisioning
* Bertrand Demo
    * [https://explo.broadpeak.tv:8343/dashjs/samples/low-latency/testplayer/testplayer.html](https://explo.broadpeak.tv:8343/dashjs/samples/low-latency/testplayer/testplayer.html) 


## Short break 15:00 - 15:20 (all)


## Features & Demos : Session - 2 (15:20 - 16:00)


### Demo: ABR testbed (Björn)



* Improvements since the last F2F


### Demo: LLL-CAdViSE ([@tbabak](https://github.com/tbabak))



* The upgraded version of CAdViSE


### New unit and functional testsuite (Daniel)



* Moved to Karma as a testrunner, but Karma was deprecated in April
* Move to Modern Web Testrunner together with Playwright?
* New functional tests
* @Daniel: Upload slides


### Livesim (Torbjörn, Will)



* Focus on Livesim 2
* Will to show how to launch Livesim easily on Akamai


## Short break (16:00 - 16:20)


## Discussion Items by participants / community (16:20 - 17:15)



* Additional items to be raised during meeting


### dash.js APIs (Question from DASH-IF)



* Which endpoints are provided by dash.js
* API endpoints: [http://cdn.dashjs.org/latest/jsdoc/module-MediaPlayer.html](http://cdn.dashjs.org/latest/jsdoc/module-MediaPlayer.html) 
* Settings: [http://cdn.dashjs.org/latest/jsdoc/module-Settings.html](http://cdn.dashjs.org/latest/jsdoc/module-Settings.html) 
* Events: [https://cdn.dashjs.org/latest/jsdoc/MediaPlayerEvents.html#event](https://cdn.dashjs.org/latest/jsdoc/MediaPlayerEvents.html#event) 
* @Daniel: Upload slides


### Transition from non-encrypted to encrypted periods. (Daniel)



* See [https://github.com/Dash-Industry-Forum/dash.js/issues/4137](https://github.com/Dash-Industry-Forum/dash.js/issues/4137) 
    * Microsoft are saying that this is a limitation on their side in both Edge browser and Xbox, perhaps PlayReady in general. They determine the decoding pipeline method by first appended fragment to each source buffer. So if a stream starts with an unencrypted fragment (pre-roll advert for example) all encrypted content after the unencrypted part won't be decoded correctly. 
    * I am seeing an error in Chrome when trying to transition from unencrypted periods to decrypted periods without an MSE reset (only for the first time the transition is happening): A MEDIA_ERR_DECODE occured: Resetting the MediaSource
* Shaka Player solution: 
    * [https://github.com/shaka-project/shaka-player/issues/2759](https://github.com/shaka-project/shaka-player/issues/2759) 
    * Basically, it fakes encryption in initialization segment


### SVTA: Common Media Player Library (Casey) (at 17:00)



* WebEx or Teams
* Library implementing basic functionality such as CMCD, ID3 parsing etc to be shared by open-source players (dash.js, Shaka, hls.js)
* Licensing Model


## Roadmap planing 17:15 - 17:45 (all)


### Version 4.7.1



* Release before "summer break", latest 23rd June
* Milestone: [https://github.com/Dash-Industry-Forum/dash.js/milestone/57](https://github.com/Dash-Industry-Forum/dash.js/milestone/57) 
* Only apply bugfixes to v.4, focus on v.5


#### Done



* Fix reporting of CMCD for SegmentBase range requests
    * Thanks to developers of CMCD validation tools for pointing this out
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4189](https://github.com/Dash-Industry-Forum/dash.js/pull/4189) 
* Demo page: Do not close key session if key is usable in getLicense.html demo
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4192](https://github.com/Dash-Industry-Forum/dash.js/pull/4192) 
* Fix Typescript settings for FragmentRequest
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4191](https://github.com/Dash-Industry-Forum/dash.js/pull/4191) 
* Fix handling of MPDs containing SegmentList with SegmentTimeline
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4185](https://github.com/Dash-Industry-Forum/dash.js/pull/4185) 
* Add postbuild command to copy index.d.ts to dash.d.ts
    * [https://github.com/Dash-Industry-Forum/dash.js/commit/40788949245d0962d79a9af27d8ca4b493d1022b](https://github.com/Dash-Industry-Forum/dash.js/commit/40788949245d0962d79a9af27d8ca4b493d1022b) 
* Change license server for Axinom teststreams
    * [https://github.com/Dash-Industry-Forum/dash.js/commit/6994e3424f621cf133ee677ef28382f43ff10897](https://github.com/Dash-Industry-Forum/dash.js/commit/6994e3424f621cf133ee677ef28382f43ff10897) 
* Add autoLoad flag to start playback in reference client once page is loaded
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4193](https://github.com/Dash-Industry-Forum/dash.js/pull/4193) 
* Fix wrong unregister event listener for PLAYBACK_SEEKED in CatchupController
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4194](https://github.com/Dash-Industry-Forum/dash.js/pull/4194) 
* Add option to mute playback in reference UI via query parameters
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4196](https://github.com/Dash-Industry-Forum/dash.js/pull/4196) 
* Fix throughput on abort: Take aborted request metrics into account 
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4203](https://github.com/Dash-Industry-Forum/dash.js/pull/4203)
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4201](https://github.com/Dash-Industry-Forum/dash.js/pull/4201) 


#### Open



* JSDoc fixes in settings module
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4204](https://github.com/Dash-Industry-Forum/dash.js/pull/4204) 
* Typescript file fixes
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4200](https://github.com/Dash-Industry-Forum/dash.js/pull/4200) 
* L2A fixes based on low latency investigations by the BBC. Paper was presented at the MMSys 2023
    * [https://github.com/Dash-Industry-Forum/dash.js/pull/4195](https://github.com/Dash-Industry-Forum/dash.js/pull/4195) 
* The text track setting saved to local storage and read by the MediaController during initialization are not taken into account by the TextController/TextTrack.
    * [https://github.com/Dash-Industry-Forum/dash.js/issues/4164](https://github.com/Dash-Industry-Forum/dash.js/issues/4164) 
    * Should be fixed waiting for feedback
* Text Track Cue Property "line" doesn't work with number
    * [https://github.com/Dash-Industry-Forum/dash.js/issues/4160](https://github.com/Dash-Industry-Forum/dash.js/issues/4160) 
    * Should be fixed waiting for feedback


### Version 5.0.0


#### General



* [https://github.com/Dash-Industry-Forum/dash.js/milestone/55](https://github.com/Dash-Industry-Forum/dash.js/milestone/55) 
* Working strategy: Separate v5.0.0 branch that includes all the "heavy" changes and the bugfixes being that are still being done to version 4.X
    * [https://github.com/Dash-Industry-Forum/dash.js/tree/v5.0.0](https://github.com/Dash-Industry-Forum/dash.js/tree/v5.0.0) 
* See slides, to be linked here
    * Brightcove paper
* V5 Track Selection (Stephan)
* PJS mentions that polyfill for fetch and readable streams is open-sourced
* Rewrite in Typescript 
    * Do it incrementally, start with large files first


## Other discussion items 17:45 - 18:30 (all)


### Coordination



* Daniel: Coordinate activities on Github better. All the items above should be in a Github ticket. 
* Otherwise tools etc. still ok? Slack, Google Groups, Github


### Testing and test content



* We received an EZDRM account (thanks to David and Olga): Create DRM reference streams
* Testing on devices such as SmartTVs, mobile phones, etc


### Documentation



* Do we need a device support matrix?
* Any other item?


### Developer Workflows and Tools



* Anything to be shared?


## Team photo


## Group dinner (19:00 - 21:00)
