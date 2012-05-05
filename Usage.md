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

    /path/to/peter-parser/peter-parser/parser.rb:a_line_number:in `prepare': Could not find an URL to parse on {} (PeterParser::NoURLOnJob)

Of course! In your urge to run our parser we forgot to tell it what will it be parsing! This can be done by passing a _job description_ (which is just a Hash, really) to it. By default, the only thing being passed through this Hash is the target URL, but there are some ways to pass further information. This will not be explained here, but on more advanced documents. So, this will work:

    MyParser.run({'url' => an_url})

No errors this time, huh? What you say? It's returning _nil_?

Oh, well! Not only did we forget to tell our parser what is it going to parse, but also HOW it's going to do it. Thanks to PeterParser, it's really, really, really easy to do that. All you have to do is define an _extractor_ on your class. Try this:

    class MyParser < PeterParser::Parser
        @extractor = "Hello World!"
    end

You can actually put anything on that extractor. Really, any kind of **Object**. The problem: most **Objects** will just be returned as-is. In order to do any meaningfull processing, you have to plug there what I'll be calling _components_.

So what's a _component_? It's any object that's prepared to be processed by PeterParser. You see, Ruby interprets the _extractor_ at class-level and the parsing is done at instance-level (mostly, so that I can make sure that you can _run_ the same parser twice and get the same result - given, of course, the page does not change). So, every processing done over this _extractor_ is lazy: Ruby interprets the _extractor_ and just keeps in a queue everything that has to be done. Later, when the parsing really happens, this queue is consumed and it returns the result of the processing chain.

Back to _components_: along with a few nice out-of-the-box _components_, I've made sure that some Ruby native **Objects** (like **Array** and **Hash**) are _components_ too. This was done through some tweaking into those **Objects** (and the **Kernel** itself). I know it's not the best thing to do, but it's what they say: _"You can't make a lemonade without breaking a few eggs"_.

So, let's say I want to plug a **Hash** in my _extractor_:

    class MyParser < PeterParser::Parser
        @extractor = {
            'phrase' => 'Hello World!',
            'a_number' => 2,
        }
    end

We're still handling with things that are immutable: all values inside this **Hash** will be the same regardless of the page being parsed. In order to actually acquire information from pages (the actual parsing), enter an awesome thing called XPath (you can learn about it [here](http://www.w3schools.com/xpath/default.asp)) and the _component_ that handles them: **XPathSelector** (actually, **PeterParser::Components::XPathSelector**).

Let's say you want to get the _source_ for every image in a page. If you know XPath enough, you know that the XPath that brings you this is _'//img/@src'_. So, let's say I want to store these _sources_ in an _'images'_ field on a Hash. The appropriate code would be:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => PeterParser::Components::XPathSelector.new('//img/@src'),
        }
    end

This seems kind of burdening, especially since you will be handling with a lot of XPaths. So, there's another way, a easier way to do it. Are you ready? Here:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src'),
        }
    end

Much easier, aye? Alright, so `x('//img/@src')` returns an **Array** with every image on a page. But what if I want only the first 2 images? Then you can pass a **Range** parameter:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src', 0..1),
        }
    end

This will return the corresponding slice of that same **Array**. The same works for usual access over an index of an **Array**:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src', 1),
        }
    end

BE CAREFUL! The above will return one **element**, not a slice of the array. In this case, it will probably be a **String** or _nil_ if there's less than 2 images on that page.

So, fine! We have acquired info from that page! Yay! But it does not fit everything you want, right? Let's say that, for any reason in this world, you want those _sources_ to be all joined into a giant **String**, separated by spaces. Remember I talked about that processing queue? That's when it takes place: we can almost always pass blocks (almost as in "every time the Ruby syntax allows") to our _components_ so that they get processed after the _components_ themselves are resolved. So, to transform our **Array** into that big **String** is really easy:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src'){|ar| ar.join(' ')},
        }
    end

But that's not all, let's say that, instead of transforming the whole array, you wanted to make a _map_ over it, applying some kind of transformation to every one of its elements. Using the notation above, to uppercase every String on that array, we could do as follows:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src'){|ar| ar.map{|str| str.up}},
        }
    end

It's not very difficult, but it's something you ought to be doing lots and lots of times. There's a shortcut to it, which is: instead of appending a block to the **XPathSelector**, you call a `.iter` function (named after _iterate_) over it and append a block **after** that:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src').iter{|str| str.upcase},
        }
    end

Very clean, very intuitive. This will work for any returning object that responds to `.map`. You can even call the iteration after a regular block. Let's, for example, reverse the **Array** before uppercasing the **Strings**:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src'){|ar| ar.reverse}.iter{|str| str.upcase},
        }
    end

The problem this iterating function brings is that we have somehow killed the possibility of actually working on the array as a whole **after** the iteration happens. Fear not, for there's also a similiar way of appending 'regular' blocks to the processing chain, through the `.pproc` function (named after _postprocess_) appended by a block:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src').iter{|str| str.upcase}.pproc{|ar| ar.join(' ')},
        }
    end

The `.pproc` function works the same way that appended blocks:

    class MyParser < PeterParser::Parser
        @extractor = {
            'images' => x('//img/@src').pproc{|ar| ar.join(' ')},
            # The above is the same as:
            'images' => x('//img/@src'){|ar| ar.join(' ')},
        }
    end

You can chain `.pproc` and `.iter` as much as you like, just keep in mind that sometimes the **Object** that comes out of each processing node may be different to its bones from the one entering it.