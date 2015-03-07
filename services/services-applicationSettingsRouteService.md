# baasicApplicationSettingsRouteService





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

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicApplicationSettingsRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Application settings route service.


