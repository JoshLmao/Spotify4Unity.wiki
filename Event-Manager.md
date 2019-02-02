# Purpose

To make the workflow easier, the plugin comes with an EventManager class, [by Ben D'Angelo](https://gist.github.com/bendangelo/093edb33c2e844c5c73a). 

The EventManager class is mainly used inside [SpotifyService](SpotifyService) and comes with event classes to handle all available events from the service. 

You can also create and use your own events. Simply create a class which will hold your event data. Get a reference to the EventManager from the SpotifyService. Trigger the event. Add listeners to the event (example below)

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

# How to Use

1. Get a reference to SpotifyService
2. Access the EventManager property on the service

* EITHER: Listen to any specific events you need using the Figure 1 code
* OR: Trigger an event using the Figure 2 code

Figure 1.
```
SpotifyService service = GameObject.FindObjectOfType<SpotifyService>();
service.EventManager.AddListener<*EVENT_CLASS_NAME*>(*METHOD_NAME*);

private void *METHOD_NAME*(*EVENT_CLASS_NAME* e)
{
    //Code goes here.
}
```

Figure 2.
```
SpotifyService service = GameObject.FindObjectOfType<SpotifyService>();
service.EventManager.QueueEvent(new *EVENT_CLASS_NAME*());
```
