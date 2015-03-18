## SDK Documentation
* [Baasic App. Settings SDK Documentation](#tba)
* [Baasic Articles SDK Documentation](#tba)
* [Baasic Core SDK Documentation](#tba)
* [Baasic Key Value SDK Documentation](#tba)
* [Baasic Membership SDK Documentation](#tba)
* [Baasic Security SDK Documentation](#tba)

## Value-Set Module

Baasic AngularJS Value-Set services and their functions can be found bellow. For further details please check the [API documentation](#tba)

##### baasicValueSetService

Baasic Value-Set Service provides an easy way to consume Baasic Value-Set REST routes.

* `get` - Gets a single value-set set by Id
* `find` - Finds value-set sets by given criteria
* `create` - Creates a new value-set set
* `update` - Updates a value-set set
* `remove` - Deletes a value-set set
* `routeService` - Provides direct access to `baasicValueSetRouteService`
* `item.*` - Contains value-set item functions:
 * `get` - Gets a single value-set item by Id
 * `find` - Finds value-set items by given criteria
 * `create` - Creates a new value-set item
 * `update` - Updates a value-set item
 * `remove` - Deletes a value-set item

Here are a few examples on how to use the `baasicValueSetService`:

```javascript
var id = "73a22b5d-e5ef-44f2-9c81-a3fb01063f86";
baasicValueSetService.get(id)
    .success(function(data) {
        // data variable contains a single value-set "set" object that match the key/id
    });
```

```javascript
var options = { searchQuery: "myQuery", page: 4, rpp: 3 };
baasicValueSetService.find(options)
    .success(function(data) {
        // data variable contains a collection of value-set "set" objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicValueSetRouteService` for obtaining route templates, routes can be obtained from value-set (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(valueSetObject);
var uri = params["model"].links('delete').href;
// i.e. if the valueSetObject had the following id: "73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
// the uri would yield "/value-sets/73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
```

##### baasicValueSetRouteService

Baasic Value-Set Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. `baasicValueSetService` uses `baasicValueSetRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicValueSetRouteService` by convention uses the same function names as `baasicValueSetService`.

Here is a list of all the `baasicValueSetRouteService` functions:

* `get`, `find`, `create`
* `item.*` - `get`, `find`, `create`
* `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 4, rpp: 3 };
baasicValueSetRouteService.find.expand(params); // this will yield "/value-sets/?searchQuery=myQuery&page=4&rpp=3"
```