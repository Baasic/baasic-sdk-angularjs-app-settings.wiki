# baasicApplicationSettingsService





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

Returns a promise that is resolved once the update application settings action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.allowAnyOrigin = true;
baasicApplicationSettingsService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicApplicationSettingsService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed the resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.activate() 

Returns a promise that is resolved once the activate action has been performed. If the action is successfully completed the application is activated.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.activate(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicApplicationSettingsService.deactivate() 

Returns a promise that is resolved once the deactivate action has been performed. If the action is successfully completed the application deactivated.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicApplicationSettingsService.deactivate(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Application settings service.


