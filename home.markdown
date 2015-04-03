## App Settings Module

Baasic AngularJS application settings services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

### baasicApplicationSettingsService

Baasic application settings service provides an easy way to consume Baasic App Settings REST API.

Here are a few examples on how to use the `baasicApplicationSettingsService`:

```javascript
baasicAapplicationSettingsService.get()
    .success(function(data) {
        // data variable contains application settings object
    });
```

```javascript
baasicAapplicationSettingsService.deactivate(appSettingsObject)
    .success(function(data) {
        // on application deactivated
    });
```

For functions such as `remove` and `activate` that don't use `baasicApplicationSettingsRouteService` for obtaining route templates, routes can be obtained from application settings (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(appSettingsObject);
var uri = params["model"].links('delete').href;
// i.e. if the appSettingsObject had the following id: "4MKkskdd1213mmkk"
// the uri would yield "/applications/4MKkskdd1213mmkk"
```

For more information please see [applicationSettingsService](services-applicationSettingsService) documentation.

### baasicApplicationSettingsRouteService

Baasic App Settings Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasiAapplicationSettingsService` uses `baasicApplicationSettingsRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicApplicationSettingsRouteService` by convention uses the same function names as `baasiAapplicationSettingsService`.


```javascript
var params = { searchQuery: "<search-phrase>", page: 1, rpp: 10 };
var uri = baasicApplicationSettingsRouteService.find.expand(params);
// uri will yield "/applications/?searchQuery=<search-phrase>&page=1&rpp=10"
```

For more information please see [applicationSettingsRouteService](services-applicationSettingsRouteService) documentation.