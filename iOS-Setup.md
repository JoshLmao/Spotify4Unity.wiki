As of v1.4, Spotify4Unity supports iOS. Just like on Android, the process of authorizing uses [deep linking](https://en.wikipedia.org/wiki/Mobile_deep_linking) to redirect users back to the Unity application. For iOS, there are a couple caveats, listed below

* **You will have to reauthorize with Spotify every 60 minutes!** This is because we are using the Implicit Grant authorization flow which only gets one Spotify token which expires after a certain amount of time.
* You will need to create, copy and paste a couple of files to work with iOS. Specifically, the **"Spotify4UnityDelegate.mm"** and **"link.xml"** files inside this repository
* You will need to import the [JSON .NET for Unity](https://assetstore.unity.com/packages/tools/input-management/json-net-for-unity-11347) package. **More info in step 3**

# iOS Quick Start

1. Download and Import the Spotify4Unity package
2. Change your project's [Scripting Runtime Version](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) to use .NET 4.6 to use the .NET 4.6 framework, if it isn't already
3. Complete the [iOS Authorization guide steps](iOS-Authorization) to configure Unity to work with the deep linking process
4. Drag the "MobileSpotifyService" script onto any Game Object in your scene
    - **Insert your Client ID, Scheme and Redirect URL suffix** into the inspector for the script ([Read this page](https://github.com/JoshLmao/Spotify4Unity/wiki/Setup-and-Authentication) for more info)
    - Set the **"Platform"** to be iOS
5. All complete! Build the project and test it out

# Edior Debugging

ToDo