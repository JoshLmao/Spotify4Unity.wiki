# Welcome to the Spotify4Unity wiki!

Check out the full Wiki index for relevant pages. Also check [the F.A.Q page](Frequently-Asked-Questions-(F.A.Q)) for any problems you might have

## Quick Setup:

1. Add [SpotifyAPI-NET's latest release](https://github.com/JohnnyCrazy/SpotifyAPI-NET/releases) to your Unity project (If you're not sure where, inside the "/Plugins/" folder)
    - Last checked working version (19/09/18): **v3.0.2**
    - If the latest release doesn't contain .dll's, clone the repo and build the .dll's
2. Change the project's [Scripting Runtime Version](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html) to use the .NET 4.6 framework
3. Add the [Spotify4Unity UnityPackage](https://assetstore.unity.com/packages/tools/integration/spotify4unity-ui-tools-spotify-authorization-129028) into your project
4. Drag the "SpotifyService" script onto any Game Object in your scene
    - **Insert your client id, secret id & port number into the Inspector for the SpotifyService script**
    - Check out the [Setup & Authentication](Setup-and-Authentication) page for how to get your ID's & port
4. Drag into the scene the "ExampleSmallPlayerControl.prefab" from inside "Assets/examples/all_controls/prefabs/"
5. Press Play. A browser window will appear asking for you to log in with your Spotify credentials.
6. On return to the program, the player will update with your currently playing song

### Setup Helpful Pages
Also check out these useful pages relevent to the Quick Setup process

* [Setup And Authentification](Setup-and-Authentication)
* [Spotify Service](SpotifyService)
* [UI Prefabs:](Examples)
    * [ExamplePlayerController](ExamplePlayerController)