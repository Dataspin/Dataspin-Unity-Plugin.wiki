The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* [Requests](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#requests) - sending data to server
    + [Register User] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user)
    + [Register Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-device)
    + [NEW! Register User and Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user-and-device)
    + [Start Session] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#start-session)
    + [Register Custom Event] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-custom-event)
    + [Purchase Item] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#purchase-item)
* [Listeners](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#listeners) - receiving responses from server
    + [Example](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#example)
    + [On User Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-user-registered)
    + [On Device Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-device-registered)
    + [On Session Started](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-session-started)
    + [On Event Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-event-registered)
    + [On Item Purchased](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-item-purchased)
    + [On Items Retrieved](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-items-retrieved)
    + [On Custom Events Retrieved](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-custom-events-retrieved)
    + [On Error Occurred](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-error-occured)

***

##Requests

All the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: like Dataspin.Instance.MethodName(). These methods can be called from any C# or Javascript script classes. The DataspinManager class will only be recognized by Javascript scripts if DataspinManager.cs exists in the Plugins/Dataspin folder.

#### DataspinManager class exposes the following methods:

#####Register User
`RegisterUser(string name = "", string surname = "", string email = "", string google_plus_id = "", string facebook_id = "", string gamecenter_id = "", bool forceUpdate = false)`

Registers a user, all parameters are optional. With `forceUpdate` you choose whether to update current user data or create a new user.  

***

#####Register Device
`RegisterDevice(string notification_id = "", string ad_id = "")`

Registers a device, the `notification_id` parameter is optional and stands for Google Cloud Messaging id, Apple Push Token or whatever is responsible for sending push notifications.

***

#####Register User and Device
`RegisterUserAndDevice(string name = "", string surname = "", string email = "", string google_plus_id = "", string facebook_id = "", string gamecenter_id = "", string notification_id = "", string ad_id = "")`

Registers user and device both at once, all parameters are optional.

***

#####Start Session
`StartSession()`

Starts session.

***

#####Register Custom Event
`RegisterCustomEvent(string custom_event, string extraData = null)`

Sends info about any action taken by user. The `custom_event` parameter is mandatory and you should fill out this field with event internal id. The event internal id is obtained from the console. As for obtaining the list of all events from the console, see below. The `extraData` parameter is optional and if sent, should be in the json format. We recommend creating a generic Dictionary and parsing it with MiniJSON.

***

#####Purchase Item
`PurchaseItem(string item_name, int amount = 1)`

Purchases a desired item. The `item_name ` parameter is mandatory and should be the same as item name. `Amount` is optional, use it when user buys more than one item at the same time, default is 1.

***

#####Get Items
`GetItems()`

Starts request for the list of all items available on Dataspin. When data is received, event `<List<DataspinItem>> OnItemsRetrieved` will be fired.


#####Get Custom Events
`GetCustomEvents()`

Starts request for the list of all custom events available on Dataspin. When data is received, event `<List<DataspinCustomEvent>> OnCustomEventListRetrieved` will be fired.


##Listeners

When data is received from server, `DataspinManager` fires an event containing all relevant data. To receive the  data, you must subscribe to the following callbacks. 

#### Example:
```
using Dataspin;
...
private void OnEnable() {
    DataspinManager.OnSessionStarted += OnSessionStarted;
}

private void OnDisable() {
    DataspinManager.OnSessionStarted -= OnSessionStarted;
}

private void OnSessionStarted() {
    Debug.Log("Session started!");
}
```

#### DataspinManager exposes the following events:

#####On User Registered
`public static event Action<string> OnUserRegistered;`

Fired when user is registered successfully. Contains Dataspin user_uuid.

***

#####On Device Registered
`public static event Action<string> OnDeviceRegistered;`

Fired when device is registered successfully. Contains Dataspin device_uuid.

***

#####On Session Started
`public static event Action OnSessionStarted;`

Fired when session is started.

***

#####On Event Registered
`public static event Action OnEventRegistered`

Fired when event has been registered successfully.

***

#####On Item Purchased
`public static event Action<DataspinItem> OnItemPurchased`

Fired when item has been purchased successfully. Contains `DataspinItem` just purchased.

***

#####On Items Retrieved
`public static event Action<List<DataspinItem>> OnItemsRetrieved`

Fired when the list of items has been fetched from server. Contains list of `DataspinItem`s available for purchase.

***

#####On Custom Events Retrieved
`public static event Action<List<DataspinCustomEvent>> OnCustomEventsRetrieved;`

Fired when the list of custom events has been fetched from server. Contains list of `DataspinCustomEvent`s.

***

#####On Error Occurred
`public static event Action<DataspinError> OnErrorOccured;`

Fired when something went wrong with client<->server communication. Contains DataspinError with all information about the error.

***