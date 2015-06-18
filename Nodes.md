Infoboxer page tree consists of **nodes**. Node is some piece of document,
which either contains text (Text node), or other nodes (like Italic with
text inside or Paragraph), or it can be empty (HR node or BR node).

The basic methods for each node are:
* `Node#text` -- plaintext representation of node contents
* `Node#params` -- for example, `{level: 3}` for heading, or
  `{class: 'wikitable'}` for table
* `Node#children` (for all compound nodes) and `Node#parent`

Also, many nodes has some convinience methods and additional attributes,
like `Wikilink#link`, or `Image#caption`, or `Template#name` -- all of
them can be found in API docs.

## Nodes collection

When infoboxer returns you list of nodes, it is wrapped in Nodes class,
which is basically Array with some additions like:
* `Nodes#text` returns joined text of all nodes
* `Nodes#fetch('variable')` fetches variables from all templates in
  nodes list
* `Nodes#...`

The idea is simple and already seen in DOM tree navigators like Nokogiri
or jQuery.

## Node text gotchas

* "Invisible" nodes
* Paragraph-level nodes
* Tables

TODO

Next: [[Tree navigation basics]]
