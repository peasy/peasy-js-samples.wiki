#### Client &#8594; Web API &#8594; MongoDB
![architecture](https://www.dropbox.com/s/lor4dm0o3kdanf5/FullArchitecture.svg?dl=0&raw=1)

In this scenario, the ASP.NET MVC client consumes [business services](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) that are injected with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) that use HTTP (via HttpClient) to communicate with the Web API application.  In turn, the Web API application uses business services that are injected with data proxies that use Entity Framework 6.0 to communicate with a SQL Server database.

The MVC project uses dynamic dependency injection to create business services and data proxies that will be injected into the MVC controllers.  To configure the MVC project to consume Entity Framework data proxies, open the [DependencyInjection.config](https://github.com/peasy/Samples/blob/master/Orders.com.Web.MVC/DependencyInjection.config) file.

Notice that there are three configuration sections for data proxies; Entity Framework, HTTP, and In-Memory, respectively.  Ensure that the ```HTTP Data Proxies``` section is uncommented and the others are commented out.

Also notice that there are two configuration sections for business services; MVC and Web API, respectively.  Ensure that the ```Business Services - Web API``` section is uncommented and the ```Business Services - MVC``` section is commented out.

An important thing to note is that the ```Business Services - Web API``` section in the configuration file uses two business services that can be referred to as client service proxy classes.  Let's take a look at the config section:

![MVC-Config](https://www.dropbox.com/s/bwdslmakb9uic6j/MVC-DI-Config.png?dl=0&raw=1)

The classes highlighted in red represent client service proxy classes.  These classes inherit from other [service](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) classes and override [command](https://github.com/peasy/Peasy.NET/wiki/Command) methods to bypass any command logic to simply marshal calls to the data proxy.  To learn more about the necessity of client service proxies, see [using client service proxies](https://github.com/peasy/Samples/wiki/Using-client-service-proxies).

The next step is to configure the Web API project.  The Web API project uses dynamic dependency injection to create business services and data proxies that will be injected into the API controllers.  To configure the Web API project to consume in-memory data proxies, open the [DependencyInjection.config](https://github.com/peasy/Samples/blob/master/Orders.com.Web.Api/DependencyInjection.config) file.

Notice that there are two configuration sections for data proxies; one for Entity Framework and one for In-Memory, respectively.  Simply ensure that the ```Entity Framework Data Proxies``` section is uncommented and the ```In Memory Data Proxies``` section is commented out.

Before running the application, be sure to [setup SQL Server](https://github.com/peasy/Samples#sql-server-setup) after changing the configuration.

To run the application, set the WPF and Web Api projects as the startup projects in the solution and run the application.



### Mongodb Configuration

The sample applications can be configured to interact with a mongodb database.  With mongodb installed and running, here are the steps to setup the application to interact with it:

1.) Navigate to [```server/wireUpRoutes.js```](https://github.com/peasy/peasy-js-samples/blob/master/server/wireUpRoutes.js) in the root of the application

2.) Locate and *comment* out the following line: 
```javascript 
var proxyFactory = require('./data_proxies/in-memory/inMemoryDataProxyFactory');
```

3.) Locate and *uncomment* the following line:
```javascript
var proxyFactory = require('./data_proxies/mongo/mongoDataProxyFactory');
```

Here is what you should have:

<img src="https://www.dropbox.com/s/wi7uskhfhnj23xc/Screen%20Shot%202016-08-18%20at%203.05.52%20PM.png?dl=0&raw=1" width=600 />

4.) Restart the application to ensure that the new proxies are consumed.

5.) Test the application according to [these](https://github.com/peasy/peasy-js-samples/blob/master/README.md#testing-out-the-application) steps or by completing the application walkthrough [tutorial](https://github.com/peasy/peasy-js-samples/wiki/Application-Walkthrough).