SharpBatch have a tracking system to track batch activity.

SharpBatch can use 2 Tracking system

* [Tracking Memory](Tracking-Memory)
* [Tracking DB](Tracking-Db)

If anyone is configured SharpBatch use default config as Tracking Memory .




 by default ,if not explain,  memory tracking is used, othervise you can use a Sql tracking system.
To use a Sql Tracking system you will configure it con startup class of application.
```
public void ConfigureServices(IServiceCollection services)
{
        services.AddSharpBatch()
                .AddSharpBatchTrackingDB(Configuration.GetConnectionString("DefaultConnection"));
        services.AddMvc();
}
```
