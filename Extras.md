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