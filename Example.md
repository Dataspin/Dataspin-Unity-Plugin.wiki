```
using UnityEngine;
using System.Collections;
using System.Collections.Generic;

using Dataspin; //Include this in order to use Dataspin SDK in your scripts

public class DataspinExample : MonoBehaviour {
	private string user_uuid;

	private void OnEnable() {
		//Listen to all incoming events
		DataspinManager.OnUserRegistered += OnUserRegistered;
		DataspinManager.OnDeviceRegistered += OnDeviceRegistered;
		DataspinManager.OnSessionStarted += OnSessionStarted;
		DataspinManager.OnItemsRetrieved += OnItemsListFetched;
		DataspinManager.OnItemPurchased += OnItemPurchased;
	}

	private void OnDisable() {
		//Unsubscribe when GameObject is deleted or scene changes
		DataspinManager.OnUserRegistered -= OnUserRegistered;
		DataspinManager.OnDeviceRegistered -= OnDeviceRegistered;
		DataspinManager.OnSessionStarted -= OnSessionStarted;
		DataspinManager.OnItemsRetrieved -= OnItemsListFetched;
		DataspinManager.OnItemPurchased -= OnItemPurchased;
	}

	private void Awake() {
		//On Awake we'll register our user
		DataspinManager.Instance.RegisterUser("John", "Surname", "john@domain.com");
	}

	//Function called when OnUserRegistered event is triggered. Contains Dataspin user_uuid
	private void OnUserRegistered(string user_uuid) {
		Debug.Log("User registered! User uuid: "+user_uuid);
		this.user_uuid = user_uuid;
	}

	//Called only when OnDeviceRegistered event is triggered. Contains device_uuid
	private void OnDeviceRegistered(string device_uuid) {
		//As soon as device gets registered, we can start session
		DataspinManager.Instance.StartSession();
	}

	//Called only when session is started = OnSessionStarted event is triggered.
	private void OnSessionStarted() {
		//When session has been started successfully, we can fetch Dataspin Items list
		DataspinManager.Instance.GetItems();
	}

	//This function is called only when OnItemsRetrieved event is triggered.
	private void OnItemsListFetched(List<DataspinItem> itemsList) {
		//We received list on DataspinItems, now we can print them
		foreach(DataspinItem item in itemsList) {
			Debug.Log(item.ToString());
		}

		//We can also try doing that by accessing a public variable of DataspinManager
		foreach(DataspinItem item in DataspinManager.Instance.Items) {
			Debug.Log(item.ToString());
		}

		//Now, let's try buying the first item from the list
		DataspinManager.Instance.PurchaseItem(itemsList[0].FullName);
	}

	//This event is fired when item has been purchased. Contains the DataspinItem just purchased
	private void OnItemPurchased(DataspinItem item) {
		//Congrats, item bought!
		Debug.Log("Just bought "+item.FullName+, "ID: "+item.Identifier+", Amount:"+item.Amount+", Custom parameters: "+item.Parameters);
	}
}
```