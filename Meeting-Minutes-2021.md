## Minutes 9th December 2021

Participants: Will Law, Bertrand Berthelot, Nicolas Weil, Daniel Silhavy

### Version 4.2.0
* Released on 30.11.2012
* Release notes: https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.2.0
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/45
* Shifted priorities based on user requests and issues. Mainly a bugfix release with some new DRM features

### Version 4.2.1
* Plan: Small bugfix release before Christmas

#### Closed issues
* Wait for video element ready state to change to HAVE_METADATA before triggering STREAM_INITIALIZED
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3824
* New test streams from Axinom
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3803
* Fix autoplay parameter provided via url parameter to the reference UI
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3826
* Fix seek 0 for cases in which there is no valid segment defined at position 0 (gap)
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3808
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3823

#### Open
* Latency attributes from the MPD shall be used if no specific scheme_id_uri is defined in the ServiceDescriptor element. Currently only applied if set to "urn:dvb:dash:lowlatency:scope:2019"
* Move catchup functionality to separate CatchupController to reduce logic in PlaybackController.
* Improve catchup logic, see slides: https://members.dashif.org/wg/dash_js/document/4644 
  * Daniel to prepare an overview and check with DASH-IF Live TF
  * Will: Always apply catchup mechanism and remove minDrift attribute
* Move ServiceDescription functionality to separate ServiceDescriptionController to reduce logic in PlaybackController
  * (Support for ServiceDescriptor types: OperatingQuality and OperatingBandwidth)
* Preserve CDATA on manifest parsing and expose Dash events
  * https://github.com/Dash-Industry-Forum/dash.js/pull/3811
* Check segment retry logic for CDN errors
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3334
* #t=0 anchor link no longer starts playback of live stream automatically if "calcFromSegmentTimeline" set to true
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3813
* Check all reference streams in the list. The non DASH-IF ones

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
  * Instead of having a virtual buffer download the segments previous to the "real" player start
  * When player starts segments are coming from the cache
* Improved settings
  * Distinguish between app, MPD and default player settings: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
* Thumbnail fixes: https://github.com/Dash-Industry-Forum/dash.js/issues/3795
* Other items

## Minutes 11th November 2021

Participants: Will Law, David Eisenbacher, Daniel Silhavy

### Version 4.1.1
* RC freeze: 19.11.2021
* Might increase version number to 4.2.0 instead of 4.1.1 because not a simple bugfix release
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/45
* Shifted priorities based on user requests and issues. Mainly a bugfix release with some new DRM features
#### DRM
* Closed
  * See https://github.com/Dash-Industry-Forum/dash.js/pull/3793 , based on latest DASH-IF IOP V5 Part 6
  * Add promises if possible to control async functions. The previous usage of events was messy, made the content hard to maintain and was not required for most of the functions (except for keymessage and needkey).
  * Add ignoreEmeEncryptedEvent to ignore pssh from init and media segments, implements PlayReady PSSH/PRO from Manifest instead of MPD #3423
  * Implement License server via MPD tags #3801
  * Removed call to protectionModel.requestKeySystemAccess in case a new key session is created after the keysystem has already been selected.
  * Clear and update mediaInfo in ProtectionController after each MPD update
  * Updated https://github.com/Dash-Industry-Forum/dash.js/wiki/Digital-Rights-Management-(DRM)-and-license-acquisition
* Open
  * Refactor protection and fix key rotation: https://github.com/Dash-Industry-Forum/dash.js/pull/3805
  * Verify ECCP support
  * Potential improvement: Failback URL, when original url failed

#### Closed Bugfixes/Improvements
* Add example for fastswitch: https://github.com/Dash-Industry-Forum/dash.js/commit/2b3976b23a08f868368907f3a28ec4e24d0d8d80 
* Disable UTC sync via settings flag: https://github.com/Dash-Industry-Forum/dash.js/pull/3802 
* Avoid uncaught exception on SourceBuffer.abort() https://github.com/Dash-Industry-Forum/dash.js/pull/3799 
* Add warning to DRM samples in case http is used: https://github.com/Dash-Industry-Forum/dash.js/commit/0d1a4c368cdcfa756be27a8274871c5693455338
* Fix issue in WebVTT tracks: https://github.com/Dash-Industry-Forum/dash.js/pull/3791 
* Fix seeking to 0: https://github.com/Dash-Industry-Forum/dash.js/pull/3789 
* Avoid creating multiple instances of HTTPLoader: https://github.com/Dash-Industry-Forum/dash.js/pull/3779
* MSS: Do not update manifest if already updating at tracks switching for live streams: https://github.com/Dash-Industry-Forum/dash.js/pull/3780
* Fix exception in GapController: https://github.com/Dash-Industry-Forum/dash.js/commit/a2b96237861154434dcb8bb572d8563c1437a1f4
* Fix error when setting scheduleWhilePaused=false: https://github.com/Dash-Industry-Forum/dash.js/pull/3785
* Fix issue on track selection: https://github.com/Dash-Industry-Forum/dash.js/pull/3783

#### Other interesting issues
* Multiperiod HbbTV test suite: https://github.com/Dash-Industry-Forum/dash.js/issues/3800 . Might improve error handling
* When seeking to position where's a gap - stream freeze: https://github.com/Dash-Industry-Forum/dash.js/issues/3808 . Waiting for feedback should work when setting right config flag.

### Version 4.2.0
* Improved XML parsing
  * Either new lib: https://github.com/Dash-Industry-Forum/dash.js/pull/3412
or update existing library. We are using an outdates version of x2js: Version 1.20 vs. 3.2.3
* ABR/ Throughput estimation improvements: https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Currently refactoring and cleaning the code to improve structure: HTTPLoader, XHRLoader, FetchLoader, Throughput History
  * Next:
    * Addition of other W3C APIs https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API 
    * Add additional throughput estimation options
    * Harmonic mean
    * tbd: identify other means
  * Switching down / up: Take the buffer into account, extrapolate last throughput compared to buffer level
  * Different APIs for the different mean calculation
  * Test ABR algorithms with different trajectories and new throughput estimation options
