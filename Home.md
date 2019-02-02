# Welcome to the Spotify4Unity wiki! 

### (Updated for v1.2)

Check out the full Wiki index for relevant pages. Also check [the F.A.Q page](Frequently-Asked-Questions-(F.A.Q)) for any problems you might have. You can also skip Step 2 if you're using v1.2 and above, the required .dll's will be packaged

## Quick Setup:

1. Add the [Spotify4Unity UnityPackage](https://assetstore.unity.com/packages/tools/integration/spotify4unity-ui-tools-spotify-authorization-129028) into your project
2.  (v1.1 and lower) Add [SpotifyAPI-NET's latest release](https://github.com/JohnnyCrazy/SpotifyAPI-NET/releases) to your Unity project
    - Last checked working version (04/12/18): **v3.1.1**
    - If the latest release doesn't contain .dll's, clone the repo and build the .dll's
3. Make sure or change the project's [Scripting Runtime Version](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) to use the .NET 4.6 framework
4. Drag the "SpotifyService" script onto any Game Object in your scene
    - **Insert your client id, secret id & port number into the Inspector for the SpotifyService script** ([Read this page](Setup-and-Authentication) for more info on this)
    - Check out the [Setup & Authentication](Setup-and-Authentication) page for how to get your ID's & port
5. Drag into the scene the "ExampleSmallPlayerControl.prefab" from inside "Assets/examples/all_controls/prefabs/"
6. Press Play. A browser window will appear asking for you to log in with your Spotify credentials.
7. On return to the program, the player will update with your currently playing song
8. **(OPTIONAL)** Add "S4U_LOGS" to your Scripting Define Symbols to see output logs for the package

### Setup Helpful Pages
Also check out these useful pages relevent to the Quick Setup process

* [Setup And Authentification](Setup-and-Authentication)
* [Spotify Service](SpotifyService)
* [UI Prefabs:](Examples)
    * [ExamplePlayerController](ExamplePlayerController)