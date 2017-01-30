*Please replace all instances of Etherpad_-Lite with Etherpad

* [What is SwellRT?](#what-is-swellrt)
* [What is JetPad?](#what-is-jetpad)
* [Where can I see SwellRT in action?](#where-can-i-see-swellrt-in-action)
* [Why to compare Etherpad(-lite) with SwellRT?](#why-to-compare-etherpad-lite-with-swellrt)
* [Operational Transformations: a short introducction](#operational-transformations-a-short-introduction)
* [EasySync and Wave OT](#easysync-and-wave-ot)
* [Handling document text and metadata](#handling-document-text-and-metadata)
* [A comment on Ehterpad-lite architecture](#a-comment-on-etherpad-lite-architecture)
* [JetPad-SwellRT: a decoupled architecture](#jetpad-swellrt-a-decoupled-architecture)
* [Access Control to documents](#access-control-to-documents)
* [Scalability](#scalability)
* [Federation of servers](#federation-of-servers)
* [Text Editor as separated Component](#text-editor-as-separated-component)



## What is SwellRT?

SwellRT is an open source fork of the [Apache Wave project](https://github.com/apache/incubator-wave), which turns the inner Wave technology into a general-purpose developing framework for collaborative and decentralized software.

SwellRT is (in "plain words") a *backend as as service*. It provides a simple API to Web apps to transparently manage:

* Data storage with real-time sync.
* User management and authorization.
* Event-based integration.


Apache Wave is a software for real-time online collaborative text editing. Google originally developed it as Google Wave. After the service shutdown in 2010 Wave was accepted by the Apache Software Foundation's Incubator program under the project name Apache Wave.

## What is JetPad?

On top of SwellRT, we are also developing [JetPad](https://github.com/P2Pvalue/jetpad) a frontend for a full-fledged collaborative text editor.

JetPad/SwellRT's aim is to provide a modern alternative to Etherpad-lite, skiping its current technical limitations as we explain down below.

## Where can I see SwellRT in action?

You can check a simple example [here](http://demo.swellrt.org/demo-pad.html)
Check out the source code of the web page. Simple, aha? That's it!

That example uses the new beta implementation under development. For more info check out the [README](https://github.com/P2Pvalue/swellrt) or [beta README](https://github.com/P2Pvalue/swellrt/blob/master/README_BETA.md)


## Why to compare Etherpad(-lite) with SwellRT?

Both systems are based on Operational Transformations (OT) a technology enabling collaborative text editing. Uses of this technology are rather complex in terms of design and implementation, consequently there are only a scarce number of applications that employ it.

Here we would like to explain the main differences between those OT systems in order to show how SwellRT can overcome current Etherpad-lite issues easily.  

## Operational Transformations: a short introducction

Operational transformation systems (OTs) are algorithmic systems which resolve gracefully concurrency conflicts when different users edit a text at the same time in an online software, by means of determining a proper real-time synchronization rule for modifications in the document.

In general, OT systems deal with a document as a sequence/list of operations that modifies its content, aligned with previously executed operations. They mainly concern sets/modifications of symbols, generally text characters, but are not limited by them. A simple example is shown in the following table.

Resulting Version | User action | Operation
------------ | ------------- | -------------
v0: <empty>  |               |
v1: Hello    | Alice writes the word “Hello” at position 0 | insert(0, “Hello")
v2: Hello World | Bob writes the word “World” at position 6 | insert(6, “World”)

This approach has inherent benefits: it provides an implicit history of changes and it is a simple format for data transmission in a network. However, there are significant differences between the two aforementioned OT systems as it is exposed below.

For a deeper info you read the [Wikipedia page](https://en.wikipedia.org/wiki/Operational_transformation)

## EasySync and Wave OT

*EasySync* is the name of Etherpad and Etherpad-lite's Operational Transformation system. *Wave OT* refers to the -originally developed by Google- OT system that is at the core of SwellRT.

The Easysync OT model only works with plain text characters. Hence only concurrency conflicts on text can be properly handled.

On the other hand, Wave OT model works with an XML-like documents, so conflict resolution is managed not only when a text character is inserted or deleted, but also when, for example, a tag or tag attributes are edited (allowing for instance rich text edition).

In addition to this XML flavour, Wave OT model also supports text annotations. A text annotation is a tuple of start and end positions, a key and a value.

And finally, the Wave OT model also includes as symbols some data entities grouping XML documents and participants.


## Handling document text and metadata

Whereas characters are the main data within text documents, in real life, document’s metadata are part of the real-time collaborative experience. Examples of metadata are text styles (bold, italic, font type, etc), comments, bookmarks, headers and sections, embedded contents (videos, pictures, etc), and also participants and access control lists.

The Wave OT design, by supporting XML and annotations, allows the implementation of all the examples of text metadata enumerated above; as well as any other sort of text metadata without the need of additional programming

While on the contrary, Etherpad-Lite’s Easysync have to handle metadata outside the OT system, forcing it to develop specific and complex solutions to manage each metadata scenario. As an example, for text styles, Etherpad-Lite uses  “attributes” of text mutations (a.k.a. changesets). An observation of this frailness is presented in an Etherpad-Lite community discussion: THIS IS WRONG, please revise(jm)

> “A pretty significant decision is the OT approach. Specifically, whether attributes should be handled by the OT implementation. It may seem logical, since they're part of the content that you want to collaborate on, but technically we're inventing our own markup system here. Eventually, that means reinventing the wheel for things like export/import and editing functionality. The result is that simple tasks like adding a [bold] button are extremely time-consuming and require in-depth knowledge of the editor, the OT implementation and import/export.”

In conclusion, SwellRT document’s text and metadata handling, being part of the OT system, allows the following outcomes:

* New collaborative features based on text metadata are directly supported, such as *suggestions, comments and embedded images*. <-- These exist in Etherpad.
* Text and metadata are part of the same coherent data format (XML+Annotations), stored in the same data structure, so bulk operations such as export/import from/to others formats are very easy to implement.
* Since *participant list and access control* list of a document is also metadata, access control is coherently tied into the document itself.

Examples of Etherpad-Lite limitations regarding their OT system can be found in the community discussion group. <- They are outdated conversations and have mostly been resolved. (jm)


## A comment on Ehterpad-lite architecture

A quick overview of Etherpad-Lite’s source code shows how both user interface and business logic are highly tied. Evident issues arise from this architecture:

* To extend the editor requires knowledge in both client and server parts. Even if they share the programming language (Etherpad-Lite is written in JavaScript / Node.js) development requires knowledge of both, even for plug-ins. THIS IS WRONG, please revise(jm)

* For relevant user interface adaptations, it is required to fork the whole project and plugins, discouraging improvements and customization: a simple security update for the server part would require a merge into the forked version. That is the reason why Etherpad-Lite instances normally all look the same, and a lot of plugins are developed to add or remove features in the UI. THIS IS WRONG, please revise(jm)

* Further consequences are the lack of freedom to use different frontend technologies, poor integration with existing Web apps -only through iframes- and costly maintenance of the frontend code.

## JetPad-SwellRT: a decoupled architecture

SwellRT provides a set of backend services consumed through a Web API: data storage, user management, search service, concurrency control. SwellRT also provides a reusable and extensible Text Editor web component that can be used in any web app.

Jetpad is a totally separated web app developed in Angular2/Bootstrap that uses the SwellRT JavaScript API and its Text Editor web component to provide a fully-fledged collaborative editor. Benefits of this approach are:


* Considerable easiness to customize JetPad user interface without knowing internals of SwellRT.

* Considerable easiness to integrate collaborative editing in existing web apps.

* Anyone can build compatible frontends with any alternative web technology.

* Additional collaborative services around the text editing can be easily developed using  SwellRT API for real-time collaboration (e.g. chat, dashboards, etc).

* Possibility to develop mobile native versions. SwellRT mid term roadmap includes mobile native implementations of its API.

## Access Control to documents

Authorization is a well-known issue in the current implementation of Etherpad-Lite. Access control to pads are handled in groups preventing a single user to have read and write permission for a single document.

SwellRT access control is much more rich: each document has a list of participants together with their rights (read and write). Besides, it may allow anonymous access. As the participant list is part of the document metadata, document security is tracked in the document’s version history as well.

Another advanced feature of SwellRT is the private area for user data in each document. That can be used to store private metadata such as bookmarks and notes.

Support for teams (groups) is also about to be implemented.


## Scalability

Etherpad-Lite’s monolithic and coupled architecture also brings horizontal scalability pitfalls. The underlying database technology is not scalable.  THIS IS WRONG, please revise(jm)

On the other hand, SwellRT is kind of a micro-service, using MongoDB as database engine, and internally built with a bus architecture.

## Federation of servers

SwellRT servers, and thus documents and users, can be federated (i.e. users from different servers can work with documents from other servers). The former implementation based on XMPP transport is being replaced by Matrix protocol thanks to a Google Summer of Code intern.

## Text Editor as separated Component

To design a text editor for the Web is a complex task. A good [article](https://medium.engineering/why-contenteditable-is-terrible-122d8a40e480) from a Medium’s engineer and former Google employee depicts the challenge, describing what is a good design for a Web rich-text editor.

The SwellRT (based on Wave's one) text editor component is a powerful well designed software piece that works seamlessly with Wave OT documents. It supports dynamic extensions to render and interact with any type of document’s metadata through widgets, annotation controllers, and event hooks.

The editor is a decoupled component, and therefore its updates and fixes can be deployed independently to any web app without side impacts.  
