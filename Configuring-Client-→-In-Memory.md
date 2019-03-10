#### Client &#8594; In Memory
![archlessnode](FullArchitectureLessNode.svg)

In this scenario, the client consumes [business services](https://github.com/peasy/peasy-js/wiki/BusinessService) that are injected with [data proxies](https://github.com/peasy/peasy-js/wiki/Data-Proxy) that communicate with in-memory data stores.  

For example, to configure the react client to consume in-memory data proxies, open [businessLogic.js](https://github.com/peasy/peasy-js-samples/blob/master/client/react/src/businessLogic.js) and ensure ```configureInMemory``` is uncommented and ```configureHttp``` is commented:

```javascript
configureInMemory();
// configureHttp();
```

