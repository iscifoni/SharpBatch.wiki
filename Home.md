Welcome to the SharpBatch wiki!

SharpBatch is a framework who help you to create and manage batch process.
SharpBatch is a collectioin of package developped on Netstandard2.0, each package is a module.

## Configuring SharpBatch in a Project

## Serialization
On SharpBatch, developper can cofigure serialization system to use on response fase. Default configuration for serialization is Json, but can be cofigured other serialization system. You can choice between

*  SharpBatch.Serialization.Json
*  SharpBatch.Serialization.Xml
*  SharpBatch.Serialization.DataContract

## Tracking
SharpBatch have a tracking system, by default if not explain is used memory tracking, othervise you can use a Sql tracking system.
To use a Sql Tracking system you will configure it con startup class of application.
```
public void ConfigureServices(IServiceCollection services)
{
        services.AddSharpBatch()
                .AddSharpBatchTrackingDB(Configuration.GetConnectionString("DefaultConnection"));
        services.AddMvc();
}
```

