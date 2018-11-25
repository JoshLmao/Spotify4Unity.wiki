# ItemsControlBase<T>

# Purpose

This helper class is designed for creating and populating **a vertical** list in UI. When inheriting this, _T_ should be your custom data object you want to use to populate the list. An example of how to use this class can be found in the [_ExampleTracksController_](ExampleTracksControl) script

# Properties

* _GameObject_ m_prefab - The prefab to use that represents one element in the list
* _RectTransform_ m_resizeCanvas - The Rect that will hold all instantiated prefabs and will also be used to resize it's height to show all liste elements
* _ScrollRect_ m_scrollRect - The ScrollRect that will control scrolling for the list
* _float_ m_uiSpacingY - The amount of pixels inbetween each prefab element
* _bool_ m_optimiseList - Should the list be optimized (by disabling each element that isn't visible to the user)
* _MovementType_ m_scrollType - The type of movement for the ScrollRect

# Override Methods

* UpdateUI(_List<ListElementT>_ dataList)

The main method used to populate the list. **Shouldn't be overridden unless you want to completly rewite it** 🤷‍♂️

* SetPrefabInfo(_GameObject_ instantiatedPrefab, _T_ data)

Overriding this method to set each UI element to it's associated data type. _GameObject_ is the current _GameObject_ element in the list. _T_ data is the custom data object for that element.

* OnUIUpdateFinished()

Empty callback method for when all of the list has finished updating. Can be used and overridden