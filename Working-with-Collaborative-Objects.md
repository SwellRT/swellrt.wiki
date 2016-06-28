
## Creating and opening collaborative objects

Collaborative objects are created with an unique Id. Pass to the `createModel()` method a callback method to get the object.

```
    // Store the objId to retrive the data in future sessions
    var objId =
        SwellRT.createModel(

           function(model) {

                // keep the reference in a global var
                obj = model;

                // Add a participant to participate in the data model
                obj.addParticipant("myfriend@local.net");

                // Get the root map of the collaborative model
                var root = obj.root;

                // ...
            });

```

The return value of `createModel()` is the object Id. It will be required later to close the object properly.

You must keep a local reference to the object passed in the *success* callback method.


**In this documentation we store the collaborative object's reference in the global var "obj".**


To open an existing object you must provide its Id:

```
        // Put object Id as first parameter

        SwellRT.openModel("local.net/dummy+Xxn3-XupCUA",

           function(model) {

                // keep the reference in a global var
                obj = model;

                // ...

            });
```

Close the collaborative object using its Id:

```
    SwellRT.closeModel("local.net/dummy+Xxn3-XupCUA");
```


## Collaborative objects and Users

An object creator can add new users (aka participants). Any participant can add additional ones and so on.
```
obj.addParticipant("myfriend@local.net");
obj.removeParticipant("myfriend@local.net");

```

Listeners can be added to be notified when a new participant is added or an existing one is removed.

```
obj.registerEventHandler(SwellRT.events.PARTICIPANT_ADDED, function(address) { ... });
obj.registerEventHandler(SwellRT.events.PARTICIPANT_REMOVED, function(address) { ... });
```


## The root map

Any collaborative object provides a root map where different collaborative fields can be added.

For example, to add a new string field to the root map
```
var stringField = obj.root.put("key1","hello world");
```

The 'put()' method returns an collaborative field reference of String type.
To get the actual string value:
```
alert(stringField.getValue());
```

To get the keys on the map as an array:
```
alert(obj.root.keySet());
```

## Collaborative fields

Collaborative fields are created from the collaborative object:
```
var list = obj.createList();
var map = obj.createMap();
var str = obj.createString("default value");
var txt = obj.createText("initial content");
```

They are not actually usable until they are attached to the object, for example, being added to the root map, or added to an already attached field:
```
map = obj.root.put("keymap", map); // map is attached to the root
list = map.put("keylist",list); // list is attached to the sub map: root->map->list
str = list.add(str); // root->map->list[0]->str
```

If you try to attach a field to a non already attached field an exception is thrown:
```
java.lang.IllegalArgumentException: ListType.add(): not attached to model
```

## Collaborative field types

### Strings

Strings provide following methods:
```
str.setValue("string value");
str.getValue();
```


### Maps

Maps provide following methods:
```
var field = map.put("key",<field>);
var field = map.get("key");
var keys = map.keySet();
map.remove("key");
```

### Lists

Lists provide following methods:
```
var field = list.add(<field>, <index>);
var field = list.get(<index>);
list.size();
list.remove(<index>);
```

### Files / Attachments

SwellRT supports storage of files (images, documents, etc) in collaborative fields.

Create a new file field to upload the file to the server:

```
// Get a HTML5 File object from an input element.
var inputFile = document.getElementById("inputFileElementId").files[0];


// Upload the file and get the SwellRT's file field
obj.createFile(inputFile, function(response) {

    if (response.error) {
        // The file couldn't be uploaded
    } else {
        // Get the reference to the SwellRT file
        file = response;

        // Now the file can be attached to the object
        obj.root.put("key-file", file);

        // Get the URL to download the file
        file.getUrl();
    }

});
```

To change an existing file already attached in the object is preferable to
overwrite that existing value with a new file field:


```
var file = object.root.get("key-file");

obj.createFile(inputFile, function(response) {

    if (response.error) {
        // The file couldn't be uploaded
    } else {
        // Get the reference to the SwellRT File field
        newFile = response;

        // Overwrite the current value with the new file
        // file is attached
        // newFile is not attached
        file.setValue(newFile);

        // Get the URL to the new file
        file.getUrl();
    }

});
```

### Rich Text Fields

See [[Collaborative Text Editor]]


## Listening object changes

Fields in the collaborative object are observables. This allows you to register listeners to know when values changes.
For example, to handle changes in a string field:
```
stringField.registerEventHandler(SwellRT.events.ITEM_CHANGED,

                                 function(newStr, oldStr) {

                                    alert("String changed:"+oldStr+"->"+newStr);

                                 });
```

All object fields (maps, lists and strings) provides these two methods:

```
<field>.registerEventHandler: function(<event>, <handler>);
<field>.unregisterEventHandler: function(<event>, <handler>);
```
The 'event' parameter is a value from the `SwellRT.events` object. '<handler>' is a listener function called when the event occurs.

A list of events applying each field type follows:
- String: `SwellRT.events.ITEM_CHANGED`
- Map: `SwellRT.events.ITEM_ADDED` `SwellRT.events.ITEM_CHANGED` `SwellRT.events.ITEM_REMOVED`
- List: `SwellRT.events.ITEM_ADDED` `SwellRT.events.ITEM_REMOVED`


Handler functions receive operation's changes as parameter:
- String: two string parameters: **new value**, **old value**
- List: array of objects: **index**, **new value**, [**old value**]
- Map: array of objects: **key**, **new value / removed value**, [**old value**]






## Checking object's data type

Use the method *type()* to check object's type.

```
obj.root.type() == SwellRT.type.MAP;
```