* CMCD enhancements
  * mtp field not sent as an aggregated throughput value: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
  * Support for whitelist and custom key/value pairs : https://github.com/Dash-Industry-Forum/dash.js/issues/3761

### Upcoming versions
* MSE in webworkers
  * WiP
* New reference UI
  * Link from current UI to the new UI
  * Higher priority than webworker
* CMCD improvements: 
  * mtp improvements: https://github.com/Dash-Industry-Forum/dash.js/issues/3761
  * Custom key/value pairs & Whitelist: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
* Low latency improvements
  * PRFT support 
  * Potential new algorithms
  * Improved scheduling
* Virtual buffer for HbbTV
  * Instead of having a virtual buffer download the segments previous to the "real" player start
  * When player starts segments are coming from the cache
* Improved settings
  * Distinguish between app, MPD and default player settings: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
* Thumbnail fixes: https://github.com/Dash-Industry-Forum/dash.js/issues/3795

### Other items
* codem-isoboxer dependency moved https://github.com/Dash-Industry-Forum/codem-isoboxer
  * Thanks to madebyhiro.com and @tieleman, Dean Janssen and Niels Sondervan 
  * How do we maintain this ideally
* IBC
  * DASH-IF Party: At Café de Jaren, Nieuwe Doelenstraat 20-22, 1012 CP Amsterdam, from 18h30 – 21:00 on Sunday Dec 5th. Entry with EventBrite pre-registration only


## Minutes 15th October 2021

Participants: Will Law, Bertrand Berthelot, Daniel Silhavy

### Version 4.1.0
* Released on 24.9.2021
* Release notes: https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v4.1.0
* Main changes
  * Features & Improvements
    * Optimize multiperiod prebuffering by improving logic to decide whether all segments of a period have been loaded
    * Improve buffer robustness: Recover from media_decode errors
    * Enable low latency mode based on MPD parameters (availabilityTimeComplete=false)
    * Initial track selection
      * Support for MPD @selectionPriority attribute
      * Allow for registering a custom function to select the initial track
    * Gaps
      * In case of a seek into a gap: Try to find the closest segment to the target time and adjust the seek target accordingly
      * Fix seeks right before a gap
* Important bug fixes:
  * Fix wrong timing calculation for client/server clock drift
  * Fix initialization after reset has been called
  * Fix transition from live to static
  * Fix live playback on WebOS

### Version 4.1.1
* Release date: 12.11.2021
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/45
* Improved XML parsing
  * Either new lib: https://github.com/Dash-Industry-Forum/dash.js/pull/3412
  * or update existing library. We are using an outdates version of x2js: Version 1.20 vs. 3.2.3
* ABR/ Throughput estimation improvements: https://github.com/Dash-Industry-Forum/dash.js/pull/3776
  * Currently refactoring and cleaning the code to improve structure: HTTPLoader, XHRLoader, FetchLoader, Throughput History
  * Next:
    * Addition of other W3C APIs https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API 
    * Add additional throughput estimation options
      * Harmonic mean
      * Weighted arithmetic mean
      * tbd: identify other means
      * Switching down / up: Take the buffer into account, extrapolate last throughput compared to buffer level
      * Different APIs for the different mean calculation
    * Test ABR algorithms with different trajectories and new throughput estimation options
* Improved settings
  * Distinguish between app, MPD and default player settings: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
* Additional functional tests
  * Buffer cleanup/pruning: https://github.com/Dash-Industry-Forum/dash.js/pull/3729 
  * Initial quality: https://github.com/Dash-Industry-Forum/dash.js/pull/3700
  * Thumbnails: https://github.com/Dash-Industry-Forum/dash.js/pull/3708
* Bugfixes/Improvements
  * Avoid creating multiple instances of HTTPLoader: https://github.com/Dash-Industry-Forum/dash.js/pull/3779
  * MSS: Do not update manifest if already updating at tracks switching for live streams: https://github.com/Dash-Industry-  
   Forum/dash.js/pull/3780
  * Fix exception in GapController: https://github.com/Dash-Industry-Forum/dash.js/commit/a2b96237861154434dcb8bb572d8563c1437a1f4
  * Fix error when setting scheduleWhilePaused=false: https://github.com/Dash-Industry-Forum/dash.js/pull/3785
  * Fix issue on track selection: https://github.com/Dash-Industry-Forum/dash.js/pull/3783
 

### Upcoming versions
* MSE in webworkers
  * Potentially give feedback to Chris before TPAC (25th)
* Enable low latency mode based on MPD parameters (availabilityTimeComplete=false)
  * Check latency target and then enable accordingly
* New reference UI
* Link from current UI to the new UI
* CMCD improvements: 
  * mtp improvements: https://github.com/Dash-Industry-Forum/dash.js/issues/3761
  * Custom key/value pairs & Whitelist: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
* ECCP support
* Low latency improvements
  * PRFT support 
  * Potential new algorithms
  * Improved scheduling
* Virtual buffer for HbbTV
  * Instead of having a virtual buffer download the segments previous to the "real" player start
  * When player starts segments are coming from the cache

### Other items
* dash.js awards
  * Presented during MMSys in Istanbul
  * https://dashif.org/news/dash-js-award-2021/
* codem-isoboxer dependency moved
  * https://github.com/Dash-Industry-Forum/codem-isoboxer
  * Thanks to madebyhiro.com and @tieleman, Dean Janssen and Niels Sondervan 
* IBC
  * Who is attending? Meet for a coffee?

## Minutes 10th September 2021

Participants: Will Law, Daniel Silhavy

### dash.js 4.1.0
* Prepare RC between 17.9 - 22.9, release before end of September

#### Already merged
* Improved period transition logic/ DASHHandler logic: https://github.com/Dash-Industry-Forum/dash.js/pull/3727
  * Use information about total number of segments in addition to "simply" checking if the buffer matches the period boundaries.
  * Use information about upcoming periods to decide when a period is completely buffered
