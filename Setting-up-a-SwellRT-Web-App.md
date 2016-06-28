
# Setting up a SwellRT Web App

In this page you can learn about:

* [Configuring SwellRT JavaScript API client](Setting-up-a-SwellRT-Web-App.md#Configuring-SwellRT-JavaScript-API-client)
* [Managing server connection: sessions](Setting-up-a-SwellRT-Web-App.md#Managing-server-connection-sessions)
* [Session Lifecycle and Events](Setting-up-a-SwellRT-Web-App.md#Session-Lifecycle-and-Events)
* [Tips using Sessions](Setting-up-a-SwellRT-Web-App.md#Tips-using-Sessions)

## Configuring SwellRT JavaScript API client

Add the a script tag in your web page

```
<script type="text/javascript" src="http://<swellrt-server-host>:<swellrt-server-port>/swellrt.js"></script>
```

In order to know when SwellRT is ready to use, you can register function callbacks:

```
SwellRT.ready(function() {

  console.log("SwellRT is ready to use");

  });
```

## Managing server connection: Sessions

SwellRT is a real-time platform, so it requires a "live" connection with the server to push and pull changes transparently.

Any work with SwellRT must be performed within a session.

![](https://github.com/P2Pvalue/swellrt/wiki/session-flow.png)

A session is started invoking the `SwellRT.startSession` method:

```
  SwellRT.startSession("http://demo.swellrt.org", <user_name>, <user_password>",

      function(sessionInfo) {

        // Success Callback

      }, function(error) {

        // Failure Callback

      });
};

```

A session requires the name of the SwellRT server to connect, and the credentials of a user.

Sessions are closed using the `stopSession()` method.

```
 SwellRT.stopSession();
```

#### Anonymous Sessions

To start an anonymous sessions use the user **SwellRT.user.ANONYMOUS** and empty password. The session will be valid during the browser session.

```
  SwellRT.startSession("http://demo.swellrt.org", SwellRT.user.ANONYMOUS, "", ...

```

#### Resuming Sessions

If a previous session exists in the Web Browser, apps can try to resume it using following method:

```
SwellRT.resumeSession(

  function(sessionInfo) {

  // Success Callback

}, function(error) {

  // Failure Callback

});
```


## Session Lifecycle and Events


During a session, applications (and users) will work with collaborative objects performing live communications behind the scenes. Therefore, apps must be aware of network issues that can prevent further interaction.

The following diagram shows the session lifecycle through those network events triggered by SwellRT:

![](https://github.com/P2Pvalue/swellrt/wiki/global-events.png)


These events can be handled by applications registering callback function with the method

```
SwellRT.on(SwellRT.events.<global_event>, <callback_function>(data));
```

#### Session / Network Events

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

Any local changes should trigger eventually this event with all values equals to 0. This fact will confirm that all your changes are properly stored and distributed among other participants.

Be aware of uncommited and unacknowledge changes: if a relative period of time goes by but a DATA_STATUS_CHANGED event with all values equals to zero doesn't occur,
probably a communication problem exists and the app should prevent further use of the API.

**SwellRT.events.FATAL_EXCEPTION**

Event triggered on fatal exception in the client or server. You should stop your app. You can check `data.cause` for more information.
The app should start a new session (and open a model) before resuming API operations.


## Tips using Sessions

* Disable user interaction with collaborative objects during network disconnection periods.
* Control if DATA_STATUS_CHANGED events having all values equals to 0 are not received in an interval of 2-10 seconds. In that situation, assume you must restart the session.
* Restart a session when a fatal exception occurs or changes are not commited (see previous tip). Remeber that collaborative object instances must be open again.
