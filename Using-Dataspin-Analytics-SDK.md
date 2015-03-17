The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* [Requests](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#requests) - sending data to server
    + [Register User] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user)
    + [Register Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-device)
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

All of the methods listed below are non-static members of the DataspinManager class and should be called like Dataspin.Instance.MethodName(). These methods can be called in any C# or Javascript script. The DataspinManager class will only be recognized by Javascript scripts if DataspinManager.cs exists in the Plugins/Dataspin folder.

#### DataspinManager class exposes following methods:

#####Register User
`RegisterUser(string name = "", string surname = "", string email = "", string google_plus_id = "", string facebook_id = "", string gamecenter_id = "", bool forceUpdate = false)`

Registers an user, all parameters are optional. Parameter `forceUpdate` indicates whether you would like to update current user data or create new user.  

***

#####Register Device
`RegisterDevice(string notification_id = "")`

Registers a device, parameter `notification_id` is optional and stands for Google Cloud Messaging id, Apple Push Token or whatever is responsible for sending push notifications.

***

#####Start Session
`StartSession()`

Starts session.

***

#####Register Custom Event
`RegisterCustomEvent(string custom_event, string extraData = null)`

Sends info about action taken by user to server. Parameter `custom_event` is mandatory and should be events internal id. We'll cover that a bit later. Parameter `extraData` is not necessary and if sent, should be in json format. We recommend creating generic Dictionary and parsing it with MiniJSON.

***

#####Purchase Item
`PurchaseItem(string item_name, int amount = 1)`

Purchases desired item. Parameter `item_name ` is mandatory and should be equal to item name. `Amount` is optional, default is 1. Use it when user buys more than one item at once.

***

#####Get Items
`GetItems()`

Starts request asking for all items available on Dataspin platform. When data is received, event `<List<DataspinItem>> OnItemsRetrieved` will be fired.


#####Get Custom Events
`GetCustomEvents()`

Starts request asking for all custom events available on Dataspin platform. When data is received, event `<List<DataspinCustomEvent>> OnCustomEventListRetrieved` will be fired.


##Listeners

When data is received from server, `DataspinManager` fires an event containing all important data. To receive that data, we must subscribe to these callbacks. 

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

#### DataspinManager exposes following events:

#####On User Registered
`public static event Action<string> OnUserRegistered;`

Fired when user is registered succesfully. Contains Dataspin user_uuid.

***

#####On Device Registered
`public static event Action<string> OnDeviceRegistered;`

Fired when device is registered succesfully. Contains Dataspin device_uuid.

***

#####On Session Started
`public static event Action OnSessionStarted;`

Fired when session is started.

***

#####On Event Registered
`public static event Action OnEventRegistered`

Fired when event has been registered succesfully.

***

#####On Item Purchased
`public static event Action<DataspinItem> OnItemPurchased`

Fired when item has been purchased succesfully. Contains just purchased `DataspinItem`.

***

#####On Items Retrieved
`public static event Action<List<DataspinItem>> OnItemsRetrieved`

Fired when items list has been fetched from server. Contains List with `DataspinItem`s available for purchase.

***

#####On Custom Events Retrieved
`public static event Action<List<DataspinCustomEvent>> OnCustomEventsRetrieved;`

Fired when custom events list has been fetched from server. Contains List with `DataspinCustomEvent`s.

***

#####On Error Occured
`public static event Action<DataspinError> OnErrorOccured;`

Fired when something went wrong with client<->server communication. Contains DataspinError with all information about error.

***