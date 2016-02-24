
## Creating and opening Data Models

Data models are created with an unique Id. Pass to the `createModel()` method a callback method to get the data model.

```
    // Store the modelId to retrive the data in future sessions
    var modelId =
        SwellRT.createModel(

           function(model) {

                // Attach the created model instance to the SwellRT object
                // Just for demostration
                SwellRT.model = model;

                // Add a participant to participate in the data model
                SwellRT.model.addParticipant("myfriend@local.net");

                // Get the root map of the collaborative model
                var root = SwellRT.model.root;

                // ...
            });

```

The return value of `createModel()` is the data model Id It will be required later to close the model properly. The user who creates a data model is called the *author*.

You must keep a local reference to the `model` object passed to the *success* callback method. In this documentation we keep that reference as
a local attribute of the SwellRT global object: `SwellRT.model`.


To open an existing data model instance you must provide the data model Id and an *onReady* callback function:

```
        // We pass the ID as first parameter

        SwellRT.openModel("local.net/dummy+Xxn3-XupCUA",

           function(model) {

                // Attach the opened model instance to the SwellRT object
                // Just for demostration
                SwellRT.model = model;

                // ...

            });
```

Close the collaborative model instance using the data model Id.

```
    SwellRT.closeModel("local.net/dummy+Xxn3-XupCUA");
```


## Data Models and Participants

The data model object is the data container shared among participants. The creator must add new participants. Any participant can add additional ones.

```
SwellRT.model.addParticipant("myfriend@local.net");
SwellRT.model.removeParticipant("myfriend@local.net");

```

Of course, a listener can be added to be notified when a new participant is added or an existing one is removed.

```
SwellRT.model.registerEventHandler(SwellRT.events.PARTICIPANT_ADDED, function(address) { ... });
SwellRT.model.registerEventHandler(SwellRT.events.PARTICIPANT_REMOVED, function(address) { ... });
```


## Root Map object

Any data model provide by default a root Map where data structures and values will be attached.

To add a new string to the root map:
```
var string_key1 = SwellRT.model.root.put("key1","hello world");
```

The 'put()' method returns an observable String object. To get the actual string value:
```
alert(string_key1.getValue());
```

To get the keys on the map as array:
```
alert(SwellRT.model.root.keySet());
```


## Listening for changes in Data Models

Objects in the data model are observables. This allows you to register listeners to know when the object changes.
For example, to handle changes in a string value:
```
string_key1.registerEventHandler(SwellRT.events.ITEM_CHANGED,

                                 function(newStr, oldStr) {

                                    alert("String changed:"+oldStr+"->"+newStr);

                                 });
```

All model objects (maps, lists and strings) provides these two methods:

```
observableObject.registerEventHandler: function(event, handler);
observableObject.unregisterEventHandler: function(event, handler);
```
The 'event' parameter is a value from the `SwellRT.events` object. 'handler' is a listener function. It is called when the event occurs.
A list of events applying each observable type follows:
- String: `SwellRT.events.ITEM_CHANGED`
- Map: `SwellRT.events.ITEM_ADDED` `SwellRT.events.ITEM_CHANGED` `SwellRT.events.ITEM_REMOVED`
- List: `SwellRT.events.ITEM_ADDED` `SwellRT.events.ITEM_REMOVED`

Handler functions receive operation's changes as parameter:
- String: two string parameters: **new value**, **old value**
- List: array of objects: **index**, **new value**, [**old value**]
- Map: array of objects: **key**, **new value / removed value**, [**old value**]




Observable objects are created from the 'model' object:
```
var list = SwellRT.model.createList();
var map = SwellRT.model.createMap();
var str = SwellRT.model.createString("default value");
var txt = SwellRT.model.createText("initial content");
```

They are not useful until they are attached to the model, for example, being added to the root map, or added to an already attached object:
```
map = SwellRT.model.root.put("keymap", map); // map is attached to the root
list = map.put("keylist",list); // list is attached to the sub map: root->map->list
str = list.add(str); // root->map->list(0)->str
```

If you try to attach an object to a non already attached object an exception is thrown:
```
java.lang.IllegalArgumentException: ListType.add(): not attached to model
```

## Basic Data Types

### Strings

Strings provide following methods:
```
str.setValue("string value");
str.getValue();
```


### Maps

Maps provide following methods:
```
var observable_object = map.put("key",<observable object>);
var observable_object = map.get("key");
var keyArray = map.keySet();
map.remove("key");
```

### Lists

Lists provide following methods:
```
var observable_object = list.add(<observable object>, <index>);
var observable_object = list.get(<index>);
list.size();
list.remove(<index>);
```

### Files / Attachments

SwellRT supports storage of files (images, documents, etc) in collaborative data models.

Create a new object to upload the file to the server:

```
// Get a HTML5 File object from an input element.
var inputFile = document.getElementById("inputFileElementId").files[0];


// Upload the file and get the SwellRT's file object
SwellRT.model.createFile(inputFile, function(response) {

    if (response.error) {
        // The file couldn't be uploaded
    } else {
        // Get the reference to the SwellRT File object
        var swellFile = response;

        // Now the file can be attached to the model
        SwellRT.model.root.put("myFile", swellFile);

        // Get the URL to download the file
        swellFile.getUrl();
    }

});
```

To change an existing file already attached in the data model is preferable to
overwrite that existing one value with a new file object:


```
var currentSwellFile = SwellRT.model.root.get("myFile");

SwellRT.model.createFile(inputFile, function(response) {

    if (response.error) {
        // The file couldn't be uploaded
    } else {
        // Get the reference to the SwellRT File object
        var newSwellFile = response;

        // Overwrite the current value with the new file object
        currentSwellFile.setValue(newSwellFile);

        // Get the URL to the new file
        currentSwellFile.getUrl();
    }

});
```

### Text Documents

(See Text Editor section)


### Checking object's data type

Use the method *type()* to check object's type.

```
SwellRT.model.root.type() == SwellRT.type.MAP;
```
