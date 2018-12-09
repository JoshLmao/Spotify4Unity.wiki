Spotify doesn't provide access through their API for adding songs to a queue to be played next. However, Spotify4Unity contains it's own system for queueing songs and maintaining that queue. 

## Properties

> List<Track> QueuedTracks

A list of all tracks that have been added to the queue and are to be played next in this order

## Methods

> void QueueTrack(**Track** t)

Adds the track to the QueuedTracks list