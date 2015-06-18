Infoboxer's page is basically a tree of nodes (like
[AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
or [DOM](https://en.wikipedia.org/wiki/Document_Object_Model)). It means
a paragraph with some bold text and hyperlink inside is parsed into structure
like this:

```ruby
# parse paragraphs
para = Infoboxer::Parser.paragraphs("Some paragraph with '''bold with [[Link]]''").first
# => #<Paragraph: #<Text: "Some paragraph with ">, #<Bold: #<Text>, #<Wikilink(link: "Link"): 1 nodes>>> 

# show its structure:
bundle :008 > puts para.to_tree
# <Paragraph>
#   Some paragraph with  <Text>
#   <Bold>
#     bold with  <Text>
#     Link <Wikilink(link: "Link")>
```

(You can use `#to_tree` on entire pages! Yet beware, the tree is HUGE.)

So, the data extraction is basically looks like navigating through the
tree, finding nodes containing data you want and extracting something
from them.

Like this:

```ruby
Infobox.get('Sri Lanka').
  section('Politics').
  section('Administrative divisions').
  tables.first.body.
  map{|tr| tr.children.first.to_s}

# => ["Central", " Eastern", "North Central", " Northern", "North Western", " Sabaragamuwa", "Southern", " Uva", "Western"]
```

Further reading:
* [[Nodes]]
* [[Tree navigation basics]]
* [[Semantic navigation]]
* [[Tips and tricks]]
