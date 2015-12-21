ABR (Adaptive Bitrate) describes the logic to determine the best quality (video and audio) without stalling the playback.

Basically the adaption logic in dash.js v1.5 is handled by 4 rules (see ABRRulesCollection.js):

## Primary bandwidth based rules:

**ThroughputRule** uses recent past calculated throughput to predict the near future's throughput. We average the last X (3 is default) segments to smooth out some VBR and network variations. This rule is mostly for up switching.

**AbandonRequestsRule** is tracking the real time throughput of each segment download. If the estimated time of download gets significant higher than the segment duration, the algorithm abandons the download instantly and re-downloads the same segment at lower quality trying to prevent buffer underrun error. The new quality should be the best suited based on the real time (not averaged) throughput measurements prior. This rule is mostly for down switching.

## Secondary buffer based rules:

TODO

## Visual Overview:

https://docs.google.com/drawings/d/16_EztksKjiZSF0HdjR44soAs7x8QewwlqnABnqjhyk4/edit?usp=sharing