# Purpose

The ExamplePlayerController shows how you can create a simple player using the SpotifyUIBase. You can also use this control and change the prefab to however you like.

The control has all the functionality you expect:
- Play/Pause
- Skip
- Previous
- Volume control
- Mute/unmute
- Current track & Total track time
- Setting track position
- Current song title, album name and artist name
- Current album art
- Toggle shuffle
- Toggle repeat

![ExamplePlayerControllerImg](https://imgur.com/v0bEChf.png)

# Customization

The script can be used on any prefab, however the script requires a few things to function and work. **The script doesn't require you to have all of these, if you want only some of the functionality.**

* Artist Text - Text to show the current altist
* Track Text - Text to show the current track
* Album Text - Text to show the current album
* Playing Slider - Slider used to show the current song's progress. Can allow the user to change track position using the slider
* Track Position Text - Text to show the current position as "{currentPositionMinutes}:{CurrentPositionSeconds}/{totalTimeMinutes}:{totalTimeSeconds}"
* Volume Slider - Slider used to show and change the current volume of Spotify
* MuteBtn - Button to mute the volume on clicked
* Unmute Btn - Button to unmute the volume on clicked
* Previous Btn - Change the current track to the previous
* Next Btn - Change the current track to the next in queue
* Play Btn - Play the current track, if paused. Will be hidden if track is playing
* Pause Btn - Pauses the current track, if playing. Will be hidden if track is paused
* Album Art - Image of the current playing track's album art
* Shuffle Btn - Button to change the current shuffle state. **REQUIRES: A child object with an Image component for setting the current state**
* Repeat Btn - Button to change the current repeat state. **REQUIRES: A child object with an Image component for setting the current state**
* Repeat Sprites - An array of sprites that will be shown in the Repeat Btn. Make sure the length is the same amount of states inside the Repeat enumerator.
* Shuffle Sprites - An array of sprites that wil be shown in the Shuffle Btn. Make sure the length is the same amount of states inside the Shuffle enumerator.

![ExamplePlayerController Inspector Customization Image](https://imgur.com/p3vlsEl.png)