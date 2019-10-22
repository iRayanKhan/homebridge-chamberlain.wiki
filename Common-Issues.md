# Common Issues

 1) ```Each device returns 2 or more ID's, and crashes.```
To fix this, try out each of the ID's displayed, in your ```config.json``` file, until it works. This is caused due to the API registering another component that is not a garage.

2) ``` HTTP 500 Error//No Controllable Devices Found OR "No Response" in Home App.```
This issue is caused due to an API change. If you encounter this please report it immediately with your log output. To fix this issue, wait until an update is released for the plugin with the new API.

3) ```An error occurred while processing the request.,"description":"Server Error"}```
This issue is either caused by an API change (refer to issue above), Request not sending, or more commonly your DeviceID either changed or was entered incorrectly. 

4) ```Compatibility```
I currently have a LiftMaster garage and this plugin works with it. Any garage that supports MyQ will work with this plugin.