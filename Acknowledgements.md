## BSN V3 General Information
This library does not require the **[Popper](https://popper.js.org/)** script for **Dropdown**, **Popover** and **Tooltip** components like the original script does and the additional features from **Popper** have been [partially implemented](https://github.com/thednp/bootstrap.native/issues/158) into our library. The functionality was added to both V3 and V4.

The [demo page for BSN](http://thednp.github.io/bootstrap.native/index.html) provides documentation for a general guidance on how to use the library and applies to the current version and the [legacy version](https://github.com/thednp/bootstrap.native/tree/legacy), except that the ladder version is missing some functionality added for V3
mentioned in [this post](https://github.com/thednp/bootstrap.native/issues/306).

## All Components Can Be Initialized Automatically
If you include the library in your site and all elements use propper markup, everything including **Tooltip** and **Popover** is initialized on load via their DATA API attributes.

## Use The Build Files
The library is ES6/ES7 sourced which means why you might not use the files in the `/src` folder right away.

## Some Features Have Been Altered
For instance we don't have a `show` option for **Modal** due to the flexibility nature of native JavaScript, as well as other external content related option, but that's fully explained for each component.

## Some features are even better
How about having a `paused` class for **Carousel** when in paused state, or an option to keep a **Dropdown** open as if you would have a form inside, or **Tooltip** and **Popover** automatic (re)positioning without any required option. Our **Tab** component can do a nice transition when tab contents have different heights, and many more you can learn about these improvements for each component.

Additionally, all elements that the components target for initialization will store the initialization object, giving you full access even for instances when the DATA API was used. EG: `myModalTrigger.Modal`.

If your application delivers content dynamically, you surely need to [check this out](https://github.com/thednp/bootstrap.native/wiki/How-to-use#dynamic-content).

## Namespace 
This is probably the most important part to be aware of. While the original events like `show.bs.modal` are inline with the original components exactly, some method names might not be the same with the original library.

## Additional styling
The dismiss **Popover** close button would require some adjustments for perfect looks. Copy this code in your application CSS files.

```stylesheet
/* styles the close button for the dismissible popovers */
.popover .close {
  line-height: 0.75;
}
```