# v 1.3 Authorization

[View here](Android-Authorization-v1.3)

# >= v1.3.1 Authorization

As of v.1.3.1, Android authorization is easier. It only requires you to edit your AndroidManifest.xml file instead of the old method of creating a .jar.

You still need to have a custom app scheme and custom redirect url. **Your Scheme MUST BE LOWER CASE.** Examples below

* **Application Scheme:** "spotify4unityscheme"
* **Redirect url suffix:** "oauth/callback/spotify/"

In this example, I would need to add **"spotify4unityscheme://oauth/callback/spotify/"** as a redirect url inside my [Spotify Dashboard](https://developer.spotify.com/dashboard/) like so

![](https://i.imgur.com/8v92L8N.png)

Thanks to [bennibayer](https://github.com/bennibayer) on Github for help in making this method easier

## Steps

1. Create an AndroidManifest.xml file in the path "Assets/Plugins/Android/"
2. Open and copy/paste the code below for your manifest file
````
<?xml version="1.0" encoding="utf-8"?>
<manifest 
	xmlns:android="http://schemas.android.com/apk/res/android">
  <application 
  	android:icon="@drawable/app_icon" 
  	android:label="@string/app_name">
  	<!-- Activity name refering to Unity's class which handles opening the app on default start-->
    <activity 
    	android:name="com.unity3d.player.UnityPlayerActivity"
    	android:label="@string/app_name" 
    	android:launchMode="singleTask">
      <!-- Intent to open the application normally -->
      <intent-filter>
        <action 
        	android:name="android.intent.action.MAIN" />
        <category 
        	android:name="android.intent.category.LAUNCHER" />
      </intent-filter>
      <!-- Intent to open the app through a scheme-->
      <intent-filter>
      	<!-- Enter your scheme here, must be all lower case-->
        <data 
        	android:scheme="myScheme" />
        <action 
        	android:name="android.intent.action.VIEW" />
        <category 
        	android:name="android.intent.category.DEFAULT" />
        <category 
        	android:name="android.intent.category.BROWSABLE" />
      </intent-filter>
    </activity>
  </application>
</manifest>
````
3. Customize the second intent filter (line 23, "android:scheme" property) to have your custom scheme name
    - If you already have a manifest file, make sure you have an Intent Filter with your scheme and make sure your Activity Name (line 8 of the code above) is either the same as above or to the correct class to open your app
4. Add your Scheme and Redirect URL suffix to the **"MobileSpotifyService"** script
5. Change the platform of the **"MobileSpotifyService"** script to be Android