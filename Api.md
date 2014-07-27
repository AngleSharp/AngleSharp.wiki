## AngleSharp API

AngleSharp has been created with a useful, yet standard complient API. If you just care about parsing a single document or stylesheet, then you can just go forward and use the `DocumentBuilder` located in the `AngleSharp` namespace. This namespace also contains general types, that might be useful when working with the DOM.

In particular the following structures are used within the CSSOM:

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

The main namespace also features the attributes being used to decorate the interfaces (and enumerations and delegates). Here we have:

* `DomAccessorAttribute` for defining special accessors such as getters, setters or deleters
* `DomHistoricalAttribute` to indicate an obsolete status
* `DomDescriptionAttribute` to store a description string for a DOM part
* `DomNameAttribute` to represent the original API name

The API of the interfaces / DOM objects has been changed in such a way, that it is still the original DOM API (nothing is missing), but with naming and types being .NET conform and (hopefully) easier to work with.

### Configuration

TBD