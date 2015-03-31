# baasicValueSetRouteService

Baasic Value-Set Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. `valueSetService` uses `baasicValueSetRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicValueSetRouteService.find() 

Parses find value set route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicValueSetRouteService.find.expand({searchQuery: "<search-phrase>"});               
```


### baasicValueSetRouteService.get() 

Parses get value set route which must be expanded with the name of the previously created value set resource in the system.


**Example**:
```js
baasicValueSetRouteService.get.expand({setName: "<value-set-name>"});               
```


### baasicValueSetRouteService.create() 

Parses create value set route; this URI template does not expose any additional options.


**Example**:
```js
baasicValueSetRouteService.create.expand({});              
```


### baasicValueSetRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicValueSetRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```


### baasicValueSetRouteService.items.find() 

Parses find value set items route which can be expanded with additional options. Supported items are:- `setName` - Value set name.- `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicValueSetRouteService.find.expand({searchQuery: "<search-phrase>"});               
```


### baasicValueSetRouteService.items.get() 

Parses get route which must be expanded with the following items:- `setName` - Value set name.- `id˙ - Value set item id.


**Example**:
```js
baasicValueSetRouteService.get.expand({setName: "<value-set-name>", id: "<value-set-item-id>"});               
```


### baasicValueSetRouteService.items.create() 

Parses create value set item route; the URI template should be expanded with the value set name.


**Example**:
```js
baasicValueSetRouteService.create.expand({});              
```


### baasicValueSetRouteService.items.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicValueSetRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