* Buffer robustness: https://github.com/Dash-Industry-Forum/dash.js/pull/3743
  * Catch media decode errors, blacklist the segment that caused the error, reset MSE and Sourcebuffers and resume playback from where we left before the error. The broken segment is skipped (as it is blacklisted) and the resulting gap is handled by the GapController.
* Enable low latency based on MPD parameters: https://github.com/Dash-Industry-Forum/dash.js/pull/3684
  * Added a new settings flag "lowLatencyEnabledByManifest" with default value set to "true". If "@availabilityTimeComplete" is set to "false" the player will play in low latency mode.
  * One minor problem: When the user does not set a live delay we start with the standard live delay of 4*segmentDuration. We need the liveDelay prior to identifying the right starting period and checking for the @availabilityTimeComplete attribute.
* Add support for "@selectionPriority" attribute: https://github.com/Dash-Industry-Forum/dash.js/pull/3751
  * Asked for official test vector: https://github.com/Dash-Industry-Forum/Test-Content/issues/8 
* Custom callback function for initial track selection: https://github.com/Dash-Industry-Forum/dash.js/pull/3672
  * Register your own function to select initial AdaptationSet 
* CMCD fixes
  * "nor" value needs to be relative to current segment url and URL encoded: https://github.com/Dash-Industry-Forum/dash.js/pull/3747
* Fix a bug that lead to wrong calculation of start time in case of a client/server clock drift: https://github.com/Dash-Industry-Forum/dash.js/pull/3759
* Fix reinit after reset() has been called: https://github.com/Dash-Industry-Forum/dash.js/pull/3735
* Fix playback start on LG WebOS devices: https://github.com/Dash-Industry-Forum/dash.js/pull/3754
  * Seeking only possible to positions which are already buffered
  * Workaround can be disabled via settings flag "enableSeekDecorrelationFix" in case side effects are encountered
* Minor bugfixes/improvements
  * Trigger remaining events in EventController
  * Ignore readystate when resetting the playbackrate
  * Fix VTT example

#### Work in progress
* Improved settings handling: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
  * Distinguish between settings coming from the app and the player/MPD. App settings have a higher priority.
  * In general: We should not overwrite settings that the application made in the player. 
* Additional functional tests
* Open PRs: 
  * Fix: handle Emulation Prevention Bytes in CEA-608 parsing. 
  * Fix seek to positions located in a gap

#### Upcoming releases
* Improve Throughput estimation 
  * Related: CMCD mtp: https://github.com/Dash-Industry-Forum/dash.js/issues/3740
  * New API: https://developer.mozilla.org/en-US/docs/Web/API/Resource_Timing_API/Using_the_Resource_Timing_API
* ECCP support
* Low latency improvements
  * Potential new algorithms
  * PRFT support
  * Improved scheduling
* New reference UI
* CMCD improvements
  * Whitelist
  * Custom key/value pairs
* MSE in webworkers

#### Other discussion items
* dash.js awards: Daniel sent out candidates and recommendations
* BBC improved their player, still using dash.js: https://www.bbc.co.uk/blogs/internet/entries/65db5af7-1ec1-4ba5-9f09-4f3c5f632b03
  * Align with them on prioritites an check for migration to dash.js 4.x 

## Minutes 19th August 2021

Participants:   Ali Begen, Andy Rosen, Gang Shen, Will Law, Daniel Silhavy

#### dash.js 4.0.1
* Released on July 30th
* Various bugfixes and minor improvements for
  * NPM package, avoid build errors as in 4.0.0 
  * Textrack with SegmentBase
  * Textrack cues with NaN as timestamps
  * Quota exceeded errors
  * Multiperiod
  * Add DRMToday option to reference client
  * Functional DRM tests for edge
  * Fix scheduling for download error: Fixed endless retry loop
  * Do not clear buffer completely when seeking to position 0
  * Fix detecting target stream when skipping gap at the and of period
* Inform npm users about new dash.js version, move away from 2.x
 

### Release planing
* See https://members.dashif.org/wg/Interoperability/document/4612 for details
* Planing was discussed in DASH-IF meetings and approved
* Focus on 
  * Evaluating and improving the logic to determine the throughput
  * Continuous multiperiod improvements mainly based on user feedback
  * Low latency:
    * ABR improvements
    * Two papers at MMSys on this topic: Might be contributions to the project
    * PRFT support
    * Improved scheduling logic: @Daniel to check the spec again for changes
  * DRM: ECCP support: @Daniel to check the specification again, Testvector might be required
  * General
    * Improve robustness over MSE and download errors
    * Improved period transition logic @Daniel: Issue ticket in the livesim
    * New reference UI
    * Enable low latency based on MPD parameters
    * Improve settings handling to distinguish between settings coming from the app, the MPD and default settings

### dash.js 4.1.0
* Improved period transition logic/ DASHHandler logic: https://github.com/Dash-Industry-Forum/dash.js/pull/3727
* Improved settings handling: https://github.com/Dash-Industry-Forum/dash.js/pull/3688
* Enable low latency based on MPD parameters: https://github.com/Dash-Industry-Forum/dash.js/pull/3684
* Fix reinit after reset() has been called: https://github.com/Dash-Industry-Forum/dash.js/pull/3735
* Minor bugfixes/improvements
  * Correct reporting of modified urls (CMCD)
  * Trigger remaining events in EventController
  * Ignore readystate when resetting the playbackrate
  * Fix VTT example
  * CMCD bug: Using quotes for the tokens, Akamai opens an issue 
* Additional functional tests
* Open PR: Fix: handle Emulation Prevention Bytes in CEA-608 parsing. Not sure how to validate this
* Raise issue on https://github.com/Dash-Industry-Forum/Test-Content for potential missing test content

### Other items
* dash.js awards: Deadline next week, 25th August. Send email to mailing list and Slack, do not extend

