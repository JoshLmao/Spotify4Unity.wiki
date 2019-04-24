iOS support comes with v1.4 of Spotify4Unity. However, iOS comes with more setup than Android but isn't complicated.

You still need to have a custom app scheme and custom redirect url. **Your Scheme MUST BE LOWER CASE.** Examples below

* **Application Scheme:** "spotify4unityscheme"
* **Redirect url suffix:** "oauth/callback/spotify/"

In this example, I would need to add **"spotify4unityscheme://oauth/callback/spotify/"** as a redirect url inside my [Spotify Dashboard](https://developer.spotify.com/dashboard/) like so

![](https://i.imgur.com/8v92L8N.png)

## Steps

1. Switch your Build Settings to iOS
2. Open your Player Settings and under **"Other Settings"**, find the **"Supported URL Schemes"** property. Insert your **Scheme** here
![Setting the Supported URL Schemes property](https://i.imgur.com/Sqk1UTA.png)
3. Create a new file at the path **"/Assets/Plugins/iOS/"** called **"Spotify4UnityDelegate.mm"**
4. Open the file with any text editor. Copy and paste the code from any of the options below into your file.
    - From below [Spotify4UnityDelegate.mm](#spotify4unitydelegatemm)
    - From "../Spotify4Unity/Plugins/iOS/ExampleSpotify4UnityDelegate.txt"
    - From [ios_auth/Spotify4UnityDelegate.mm](https://github.com/JoshLmao/Spotify4Unity/blob/master/ios_auth/Spotify4UnityDelegate.mm)
5. Create another file in **"Assets/Plugins/iOS/"** called **"link.xml"**
    - **Note:** This file can be places anywhere. Also, if you have another **"link.xml"**, Unity will merge both for you
6. Open the file with any text editor. Copy and paste the code from any of the options below into your file
    - From below [Link.xml](#linkxml)
    - From "../Spotify4Unity/Plugins/iOS/ExampleLink.txt"
    - From [ios_auth/link.xml](https://github.com/JoshLmao/Spotify4Unity/blob/master/ios_auth/link.xml)
7. Import the [Json.NET](https://assetstore.unity.com/packages/tools/input-management/json-net-for-unity-11347) package from the Asset Store
    - **WHEN IMPORTING**, only import the **"AOT"** folder of the asset since we only need that one.
8. Click on the imported **"JsonDotNet/Assemblies/AOT/Newtonsoft.json"** and select the "Include Platforms" to be for iOS only
![Json.NET for Unity - Only tick iOS](https://i.imgur.com/szrf8Uo.png)
9. Set the **"Platform"** property of the **"MobileSpotifyService"** to be iOS
10. Set your **"Scheme"** and **"Redirect URL Suffix"** to yours on the **"MobileSpotifyService"**
    - The Scheme and Redirect URL suffix get combined into "Scheme://RedirectURLSuffix". This should match the Redirect URL in your Spotify Dashboard

That's all it takes. A couple of simple changes. If you need any help, feel free to ask me over on Twitter 😉 [@JoshLmao](https://twitter.com/JoshLmao)

---

### Spotify4UnityDelegate.mm

```
/*	Spotify4Unity - iOS Bridge
	https://github.com/JoshLmao/Spotify4Unity
*/
#import "UnityAppController.h"

@interface Spotify4UnityDelegate : UnityAppController
@property (nonatomic, copy) NSString* gameObjectName;
@property (nonatomic, copy) NSString* methodName;
- (void) configure: (const char*) gameObjName: (const char*) methodName;
@end

// Set Spotify4UnityDelegate to be the loaded UnityAppController
IMPL_APP_CONTROLLER_SUBCLASS(Spotify4UnityDelegate)

@implementation Spotify4UnityDelegate

// Override the openURL method to send the url and parameters to Spotify4Unity service
-(BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<UIApplicationOpenURLOptionsKey,id> *)options
{
    const char *URLString = [url.absoluteString UTF8String];
    const char *GameObjString = [_gameObjectName cStringUsingEncoding:NSASCIIStringEncoding];
    const char *MethodNameString = [_methodName cStringUsingEncoding:NSASCIIStringEncoding];
    UnitySendMessage(GameObjString, MethodNameString, URLString);
    
    return [super application:app openURL:url options:options];
}

// Sets the deep link callback to be sent to this specific game object and method
- (void) configure: (const char*)gameObjName: (const char*)methodName 
{
	_gameObjectName = CreateNSString(gameObjName);
	_methodName = CreateNSString(methodName);
}

NSString* CreateNSString(const char* str)
{
	if(str)
		return [NSString stringWithUTF8String: str];
	else
		return [NSString stringWithUTF8String: ""];
}

@end

extern "C" {
	// Delegate the method down to the appDelegate class
	void configure(const char* gameObjName, const char* methodName) {
		Spotify4UnityDelegate *appDelegate = (Spotify4UnityDelegate *)[UIApplication sharedApplication].delegate;
		[appDelegate configure: gameObjName: methodName];
	}	
}
```

### link.xml

```
<!-- Spotify4Unity - link.xml 
     https://github.com/JoshLmao/Spotify4Unity -->
<linker>
  <!-- Make sure Unity doesn't strip the constructors for the SpotifyAPI Models otherwise will have problems parsing -->
  <assembly fullname="SpotifyAPI.Web">
    <namespace fullname="SpotifyAPI.Web.Models" preserve="all" />
  </assembly>
</linker>
```