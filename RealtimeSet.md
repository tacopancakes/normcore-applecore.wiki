[Model Types](https://github.com/tacopancakes/normcore-applecore/wiki/Model-types)\
This below will not work as gameObject is not a primitive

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

This will also not work, it compiles to a getter only
```
[RealtimeProperty(1,true)]
private CustomModel _modelItem;
```