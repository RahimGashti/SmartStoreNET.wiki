If you are offering your plugin on the [SmartStore Community Marketplace](http://community.smartstore.com/index.php?/files/) you can easily make it licensable. If a plugin is licensable it will behave as follows:
* A shop administrator can use your plugin for free for 30 days (demonstration mode). After this period the plugin has to be licensed.
* A shop administrator receives a license key after purchasing the plugin on the SmartStore Marketplace. To activate the license key it has to be entered in the SmartStore.NET backend (_Plugins > Manage Plugins_). A key is only valid for the IP address that originally activated it.
* The license status is periodically checked to ensure that nobody is misusing your plugin.

The following steps are necessary to make a plugin licensable:

1. Add a reference of `lib\SmartStore.Licensing\SmartStore.Licensing.dll` to your plugin.
2. Open your main plugin class (typically derived from one of the base plugin classes: `BasePlugin` or just `IPlugin`). Decorate it with the LicensableModule attribute.
3. Decorate your controllers or action methods with the LicenseRequired filter attribute or, alternatively call `LicenseChecker.Check[State]()` in your code.

## The LicensableModule Attribute
The attribute is intended to mark a plugin as a licensed piece of code where the user has to enter a license key that has to be activated. 

```c#
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public class LicensableModuleAttribute : Attribute
{
	/// <summary>
	/// Whether one license (key) is valid for all stores. Otherwise a new key is required for each store.
	/// </summary>
	public bool HasSingleLicenseForAllStores { get; set; }	
}
```

## The LicenseRequired Filter Attribute
You can decorate either a whole controller class or just a single action method with the `LicenseRequired` attribute. This attribute internally calls `LicenseChecker.Check()` right before your action gets processed to get a chance to block it's execution. If the license isn't valid, the `LicenseRequiredView` will be rendered by default, which you can override by setting the property `ViewName` on the attribute. Alternatively you could also just display a notification for which you can use the properties `NotifyOnly`, `NotificationMessage` and `NotificationMessageType`. Ajax requests will be recognized automatically and a suitable response will be generated according to the negotiated content type (either JSON or HTML).

If you want to block certain methods or even your whole plugin when it is in demo mode, you need to set the property `BlockDemo` to _True_, otherwise everything will be accessible in the demo mode as the value of `BlockDemo` is _False_ by default.

```c#
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, Inherited = true, AllowMultiple = true)]
public class LicenseRequiredAttribute : ActionFilterAttribute
{
	/// <summary>
	/// Plugin system name
	/// </summary>
	public string PluginSystemName { get; set; }

	/// <summary>
	/// Name of layout view for "License Required" message. "~/Views/Shared/_ColumnsOne.cshtml" by default.
	/// </summary>
	public string MasterName { get; set; }


	/// <summary>
	/// Name of view for "License Required" message. "LicenseRequired" by default.
	/// </summary>
	public string ViewName { get; set; }

	/// <summary>
	/// Whether to render an empty result if the plugin is in an unlicensed state.
	/// </summary>
	public bool EmptyResultWhenUnlicensed { get; set; }

	/// <summary>
	/// Whether to block the request if license is in demo mode.
	/// </summary>
	public bool BlockDemo { get; set; }

	/// <summary>
	/// Whether to only output a notification message and not to replace the action result.
	/// </summary>
	public bool NotifyOnly { get; set; }

	/// <summary>
	/// A message to output if the plugin is in an unlicensed state.
	/// </summary>
	public string NotificationMessage { get; set; }

	/// <summary>
	/// The type of a notification message. Default is 'error'.
	/// </summary>
	public string NotificationMessageType { get; set; }
	...
```

## The License Checker
The license checker is a set of static functions for license validation within `SmartStore.Licensing.dll`. As a plugin developer you probably get in situations where you want to explicitly check the license status and that's where the license checker enters the equation. Please always provide the system name of the plugin and not the system name of a provider.

### LicenseChecker.CheckState
Checks the state of a license. This method is an overload of `LicenseChecker.Check` method. Available states (return values) are _Unlicensed_, _Demo_ and _Licensed_. 

```c#
/// Checks the state of a license. Fails if the request is sent from a different IP address than the one that activated the license.
/// <param name="systemName">Plugin system name</param>
/// <param name="url">Absolute URL</param>
/// <returns>Licensing state</returns>
public static LicensingState CheckState(string systemName, string url = null)
```