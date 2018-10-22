# Purpose

The ExampleDevicesController is an example of how users can change their current active Spotify playback device

The control can:
- Display all available Spotify devices in alphabetical order, showing the active one first
- Can change the active Spotify device

![ExampleDevicesControllerImage](https://imgur.com/pk7ft3j.png)

# Customization

The script can be used on any prefab, however the script requires a few things to function and work. **The script doesn't require you to have all of these, if you want only some of the functionality.**

* Device Prefab - Prefab of one element to represent the device
* Resize Canvas - The canvas that will be resized to hold all prefabs. Usually the same as the "List Parent" _//May change to remove this element and use the ListParent in the future_
* Scroll Rect - The rect that holds the parent canvas for all elements.
* Ui Spacing Y - The amount of pixels between each list's row
* Active Device Color - The active device text & icon foreground color
* Inactive Device Color - The foreground color of the other inactive Spotify devices

![ExampleDevicesController Inspector Customization Image](https://imgur.com/cjWNvVP.png)