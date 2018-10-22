# Purpose

This UI Base Class is the main class to inherit from if you wish to create any UI component using Spotify features. It contain's callbacks on the main thread which can be overridden for you to populate your own UI.

# Callbacks/Events
*ToDo: more information*

**OnPlayStatusChanged** - When the currently playing track's play status changes. Contains if the current track IsPlaying or not

**OnTrackTimeChanged** - When the current track's position has changed (in s). Contains the current position (in s) and the total time (in s). Also contains TimeSpan options for both

**OnAlbumArtLoaded** - Contains a loaded sprite of the currently playing song's album art

**OnSavedTracksLoaded** - When all saved tracks have been loaded, a new one gets added or one gets removed

**OnPlaylistsChanged** - When a new playlist has been added or one has been removed

**OnUserInformationLoaded** - When the current user's profile information is loaded. Contains Username, DisplayName, if they are a premium user, how many followers, the UserId, the user's profile picture url, their country (as country code, eg UK), the user's birthday

**OnUserProfilePictureLoaded** - Contains a loaded sprite of the user's profile picture

**OnShuffleChanged** - When the shuffle state has been changed. Contains the new shuffle state

**OnRepeatChanged** - When repeat has been changed. Contains the new state

**OnMuteChanged** - When Spotify gets muted or unmuted. Note: this is different from when the volume is changed

**OnVolumeChanged** - When the volume of Spotify gets changed. Contains the current volume and the max volume