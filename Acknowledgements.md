## BSN General Information
This library does not require the **[Popper](https://popper.js.org/)** script for **Dropdown**, **Popover** and **Tooltip** components like the original script does and the additional features from **Popper** have been [partially implemented](https://github.com/thednp/bootstrap.native/issues/158) into our library.

The [demo page for BSN](http://thednp.github.io/bootstrap.native/index.html) provides documentation for a general guidance on how to use the components and applies to the current version and the [legacy version](https://github.com/thednp/bootstrap.native/tree/legacy), except that the ladder version is missing some functionality added for V3.x
mentioned in [this post](https://github.com/thednp/bootstrap.native/issues/306).

## All Components Can Be Initialized Automatically
If you include the library in your site and all elements use propper markup, everything including **Tooltip** and **Popover** is initialized on load via their **DATA API** specific attributes.

## Use The Build Files
The library is ES6/ES7 sourced which means that you might not use the files in the `/src` folder right away, except modern browsers with ES6/ES7 support.

## Some Features Have Been Altered
For instance we don't have a `show` option for **Modal** due to the flexibility nature of native JavaScript, as well as other external content related option, but that's fully explained for each component.

## Some features are even better
How about having a `paused` class for **Carousel** when in paused state, or an option to keep a **Dropdown** open as if you would have a form inside, or **Tooltip** and **Popover** automatic (re)positioning without any required option or third party scripts. Our **Tab** component can do a nice transition when tab contents have different heights, and many more you can learn about these improvements for each component.

Additionally, all elements that the components target for initialization will store the initialization object, giving you full access even for instances when the DATA API was used.

EG: `myModalTrigger.Modal`.

If your application delivers content dynamically, you surely need to [check this out](https://github.com/thednp/bootstrap.native/wiki/How-to-use#dynamic-content).

## Content Sanitizing
For components like **Tooltip** and **Popover** or **Modal** with its `setContent()` method will require your special attention because YOU need to make sure that your for content is properly sanitized.

## Error Reporting
All components initialization scripting is wrapped in a `try{}` and `catch(error){}` wrapper to help with troubleshooting and prevent rendering your pages or applications unresponsive. The feature generally throws your errors with a direct reference of the error origin. 

EG: `BSN.Carousel: ERROR CODE`.

## Original Events
Most events like `show`, `hide`, `slide` or `close` can be default prevented, which means you can use `event.PreventDefault()` with your conditional functions. Other events like `shown`, `hidden` or `slid` don't have this functionality as it might break the page functionality or other application.

## Namespace 
While the original events like `show.bs.modal` are inline with the original components exactly, some method names might not be the same with the original library.

## Additional Styling
The dismiss **Popover** close button would require some adjustments for perfect looks. Copy this code in your application CSS files.

```stylesheet
/* styles the close button for the dismissible popovers */
.popover .close {
  line-height: 0.75;
}
```