08:30 - 09:00 – REGISTRATION ((Dolby offices), WELCOME COFFEE

Who was present? 
* Stefan
* Dimitri
* Bernhard
* Markus
* Mateo
* Garret
* Cooper
* Tobbe
* Dan
* Iraj
* Kilroy
* Greg
* Casey
* Will
* Frank
* Richard


09:00 - 12:30 – MORNING SESSION - CODE base:

1.	Demo: SAND / Annex D Metrics reporting demo
a.	Stefan  - server and network assisted DASH. Reporting metrics using standardized messages, then coordinating clients competing for same bandwidth. Node.js implementation of DANE. Metrics element added to mpd. Messages sent every 2s. Uses HTTP headers. In case of 5Mbps connectivity, suggests both clients move to 2.3Mbps. Node server can be used to visualize switching. 
b.	Fixed bugs in metrics calculations. Issue # 1707
c.	Keep functionality external. Add to  CONTRIB.
d.	Add higher order metrics to get requests. API against MediaPlayer. 
2.	Multi-period optimization for non-tear-down
a.	Today tear-down mediasource between periods. Introduces flicker. 
b.	Rules for when we do not need to tear down mediasource
i.	PeriodContinuity indicated in period element. Amd 3. Must be adjacent periods. Live-sim has this today    <SupplementalProperty schemeIdUri="urn:mpeg:dash:period_continuity:2014" value="p24695642" />
ii.	If AVC1 || AVC3, if 4cc code matches and profile =< what was already playing, then can re-use. 
iii.	If HEVC, same. 
iv.	Expect this to work with DRM if keyID matches across periods. 
c.	Test vector – make one or have Waqar. Positive and negative test case. 
d.	For multichannel switching, tear down. For DRm content
e.	Place in 2.5 to support ad insertion. Issue # 1708
3.	Refactoring of indexHandler
a.	IndexHandler figures out what fragment to get next. Streamroot broke up indexhandler into several pieces, but still carries legacy baggage. Would like to write clean version from scratch. 
b.	Related to objectIroning of manifest object. 
c.	Break in to two efforts – one for indehandler and the other 
d.	Use of Epsilon may be addressed. Not needed for segmentTimeline or
e.	Lloyd has offered to do. Dan would like to do. Lower priority for 2.5
4.	Support of large numbers using big.js
a.	Smooth need 54bits for 10 GHz timescale from 1972 or earlier. 
b.	Need to support 64 bit numbers. Extensive replacement required. Could limit to segmentTimeline.
c.	Need to review libraries, like big.js. Only require addition. 
d.	Coordinate with isoboxer parser. 
e.	Issue #1619.
5.	Retry Logic discussion 
a.	What should the player do when it gets a 404 || 500 on a segment? 
b.	Default today is retry 3 times and fail. 
c.	Proposal now is issue #651
i.	VOD
1.	If alt baseURL, then try all alts. If they all fail, then  go back and try different qualities.
2.	Try same index at lower quality.
3.	Timeout should be segment duration.
ii.	LIVE Edge playback
1.	Do manifest update, then time sync.
2.	2 retry first at half segment duration, 
3.	Same as VOD. 
d.	If XHR times out, then change to 60 retries. 
e.	Test vectors with missing segments. 
f.	APIs to adjust these properties. 
g.	Investigate when live segments are fetched at live edge. Do we wait for segment availability? Issue #1709
6.	Review of multi-period handling for ad insertion – bug for ad insertion samples issue #1710
7.	Using the new Fetch() API https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API to speed up start-time with larger segments. Could implement this polyfill https://github.com/github/fetch. 
a.	Dan will look anyway. Stefan and Dave have investigated. Issue #1474
8.	EME key rotation
a.	Stefan – received live stream with rotating keys every other 2s segment with pssh boxes. Relying on EME to raise event. Issue that did not receive onEncrypted event in every browser. Chrome works. Workaround was to parse media segment, check if bit difference in pssh, then simulate onEcrypted event. 
i.	Best practice – only apply this to widevine. App should not need to do anything. Should request keys upfront. 
ii.	Pssh should not be in init, otherwise . 

11:45 - 12:10 DOLBY CINEMA EXPERIENCE

12:10 - 13:10 – LUNCH, NETWORKING

13:10 - 17:00 – AFTERNOON SESSION - Features and Project:

10.	Player priority for which adaption sets to start playing – Thomas
a.	DASH IF has doc about multitrack selection – subtitles, captions, accessibility roles. Something should start playing at beginning.
b.	Main content should be annotated – that is supported today in dash.js. Other is alternative. 
c.	Must selected codecs that can be played within each. 
d.	Then automatic selection based on capabilities and user settings. 
e.	Client processing model is documented. @SelectionPriority and @label implemented in AMD4.
f.	New proposal for MSEv2 around capabilities discovery https://github.com/WICG/media-capabilities .
11.	Better robustness of segment duration variation for segment timeline
a.	Problem – segmentTimeline , player only supporting +/- half segment duration . Issue #. @T defines start of segment. https://github.com/Dash-Industry-Forum/dash.js/issues/1711 
b.	Solution is trust segmentTimeline.  – are incorrectly applying variability logic outside of segmentTemplate. 
12.	DEMO – webRTC p2p
a.	Shown by Akamai, using dash.js
13.	Trick Play
a.	Dan – would like to implement. 
b.	Need fastforward and rewind.
c.	Use seek approach so consistent implementation in both directions.
d.	Waqar made some test vectors - http://dash.edgesuite.net/dash264/TestCases/9b/qualcomm/3/Trick_Multi_live.mpd 
e.	Detect trick mode track, if present add ff and rewind buttons to control bar. 
14.	Demo of image subtitles - Subtitle status and integration of new imscJS library.
a.	Proposal from Tobbe. Flexible scheme based on segmentTemplate.
b.	Add design to github. Open for comments. 
<AdaptationSet id="3" mimeType="image/jpeg" contentType="image">
  <SegmentTemplate media="$RepresentationID$/tile$Number$.jpg” duration="125" startNumber="1"/>
    <Representation bandwidth="10000" id="thumbnails" width="6400" height="180">
      <EssentialProperty schemeIdUri=“dashif.org/thumbnail_tile” value="25x1"/>
    </Representation>
  </SegmentationTemplate>
</AdaptationSet>
15.	HTTP 2.0 and Dash.js (Server push)
a.	Beta available from Akamai. 
b.	K-push, add header hint to server to send sequence of segments.
c.	Need to find out
i.	How does dash.js know if H2 supported on host?
ii.	Initiate k-push – which specific header
iii.	How does XHR request pushed content?
iv.	How to cancel push from client JS.
16.	W3C Clear Key support in dash.js
a.	Sander suggested our implementation not to IOP. 
b.	Version of Content protection built in to each browser. 
c.	Looks like any other DRM
d.	Registered system ID for clearKey.
e.	Client requests key via 3rd party channel, feeds to CDM.
f.	http://media.axprod.net/TestVectors/v7-MultiDRM-SingleKey/Manifest_1080p_ClearKey not working. Issue #1671. 
g.	Need to clean out cablelabs test vectors from default player, including DASH IF test vectors. 
h.	Reach out to Sander . 
17.	Overall performance on Smart TVs and set-top boxes deployments (startup time, decryption, buffer pruning, ...)
a.	Maxdome – main business. Implement on TVs, besides EME problems, all TVs after 7min, rebuffering every chunk. Player related. 
b.	Vudu and BBC ran in to issue. 
c.	Intervals not running at expected cadence?
d.	Need to test on lower powered devices - cheap netbooks. 
18.	United testing of full application
a.	During 2.4 release, realized baseURL support broken. Not noticed due to incomplete manual testing.
b.	Project getting to big for manual testing.
c.	Need to backfill tests
d.	During 2017, will only accept PR’s if they are accompanied by tests. Need to communicate to project. 
e.	Test coverage – Istanbul? Switched to Mocha from Jasmine. 
f.	Nightly build should show test coverage. 
g.	Use _ to indicate “internal” functions for debugging and testing. 

19.	Browserstack testing - https://mediaplayout-ci.cloud.bbc.co.uk/jenkins/job/smp.browserstack.dashjs.upstream/312/ to view
a.	BBC wrote automated tests. Run under our browserstack account.
b.	Every night, it fails, due to subset of tests.
c.	Need to remove these tests because they distort results, mainly for win7. 
d.	Issue #1714
20.	LMSG
a.	3 proposals for signaling last segment
i.	LMSG signal
ii.	Use segmentTimeline with r value != -1
iii.	Add new endNumber property.
b.	Segment profiles attribute signals inclusion of LMSG. 4.3.5.5 of DASH IF IOPv4
c.	Issue to add 
21.	CTA WAVE
a.	Device Playback task force looking to make MSE/EME playback reliable on CE devices. 
b.	Dash.js relies upon underlying media platform. What issues are observed? Would like to gather info from dash.js.
c.	Submit issues directly - https://github.com/cta-wave/device-playback-task-force/issues .
22.	Improving code simplicity - which are the best candidates?
a.	IndexHandler
b.	ES5 port to ES6 (presence of var for example).
c.	Manfest parser, removing iron
d.	Removing TTML parser, adding in IMSC1 
23.	MPEG-LA and DASH patent pool - affect on dash.js project and utilization
a.	Discuss at dinner
24.	Road Map 2017 - Top Ten Goals
a.	Robustness of playback
b.	Low latency live (including CMAF, MPEG). 
c.	Code simplicity
d.	Ads  - robustness between periods and content types. 
e.	DRM – key rotation for live
f.	Even more modularity – fetching, manifest parsing, 
g.	Error reporting – error codes
h.	Low performance devices (Faster startup)
i.	Tile based VR. 
j.	Metrics – SAND
k.	Dead streams in demo page
l.	Multi-channel audio (verify)
m.	Understanding which features are supported. 
n.	Documentation
o.	MPD Chaining
25.	Take picture
![](https://cloud.githubusercontent.com/assets/2762250/21319973/369e19cc-c5c4-11e6-8fc7-168b8e87869d.png)
18:00 – 21:00  - GROUP DINNER AT "BOXING ROOM", 399 GROVE ST, SAN FRANCISCO
