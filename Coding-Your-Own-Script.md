Making your own script from the package couldn't be easier. Since we can't use the traditional Start() method in Unity, you'll need to listen to the "OnConnectedChanged" event to be able to start using the SpotifyAPI. Check below for the code

# How to use

1. Create a new script and inherit from the [SpotifyUIBase](SpotifyUIBase) class
2. Override the **OnConnectedChanged** event
3. Write and if statement to see if e.IsConnected is true
4. Use the **m_spotifyService** property inside SpotifyUIBase to call the API

```
using Spotify4Unity;
using Spotify4Unity.Events;
using UnityEngine;

public class ExampleScript : SpotifyUIBase
{
    // Unable to use because Spotify4Unity 
    // isn't connected to the API
    void Start()
    {
        
    }

    //Event for when the connection to the SpotifyAPI has changed
    protected override void OnConnectedChanged(ConnectedChanged e)
    {
        base.OnConnectedChanged(e);

        if (e.IsConnected)
        {
            // Now connected to the API
            // Able to use API calls and get API information

            SongInfo currentSong = SpotifyService.GetSongInfo();
            Debug.Log($"The current playing song is {currentSong.Title}");
        }
        else
        {
            // Disconnected from the API
        }
    }
}

```