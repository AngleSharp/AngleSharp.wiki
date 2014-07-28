## Missing implementation

Current status: Last release (**v0.6**).

This document is supposed to give an overview over the missing functionality of AngleSharp. Every feature listed here will eventually be part of the final AngleSharp v1.0 release. In particular the following methods / classes have not been implemented yet.

### Document ###

The `Document` class is responsible for keeping the HTML DOM tree and producing DOM related objects such as elements, iterators and more. We miss the following methods:

* `IEvent CreateEvent(String type)`
* `IDocument OpenNew(String type = "text/html", String replace = null)`

Since the DOM event model is not implemented in the current version, the first point is an obvious miss. The second method will be implemented in v0.7 the latest.