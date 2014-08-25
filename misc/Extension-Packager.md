## SmartStore.NET Extension Packager

SmartStore.NET plugins and themes can be distributed and installed as NuGet packages.

Plugins are getting installed here **SmartStore.NET->Admin->Configuration->Plugins->Upload Plugin**
Themes are getting installed here **SmartStore.NET->Admin->Configuration->Themes->Upload Theme**

How to create a NuGet package from an existing plugin:

1. Build the project by executing _build.bat_ 
2. Run the *SmartStore.NET Extension Packager* located under src/Tools/SmartStore.Packager
3. Enter the Root path of you build
4. Click on Read Extensions
5. Choose the extension you want to create
6. Click create package

The created package can be found in the choosen build folder in the subfolder _Packages_

[frameworks-and-toolkits]: http://msopentech.com/odataorg/libraries/