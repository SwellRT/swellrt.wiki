## Prerequisites

- Java JDK 7
- Apache Ant
- GWT 2.6
- MongoDB


## Build and Run

Clone this repo, go into the created folder and follow these steps:

0. Clone Project repo and go to project's folder

  `git clone git://github.com/P2Pvalue/swellrt.git --depth=1`

1. Get Third Party Dependencies:

  `ant -f build-swellrt.xml get-third-party`

2. Build server:

  `ant -f build-swellrt.xml compile`

3. Build the JavaScript API client

  * For development: `ant -f build-swellrt.xml swellrt-js-compile-dev`
  * For production:  `ant -f build-swellrt.xml swellrt-js-compile`


## Configure the Server

You need to configure your SwellRT/Wave server instance before you can use it. To create a default simple configuration for the first time run:

* `ant -f server-config.xml`.

Then, you can edit the server configuration in the generated `server.config` file.

## Run the Server

The JavaScript API client is served by the Web server. Start it with following task:

* `ant run-server`

The server will be ready after following message is prompted:
`
 [java] 19069 [main] INFO org.eclipse.jetty.server.ServerConnector - Started ServerConnector@ae26011{HTTP/1.1}{localhost:9898}
`

For more info please check [Installing Apache Wave](https://cwiki.apache.org/confluence/display/WAVE/Install+WIAB)
