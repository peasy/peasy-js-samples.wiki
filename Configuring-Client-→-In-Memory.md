#### Client &#8594; In Memory
![archlessnode](https://www.dropbox.com/s/ifzuwhse8thvn7p/FullArchitectureLessNode%20%281%29.svg?dl=01&raw=1)

In this scenario, the client consumes [business services](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) that are injected with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) that communicate with in-memory data stores.  

To configure the client to consume in-memory data proxies, open [peasy-js-samples/client/businessLogic.js](https://github.com/peasy/peasy-js-samples/blob/master/client/businessLogic.js) and ensure ```configureInMemory``` is uncommented and ```configureHttp``` is commented:

```javascript
configureInMemory();
// configureHttp();
```

