The project uses [NLog](http://nlog-project.org/) for server-side logging, and configured to write to the database by default. See `nlog.config` ([docs](https://github.com/nlog/nlog/wiki/Configuration-file)). The `LogDir` [app setting](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration) (see `appsettings.json`) controls where the internal logs will be stored.

`Services.LogEvent.cs` contains a number of event codes which are used to identify different events in the logs.

The project uses [JSNLog](http://jsnlog.com/) for client-side logging, and configuration options can be found in `Startup.cs`.