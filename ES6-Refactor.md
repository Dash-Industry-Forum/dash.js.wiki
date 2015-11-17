#####TODO
Convert all objects to new DI 

#####Known Bugs
* External text tracks are not initializing properly. Fragmented is fine.  easy.
* Live dvr time is not returning at the moment. 
* Multiperiod seeking seems to have issues..
* Persistent Keys in EME player does not work anymore but per Greg it should not and needs work.

#####Challenges, Changes, and Considerations
* Dependency Management. 
* Extensible code where needed. Class Extends Es6? 

#####Build/Unit Tests 
* ASAP stand up current test in new environment and add to test coverage. 
* Grunt exorcise source map generation not currently working.  using cmd line script to do step until resolved. 
         
        browserify ./src/Dash.js --debug -t babelify | exorcist ./dist/dash.debug.js.map > ./dist/dash.debug.js
