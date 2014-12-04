## General considerations

The library is not small (its not huge either), which makes preloading or "warming-up" (or using NGen) a candidate for productive usage. The first runs will always be slower than the following. This is a property of C# / the MSIL (or the JIT process in general), which has nothing to do with AngleSharp.

AngleSharp has been written with performance in mind. Actually the priority is:

1. Standard conformance
2. Performance
3. Helpers / extensions
4. Something no one cares about ;)

Even though there are still optimizations possible (since everything had to be working first, i.e. standard conformance has been considered), the performance is promising. Parsers in established web browsers (usually written in C/C++) will still have a faster execution time, but for a completely managed process the whole parsing / DOM creation procedure is very fast.

In the following AngleSharp will be compared to other popular libraries, which are either very popular (like the HtmlAgilityPack) or ambitious (like CsQuery).

## Comparison with the HtmlAgilityPack

The HtmlAgilityPack (HAP) is a good comparison target, since it is most used and established since a long time. Obviously AngleSharp is a great replacement for HAP due to the following reasons:

* Standardized HTML5 parsing model
* Much better error correction / handling
* Also parses SVG / MathML elements correctly
* Can handle CSS (selectors, rules, ...)
* Better performance

While the first points are all quite obvious and clear (that is why AngleSharp has been developed in the first place), the last point is controversial.

To proof this point a small test program has been written. The following code snippet represents the kernel of this program.

    static async Task<Int64> Test(Func<String, Int64> test, String source)
    {
        var min = Int64.MaxValue;

        for (int i = 0; i < 20; i++)
            min = Math.Min(min, await Task.Run(() => test(source)));

        return min;
    }

    static Int64 TestAngle(String source)
    {
        var sw = Stopwatch.StartNew();
        DocumentBuilder.Html(source);
        sw.Stop();
        return sw.ElapsedMilliseconds;
    }

    static Int64 TestAgility(String source)
    {
        var sw = Stopwatch.StartNew();
        var document = new HtmlDocument();
        document.LoadHtml(source);
        sw.Stop();
        return sw.ElapsedMilliseconds;
    }

This program then calls the `Test` method with the source code of several webpages. All of them are quite important / used very often and some of them are quite big. The biggest is definitely the official W3C syntax specification. 

The following image shows the outcome of running this test.

![Comparison AngleSharp HtmlAgilityPack](http://www.florian-rappl.de/img/0/comparison_as_hap_csq.png)

Note that we took the lowest wall-time in 20 trials. The outcome details change slightly if we take the average - since AngleSharp has more code-paths and therefore requires a greater mix in warm-up runs than the HAP, however, the overall outcome is still the same with AngleSharp being faster.

The only entry where HAP excels is "GoogleNews". This is, however, a false impression. The true speedup comes from omitting the (large) inline style-sheet. Here AngleSharp has to parse CSS as well, which of course takes some additional time. The official benchmark program below excludes such edge cases by disabling CSS parsing (therefore only HTML parsing is benchmarked as intended).

## Comparison with CsQuery / validator.nu HTML parser

The CsQuery project aims to be a C# port of jQuery. To parse HTML a port of the validator.nu HTML5 engine has been selected. The validity of the resulting DOM should therefore on an equal level as AngleSharp, however, since it is a port it will not use some features of C#, and will probably have some overhead. The above image also includes the performance measurement for the HTML parser.

The parsing performance is definitely worse than AngleSharp. AngleSharp has been measured in an early stage (v0.7.0), i.e. it is likely that the performance of AngleSharp will increase even further. While the CsQuery project is ambitious and contains some interesting ideas and features, AngleSharp tries to solve the problem from the other side - follow the standards first and add nice features on top afterwards. The past has shown that implementing fancy features or a non-standard, but better, API first, will lead to problems later on.

## Comparison with other solutions

One could also make comparisons to other projects. In the official **Performance** project (contained in the Visual Studio solution) you will find the *Majestic* (Majestic 13) parser. This one is nearly always faster than any other solution. Is it the right choice for your project? Probably not. The reason is simple: Majestic does not build a DOM, it also does not care about special tags, meanings and the HTML error correction. Basically Majestic is AngleSharp reduced to its tokenizer, with the tokenizer being a little bit simpler.

This is also the reason for excluding Majestic from the performance comparison. However, you are (for your own pleasure) of course allowed to include Majestic again. The code is already checked-in.

## Current performance

Currently the performance of AngleSharp is quite satisfying. On an Intel Core 2 Duo 2.4 GHz system with 6 GB of RAM we could gather the following statistics (from the official benchmark program).

                               RUNNING TESTS (v0.7.0)
    ============================================================================
                           AngleSharp           CsQuery        HTMLAgilityPack
    ----------------------------------------------------------------------------
    amazon                    12ms               26ms               25ms
    blogspot                   2ms                4ms               10ms
    smashing                   2ms                2ms                2ms
    youtube                   64ms               65ms               44ms
    weibo                      0ms                0ms                0ms
    en.wikipedia               9ms               10ms                8ms
    w3                         4ms                5ms                5ms
    yahoo                     14ms               32ms               55ms
    google                     2ms                3ms               10ms
    linkedin                   4ms                6ms               10ms
    pinterest                  3ms                2ms                9ms
    news.google               46ms               74ms               64ms
    baidu                      1ms                0ms                3ms
    codeproject               10ms               12ms               10ms
    ebay                      20ms               25ms               18ms
    msn                       10ms               13ms               15ms
    nbc                        9ms               14ms               13ms
    qq                        38ms              1500ms              91ms
    florian-rappl              1ms                1ms                1ms
    stackoverflow             29ms               37ms               29ms
    html5rocks                 1ms                1ms                1ms
    live                       0ms                0ms                1ms
    taobao                    14ms               47ms               12ms
    huffingtonpost            22ms               24ms               25ms
    wordpress                  1ms                1ms                1ms
    myspace                   17ms               56ms               23ms
    flickr                     7ms               16ms               30ms
    godaddy                   10ms               12ms               11ms
    reddit                    12ms               23ms               15ms
    nytimes                   19ms               23ms               17ms
    peacekeeper.futu...        2ms                1ms                2ms
    pcmag                     16ms               30ms               29ms
    sitepoint                  3ms                5ms                4ms
    html5test                  1ms                1ms                2ms
    spiegel                   24ms               29ms               29ms
    tmall                      4ms                7ms                5ms
    sohu                      36ms               137ms              78ms
    vk                         1ms                1ms                5ms
    wordpress                  1ms                1ms                1ms
    bing                       2ms                2ms                8ms
    tumblr                    13ms               26ms               42ms
    ask                        6ms                5ms                9ms
    mail.ru                   12ms               24ms               38ms
    imdb                      11ms               11ms               10ms
    kickass.to                 0ms                3ms                0ms
    360.cn                     8ms               10ms               15ms
    163                       68ms               109ms              122ms
    aliexpress                18ms               18ms               18ms
    netflix                    1ms                1ms                6ms
    ----------------------------------------------------------------------------
    Fastest                    35                  7                  8

This run has been made with the default setting of 5 repeats and 1 run. Fluctuations might be high and a representative run has to consider lots of repeats and runs.

At the moment the performance of AngleSharp seems to be better than HAP and about equal to CsQuery.
