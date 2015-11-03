#####TODO

#####Known Bugs
* Multiple DRM Session broken. Not getting reset properly? Looks like prtoectionModel is undefined when this happens even though it is getting created in setup.  
* Can not start a live stream after vod stream or second live stream but vod to vod is fine.
* Issue with changing tracks for fragmented text tracks.
* Multiperiod seeking seems to have issues.
* Persistent Keys in EME player does not work anymore but per Greg it should not and needs work.

#####Challenges, Changes, and Considerations
* Dependency Management. 
* Extensible code where needed. Class Extends Es6? 
* need to convert all EventBus.dispatchEvents over?
* How do we want to handle externally exposed event references.  Events.js,  Think about Protection and MediaPlayer...How do we reference them externally. Issue in eme-main.js good example. Avoiding duplication and fragmented event name locations would be ideal. 

#####Build/Unit Tests