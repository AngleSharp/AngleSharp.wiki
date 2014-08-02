## Missing implementation

Current status: Last release (**v0.6**).

This document is supposed to give an overview over the missing functionality of AngleSharp. Every feature listed here will eventually be part of the final AngleSharp v1.0 release. In particular the following methods / classes have not been implemented yet. 

We will only list methods / functionality that is accessed from the outside, not implementation-specific methods. Such functions are listed as part of the TODO Wiki page.

### Node

The `Node` class is the base for every `Node`. It directly implements interfaces such as `INode` and therefore implicitely `IEventTarget`.

* `void AddEventListener(String type, EventListener callback = null, Boolean capture = false)`
* `void RemoveEventListener(String type, EventListener callback = null, Boolean capture = false)`
* `Boolean Dispatch(IEvent ev)`

The DOM event model is still missing and therefore these methods are not usable at the moment. They will be implemented, however, and should be available in one of the next releases of AngleSharp.

### Document

The `Document` class is responsible for keeping the HTML DOM tree and producing DOM related objects such as elements, iterators and more. We miss the following methods:

* `IEvent CreateEvent(String type)`
* `IDocument OpenNew(String type = "text/html", String replace = null)`

Since the DOM event model is not implemented in the current version, the first point is an obvious miss. The second method will be implemented in v0.7 the latest.

### CSS (Properties)

The most important CSS properties are currently included, however, accessing their values is not always possible (or feels strange). This has to be simplified. Also some (currently missing) properties need to be implemented. In general a property is considered missing, if no class has been declared for it, but it mentioned in the `ICssStyleDeclaration` interface.

Some examples of missing properties:

* `Stroke`
* `StrokeDasharray`
* `StrokeDashoffset`
* `StrokeLinecap`
* `StrokeLinejoin`
* `StrokeMiterlimit`
* `StrokeOpacity`
* `StrokeWidth`
* `TextAlignLast`
* `TextAnchor`
* `TextJustify`
* `WordBreak`
* `WordWrap`
* `WritingMode`
* `Zoom`

Some of these might be outdated and therefore should be removed from the `ICssStyleDeclaration` interface anyway. If this is the case then no corresponding `CSSProperty` specialization has to be created.