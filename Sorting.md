its something about the syncing timing of 
VerticeLayerAdded
and assiging model.verticesLayerStripList

its either getting data several frames later and prints VerticeLayerAdded already had points
or its not syncing correct points

could try to also store the origin points and keep rebuilding 
and check length but whats the idea of syncing data then?



see modelWillWrite 
https://discord.com/channels/393839515074297858/393841065825927168/670305277546856470

What's the best way for me to know when a component has synced itself with the datastore and I'm safe to start updating its fields?
Max — 04/16/2021
OnRealtimeModelReplaced provides you with a model that's wired up for prefabs
for RealtimeView instances in the scene, once Realtime.connected is true, or the didConnectToRoom event has fired, you're good to go


if OnRealtimeModelReplaced is called /after/ didConnectToRoom it means two clients joined at the exact same time and tried to create the initial model for a view in the scene
if it's called right before, that's persistent state on the server replacing any state you had set before you were connected to the room
in either case copying over data from previousModel to currentModel is no different than just replacing the state on this view every time someone connects with fresh state
but I have a feeling that's not what you want because it will just reset whenever someone joins the room

https://discord.com/channels/393839515074297858/393841065825927168/832651596537659412
RealtimeView doesn't support being turned on/off
sync becomes undefined at that point



def not making framerate will mess with our jitterbuffer analytics
and we can only send out audio in Update() so if you have bad application performance, voice chat will also fail to send consistently which will increase the buffer size on the receiving end



make sure you're making framerate as that can influence jitter buffer statistics, but I'd probably start by looking at each place that you update a model's value
and log it
anything you're updating every frame, make sure it's an unreliable property
the most common thing I see are applications where someone makes a float or color a reliable property and then updates it every frame
and once a packet drops, the changes start queueing up as it has to resend the one that dropped




so our network connections are designed for realtime data, so they're always sending a small packet back/forth with connection stats
even if data is only flowing in one direction, we still need to send ACK packets the other direction for any reliable messages
to save on overall bandwidth, we combine all of the connection stats / ack messages into a generic packet header and we send packets out at regular intervals, regardless of whether there are messages to send
if there's absolutely no messages in the queue for awhile, we slow the rate down
but holding that connection open requires sending packets as UDP has no concept of a "connection" it's just a type of packet you can send and you hope it gets to where its going
however, with something TCP-based like websockets or firebase, you can do a keep-alive connection that's much simpler
maybe it sends a ping packet every five seconds or so, but the rest of the connection details (flow control, etc) are handled by the tcp protocol itself
the last detail is that all data in Normcore is N*N. So every time you send a datastore update, it has to send to everyone else in the room. If you've got 1000 clients that are idling and don't care about the data in your datastore, then every time someone posts an update, it gets replicated 999 times
which means each message is 1000x as expensive
and so small messages equate to very large ones
however, with a custom websocket server, you can be smart about who you forward messages to / who needs to see them
you could solve by only connecting to your initial room when you need to hand off information, but I'd still argue there are betters tools for that job



I imagine it was just the delta update format that caused the server to complain
in theory we should support that, and I forget the exact reason we don't but when we did the RealtimeModel baseclass refactor the client can't do delta updates for it properly
the server technically already supports it (I think in V1 it even worked), but when we did the RealtimeModel baseclass the client can't serialize it properly, but iirc when we dug into it we realized we should really fix part of the serialization protocol rather than hack RealtimeModel to handle that special case
honestly I need to figure out a way we can prioritize less shiny features. At the moment a lot of our development calendar is driven by enterprise clients who pay for a feature they need.
and so we get the ability to add some really cool stuff, but smaller quality of life stuff gets left behind





Okay cool, I was pretty close.

I'm using a generic message queue sorta thing I baked up a while back, where I just increment an int with an accompanying string. I then store that in a local per-client queue for processing later.

if I were to increment this twice per frame, would each update get saved, or would the latter value overwrite the initial?

eg:
model.myBool = true;
model.myBool = false;


do other clients see the bool flip or does it collapse that down into a single update?

or does that depend on the Reliable property?
Max — 10/23/2020
it would only get sent out in a single update
so we expect apps to update properties every render frame, but in general we only send updates every network frame (~20 hz)
I think you'd want to use a collection as a queue, add models to a RealtimeSet

 child model 



 I am having an issue with normcore networking... If I shoot multiple times really fast then normcore doesn't sync all of those events... forexample if I sent shoot 5 times (reliable property) normcore only sends back 2 or 3 events
