

## Batch
All the class marked with Batch attribute will be use as a Batch.

| Attribute | Description |
| --- | --- |
| Batch() |  |
| Batch(object value) | value is the name to use on url to call marked Batch |

Simple batch definition:

```C#
[Batch()]
public class AttributeTest
{
    public string go()
    {
        return "Started";
    }
}
```

url mapped : http://localhost:5000/Batch/Exec/AttributeTest/go

Batch name definition:

```C#
[Batch("MyBatch")]
public class AttributeTest
{
    public string go()
    {
        return "Started";
    }
}
```

url mapped : http://localhost:5000/Batch/Exec/MyBatch/go

## NoBatch
All the class marked with NoBAtch attribute will not be use as a Batch

| Attribute | Description |
| --- | --- |
| NoBatchAttribute() | Exclude the class from discovery process of Batch |

```C#
[NoBatch()]
public class NoBatchTest
{
    public string go()
    {
        return "Started";
    }
}
```

## BatchAction
All the method marked with BatchAction will be use to modify the name of a Batch action to use on url.

| Attribute | Description |
| --- | --- |
| BatchAction(string actionName) | actionName the name to use when call Batch action |

Batch action definition
```C#
[Batch()]
public class AttributeTest
{
    [BatchAction("Start")]
    public string go()
    {
        return "Started";
    }
}
```

url mapped : http://localhost:5000/Batch/Exec/AttributeTest/Start

## NoBatchAction
All the method marked with NoBatchAction will not be use as a Batch action

## BatchConfig
BatchConfig attribute is used to insert static configuration in a Configuration dictionary.

| Attribute | Description |
| --- | --- |
| BatchConfig(string name, object value) | define staticaly configuration item of a batch,  |

## BatchTimeOut


## Exception

## ResponseToFile

## ResponseToTracking

## BatchContext