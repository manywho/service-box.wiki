> [Wiki](Home) ▸ [[How Tos|How-Tos]] ▸ **Launch a ManyWho Flow from Box**

## Launch a ManyWho Flow from Box

> This page is written for the upcoming box service v3, and it won't work with v1 or v2.

You can add this Flow as a Listener, using the menu of the ManyWho App. 

### Simple (Without using Metadata)

Click in the three point link of some file, and then in the sub-menu - More - Actions - Launch ManyWho Flow(directly). In the  ManyWho Flow Uri add the uri of the flow, in the "Event Trigger" the name of once of the supported triggers for file. Click in Okay.

> your ManyWho Flow Uri should look like this:
> https://flow.manywho.com/67204d5c-6022-474d-8f80-0d576b43d02d/play/default?flow-id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&flow-version-id=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
>
> e.g. Event Trigger FILE.DOWNLOADED
>

Click in save


### Using Metadata

You can organize your flow Listener Assignations using Metadata, also with this method you can reuse the configuration with a couple of clicks.

Create a new metadata template (https://app.box.com/master/metadata/templates)
Use a descriptive name for the new metadata (e.g. Send File to Support) and set the status as visible.

Create a new attribute with format Dropdown with name **ManyWho Flow Uri**

- in the options type the flow uri for the flow that you would like to run 

> your ManyWho Flow Uri should look like this:
> https://flow.manywho.com/67204d5c-6022-474d-8f80-0d576b43d02d/play/default?flow-id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&flow-version-id=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy

Create a new attribute with format Dropdown with name **ManyWho Flow Trigger** 

- in the options type the the trigger for the file (e.g. FILE.DOWNLOADED) 

Click in save
 
#### Assign a Metadata Execution Flow to a file
 
Click in the file that you want to initialize the flow, click in info tab and select the Metadata Execution Flow (it is not needed to select ManyWho Flow Uri) close the file.
 
#### Execute the flow defined in the file

Click in the file that have a Metadata Execution Flow assigned (e.g. Send File to Support), click in the three point link and then in the sub-menu More Actions select Launch ManyWho Flow.


##  Creating the flow target:

When the file or folder trigger the webhook, your target flow will be called. The target flow will receive two inputs, "Box Target Item Type" and "Box Target Item ID". The "Box Target Item ID" is the id of the item that have triggered the event, while the "Box Target Item Type" is the type of item that have triggered the event. These values need to be defined in your flow as String and the Access need to be Input. The way that you build the target flow is the same if you choose to use Metadata or you don't use it.

Trigger Supported:

✔ supported by ManyWho

✘ not supported by ManyWho at the moment

❓ supported in box, but not tested

❎ not supported in box


|Trigger    	|File  |Folder |webhook-target-type |
| ------------- |------ | ----- | -----------------|
|FILE.UPLOADED  |❎    |❓     | |     
|FILE.PREVIEWED |✔    |❓     |file |   
|FILE.DOWNLOADED|✔    |❓     |file |
|FILE.TRASHED   |✘    |❓     | |
|FILE.DELETED   |✘    |❓     | |
|FILE.RESTORED  |❓    |❓     | |
|FILE.COPIED    |✔    |❓     |file |
|FILE.MOVED     |✔    |❓     |file |
|FILE.LOCKED    |❓    |❓     | |
|FILE.UNLOCKED  |❓    |❓     | |
|COMMENT.CREATED|✘    |❓     | |
|COMMENT.UPDATED|✘    |❓     | |
|COMMENT.DELETED|✘    |❓     | |
|TASK_ASSIGNMENT.CREATED|✔    |❓     |task_assignments |
|TASK_ASSIGNMENT.UPDATED|✔    |❓     |task_assignments |
|METADATA_INSTANCE.CREATED|❓    |❓     | |
|METADATA_INSTANCE.UPDATED|❓    |❓     | |
|METADATA_INSTANCE.DELETED |❓    |❓     | |
|FOLDER.CREATED|❎    |❓     | |
|FOLDER.DOWNLOADED|❎    |❓     | |
|FOLDER.RESTORED|❎    |❓     | |
|FOLDER.DELETED|❎    |❓     | |
|FOLDER.COPIED|❎    |❓     | |
|FOLDER.MOVED|❎    |❓     | |
|WEBHOOK.DELETED|❎  |❎     | |




