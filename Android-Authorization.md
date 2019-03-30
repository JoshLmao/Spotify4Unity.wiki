As of v1.3, you're able to use Spotify connectivity on Android, however it comes with some caveats, listed below

* **You will have to reauthorize with Spotify every 60 minutes**! This is because we are using the Implicit Grant authorization flow which only gets one Spotify token which expires after a certain amount of time.
* **You need to build a .jar file which requires using Eclipse & the Android SDK**. There might be other ways to create the .jar file but the method below will need them


## Instructions

YouTube video: **In Progress**

Before starting these, make sure you [follow the Quick Start guide](https://github.com/JoshLmao/Spotify4Unity/wiki#quick-setup) to import the package and setup Unity to work. Also, make sure Eclipse is configured with the Android SDK tools, [guide how to here](https://www.instructables.com/id/How-To-Setup-Eclipse-for-Android-App-Development/)

Also, before starting, you will need to have two bits of information. A **namespace**, an **application name** and an **application scheme**. You need a UNIQUE scheme. Here are some example ones

* **Namespace:** "com.JoshLmao.Spotify4Unity"
* **Application Name:** "Spotify4Unity"
* **Application Scheme:** "Spotify4UnityScheme"

1. Open Eclipse, click New, click Project and select **Android Application Project** (Can't see it? Eclipse isn't set up right)
2. **Package Name** needs to be set to the **same namespace** used for the Package Name in Unity. So if in Unity you have "com.JoshLmao.Spotify4Unity" then put "com.JoshLmao.Spotify4Unity" here.
3. Fill in Application Name (and Project Name) with the **Application Name**
![](https://i.imgur.com/B98CxuM.png)
4. Click "Next ->" and make sure "Mark this project as a library" is checked and uncheck "Create custom launcher icon" and "Create activity" and then click "Finish"
5. Expand the new created project in the "Package Explorer" and right click on the "src" folder and select "New", "Class"
6. Set "Package:" to be your **Namespace** and set "Name" to your **Application Name**
![](https://i.imgur.com/o2H0EL3.png)
7. Go to Project -> Properties -> Java Build Path -> Add External JARs... and navigate to your Unity install location and then select the **"\UnityInstallFolder\Editor\Data\PlaybackEngines\AndroidPlayer\Variations\il2cpp\Release\Classes\classes.jar"** file. Then "Apply and Close"
![](https://i.imgur.com/tXj8XIK.png)
8. Navigate to the one .java file that is created in your project and paste into there the code from [/AndroidAuth/ExampleJava.java](https://github.com/JoshLmao/Spotify4Unity/blob/master/android_auth/ExampleClass.java). You CAN copy and paste the whole file, however you need to restore your package name and your class name
9. If there are no errors, navigate to the build folder for the project and copy the outputted .jar file and paste it into your Unity project under "/Assets/Plugins/Android/"
10. Create another file next to the pasted .jar and called it "AndroidManifest.xml" and paste in the following code
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <application android:icon="@drawable/app_icon" android:label="@string/app_name">
    <activity android:name=".APPLICATIONNAME" android:label="@string/app_name" android:launchMode="singleTask" android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen" android:screenOrientation="sensor">
      <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
      </intent-filter>
      <intent-filter>
        <data android:scheme="SCHEMENAME" />
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
      </intent-filter>
    </activity>
  </application>
</manifest>
```
11. Finally, rename line 4 and line 10 which says ".APPLICATIONNAME" and "SCHEMENAME" to yours, **but keep the full stop at the start of ".MYAPPLICATIONNAME"**

The process might seem a little complicated but isn't too hard. Also, if you're finding my instructions hard, there is also [the original post here](http://oferei.com/2013/06/serverless-instagram-authentication/) on how to do it but in a different order and more generic