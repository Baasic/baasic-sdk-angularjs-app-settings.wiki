# baasicApplicationSettingsRouteService

Baasic App Settings Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. `baasiAapplicationSettingsService` uses `baasicApplicationSettingsRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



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
baasicApplicationSettingsRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

