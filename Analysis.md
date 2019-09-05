# Spotify4Unity's Optional Logging
## Purpose

This class contains optional logging information about the plugin. Like which song is currently playing, which song it changes to, if songs are skipped, etc.

## Include

To include the logs, add "S4U_LOGS" to Unity's **Scripting Define Symbols** inside **Player Settings** and also enable them in the "SpotifyService" or "MobileSpotifyService" script, under "Log Level".

If you don't want these logs, simply remove "S4U_LOGS" from the Scripting Define Symbols