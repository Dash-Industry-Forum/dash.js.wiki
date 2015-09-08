# Dash.js Release Procedure
##### **Pre-release: (Post Code Freeze Date)**
* Create a new release candidate for all changes pulled into development (even if they are minor).  
* The release candidate should be a branch named RC_vX.X.X not a tag.  
* Create Release Notes and share on mailing list for feedback.  Better to do this early so get accurate info. 

##### **Release** 
* Merge Development into master.  Developement should be the same exact state as the Latest RC Branch. 
  * You can either create a test branch off Master to test the merge from development - Or be prepared to konw how to reset to prior commit point. 
  * If merge is clean change to master and delete test branch.
* Once Master is mergeded pull to local and build DIST files. 
* Push DIST Files to master. 
* Use GIT Release UI to draft a release. 
  * Tag the release with the version number.  vx.x.x
  * Add Release Notes created before hand.
  * Save as Draft for now.
* Ask Will Law to pull master and run grunt to build JSDocs with cmd "grunt jsdoc"
  * Ask Will to upload JSDoc and Min files to cdn.dashif.org under vx.x.x
* Publish Release by going to saved draft and clicking publish. 
* Get Tag release URL and Send out officail Dash.js Release Email (Template Below)
* Delete All RC Branches for cleanup