SharpBatch is a library developped on Netstandard2.0, you can configure the SharpBatch middleware using extention AddSharpBatch and UseSharpBatch in a startup class 

```C#
public void ConfigureServices(IServiceCollection services)
{
        // Add framework services.
        services.AddSharpBatch();
        services.AddMvc();
}

public void Configure(IApplicationBuilder app, ILoggerFactory loggerFactory)
{
        loggerFactory.AddConsole(Configuration.GetSection("Logging"));
        loggerFactory.AddDebug();

        app.UseSharpBatch();
}
```

the middleware create a routing system for all the Batch of the application and linked library.
The template url is : 

http[s]://ServerName:ServerPort/Batch/[Command][/BatchName/BatchActionName]

the [command] is the command who SharpBatch will do execute, it could be countain

*  Exec
*  Status

Command details are explained on [this](Send-Command-ToBatch) page