Welcome to the SharpBatch wiki!

SharpBatch is a framework who help you to create and manage batch process.
SharpBatch is a collectioin of package developped on Netstandard2.0, each package is a module.

## Define Batch
SharpBatch identify a clas as a batch on 3 mode
1. Using POCO : Class name who end with Batch is manage as a Batch class

```
public class Class1Batch
{
    public string Class1Method1()
    {
        return "Class1Method1";
    }

    private string Class1Method2()
    {
        return "Class1Method2";
    }

    public int Class1Method3(string parameter1)
    {
        return 13;
    }

}
```
2. Using Batch attribute : Class decorated with [Batch] attribute is managed as a Batch class

```
[Batch()]
public class AttributeTest
{
    [BatchAction()]
    public string go()
    {
        return "Started";
    }
}
```

3. Deriving from a Batch class : Class who derive from a Batch is managed as a Batch class

```
public class Class2Batch : Class1Batch
{
    public string Class2Method1()
    {
        return "Class2Method1";
    }

    private string Class2Method2()
    {
        return "Class2Method2";
    }

    public int Class2Method3(string parameter1)
    {
        return 213;
    }

}
```
## Configuring SharpBatch in a Project
SharpBatch is a library developped on Netstandard2.0, you can configure the middleware using method AddSharpBatch and UseSharpBatch in a startup class 

```
public void ConfigureServices(IServiceCollection services)
{
        // Add framework services.
        services.AddSharpBatch();
        services.AddMvc();
}

public void Configure(IApplicationBuilder app, 
                      IHostingEnvironment env, 
                      ILoggerFactory loggerFactory)
{
        loggerFactory.AddConsole(Configuration.GetSection("Logging"));
        loggerFactory.AddDebug();
        
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
            app.UseBrowserLink();
        }
        else
        {
            app.UseExceptionHandler("/Home/Error");
        }
        
        app.UseStaticFiles();
        
        app.UseSharpBatch();
        
        app.UseMvc(routes =>
        {
            routes.MapRoute(
                name: "default",
                template: "{controller=Home}/{action=Index}/{id?}");
        });
}
```

the middleware create a routing system for all the batch of the application and linked library.
The template url is : http[s]://ServerName:ServerPort/Batch/[Command][/BatchName/BatchActionName]

the [command] is the command who SharpBatch will do execute, it could be countain

*  Exec
*  Status

Exec command start Batch action identified by url.
Status command response the execution batch status, this is useful for Action marked async.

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

