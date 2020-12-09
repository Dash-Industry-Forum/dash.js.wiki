# Low Latency Streaming
One of the major challenges in OTT streaming is reducing the live streaming latency. This can be crucial for live events like sport games or for an optimal streamer-user interaction in eSports games. 

### Use case: On Par with Other Distribution Means
A live event is distributed over DASH as well over regular TV distribution. The event should play-out approximately at the same time on both devices in order to avoid different perceptions of the same service when received over different distribution means. The objective should be to get to a range of delay for the DASH based service that is equivalent to cable and IPTV services [1].

### Use case: Sports Bar
Sports bars are commonly in close proximity to each other and may all show the same live sporting event. Some bars may be using a provider which distributes the content using DVB-T or DVB-S services whilst others may be using DASH ABR. Viewers in a bar with a high latency will have their viewing spoiled as they will hear cheers for the goal before it occurs on their local screen. 

This creates a commercial incentive for the bar operator to switch to the provider with the lowest latency. The objective should be to get the latency range to not be perceptibly different to that of a DVB broadcast solution for those users who have a sufficient quality (high and consistent speed) connection [1]. 

### Use case: Professional streamer with interactive chat
Professional streamers interacting with a live audience on social media, often via a directly coupled chat function in the viewing app/environment. 
They can generate direct revenue in several ways including:
* In stream advertising
* Micropayments (for example Twitch “bits”)

A high degree of interactivity between the performer and the audience is required to enable engagement. Lower latencies increases the engagement and consequently the incentive for the audience members to reward the performer with likes, shares, subscribes, micropayments, etc.

Typical use cases include gamers, musicians and other performers where in some part the direction of the performance can be guided by the audience response [1].


### Use case: Sports betting

A provider wants to offer a live stream that will be used for wagering within an event. 
The content must be delivered with low latency and more importantly within a well-defined sync across endpoints so customers trust the game is fair. There are in some cases legal considerations, for example the content cannot be shown if it is more than X seconds behind live.

Visual and aural quality are secondary in priority in these scenarios to sync and latency.
The lower the latency the more opportunities for “in play betting” within the game/event. This in turn increases revenue potential from a game/event [1].

## CMAF low latency streaming 

The Common Media Application Format introduces the concept of "chunks". A CMAF chunk has multiple "moof" and "mdat" boxes, allowing the client to access the media data before the segment is completely finished. The benefits of the chunked mode become more obvious when looking at a concrete example:

<img src="https://websites.fraunhofer.de/video-dev/wp-content/uploads/2019/12/latency-segments-2-1536x1196.png" height="400" />

So let’s assume we have 8 second segments and we are currently 3 seconds into segment number four. For classic media segments, this leaves us with two options:

* Option 1: since segment four is not completed, we start with segment three. That way, we end up 11 seconds behind the live edge – 8 seconds coming from segment three, and 3 seconds coming from segment four.
* Option 2: we wait for segment four to finish and immediately start downloading and playing it. We end up with 8 seconds of latency and a waiting time of 5 seconds.

With CMAF chunks, on the other hand, we are able to play segment four before it is completely available. In the example above, we have CMAF chunks with a 1 second duration, which leads to eight chunks per segment. Let’s assume that only the first chunk contains an IDR frame and therefore we always need to start the playback from the beginning of a segment. Being three seconds into segment four leaves us with 3 seconds of latency. That’s much better than what we achieved with classic segments. We can also fast decode the first chunks and play even closer to the live edge [2].

## CMAF low latency streaming with dash.js

dash.js supports CMAF low latency streaming since version 2.6.8. For that reason, multiple samples are available:

* [Basic example using Throughput and BOLA based ABR](http://reference.dashif.org/dash.js/nightly/samples/low-latency/index.html)
* [Example using the L2ALL ABR algorithm](http://reference.dashif.org/dash.js/nightly/samples/low-latency/l2all_index.html)
* [Example using the LoL+ ABR algorithm](http://reference.dashif.org/dash.js/nightly/samples/low-latency/lolp_index.html)

### dash.js configuration

The following Sections below will give a detailed explanation on L2ALL and LoL+. However, some parameters are valid for all low latency algorithms:

Parameter | Description 
--- | --- 
lowLatencyEnabled | Enable low latency mode
liveDelay | Lowering this value will lower latency but may decrease the player's ability to build a stable buffer. 
minDrift | Minimum latency deviation allowed before activating catch-up mechanism. 
maxDrift | Maximum latency deviation allowed before dash.js to do a seeking to live position
playbackRate | Maximum catch-up rate, as a percentage, for low latency live streams.
latencyThreshold | The maximum threshold for which live catch up is applied. For instance, if this value is set to 8 seconds, then live catchup is only applied if the current live latency is equal or below 8 seconds. The reason behind this parameter is to avoid an increase of the playback rate if the user seeks within the DVR window.

The corresponding API call looks the following:

````
player.updateSettings({
    streaming: {
         lowLatencyEnabled: true, 
         liveDelay: 4,
         liveCatchup: {
            minDrift: 0.02,
            maxDrift: 0
            playbackRate: 0.5,
            latencyThreshold: 60    
          }
    }
});
````

Please check the [API documentation](http://cdn.dashjs.org/latest/jsdoc/module-Settings.html) for additional information.

### dash.js requirements
In order to use dash.js in low latency mode the following requirements have to be fullfilled:

#### Client requirements
* The [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) must be supported on the client browser.
* The server must support [HTTP 1.1 Chunked transfer encoding](https://en.wikipedia.org/wiki/Chunked_transfer_encoding)

#### Server requirements
The content and the manifest must be conditioned to support CMAF low latency chunks

The manifest must contain two additional attributes
* @availabilityTimeComplete: specifies if all segments of all associated representations are complete at the adjusted availability start time. If the value is set to false, then it may be inferred by the client that the segment is available at its announced location prior to completion.
    * @availabilityTimeOffset (ATO): provides the time in how much earlier segments are available compared to their computed availability start time (AST).
 
The segments must contain multiple CMAF chunks. This will result in multiple "moof" and "mdat" boxes per segment. 

# ABR for low latency

## Problems

## ABR algorithms

### LoL+

#### dash.js configuration

### L2A

#### dash.js configuration

## Playback catchup

### dash.js configuration

## Throughput estimation

### dash.js configuration

# Test streams

# Test results

# Material

## Articles
* [Daniel Silhavy - dash.js – Low Latency Streaming with CMAF](https://websites.fraunhofer.de/video-dev/dash-js-low-latency-streaming-with-cmaf/)
* [Will Law - Using LL-HLS with byte-range addressing to achieve interoperability in low latency streaming](https://blogs.akamai.com/2020/11/using-ll-hls-with-byte-range-addressing-to-achieve-interoperability-in-low-latency-streaming.html)

## Videos
* [Will Law - Chunky Monkey](https://www.youtube.com/watch?v=BYRjZNUgzFc&list=PLkyaYNWEKcOfARqEht42i1P4kBemzEV2V&index=11)

# Bibliography
* [1] [DASH-IF - Report on Low-Latency Live Service with DASH]
(https://docs.google.com/document/d/1WW4b586znnn8gQ9wvd1uj_7iKzAW-Wf5QargrCtVGnQ)
* [2] [Daniel Silhavy - dash.js – Low Latency Streaming with CMAF ] (https://websites.fraunhofer.de/video-dev/dash-js-low-latency-streaming-with-cmaf/)
