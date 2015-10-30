<img src="https://cloud.githubusercontent.com/assets/2762250/7824984/985c3e76-03bc-11e5-807b-1402bde4fe56.png" width="400">

Menu

* [DASH.js API Docs](http://cdn.dashjs.org/latest/jsdocs/MediaPlayer.html)
* [Recording of talk about the refactor](http://dashif.org/reference/players/javascript/1.2.0/index.html?version=all&mpd=http://msopentechdashmedia.streaming.mediaservices.windows.net/c41e1b4e-3b83-4ab0-8c2e-6d478fc470de/Dash.js%20refactor%20tech%20talk%20-%20Mikhail%20.%20.%20.%20-%20Friday,%20September%2019,%202014%209.27.04%20AM.ism/Manifest(format=mpd-time-csf))
* [Extending the Player](https://github.com/Dash-Industry-Forum/dash.js/wiki/Extending-the-Player)
* [JSLint Compliance](https://github.com/Dash-Industry-Forum/dash.js/wiki/JSLint-Compliance)
* [Grunt tasks](https://github.com/Dash-Industry-Forum/dash.js/wiki/Grunt-tasks)
* [Milestone Scope](https://github.com/Dash-Industry-Forum/dash.js/wiki/Milestone-Scope)
* [How to Contribute](https://github.com/Dash-Industry-Forum/dash.js/wiki/How-to-Contribute)
* [Meeting Minutes](https://github.com/Dash-Industry-Forum/dash.js/wiki/Meeting-Minutes)
* [Derivative Players](https://github.com/Dash-Industry-Forum/dash.js/wiki/Derivative-Players)
* [How to Release Dash.js](https://github.com/Dash-Industry-Forum/dash.js/wiki/release-procedure)
* [ES6 Refactor](https://github.com/Dash-Industry-Forum/dash.js/wiki/ES6-Refactor)

### Demo
Find the latest tagged release of the player [here](http://dashif.org/reference/players/javascript/index.html).

Find regular nightly builds of the development branch [here](http://vm2.dashif.org/dash.js/samples/)</br>
The nightly builds are likely to contain the latest bug fixes and improved performance, but may be unstable as they are in mid-development. 

**Note: Oct 30 2105 - dash.js is in the middle of a significant refactor to the 2.0 version.** This will bring a host of new features and a more scalable and modular architecture, with significant changes coming to scheduling, events and dependency injection. While this transition is happening, new PR’s issued against Dev branch will most likely not be pulled in. We encourage you to hold off your PR's until the new architecture has been merged with /dev/ and then to rebase your PRs against that branch before re-submitting them. The /dev/ branch should be ready again by mid to late November. We'll notify everyone via the list server and this wiki when it's time.

### What
dash.js is an initiative to establish a production quality framework for building video and audio players that play back MPEG-DASH content using client-side JavaScript libraries leveraging the [Media Source Extensions](https://dvcs.w3.org/hg/html-media/raw-file/tip/media-source/media-source.html) API set as defined by the W3C. The core objectives of this project are to build an open source Javascript library which
* Is codec agnostic
* Allows for multiple segment encapsulation types
* Allows for multiple content protection schema
* Allows for simple substitution of switching rules, loading methods and fail-over/down logic

The initial implementation will build upon this flexibility to produce a player which matches the [DASH264](http://dashif.org/guidelines/DASH264-base-v09.pdf) recommendation of the DASH-IF, namely:
* Uses H.264 for video and HE-AAC for audio
* Base Media File Format segments
* `urn:mpeg:dash:profile:isoff-on-demand:2011` and `urn:mpeg:dash:profile:isoff-live2011` profile support
* time-aligned, closed-GOP segments whose duration does not vary more than 25% from the mean
* SMPTE-TT captioning
* CENC DRM support


### Why
HTTP Adaptive streaming provides for robust streaming, with random access, that adjusts to changes in throughput to avoid rebuffering. Use of HTTP:80 allows for transit across most networks, proxies and firewalls. MPEG-DASH provides an ISO standard [ISO/IEC 23009-1](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=57623) which combines the best features of Apple's HLS, Adobe's HDS and Microsoft Smooth Streaming in to a modern format that is flexible enough to handle mutiple addressing schemes, TS and BMFF support for segment encapsulation,  multi-track video and audio, timed metadata and advertising insertion. Rather than require that each browser support DASH directly, the Media Source Extensions expose an interface to the HTML Media element to allow the ad-hoc addition of media segments. This allows client-side script to parse manifests, request segments and apply switching logic while leaving the video decoding and rendering to the browser. The combination is a flexible and powerful platform on which to build cross-platform media players. 

### By whom
This project is organized by the [Dash Industry Forum](http://dashif.org), a non-profit industry association established to catalyze the adoption of MPEG-DASH. [Membership](http://dashif.org/members/) includes many large media companies, including Microsoft, Qualcomm, Ericsson, Adobe, Sony, Cisco, Intel and Akamai. 

### License
All code in this repository is covered by the [BSD-3 license](http://opensource.org/licenses/BSD-3-Clause). This permissive license allows redistribution and use in source and binary forms, with or without modification, without cost or any license fees. It is our intent that you use this code to freely build DASH players for personal, company internal, or commercial purposes.

### Email list
This project communicates via the 'dashjs' Google group.  You may apply to join the email list by visiting [https://groups.google.com/d/forum/dashjs](https://groups.google.com/d/forum/dashjs).