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
Type Requirements
* A type Requirement is Asset Type
* V type Requirement is Value Type
* R type is a Reference type of IWorldObjects And Workers
* D type is a Delegate default is usually an Action
***
Types Sync Objects and there Type Requirements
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
So all Sync Objects that need to be initialized witch can change based on what type you want to be initialized.
#### Initializing the Standard Sync type
``` csharp
public class MySyncClass : Worker
{
    public Sync<bool> myValue;
    public override void BuildSyncObjs(bool newRefIds)
    {
        base.BuildSyncObjs(newRefIds);
        //if you don't want a default value
        myValue = new Sync<bool>(this, newRefIds);
        //if you want a default value you can do this
        myValue = new Sync<bool>(this, newRefIds,true);
        //or you can also do this
        myValue = new Sync<bool>(this, newRefIds)
        {
           Value = true
        };
        //it is up to personal preference on how you do it
    }
    ...
}
```
#### Initializing the SyncRef type
``` csharp
public class MySyncClass : Worker
{
    //It can be your class or any other IWorldObject that you want to get synced references to. An example is Entity or You can do IWorldObject and reference AnyThing
    public SyncRef<MySyncClass> myValue;
    public override void BuildSyncObjs(bool newRefIds)
    {
        base.BuildSyncObjs(newRefIds);
        //You Initializ it like this 
        myValue = new SyncRef<MySyncClass>(this, newRefIds);
        //If you for exsamle for some reason want to default it to reference itself you would do this in the component creation override or after you add it to a list.
    }
    ...
}
```
#### Initializing the AssetRef type
``` csharp
public class MySyncClass : Worker
{
    //This is so you can reference things like textures
    //This is very similar to Synced Because it inherits it
    public AssetRef<Texture2D> myValue;
    public override void BuildSyncObjs(bool newRefIds)
    {
        base.BuildSyncObjs(newRefIds);
        //You Initializ it like this 
        myValue = new AssetRef<Texture2D>(this, newRefIds);
    }
    ...
}
```