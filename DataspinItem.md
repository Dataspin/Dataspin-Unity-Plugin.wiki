DataspinItem and DataspinCustomEvent are special classes created manage the SDK easily.  

* [DataspinItem](https://github.com/Dataspin/Dataspin-Unity-Plugin/wiki/DataspinItem-and-DataspinCustomEvent#dataspinitem)
* [DataspinCustomEvent](https://github.com/Dataspin/Dataspin-Unity-Plugin/wiki/DataspinItem-and-DataspinCustomEvent#dataspincustomevent)

***

## DataspinItem

DataspinItem is a class containing all information about Dataspin item in an easy-to-understand and accessible form.

#### DataspinItem exposes the following methods and fields:

##### Internal Id

`string DataspinItem.InternalId`

Contains item internal ID, which is used to purchase items.

***

##### Full Name

`string DataspinItem.FullName`

Contains item Full Name.

***

##### IsCoinpack

`float DataspinItem.IsCoinpack`

Determines whether item is consumable coinpack or an item/upgrade

***

##### Parameters

`string DataspinItem.Parameters`

Contains all extra parameters about item.

***

##### Price

`bool DataspinItem.Price`

Contains item Price

***

##### JSON

`string DataspinItem.JsonItem `

Gives access to raw JSON form of item.

***

##### ToString()

`public string ToString()`

Returns item info in easy to understand text form.

***

## DataspinCustomEvent 

### DataspinCustomEvent is now deprecated. There is no longer need of fetching events from servers, all events are created on server in realtime. 

DataspinCustomEvent is a class containing all information about Dataspin events in an easy-to-understand and accessible form.

#### DataspinCustomEvent exposes the following methods and fields:

##### Internal Id

`string DataspinCustomEvent.InternalId`

Contains event internal ID, which is used to register events.

***

##### Name

`string DataspinCustomEvent.Name`

Contains event Name.

##### ToString()

`public string ToString()`

Returns event info in easy to understand text form.
***


***