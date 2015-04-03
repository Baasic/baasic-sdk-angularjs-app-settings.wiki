# baasicApplicationSettingsService

Baasic App Settings Service provides an easy way to consume Baasic App Settings REST API. In order to obtain a needed routes `baasicApplicationSettingsService` uses `baasicApplicationSettingsRouteService`.



* * *

### baasicApplicationSettingsService.routeService() 

Provides direct access to `baasicApplicationSettingsRouteService`.


**Example**:
```js
baasicApplicationSettingsService.routeService.get.expand(expandObject);
```


### baasicApplicationSettingsService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the application settings resource.


**Example**:
```js
baasicApplicationSettingsService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicApplicationSettingsService.update() 

Returns a promise that is resolved once the update application settings action has been performed. This action updates the application setting resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicApplicationSettingsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects::
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('put').href;				 
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
appSettings.allowAnyOrigin = true;
baasicApplicationSettingsService.update(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicApplicationSettingsService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed the application resource is permanently removed from the system. Please note that data is irreversibly lost; this action can only be executed by account owners. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicApplicationSettingsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('delete').href;				 
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.remove(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.activate() 

Returns a promise that is resolved once the activate action has been performed. If the action is successfully completed the application is activated. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicApplicationSettingsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('activate').href;				 
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.activate(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.deactivate() 

Returns a promise that is resolved once the deactivate action has been performed. If the action is successfully completed the application is deactivated. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicApplicationSettingsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('deactivate').href;				 
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.deactivate(appSettings)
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

