### 09:00 – 9:30: Welcome
* Registration, welcome coffee.

### 09:30 – 12:30: Morning session
* Introductions
* Dash.js project. Status & some numbers.
* Documentation and examples (ABR, DRM, etc). Developer resources.
   - Waqarz - Architecture document. Classes hierarchy
   - Samples more feature driven
   - Will - PR of new features coming with sample page
   - Link samples from documentation. Think on the best way of linking that doesn't require modifying links in 
documentation everytime they change
   - Review stream links of dash.js reference player. Clean the list
   - Test vectors coming from DASH-IF seems to have duplicated names
   - More user friendly user messages
   - Waqarz - Open a fix in dash test vectors so they have a short description
   - Streams List - Get out of company names, organize test vectors by feature (under stream put the name of the company)
   - API documentation to show just MediaPlayer API . Get out of modules, classes menus
* Improve logging - too verbose, add levels and filters. Log Events?
   - Add levels: 
      - debug: what we have today
      - info: key events (ex: segment loaded, bitrate changes)
      - warning: (ex: timecode jumping, fetch is not available, EME not available, adaptations set that are not supported, semantic problems with the mpd that dont avoid playback to start)
      - error: errors that don't stop playback (ex: segment 404, codec errors - fallback)
      - fatal: Playback fails completely (codecs not supported)
   - Enable classname in logs by default
   - Deprecate log event
* Errors Management. 
  - One type of event per type of error
  - Manage errors always in the same way (triggering events instead of throwing exceptions)
  - Modify PR #2179 so it keeps backward compatibility. Set old event properties as deprecated and merge the PR as soon as possible. Remove deprecated event properties in dash.js 3.0
  - Add test vectors that generate errors
  - dash.js 2.7 to come at the end of May, dash.js 3.0 to come during summer
* Dash.js on low devices / Performance benchmarks.
  - Performance issues in chromecast, mainly when parsing manifest (xml to json process). Orage reduced parsing time for Smooth streaming from 4-5 seconds to millisecond removing the xml to json process.
  - Performance issues parsing long manifests. Mainly for live events (segment timeline). 
  - Could web workers being a solution to perf issues? Level of compatibility in browsers.
  - Logs: profiling information about methods affected by perf (parsing)
  - Computer not able to play high bitrates (CPU issues)
  - Review abr algorithm. How to manage drop frames situations? review drop frames threshold with regard to abr algorithm.
  - Buffer length recommendations per device
  - Make empirical tests so performance issues are based on real numbers and we can also measure impact of changes
* Functional tests.
  - Have a look at functional tests and issues with seeking and timeouts
  - Functional tests are critical. Modifications to get it up as soon as possible:
    - 1.- Remove parts that causing false positives (seeking timeouts)
    - 2.- Once point 1 is ready and working, analyze seeking timeout issues
  - Jesús to talk with browserstack to confirm we have the right environment 
  - Evaluate the idea of running our own instances for functional testing (selenium?) or different providers
  - Evaluate use of headless chrome for testing some features (ex: abr algorithm).
  - We may need our own machine to do functional tests that have hardware requirements (DRM).
  - Require unit tests to be included in PRs. Otherwise don't accept the PR
* DEMO: CMAF low latency. Status and next steps.
* Low latency enhancements:
  * Catch up through rate increase. 
    - API for setting rate increase number 
    - API for setting live latency delay threshold. Beyond that, playback rate will be increased
    - Not completed chunks issue -> file issue in browsers
  - Concern: what should be the behaviour in case of using low latency services with segment timeline
  - Add UI controls to dash.js reference to control live latency
  - Documentation for live latency. How it works? What parameters affect it?
  - Once documentation is ready, check it up with DASH-IF to see if we need to complete it
  * Jump forward to live past a certain threshold of configurable latency (can we use this for sync across devices?).
* Trick play mode.
 - Require test vectors with adaptations for trick play mode.
 - We need to check how dash.js works with adaptation for trick play mode.
 - Don't play audio when trick mode is activated
 - Adaptations for trick play must be used only when in trick play mode

### 12:30 – 13:30: Lunch, Networking

