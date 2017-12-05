Tracking Db is used to strore Tracking information into data base.
This package use entity framework to connect on Db, this package today is compatible only with Sql Server.

You can confgiure Tracking Db on a startup class using AddSharpBatchTrackingDB extention method to cofigure DataBase connection string.

'''
 public void ConfigureServices(IServiceCollection services)
        {
            // Setup a bit more localization.
            services.AddTransient<ISharpBatchTracking, TrackingMemory>();

            //services.Configure<SkedulerSettings>(options => Configuration.GetSection("Skeduler").Bind(options));

            // Add framework services.
            services
                .AddSharpBatch()
                .AddSharpBatchTrackingDB(Configuration.GetConnectionString("DefaultConnection"));
                
            services.AddMvc();
                
        }

'''