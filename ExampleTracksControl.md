# Purpose

The ExampleTracksControl displays all the saved tracks the user has in Spotify. 

The control can:

- Play any track using the ">" button
- Sort the tracks by "Title", "Artist" & "Album" (Noted by the up or down arrow next to the top column names)

![TracksImg](https://imgur.com/Ioehrso.png)

# Customization

Like all scripts, this can be customisation or you can create your own and use this script. The elements in the inspector are what can be currently shown. The script doesn't require you to have all of these, if you want only some of the functionality.

* Track List Prefab - Prefab of one element in the list
* List Parent - The parent canvas that will contain all prefabs
* Resize Canvas - The canvas that will be resized to hold all prefabs. Usually the same as the "List Parent" _//May change to remove this element and use the ListParent in the future_
* Scroll Rect - The rect that holds the parent canvas for all elements.
* Ui Spacing Y - The amount of pixels inbetween each element in the list
* Sort By Title Btn - Button to sort by song title. **REQUIRES: Child game object called "Icon" with an Image component**
* Sort By Artist Btn - Button to sort by song artist. **REQUIRES: Child game object called "Icon" with an Image component**
* Sort By Album Btn - Button to sort by song album. **REQUIRES: Child game object called "Icon" with an Image component**

![Saved Tracks Inspector View](https://imgur.com/xS2KKS6.png)