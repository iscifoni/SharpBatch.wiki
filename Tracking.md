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
