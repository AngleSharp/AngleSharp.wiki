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