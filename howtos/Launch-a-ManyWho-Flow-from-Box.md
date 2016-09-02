> [Wiki](Home) ▸ [[How Tos|How-Tos]] ▸ **Launch a ManyWho Flow from Box**

## Launch a ManyWho Flow from Box

> This page is written for the upcoming box service v3, and it won't work with v1 or v2.

### Add a ManyWho Flow as a listener

This process allow you to add a flow as a listener for the new box webhooks v2.

Create a new metadata (https://app.box.com/master/metadata/templates)
Use a descriptive name for the new metadata (e.g. Send File to Support) and set the status as visible.

Create a new attribute with format Dropdown with name **ManyWho Flow Uri** (this will be the flow that will be executed, you can add an input webhook-target-type and webhook-target-id to have more information about the item that trigger the flow ). 

- in the options type the flow uri for the flow that you would like to run 

> your ManyWho Flow Uri should look like this:
> https://flow.manywho.com/67204d5c-6022-474d-8f80-0d576b43d02d/play/default?flow-id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&flow-version-id=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy

Create a new attribute with format Dropdown with name **ManyWho Flow Trigger** 

- in the options type the the trigger for the file (e.g. FILE.DOWNLOADED) 

Click in save
 
### Assign a Metadata Execution Flow to a file
 
Click in the file that you want to initialize the flow, click in info tab and select the Metadata Execution Flow (it is not needed to select ManyWho Flow Uri) close the file.
 
### Execute the flow defined in the file

Click in the file that have a Metadata Execution Flow assigned (e.g. Send File to Support), click in the three point link and then in the sub-menu More Actions select Launch ManyWho Flow.

### Run the flow without use of webhooks

If you need to run directly the flow without the use of webhooks you can do exactly the same as above but without create the **ManyWho Flow Trigger** in the metadata.
This will execute the flow but without create any trigger in box.




##  Supported Triggers for flows:

The target flow will receive two inputs, webhook-target-type and webhook-target-id. 
The webhook-target-id is the id of the item that have triggered the event, while the webhook-target-type is the type of item that have triggered the event.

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




