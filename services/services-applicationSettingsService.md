# baasicApplicationSettingsService

Baasic Application Settings Service provides an easy way to consume Baasic Application Settings REST API end-points. In order to obtain a needed routes `baasicApplicationSettingsService` uses `baasicApplicationSettingsRouteService`.



* * *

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

Returns a promise that is resolved once the update application settings action has been performed. This action updates the application setting resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicApplicationSettingsRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects::
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('put').href;				 
```


**Example**:
```js
// appSettings is a resource previously fetched using get action.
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

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed, the application resource will be permanently removed from the system. Please note that data will be irreversibly lost once the action is successfully completed and therefore it can only be executed by user assigned to account owner role. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicApplicationSettingsRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('delete').href;				 
```


**Example**:
```js
// appSettings is a resource previously fetched using get action.				 
baasicApplicationSettingsService.remove(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.activate() 

Returns a promise that is resolved once the activate action has been performed. If the action is successfully completed, the application will be activated. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicApplicationSettingsRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('activate').href;				 
```


**Example**:
```js
// appSettings is a resource previously fetched using get action.				 
baasicApplicationSettingsService.activate(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.deactivate() 

Returns a promise that is resolved once the deactivate action has been performed. If the action is successfully completed, the application will be deactivated. Note that once the application is deactivated it can only be accessed through the Baasic Dashboard. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicApplicationSettingsRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(appSettings);
var uri = params['model'].links('deactivate').href;				 
```


**Example**:
```js
// appSettings is a resource previously fetched using get action.				 
baasicApplicationSettingsService.deactivate(appSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.routeService() 

Provides direct access to `baasicApplicationSettingsRouteService`.


**Example**:
```js
baasicApplicationSettingsService.routeService.get.expand(expandObject);
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

