## AngleSharp API

AngleSharp has been created with a useful, yet standard complient API. If you just care about parsing a single document or stylesheet, then you can just go forward and use the `DocumentBuilder` located in the `AngleSharp` namespace. This namespace also contains some types with extension methods and a `Url` class that strictly follows the algorithms described in the WHATWG specification.

The `AngleSharp.Css` namespace contains a set of types used in the CSSOM, particularly with declarations:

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

This default configuration can be chosen by calling the method `SetDefault` on the `Configuration` class. We only need to pass in an instance of the custom configuration to use as the default configuration. The `Configuration` class is the default implementation of the `IConfiguration` interface.

The default implementation is usually a good starting point for providing custom configurations. Either by setting the values of an instance, or by deriving from the class and overriding methods.

The following example sets some values of the default `Configuration` implementation:

	var config = new Configuration
	{
		IsStyling = false,
		IsScripting = false,
		IsEmbedded = false,
		Culture = new CultureInfo("de-de")
	};

Some of these properties haven't been changed in the previous example. For instance the `IsScripting` property is already set to `false` by default.

Additionally we might create our own class that is more convinient and flexible than the default implementation. We could either extend the default implementation, or implement the interface.

Let's see an example of extending the default implementation:

	class MyConfiguration : Configuration
	{
		List<ParseErrorEventArgs> _errors = new List<ParseErrorEventArgs>();

		// Provides Access to the occurred errors.
		public IEnumerable<ParseErrorEventArgs> Errors
		{
			get { return _errors; }
		}

		public override IRequester GetRequester()
		{
			// Return e.g., our own HttpClient wrapper here
			return new MyHttpClient();
		}

		public override void ReportError(ParseErrorEventArgs e)
		{
			// Prints the error in the Debug console
			base.ReportError(e);
			// Adds the eror to the list of errors
			_errors.Add(e);
		}
	}

Implementing the interface is also possible, but requires of course more work, since every property or methods needs to be re-implemented. However, since the properties of the default implementation are not `virtual`, it might be the only chance for providing the desired setup.

The configuration has some useful extension methods. In general it is a good idea to offer extension methods for `IConfiguration` or `Configuration` (if adding or removing services is required). This enables an easy usage.