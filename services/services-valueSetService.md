# baasicValueSetService

Baasic Value-Set Service provides an easy way to consume Baasic Value-Set REST routes. In order to obtain a needed routes `baasicValueSetService` uses `baasicValueSetRouteService`.



* * *

### baasicValueSetService.routeService() 

Provides direct access to `baasicValueSetRouteService`.


**Example**:
```js
baasicValueSetService.routeService.get.expand(expandObject);
```


### baasicValueSetService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of value set resources matching given criteria.


**Example**:
```js
baasicValueSetService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<name>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicValueSetService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified value set resource.


**Example**:
```js
baasicValueSetService.get('<value-set-name>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.create() 

Returns a promise that is resolved once the create value set action has been performed, this action creates a new value set resource.


**Example**:
```js
baasicValueSetService.create({
   name: '<value-set-name>',
   description: '<description>',
   values: [{value: '<value>'}]
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.update() 

Returns a promise that is resolved once the update value set action has been performed, this action updates a value set resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicValueSetService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(valueSet);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
valueSet.name = '<new-name>';
baasicValueSetService.update(valueSet)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action deletes a value set resource if the action is completed successfully. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicValueSetService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(valueSet);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicValueSetService.remove(valueSet)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicValueSetService.items.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of value set resources matching given criteria.


**Example**:
```js
baasicValueSetService.items.find({
  setName: '<value-set-name>',
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<value>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicValueSetService.items.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified value item set resource.


**Example**:
```js
baasicValueSetService.items.get('<value-set-name>', '<set-item-id>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.items.create() 

Returns a promise that is resolved once the create value set item action has been performed, this action creates a new value set item resource.


**Example**:
```js
baasicValueSetService.items.create({
   setId: '<value-set-id>',
   value: '<value>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.items.update() 

Returns a promise that is resolved once the update value set item action has been performed, this action updates a value set item resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicValueSetService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(valueSetItem);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
valueSetItem.value = '<new-value>';
baasicValueSetService.items.update(valueSetItem)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.items.remove() 

Returns a promise that is resolved once the remove action has been performed. This action deletes a value set item if the action is completed successfully. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicValueSetService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(valueSetItem);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicValueSetService.items.remove(valueSetItem)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