Harris Saleem — 09/05/2020
any idea how to resolve this?
Max — 09/05/2020
so the datastore is only synchronized at 20hz, so any updates to models that occur between a datastore frame get merged together
if you’re firing rapidly, you might need to use a RealtimeSet where you add a model for each event, and then remove it later
that said, on the receiving end, you’ll get a few events in a row in the same frame as they’ll still be grouped together
Harris Saleem — 09/05/2020
thanks Max, I found documentation of realtimeSet, realTimeDictionary and realTimeArray on normcore website but is there an example of how to use these and which one of these to use?

if you're on V2, there's a dedicated callback now
check out the RealtimeCallback attribute. You apply it to a method on your model definition and it will be called at the end of Read() with a list of what properties have changed



you can create and manage models manually and sidestep RealtimeView / RealtimeComponents entirely
when you call Connect() you can pass a roomModel which is stored in the room
and is just a regular RealtimeModel
and then all of your state can exist within that model
and Realtime just has a roomModel that has a RealtimeSet<> of RealtimeViewModels for prefabs and a StringKeyDictionary<> for the scene view models stored under each scene view's UUID
but you can have your own model that co-exists with the Realtime one no problem




 — 07/30/2019
just out of curiousity -
theoretically - is there a way for to prevent normal from loading the datastore entirely - just derserialize it myself and then eg. do loading / rendering for example in a custom plugin without gameobjects
also whats the limit on the realtimearray ?
i might have to sync a position for each rendered thing if i decouple the rendering from the gameobject to be able to sync it.

is it too much data when theres eg. 900 entrys in the array - and people constantly add and change data in there?
Max — 07/30/2019
@atomtwist yeah definitely. When you call Connect you can specify a custom root model for the room
Through that you can do your own instantiation based on whatever you store in there
Normcore's implementation just has a RealtimeSet<> for all prefabs and a model that represents the RealtimeView and that holds the models for the components on the prefab
so you can just make a custom room model, and use RealtimeSet<> to keep track of what objects are in your scene and then you can do instantiation manually yourself




Is ModelAdded on RealtimeArray guaranteed to fire in the order that elements are added?
I know the array itself is guaranteed order, but im curious about the modelAdded callback
Max — 12/10/2019
it's not guaranteed unfortunately
in practice, it usually is though
but there are edge cases where multiple clients can push things onto the stack
I guess for a single client it would be, but that would be for the array only I think
RealtimeSet and RealtimeDictionary will definitely not be guaranteed



yeah
so we have a special model called MetaModel, and it's added as a child of your model
and it's serialized and sent along to the server with your model, and the server knows how to read ownership and lifetime flags from it to apply to your model
we utilize this in our custom RealtimeViewModel to do this for RealtimeViews. that example might be a little crazy. happy to answer any questions you have about it here.
bacon — 01/17/2020
going to see if I can get by without this first lol
other question is: how can I remove an element from a realtime array?
Max — 01/17/2020
you can't unfortunately. I'd recommend using either RealtimeDictionary or RealtimeSet for that
bacon — 01/19/2020
@Max if I have a model that has a realtimearray of other models, does normcore ensure that that will sync on the network, or will it create a "new" array of models for any given client?
im having issues where the realtime array (in the model) of models is getting initied when I start a new client
Max — 01/19/2020
it ensures they’ll be in sync
check out the brush stroke guide. we use it to sync brush strokes there



sounds like you could use RealtimeSet<RealtimeSet<string>>
err
RealtimeSet<RealtimeSet<StringModel>>

so the datastore is only synchronized at 20hz, so any updates to models that occur between a datastore frame get merged together
if you’re firing rapidly, you might need to use a RealtimeSet where you add a model for each event, and then remove it later
that said, on the receiving end, you’ll get a few events in a row in the same frame as they’ll still be grouped together



it would only get sent out in a single update
so we expect apps to update properties every render frame, but in general we only send updates every network frame (~20 hz)
I think you'd want to use a collection as a queue, add models to a RealtimeSet




https://discord.com/channels/393839515074297858/393841065825927168/769606882654027806
kit [absurd:joy] — 10/24/2020
In my quest to send an arbitrary number of strings to an arbitrary number of users in a single networking tick, I think I'm gravitating towards Realtime.Instantiate(messagePrefab) and configure a recipient/message properties on that. using Normals/Unitys Instantiate is a bit heavy handed for transmitting a single string; but it's the only way I can work around there not being a serializable List of any kind.

All the tricks I have up my sleeve (incrementing a counter and locally storing a List on each client) works great as long as there is no more than 1 message per tick. But as soon as I have to send multiple per tick, only the last one survives.

Is there some way I can generate a model and store/transmit it without using Instantiate, so that I can use RealtimeSet.Add ? Then I could easily swap in a RealtimeDictionary and index off of user number.

