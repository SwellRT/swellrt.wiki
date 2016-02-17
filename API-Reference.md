

- [SwellRT.registerUser](#swellrtregisteruser)
- [SwellRT.startSession](#swellrtstartsession)
- [SwellRT.stopSession](#swellrtstopsession)
- [SwellRT.openModel](#swellrtopenmodel)
- [SwellRT.createModel](#swellrtcreatemodel)
- [SwellRT.closeModel](#swellrtclosemodel)
- [SwellRT.query](#swellrtquery)


### SwellRT.registerUser (deprecated)


**Syntax**: SwellRT.registerUser(`serverUrl`, `user`, `password`, `onSuccess`, `onFailure`)


Create a new user in a SwellRT server. 

| Parameter   | Description |
| :---------- | :---------- |
| `serverUrl` | URL to the server including protocol (http or https) and port. Example: *http://demo.swellrt.org*. |
| `user`      | User name with syntax *name[@domain]*. If domain is not specified, the server's SwellRT domain will be used. |
| `password`  | User password. |
| `onSuccess` | `function(user:String)` callback function receiving the full user name. |
| `onFailure` | `function(e:String)`callback function receiving the error code: `INVALID_USERNAME_EXCEPTION`, `SERVICE_EXCEPTION`   |


If the request can't be sent to the server a `REQUEST_EXCEPTION` is thrown.




### createUser

**SwellRT.createUser**(`serverURL`, `parameters`, `onComplete`)

Create a new user account.

```
SwellRT.createUser("http://swellrt.mydomain.net",

    // Parameters

    {
        id: "elvis",            // (Required) the user id for SwellRT
        password: "_password_", // (Optional)
        email: "elvis@mydomain.net", // (Optional) an email address
        locale: "en_EN",             // (Optional) the locale
        avatar_data: "data:image/png;base64,iVBORw0K (...)", // (Optional) a Base64 image 
        
    },

    // onComplete callback

    function(res) {

        if (res.error) {

            if (res.error == "ACCOUNT_ALREADY_EXISTS") {

            }

            console.log(error);

        } else if (res.data) {

           // data.avatar_url = (relative path) '/swell/account/elvis/avatar/<filename>.png'
           // data.email
        }

    });
```

**Error Codes**: `"ACCOUNT_ALREADY_EXISTS"`, `"ACCOUNT_ID_WRONG_SYNTAX"`,`"INVALID_EMAIL_ADDRESS"`




### updateUserProfile

**SwellRT.updateUserProfile**(`parameters`, `onComplete`)

Update the profile data of the current logged in user. To change the user's password see the `setPassword(...)` function.

```
SwellRT.updateUserProfile(

    // Parameters

    {
        email: "elvis@mydomain.net", // (Optional) an email address
        locale: "en_EN",             // (Optional) the locale
        avatar_data: "data:image/png;base64,iVBORw0K (...)", // (Optional) a Base64 image 
        
    },

    // onComplete callback

    function(res) {

        if (res.error) {

            console.log(error);

        } else if (res.data) {

           // data.avatar_url = (relative path) '/swell/account/elvis/avatar/<filename>.png'
           // data.email
        }

    });
```

**Error Codes**: `"INVALID_EMAIL_ADDRESS"`


### getUserProfile

**SwellRT.getUserProfile**(`onComplete`)

Gets the profile data from the current logged in user.

```
SwellRT.getUserProfile(
    
    // onComplete callback

    function(res) {

        if (res.error) {

            console.log(error);

        } else if (res.data) {

           // data.avatar_url 
           // data.email
           // data.locale 

        }

    });

```


### SwellRT.startSession

**Syntax**: SwellRT.startSession(`serverUrl`, `user`, `password`, `onSuccess`, `onFailure`)

Starts a new session in the server and opens the communication channel. 
Anonymous sessions can be started using as user the constant `SwellRT.user.ANONYMOUS` and an empty password.
Further API operations can be done as soon as the `onSuccess` callback is invoked.


| Parameter   | Description |
| :---------- | :---------- |
| `serverUrl` | URL to the server including protocol (http or https) and port. Example: *http://demo.swellrt.org*. |
| `user`      | User name with syntax *name[@domain]*. If domain is not specified, the server's SwellRT domain will be used. |
| `password`  | User password. |
| `onSuccess` | `function(session:Object)` callback function receiving the session info. |
| `onFailure` | `function(e:String)`callback function receiving the error code: `ACCESS_FORBIDDEN_EXCEPTION`, `SERVICE_EXCEPTION`   |

If the request can't be sent to the server a `REQUEST_EXCEPTION` is thrown.





### SwellRT.stopSession

**Syntax**: SwellRT.stopSession()

Stops the current user session closing the communications channel and disposing all uncommited data. 

If there is no session already started a `SESSION_NOT_STARTED_EXCEPTION` is thrown.






### SwellRT.openModel

**Syntax**: SwellRT.openModel(`dataModelId`, `onReady`)

Open or create a collaborative data model. 


| Parameter   | Description |
| :---------- | :---------- |
| `dataModelId` | Id of a collaborative data model. It it doesn't exist it will be created. |
| `onReady` | `function(dataModel:Object)` callback function receiving the collaborative data model object |

A `INVALID_ID_EXCEPTION` is thrown if data model id has a wrong syntax. 

A `NETWORK_EXCEPTION` is thrown if server connection is not available. 

A `SESSION_NOT_STARTED_EXCEPTION` is thrown if no session is already started.

If the operation is refused by the server an exception will be notified as a `SwellRT.events.FATAL_EXCEPTION`. In this case, clients must discard the collaborative data model.





### SwellRT.createModel

**Syntax**: SwellRT.createModel(`onReady`)

Create a new collaborative data model. 

| Parameter   | Description |
| :---------- | :---------- |
| `onReady` | `function(dataModel:Object)` callback function receiving the collaborative data model object |


A `NETWORK_EXCEPTION` is thrown if server connection is not available. 

A `SESSION_NOT_STARTED_EXCEPTION` is thrown if no session is already started.

If the operation is refused by the server an exception will be notified as a `SwellRT.events.FATAL_EXCEPTION`. In this case, clients must discard the collaborative data model.




### SwellRT.closeModel

**Syntax**: SwellRT.closeModel(`dataModelId`)

Close a collaborative data model. Any further operation in the collaborative data model won't be notified to the server. Consider to dispose all references to the collaborative data model.

| Parameter   | Description |
| :---------- | :---------- |
| `dataModelId` | Id of a collaborative data model. |

An `INVALID_ID_EXCEPTION` is thrown if data model id has a wrong syntax, doesn't exist or it is not opened. 

A `SESSION_NOT_STARTED_EXCEPTION` is thrown if no session is already started.



### SwellRT.query

**Syntax**: SwellRT.query(`expresion`, `onSuccess`, `onFailure`)

Query the server for collaborative data models. It only will look up for data models with granted access for the current logged in user.



| Parameter   | Description |
| :---------- | :---------- |
| `expresion` | A mongoDB search query, as JSON object or JavaScript object |
| `onSuccess` | `function(result:Object)` callback function receiving the JSON result object. |
| `onFailure` | `function(e:String)`callback function receiving the error code: `SERVICE_EXCEPTION`   |


A `SESSION_NOT_STARTED_EXCEPTION` is thrown if no session is already started.

A `REQUEST_EXCEPTION` is thrown if the request can't be sent to the server

