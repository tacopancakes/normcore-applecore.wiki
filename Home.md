# Uzt!!
## Basic template code for Normcore v2

* [[Bool + SetActive|Bool]]
* [[Snippits|Snippits]]
* external: [Dictionary](https://gist.github.com/d12/f577bb50b0fdeeb17084819c78fe5c43)
* external: [Binder plugin](https://github.com/chetu3319/Normcore-ParameterBinder)
* Main note and practice. when building out a more heady Component that has a lot of logic, you might as well just begin with all data that is gonna be synced or rather that holds state, into a simple class or struct.

Reasoning, for two, you don't have to go scrambling to find what might be data needed to sync. Two to de larger resync's for clients joining you have to retain a local copy of data AND the model anyway.

more on this double sync. In practice for say this video player sync. You have to retain a local var and the launching starts with this var(s) ..... Need to reword this after some tests


# Meta stuff:
when needing to delete a property from Model comment out the Realtime attribute property [RealtimeProperty .... adn press Compile again. This should save from break errors. You'll still get previous sync file errors but thats easy to fix.

otherwise your get an endless cycle of tryign to fix errors

***

Dont try adding AddComponent() anything like Ridgid body at runtime, normcore does nto like this


***
what are the differences for argument 2 of [RealtimeProperty(1,true)], Reliable/true Unriliable/false

Setting each model each Update()...

it doesn't matter if you do this, Normcore checks every 20th of a second for changes and sends them out if you change the same property 100 times in one frame, only the value when that NetworkFrame rolls around is serialized and sent out

if packets get through there's no difference if packets are dropped reliable messages being resent will cause delays for future reliable messages as they have to be delivered in order

***

Any folks have some advice on syncing video playback with Normcore? Currently using AVPro and have the playback working, but constant starting and stopping creates drift between clients. Probably because i'm just modeling a bool as to whether the video is playing or not. Would love any input! Max — 03/24/2020

use Realtime.room.time to sync things up Max — 03/25/2020

we have a boombox in our internal app, and when you hit play, we update a play bool and a startTime property on a custom model with _realtime.room.time + 0.05 (50ms from now). When everyone sees the change event, they start playing and can calculate where the playback head should be by doing double elapsedPlaybackTime = _realtime.room.time - _model.startTime that time stamp has everyone's ping accounted for and should be perfectly in sync between all clients +/- 5ms



```csharp
using System;

[RealtimeModel]
public class PlaybackModel {
[RealtimeProperty(1, true, true)] private byte[] _startTimeBytes = new byte[8];

public double startTime {
    get {
        return BitConverter.ToDouble(startTimeBytes, 0);
    }
    set {
        startTimeBytes = BitConverter.GetBytes(value);
    }
}
```
