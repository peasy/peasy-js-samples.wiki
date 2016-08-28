The javascript ecosystem is one that never rests.  We often rely on flavor-of-the-month frameworks and utilities that quickly go out of style, or no longer provide us with the value that newer frameworks do.  

What's worse is that many of these frameworks often encourage us to couple our valuable business logic with framework specific actors.  For example, within the [angular 1](https://angularjs.org/) domain, it is encouraged to disperse business logic across controllers, services, and even directives.

This scenario can be seen with backend framework usage as well. Taking a backend framework like [sails](http://sailsjs.org/) for example, it is encouraged to disperse our business logic amongst controllers.  In addition, it is also typically encouraged to consume our data access logic via ORM/ODMs, such as [mongoose](http://mongoosejs.com/) directly within our business logic.  This practice not only litters our business logic with [cross-cutting](https://en.wikipedia.org/wiki/Cross-cutting_concern) concerns, but also makes it challenging to migrate our code to a new framework or adopt new data access technologies.

Further, testing can quickly grow complicated when there are too many actors present in a workflow and you find that you need a dizzying array of test stubs to consider.  Take a controller action in any framework for example.  In the controller action, you will most likely find business logic written directly in the action.  

That business logic may even directly consume a data access technology, logger, and other cross-cutting concerns.  This leads to code that becomes increasingly difficult to test as we are not only testing our controller action and business logic, but all of the other interspersed code that has little or nothing to do with our business logic.

#### So are you proposing that we don't use these frameworks?

On the contrary, I believe these frameworks offer tremendous benefit, both on the client and server.  What I am proposing is to abstract our business logic into composable units by creating code that is completely agnostic of its consumers.  By componentizing our business logic, we can easily test, swap out, rearrange, reuse, and consume bits within any application architecture using any client, server, and data access technologies and frameworks imaginable.

#### peasy-js can help.  

peasy-js is a middle-tier framework that makes it trivial to whimsically swap out UI, backend, and data access frameworks in your applications by creating your business logic in a composable, reusable, scalable, and testable manner. In other words, peasy-js offers guidance to abstract our business logic into composable units by creating code that is completely agnostic of its consumers.  

It promotes creating business logic that is completely decoupled from its consuming technologies and helps to ensure that separation of concerns [separation of concerns (SoC)](https://en.wikipedia.org/wiki/Separation_of_concerns) are adhered to.

#### peasy-js was designed to offer the following:

* Easy to use business and validation rules engine
* Reusability (decouples business and validation logic from consuming code and frameworks)
* Configurability
* Scalability
* Easy testability

peasy-js exposes four main actors.  Each actor is outlined below with a brief description and will be covered in more depth throughout the article.

1. **[Business Service](https://github.com/peasy/peasy-js/wiki/BusinessService)** - the actor responsible for exposing business functionality via commands.  These commands encapsulate CRUD functions and other business related functions.

2. **[Command](https://github.com/peasy/peasy-js/wiki/Command)** - the actor responsible for orchestrating the execution of initialization logic, validation and business rule execution, and command logic (data proxy invocations, workflow logic, etc.), respectively, via the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).

3. **[Rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules)** - the actor that is used to assert something.  A rule can be created to represent anything from a validation rule (field length or required), to a business rule (authorization, price validity, etc.).  Rules are consumed by commands and can be chained, configured to execute based on a previous rule's execution, etc.  Rules can also be configured to execute code based on the result of it's execution.

4. **[Data Proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy)** - the actor within the peasy-js framework responsible for data storage and retrieval, and serves as an  abstraction layer for data stores that encompass (but not limited to) the following:

  * Relational Databases - SQLite, MySQL, Oracle, SQL Server, etc.
  * Document (NoSQL) Databases - MongoDB, VelocityDB, etc.
  * Services - HTTP, SOAP, etc.
  * Cache Stores - Redis, Azure, etc.
  * Queues - RabbitMQ, MSMQ, etc.
  * File System
  * In-memory data stores for testing

Here is a sample of what it might look like to consume your business logic written with peasy-js:

```javascript
var dataProxy = new CustomerHttpDataProxy();
var service = new CustomerService(dataProxy);
var customer = { name:  "Frank Zappa" };
var command = service.insertCommand(customer);

command.execute(function(err, result) {
  if (result.success) {
    customer = result.value;
  } else {
    console.log(result.errors);
  }
});
```

Let's break this down.  First, a data proxy is instantiated.  Remember that a data proxy is our data access abstraction, and can represent a concrete implementation of file system access, database, queue, or HTTP communications.  This abstraction allows us to swap out data proxies based on desired system architectures and configurations.  The beauty of this approach is that our payloads are always subjected to the same business logic, regardless of the source or destination of our data.  This will become more obvious soon.

Next, a business service is instantiated and injected with the data proxy.  As stated earlier, the business service exposes functionality via command objects.  In this scenario, we want to insert a customer into our data store, so we invoke the ```insertCommand()``` function supplying it with the data that we would like inserted.  The result is a command instance that when executed, subjects the customer data to the business rule pipeline and returns an execution result.  

The execution result will contain a `result` value indicating a success or failure.  In the event of a failure, `result` will be *false*, and contain a populated array of one or more errors.  In the event of a success, `result` will be *true*, and contain the resulting value accessible via the `value` member.

From the top most level, business logic is exposed via business services.
Business services represent entities, and typically expose operations
against those entities via commands. Typically, these commands represent
CRUD operations, however, they can do much more than that based on your
needs. 

When invoking a command, the command typically receives data that is
subjected to the business rule pipeline.  If the rule execution is
successful, it marshalls the call to the proper method of the injected
data proxy.  If not, a result is returned containing a list of errors.
Pretty simple, no?

Let's turn our attention to a diagram of a potential architectural
configuration that consumes peasy-js while delving into the peasy-js
actors a bit further.

<img src="https://www.dropbox.com/s/z4wpzflxgf8wwf2/peasy-js.png?dl=0&raw=1" />

From left to right, we see that a client application consumes a framework
such as Angular, React, Backbone, etc., or perhaps a framework that was
implemented in house. Many consumers of frameworks such as these tend to
dispurse their business logic within the actors of these frameworks. 

For example, in an angular application, one might find business logic
littered throughout the codebase in angular services, controllers, or
directives, making it difficult to locate or reuse logic. Worse, because
the business logic is written adhering to the patterns of the framework,
if a team decides to migrate from one framework to another, it will most
likely be a difficult procedure.

To address these coupling issues, notice that we can simply move the
business logic implementation from the UI framework actor implementations
into its own componentized codebase, or middle-tier. This is a great
practice for many reasons as stated in the design goals, and peasy-js
makes it easy for you achieve them.

Next, notice that the middle-tier communicates with the web server.  This
might leave one scratching their head, especially if coming from an
angular background. However, this is how peasy-js allows you to achieve
reusable business logic that is agnostic of it's consumers as well as it's
data access functionality.  

To achieve this, peasy-js uses a concept or actor known as the [data
proxy]().  Simply put, the data proxy is an actor within the peasy-js
framework that contains methods for data interaction. A data proxy adheres
to an interface to ensure that proxies of different implemenations can be
swapped out to achieve architectures of scale.

For example, in the diagram you'll notice that the middle-tier consumed by
a SPA framework interacts with the web api hosted by Node.js via HTTP.
Further notice that the same business logic, also consumed by Node.js,
interacts directly with a data store.  How is this possible?

Because our data proxy implementations adhere to the same interface, we 
can inject them into our business services depending on how we want to
deploy our application.  In the diagram, the business services consume
data proxies that interact with HTTP services.  However, once a request is
handled by the web api, the same business services hosted by Node.js are
injected with data proxies that interact with a database, queue, cache,
file system, etc.

Let's take a look at sample data proxy implementations for a fictitious order entry system:

<CODE>


Now that we've created 2 sample data proxy implemenations, let's create a
business service that exposes an INSERT Command to consume them:

<CODE>

Let's consume our busiess service and inject it with an http
implementation.

Let's consume our business service and inject it with a mongo-db implementation


So you can see by simply swapping data proxies that you now have a truly reusable middle tier that is completely agnostic of any consuming code (client or server).


Looking at the diagram again, you can see that we have a client application 
that consumes our middle tier, however, we also have 3rd party consumers
of our api.  While we could certainly share our business logic with third
party consumers, it often doesn't make sense as they need to support
different work flows.

However, we still need to subject their requests to our business logic
hosted by our middle-tier. Because we can easily reuse our business logic,
we can subject all requests to it via our Node.js application. What's
better is that we reap the benefits of being able to reuse our code from
our own internal written client software that can prevent the needless
calls to our web api based on the same shared business logic.

Next, let's see business rules in action:

<CODE>

Wiring them up:

<CODE>

Seeing them in action:



