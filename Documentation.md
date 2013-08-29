## Requirements

AngleSharp comes currently in one flavor: as a portable library with target profile 78. This means that AngleSharp can be used in projects that

* Have a .NET-Framework 4.5 or higher requirement
* Are used as Windows store app (formerly known as Metro)
* Have create apps for the Windows Phone 8 platform

Most of the features of the library do not require .NET 4.5, which means you could create your own fork and modify it to work with previous versions of the .NET-Framework.

Once another flavor is rolled out (presumably for the .NET 4.0, not lower), this section will be updated.

## Getting AngleSharp over NuGet

The simplest way of integrating AngleSharp to your project is by using NuGet. You can install AngleSharp by opening the Package Manager console (PM) and typing in the following statement:

`Install-Package AngleSharp`

You can also use the graphical Library Package Manager ("Manage NuGet Packages for Solution"). Searching for "AngleSharp" in the official NuGet online feed will find this library.

## First steps

In the most simple case you have already a document source and want it to be parsed. This could look like the following:

`    using System;
    using AngleSharp;
    
    class MyClass {
        static void Main() {
            var document = DocumentBuilder.Html("&lt;h1&gt;Some example source&lt;/h1&gt;&lt;p&gt;This is a paragraph element");
            //Do something with document like the following
            Console.WriteLine("Serializing the (original) document:");
            Console.WriteLine(document.ToHtml());
            Console.WriteLine("Inserting another element in the body ...");
            var p = document.CreateElement("p");
            p.AppendText("This is another paragraph.");
            document.Body.AppendChild(p);
            Console.WriteLine("Serializing the document again:");
            Console.WriteLine(document.ToHtml());
        }
    }`

Of course one could further and perform a lot more DOM manipulations.

## The DOM

The idea behind AngleSharp is to provide state-of-the-art parsers (for CSS, HTML and XML), which generate the same DOM as a browser would do. The same DOM means that the same API is used as known from JavaScript / from current browsers. This API is standardized and well-known among web developers.

_to be continued_