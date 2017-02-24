#### Client &#8594; Web API &#8594; In Memory
![archlessmongo](https://www.dropbox.com/s/l7wl0698mrba4kx/FullArchitectureLessMongo.svg?dl=0&raw=1)

In this scenario, the client consumes [business services](https://github.com/peasy/peasy-js/wiki/BusinessService) that are injected with [data proxies](https://github.com/peasy/peasy-js/wiki/Data-Proxy) that use HTTP to communicate with the Web API application.  In turn, the Web API application uses business services that are injected with data proxies that communicate with in-memory data stores.

To configure the client to consume http data proxies that communicate with the Web API, open [peasy-js-samples/client/businessLogic.js](https://github.com/peasy/peasy-js-samples/blob/master/client/businessLogic.js) and follow these steps:

1.) Locate and *comment* the following line: 
```javascript 
// configureInMemory();
```

2.) Locate and *uncomment* the following line:
```javascript
configureHttp();
```

To configure the server to consume in-memory data proxies, open [```server/wireUpRoutes.js```](https://github.com/peasy/peasy-js-samples/blob/master/server/wireUpRoutes.js) and follow these steps:

1.) Locate and *uncomment* the following line: 
```javascript 
var proxyFactory = require('./data_proxies/in-memory/inMemoryDataProxyFactory');
```

2.) Locate and *comment* the following line:
```javascript
// var proxyFactory = require('./data_proxies/mongo/mongoDataProxyFactory');
```

3.) Restart the application to ensure that the new proxies are consumed.