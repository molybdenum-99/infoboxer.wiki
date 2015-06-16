# Helpers to work with Wikilinks

Many things in Wikipedia are based on **links**, especially internal ones
(named [Wikilinks](http://www.mediawiki.org/wiki/Help:Links#Internal_links)).
Infoboxer is pretty good with them.

For single link, you have:
* `#caption` -- link title (for `[[Albert Einstein]]` it will return
  "Albert Einstein", for `[[Albert Einstein|Einstein]]` it would be
  "Einstein";
* `#link` -- raw value of link name, "Albert Einstein for latter example;
* `#namespace`, `#name`, `#anchor`: for link like
  `[[Category:Countries#See also]]` it would return 'Category',
  'Countries', 'See also', respectively
* `#url` -- full url to linked page for opening in browser
* `#topic` -- it's like page name, but without some "refinement"
  part, as [specified by Wikipedia](https://en.wikipedia.org/wiki/Help:Pipe_trick).
  For "Phoenix, Arizona" it will be "Phoenix", for "Pipe (computing)"
  just "Pipe" (and there would be `#refinement`, returning 'Arizona' and
  'computing' respectively)
  * Use carefully! It will not always produce the expected effect: for ex.,
    page title about film "Me, Myself and Irene" will be splitted in topic
    "Me" and refinement "Myself and Irene"
* `#follow` -- will ask wikipedia API and return you linked page, already
  parsed!
  * You can even do something crazy like `page.wikilinks.select(&:bold?).follow` and
    receive array of ALL pages by all links

About the last feature, you should note that:
* Infoboxer as of current version don't able to do pagination on API requests,
  therefore you will receive only first 50 pages;
* As each received page is parsed on-the-fly, and for large pages it takes
  up to 0.5 sec, 50 links would be processed in errr some time
So, you should know what you do, when you use this!

For links in document (or inside any other node, containing links), you
have:
* `#wikilinks` -- return array (`Nodes`-wrapped one) of `Wikilink`, but
  only those **without any namespace**;
* `#wikilinks('Namespace')` will give you all links within namespace, and
  `#wikilinks(nil)` -- all links in all the namespaces;
* `#categories` -- is list of categories document belongs to. In fact,
  it just a shortcut for `#wikilinks('Category')`.

**NB**: the latter works ONLY for English-language wikis, see "Localization"
section for details. FIXME
