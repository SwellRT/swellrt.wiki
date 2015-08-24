
## SwellRT Features

- JavaScript and Java/Android Clients
- WebSocket and Long-polling protocols with auto-fallback and reconnection policies.
- Real-time collaborative data models
- MongoDB query service for data models
- Participation model with anonymous users
- Server Federation (Wave Protocol + XMPP)
- Robots (Work in Progress)


## Real-time Web Text Editor Features

- Rich-text: bold, italic, bullets, headers...
- Copy/Paste, Undo
- Text Annotations
- Diff higlighting 
- Widgets API (Work in Progress)
- Change Log history (Work in Progress)


## Differences with the Apache Wave Project

The original Wave project provides...

- an end-user Web tool for real-time communication and collaborative editing based on Conversations.
- a distributed and federated protocol and server to run those Conversations across differents domains and servers (like email).

SwellRT generalizes the purpose of the original project. It allows to use the underlying capabilities of Wave (collaborative editing, federation...)
in your own applications.



## What is a Collaborative Data Model?

A collaborative data model is a data structure that is shared between a set of *participants* or users.
Any change made in the data model by a participant is notified to others on near real-time.

Data models are formed by a free combination of
- **Maps** and **Lists**
- **String** values
- **Rich-Text documents**

The data model can be changed at any time. The API provides a **root Map** which contains the rest of data elements.

A Collaborative data model is created by an participant. Participants in a collaborative data model can add or remove other participants.
