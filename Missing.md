## Missing implementation

Current status: Last release (**v0.7**).

This document is supposed to give an overview over the missing functionality of AngleSharp. Every feature listed here will eventually be part of the final AngleSharp v1.0 release. In particular the following methods / classes have not been implemented yet. 

We will only list methods / functionality that is accessed from the outside, not implementation-specific methods. Such functions are listed as part of the TODO Wiki page.

### Extensions

These are extension methods for a possible multitude of types.

* `QueryXpath` is currently not implemented - contribution welcome

Extension methods are usually only available, when they are implemented. Therefore the ones mentioned above are exceptions to this rule and should be considered avoided.

### Document

The `Document` class is responsible for keeping the HTML DOM tree and producing DOM related objects such as elements, iterators and more. We miss the following methods:

* `DefaultView` is just a dummy field

These two methods will be implemented in v0.7. They both require the (current) browsing context, which will be created / set over the provided configuration. Having a browsing context is optional, to limit AngleSharp.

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

Some of these might be outdated and therefore should be removed from the `ICssStyleDeclaration` interface anyway. If this is the case then no corresponding `ICssProperty` specialization has to be created.