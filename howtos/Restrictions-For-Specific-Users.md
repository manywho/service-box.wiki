> [Wiki](Home) ▸ [[How Tos|How-Tos]] ▸ **Restrictions For Specific Users**

##### Restrictions For Specific Users

How to allow only some specific users to access the flow?

1- Create a flow and select Box Service for Authentication
2- In the access section select "Any user that can login with the selected identity service can run this flow"
3- create the flow

Using the api get the flow that you have created with the command GET api/draw/1/flow/{flow.id} (usually you will not know the flow.id but you can use this command to find it GET api/draw/1/flow?filter=)

Copy the Response in the request, the request authorization will look like the follow:
  

````
{
    ...
    "authorization": {
           "serviceElementId": "0d8e1234-1234-1234-12345-2d4e11d51234",
           "globalAuthenticationType": "ALL_USERS",
           "streamBehaviourType": "NONE",
           "groups": null,
           "users": null,
           "locations": null
    }
    ...
}
````

modify globalAuthenticationType to

````
    "globalAuthenticationType": "SPECIFIED",
````

modify users to (where 123456789 is the id of the account of the user that we would like to provide access)

````
    "users: "[
        {
            "authenticationId": "123456789",
            "attribute": "accountId",
            "runningUser": false,
            "attributeLabel": null,
            "friendlyName": null,
            "developerSummary": null,
            "serviceElementId": null
    }
],
````

Make a POST to api/draw/1/flow with the modification request.
After these changes the user 123456789 will be the only one in have access to run your flow.