## Minutes 22nd July 2021
Participants: Andy Rosen, Daniel Silhavy

### dash.js 4.0
* Released 25th June

### dash.js 4.0.1
* Prepare RC next week depending on potential bug reports
* So far various minor bugfixes for
  * NPM package, avoid build errors as in 4.0.0 
  * Textrack with SegmentBase
  * Textrack cues with NaN as timestamps
  * Quota exceeded errors
  * Multiperiod
  * Functional DRM tests for edge
  * Fix scheduling for download error: Fixed endless retry loop
  * Do not clear buffer completely when seeking to position 0
  * Fix detecting target stream when skipping gap at the and of period

* To check:
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3711
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3701
  * https://github.com/Dash-Industry-Forum/dash.js/issues/3707
 

### Future releases
See slides of DASH-IF presentation and discussion thread: https://github.com/Dash-Industry-Forum/dash.js/discussions/3710
Please contribute to the discussion to align priorities


## Minutes 11th June 2021

Participants: Will Law, Peter Chave, Andy Rosen, Ali Begen, Nicolas Weil, Martin Lasak, Bertrand Berthelot, Daniel Silhavy

### dash.js 4.0
* RC this Monday, 14th June
* RC test phase for 10-14 days instead of 7 days

#### Rewriting of the timing model / Multiperiod related work
* Based on this PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3413 
* See previous meetings for details

#### Latest changes / Important bug fixes
* Reworked sample Section and add additional samples: http://reference.dashif.org/dash.js/nightly/samples/
  * Reworked dash.js entry page: http://reference.dashif.org/dash.js/
  * New samples for ABR and buffer logic: https://reference.dashif.org/dash.js/nightly/samples/
  * Placed samples in reference UI: http://reference.dashif.org/dash.js/nightly/samples/dash-if-reference-player/index.html
  * Todo: @Daniel: Link http://reference.dashif.org/ to http://reference.dashif.org/dash.js/
* Various bug fixes, especially for longterm stability
  * Use promises for updating the internal info after an MPD update to avoid race conditions 
  * Fixed a bug that lead to starting the schedule controller twice when the quality is changed
  * Fix ServiceDescription handling for low latency streams
  * Fix wrong reference to streamInfo once buffering is completed. This bug caused mediaSource.endOfStream to not being called. Fixed issue in new ad-insertion DASH-IF reference streams
  * Check if we can start prebuffering after an MPD update. New periods might have been added. : https://github.com/Dash-Industry-Forum/dash.js/issues/3639
* Memory optimizations
  * Collect less metrics
  * Delete appended bytes from chunk information before dispatching to BufferController
  * Cleanup logs
  * Remove outdated mediaInfo objects from StreamProcessor after MPD updates
* Configuration settings to disable/enable
  * Media Capabilities API
  * Todo: @Daniel: Consider filing a bug with Apple.
  * Additional ABR rules: insufficientBufferRule, switchHistoryRule, droppedFramesRule, abandonRequestsRule
  * Configurable threshold in GapController.js
* Automatic calculation of the DVR window with the entries from SegmentTimeline as a fallback if no segments can be found in the "standard" DVR window
* Reference UI
  * Minor cleanup of the options
  * Improved DRM parameter section.
  * Working on new reference UI
* Support for IE 11 by polyfilling promises

#### Low Latency improvements
* New ll throughput estimation: https://github.com/Dash-Industry-Forum/dash.js/pull/3660
* Fixed a bug in the scheduling logic: Buffer target was set to 0.6*livedelay which lead to delayed scheduling.
* DASH-IF discussion on AST: https://members.dashif.org/wg/Interoperability/document/4587?downloadRevision=active
* Add new scheduling logic for low latency streams. Can we add this to 4.0? Main concern is it might influence the well tested new logic as it requires separate handling for low latency compare to "standard" live streaming.High priority for 4.1
* Discussion on fetch AOPI holding chunks in internal buffer: Consider giving a recommendation on chunk size
Might raise issue in MSE group
* We also need to consider the protocols. There might be differences between H/1.1, H/2, H3. Framing
* Potentially switch to a different ABR algorithm by default


#### Open issues for 4.0
* Cleanup index.d.ts
* In progress
  * Orange: Refactoring of texttrack handling https://github.com/Dash-Industry-Forum/dash.js/pull/3641
Improves API: keep only type "text" for all text tracks (removed 'fragmentedText' and 'embeddedText' types)
you can get all text tracks using MediaPlayer.getTracksFor('text') agnostically to the type of text tracks 
* Merge ll improvements
* Merge Lol+ improvements


#### Future releases
* Move unit tests to Karma in order to run them in browser context instead of node.js context
* Make metric reporting intervals for metrics like buffer level and dropped frames configurable. Lots of dependencies in the internal classes. We need to separate internal classes from DashMetrics.
* CMCD dynamic mode: Error handling in case headers are not supported.
* New reference UI
  * All settings should be available
  * Export settings via query params
  * Updated chart library
  * Sort streams by use case and provider
  * Up to date Angular version
* Merge/Check updated node modules: https://github.com/Dash-Industry-Forum/dash.js/pull/3253
* PSSH naming in MPEG DASH version 5
* Usage of MSE in webworkers: https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html
* Improve documentation and Tutorials Section

#### Improved XML parsing
* To be included in 4.1
* PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3412
* Important comments from Zack, especially regarding MPD patching. 
* Orange addresses Zacks comments, Daniel to check

#### Discussion items
* Daniel to create a list of the items for the upcoming sprints. Would like to discuss this in DASH-IF to align with DASH-IF priorities. 
* Anyone encountered problems with Playready on Chromium Edge?
* New DASH-IF workgroup WebRTC + DASH

## Minutes 8th April 2021
Participants: Will Law, Nicolas Weil, Zachary Cava, Andy Rosen, Daniel Silhavy

### dash.js 3.2.2
- Code freeze 6th April 21
- Release 13th April
- https://github.com/Dash-Industry-Forum/dash.js/milestone/41 
- https://groups.google.com/g/dashjs/c/WNqdgZF879U 

