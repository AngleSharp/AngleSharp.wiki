## AngleSharp examples

This is a (growing) list of examples for every-day usage of AngleSharp.

### Simple document manipulation

AngleSharp constructs a DOM according to the official HTML5 specification. This also means that the resulting model is fully interactive and could be used for simple manipulation. The following example creates a document and changes the tree structure by inserting another paragraph element with some text.

    static void FirstExample() 
    {
        var document = DocumentBuilder.Html("<h1>Some example source</h1><p>This is a paragraph element");
        //Do something with document like the following

        Console.WriteLine("Serializing the (original) document:");
        Console.WriteLine(document.DocumentElement.OuterHtml);

        var p = document.CreateElement("p");
        p.TextContent = "This is another paragraph.";

        Console.WriteLine("Inserting another element in the body ...");
        document.Body.AppendChild(p);

        Console.WriteLine("Serializing the document again:");
        Console.WriteLine(document.DocumentElement.OuterHtml);
    }

Here we use the `DocumentBuilder` to invoke the `HtmlParser` with the given source code. The parser will create a new `IDocument` instance, populate it by parsing the source and return the document. We can then query the document (or just iterate through the document nodes). In the example code above we also create another `IElement`, which is the `IHtmlParagraphElement`. This one is then appended to the `Body` node of the document.

### Getting certain elements

AngleSharp exposes all DOM lists as `IEnumerable<T>` like `IEnumerable<Node>` for the `NodeList` class. This allows us to use LINQ in combination with some already given DOM capabilities like the `QuerySelectorAll` method.

    static void UsingLinq()
    {
        var document = DocumentBuilder.Html("<ul><li>First item<li>Second item<li class='blue'>Third item!<li class='blue red'>Last item!</ul>");

        //Do something with LINQ
        var blueListItemsLinq = document.All.Where(m => m.TagName == "li" && m.ClassList.Contains("blue"));

        //Or directly with CSS selectors
        var blueListItemsSelector = document.QuerySelectorAll("li.blue");

        Console.WriteLine("Comparing both ways ...");

        Console.WriteLine();
        Console.WriteLine("LINQ:");

        foreach (var item in blueListItemsLinq)
            Console.WriteLine(item.ToText());

        Console.WriteLine();
        Console.WriteLine("CSS:");

        foreach (var item in blueListItemsLinq)
            Console.WriteLine(item.ToText());
    }

Since the `All` property of an `HTMLDocument` returns all `Element` nodes that are contained in a document, we can use it very efficiently with LINQ. On the other hand the `QuerySelectorAll` also returns (same as `All`) an `HTMLCollection` object. Hence this can be filtered with LINQ as well! Additionally this list is already filtered.

It is also possible to get the same as `All` with a selector - the special asterisk `*` selector:

        //Same as document.All
        var blueListItemsLinq = document.QuerySelectorAll("*").Where(m => m.TagName == "li" && m.ClassList.Contains("blue"));

Is this exactly the same? Actually no - `All` returns a so called _live_ DOM list, i.e. if we save the object somewhere we will always have access to the latest DOM changes.

### Getting single elements

Additionally we have the `QuerySelector` method. This one is quite close to LINQ statements that use `FirstOrDefault()` for generating results. The tree traversal might be a little bit more efficient using the `QuerySelector` method.

Let's see some sample code:

    static void SingleElements()
    {
        var document = DocumentBuilder.Html("<b><i>This is some <em> bold <u>and</u> italic </em> text!</i></b>");
        var emphasize = document.QuerySelector("em");

        Console.WriteLine("Difference between several ways of getting text:");
        Console.WriteLine();
        Console.WriteLine("Only from C# / AngleSharp:");
        Console.WriteLine();
        Console.WriteLine(emphasize.ToHtml());   //<em> bold <u>and</u> italic </em>
        Console.WriteLine(emphasize.ToText());   //boldanditalic

        Console.WriteLine();
        Console.WriteLine("From the DOM:");
        Console.WriteLine();
        Console.WriteLine(emphasize.InnerHtml);  // bold <u>and</u> italic
        Console.WriteLine(emphasize.OuterHtml);  //<em> bold <u>and</u> italic </em>
        Console.WriteLine(emphasize.TextContent);// bold and italic 
    }

The output commands try to demonstrate the differences between several ways of getting back strings from nodes. In fact the DOM property `OuterHTML` uses the `ToHtml()` version to generate the HTML code. The other variants are all different. While `ToText()` is just a helper to strip text (and omit unwanted text contents like in `<script>` tags), the other two variants behave like the official W3C specified properties, leaving everything as it is.

### Connecting JavaScript evaluation

The project also contains a sample JavaScript engine based on Jint (JavaScript Interpreter).

