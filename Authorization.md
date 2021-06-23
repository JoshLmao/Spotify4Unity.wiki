# Authorization

Spotify4Unity supports some of the authorization types available in SpotifyAPI-NET. 

When you set your ```Authorization Type``` on the ```SpotifyService```, you need to add the related ```Auth Config``` component to the same file. The config allows you to adjust the auth method with some options.

## PKCE

Requires the ```PKCE_AuthConfig``` script component next to the ```SpotifyService```. PKCE is the recommended method as it requires single authorization from the user and can be refreshed without user input. The token can also be saved either in a file or in ```PlayerPrefs``` and loaded within the next session, without user input.

## Implicit Grant

Requires the ```ImplicitGrant_AuthConfig``` script component next to the ```SpotifyService```. This method contains no additional configuration

## Client Credentials

Requires the ```ClientCredentials_AuthConfig``` script component next to the ```SpotifyService```. This method requires your client secret id