### 13:30 – 17:00: Afternoon session
* Development workflow / PR reviews.
 - Add a note in the development guide so people knows how they can contribute approving pull requests.
* Bi-weekly calls.
  - Announce topics before the call
  - Change the coordination call to be once per month
* Architecture - Requests/Segments/Manifest updates workflow.
  - Put all the interface changes in dash.js v3.0
  - Once done and tested, start with the internal changes
* Handling missing/on error segments.
  - Two default "number of retries", one for vod, one for live.
  - Update documentation to say number of retries could be 0.
  - New configuration parameter to indicate that once a request failed (after retrying logic is completed), player should skip to the next segment
  - Skip segment documentation: include a note about possible implications of skipping segments when we are getting 404 
errors because we are in live edge position.
  - Resync before retrying (live streams). Limit time synchronizations: don't synchronize if latest one was done X seconds ago
  - Try same segment but with a different quality (how many qualities to test with? review Dave document to get a better idea)
  - Dave will share a document that describe failover mechanism
  - Work on test vectors that raise missing/errors on segments
* Reset BlacklistController after url resolution failed (#2539).
 - Related with previous one (Handling missing/on error segments.). Wait for decisions taken on "Handling missing/on error segments." before taking any extra action.
* DEMO - Multi Period Management changes. Reuse of MediaBuffers & Prefetching.
  - period-connect, there is time gap but codec can be reused.
  - period-continues, playback can continue. There is no time gap, there is no codec change. Use it as part of multi-period management change
  - better test vectors for multiperiod
  - provide to waqar a list of possible of test vectors to be able to test different combinations (ex: fps change during period transition, periods using segment timeline, etc)
  - Review #2401 (review multiperiod with segment timeline). Nicolas: end of the first period seems to be not detected properly
* Dash.js and start-over in live channels. Dynamic -> static MPD. How control start of player at program start (anchor and/or mediaPresentationDuration).
 - Regarding Tobbe demo, right approach would be using an anchor to change the playback start position
 - Encoder live to vod -> keep stream as dynamic and set mediaPresentationDuration property
* Offline playback for progressive webapps.
  - Orange team is interested on working in this topic (interested on on-demand profile)
  - Evaluate adding it offline playback as an optional module (in the same way protection module works)
  - When recording, using an API, user has to indicate what are the renditions that should be recorded (max/min bitrates, which tracks should be recorded: multi video tracks, multi audio tracks)
  - Original manifest should be filtered/adapted so it points to the "recorded" adaptations/representations/segments
  - Send a message to the group to see if someone else is interested on working in this feature
* SAND message support for live in mobile environment.
 - Fraunhofer developing a separated library out of dash.js
 - Add functionality to dash.js so it it able to parse SAND messages included in the MPD
 - Add the ability to modify the manifest json object when it is loaded and before is parsed as a way of allowing SAND message implementation at the application level
 - Anything we retrieve something it should interruptable (hooks) as a way of making it more extensible

### 15:30 – 16:00: Coffee break
* Leap seconds discussion.
* PR #2494 - Support of Audio/Video elements.
 - Merge PR
 - Add a warning in case there are video tracks in the stream that is attached to an audio element
 - Add an API that allows the user to filter type of tracks attached (ex: use a video element but I don't want audio tracks to be attached) -> ignoreTrackType. ignoreTrackType is called automatically when using audio elements to ignore video tracks
* PR #2453 - ObjectIron replacement.
 - Jesus to talk with nathan about moving ObjectIron modified version to src and license changes
* Industry needs / IOP conflicts.
 - Create a flag (on by default) to allow or not IOP conflicts
* ABR algorithm. Thoughts. Issues, PRS (#2116, #2230). 
 - Jesus to talk with Rob about the possible use of his Lab to get results about ABR algorithm
* Reference Player
 - Improving UI of dash.js reference player -> Use of reference player as a debug tool
 - Improve graphs panel. Look for a new graph component
 - Which other metrics we could show in panels? ex: segment duration
 - Smaller video, more space for debug information
* Open items & Wrap-up.
* Take a group photo!

### 18:00 – 21:00: Group Dinner at “Opera Italiana”, 6 p.m.  http://www.opera-italiana.com/en.html 