# Tree navigation basics: explore the data

## Getting started

The page basically contains a parsing tree of all *nodes*. You can see
it like this:

```ruby
puts page.to_tree
```

(CAUTION: for typical Wikipedia page it can easily produce tens of
thousands of lines!)

The content model of the tree tries to be straightforward, not very deep
and easily understandable:
* on the first level there's paragraphs, headings, lists and tables;
* inside them is inline markup: bolds and italics, links, images, templates
  and allowed HTML tags;
* each tree node type has its own class with obvious name: Infoboxer::Paragraph,
  Infoboxer::Heading, Infoboxer::UnorderedList and so on.

Basic node methods:
* `Node#text` -- text of node and all of it children
* `Node#children` -- list of node children
* `Node#parent` -- node parent
* `Node#to_tree` -- pretty output of node and all of its chidren as a tree

## Navigating the tree

Tree navigation is done like this:

```ruby
# Node#lookup
page.lookup(Wikilink) # all wikilinks on page
page.lookup(Heading, level: 3) # all headings of level 3 only
page.lookup(Wikilink){|l| l.text.include?('federation')}

# Node#lookup_child
page.lookup(Paragraph).first.lookup_child(Italic)
# => only italics which are direct children of the para (doesn't returns
#    italics inside links, for example)

# Node#lookup_parent
page.lookup(ListItem).first.lookup_parent(UnorderedList)
```

Each lookup returns special `Nodes` type - which is `Array` with some
useful extensions:

1. `Nodes#text` gives you joined string of all nodes inside (strings are
   joined smartly, so you'll have paragraphs separated with `"\n"` and
   inlines joined;
2. `Nodes#lookup_*` methods are the same as for individual node, so you
   can just continue your navigation like:

```ruby
page.lookup(UnorderedList).lookup_children(text: /wtf\?/)
```

It's not an XPath-strength solution, yet it is straightforward and powerful
enough (and it is pure Ruby).

Surprisingly, that's enough power to get virtually everything Wikipedia
can provide. Yet there's more!

Next: [Semantic navigation|Semantic%20navigation]
