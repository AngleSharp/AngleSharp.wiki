## Requirements

AngleSharp comes currently in one flavor: as a portable library with target profile 78. This means that AngleSharp can be used in projects that

* Have a .NET-Framework 4.5 or higher requirement
* Are used as Windows store app (formerly known as Metro)
* Have create apps for the Windows Phone 8 platform

Most of the features of the library do not require .NET 4.5, which means you could create your own fork and modify it to work with previous versions of the .NET-Framework.

Once another flavor is rolled out (presumably for the .NET 4.0, not lower), this section will be updated.

## Getting AngleSharp over NuGet

The simplest way of integrating AngleSharp to your project is by using NuGet. You can install AngleSharp by opening the Package Manager console (PM) and typing in the following statement:

    Install-Package AngleSharp

You can also use the graphical Library Package Manager ("Manage NuGet Packages for Solution"). Searching for "AngleSharp" in the official NuGet online feed will find this library.

## First steps

In the most simple case you have already a document source and want it to be parsed. This could look like the following:

    using System;
    using AngleSharp;
    
    class MyClass {
        static void Main() {
            var document = DocumentBuilder.Html("&lt;h1&gt;Some example source&lt;/h1&gt;&lt;p&gt;This is a paragraph element");
            //Do something with document like the following

            Console.WriteLine("Serializing the (original) document:");
            Console.WriteLine(document.ToHtml());

            var p = document.CreateElement("p");
            p.TextContent = "This is another paragraph.";

            Console.WriteLine("Inserting another element in the body ...");
            document.Body.AppendChild(p);

            Console.WriteLine("Serializing the document again:");
            Console.WriteLine(document.ToHtml());
        }
    }

Of course one could go further and perform a lot more DOM manipulations.

So what is the `DocumentBuilder`? This is a class that enables us to trigger all the required steps to create a document, parse some source and generate the DOM. HTML is quite relaxed about possible errors. There is nothing like exceptions, just some error messages (that could be received) that could be treated like warnings.

This is different from XML. Here we can actually enter undefined states, which will throw exceptions. AngleSharp will not handle these exceptions for you (in fact AngleSharp will throw these exceptions). So it's your job to do some error handling when dealing with XML. 

## The DOM

The idea behind AngleSharp is to provide state-of-the-art parsers (for CSS, HTML and XML), which generate the same DOM as a browser would do. The same DOM means that the same API is used as known from JavaScript / from current browsers. This API is standardized and well-known among web developers.

The whole DOM has been transported to a logical class structure. A part of this structure could be resolved as the following picture shows.

![The DOM as class relations](http://www.codeproject.com/KB/library/609053/dom.png)

There are some restrictions to the DOM:

- One cannot just create elements - there are always factories somewhere
- Inheritance of known elements is not possible
- Modifications of the DOM have to follow the given paths

This means that one cannot write code like

    var paragraph = new HTMLParagraphElement();

as this is also not possible in e.g. JavaScript. What one requires is an instance of the `HTMLDocument` class. If we assume that this instance is called `document` we can now write

    var paragraph = document.CreateElement("p");

which creates the paragraph (&lt;p&gt;) element and assigns the given document as the owner of the node. As in the JavaScript / DOM world, we did not append the paragraph anywhere in the document.

On the other side those restrictions result in all constructors being marked as `internal`. This prevents inheritance (even though the class might be not `sealed`) and requires users to follow the given paths.

_to be continued_