The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* Requests - sending data to server
* Listeners - receiving responses

##Requests

All of the methods listed below are non-static members of the DataspinManager class and should be called like Dataspin.Instance.MethodName(). These methods can be called in any C# or Javascript script. The DataspinManager class will only be recognized by Javascript scripts if DataspinManager.cs exists in the Plugins/Dataspin folder

DataspinManager class exposes following methods:
```
RegisterUser(string name = "", string surname = "", string email = "");
```
Registers an user, parameters name, surname and mail are optional. 