#### CMCD Updates
- Added header mode. Can be selected in the reference UI
- PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3554
- Issue: https://github.com/Dash-Industry-Forum/dash.js/issues/3537
- Remaining tasks
  - Add a mode dynamic Switch dynamically based on preflight requests

#### Functional tests
- Automatic testing of smoke vectors after each push to development
- PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3515 

#### Other main changes
- #3563 Add API to add custom capability filters. Allows applications to filter Representations or complete AdaptationSets
- Multiple fixes for missing Typescript definitions including static check of Typescript index.d.ts
- Various bugfixes
- Automatic staling of issues using Github stale bot

### dash.js 4.0
- Alpha version: https://reference.dashif.org/dash.js/v4.0.0-alpha/samples/dash-if-reference-player/index.html
- Set milestone date to 17.5.21. Might be adjusted
- Based on this PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3413 

#### Timing changes

- The DVR window is no longer bound to period boundaries. This enables seeking in between the periods for live multiperiod streams and avoids incorrect seeks when the player checks if the playtime is in the DVR window. The latter happened quite a lot for very short periods.
- The availabilityTimeOffset is now used correctly. We can prebuffer content according to the availabilityTimeOffset.
- Reworked availability time calculation. We are not managing an availability window anymore but instead use UTC times to calculate the AST and AET according to IOP and MPEG specs. 
- Fixed an issue with the gap handling in dynamic content: Do not jump the gap instantly, but wait for the duration of the gap before seeking. Otherwise we do not maintain a consistent live edge.

#### Buffering/Scheduling/Stream switch logic
- Reworked and simplified scheduling logic
- Less logic in SchedulingController and BufferController. Move more logic to StreamProcessor.
- @Will: Check if we can request the next segment right after the current one has been fetched.

#### Seeking logic
- Vod: Seeking over multiple periods improved
- Live: Enabled seeking within DVR window over multiple periods
- Observed less playback stalls

#### Multiple audio/video tracks
- Use changeType to support switch between different audio and video AdaptationSets. For instance switch between avc and VP9 or aac and Opus. 
- Todo: Check what happens with different DRM keys

#### Subtitles / Captions
- Applied fixes to support multiperiod textswitches.
- Major changes in TextController, TextBuffer and TextTracks. Move to Factory from Singleton.
- Changed handling in Controlbar.js

#### Other changes
- Reintroduced promises. Observer pattern not well suited for async calls. Instead use events only to notify/communicate between classes that don't have a direct connection.
- Added MediaCapabilitiesAPI to check for codec support. If not available use existing MSE.isTypeSupported logic.
  - For future improvements: Use additional information from MediaCapabilitiesAPI: smooth, power efficient
  - @Will: Can be used to check HDR support
  - @Zack: Bug in Edge, signals HEVC support although not supported
- Support for "initialBufferTime". Playback will start when buffer level is reached. 
  - What to do in live cases. We drift of the live edge. Another seek when buffer level is reached?
  - @all: Current implementation is fine, live delay might slightly increase because of the time it takes to fill the buffer
- Make ABRController multiperiod compliant.
- Added JSDoc and more comments

#### Todos
- Investigate switch between encrypted and non encrypted periods. 
  - Switch from encrypted to non encrypted works fine
  - Starting with non encrypted and switching to encrypted causes MSE errors. Current workaround: Reinit MSE before first switch between non encrypted to encrypted
    - Check if existing encrypted period and use init segment from that period
    - @Zack: Work in MSE v2 and WAVE https://www.w3.org/wiki/images/8/8c/Mse-eme-v2-use-cases-reqs-wave.pdf
- Improve/Cleanup Controlbar.js, Mediaplayer.js
- Fix unit tests
- Fix linting errors
- Rebase against current dev branch
- Check potential improvements for Thumbnail management. Thumbnail Controller is created once Stream is activated. Consequently, Thumbnails of inactive periods are not rendered.
- Transpile to ES5, promises are currently not transpiled -> Problems on IE11 and older devices
- Improve documentation after changes are completed. See below gh-pages
- Improved settings handling. Distinguish between user/app settings and settings adjusted by the player (for instance based on MPD parameters)
 
#### Improved XML parsing
- PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3412
- Important comments from Zack in the PR, especially regarding MPD patching. 

#### Low Latency improvements
- Found issues in the bandwidth estimation. Values are too high leading to buffer underruns and playback stalling
  - Checking potential fix
  - Extracted relevant logic from dash.js to test in a simplified standalone player
- Two new streams from Peter (Akamai)
  - Multi Bitrate: https://cmafref.akamaized.net/cmaf/live-ull/2006350/akambr/out.mpd
  - Multi Bitrate CBR: https://cmafref.akamaized.net/cmaf/live-ull/2003074/akacbr/out.mpd
  - @Will: Bitrate visualizer: https://moctodemo.akamaized.net/tools/bitratevisualizer/

#### Other features
- Migration to Webpack: https://github.com/Dash-Industry-Forum/dash.js/pull/3596
- Included in one of the upcoming releases
  - Merge/Check updated node modules: https://github.com/Dash-Industry-Forum/dash.js/pull/3253
  - PSSH naming in MPEG DASH version 5
  - Usage of MSE in webworkers: https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html
  - Improve documentation and Tutorials Section

#### Discussion items
- Do we need preload functionality (load segments before creating MSE) ? What are the use cases? Ad insertion with multiple player instances?
- Add gh-pages and move documentation to a separate website? Similar to what Shaka has: https://shaka-player-demo.appspot.com/docs/api/index.html
- WAVE DPCTF survey on MSE tests. Contact Daniel if you want to participate.
- Test Content
  - DRM content with different KIDs within AS and Reps
    - @Nicolas: Might be able to provide test content with different KIDs between periods 
    - @Nicolas: Multi track with different key ids might come a bit liter
