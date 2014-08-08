## Upcoming features

The GitHub project management features are definitely nice, but they do not provide enough space for discussion and an in-depth presentation of the upcoming features. This list is not ordered in any way (importance, time-to-release, ...) and should only be regarded as a collection of ideas and reminders.

### Mutation records

There are interfaces like `IMutationObserver`, `IMutationObserverInit` and `IMutationRecord` that need to be implemented. A skeleton implementation of these interfaces is already available in the *Foundation/Mutations* directory.

These interfaces can act like generic notification listeners, that fire when something in the DOM changes. They would be also used internally by nodes, which may need to know when their content changes. As an example: The `HTMLStyleElement` needs to know when its content changes, since the new content has to be parsed and evaluated.

More information can be found at:
* [HTML5 Rocks Introduction](http://updates.html5rocks.com/2012/02/Detect-DOM-changes-with-Mutation-Observers)
* [MDN Mutation Observer](https://developer.mozilla.org/en/docs/Web/API/MutationObserver)
* [W3C DOM 4](http://www.w3.org/TR/2014/WD-dom-20140710/#mutation-observers)
* [WHATWG DOM Standard](http://dom.spec.whatwg.org/#mutation-observers)

### Provide various Uri implementations

An URI parser has been included within AngleSharp. This parser is nearly finished, but its too tightly bound to `Location`, which is currently the only implementation of `ILocation`. This may have been a good way at first, but right now it seems to be too constraint.

What is required is a really slim `Uri` like type. The one from .NET should only be used for external interfaces. The `Location` object must be live, i.e., it must be possible to attach handlers (internally), that fire when the content changes. This is necessary, as, e.g., a `Document` needs to know if a part of the Uri changed. If, for instance, the hash part (in Uri usually called fragment) changes, a `HashChanged` event has to be fired (from the `Document`). Otherwise, if any other part changed, the `Document` has to be reloaded.

More information can be found at:
* [W3C Location IDL](http://www.w3.org/TR/html5/browsers.html#the-location-interface)
* [WHATWG URL Standard](http://url.spec.whatwg.org/)
* [RFC3986 Specification](https://datatracker.ietf.org/doc/rfc3986/)

### PseudoElement integration

CSS provides several extensions to the DOM described in the HTML standard. One of these extensions is the integration of so-called pseudo elements. These elements do not really exist in the DOM, however, they can be queried and they are also part of the visual tree.

A pseudo element is not like a real element, and it only implements a special interface IDL, which will be called `IPseudoElement` in AngleSharp. Most importantly this interface implies the implementation of the `IGetStyleUtils` interface. So, even though a pseudo element is not a real element, it has the most important properties, which are required for being part of the drawing process.

More information can be found at:
* [W3C CSSOM PseudoElement](http://dev.w3.org/csswg/cssom/#pseudoelement)
* [W3C CSS3 Selectors](http://www.w3.org/TR/css3-selectors/)

### Improve async parsing

Asynchronous parsing is quite important. Even though standard (even large) processing may only take a few milliseconds, AngleSharp will also be used with sources that are (network) streams. There are two possible strategies: The first is to download everything before (asynchronous, and is an array of bytes), while the second is to continuously download data while processing the document. The latter has the advantage that even though the document may be long and the transfer may be broken at some point, at least parts of the document are already available.

The other advantage of the second approach is the possibility of starting other downloads, while the original one is still is progress. So instead of having one download after another, we have multiple downloads at once, which uses the available bandwidth even better.

AngleSharp will therefore try to implement the second approach. The `TextSource` class can already handle (network) streams well - and does use the "natively" provided asynchronous callback possibilities. Nevertheless, the `ParseAsync` method only relies on the synchronous one, wrapping it in another `Task` (which is just another `Thread` in this scenario).

The idea is to provide a real asynchronous method, i.e. a method that makes use of the async methods provided in `TextSource`. This will eventually result in a lot of copy / paste with only a few changes, but it is worth the duplication. Of course, some techniques to reduce duplication have to be used to minimize maintenance.

As an important hint here: Any `await` call should be only used with `ConfigureAwait(false)`. This is required to ensure that calling the method synchronously will not result in any deadlocks regardless of the environment.

### Extend IWindow interface

Central for any interaction with the DOM (at least from the perspective of a (JavaScript) developer) is the (root) context object, usually a `Window` object. AngleSharp uses the `IWindow` interface as IDL for such objects. Right now the class `AnalysisWindow`  is the only implementation. Its purpose is to be used for in-depth DOM analysis under certain different settings (device-type, resolution, geometry, ...).

The main idea is that the configuration may be extended to support create a proper instance of an `IWindow` instance. This instance is then used by an `IDocument` realization. Therefore custom implementations should be normal, and not complicated.

Nevertheless, right now the interface is lacking a lot of methods / properties that can be found in the official IDL. These have to be added (in a consistent way). Also it might be useful to have a default implementation, which is maybe called `Window`. Such an implementation could be used to drastically reduce the required afford for a custom implementation.

More information can be found at:
* [W3C Window Module v1](http://www.w3.org/TR/Window/)
* [MDN Window](https://developer.mozilla.org/en-US/docs/Web/API/Window)
* [CSS View Model](http://www.w3.org/TR/cssom-view/)
* [WHATWG DOM Standard](http://www.whatwg.org/specs/web-apps/current-work/#the-window-object)
* [Selection extension](https://dvcs.w3.org/hg/editing/raw-file/tip/editing.html#dom-document-getselection)

### Complete the IDocument interface

The central node of a document is certainly the `IDocument` object itself. It is the owner of every attached node (directly or indirectly) and it has the connection to the `IWindow` object eventually. Currently it also has the `IConfiguration` instance attached, however, not visible from the outside (this may change in the future, but it will never be decorated with a `DomNameAttribute`).

Right now the `IDocument` interface is missing some properties / methods that are included in the official specification. While some of these members do not contribute much (at least at the moment), others would certainly be interesting. One example is the `currentScript` attribute, which represents the currently executed `HTMLScriptElement`.

Also the command API is not implemented, however, all the required interfaces are already integrated.

All in all, the `IDocument` interface and its implemention (`Document`) need to be completely finished. It would also be nice if `Document` would be `internal`, however, further investigation in this matter is required, before a decision can be made.

More information can be found at:
* [WHATWG Document Object](http://www.whatwg.org/specs/web-apps/current-work/multipage/dom.html#the-document-object)
* [MDN Document](https://developer.mozilla.org/en-US/docs/Web/API/document)
* [W3C DOM2 (HTMLDocument), now merged into Document](http://www.w3.org/TR/DOM-Level-2-HTML/html.html#ID-26809268)
* [PointerLock extension](https://dvcs.w3.org/hg/pointerlock/raw-file/default/index.html#extensions-to-the-document-interface)
* [CSSOM extensions](http://dev.w3.org/csswg/cssom/#extensions-to-the-document-interface)
* [W3C DOM3 (Document)](http://www.w3.org/TR/DOM-Level-3-Core/#i-Document)
* [W3C DOM4 (Document)](http://www.w3.org/TR/2014/WD-dom-20140710/#interface-document)

### Event handling

The ability to add or remove event listeners, along with the `dispatch` function have been included. What is missing, is the transformation of all .NET event handlers to their explicit form.

Consider the following example:

    public event EventListener Aborted;

This is an implicit event handler. The C# compiler will create a backing delegate field, which will be initialized to `null`. The add += and remove parts -= will be used when these operators are applied on the `Aborted` field.

A transformation would now result in the following code:

    public event EventListener Aborted
    {
        add { AddEventListener(EventNames.Abort, value); }
        remove { RemoveEventListener(EventNames.Abort, value); }
    }

Here the backing field is no longer generated. We explicitely define the add and remove methods, which will just call the `AddEventListener` / `RemoveEventListener` methods. The name of the event can be found at the MDN event reference. Usually it is the official DOM name, e.g., *onabort*, without the *on*-prefix.

This will be added to the `EventNames` class as a readonly static field:

    public static readonly String Abort = "abort";

In the end this will save a lot of unnecessary pointers within a DOM object, which should be benificial for the performance.

More information can be found at:
* [WHATWG WebApp APIs](http://www.whatwg.org/specs/web-apps/current-work/multipage/webappapis.html#eventhandler)
* [MDN event reference](https://developer.mozilla.org/en-US/docs/Web/Events)

### Define UI handling

...

### Finish style resolution

...

More information can be found at:
* [W3C DOM2 View](http://www.w3.org/TR/DOM-Level-2-Style/css.html#CSS-CSSview-getComputedStyle)
* [W3C CSSOM getComputedStyle](http://dev.w3.org/csswg/cssom/#dom-window-getcomputedstyle)
* [W3C CSSOM resolved values](http://dev.w3.org/csswg/cssom/#resolved-values)

### Rework core DOM algorithms

...

More information can be found at:
* [WHATWG DOM Standard](http://dom.spec.whatwg.org/)

### Reshape CSS API

...

More information can be found at:
* [W3C CSSOM](http://dev.w3.org/csswg/cssom/#the-getstyleutils-interface)

### Provide further extension points

For instance an automatic file system buffer, which (obviously) requires access to the file system. Additionally storage might require access to the file system, but maybe in a different form. Also media types such as video, audio or image will require access to video and audio streaming / playing, as well as image displaying.

...

### Possibility of (simple?) XPath parsing

Right now CSS selectors is the way of querying the document. Nevertheless, there are people who are quite dissatisfied with this solution. Most of those people are not web developers, and are familiar with even more powerful queries in the form of XPath. Unfortunately XPath is currently not support on a standard level.

It must be evaluated how much effort / code a XPath query engine (simple is enough, but it is has to be standard conform) requires. If it could be implemented with limited time efforts, then it should be included. Otherwise the possibility of including other / arbitrary query engines must be evaluated. In general this could be a very interesting path.

More information can be found at:
* [W3C XPathEvaluator IDL](http://www.w3.org/TR/DOM-Level-3-XPath/xpath.html#XPathEvaluator)
* [W3C XPath Specification](http://www.w3.org/TR/xpath/)