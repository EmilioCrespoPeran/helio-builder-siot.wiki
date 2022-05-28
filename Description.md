When we get data from somewhere, sometimes we want to process it before execute some task with them such as saving in a database, validate their schema, and soon. This is the aim for action directive: to perform some different tasks with the gathered data when it arrives. 

Thanks to FreeMarker template system, we can write a flow of action directives in order to perform multiple task with the gathered data because each action type executes a simple task.

There is a wide tasks to be performed with the action directive and each of them needs different configuration but this directive only needs the following parameters to build them:

| Parameter name | Restricction | Description |
| - | - | - |
| **type** | Mandatory | Describes the action to perform. See the action types accepted. |
| **data** | Optional | Value to send by the action directive. |
| **configuration** | Optional | Settings to configure for the action directive type to perform the action. |


# Action groups

All actions tasks are classified by three main groups:

* Validators. 
* Requests
* Database. To save data in differents 


# Action types accepted (in process)







