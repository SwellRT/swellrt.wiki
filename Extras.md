## Configuring low-level network parameters

In some situations a fine-grained configuration of network transports are required. Some configuration properties are provided in both server and JavaScript client. Please be careful. Changing some of these values can turn the system unustable.

### server.config    

Following server's session and websocket parameters can be set in the `server.config` master configuration file:

```

# Max age of session cookie in seconds.
# -1 means cookie lives in the browser current session only.
# Default value: -1
session_cookie_max_age = -1

Max intactive time before deletion of server's session, in seconds (48h)
session_server_max_inactive_time = 172800

# The time in ms that the websocket connection can be idle before closing
# Default value: 0
websocket_max_idle_time = 0

# Maximum websocket message size to be received in MB
# Default value: 2
websocket_max_message_size = 2

# Time interval between hearbeat marks sent to clients, in seconds
websocket_heartbeat = 25

```

### JavaScript client

For tunning the [Atmosphere JavaScript client](https://github.com/Atmosphere/atmosphere/wiki/jQuery.atmosphere.js-atmosphere.js-API), applications can define the following object before doing any operation against the SwellRT API:

```
window.__atmosphere_config = {

  logLevel: "info", // info, debug
  transport: "websocket",
  fallbackTransport: "long-polling",
  pollingInterval: 5000,
  trackMessageLength: true,
  enableXDR: true,
  readResponsesHeaders: false,
  withCredentials: true,
  dropHeaders: true,
  timeout: 27000,

  connectTimeout: -1,
  reconnectInterval: 5000,
  maxReconnectOnClose: 5,
  reconnectOnServerError: true,

};
```


## Avatars

A Gmail-like avatar generator is provided. It uses an array of user data to generate a list of HTML elements that can be added anywhere in the DOM.

Set up an array of avatar's **parameters**. Each object can contain following attributes:
- **name**: string with the user name. The first letter will be used as default avatar.
- **picture**: URL to a picture of the  user. If provided, it will be used instead of the name.
- **element**: a DOM element to render as avatar. If provided, it will be used instead of others fields.

```
parameters = [
    {
        name: "first.user@demo.org",
        picture: "http://www.gravatar.com/avatar/d49414ee9e531c69427baf0ba2b76191?s=40&d=identicon"
    },
    {
        name: "second.user@demo.org",
        picture: "http://www.gravatar.com/avatar/6950571d68e7a5a0a4ede1b4e742cc79?s=40&d=identicon"
    },
    {
        name: "third.user@demo.org",
        picture: "http://www.gravatar.com/avatar/e28316e4c10e90c342ae5d07522485a7?s=40&d=identicon"
    },
    {
        name: "four.user@demo.org",
        element: <a DOM Element>
    },
    {
        name: "xive.user@demo.org",
    },
    {
        name: "six.user@demo.org",
    }
];
```

Generate an array of avatars as DOM elements calling to

```
SwellRT.utils.avatar(parameters, options);
```

Where **options** is an object with optional following attributes:

- **size**: the size of the avatar box in pixels. Default is 40px;
- **padding**: the internal padding of each avatar if it's a composite avatar, in pixels. Default is 1px;
- **cssClass**: a CSS class to add in each generated DOM element. Default is empty.
- **numberOfAvatars**: number of avatars to be generated. Default is 1.


The function generates  #*numberOfAvatars* avatars. If there are more users than items to generate,
the last avatar will be a composite, showing up to 4 avatars in the same box.

This feature is backed up by the [Kune project](https://github.com/comunes/gwt-initials-avatars).