- Should we filter Text/Subtitle AdapatationSets with same language? For now added codec check to areTracksEqual
- Added Github "discussions": https://github.com/Dash-Industry-Forum/dash.js/discussions
- Reference client: Move to a different server? Outages yesterday
  - Consider moving to testassets server and add a CNAME

## Minutes 12th March 2021
Participants: Bertrand Berthelot, Sander Saares, Will Law, Nicolas Weil, Stefan Pham, Andy Rosen, Daniel Silhavy

### dash.js 3.3.0
* Code freeze 31st March 21
* Relase tbd
* https://github.com/Dash-Industry-Forum/dash.js/milestone/41 
* Timing changes lead to large refactor. Might event do a major release 4.0. Probably a 3.2.2 bugfix release and then the major release on top.

#### MPD Patching
* Still missing teststreams. DASH-IF action: @Zack tries to check his LiveSim implementation

#### CMCD Updates
* Header implementation: https://github.com/Dash-Industry-Forum/dash.js/pull/3554
* Switch dynamically based on preflight requests? Maybe add a mode dynamic
* Don't do both modes in parallel

#### CI/CD/Functional tests
* Automatic staling of issues using Github stale bot
  * Change stale message
  * Increase time until issue is closed
* Improved CI/CD flow
  * Added list of smoke vectors which will run after each push to development
  * Improved CircleCI config, migrated to version 2.1
  * Run unit tests for pull requests
  * Run unit tests for pull request against virtually merged development branch
* Fix execution of functional tests when running locally on Mac Chrome
* Run Typescript check as part of the build process: "npx typescript"

#### Rewriting of the timing model / Multiperiod related work
* Ongoing pull request: https://github.com/Dash-Industry-Forum/dash.js/pull/3413 
* Timing changes
  * The DVR window is no longer bound to period boundaries. This enables seeking in between the periods for live multiperiod streams and avoids incorrect seeks when the player checks if the playtime is in the DVR window. The latter happened quite a lot for very short periods.
  * The availabilityTimeOffset is now used correctly. We can prebuffer content according to the availabilityTimeOffset.
  * Reworked availability time calculation. We are not managing an availability window anymore but instead use UTC times to calculate the AST and AET according to IOP and MPEG specs. 
  * Fixed an issue with the gap handling in dynamic content: Do not jump the gap instantly, but wait for the duration of the gap before seeking. Otherwise we do not maintain a consistent live edge.
  * Buffering/Stream switch logic
  * The current logic to determine whether an AdaptationSet has finished buffering introduces artificial gaps
    * Started to rework this logic, see slides for detailed explanation
  * Seeking logic
  * Prebuffering multiple periods and enabling seek between multiple periods within the DVR window leads to problems with the current seeking and buffer pruning logic. In the worst case playback stalls
    * Started to rework this logic and move the coordination to the StreamController as the managing entity
    * Still work in progress
* Multiperiod with multiple audio tracks
  * Fixed audio track switch for multiperiod content with multiple audio languages
  * Main issue was caused by prebuffering multiple periods in advance. If a audio track switch is performed, the prebuffered language in the upcoming periods needs to be discarded.
  * Also fixed an issue when changing the language and seeking between periods
* Multiperiod with different subtitles
  * We use a virtual sourcebuffer for STPP and WVTT. How can we reuse these?
  * Testcontent provided by Unified Streaming
* Problems
  * Large changes in s single PR caused by the dependency between the changes 
  * Example: Reworking of the timing model -> Ability to seek between periods in the DVR window -> Seeking problems


#### Various minor bugfixes & improvements
* Add API to add custom capability filters. Allows applications to filter Representations or complete AdaptationSets
* Minor improvements when calculating time relative to DVR window.
* Sort DASH events by scheme ID in order to treat events with same id correctly
* @Iraj, @Daniel: Check if InbandEventStream element has a @pto. --> Use SegmentBase PTO
* @Nicolas: Potential pull request on event handling coming up
  * Improvement on frame accuracy of the emsg messages
  * Configurable polling rate
Upcoming releases
 
#### Other features
* Test low latency algorithms with different network conditions
  * @Peter to supply results on Akamai tests
  * @Sander tested as well
  * @IRT: Shared some results
  * @Martin: Started looking into low latency streaming. Verifiy behavior, check for potential dash.js errors

#### Included in one of the upcoming releases
* Improve XML parsing: https://github.com/Dash-Industry-Forum/dash.js/pull/3412 -> @Bertrand rebased against current dev, @Daniel check for conflicts with MPD Patching
* Merge/Check updated node modules: https://github.com/Dash-Industry-Forum/dash.js/pull/3253
* Enhance functional tests with audio switch, subtitle switch
* PSSH naming in MPEG DASH version 5
* Usage of MSE in webworkers: https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html

#### Discussion items
* How to handle negative eptDelta and pdDelta with availabilityWindow? We cut of IDR frames if periods are shifted out of the period, leads to gaps. 
  * Potential solution: Multi video element approach not working on some platforms
  * @Daniel: Check what is done in MSE v2. Is this supported in the future.
  * @Daniel, @Will, @Nicolas: Discuss with DASH-IF to adjust the guidelines.
  * @Daniel: Create a testvector and maybe a small test page?
* Should we filter Text/Subtitle AdapatationSets with same language?
* Chromecast v3 support not possible. No custom players allowed. Forced to use internal Shaka player? @Bertrand provided some information that it might be possible to disable platform player and still use dash.js
* Move the minified files to a different server? Romain provided access to conformance server.
  * GoDaddy server seems to work fine for now. Postponed this acitivity 
* @Daniel is supervising project at TU-Berlin. Students implemented new reference UIs. To be provided for testing when project is over.
Serialize settings via URL
* @Nicolas: Any preferences regarding the possible configuration parameters

## Minutes 11th February 2021
Participants:  Iraj Sodagar, Dan Sparacio, David Evans, Martin Lasak, Phillip Maness, Will Law, Daniel Silhavy

