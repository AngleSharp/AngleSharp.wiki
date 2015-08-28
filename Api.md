## AngleSharp API

AngleSharp has been created with a useful, yet standard complient API. If you just care about parsing a single document or stylesheet, then you can always just use the various parsers, such as the `HtmlParser` or the `CssParser`. In most cases (parsing and using webpages) we recommend the `BrowsingContext` located in the `AngleSharp` namespace. This namespace also contains some types with extension methods and a `Url` class that strictly follows the algorithms described in the WHATWG specification.

The `AngleSharp.Attributes` namespace also features the attributes being used to decorate the interfaces (and enumerations and delegates). Here we have:

* `DomAccessorAttribute` for defining special accessors such as getters, setters or deleters
* `DomHistoricalAttribute` to indicate an obsolete status
* `DomDescriptionAttribute` to store a description string for a DOM part
* `DomNoInterfaceObjectAttribute` to declare a type being interfaced only, i.e. no object realization available
* `DomPutForwardsAttribute` to set the name of the method of the related object, where input should be forwarded
* `DomNameAttribute` to represent the original API name

The API of the interfaces / DOM objects has been changed in such a way, that it is still the original DOM API (nothing is missing), but with naming and types being .NET conform and (hopefully) easier to work with.

### Configuration

The `IConfiguration` is the main interface for extending AngleSharp. If we do not care, we do not have to supply AngleSharp with an instance of `IConfiguration` for parsing documents or URLs. In that scenario a default configuration will be considered.

This default configuration can be chosen by calling the method `SetDefault` on the `Configuration` class. We only need to pass in an instance of the custom configuration to use as the default configuration. The `Configuration` class is the default implementation of the `IConfiguration` interface. The default implementation is usually a good starting point for providing custom configurations.

The role of an `IConfiguration` object is to provide an enumeration of services (all implementing the `IService` interface) to use, an `IEventAggregator`, if any, and to specify the culture to use. While the services extend the DOM beyond a mostly static version, the event aggregator makes receiving notifications from the DOM possible. The culture is important in parsing and interpretation of the DOM.

The following example sets the `Culture` of the new `IConfiguration` object:

	var config = new Configuration(culture: new CultureInfo("de-de"));

If no `Culture` is specified, the culture from the currently active thread will be taken.

Another possible way to do this is by using the extension methods. For example if only want to adjust the culture of the default configuration we can do the following:

	var config = Configuration.Default.SetCulture("de-de");

Please note that the `Configuration` is immutable by default and all extension methods will either return the current instance (unmodified) or a new object (modified compared to the originally passed one).

Additionally we might create our own class that is more convinient and flexible than the immutable implementation. We could either extend the default implementation, or implement the interface. Note, however, that the extension methods should actually make working with the `IConfiguration` pretty easy and straight forward.

Implementing the interface is also possible, but requires of course more work, since every property or methods needs to be re-implemented. However, since the properties of the default implementation are not `virtual`, it might be the only chance for providing the desired setup. In general there should be only few reasons to implement `IConfiguration` ourselves.

### Future thoughts

The `AngleSharp.Css.Values` namespace contains a set of types used in the CSSOM, such as:

* `Angle` to represent angular values
* `Color` to represent color (ARGB) values
* `Frequency` to represent frequencies
* `Length` to represent length values
* `Number` to represent numbers in the CSSOM
* `Percent` to wrap percentage numbers
* `Priority` to give priority for CSS selectors
* `Resolution` to represent resolution values
* `Time` to represent time (spans)
* `TransformMatrix` to store tranformation information

The CSSOM is quite rich and is not fully available right now. The CSSOM will probably be partially cut out of the core library and integrated to another library.