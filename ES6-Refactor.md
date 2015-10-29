#####TODO
* Convert Protection events over.

#####Known Bugs
* EventBus.trigger calls the listener of the old BufferController, the one that was already reset. A listener for a new BufferController is not called.
* Can not start a live stream after vod stream or second live stream but vod to vod is fine.
* Issue with changing tracks for fragmented text tracks.
* eme.html can not be run due to reference to MediaPlayer.dependencies..etc. 
* Multiperiod seeking seems to have issues.

#####Challenges, Changes, and Considerations
* Dependency Management. 
* Extensible code where needed. Class Extends Es6? 
* need to convert all EventBus.dispatchEvents over?
* How do we want to handle externally exposed event references.  Events.js,  Think about Protection and MediaPlayer...How do we reference them externally. Issue in eme-main.js good example. Avoiding duplication and fragmented event name locations would be ideal. 

#####Build/Unit Tests