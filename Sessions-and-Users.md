


## Users

SwellRT apps will use the API in behalf of participants

Users have an email-like address belonging to a specific server *e.g. @demo.swellrt.org*

The default domain in SwellRT local servers is *@local.net*. Please see the README.wave and original [Wave protocol](https://people.apache.org/~al/wave_docs/ApacheWaveProtocol-0.4.pdf) for more information.



### Creating new Users (Deprecated! please use [createUser](https://github.com/P2Pvalue/swellrt/wiki/API-Reference#createuser) method)

Use the `registerUser()`method to create new accounts in a SwellRT server.


```
SwellRT.registerUser("http://demo.swellrt.org, "myuser", "password",

    function(user) {

        // Success Callback

        console.log("Created new user ");
    },

    function(error) {

        // Error Callback

        console.log("Error creating new user "+s);
     }

    );
```

In that example, the whole user account name will be *mysuer@demo.swellrt.org*. The API appends automatically the server's domain to each new user name.

## Sessions

Sessions are user-authenticated connections to a SwellRT server. API operations with collaborative data models must be performed within a session.

![](https://github.com/P2Pvalue/swellrt/wiki/session-flow.png)


Start a session in the SwellRT Server providing the participant's credentials.
```
  SwellRT.startSession("http://demo.swellrt.org", "myuser", "password",

      function(sessionInfo) {

        // Success Callback

      }, function(error) {

        // Failure Callback

      });
};

```

To stop the session and to get disconected from the server use the `stopSession()` method.

```
 SwellRT.stopSession();
```

### Anonymous Sessions

To start an anonymous sessions use the user *SwellRT.user.ANONYMOUS* and empty password. The session will be valid during the browser session.

```
  SwellRT.startSession("http://demo.swellrt.org", SwellRT.user.ANONYMOUS, "", ...

```


## Session Workflow and Network Events


During a session, applications (and users) will work with collaborative data models. Since they are live objects, applications must be aware of network issues.
Following diagram shows how network status events must be handled.

![](https://github.com/P2Pvalue/swellrt/wiki/global-events.png)


The API allows to set different event handlers to let apps control network issues through a global handler register method:

```
SwellRT.on(SwellRT.events.<global_event>, <callback_function>(data));
```

**SwellRT.events.NETWORK_CONNECTED**

Event triggered on network new connection or reconnection. The client app can resume API operations.

**SwellRT.events.NETWORK_DISCONNECTED**

Event triggered on a temporary or total network disconnection. The app should prevent further calls to the API until a *NETWORK_CONNECTED* event is received.

**SwellRT.events.DATA_STATUS_CHANGED**

Event triggered on data changes performed by your app. It provides three status indicators each time your app makes changes to a data model:

`data.inFlightSize`:
* Number of changes made in the current opened data model but **not sent** to the server yet.

`data.uncommittedSize`:
* Number of changes made in the current opened data model, **already sent** to the server but **not commited in server storage** yet.


`data.unacknowledgedSize`:
* Number of changes made in the current opened data model **commited in the server without acknowledge**.

Any local changes should trigger eventually this event with all values equals to 0. This fact will confirm that all your changes are properly
stored and distributed among other participants.

Be aware of uncommited and unacknowledge changes: if a relative period of time goes by but a DATA_STATUS_CHANGED event with all values equals to zero doesn't occur,
probably a communication problem exists and the app should prevent further use of the API.

**SwellRT.events.FATAL_EXCEPTION**

Event triggered on fatal exception in the client or server. You should stop your app. You can check `data.cause` for more information.
The app should start a new session (and open a model) before resuming API operations.

## Setting email address

Users can set their email address with:

```
SwellRT.setUserEmail('useremail@address.net', function(success){console.log('success', success)}, function(error){console.log('error', error)})
```

## Password change and password reset

There are two ways of changing an user password. SwellRT allows this to be done under two circunstances:

### The user has set her email address

If an user has lost her password but has set her email address, an email with a custimizable recover password URL can be sent to the email address with the following command:

```
SwellRT.recoverPassword('useremail@domain.net','http://myappserver.net/recovery?token=$token&user-id=$user-id', function(success){console.log('success', success)}, function(error){console.log('error', error)});
```
where the second parameter is an arbitrary url where $token and $user-id will be replaced by the actual recovery secret token and the user id

then, the token passed through the url can be used to set a new password:

```
SwellRT.setPassword("<user-id>","<the-token>", "<new-password>",  function(success){console.log('success', success)}, function(error){console.log('error', error)});
```

### The user has access to the previous password

Passing the current password an user can also change the password


```
SwellRT.setPassword("<user-id>","<old-password>", "<new-password>",  function(success){console.log('success', success)}, function(error){console.log('error', error)});
```
