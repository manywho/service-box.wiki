> [Wiki](Home) ▸ [[How Tos|How-Tos]] ▸ **Listening**

##### Listening

> This page is written for the upcoming box service v3, and it won't work with v1 or v2.

As part of an executing Flow, it can sometimes be useful to wait for a particular object to be updated.

## Configuring your Flow

There's nothing specific about a Flow that can listen to Box objects. Listening can happen at any point, however, Listening is only supported in the following Elements:

- **Database Load**: Load a object from Box and listen to any changes to it.
- **Database Save**: Save a new object into box.
- **Message**: Based on a previously loaded object from Box, listen to any changes to it.
- **Page**: Based on a previously loaded object from Box, listen to any changes to it.

It's important to note that you can only listen to records at the point to register the "listener". Once the Flow proceeds to the next step, it is no longer listening to any further updates.

To add a listener to one of the above elements, you need to add the following JSON to the Map Element:

```json
"listeners": [
    {
      "developerName": "Hello",
      "serviceElementId": "18211a13-71b9-4e21-8d32-299027f5ab13",
      "listenerType": "FILE.DOWNLOADED",
      "valueElementToReferenceForListeningId": {
        "id": "028493b1-cb65-4724-8094-5e0997f4e6e1",
      },
      "attributes": null
    }
  ]
``` 


Where the properties are as follows:

Property | Type | Description
-------- | ---- | -----------
developerName | String | A memorable name for this listener so you can identify it easily in your Flow model.
serviceElementId | String: GUID | The unique identifier for the Box Service in your tenant. You can get this by querying the Service API (api/draw/1/element/service?filter=) and locating the "id" property of the Box Service.
listenerType | String | Please check list below.
valueElementToReferenceForListeningId | String: GUID | The unique identifier for the object Value loaded from Box. In order for the listener to work, you must have first populated an object Value from Box. You can then use this at any time to listen to that object. You can get the list of Values in your tenant by querying the Value API (api/draw/1/element/value?filter=substringof(developername, 'the name of my value') and locating the "id" property of the appropriate Value.
attributes | Key/Value pairs | Additional attributes that can help the Service make decisions about how best to execute the listener. This allows developers to extend our metadata as needed.

##  Supported listeners:
(/) working
(x) not working
(?) supported in box, but not tested
(-) not supported in box

||Trigger    	|File  |Folder |webhook_target_type |
| ------------- |------ | ----- | -----------------|
|FILE.UPLOADED  |(-)    |(?)     | |     
|FILE.PREVIEWED |(?)    |(?)     | |   
|FILE.DOWNLOADED|(/)    |(?)     |file   |
|FILE.TRASHED   |(?)    |(?)     | |
|FILE.DELETED   |(?)    |(?)     | |
|FILE.RESTORED  |(?)    |(?)     | |
|FILE.COPIED    |(?)    |(?)     | |
|FILE.MOVED     |(?)    |(?)     | |
|FILE.LOCKED    |(?)    |(?)     | |
|FILE.UNLOCKED  |(?)    |(?)     | |
|COMMENT.CREATED|(?)    |(?)     | |
|COMMENT.UPDATED|(?)    |(?)     | |
|COMMENT.DELETED|(?)    |(?)     | |
|TASK_ASSIGNMENT.CREATED|(/)    |(?)     |task_assignments |
|TASK_ASSIGNMENT.UPDATED|(/)    |(?)     |task_assignments |
|METADATA_INSTANCE.CREATED|(?)    |(?)     | |
|METADATA_INSTANCE.UPDATED|(?)    |(?)     | |
|METADATA_INSTANCE.DELETED |(?)    |(?)     | |
|FOLDER.CREATED|(-)    |(?)     | |
|FOLDER.DOWNLOADED|(-)    |(?)     | |
|FOLDER.RESTORED|(-)    |(?)     | |
|FOLDER.DELETED|(-)    |(?)     | |
|FOLDER.COPIED|(-)    |(?)     | |
|FOLDER.MOVED|(-)    |(?)     | |
|WEBHOOK.DELETED|(-)  |(-)     | |
