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