The sample starts by creating a customized version based on the pre-defined `Configuration` class. Here we just include another engine, located in `AngleSharp.Scripting` (namespace and project). It is important to also enable scripting. AngleSharp knows that having script engines and using them are two different things.

Here is the full sample code.

    static void SimpleScriptingSample()
    {
        //We require a custom configuration
        var config = new Configuration();

        //Including a script engine
        config.Register(new JavaScriptEngine());

        //And enabling scripting
        config.IsScripting = true;

        //This is our sample source, we will set the title and write on the document
        var source = @"<!doctype html>
            <html>
            <head><title>Sample</title></head>
            <body>
            <script>
            document.title = 'Simple manipulation...';
            document.write('<span class=greeting>Hello World!</span>');
            </script>
            </body>";
        var document = DocumentBuilder.Html(source, config);

        //Modified HTML will be output
        Console.WriteLine(document.DocumentElement.OuterHtml);
    }

This code just parses the given HTML code, encounters the provided JavaScript and executes it. The JavaScript will manipulate the document at the given point, changing the title of the document and appending some more HTML to parse. In the end we will see, that the printed (serialized) HTML is different to the original one.

### More complex JavaScript DOM interaction

Using JavaScript with AngleSharp is no problem. In the current state we can also easily use DOM manipulation like creating elements, appending or removing them.

The following example code performs DOM queries, creates new elements and removes existing ones.

    static void ExtendedScriptingSample()
    {
        //We require a custom configuration
        var config = new Configuration();

        //Including a script engine
        config.Register(new JavaScriptEngine());

        //And enabling scripting + styling (should be enabled anyway)
        config.IsScripting = true;
        config.IsStyling = true;

        //This is our sample source, we will do some DOM manipulation
        var source = @"<!doctype html>
            <html>
            <head><title>Sample</title></head>
            <style>
            .bold {
            font-weight: bold;
            }
            .italic {
            font-style: italic;
            }
            span {
            font-size: 12pt;
            }
            div {
            background: #777;
            color: #f3f3f3;
            }
            </style>
            <body>
            <div id=content></div>
            <script>
            (function() {
            var doc = document;
            var content = doc.querySelector('#content');
            var span = doc.createElement('span');
            span.id = 'myspan';
            span.classList.add('bold', 'italic');
            span.textContent = 'Some sample text';
            content.appendChild(span);
            var script = doc.querySelector('script');
            script.parentNode.removeChild(script);
            })();
            </script>
            </body>";
        var document = DocumentBuilder.Html(source, config);

        //HTML will have changed completely (e.g., no more script element)
        Console.WriteLine(document.DocumentElement.OuterHtml);
    }

In principle other JavaScript engines can be added as well. Of course manually wrapping the objects would give a superior performance compared to the automatic version that is based on reflection. Nevertheless the `AngleSharp.Scripting` project shows the possibilities and the basics of binding an existing JavaScript engine to AngleSharp.

### Events in JavaScript and C&#35;

The beginning of the following example is exactly the same as the previous two examples. We create a custom configuration, which contains the `JavaScriptEngine` engine. After enabling scripting (and styling in this case), we can parse our document.

The sample document of this example consists of a single script, that calls the `console.log` method. One time before adding a listener, another time after adding the listener.

The listener is called once the document is fully loaded. This happens after executing the provided JavaScript, hence we should see this event at the end. We also registered another event listener, which will be invoked once the custom event **hello** is dispatched.

    public static void EventScriptingExample()
    {
        //We require a custom configuration
        var config = new Configuration();

        //Including a script engine
        config.Register(new JavaScriptEngine());

        //And enabling scripting + styling (should be enabled anyway)
        config.IsScripting = true;
        config.IsStyling = true;

        //This is our sample source, we will trigger the load event
        var source = @"<!doctype html>
            <html>
            <head><title>Event sample</title></head>
            <body>
            <script>
            console.log('Before setting the handler!');

            document.addEventListener('load', function() {
            console.log('Document loaded!');
            });

            document.addEventListener('hello', function() {
            console.log('hello world from JavaScript!');
            });

            console.log('After setting the handler!');
            </script>
            </body>";
        var document = DocumentBuilder.Html(source, config);

        //HTML should be output in the end
        Console.WriteLine(document.DocumentElement.OuterHtml);

        //Register Hello event listener from C# (we also have one in JS)
        document.AddEventListener("hello", (s, ev) =>
        {
            Console.WriteLine("hello world from C#!");
        });

        var e = document.CreateEvent("event");
        e.Init("hello", false, false);
        document.Dispatch(e);
    }

We also register an event listener for this custom event in C#. Here we have intelli-sense and all other comfortable tools. After initiating the event via the official API we will recognize output from both - JavaScript and C# - registered event listeners.