This document will walk you through a basic Dataspin Analytics SDK integration. It is divided into the following sections:

* [Download and Installation](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#download-and-installation)
    + [Installing the Unity plugin](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#installing-the-unity-plugin)
    + [Dataspin Analytics SDK and the Unity](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#dataspin-analytics-sdk-and-the-unity)
* [Basic Requests and response handling](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#basic-requests-and-response-handling)
    + [Registering User and Device](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#registering-user-and-device)
    + [Starting Session](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#starting-session)


***

##Download and Installation

Download `Dataspin.unitypackage` here:

[Dataspin-Unity-Plugin.unitypackage](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/archive/master.zip)

By downloading Dataspin Analytics SDK, you agree to our Developer Terms of Use.

###Installing the Unity plugin

If you've downloaded the entire Dataspin Analytics SDK Unity plugin via direct download or via github, you'll see the following directory structure:

![Dataspin Unitypackage](http://i62.tinypic.com/2s9973k.png)

When you import that package, make sure every item is checked before you click "Import" on the bottom right.

`Note: If you don't need examples, you can remove / don't need to import the following folders:`
+ /uGUI/
+ /Plugins/UI/
+ /Dataspin/Example/

If you are using Dataspin Analytics SDK make sure that you imported DataspinNativeHelper and include following lines in your AndroidManifest.xml file:
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" /> 
```

GET_ACCOUNTS permisssion is optional. If provided plugin will catch user's email for you.

###Dataspin Analytics SDK and Unity

After these files have been imported into your project, you need to drag and drop `Dataspin/DataspinManager.prefab` into the Hierarchy of your game's first scene in the Unity IDE as shown in the image below:

![Dataspin Project View](http://i57.tinypic.com/2lvl9gi.png)

Select DataspinManager prefab in Hierarchy, take a look at the Inspector, and set the parameters on the prefab for the `DataspinManager.cs` script. 

![Dataspin Prefab Coniguration](http://i58.tinypic.com/35kjwgw.jpg)

+ Client Name is basically your subdomain name. If you log into your Dataspin console, your client_name should be in the url, eg. imawesomeclient.dataspin.io
+ API Key/App Secret can be obtained from the Dataspin Console in the game setup section
+ App Version - self-explanatory, must first be set in the Dataspin Console. If it hasn't been set, requests will not work.

***

##Basic requests and response handling

This section will walk you through how to make requests and listen to responses with Dataspin Analytics SDK.

All of the methods listed below are non-static members of the DataspinManager class and should be named in the following pattern: DataspinManager.Instance.MethodName(). These methods can be called in any C# or Javascript script. The DataspinManager class will only be recognized by scripts if DataspinManager exists in the Dataspin/Scripts folder, which will happen by default when you import the Dataspin Analytics SDK assets.

###Registering User and Device

For all user's purchases, events and actions to be registered, first we need user and device in the Dataspin database. You simply need to insert the following and specify the relevant parametres: 

`DataspinManager.Instance.RegisterUser(string name = "", string surname = "", string email = "", string google_plus_id = "", string facebook_id = "", string gamecenter_id = "");`

Ex.

`DataspinManager.Instance.RegisterUser("John", "Appleseed", "john@ds.io");`

or just 
`DataspinManager.Instance.RegisterUser();`

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle.**

As soon as a user gets registered, their device needs to be registered too. To do that, we need to know when the user was successfully registered and fire `void DataspinManager.Instance.RegisterDevice(string notification_id = "", string carrier_name = "")`.

If you are using Android, you can leave carrier_name parameter blank, the native Android plugin will catch that for you.

To register device, you need to subscribe for `Action<string> DataspinManager.OnUserRegistered`. It's very simple:
    
    using Dataspin;
    private void OnEnable() {
        DataspinManager.OnUserRegistered += OnUserRegistered;
    }
    
    private void OnDisable() {
        DataspinManager.OnUserRegistered -= OnUserRegisered;
    }
    
    private void OnUserRegistered(string player_uuid) {
        Debug.Log("OnUserRegistered");
        DataspinManager.Instance.RegisterDevice(<GCM_ID or APN>);
    }

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle after registering user and before starting session**

###Starting Session
As soon as user and device are registered we can start session: 
```
using Dataspin;
...
private void OnEnable() {
    DataspinManager.OnDeviceRegistered += OnDeviceRegistered;
}
private void OnDisable() {
    DataspinManager.OnDeviceRegistered -= OnDeviceRegistered;
}
private void OnDeviceRegistered(string device_uuid) {
    DataspinManager.Instance.StartSession();
}
```

From now on the server is recording session data and we can move on to other requests.

## Next: [Using Dataspin Analytics SDK](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK)