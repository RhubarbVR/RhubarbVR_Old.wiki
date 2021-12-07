# Workers
Workers are the base class for creating synchronized objects.

## Creating Your first Worker
``` csharp
public class MySyncClass : Worker
{
    public MySyncClass(IWorldObject _parent, bool newRefIds = true) : base(_parent.World, _parent, newRefIds, true)
    {
        //This is so you can use them as a sync value in other classes
    }
    public MySyncClass()
    {
        //So it can be initialized by an abstract sync list and other sync types
    }
}
```
## Add Sync Objects to your class


* A type Requirement is Asset Type
* V type Requirement is Value Type
* R type is a Reference type of IWorldObjects And Workers
* D type is a Delegate default is usually an Action

***
* [AssetRef(A)]("")
* [Sync(V)]("")
* [SyncAbstractObjList(R)]("")
* [SyncAssetRefList(A)]("")
* [SyncDelegate(D)]("")
* [SyncObjList(R)]("")
* [SyncPlayback]("")
* [SyncRef(R)]("")
* [SyncRefList(R)]("")
* [SyncUserList]("")
* [SyncValueList(V)]("")

### How To use Sync Objects

