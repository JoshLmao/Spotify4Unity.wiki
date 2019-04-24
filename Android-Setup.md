As of v1.3, you're able to use Spotify connectivity on Android, however it comes with some caveats, listed below

* **You will have to reauthorize with Spotify every 60 minutes**! This is because we are using the Implicit Grant authorization flow which only gets one Spotify token which expires after a certain amount of time.
* **(v1.3 ONLY) You need to build a .jar file which requires using Eclipse & the Android SDK**. There might be other ways to create the .jar file but the method below will need them


## Android Quick Start 

1. Download and Import the Spotify4Unity package
2. Make sure to change the project's [Scripting Runtime Version](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) to use the .NET 4.6 framework, if it isn't already
3. Complete the [Android Authorization guide](Android-Authorization) on setting up the serverless redirect to your Android app
4. Drag the "MobileSpotifyService" script onto any Game Object in your scene
    - **Insert your client id, scheme and Redirect url into the Inspector for the script** ([Read this page](Setup-and-Authentication) for more info on this)
    - Set the Platform to be **Android**
5. All complete! Try loading the Android scene, fill in your details in the Android Service and built it to try it out

# Android Editor Debugging

**>= v.1.3.1** - To be able to debug inside the Editor, you will need to keep resupplying new Spotify authorization every 60 minutes. However, this is easy to do. 

1. You will need to add another Redirect URL into your [Spotify Dashboard](https://developer.spotify.com/dashboard/) that will work on PC. For example, "http://localhost:4002"
2. Insert your Redirect URL from step 1 into the **"Debug Redirect URL"** property on the Mobile Spotify Service.
3. Click the **"Authorize"** button. Wait a little and then you will have an error page inside your browser
4. Copy the URL of the dead page in your browser and paste it inside the **"URL Authentification"** property on the **"Mobile Spotify Service"** script
5. Check your URL contains a hash (#) after your Redirect URL otherwise it will not work. For example, "http://localhost:4002/#access_token=abcdefg123456......."
6. When your authorization has expired, a message will display in the Console. **Repeat steps 1-5**