# baasicValueSetService

Baasic Value-Set Service provides an easy way to consume Baasic Value-Set REST routes.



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
  orderBy : "<name>",
  orderDirection : "<desc>",
  search : "<search-phrase>"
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
baasicValueSetService.get("<value-set-name>")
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
   name: "<value-set-name>",
   description: "<description>",
   values: [{value: "<value>"}]
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.update() 

Returns a promise that is resolved once the update value set action has been performed, this action updates a value set resource. This function doesn't use `baasicValueSetRouteService` for obtaining route templates, however `update` route can be obtained from value set resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(valueSetObject);
var uri = params["model"].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.name = "<new-name>";
baasicValueSetService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action deletes a value set resource if the action is completed successfully. This function doesn't use `baasicValueSetRouteService` for obtaining route templates, however `remove` route can be obtained from value set resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(valueSetObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicValueSetService.remove(existingResource)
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
  setName: "<value-set-name>",
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<value>",
  orderDirection : "<desc>",
  search : "<search-phrase>"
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
baasicValueSetService.items.get("<value-set-name>", "<set-item-id>")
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
   setId: "<value-set-id>",
   value: "<value>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.items.update() 

Returns a promise that is resolved once the update value set item action has been performed, this action updates a value set item resource. This function doesn't use `baasicValueSetRouteService` for obtaining route templates, however `update` route can be obtained from value set item resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(valueSetItemObject);
var uri = params["model"].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.value = "<new-value>";
baasicValueSetService.items.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicValueSetService.items.remove() 

Returns a promise that is resolved once the remove action has been performed. This action deletes a value set item if the action is completed successfully. This function doesn't use `baasicValueSetRouteService` for obtaining route templates, however `remove` route can be obtained from value set item resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(valueSetItemObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicValueSetService.items.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

