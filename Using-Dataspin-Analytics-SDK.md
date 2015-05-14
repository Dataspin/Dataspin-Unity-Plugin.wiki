The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* [Requests](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#requests) - sending data to server
    + [Register User] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user)
    + [Register Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-device)
    + [NEW! Register User and Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user-and-device)
    + [Start Session] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#start-session)
    + [Register Custom Event] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-custom-event)
    + [Purchase Item] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#purchase-item)
***

##Requests

All the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: like Dataspin.Instance.MethodName(). These methods can be called from any Swift classes. 

All Dataspin methods pattern looks like this:
```swift
import DataspinSDK

DataspinManager.Instance.FunctionCall(parameters: parameters) { (error) in 
     if(error) {
     	// There was an error while executing connection
     }
     else {
     	//Everything worked fine, process.
     }
}
```
#### DataspinManager class exposes the following methods:

#####Start SDK
`Start(domainLabel.text, apiKey: apiKeyLabel.text, debugMode: debugSwitch.on, appVersion: appVersionLabel.text)`

Initializes Dataspin library and starts Dataspin service. It is necessary to call this function before anything else. 


#####Register User
`RegisterUser(userName: nameLabel.text!, surname: surnameLabel.text!, email: emailLabel.text!, facebookId: facebookIdLabel.text!, gamecenterId: gamecenterIdLabel.text!, forceUpdate: forceUpdateSwitch.on)`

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

Sends info about any action taken by user. The `custom_event` parameter is mandatory and you should fill out this field with event internal id. The `extraData` parameter is optional and if sent, should be in the json format. We recommend creating a generic Dictionary and parsing it with MiniJSON.

***

#####Purchase Item
`PurchaseItem(string item_name, int amount = 1)`

Purchases a desired item. The `item_name ` parameter is mandatory and should be the same as item name. `Amount` is optional, use it when user buys more than one item at the same time, default is 1.

***

#####Get Items
`GetItems()`

Starts request for the list of all items available on Dataspin. When data is received, event `<List<DataspinItem>> OnItemsRetrieved` will be fired.