### dash.js 3.2.1
* Code freeze 16th February 21
* Relase 23rd Feb 21
* https://github.com/Dash-Industry-Forum/dash.js/milestone/40

#### MPD Patching
* Zack from Hulu has been working on MPD patching 
* https://github.com/technogeek00/dash.js/tree/v3-mpd-patch-updates 
* PR is merged
* Still missing teststreams. Asked Zacks contact at Harmonic but did not respond.
  * @Daniel: Bring up topic in DASH-IF again.
  * @Daniel: Ask Tobbe if he can spend time on this. Consider spending time on this instead of focusing on dash.js for one sprint.
  * @Daniel: Ask Zack if he can share his LiveSim integration
  * Might add this to the LiveSim, then check if it can be a standalone service.

#### CMCD Updates
* PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3508
* Added CMCD metrics 'nor' and 'nrr'
* Added CMCD object type 'tt' for ISOBMFF timed text tracks
* Added CMCD metrics to license requests
* RTP calculation
  * Available as static value and as a configurable rtpSafetyFactor (multiply minimum required bandwidth to keep buffer > 0 by safety factor). Defaults to 5
  * @Daniel: What is the default if both is specified?
* Will: Testing with onDemand profile, range request including one option requests. As soon as the url has query parameters the browser makes an options requests -> Options request for each request. What happens if we use the headers?
  * @Daniel: Test if this works if the headers change. If this works we can add headers reporting as part of CMCD.
  * @Will: Add CMCD headers to Akamai CDN
#### Functional tests
* Add test for audio track switch
* Add test for text track switch
* Added tests for setting initial audio- and text tracks
* Start single tests from command line
* WiP: Functional testing of smoke vectors after each commit to development. Need to adjust and update the CircleCI config.
* Thanks to DASH-IF for the paid CircleCI account

#### UTC Synchronization
* Issue: https://github.com/Dash-Industry-Forum/dash.js/issues/3521
* PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3534
* Documentation: https://github.com/Dash-Industry-Forum/dash.js/wiki/UTCTiming---Clock-synchronization
* Current dash.js behavior
  * Initial sync request at the start.
  * Additional sync requests after each MPD update. Response is ignored -> unnecessary overhead
  * Current calculation does not account for RTT
* Improved behavior
  * Account for RTT
  * Perform additional confirmation sync requests in the background without increasing startup delay
  * Perform background sync when 404 occurs
  * Increase/Decrease time between consecutive sync requests based on drift

#### Various minor bugfixes & improvements
* Fix wrong Thumbnail url calculation
* Add missing attributes in TypeScript definition
* Sort DASH events by scheme ID in order to treat events with same id correctly
  * @Iraj, @Daniel: Check if InbandEventStream element has a @pto
* Fix performance issue problems caused by unnecessary EME calls and increasing array/object sizes
* Filter unsupported AdaptationSets based on codec and EssentialProperty. Added a new class CapabilitiesFilter for that reason
  * @Iraj: EssentialProperty on MPD level as well. Filter on this level as well. @Daniel: Check this
* Add highest effiiciency track selection: Based on average bits per pixel 
* Fix setting of MediaSource@duration attribute: Account for MSE updating status

### Upcoming releases

##### Rewriting of the timing model / Multiperiod related work
* Ongoing pull request: https://github.com/Dash-Industry-Forum/dash.js/pull/3413 
* Timing changes
  * The DVR window is no longer bound to period boundaries. This enables seeking in between the periods for live multiperiod streams and avoids incorrect seeks when the player checks if the playtime is in the DVR window. The latter happened quite a lot for very short periods.
  * The availabilityTimeOffset is now used correctly. We can prebuffer content according to the availabilityTimeOffset.
  * Reworked availability time calculation. We are not managing an availability window anymore but instead use UTC times to calculate the AST and AET according to IOP and MPEG specs. 
  * Fixed an issue with the gap handling in dynamic content: Do not jump the gap instantly, but wait for the duration of the gap before seeking. Otherwise we do not maintain a consistent live edge.
  * Buffering/Stream switch logic
  * The current logic to determine whether an AdaptationSet has finished buffering introduces artificial gaps
    * Started to rework this logic, see slides for detailed explanation
  * Seeking logic
  * Prebuffering multiple periods and enabling seek between multiple periods within the DVR window leads to problems with the current seeking and buffer pruning logic. In the worst case playback stalls
    * Started to rework this logic and move the coordination to the StreamController as the managing entity
    * Still work in progress
* Multiperiod with multiple audio tracks
  * Fixed audio track switch for multiperiod content with multiple audio languages
  * Main issue was caused by prebuffering multiple periods in advance. If a audio track switch is performed, the prebuffered language in the upcoming periods needs to be discarded.
  * Also fixed an issue when changing the language and seeking between periods
* Multiperiod with different subtitles
  * We use a virtual sourcebuffer for STPP and WVTT. How can we reuse these?
  * Testcontent provided by Unified Streaming
* Problems
  * Large changes in s single PR caused by the dependency between the changes 
  * Example: Reworking of the timing model -> Ability to seek between periods in the DVR window -> Seeking problems

#### Other features
* Test low latency algorithms with different network conditions
  * @Peter to supply results on Akamai tests
* Included in one of the upcoming releases
  * Improve XML parsing: https://github.com/Dash-Industry-Forum/dash.js/pull/3412 -> @Bertrand rebased against current dev, @Daniel check for conflicts with MPD Patching
  * Merge/Check updated node modules: https://github.com/Dash-Industry-Forum/dash.js/pull/3253
  * PSSH naming in MPEG DASH version 5
  * Usage of MSE in webworkers: https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html
  * Bertrand: The idea would be to add methods (un)registerLicenseRequest/ResponseFilter() in MediaPlayer

### Discussion items
 * Discussion on preroll element with Iraj, see slides
   * Is sequence append mode an option?
   * Problem might be transition from non DRM to DRM. Might be necessary to reinit the MSE Sourcebuffers Shaka player creates an encrypted init segment to avoid transition errors between non encrypted to encrypted. @Daniel: Check Shaka PR 

