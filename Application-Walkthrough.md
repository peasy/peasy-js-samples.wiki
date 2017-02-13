**In order to successfully follow along with this tutorial, please be sure to read [running the application] (https://github.com/peasy/peasy-js-samples#running-the-application).**

This walkthrough covers consuming our fictitious order entry / inventory management web api by creating a customer, category, product, and placing an order on behalf of the new customer. Further, it covers submitting and shipping an order to see how it affects inventory.

Along the way, you will see the peasy-js [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) engine in action and how you can use concurrency techniques within your middle tier using [peasy-js](https://github.com/peasy/peasy-js).

This tutorial uses [Postman](https://www.getpostman.com/) to interact with the web api, however, you can choose to use whatever http communication tool that you are comfortable with.

#### Customers
To begin, let's query our current customers:

<img src="https://www.dropbox.com/s/pfbhe6g2jcssinf/Screen%20Shot%202016-08-18%20at%208.18.42%20PM.png?dl=0&raw=1"/>   

You should notice that one customer is returned with a status code of *200*.

Let's create a new customer who we will eventually place an order on behalf of:

<img src="https://www.dropbox.com/s/wi19y15nl6ygw68/Screen%20Shot%202016-08-18%20at%208.19.24%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json*.  Further, notice that the request resulted with a status code of *201*.  Make note of the customer id that was assigned.

#### Categories
Now let's query for existing categories:

<img src="https://www.dropbox.com/s/c9fpz6n15qqywmh/Screen%20Shot%202016-08-18%20at%208.19.44%20PM.png?dl=0&raw=1"/> 

You should notice that two categories are returned with a status code of *200*.


Let's create a new category:

<img src="https://www.dropbox.com/s/oq7ckrb4nbhqcg0/Screen%20Shot%202016-08-18%20at%208.20.19%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json*.  Further, notice that the request resulted with a status code of *201*.  Make note of the category id that was assigned.

#### Products
Now let's query for existing products:

<img src="https://www.dropbox.com/s/4l528dm5sgj2cz5/Screen%20Shot%202016-08-18%20at%208.20.51%20PM.png?dl=0&raw=1"/>

You should notice that two products are returned with a status code of *200*.
 
Let's create a new product and intentionally POST an empty request body:

<img src="https://www.dropbox.com/s/lqqe9xx3jvc1788/Screen%20Shot%202016-08-18%20at%209.06.49%20PM.png?dl=0&raw=1"/> 

Notice that the response code is 400 and that we receive an array of validation errors.  The validation rules responsible for the errors are wired up in the [CreateProductCommand](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/commands/createProductCommand.js) exposed via the [ProductService](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/services/productService.js).  

You can learn more about *business services* [here](https://github.com/peasy/peasy-js/wiki/BusinessService) and more about *commands* [here](https://github.com/peasy/peasy-js/wiki/Command).

Also notice that the returned error objects contain ```association``` and ```message``` values.  The association field is particularly helpful for UI consumption scenarios.

Now let's attempt to create a new product, supplying all of the required information:

<img src="https://www.dropbox.com/s/62oqkg6gyubilmy/Screen%20Shot%202016-08-18%20at%208.24.11%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json*.  Further, notice that the request resulted with a status code of *201*.  Make note of the product id that was assigned.

Finally, let's delete a product that is no longer needed:

<img src="https://www.dropbox.com/s/cwxfq4x790oyx1f/Screen%20Shot%202016-08-18%20at%208.50.10%20PM.png?dl=0&raw=1"/> 

Notice that a DELETE request was made and resulted with a status code of *204*.

#### Inventory Items
Now let's query for existing inventory items:

<img src="https://www.dropbox.com/s/nasr7wolmg0a3fe/Screen%20Shot%202016-08-18%20at%208.25.13%20PM.png?dl=0&raw=1"/> 

You should notice that two inventory items are returned with a status code of *200*.  

Make special note of the inventory item with the product id of *3*.  This inventory item was created on our behalf when we created the "Javascript: the good parts" product.  The logic for this can be viewed in the [CreateProductCommand](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/commands/createProductCommand.js).  

Also notice that there is no inventory item for product id *2*.  This is because the logic in the [DeleteProductCommand](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/commands/deleteProductCommand.js) removes the associated inventory item.

Both of these commands are exposed via the [ProductService](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/services/productService.js).

#### Orders
Now let's create a new order on behalf of our new customer:

<img src="https://www.dropbox.com/s/erh57336ah3vlc1/Screen%20Shot%202016-08-18%20at%208.27.29%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json*.  Further, notice that the request resulted with a status code of *201*.  Make note of the order id that was assigned.

Now let's add an order item specifying our new product ("Javascript: the good parts") to the order:

<img src="https://www.dropbox.com/s/qikhd9thbxheqjt/Screen%20Shot%202016-08-21%20at%205.02.10%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json*.  The [OrderItemService](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/services/orderItemService.js) has been wired up with [business rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) associated with the insert that ensure that the order item's amount == the product price * quantity as well as a price validation that matches the current product price in our data store.

Therefore, because we specified an *amount* of *15* and a *price* of *10*, we received a *400* status code along with two validation errors in our response payload.

Let's correct our mistakes and attempt to create the order item again:

<img src="https://www.dropbox.com/s/tjdurlrkuxmjnyu/Screen%20Shot%202016-08-18%20at%208.31.50%20PM.png?dl=0&raw=1"/> 

Notice that the request resulted with a status code of *201*.  Make note of the order item id that was assigned.

Now let's submit the order item, which indicates that it is ready to be shipped:

<img src="https://www.dropbox.com/s/3mxi2dvw6si6fkc/Screen%20Shot%202016-08-18%20at%208.33.23%20PM.png?dl=0&raw=1"/> 

Here a POST request was made with the content type set as *application/json*.  This may be confusing, as what we are really doing is transitioning the order item from a PENDING state to a SUBMITTED state.  This change-state operation is really more of an [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) invocation, which often conflicts with RESTFul design.  

While there are many ways to design around these types of design dilemmas, in this case it made the most sense to expose the submission action as a POST against an order item.  You can view the *SubmitCommand* exposed via the *OrderItemService* [here](https://github.com/peasy/peasy-js-samples/blob/master/business_logic/services/orderItemService.js). 

Now that we've posted the order item, let's go ahead and ship it:
<img src="https://www.dropbox.com/s/tja1xyzfl07nbp9/Screen%20Shot%202016-08-18%20at%208.34.54%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as application/json.  Further, notice that the request resulted with a status code of *201*.  However, this time the status is set to BACKORDERED.  This is because we never updated the inventory quantity for the "Javascript: the good parts" product.

Let's do that now:

<img src="https://www.dropbox.com/s/yxksysa27oezazt/Screen%20Shot%202016-08-18%20at%208.37.51%20PM.png?dl=0&raw=1"/> 

In this update, we set the inventory quantity of the "Javascript: the good parts" product to *10*.  Notice that a PUT request was made with the content type set as *application/json* and that the request responded with a status code of *200*.

Now that the inventory has been updated, let's attempt to ship the item again:

<img src="https://www.dropbox.com/s/74p7mgb6a9aejbp/Screen%20Shot%202016-08-18%20at%208.38.18%20PM.png?dl=0&raw=1"/> 

Notice that a POST request was made with the content type set as *application/json* responding with a status code of *201*.  In the response payload, notice that the status is now SHIPPED.

Now that the item has shipped, that should have reduced our inventory count for the "Javascript: the good parts" product to *8*, as the order item specified a *quantity* of *2*.

Let's verify this:

<img src="https://www.dropbox.com/s/ahflcf9q1vwfaqb/Screen%20Shot%202016-08-18%20at%208.38.42%20PM.png?dl=0&raw=1"/> 

You should notice that the inventory item is returned with a status code of *200*, and that the *quantityOnHand* amount is set to *8 (10 - 2)*.  Also take note of the *version* number, which was updated from *2* to *3*.

#### Concurrency and payload versioning

This application was developed with concurrency in mind, and follows the last-write-wins approach on a field-level.  That stated, this api allows updates to entities on the individual field-level for the majority of the entities.

Let's take a look by querying by product id:

<img src="https://www.dropbox.com/s/sirfcoyezkff02n/Screen%20Shot%202016-08-19%20at%201.31.37%20PM.png?dl=0&raw=1"/>

Now let's update the name field for the product:

<img src="https://www.dropbox.com/s/8vun1bixq4ckjt2/Screen%20Shot%202016-08-19%20at%201.32.40%20PM.png?dl=0&raw=1"/>

In this example, having specified only the *name* value results in only updating the name, leaving the other values in tact without clobbering them.

The single field update approach allows users to modify the same entity at the same time without clobbering each others changes by performing patch updates.  Arguably, full-entity replacement could have been implemented via PUT and single-field updates via PATCH, however, PUT was chosen in favor of simplicity for the sample application.

Sometimes a full-entity replacement is needed.  This is particularly true of inventory items in the application, as the only field that matters for updating purposes is the *quantityOnHand* field.  To prevent users and the application from mistakenly modifying the *quantityOnHand* field based on stale data, we introduce a version.  

This version is required to update inventory, and is used in the update statement.  The only way that the inventory can be updated is if the supplied version matches that found in the data store.  If the supplied version does not match that found in the data store, a concurrency exception is thrown, and the user/application is forced to refresh and recalculate the *quantityOnHand* value based on the current value in the data store.

Let's simulate this scenario:

<img src="https://www.dropbox.com/s/g2neuxhdkb5depm/Screen%20Shot%202016-08-20%20at%207.39.30%20AM.png?dl=0&raw=1"/> 

You should notice that the inventory item with a version number of *1* is returned with a status code of *200*.

Let's update the quantity for this item to *20*:

<img src="https://www.dropbox.com/s/g85xg2k2iqrk6mj/Screen%20Shot%202016-08-20%20at%207.47.46%20AM.png?dl=0&raw=1"/> 

Notice that a PUT request was made with the content type set as *application/json* and resulted with a status code of *200*.  Also notice that the *version* was incremented from *1* to *2*.

Without changing the version number, we'll now change the quantity to *13* and attempt to update the inventory item again:

<img src="https://www.dropbox.com/s/1ixnlg7gcm848x1/Screen%20Shot%202016-08-20%20at%207.48.40%20AM.png?dl=0&raw=1"/> 

Notice that a PUT request was made with the content type set as *application/json*.  However, this time we received a *409* status code and a concurrency error, stating that the item has been changed.

To remedy this situation, let's update the version number to *2* and try again:

<img src="https://www.dropbox.com/s/pxhxmjvljoe8441/Screen%20Shot%202016-08-20%20at%207.49.07%20AM.png?dl=0&raw=1"/>

Here, we were successfully able to update the inventory item.  Take notice of the *version* number that has been updated from *2* to *3*.

In a high volume order entry system, using a version to prevent concurrency errors is probably not very realistic as you might find that the inventory for a product might need to be changed many times per second on every minute of every hour.  In this case, you'd probably want to rely on a queue for concurrency or other common concurrent system design patterns.  

However, the version strategy was employed to serve as one example of many business problems handled in a middle-tier application layer consuming [peasy-js](https://github.com/peasy/peasy-js).