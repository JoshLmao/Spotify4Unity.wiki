The SpoifyService contains an update loop that runs to monitor the current state of Spotify and help give the correct information. The frequency can be set by the UpdateFrequencyMs property, however I recommend not setting it lower than 250ms. Doing so could cause the consistent playback rate to stutter (which is caused when SpotifyAPI.NET is trying to reauth itself after too many API calls)

## Properties

> int UpdateFrequencyMs = 1000

The amount of milliseconds to update the internal loop to provide consistent updates. 

The [Service](SpotifyService) runs a constant internal loop to monitor and update the current state of Spotify. By default, the update speed is 1000ms (1 second). In my opinion, this is the best and doesn't use too many calls to validate the current state. **If you wish to change this, after too many calls to the API, Spotify will require a reauthentification and can cause stutter while this happens**