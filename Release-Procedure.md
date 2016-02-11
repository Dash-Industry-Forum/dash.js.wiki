# Dash.js Release Procedure
##### **Pre-release: (Post Code Freeze Date)**
* Update version numbers in MediaPlayer.js, Package.json
* Create a new release candidate for all changes pulled into development (even if they are minor).  
* The release candidate should be a branch named RC_vX.X.X not a tag.  
* Create Release Notes and share on mailing list for feedback.
* Add release notes to the reference player note section.


##### **Release** 
* Merge Development into master.  Development should be the same exact state as the Latest RC Branch. 
* Once Master is merged pull it locally and build DIST files. 
* Push DIST Files to master. 
* Use GIT Release UI to draft a release. 
  * Tag the release with the version number.  vx.x.x
  * Title release Dash.js vX.X.X
  * Add Release Notes created before hand.
  * Save as Draft for now.
* Ask Will Law to pull master and run "grunt release" to build JSDocs with cmd "grunt jsdoc"
  * Ask Will to upload JSDoc and Min files to cdn.dashif.org under vx.x.x
  * Ask Will to upload Dash.js Reference player to Dash IF website and update the archive index page. 
* Publish Release by going to saved draft and clicking publish. 
* Get Tag release URL and Send out official Dash.js Release Email (Template Below)
* Delete All RC Branches for cleanup


##### Email Template 

<pre>
Hello All, 

We are pleased to announce that a new version of Dash.js has been released!  
A big thank you to all the contributors that made this release possible!
  
Release Info Here:
https://github.com/Dash-Industry-Forum/dash.js/releases/tag/v[VERSION HERE]

The latest minified files have been hosted on a global CDN and are free to use in production. 
The “latest” branch will be updated with each release to point to the latest content. 
The branches tagged with a specific release will never change once archived. 

Latest:
http://cdn.dashjs.org/latest/dash.all.js
http://cdn.dashjs.org/latest/dash.debug.js
http://cdn.dashjs.org/latest/dash.min.js

https://cdn.dashjs.org/latest/dash.all.js
https://cdn.dashjs.org/latest/dash.debug.js
https://cdn.dashjs.org/latest/dash.min.js

v[VERSION HERE]
http://cdn.dashjs.org/v[VERSION HERE]/dash.all.js
http://cdn.dashjs.org/v[VERSION HERE]/dash.debug.js
http://cdn.dashjs.org/v[VERSION HERE]/dash.min.js

https://cdn.dashjs.org/v[VERSION HERE]/dash.all.js
https://cdn.dashjs.org/v[VERSION HERE]/dash.debug.js
https://cdn.dashjs.org/v[VERSION HERE]/dash.min.js

The latest docs are also available here:
http://cdn.dashjs.org/latest/jsdocs/MediaPlayer.html

DASH-IF Hosted Player:
http://dashif.org/reference/players/javascript/v[VERSION HERE]/samples/dash-if-reference-player/index.html

Release Notes [VERSION HERE]
[ADD NOTES HERE]
</pre>