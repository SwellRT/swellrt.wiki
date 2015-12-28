
## Import JS Client script

Add the script Tag in your web page:
```
<script type="text/javascript" src="http://<swellrt-server-host>:<swellrt-server-port>/swellrt/swellrt.nocache.js"></script>
```

The `onSwellRTReady()` method will be called when js file was fully loaded. The SwellRT object will be available then.

```
  function onSwellRTReady() {
    // Here your code using the API
    // SwellRT.startSession(...
    // ...
  }
```


## Cookies and CORS

If the JS client and your app are not in the same domain/subdomain you will get issues with some browser forcing the [Same Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy).


## WebSockets vs. Long-Polling

By default, SwellRT's JavaScript client will communicate with the server using the **WebSocket** protocol if it is available. If not, the fallback protocol will be **long-polling**.
If you want to force disabling WebSockets, call the following method just before start a new session:

```
SwellRT.useWebSocket(false);
```

## Detecting obsolete JavaScript clients

In some situations cached versions of the JavaScript client library became obsolete. In order to avoid further issues and allowing apps to reload the Js client, a global FATAL_EXCEPTION is raised with the value `data.cause = CLIENT_UPGRADE`. 
