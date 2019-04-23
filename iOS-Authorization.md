iOS support comes with v1.4 of Spotify4Unity. However, iOS comes with more setup than Android but isn't complicated. The main things you need to do are

## Steps

1. Switch your Build Settings to iOS
2. Open your Player Settings and find the **"Supported URL Schemes"** property. Insert your Scheme here
3. Create a new file at the path **"/Assets/Plugins/iOS/"** called **"Spotify4UnityDelegate.mm"**
4. Open the file with any text editor. Copy and paste the code from the [ios_auth/Spotify4UnityDelegate.mm](https://github.com/JoshLmao/Spotify4Unity/blob/master/ios_auth/Spotify4UnityDelegate.mm) file into your file.
5. Create another file in **"Assets/Plugins/iOS/"** called **"link.xml"**
6. Open the file with any text editor. Copy and paste the code from the [ios_auth/link.xml](https://github.com/JoshLmao/Spotify4Unity/blob/master/ios_auth/link.xml) file into your file
7. Import the [Json.NET](https://assetstore.unity.com/packages/tools/input-management/json-net-for-unity-11347) package from the Asset Store
    - **WHEN IMPORTING**, only import the **"AOT"** folder of the asset since we only need that one.
8. Click on the imported **"JsonDotNet/Assemblies/AOT/Newtonsoft.json"** and select the "Include Platforms" to be for iOS only
9. Finally, set the **"Platform"** property of the **"MobileSpotifyService"** to be iOS