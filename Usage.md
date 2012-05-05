I'm putting a lot of effort into making PeterParser an easy and intuitive parsing engine. Once you get the basics it should be not difficult to assemble any kind of parser.

The first thing to do is defining a class which extends **PeterParser::Parser**:

    class MyParser < PeterParser::Parser
    end

The default Parser is an HTML Parser and it fetches files from the Interwebs.
To transform it in an XMLParser, you can do the following:

    class MyParser < PeterParser::Parser
        include PeterParser::XMLParser
    end

The same goes for fetching local files:

    class MyParser < PeterParser::Parser
        include PeterParser::LocalFile
    end

You can even combine both of them!

Those are called _behaviours_. More of them will be added in the future, but it is really simple to code your own behaviours if you wish to.

So, you now have your Parser (yuppie!) and you can now run it. You do that by, well, you know what? You call:

    MyParser.run()

Yep, it's that easy. Did you tried it? You did? It raised an error? What?

    /path/to/peter-parser/peter-parser/parser.rb:a_line_number:in `prepare':
            Could not find an URL to parse on {} (PeterParser::NoURLOnJob)

Of course! In your urge to run our parser we forgot to tell it what will it be parsing! This can be done by passing a _job description_ (which is just a Hash, really) to it. By default, the only thing being passed through this Hash is the target URL, but there are some ways to pass further information. This will not be explained here, but on more advanced documents. So, this will work:

    MyParser.run({'url' => an_url})

No errors this time, huh? What you say? It's returning _nil_?

Oh, well! Not only did we forget to tell our parser what is it going to parse, but also HOW it's going to do it.