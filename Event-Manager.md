# Purpose

To make the workflow easier, the plugin comes with an EventManager class, [by Ben D'Angelo](https://gist.github.com/bendangelo/093edb33c2e844c5c73a). This helps move events from the SpotifyService to the main thread for you to add UI.

The EventManager class is mainly used inside [SpotifyUIBase](spotifyuibase.cs) and comes with event classes to handle all available events from the service. 

# Events

All events are inherited from GameEventBase which is required to pass through all events. The current events are:

* ConnectedChanged
* DevicesChanged
* MuteChanged
* PlaylistsChanged 
* PlayStatusChanged
* RepeatChanged
* SavedTracksLoaded
* ShuffleChanged
* TrackChanged
* TrackTimeChanged
* UserInfoLoaded
* VolumeChanged
