## SDK Documentation
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

## App Settings Module

Baasic AngularJS App Settings services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

##### baasicApplicationSettingsService

Baasic App Settings Service provides an easy way to consume Baasic App Settings REST API.

* `get` - Gets application settings
* `update` - Updates application settings
* `remove` - Removes application settings
* `activate` - Activates application settings
* `deactivate` - Deactivates application settings
* `routeService` - Provides direct access to `baasicApplicationSettingsRouteService`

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
// i.e. if the appSettingsObject had the following id: "73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
// the uri would yield "/applications/73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
```

##### baasicApplicationSettingsRouteService

Baasic App Settings Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasiAapplicationSettingsService` uses `baasicApplicationSettingsRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicApplicationSettingsRouteService` by convention uses the same function names as `baasiAapplicationSettingsService`.

Here is a list of all the `baasicApplicationSettingsRouteService` functions:

* `get`, `update`
* `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 4, rpp: 3 };
var uri = baasicApplicationSettingsRouteService.find.expand(params);
// uri will yield "/applications/?searchQuery=myQuery&page=4&rpp=3"
```