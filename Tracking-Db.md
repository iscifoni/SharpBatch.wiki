Tracking Db is used to strore Tracking information into database.
This Tracking system use entity framework to connect on database, it is compatible today only with Sql Server.

You can confgiure Tracking Db on a startup class using AddSharpBatchTrackingDB extention method, it require a parameter as  database connection string.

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
