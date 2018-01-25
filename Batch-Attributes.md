

## Batch
All the classes marked with Batch attribute will be identified as a Batch.

| Attribute | Description |
| --- | --- |
| Batch() |  |
| Batch(object value) | value is the name to use in the url thet identifies the Batch |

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
All the classes marked with NoBatch attribute will not be identified as a Batch

| Attribute | Description |
| --- | --- |
| NoBatchAttribute() | Excludes the class from discovery process of Batch |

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
All the methods marked with BatchAction will be used to modify the name of a Batch action to use on url.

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
All the methods marked with NoBatchAction will not be used as a Batch action

## BatchConfig
BatchConfig attribute is used to insert static configuration in a Batch configuration dictionary.

| Attribute | Description |
| --- | --- |
| BatchConfig(string name, object value) | defines statically the configuration item of a batch |

## BatchTimeOut
BatchTimeOut attribute is used to configure the max execution time for each action execution. If BatchTimeOut attribute is configured on the Batch, all the Batch methods inherit this configuration. If BatchTimeOut attribute is configured to Batch action only the action will have timeout.

If no BatchTimeOut is configured all action call will not have max execution time.

| Attribute | Description |
| --- | --- |
| BatchTimeOut(TimeSpan expireTo) | expireTo defines max execution time for each action execution |

## BatchException
BatchExceptionAttribute is a blank attribute, it is used to identify the attribute to call when an exception is thrown during method execution.

More detail on [this](Exception-Management) page

## ResponseToFile


## ResponseToTracking

## BatchContext
Batch context is used to identify Batch property to bind invokerContext data.

InvokerContext is a context used to manage all action invoking.

If you inherits from BaseBatch che BatchContext is already defined.

```C#
public class BaseBatch
{
    /// <summary>
    /// The <see cref="ContextInvoker"/> of current execution.
    /// </summary>
    [BatchContext()]
    public ContextInvoker BatchContext { get; set; }
}
```