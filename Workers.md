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

## Values That Exist in workers
* [World]("https://github.com/RhubarbVR/RhubarbVR/wiki/World")
* [Input]("https://github.com/RhubarbVR/RhubarbVR/wiki/Input")
* [Logger]("https://github.com/RhubarbVR/RhubarbVR/wiki/Logger")
* [Engine]("https://github.com/RhubarbVR/RhubarbVR/wiki/Engine")
* DeltaSeconds - Is how long it took to render the last frame as a double is seconds
* IsLoading - is true is still deserializing or still initializing

## Add Sync Objects to your class
### Types of Sync Objects and their Type Requirements
***
Type Requirements
* A type Requirement is Asset Type
* V type Requirement is Value Type
* R type is a Reference type of IWorldObjects And Workers
* D type is a Delegate default is usually an Action
``` csharp
public class MySyncClass : Worker
{
    public AssetRef<A> assetRef;
    public Sync<V> sync;
    public SyncAbstractObjList<R> syncAbstractObjList;
    public SyncAssetRefList<A> syncAssetRefList;
    public SyncDelegate<D> syncDelegate;
    public SyncObjList<R> syncObjList;
    public SyncPlayback syncPlayback;
    public SyncRef<R> syncRef;
    public SyncRefList<R> syncRefList;
    public SyncValueList<V> syncValueList;
}
```
### Attributes for SyncTypes
``` csharp
public class MySyncClass : Worker
{
    [NoSave] // Dont save this value but still sync it
    [NoShow] // Dont show up in property panels
    [NoSync] // Dont Sync with other users but still save it
    [MultiLineSync] // Show up in property panels as multiline
    public Sync<bool> myValue;
}
```

### How To use Sync Objects
So all Sync Objects that need to be initialized witch can change based on what type you want to be initialized.

#### Example of AssetRef type
``` csharp
public class MySyncClass : Worker
{
    //This is so you can reference things like textures
    //This is very similar to Synced Because it inherits it
    public AssetRef<RTexture2D> myValue;
    public override void BuildSyncObjs(bool newRefIds)
    {
        base.BuildSyncObjs(newRefIds);
        //You Initializ it like this 
        myValue = new AssetRef<RTexture2D>(this, newRefIds);
        //Bind when the target asset provider changes
        myValue.Changed += MyValue_Changed;
        //Bind when the asset is loaded
        myValue.LoadChange += MyValue_LoadChange;

    }

    // Called when the asset is loaded
    private void MyValue_LoadChange(RTexture2D obj)
    {
        //Can be called before done loading object
        //you can read the asset like this
        var theAsset = myValue.Asset;
        if (theAsset is not null)
        {
            //Check if the asset is null because it could be
        }
        //you can also read where the asset is coming from
        var from = myValue.Target;
        if (from is not null)
        {
            //Could be null because the asset provider has not been set
        }

        //In a another class or on attach you can set the target asset provider like this
        var theAssetProviderIwant = World.RootEntity.GetFirstComponent<Textue2DFromUrl>();
        myValue.Target = theAssetProviderIwant;

    }
    // Called when the target asset provider changes
    private void MyValue_Changed(IChangeable obj)
    {
        //Can be called before done loading object
    }
    ...
}
```
#### Example of the Standard Sync type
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
        myValue = new Sync<bool>(this, newRefIds, true);
        //or you can also do this
        myValue = new Sync<bool>(this, newRefIds)
        {
            Value = true
        };
        //it is up to personal preference on how you do it

        //bind when the value has been changed
        myValue.Changed += MyValue_Changed;
    }

    private void MyValue_Changed(IChangeable obj)
    {
        //Can be called before done loading object
    }
    ...
}
```

#### Initializing the SyncAbstractObjList type
``` csharp
public class MySyncClass : Worker
{
    //this is you you can create a list of networked objects but not have to bind it to one type
    //for example this list can contain any worker type
    public SyncAbstractObjList<IWorldObject> myValue;
    public override void BuildSyncObjs(bool newRefIds)
    {
        base.BuildSyncObjs(newRefIds);
        //You Initializ it like this 
        myValue = new SyncAbstractObjList<IWorldObject>(this, newRefIds);
    }
    ...
}
```
#### Initializing the SyncRef type
``` csharp
public class MySyncClass : Worker
{
    //It can be your class or any other IWorldObject that you want to get synced references to. An example is an Entity or You can do IWorldObject and reference AnyThing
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


