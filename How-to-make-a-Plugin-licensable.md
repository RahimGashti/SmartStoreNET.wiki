If you are offering your plugin on the [SmartStore Community Marketplace](http://community.smartstore.com/index.php?/files/) you can easily make it licensable. If a plugin is licensable it will behave as follows:
* A shop administrator can use your plugin for free for 30 days (demonstration mode). After this period the plugin has to be licensed.
* A shop administrator receives a license key after purchasing the plugin on the SmartStore Marketplace. To activate the license key it has to be entered in the SmartStore.NET backend (_Plugins > Manage Plugins_). A key is only valid for the IP address that originally activated it.
* The license status is periodically checked to ensure that nobody is misusing your plugin.

The following steps are necessary to make a plugin licensable:

1. Add a reference of `lib\SmartStore.Licensing\SmartStore.Licensing.dll` to your plugin.
2. Open your main plugin class (typically derived from one of the base plugin classes: `BasePlugin` or just `IPlugin`). Decorate it with the LicensableModule attribute.
3. Decorate your controllers or action methods with the LicenseRequired filter attribute or, alternatively call `LicenseChecker.Check[State]()` in your code.
