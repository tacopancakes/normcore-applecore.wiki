### Single model

```csharp

[RealtimeModel]
public class SingleItemModel
{   
    [RealtimeProperty(1,true)]
    private GameObject _item;

}

```

### Array List Model

```csharp

using Normal.Realtime;
using Normal.Realtime.Serialization;

...

[RealtimeModel]
public class ItemsBoxesModel
{   
    [RealtimeProperty(1,true)]
    private RealtimeSet<SingleItemModel> _currentItemBox;
    
}

```