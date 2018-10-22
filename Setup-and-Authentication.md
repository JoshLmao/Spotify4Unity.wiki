# Authentication

Before adding any components and scripts, you should create a Client ID needed to use the Web API side of the plugin. Visit https://developer.spotify.com/dashboard/applications and register an ID. 

Once created, you only need to add "http://localhost:{portNumber}" to the "Redirect URIs" section of the settings, where {portNumber} is the port used on the "SpotifyService" component added later on

![](https://i.imgur.com/922omMx.png)

# Unity Setup

After adding all the assets needed, the only requirement of these scripts is for a constant game object with the "SpotifyService" script attached

After that, you can create any UI and obtain all the information you need by inheriting any script from the "SpotifyUIBase" class. 

Any script inheriting from the base will have a property asking for the "SpotifyService" script. If left blank, the base script will try to find the service script itself

![](https://i.imgur.com/ChJsB9J.png)