The SpoifyService contains an update loop that runs to monitor the current state of Spotify and help give the correct information. The frequency can be set by the UpdateFrequencyMs property, however I recommend not setting it lower than 250ms. Doing so could cause the consistent playback rate to stutter (which is caused when SpotifyAPI.NET is trying to reauth itself after too many API calls)

## Properties

> int UpdateFrequencyMs = 1000

The amount of milliseconds to update the internal loop to provide consistent updates