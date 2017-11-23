## V4 version information
The Native JavaScript for Bootstrap version 4 is identical with the version 3 in terms of usage, options, methods and original events, except that version 4 does not include the **Affix** component, and some **Button** related functionality.

Please note that this library does not require the **[Popper](https://popper.js.org/)** script for **Popover** and **Tooltip** components like the original script does and the additional features from **Popper** have been [partially implemented](https://github.com/thednp/bootstrap.native/issues/158) into our library. The functionality was added to both V3 and V4.

The [demo page for BSN V3](http://thednp.github.io/bootstrap.native/index.html) provides documentation for a general guidance on how to use the library and applies to both versions, except the missing functionality mentioned above.

## All components are initialized right away
That's right, if you include the library in your site `<body>` all components including **Tooltip** and **Popover** are initialized on load as long as you use properly their DATA API attributes, but **Button** is an exception with its state/text switching function that needs to be invoked manually, like the example shown in the [demo page](http://thednp.github.io/bootstrap.native/#componentButton).

## Use the right files
The library uses a set of utilities required by the components, like a selector utility, CSS class checking and manipulation or event handling. This is why you cannot use the files in the `/lib` folder right away.

## Link the library the right way
Starting with 2.0.20 version, the library allows you to link it in your site `<head>` without any additional scripting required. It now exposes an object with various information and utilities you can use, so if you type in `BSN` hit Enter in your console, you get the following object:

```js
BSN = {
  version: '2.0.20',
  initCallback: function(lookup){},
  supports: [ /* an array with supported components */ ]
}
```
You can now use the `initCallback` in combination with various events, similar to the example below.

Starting with 2.0.18 version, the library allows you to link it in your site `<head>`, but will not automatically initialize components with DATA API, you will have to initialize manually, like so:

**Method 1** - initialize in the `<body>`
```js
// initialize all components
Array.prototype.forEach.call(document.querySelectorAll('[data-spy="affix"]'), function(element){ new Affix(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-dismiss="alert"]'), function(element){ new Alert(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="buttons"]'), function(element){ new Button(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-ride="carousel"]'), function(element){ new Carousel(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="collapse"]'), function(element){ new Collapse(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="dropdown"]'), function(element){ new Dropdown(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="modal"]'), function(element){ new Modal(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="popover"]'), function(element){ new Popover(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-spy="scroll"]'), function(element){ new ScrollSpy(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="tab"]'), function(element){ new Tab(element) });
Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="tooltip"]'), function(element){ new Tooltip(element) });
```
**Method 2** - initialize in the `<head>`
```js
// initialize all components
document.addEventListener('DOMContentLoaded', function(){
  Array.prototype.forEach.call(document.querySelectorAll('[data-spy="affix"]'), function(element){ new Affix(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-dismiss="alert"]'), function(element){ new Alert(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="buttons"]'), function(element){ new Button(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-ride="carousel"]'), function(element){ new Carousel(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="collapse"]'), function(element){ new Collapse(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="dropdown"]'), function(element){ new Dropdown(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="modal"]'), function(element){ new Modal(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="popover"]'), function(element){ new Popover(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-spy="scroll"]'), function(element){ new ScrollSpy(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="tab"]'), function(element){ new Tab(element) });
  Array.prototype.forEach.call(document.querySelectorAll('[data-toggle="tooltip"]'), function(element){ new Tooltip(element) });
},false);

```
The second method might be useful for other events like `turbolinks:load` (details [here](https://stackoverflow.com/questions/46857297/bootstrap-native-does-not-work-with-turbo-links/47033647#47033647)) or events triggered by AJAX loading content.

For performance reasons, the library should be linked at the end of your site's `<body>`, this is to avoid function nesting and we also have clearer code, along with other benefits. 

## Some features have been dropped
I personally never found any use of them and/or Bootstrap developers decided to remove them. For instance **Tooltip** and **Popover** don't expose a `destroy()` public method or a `show` option for **Modal** due to the flexibility nature of native JavaScript, but that's fully explained for each component.

## Some features are even better
How about having a `paused` class for **Carousel** when in paused state, or an option to keep a **Dropdown** open as if you would have a form inside, or **Tooltip** and **Popover** automatic (re)positioning without any required option and more. 

Additionally, all elements that the components target for initialization will store the initialization object, giving you full access even for instances when the DATA API was used. EG: `myModalTrigger.Modal`.

## Namespace 
This is probably the most important part to be aware of. While the original events like `show.bs.modal` are inline with the original components exactly, some method names might not be the same with the original library.

## Additional styling
The dismiss **Popover** close button would require some adjustments for perfect looks. Copy this code in your application CSS files.

```stylesheet
/* styles the close button for the dismissible popovers */
.popover .close { position: absolute; top: 7px; right: 10px; }
```

Previous versions of our library required some adjustments for other component, but since the original Bootstrap changed its CSS to work with CSS3 transitions, we also make use of them.

## Don't use Modernizr or respond.js
They both make legacy browsers unusable. To target specific browsers, there are plenty of options. With this library you only need to make sure your layout looks consistent in legacy browsers, so you might consider browser specific classes to your HTML document, as [show here](http://www.paulirish.com/2008/conditional-stylesheets-vs-css-hacks-answer-neither/). You don't have to worry about the JavaScript part.

About that respond.js thing, here is a [2k file of CSS](http://thednp.github.io/bootstrap.native/assets/css/bootstrap-ie8.min.css) to make your site's layout look normal on IE8. CSS is still faster and better in most cases, while the JavaScript will heavily handle the browser's resize event, making it unresponsive and unusable. Open up the [demo page](http://thednp.github.io/bootstrap.native/) on IE8 and let it fly.