This page contains the agenda for our next meeting and the minutes for our previous meetings.

# AGENDA: May 31st, 2013

Present: Ross,
## Approval of Minutes from May 17th Meeting
Minutes of May 17th Meeting were approved with the following changes:

1. TBD

## Status Update
### Actions from May 17th Meeting

1. DONE: Add read-me for how-to run grunt and tests - **Kirk**
1. DONE: **Ross** to add Kirk as Admin, to take role of Project Committer
1. IN PROGRESS: **Ross** to mount gov doc on wiki. 
    1. DONE: Need new page to list roles (see https://github.com/Dash-Industry-Forum/dash.js/wiki/governance-model)
    1. DONE: Describe decision making process (see https://github.com/Dash-Industry-Forum/dash.js/wiki/governance-model)
    1. Expand contribution process
    1. Map GitHub roles to project roles
1. DONE: **Bart** sends out doc for integration changes - [ http://nvie.com/posts/a-successful-git-branching-model/]( http://nvie.com/posts/a-successful-git-branching-model/)
1. DONE: **Nathan** response to pull request from Adam and **Ross **will follow-up with him about procedure. 
1. Send copy of any signed feedback agreements to DASH IF Exec Director for safe-keeping. **Will** to do. 
1. DONE: Ask Google for logo to add to contributors section of player - **Will**. 
1. DONE: **Will** to make bullet points for Jan. Jan to pimp Jeff's session at SME next week. 
1. **Nathan** send Kirk list of test vectors that don't work in Chrome to test in IE.
1. DONE: At SME, the general DASH session will announce the project and demo the player. Jeff goes in to deeper dive. Current status is that project is announced but we will defer 1.0 release until broader compatibility is achieved against test vectors after browser upgrades. 

## Discussion Items

###  Feedback from Streaming Media East
**Jeff** to provide feedback from his session at Streaming Media East.

### Code Coordination Strategy
**Bart** requested that we review a [proposed branching strategy](http://nvie.com/posts/a-successful-git-branching-model/) and consider adopting it.

### Better JS Library management
**Will** observes we need all these external libraries to function. (UI excluded)

    <!-- Libraries -->
    <script src="app/lib/jquery/js/jquery-1.8.3.min.js"></script> 94KB
    <script src="app/lib/q.js"></script> 46KB
    <script src="app/lib/dijon.js"></script> 22KB
    <script src="app/lib/xml2json.js"></script> 10KB
    <script src="app/lib/objectiron.js"></script> 7KB
    <script src="app/lib/long.js"></script> 23KB
    <script src="app/lib/Math.js"></script> 1KB

    <!-- Minified Dash -->
    <script src="dash.min.js"></script> 72KB

Do we really need all of these? Could we replace the entire library with a few functions that are actually used? Right now we have a download of 275KB to play adaptive content. The Flash code we have to do the same is 42KB. 

The general goals could be expressed as:
1. using as little of external libraries as possible 
1. keeping the minimum code necessary for playback to < 50KB. 
1. if having a external libraries is unavoidable, then can we aggregate while minimizing so that there is a single dash.min.js which in a single GET request delivers all the necessary code for playback. 

### Keeping the project community informed.
**Ross** observes that bi-weekly meetings can be productive but they can also exclude community members unable to attend.

**Ross** proposes that no decisions are made in meetings. Such meetings should create proposals which will be submitted to the mailing list and subject to the appropriate [decision making process](https://github.com/Dash-Industry-Forum/dash.js/wiki/governance-model) this will ensure maximum participation and oversight from project members. Meeting minutes will therefore be shared via the mailing list after each minute.

### Proposed Decision making process
**Ross** Shared a document on [decision making process](https://github.com/Dash-Industry-Forum/dash.js/wiki/governance-model) via the mailing list. This is under review via the lazy consensus process.

# Minutes: May 17, 2013

Present Will, Jeff, Bart, Kirk, Angelo, Nathan, Alex, Ross, Jan, Iraj, Kilroy, Beatrice

Agenda

1. Confirm time for meeting or ask for adjustments - stick with time. 10h00 PST every two weeks starting May 17th
2. Switch over to DASH IF audio and webex for future calls  - from next meeting. **Will** to update meeting invite. 
3. Summarize updates to site
 1. License headers added to files
 2. "How to contribute" section added to wiki, along with links to the feedback agreement.
 3. Reference player updated to v0.2.3
 4. MS code - fixes for other browsers, test infrastructure, using grunt. 
4. Add read-me for how-to run grunt and tests - **Kirk**. 
5. **Ross** to add Kirk as Admin, to take role of Project Committer. 
6. Governance doc distributed by Ross - discussed and approved by those present. . Need continuous integration later. **Ross** to mount gov doc on wiki. Need new page to list roles. 
7. **Bart** sends out doc for integration changes - [ http://nvie.com/posts/a-successful-git-branching-model/]( http://nvie.com/posts/a-successful-git-branching-model/) - please review. 
8. Open pull requests - who is reviewing - Nathan is looking. **Nathan **response to pull request from Adam and **Ross **will follow-up with him about procedure. 
9. Send copy of any signed feedback agreements to DASH IF Exec Director for safe-keeping. **Will** to do. 
10. Ask Google for logo to add to contributors section of player - **Will**. 
11. **Will** to make bullet points for Jan. Jan to pimp Jeff's session at SME next week. 
12. **Nathan** send Kirk list of test vectors that don't work in Chrome to test in IE. . 
13 At SME, the general DASH session will announce the project and demo the player. Jeff goes in to deeper dive. Current status is that project is announced but we will defer 1.0 release until broader compatibility is achieved against test vectors after browser upgrades. 



# Minutes: April 26, 2013

Present Will, Doug, Ross, Bart, Angelo, Yojak, Jeff, Steve, Nathan, Kirk, John, Rich, Vishal, Makoto,Charles

Agenda

1. Introduction and welcome.
2. Legal Summary - DASH IF members are now covered by changes to the [Bylaws](http://dashif.org/documents/DASH_IF_Bylaws-3-7-2013.pdf) and [IPR declaration](http://dashif.org/documents/DASH_IF_IPR_Policy-Appendix-B-3-7-13.pdf), which allow for members submission to open Source projects administered by the Forum, under BSD-3 clause license. Non-DASH IF members can also contribute, but must first sign the Feedback agreement [Feedback Agreement](http://dashif.org/documents/DASH_IF_feedback_agrement.v.2013.pdf). Will will mount these on a wiki page. All submitters must sign prior to requesting a pull. Will will ask Google to sign feedback agreement. 
3. All files must carry the new BSD header - Will to provide to Nathan. 
4. Get firm commitments from those interested in submitting: Digital Primates, Akamai, Microsoft, Path1. 
5. Establish procedure and process for a) reviewing pull-requests. Submitters will be able to nominate admin. Review to be described in doc shortly after call, sent out by Ross. 
6. Establish procedure and process for bug submission,  triage,and assignment. Admin will respond to bugs.  Noted that may outgrow github bug submission quickly, but will start with that.  
7. Establish procedure and process for establishing scope and timelines. Requirement to satisfy DASH-AVC/264 test vectors is a common requirement for DASH IF members. 
8. Everyone should join the "dashjs" Google Group listserver at [https://groups.google.com/d/forum/dashjs.](https://groups.google.com/d/forum/dashjs.)
9. Establish a bi-weekly working call. Suggest Friday at 10h00 PT every two weeks starting today. I need a volunteer to run the calls if I am out. Ross volunteers. 
10. Other items? Iraj, suggest create new repro to make a clean transition. Will objected as being disruptive to what has already been established. Compromised on a code review by Jeff/Ross within the next two weeks and a commitment to have legal coverage for the one non-DASH IF submission within the same time period.  
11. Kirk  (MS) noted that submitted Google test code not directly applicable to player. Ross suggests two repositories. Another suggestionfor same repo, different directory.  Bart seconds one repro, separate directory. We'll go with a separate Test directory for now. 