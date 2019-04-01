As of v1.3, you're able to use Spotify connectivity on Android, however it comes with some caveats, listed below

* **You will have to reauthorize with Spotify every 60 minutes**! This is because we are using the Implicit Grant authorization flow which only gets one Spotify token which expires after a certain amount of time.
* **You need to build a .jar file which requires using Eclipse & the Android SDK**. There might be other ways to create the .jar file but the method below will need them


## Android Quick Start 

1. Download and Import the Spotify4Unity package
2. Make sure to change the project's [Scripting Runtime Version](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) to use the .NET 4.6 framework, if it isn't already
3. Complete the [Android Authorization guide](Android-Authorization) on setting up the serverless redirect to your Android app
4. Drag the "AndroidSpotifyService" script onto any Game Object in your scene
    - **Insert your client id, scheme and Redirect url into the Inspector for the script** ([Read this page](Setup-and-Authentication) for more info on this)
5. All complete! Try loading the Android scene, fill in your details in the Android Service and built it to try it out