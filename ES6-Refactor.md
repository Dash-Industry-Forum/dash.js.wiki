#####TODO
* Convert Protection events over.

#####Known Bugs
* Can not start a live stream after vod stream or second live stream but vod to vod is fine.

#####Challenges, Changes, and Considerations
* need to convert all EventBus.dispatchEvents over?
* How do we want to handle externally exposed event references.  Events.js,  Think about Protection and MediaPlayer...How do we reference them externally. Issue in eme-main.js good example. Avoiding duplication and fragmented event name locations would be ideal. 

#####Build/Unit Tests