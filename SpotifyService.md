# Purpose

The service is mainly used to talk between the SpotifyUIBase component & [JohnnyCrazy's SpotifyAPI-.NET](https://github.com/JohnnyCrazy/SpotifyAPI-NET). The service needs to be attached to **any game object and be within the scene** for the SpotifyUIBase to work.

You'll need to supply:

* Client ID - The client ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* Secret ID - The secret ID from the [Setup & Authentification](Setup-and-Authentication) setup page
* Connection Port - The port number from the [Setup & Authentification](Setup-and-Authentication) setup page
* Connection Timeout - Amount of seconds before giving up on the Authentification from the user
* Auto Connect - Should the service try to connect to the WebAPI on start? 
* Update Frequency Ms - Amount of milliseconds inbetween each internal update monitoring the playback (More info [here](Update-Loop))
* Reuse Auth Tokens - Should the service save and reuse old authentification tokens from previous launches.
* Auth Token Base Directory - Base directory for saving the file containing previous session tokens (Set this in code)

![SpotifyService Inspector Image](https://i.imgur.com/StL28pF.png)

## Internal Update Loop

Check out [this page](Update-Loop) for more information on the update loop

## Reuse Auth Tokens

As of v1.2, you have the ability to reuse authentification tokens, instead of aquiring a new one everytime. If you want to still use the old way, untick this. Check out [this page](Token-Saving) for more info