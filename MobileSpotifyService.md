The MobileSpotifyService is the service you need for interacting with the Spotify web API on mobile. In the mobile service, you will need to refresh authorization after an hour

### iOS Note

If you are targeting iOS, make sure the "iOS Bridge" component is next to the MobileSpotifyService. The editor should automatically add/remove it for you

For this service, you need to supply:
* **Platform** - The platform you're building for. Make sure you follow the correct Authorization flow ([iOS](https://github.com/JoshLmao/Spotify4Unity/wiki/iOS-Authorization), [Android](https://github.com/JoshLmao/Spotify4Unity/wiki/Android-Authorization))
* **Client ID** - The client id of your Spotify application, found in the [Spotify Dashboard](https://developer.spotify.com/dashboard/)
* **Scheme** - The scheme of your application, usually your app/game name
* **Redirect URL Suffix** - Part of the redirect url, used after the scheme in the deep linking process. The full redirect url will be "scheme://redirectUrlSuffix"
* **Auto Connect** - Should the service automatically connect on start
* **Reuse Auth Token** - Should the service reuse a previous auth token
* **Auto Reauthorize** - Should the service automatically get new authorization from the user before it runs out
* **Editor Debug Authorization** - [More Info](https://github.com/JoshLmao/Spotify4Unity/wiki/Android-Setup#android-editor-debugging)

### Advanced Settings

* **Connection Timeout** - Amount of seconds before giving up on the Authentification from the user
* **Update Frequency Ms** - Amount of milliseconds inbetween each internal update monitoring the playback (More info [here](Update-Loop))

#### Scopes

Scopes define which areas of the Spotify API you want to access. These will be shown to the user when prompting for authorization. **By default, all are selected apart from 'None'**. You can customize these if you want to only use certain parts of the Web API. For more information on which areas can be access with each scope, check out [the official Spotify documentation](https://developer.spotify.com/documentation/general/guides/scopes/)

![](https://i.imgur.com/aKs58D8.png)
