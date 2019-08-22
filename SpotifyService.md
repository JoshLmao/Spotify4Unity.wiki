# Purpose

The SpotifyService is the PC component for working with the Spotify Web API on PC. Drag this onto any game object and provide the following

You'll need to supply:

* **Client ID** - The client ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Secret ID** - The secret ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Connection Port** - The port number from the [Setup & Authentification](Setup-and-Authentication) setup page
* **Auto Connect** - Should the service try to connect to the WebAPI on start? The service will call Connect() for you
* **Reuse Auth Tokens** - When enabled, the service will only need authentification once. The service uses a 'refresh token' to keep getting new authentification from Spotify without prompting the user. The service also automatically keeps getting new authentification when the old one expires

### Advanced Settings

* **Connection Timeout** - Amount of seconds before giving up on the Authentification from the user
* **Update Frequency Ms** - Amount of milliseconds inbetween each internal update monitoring the playback (More info [here](Update-Loop))

#### Scopes

Scopes define which areas of the Spotify API you want to access. These will be shown to the user when prompting for authorization. **By default, all are selected apart from 'None'**. You can customize these if you want to only use certain parts of the Web API. For more information on which areas can be access with each scope, check out [the official Spotify documentation](https://developer.spotify.com/documentation/general/guides/scopes/)

![SpotifyService Inspector Image](https://i.imgur.com/vQR4SM4.png)