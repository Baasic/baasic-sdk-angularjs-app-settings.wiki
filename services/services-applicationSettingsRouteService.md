# baasicApplicationSettingsRouteService

Baasic App Settings Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic App Settings Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicApplicationSettingsRouteService.get() 

Parses get route; this route doesn't expose any properties.


**Example**:
```js
baasicApplicationSettingsRouteService.get.expand({});               
```


### baasicApplicationSettingsRouteService.update() 

Parses update route; this route doesn't expose any properties.


**Example**:
```js
baasicApplicationSettingsRouteService.update.expand({});               
```


### baasicApplicationSettingsRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicApplicationSettingsRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

