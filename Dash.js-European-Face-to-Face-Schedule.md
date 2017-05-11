### 09:00 – 9:30: Welcome
* Welcome and introductions.
* More European-friendly bi-weekly call time.
* Project Admin list review and nominations for new admins additions.
* Hiring a developer for DASH IF - Budget from Dash IF to hire dev.
### 09:30 – 12:00: Morning session.

* Documentation and developer resources
* Overview of Dash.js core classes, event and general project Architecture.
* Architecture - Adding unit tests and removal of singleton pattern.
* DEMO - SANDLibrary and SANDServer.
* Implementing of Dash Events.
* Implementing offline playback.
* Captioning and IMSC1 - https://github.com/Dash-Industry-Forum/dash.js/pull/1693.
### 12:00 – 13:00: Lunch
### 13:00 – 15:00: Afternoon session
* Akamai MAE 2.0 demo.
* CMAF low latency chunks and fetch() support.
* Better and clearer APIs to control buffer.
* Support for MPD chaining https://github.com/Dash-Industry-Forum/dash.js/issues/1770.
* DRM support - status, polyfills, workflow.
* Keyrotation: - 1) would it be possible to use this feature if only the init segment carries PSSH and that does not get updated when keys rotate, however, the ‘sgpd’ box in segments are updated with the corresponding KID upon key change? 2) According to my latest information root-leaf keyrotation is the default method in Edge (PlayReady) environment. Would it be possible to enforce the basic crypto-period key rotation feature instead of the default one?
## 15:00 – 15:30: Coffee break
## 15:30 – 17:00: Late afternoon session
* Track switching and segments dowload scheduling - https://github.com/Dash-Industry-Forum/dash.js/issues/1926.
* Live stream segment request timing - see http://24x7dash-i.akamaihd.net/dash/live/900080/dash-demo/dash.mpd and https://msl32test2-i.akamaihd.net/dash/live/257940/bostonlab/dash.mpd.
* SegmentTimeline, dash.js deliberately does not look at UTCTiming at all.Some other players, notably shaka-player, uses UTCTiming also for SegmentTimeline.See https://github.com/Dash-Industry-Forum/dash.js/issues/1916#issuecomment-300471402.
* RC/testing cycle review process ([bbert] add automatic functional testing?).
* PR - Code review process.
* Buglist - it's large. How do we encourage people to work through it? Triage process?
* Roadmap items, like CMAF, EME’s setServiceCertificate API support (Chrome 59 - Verified Media Path feature), etc…
### 17:00 – 18:00: Reception
### 18:00 – 21:00: Dinner at http://www.markthalleberlin.com