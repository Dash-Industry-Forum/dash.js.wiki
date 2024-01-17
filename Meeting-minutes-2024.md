# 2024-01-16

* Time: 17:00 - 18:00 CET

* Participants: Ali, Casey, Will, Stephan, Tobbe, Bertrand, Daniel

## General
* Casey talking to Dan if they can provide DASH + Fairplay content
  * Not sure if any content available at this point
* Daniel to check with Thasso if Castlabs has any content
* Daniel to prepare dash.js roadmap planing for one of the next IOP calls
* Potential contribution from Pluto for XLink onRequest
  * Daniel contacted Dan and Kevin again, waiting for feedback

## Version 4.7.4
* Planned release date is the 30th January
* Milestone: https://github.com/Dash-Industry-Forum/dash.js/milestone/61

### Closed
* Add settings for IMSC rollUp and displayForcedOnly parameters. Previously those parameters were hardcoded
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4336
  * rollUp: new lines of text appear at the bottom of the screen and push the previous lines of text upward, creating a rolling effect.
  * displayForcedOnly: If and only if the value of displayForcedOnlyMode is "true", a content element with a itts:forcedDisplay computed value of "false" SHALL NOT produce any visible rendering
* Add API endpoint to trigger manifest refresh
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4330
* Include HTTP request range in data that is passed to modifyRequest callback
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4350
* Fix errors in Typescript definitions
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4348
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4349
* Fix invalid warning in StreamProcessor
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4355
* Remove Chrome workaround in CI/CD as there is a fix for the CircleCI browser tools plugin now
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4335
* Remove unused dependencies from the package.json
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4356

### In Progress
* Add support for downloadable font functionality as defined in DVB DASH
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4338
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4337
* Fix flickering/blinking of IMSC subtitles
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4359
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4358
* Add subtitle event handling for manual rendering of subtitles
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4360
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4317

### Open
* Update getting started guide and contribution guidelines
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4347
* Fix HbbTV testcases
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4328
* Rapid seeking causes playback to stall
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4318

## Version 5.0.0
* Project Board: https://github.com/orgs/Dash-Industry-Forum/projects/8/views/2
* Added Github action to deploy v5.0.0 branch to https://reference.dashif.org/dash.js/v5/samples/dash-if-reference-player/index.html

### General
* After release of version 4.7.4 merge changes from v5.0.0 branch to development and completely focus on this new version

### Latest additions (see project board for all changes)
* Use CommonMediaRequest and CommonMediaResponse classes from the SVTA Common Media Library. 
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4299
  * Allows us to use the RequestInterceptor and ResponseInterceptor methods

### Currently Ongoing
* Refactor CMSD implementation to use the Common Media Library's CMSD parser
  * https://github.com/Dash-Industry-Forum/dash.js/pull/4351
* New Reference UI
  * https://github.com/Dash-Industry-Forum/dash.js/issues/4234
* Merge latest changes from development into v5 branch
  * Requires a lot of manual work as we have lots of merge conflicts

### Others
* Stephan might be coming up with additional changes regarding EssentialProperty

## Other items
### Common Media Library
* SVTA issuing open call for suggesting work items and then prioritize the items afterwards
  * Open call still running, couple of items identified
    * Common Media Library accepted for Montevideo summer camp
    * Common ContentSteering model
* Ultimate goal: Get this integrated into open-source players e.g. dash.js and hls.js
  * Casey also working CEA-608 support for the CommonMediaLibrary
* Port of existing code
  * ID3 utilities in the CommonMediaLibrary, potential integration in dash.js. Would add additional functionality to dash.js.
  * Parse the payload of the emsg events
  * ID3 events can be detected via the schemeIdUri in the InbandEventStream
  * Casey. To issue a PR soon.

### MHV and SVTA Segments:2024
* dash.js presentation at Segments 2024
* Who is attending
  * Will (MHV), Ali (both), Casey (not sure), Guillaume, Christoph

### Livesim2
* Issue with the UTC timing element
  * https://github.com/Dash-Industry-Forum/livesim2/issues/147
  * Tobbe, Daniel: Check specification and continue discussion in Github issue
* Support for Clearkey
  * https://github.com/Dash-Industry-Forum/livesim2/issues/122