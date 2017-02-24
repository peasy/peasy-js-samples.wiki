#### ASP.NET MVC &#8594; In Memory
![MVC &#8594; In Memory](https://www.dropbox.com/s/l3q8y2obxhxy9ca/MVC%20%281%29.png?dl=0&raw=1)

Watch the configuration video [here](https://youtu.be/HGV1oPBlJfw).

In this scenario, the ASP.NET MVC client consumes [business services](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) that are injected with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) that communicate with in-memory data stores.  

The MVC project uses dynamic dependency injection to create business services and data proxies that will be injected into the MVC controllers.  To configure the MVC project to consume in-memory data proxies, open the [DependencyInjection.config](https://github.com/peasy/Samples/blob/master/Orders.com.Web.MVC/DependencyInjection.config) file.

Notice that there are three configuration sections for data proxies; Entity Framework, HTTP, and In-Memory, respectively.  Simply ensure that the ```In Memory Data Proxies``` section is uncommented and the others are commented out.

To run the application, ensure that the MVC project is set as the startup project.