## Minutes 15th January 2021

Participants: Will Law, Theo Karagkioules, Daniel Silhavy

### dash.js 3.2.0
* Released on 11th December 20
* https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v3.2.0
* Main features
  * Two new low latency ABR algorithms LoL+ and L2A
  * Low latency documentation : https://github.com/Dash-Industry-Forum/dash.js/wiki/Low-Latency-streaming
  * Low Latency testing: https://docs.google.com/spreadsheets/d/1dRt2hhX0RjSDlW2X2hRb9YEnR_PU_08sV-ESF-YSMbo/edit#gid=220322418
    * @Daniel: Provide default parameters for testing
    * @Theo & Will: Add test results
    * @Theo: Send Puppeter framework from Twitch challenge
    * Might also get results from Sander
  * Support for Event onReceive mode
  * Chromecast sender and receiver application
  * Major refactoring of the Event Bus
  * Update of CMCD implementation based on latest spec

### dash.js 3.2.1
* Code freeze 6th February 21
* https://github.com/Dash-Industry-Forum/dash.js/milestone/40

#### MPD Patching
* Zack from Hulu has been working on MPD patching and is about to open a PR
https://github.com/technogeek00/dash.js/tree/v3-mpd-patch-updates 
@Daniel: Ask Zack for teststreams. 

#### CMCD Updates
* PR: https://github.com/Dash-Industry-Forum/dash.js/pull/3508
* Adding CMCD metrics 'nor' and 'nrr'
* Adding CMCD object type 'tt' for ISOBMFF timed text tracks
* Adding CMCD metrics to license requests
* How to calculate RTP? Any recommendations from WAVE?
  * Make it a setting as a multiple of the buffer level
  * Make it a static value which can be defined via API
  * SAFETY_FACTOR should be larger: In the area of 3-5 times. Should be configurable
  * What to do with key requests, init segment: Use static value

#### Functional tests
* Add test for audio track switch
* Add test for text track switch
* Start single tests from command line
* Working on tests for setting initial audio- and text tracks
* Functional testing of smoke vectors after each commit to development

#### Various minor bugfixes & improvements
* Fix wrong Thumbnail url calculation
* Add missing attributes in TypeScript definition
* Sort DASH events by scheme ID in order to treat events with same id correctly
* Fix performance issue problems caused by unnecessary EME calls and increasing array/object sizes
* Filter unsupported AdaptationSets based on codec and EssentialProperty. Added a new class CapabilitiesFilter for that reason
* Add highest efficiency track selection: Based on average bits per pixel 

#### Upcoming releases

##### Rewriting of the timing model / Multiperiod related work
* Ongoing pull request: https://github.com/Dash-Industry-Forum/dash.js/pull/3413 
* Timing changes
  * The DVR window is no longer bound to period boundaries. This enables seeking in between the periods for live multiperiod streams and avoids incorrect seeks when the player checks if the playtime is in the DVR window. The latter happened quite a lot for very short periods.
  * The availabilityTimeOffset is now used correctly. We can prebuffer content according to the availabilityTimeOffset.
  * Reworked availability time calculation. We are not managing an availability window anymore but instead use UTC times to calculate the AST and AET according to IOP and MPEG specs. 
  * Fixed an issue with the gap handling in dynamic content: Do not jump the gap instantly, but wait for the duration of the gap before seeking. Otherwise we do not maintain a consistent live edge.
  * Buffering/Stream switch logic
  * The current logic to determine whether an AdaptationSet has finished buffering introduces artificial gaps
    * Started to rework this logic, see slides for detailed explanation
  * Seeking logic
  * Prebuffering multiple periods and enabling seek between multiple periods within the DVR window leads to problems with the current seeking and buffer pruning logic. In the worst case playback stalls
    * Started to rework this logic and move the coordination to the StreamController as the managing entity
    * Still work in progress
* Multiperiod with multiple audio tracks
  * Fixed audio track switch for multiperiod content with multiple audio languages
  * Main issue was caused by prebuffering multiple periods in advance. If a audio track switch is performed, the prebuffered language in the upcoming periods needs to be discarded.
  * Also fixed an issue when changing the language and seeking between periods
* Multiperiod with different subtitles
  * We use a virtual sourcebuffer for STPP and WVTT. How can we reuse these?
  * Testcontent provided by Unified Streaming
* Problems
  * Large changes in s single PR caused by the dependency between the changes 
  * Example: Reworking of the timing model -> Ability to seek between periods in the DVR window -> Seeking problems


##### Other features
* Test low latency algorithms with different network conditions
* Included in one of the upcoming releases
  * Improve XML parsing: https://github.com/Dash-Industry-Forum/dash.js/pull/3412 : Increase priority, possibly add to 3.2.1 or 3.3.0
  * Merge/Check updated node modules: https://github.com/Dash-Industry-Forum/dash.js/pull/3253
  * Enhance functional tests with audio switch, subtitle switch
  * PSSH naming in MPEG DASH version 5
  * Usage of MSE in webworkers: https://wolenetz.github.io/mse-in-workers-demo/mse-in-workers-demo.html: @Daniel: Check who can do that on FH side

#### Discussion items
* Discussion on preroll element with Iraj, see slides
* DASH-IF award
* Move the minified files to a different server? Romain provided access to conformance server.
  * @Daniel: Talk to Romain if we can have two certificates. CNAME to conformance issue Management companies are doing the DNS
  * We can also do a redirect from reference.dashif.org -> conformance.dashif.org @Daniel: Reach out to Angela to do the changes. Create conformance.dashif.org/dash.js first
  * Do we need to upgrade our CircleCI plan? Would this be possible for DASH-IF? 30$ per month : https://app.circleci.com/settings/plan/github/Dash-Industry-Forum/overview
@Daniel: Ask Thomas, Will, Iraj -> Email to Angela