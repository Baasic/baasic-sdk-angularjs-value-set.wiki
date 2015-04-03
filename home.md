## Value-Set Module

Baasic AngularJS Value-Set services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)

### baasicValueSetService

Baasic Value-Set Service provides an easy way to consume Baasic Value-Set REST API.

Here are a few examples on how to use the `baasicValueSetService`:

```javascript
var id = "4MKkskdd1213mmkk";
baasicValueSetService.get(id)
    .success(function(data) {
        // data variable contains a single value-set "set" object that match the key/id
    });
```

```javascript
var options = { searchQuery: "<search-phrase>", page: 1, rpp: 10 };
baasicValueSetService.find(options)
    .success(function(data) {
        // data variable contains a collection of value-set "set" objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicValueSetRouteService` for obtaining route templates, routes can be obtained from value-set (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(valueSetObject);
var uri = params["model"].links('delete').href;
// i.e. if the valueSetObject had the following id: "4MKkskdd1213mmkk"
// the uri would yield "/value-sets/4MKkskdd1213mmkk"
```

For more information please visit [valueSetService](services-valueSetService) documentation.

### baasicValueSetRouteService

Baasic Value-Set Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasicValueSetService` uses `baasicValueSetRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicValueSetRouteService` by convention uses the same function names as `baasicValueSetService`.


URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "<search-phrase>", page: 1, rpp: 10 };
baasicValueSetRouteService.find.expand(params); 
// this will yield "/value-sets/?searchQuery=<search-phrase>&page=1&rpp=10"
```

For more information please visit [valueSetRouteService](services-valueSetRouteService) documentation.