As of v1.2 you can now save the current Spotify authentification token instead of reauthenticating every time the app is launched. 

## <= v1.2

Simply set the **AuthTokenBaseDirectory** field in the [SpotifyService](SpotifyService) class and make sure the property **ReuseAuthTokens** is set to true in the Inspector

## >= v1.3

You don't need to set anything. Tokens are serialized to Json and stored in PlayersPrefs under the name at "TokenSaver.PREFS_TOKEN_NAME"

## Classes

Token Saver (**static class**)

## Please Note

You won't need to use this class, everything is handled in the SpotifyService