PeterParser is a parsing engine built on Ruby.

It currently supports HTML/XML parsing, but it's really easy to write plug-ins so that it parses different file structures. Native support for JSON and other filetypes will be added in the future, too.

To do the HTML/XML parsing it depends heavily on [Nokogiri](http://nokogiri.org/), future releases shall be more agnostic about this, adding the possibility of using other 'frameworks' in between.

Future releases will also star MongoDB and MySQL plug-ins, for post-processing automatic storage. I also have a strong desire for writing a plug-in for dealing with [Resque](https://github.com/defunkt/resque) so that parsers can easily be transformed into full-fledged crawlers*.

I would heavilly thank you for any feedback on anything related. Or not related.

*There's a subtle Spiderman joke here.