I have this gut feeling I'm misunderstanding a core principle somewhere and I'm inches from having an ah-ha moment, heh.
Max — 10/24/2020
yeah fwiw, this is an area that definitely has a gap in our datastore design I think
but using Instantiate is no different than RealtimeSet.add
RealtimeSet with a timestamp or index on the model in the set is probably what I would do
honestly I really just need to make Remove on RealtimeArray. under the hood the collection uses indices as model IDs, but I should really assign something else
angelhodar — 10/25/2020
@Max I have a question related to server authority with normcore. I think the best way is to use am example. Lets say we have 2 players, and there is a trading system where the 2 players can put the items they want to trade in a widget. When they click the Trade button, then the items gets traded between players. In other works, is the server the one that executes the functionality that makes the trade possible, but how is that implemented with normcore?
In Unreal Engine, you can select which code is going to be executed server side or client side, so you can make sure that the server and only the server authorizes the trade action
I mean, how does the ownership comes into play here?
And related to the other comment, will normcore be supported in Unreal in the future?
Max — 10/25/2020
@angelhodar that's not something you would implement with Normcore if you need server authority. Let's say we could run that code on the normcore room server, you would still want to store the result of the trade in a system that you control, otherwise clients could just modify the storage you use to store the items that a player owns.
and if you're going to store it locally, you might as well just trust the clients when the trade occurs and not bother with running the logic on the server.
however if you need to run trade logic authoritatively on a server, the service that stores items in your users accounts is the one that should be managing the trade as it's more of an atomic operation than a realtime multiplayer one.
We've been talking to Unreal about a megagrant for about a year now. I'd love to make it happen, but no promises it will happen anytime soon. If we don't get a megagrant, I want to ensure we've really nailed multiplayer on Unity before I invest in development for another platform.
kit [absurd:joy] — 10/25/2020
As a general feature request, I'd really like a singular function that gets called once a model is created. I often have to jump through a few hoops to make sure that gets called on all machines properly. though i could be doing something wrong.

eg;
var myObj = Realtime.Instantiate("objPrefab");
myObj.model.myBool = true;


void OnModelUpdated(old, new) {
if (new != null) {
  Debug.Log(model.myBool); // <--
}
}


For remote machines, Debug.Log returns true as the model comes in with the instantiation.
however, on the instantiating machine, Debug.Log returns false -- because it fires on instantiate, before the myBool value is set. so it is still default.

So I end up having to call all my logic for "new model appeared!" in two places - on in the OnModelUpdated for remote players, and once in the instantiation call for local players.

Is there some way to pass arbitrary values into the Instantiate call so the model doesn't init with default values? or perhaps there is an "OnModelSentForTheFirstTime" or something? I know the concept of the model being "finalized" is kinda unknowable to the system. myObj.OkayImDoneSettingThisUp();
kit [absurd:joy] — 10/25/2020
For simple things I've been using the OnDidChange events for properties, but as I get more and more into complex models sometimes I don't ever update every property so they don't end up firing in all cases.
Max — 10/25/2020
@kit [absurd:joy] def a good idea. what would your ideal API look like?
if the root game object can have any number of child views and components, what do you think is the best way to pass in instantiation data?
I always felt like models are really just like your C# object instance variables in memory. They start with C# defaults, but you have to initialize them. Maybe the move is to add a “constructor” to your RealtimeComponents that configures the model values and you can call it after instantiation.
we do provide the model.isFreshModel property that you can use inside of OnRealtimeModelReplaced to determine if the model has real data or not yet


oh I see what you mean. By the time Realtime.Instantiate() gives you a game object, all models are initialized and in the datastore
you don't have to wait at all to touch them



there's no concept of polymorphism in our serialization system


rpc
Remote Procedure Calls





If you need multiple properties to sync together, is the recommended approach to make a child model, and then instantiate and assign a new instance of the model on the parent?
Joshua @ Numinous — 08/24/2020
AFAIK as long as your controller script changes the properties at the same time, they'll go out in the same packet. however IIRC you can't guarantee that they'll be applied in the same order, if they are currently it's not something you should rely on long-term
well...i suppose it depends on whether or not the properties are reliable vs unreliable
having them be a part of the same model with sequential IDs is an intuitive way to group them in terms of network transport, but i suppose maybe not from an OO design perspective
emrys90 — 08/24/2020
So if you need to wait for two properties to both be applied, how would you handle that?
Joshua @ Numinous — 08/24/2020
see here: https://discordapp.com/channels/393839515074297858/638799998976262166/701867645170876647
another, more sensitive possibility that has been discussed in the past is using your compiled model's Read(). if your properties are in the same model, by the end of Read, they'll be updated. however keep in mind you should probably remove the [RealtimeModel] decorator, so it doesn't get recompiled and overwritten
Max — 08/24/2020
if you're on V2, there's a dedicated callback now
check out the RealtimeCallback attribute. You apply it to a method on your model definition and it will be called at the end of Read() with a list of what properties have changed

