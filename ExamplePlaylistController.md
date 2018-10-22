# Purpose

The ExamplePlaylistController display all playlists the user is following or has created.

The control can:

- Display playlist name & playlist creator
- Play a playlist

![PlaylistsImg](https://imgur.com/WSupUzy.png)

# Customization

Like all scripts, this can be customisation or you can create your own and use this script. The elements in the inspector are what can be currently shown. **The script doesn't require you to have all of these, if you want only some of the functionality.**

* Playlist Prefab - A **square** prefab. **REQUIRED: An image, playlist name text, playlist creator text and a button to play**
* List Parent - The parent to hold all of the instantiated prefabs
* Resize Canvas - The canvas that will be resized to hold all prefabs. Usually the same as the "List Parent" _//May change to remove this element and use the ListParent in the future_
* Scroll Rect - The rect that holds the parent canvas for all elements.
* Ui Spacing X - The amount of pixels between each prefab element in a row
* Ui Spacing Y - The amount of pixels between each list's row
* Row Playlist Count - The amount of playlist prefabs on a single row

![Example Playlist Inspector View](https://imgur.com/B6g2vxy.png)