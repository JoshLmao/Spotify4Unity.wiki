# Purpose

The SpotifyService is the PC component for working with the Spotify Web API on PC. Drag this onto any game object and provide the following

You'll need to supply:

* **Client ID** - The client ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Secret ID** - The secret ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Connection Port** - The port number from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Auto Connect** - Should the service try to connect to the WebAPI on start? The service will call Connect() for you
* **Reuse Auth Tokens** - Should the service save and reuse old authentification tokens from previous launches? This needs to be enabled for "Auto Refresh Token" to work!
* **Auto Refresh Token** - Should the service get a new access token when the old one expires? The user only need to validate with Spotify ONCE. Spotify then gives the service a "RefreshToken" that can be used again and again to get new access tokens to interact with Spotify.
* **Connection Timeout** - Amount of seconds before giving up on the Authentification from the user
* **Update Frequency Ms** - Amount of milliseconds inbetween each internal update monitoring the playback (More info [here](Update-Loop))

![SpotifyService Inspector Image](https://i.imgur.com/blZN5jY.png)