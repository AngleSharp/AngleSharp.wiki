## Extension points

AngleSharp is supposed to create an universal HTML5 parser that is accessible in the .NET world and written completely in managed code. However, some applications may want to go beyond the parser. The parser alone would require a lot of help from the outside to create the DOM.

In order to supply users of AngleSharp with a full DOM implementation, AngleSharp extends the HTML5 parser with a real DOM implementation. Nevertheless, this again brings some additional dependencies. What if, e.g., the `HTMLAudioElement` should play audio from its source? Of course one could just write a wrapper around the element, reading out the `Source` and supervising changes. But then this one wrapper would probably be incompatible (and / or behave differently) than the rest of the DOM.

This inconsistency is avoided by definining such external behavior in form of interfaces. Objects implementing such an interface might be registered to be used within AngleSharp. 

In this page the various extension points will be listed and explained. Currently missing (but planned) interfaces will be sketeched.

### IStyleEngine

AngleSharp already includes a CSS parser. This was one of the design goals of AngleSharp. Additionally it is required, since the (HTML) DOM is strongly coupled to CSS on some points. One example would be the `querySelector` and `querySelectorAll` methods. These methods require a CSS parser (or at least a CSS selector parser). In the end an object that is able to match certain elements is produced.

Nevertheless, an HTML browser may or may not know other styling possibilities than CSS. Currently CSS is used by default (and without specifying, e.g., `text/css` in the `type` attribute). However, one could register a style parser for a certain (or multiple) such types. Following this way, it is also possible to register a custom CSS parser, overriding the currently provided one.

### IScriptEngine

AngleSharp does not provide a script engine by default. Of course any JavaScript engine would be a great addition, since JavaScript is the programming language of the web.

However, right now there are no intentions in providing an official / integrated solution. The `AngleSharp.Scripting` project that is contained in the solution, is a sample project, to demonstrate how simple it is to write such an extension.

Finally we have to think about allowing C# as a scripting language. This would certainly be possible. Backed up with scriptcs or any other solution (Roslyn?) this would be a great addition, which could also be something different. In the long run it is great that AngleSharp supports multiple scripting engines.

Registering a scripting engine and providing scripting capabilities are two different pairs of shoes. AngleSharp requires the user to activate scripting (indifferent if scripting engines are available or not) before scripts are being executed.