This class is used for helping to create a procedurally generated list within Unity using Unity's layout components, found under Add Component > Layout. This class needs to be inherited from and requires you to give the class for the data list to populate from. For more information, check out ExampleTracksController or ExamplePlaylistsController

# How to use

Before using this, you need to be familiar with Unity's layout components. Check here for more information

### Steps

* Inherit from this class, providing your data class as the generic class
* In the editor, supply all of the different elements needed
    - Prefab: The game object that represents one of your data
    - Resize Canvas: Parent canvas that will be resized to fill the list children
    - Scroll Rect: For controlling scrolling in the list
    - List Limit: A limit to the amount of elements in the list
    - Padding: The X and Y padding between elements
* Fill in the necessary code to get your list. Once done, simple call the UpdateUI(List<T> dataList) method
* Override the SetPrefabInfo(GameObject object, T data) method and provide the code to populate the UI of that object

