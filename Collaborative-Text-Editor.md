
## Text Documents

Text documents allow real-time collaborative text editing from different clients. They are based on the [Apache Wave's Documents XML format](http://www.waveprotocol.org/protocol/draft-protocol-specs/wave-conversation-model).
Each XML's start/end tag is represented as a location point in the document. First location is 0.

Create a Text doc. object and attach it to the model before start editing it.

```
text = SwellRT.model.createText("Write here initial content");
SwellRT.model.root.put("text",text);
```

A document exposes following methods to change its content:

```
text.insert(2, "A new text"); // Insert text at location 2. Text can't contain XML.
text.delete(2,3);   // Delete one character starting at location 2.
text.newLine(3);    // Insert a new line.
text.size();        // Returns the size of the document, tags are counted as locations.
text.xml();         // Returns the XML as string.
text.text(0, text.size()); // Returns plain text between two locations.
```

Wave's documents supports annotations relative to a range of locations:

```
text.setAnnotation(10, 16, "key", "value"); // Set a new annotation spaning the location range.
text.setAnnotation(5, 20, "key", null); // Remove all annotations with the provided key within the location range.
text.getAnnotation:(12, "key"); // Get the annotation's value in the location.
text.getAllAnnotations(5, 20); // Get all annotations withinn the provided range.

```



## Web Text editor

First, create a text object and attach it to the model before editing:

```
text = SwellRT.model.createText("Write here initial content");
SwellRT.model.root.put("text",text);
```

In your Web page, provide a Text Editor and edit your Text objects:

```
<!-- The element where the editor will be displayed -->
<div id="editor-panel"/></div>


<script>

// Create an editor associated to an existing DOM element
editor = SwellRT.editor("editor-panel");

// Start editing a text object from your shared model
// The text is displayed and it can be edited.
editor.edit(SwellRT.model.root.get("text"));



// Allow/Block changes in the editor
editor.setEditing(false);


// Dispose the editor before editing other text
// Text is not displayed anymore.
editor.cleanUp();



</script>

```
