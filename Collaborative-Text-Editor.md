
SwellRT provides a powerful rich-text editor supporting real-time editing by
different users (as Google Docs).

The text editor works with TextType fields from collaborative objects.

## Embedding in a Web page

To embed the text editor component is straightforward. First, define a DOM element in your HTML to be used as container, also set an id:

```
<div id="editor-panel"/></div>
```

Get an instance of the editor component and attach it to the container element invoking the editor(...) method:

```
<script>
  var editor = SwellRT.editor("editor-panel");
</script>
```

It is advisable to create and attach the editor as soon as the SwellRT client is ready and  page's DOM is built.

## Editor lifecycle

An editor instance is designed to be recycled and used to edit different documents during the page or web app is loaded.

By default, after editor is created it shows an empty canvas. Input is ignored until a Text instance is associated with the editor.

Let's suppose we are working with the following collaborative object, containing a Text field:
```

// Open a collaborative object
var co = SwellRT.openModel(...);

// Create a text field, then add it to the collab. object
var text = co.createText("Write here initial content");
text = co.root.put("text", text);

```

Just after the Text field is associated with the editor, text will be shown and text input is enabled:

```
editor.edit(text);
```

If you want to show a read-only text or to disable edition use the setEditing(...) method:

```
editor.setEditing(false);
```

To stop showing the text and clear the editor canvas, use the cleanUp() method.

```
editor.cleanUp();
```

To load a different Text just invoke again the edit(...) method with other Text field.

```
editor.edit(anotherTextField);
```

## Managing Text style

In order to change styles on the text shown in the editor, a annotation based interface is provided
by the editor object.

An annotation is a pair { annotation type, annotation value } associated with a specific range on characters in the text.
Relax, you don't have to take care of this ranges in general.

If you want to apply the bold style on the current caret position or
in the current selected text of the editor invoke the setAnnotation(...) method:

```
editor.setAnnotation("style/fontWeight","bold");
```

The first argument is the "annotation type" and the second is the "annotation value". A full list of annotations and values is shown in the next section.

As long as annotations depends on the current selected text or position of the caret, your app should be aware of when both, caret and selected text change.
This is provided by the onSelectionChanged(...) callback:

```
editor.onSelectionChanged(

  function(annotations, start, end) {

    if (annotations["style/fontWeight"] == "bold") {      
      console.log("Current font weight is bold");
    }

});

```

To reset the style call the setAnnotation(...) method with a null value.

## Text Styles / Annotation list

Annotation Name |  Values
--------------- | ------------
style/backgroundColor | (a valid CSS color expression e.g. #FF33CC)
style/color | (a valid CSS color expressione.g. #FF33CC)
style/fontFamily | (a CSS valid value for font-family)
style/fontSize | size in pixels
style/fontStyle | (a CSS valid value or null) normal, italic, oblique, inherit
style/fontWeight | (a CSS valid value or null) normal, bold, bolder, lighter
style/textDecoration | (a CSS valid value or null) underline, overline, line-through, blink
style/verticalAlign | (a CSS valid value or null) Baseline, sub, super, top, text-top, middle, bottom, text-bottom
paragraph/header | h1 ... h5
paragraph/listStyleType | unordered, decimal
paragraph/textAlign | left, center, right


## Editor's toolbar example

You can bind buttons or other UI elements to each annotation to provide a toolbar for the editor.
This is a little example of a button handling Bold text style:

Define CSS styles for buttons handling styles.
We will use the CSS class as state of the button.

```
<style>
  .b-enabled {
            font-weight: bold;
        }

        .b-disabled {
          font-weight: normal;
        }
 </style>
 ```

Declare the HTML button:

```
<input id="stytleBtn_Bold" type="button" name="bold" value="B" class="b-disabled" />
```

Define button's behavior:

```
document.getElementById("stytleBtn_Bold")
  .onclick = function(e) {

  if (this.className == "b-disabled") {

    _editor.setAnnotation("style/fontWeight","bold");
    this.className = "b-enabled";

  } else {

    _editor.setAnnotation("style/fontWeight",null);
    this.className = "b-disabled";

  }
}
```

Finally, change the state of the button when editor's selection or caret changes:

```
editor.onSelectionChanged(

  function(annotations, start, end) {

    var btnBold = document.getElementById("stytleBtn_Bold");
    if (annotations["style/fontWeight"] == "bold") {
      btnBold.className = "b-enabled";
    } else {
      btnBold.className = "b-disabled";
    }

});

```
