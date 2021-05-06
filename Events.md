## Events

Sooooooo found out that events from like
```            
currentModel.jsonloadDidChange += JsonloadDidChange;
```
The function will process ONLY simple property assignments like localvar = model.prop

anything complicated like casting : localState = (StateEnum)int. Or other custom functions just silently do NOTHING.
Try catch does not report anything. Its not a delayed model, it never assigns and print statements never print.
This is true for both sender and receiver.

So in this case was trying to pass a JSON string to process and call a Function.
Prunning all of that down to just the above State int cast proved this.

So in this case the next strategy was to store the json string and process it in the next Update() frame for the receiving clients.

```csharp

        if (_RealtimeView.isOwnedLocallyInHierarchy == false) {
            if (!string.IsNullOrEmpty(_DataX.jsonPayloadTemp)) {
                print("--------- working with jsonPayloadTemp ------- ");
                DataXToNormPayload payloadCache = JsonUtility.FromJson<DataXToNormPayload>(_DataX.jsonPayloadTemp);
                _DataX.requestedTrack = GetVideoTrack(payloadCache.requestedTrackFileName);
                _DataX.currentState = (DataX.State)payloadCache.currentState;
                _DataX.jsonPayloadTemp = null;
            }
        }
```