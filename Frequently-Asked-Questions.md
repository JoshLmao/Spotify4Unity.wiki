This page will contain any questions I get asked that I might have missed or not updated in the documentation.

* [General Questions](#General-Questions)
* [Android Questions](#Android)

---

# General Questions

#### "I've imported the package. Where do I start?"

Read the quick setup for your platform [on the home page of the Wiki](Home)

---

#### "I'm getting this error 'The type or namespace name `SpotifyAPI' could not be found. Are you missing an assembly reference?' "

You're missing the Spotify API .NET library .dll's. Make sure you add the latest release and all the necessary .dll's to your project's "/Plugins/" folder

---

#### "I'm getting errors about not being on the correct C# version"

You haven''t set the correct framework version inside Unity. Enter the Project Settings and change the Scripting Runtime Version to use .NET 4.6. [More info here](https://docs.unity3d.com/Manual/ScriptingRuntimeUpgrade.html)

---

#### "I'm recieving this error 'Won't be able to connect to WebAPI since needed information is missing!' "

You are missing required information for the Spotify Service class to work. Make sure you've filled in the  correct Client ID and Secret ID. _[Refer to this page](Setup-and-Authentication)_

---

#### "How do I create a script from scratch to use the SpotifyAPI?"

Check out [this page](Coding-Your-Own-Script) for information on using Spotify API calls

# PC

#### "Authentication doesn't work in my release build. How can I fix it?"

Make sure you're "API Compatibility Level" in "Player Settings" is set to ".NET 4.x" and try again.

# Android

#### "I'm getting "Invalid Redirect Url" when I want to Connect to Spotify. What's wrong?"

Your "Redirect Url" isn't set up correctly. Make sure you have set a redirect url in your Application on your [Spotify Dashboard](https://developer.spotify.com/dashboard/applications) and check that it matches the one in "Android Spotify Service" class