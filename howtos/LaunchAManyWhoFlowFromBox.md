> [Wiki](Home) ▸ [[HowTos]] ▸ **Launch a ManyWho Flow from Box**

## Launch a ManyWho Flow from Box

> This page is written for the upcoming box service v3, and it won't work with v1 or v2.

### Configure a Metadata Execution flow

This functionality allow you to execute a flow for a specific file directly from box.

Create a new metadata (https://app.box.com/master/metadata/templates)
Use a descriptive name for the new metadata (e.g. Send File to Support) and set the status as visible.

Create a new attribute with format Dropdown with name *ManyWho Flow Id*. 

- in the options type the flow-id for the flow that you would like to run 

Create a new attribute with format Dropdown with name *Flow Version Id*.
 
- in the options type the flow-version-id for the flow that you would like to run

> Note, how to get flow-id and flow-version-id if your url for the flow looks like this:
> https://flow.manywho.com/67204d5c-6022-474d-8f80-0d576b43d02d/play/default?flow-id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx&flow-version-id=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
>
> *ManyWho Flow Id* is xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx 
>
> *ManyWho Flow Version Id* is yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
 
Click in save
 
### Assign a Metadata Execution Flow to a file
 
Click in the file that you want to initialize the flow, click in info tab and select the Metadata Execution Flow (it is not needed to select flow-id and flow-version-id) close the file.
 
### Assign a Metadata Execution Flow to a file 

Click in the file that have a Metadata Execution Flow assigned (e.g. Send File to Support), click in the three point link and then in the sub-menu More Actions select Launch ManyWho Flow.

> The first time you will be request the ability to read from and write to the file. You can select the option **Don't ask me again for this action** if you don't want to be asked next time.

At this moment you will be able to interact with the flow.


##### Launch a ManyWho Flow from Box - Using Webhooks

This functionality allow you to launch a flow when a webhook v2 is triggered in box.

The configuration is like in the case before but you need to add a new Dropdown with name *ManyWho Flow Trigger* in the metadata.
- in the options type the trigger for the file (e.g. FILE.DOWNLOADED)






