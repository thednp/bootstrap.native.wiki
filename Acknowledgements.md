## BSN General Information
This library is not a perfect drop-in replacement of the original jQuery Plugins, as some functionalities have been added over time into the official Bootstrap code base, we decided to skip them for lack of requests/interest.

This library does not require the **[Popper](https://popper.js.org/)** script for **Dropdown**, **Popover** and **Tooltip** components like the original script does and the additional features from **Popper** have been [partially implemented](https://github.com/thednp/bootstrap.native/issues/158) into our library.

The [demo page for BSN](http://thednp.github.io/bootstrap.native/index.html) provides documentation for a general guidance on how to use the components and applies to the current version and the [legacy version](https://github.com/thednp/bootstrap.native/tree/legacy), except that the ladder version is missing some functionality added for V3.x
mentioned in [this post](https://github.com/thednp/bootstrap.native/issues/306).

## Event Delegation
The original plugins attach events to the `<DOCUMENT>` and/or `window` and delegate handlers for events like `click` to each component specific selector which is different from BSN implementation, very similar to how jQuery plugins traditionally work.

Our implementation is focused on having the least possible overhead in event delegation and that is why we always attach event handlers to our component specific target elements. Further more, *only* the **ScrollSpy** component makes use of the `resize` event on the `window` element for its functionality and *only* when the target of the `scroll` event is required for a specific instance.

Other components like **Modal**, **Dropdown**, **Popover** and **Tooltip** do make use of event delegation for event handlers attached to the `<DOCUMENT>` or `window` elements, but only temporary. While for instance a `<div class="dropdown-menu">` is shown to the user, event handlers will reposition the visible element on both `scroll` and `resize` events, then when the `<div class="dropdown-menu">` is hidden to the user, these event handlers are detached.

## Content Sanitization
BSN doesn't include any sanitize option for **Tooltip**, **Popover**, **Modal** components for their DOM manipulation functions, you have the freedom to use your preferred solution specific to your context: PHP, JavaScript, Python, Ruby, etc.

## All Components Can Be Initialized Automatically
If you include the library in your site and all elements use proper markup, everything including **Tooltip** and **Popover** are initialized on load via their **DATA API** specific attributes. To disable the automatic initialization, you can either create a custom build to exclude components initialization OR don't use the specific DATA API attributes.

## Use The Build Files
The library is ES6+ sourced which means that you might not use the files in the `/src` folder right away, except modern browsers with ES6+ support. The library provides UMD and ESM bundles, minified and un-minified as well as individual components are ESM modules for the latest Bootstrap version, all in the `/dist` folder. 

In addition it also includes the next generation Bootstrap builds and sources.

## Some Features Have Been Altered
For instance we don't have a `show` option for **Modal** due to the flexibility nature of native JavaScript, as well as other external content related option, but that's fully explained for each component.

## Some features are even better
How about having a `paused` class for **Carousel** when in paused state, or an option to keep a **Dropdown** open as if you would have a form inside, or **Tooltip** and **Popover** automatic (re)positioning without any required option or third party scripts. Our **Tab** component can do a nice transition when tab contents have different heights, and many more you can learn about these improvements for each component.

Additionally, all elements that the components target for initialization will store the initialization object, giving you full access even for instances when the DATA API was used.

EG: `myModalTrigger.Modal`.

If your application delivers content dynamically, you surely need to [check this out](https://github.com/thednp/bootstrap.native/wiki/How-to-use#dynamic-content).

## Original Events
Most events like `show`, `hide`, `slide` or `close` can be default prevented, which means you can use `event.PreventDefault()` with your conditional functions. Other events like `shown`, `hidden` or `slid` don't have this functionality as it might break the page functionality or other application.

## Namespace 
While the original events like `show.bs.modal` are inline with the original components exactly, some method names might not be the same with the original library.

## Additional Styling
The dismiss **Popover** close button would require some adjustments for perfect looks. Copy this code in your application CSS files.

```css
/* styles the close button for the dismissible popovers */
/* Bootstrap 4 */
.popover .close {
  line-height: 0.75;
}

/* Bootstrap 5 */
.popover .btn-close {
  position: absolute;
  right: 0.75em;
}
```

The original Bootstrap plugin for **Dropdown** does not support nested dropdown menus, but it does provide excellent CSS classes we can use with our version of the component, which does support nesting.

If you like to mess around with our **Dropdown** component for Bootstrap 5, which by the way also implements an automatic repositioning functionality similar to **[Popper](https://popper.js.org/)**, here's some additional CSS you might want to try:

```css
/* Bootstrap 5 basic support for nested Dropdown */
.dropdown-menu .dropstart > .dropdown-menu,
.dropdown-menu .dropend > .dropdown-menu {
  top: 0;
  margin-top: 0;
  margin-right: .125rem;
}
.dropdown-menu .dropstart > .dropdown-menu {
  right: 100%;
  left: auto;
}
.dropdown-menu .dropend > .dropdown-menu {
  right: auto;
  left: 100%;
}

.dropstart > .dropdown-menu > .dropup > .dropdown-menu {
  right: auto;
  left: 100%;
}
.dropend > .dropdown-menu > .dropup > .dropdown-menu {
  right: 100%;
  left: auto;
}

.dropup .dropstart > .dropdown-menu,
.dropup .dropend > .dropdown-menu,
.dropup .dropup > .dropdown-menu,
.dropstart .dropup > .dropdown-menu,
.dropend .dropup > .dropdown-menu {
  top: auto;
  bottom: 0;
  margin-top: 0;
  margin-bottom: calc(-.5em  - 1px);
}
```

For a much better user experience, you might also want to consider our [Navbar](http://thednp.github.io/navbar.js/bootstrap.html).