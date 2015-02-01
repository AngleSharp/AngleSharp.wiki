## Included features

This page lists features that have been moved from the list of upcoming features to the implemented features. It does not include all available features, even though this may be the ultimate goal of this page. The purpose of moving the implemented features in here is to keep track of the used references. That way it should be easier to track W3C specification changes or if tests are missing.

### Mutation records

There are types like `MutationObserver`, `MutationObserverInit` and `IMutationRecord` that have been implemented.

These types can act like generic notification listeners, that fire when something in the DOM changes. They would be also used internally by nodes, which may need to know when their content changes. As an example: The `HtmlStyleElement` needs to know when its content changes, since the new content has to be parsed and evaluated.

*Status*: Implemented, tests available.

More information can be found at:
* [HTML5 Rocks Introduction](http://updates.html5rocks.com/2012/02/Detect-DOM-changes-with-Mutation-Observers)
* [MDN Mutation Observer](https://developer.mozilla.org/en/docs/Web/API/MutationObserver)
* [W3C DOM 4](http://www.w3.org/TR/2014/WD-dom-20140710/#mutation-observers)
* [WHATWG DOM Standard](http://dom.spec.whatwg.org/#mutation-observers)

### Provide various Uri implementations

An URI parser has been included within AngleSharp. This parser is nearly finished, but it does not do unicode normalization for the host part. This would be too heavy and should usually be provided by the .NET-Framework, however, for our PCL target it is not.

*Status*: Implemented, tests available.

More information can be found at:
* [W3C Location IDL](http://www.w3.org/TR/html5/browsers.html#the-location-interface)
* [W3C URL Definition](http://www.w3.org/TR/url/)
* [WHATWG URL Standard](http://url.spec.whatwg.org/)
* [RFC3986 Specification](https://datatracker.ietf.org/doc/rfc3986/)

### PseudoElement integration

CSS provides several extensions to the DOM described in the HTML standard. One of these extensions is the integration of so-called pseudo elements. These elements do not really exist in the DOM, however, they can be queried and they are also part of the visual tree.

A pseudo element is not like a real element, and it only implements a special IDL, which will be called `IPseudoElement` in AngleSharp. Most importantly this interface implies the implementation of the `IGetStyleUtils` interface. So, even though a pseudo element is not a real element, it has the most important properties, which are required for being part of the drawing process.

*Status*: Minimal implementation provided. No tests yet.

More information can be found at:
* [W3C CSSOM PseudoElement](http://dev.w3.org/csswg/cssom/#pseudoelement)
* [W3C CSS3 Selectors](http://www.w3.org/TR/css3-selectors/)

### Extend IWindow interface

Central for any interaction with the DOM (at least from the perspective of a (JavaScript) developer) is the (root) context object, usually a `Window` object. AngleSharp uses the `IWindow` interface as IDL for such objects. Despite the available class `AnalysisWindow` in v0.7 AngleSharp does only provide a `Window` class implementation. It is much more general and may work together with the `RenderDevice` information.

The `Window` implementation also includes timers and more and can be really handy. It is quite crucial and used heavily from the browsing context. However, it is still possible to provide custom implementations.

*Status*: Minimal implementation provided. No tests yet.

More information can be found at:
* [W3C Window Module v1](http://www.w3.org/TR/Window/)
* [MDN Window](https://developer.mozilla.org/en-US/docs/Web/API/Window)
* [CSS View Model](http://www.w3.org/TR/cssom-view/)
* [WHATWG DOM Standard](http://www.whatwg.org/specs/web-apps/current-work/#the-window-object)
* [Selection extension](https://dvcs.w3.org/hg/editing/raw-file/tip/editing.html#dom-document-getselection)

### Event handling

The ability to add or remove event listeners, along with the `dispatch` function have been included. What is also finished is the transformation of all .NET event handlers to their explicit form.

Consider the following example:

    public event EventListener Aborted;

This is an implicit event handler. The C# compiler will create a backing delegate field, which will be initialized to `null`. The add += and remove parts -= will be used when these operators are applied on the `Aborted` field.

A transformation resulted in the following code:

    public event EventListener Aborted
    {
        add { AddEventListener(EventNames.Abort, value); }
        remove { RemoveEventListener(EventNames.Abort, value); }
    }

Here the backing field is no longer generated. We explicitely define the add and remove methods, which will just call the `AddEventListener` / `RemoveEventListener` methods. The name of the event can be found at the MDN event reference. Usually it is the official DOM name, e.g., *onabort*, without the *on*-prefix.

This will be added to the `EventNames` class as a readonly static field:

    public static readonly String Abort = "abort";

*Status*: Implemented, tests available.

More information can be found at:
* [WHATWG WebApp APIs](http://www.whatwg.org/specs/web-apps/current-work/multipage/webappapis.html#eventhandler)
* [MDN event reference](https://developer.mozilla.org/en-US/docs/Web/Events)
* [W3C DOM3 events](http://www.w3.org/TR/DOM-Level-3-Events)
* [W3C UIEvent extension](https://dvcs.w3.org/hg/d4e/raw-file/tip/source_respec.htm)

