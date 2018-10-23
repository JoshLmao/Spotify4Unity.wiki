# FAQ

This page will contain any questions I get asked that I might have missed or not updated in the documentation.

---

#### "I've imported the package. Where do I start?"

Read the quick setup [on the home page of the Wiki](Home)

---

#### "I'm getting this error 'The type or namespace name `SpotifyAPI' could not be found. Are you missing an assembly reference?' "

You're missing the Spotify API .NET library .dll's. Make sure you add the latest release and all the necessary .dll's to your project's "/Plugins/" folder

---

#### "I'm recieving this error 'Won't be able to connect to WebAPI since needed information is missing!' "

You are missing required information for the Spotify Service class to work. Make sure you've filled in the  correct Client ID and Secret ID. _[Refer to this page](Setup-and-Authentication)_
