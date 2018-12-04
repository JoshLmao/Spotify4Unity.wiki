# Purpose

The ExampleSearchController shows how you can display and use the search functionality of Spotify. The control currently will only return a maximum of 50 results from Artists, Albums, Tracks & Playlists.

Functionality:
- Play a Track
- Play an Album
- Play an Artist
- Displays top 50 results from query

![ExampleSearchController](https://i.imgur.com/rFz6wqy.png)

# Customization

The script can be customized to your needs.

- Max Count - Amount of results to return for each section (**Max: 50**)
- Input - The InputField to use as the text input
- Search Button - The button to use to search after the user has typed their query. If no btn given, will use OnTextChanged event of InputField
- Tracks - The tracks container to handle displaying all Tracks (**READ INFO AT BOTTOM FOR HELP**)
- Artists - Artists container to handle displaying all Artists (**READ INFO AT BOTTOM FOR HELP**)
- Albums - Albums container to handle displaying all Artists (**READ INFO AT BOTTOM FOR HELP**)
- Sort By Popularity - Should the list display in popularity order

The Tracks, Artists and Albums scripts can be changed for your own. Create a new class and inherit from the 
SearchContainer<T> helper class. You'll then need to override **SetPrefabInfo(GameObject prefab, T data)** and set the prefab info yourself