So, you already received some page from wikipedia and inspected and
navigated data structure. All in all, that's enough to extract information
of any kind. But Infoboxer can do it smoother.

**Semantic navigation**: that's where things become tastier.

## Simple Shortcuts

(JFYI: API docs for `SemanticNavigation` module lists all of theese in
more orderly manner.)

Shortcuts for receiving node lists of some type:

```ruby
page = Infoboxer.wp.get('Argentina')

# Get all paragraphs on a page
page.paragraphs
# =>

# And other basic node kinds:
page.wikilinks
page.external_links
page.images
page.tables
page.templates
page.lists
page.headings

# Refine your query:
page.headings(level: 3)

# Special shortcut for template names:
page.templates('see')
# or even
page.templates(/^Infobox/)

# Wikilinks namespace
page.wikilinks
# => only default namespace wikilinks

page.wikilinks('Category')
# => wikilinks in 'Category' namespace

page.wikilinks(nil)
# => all wikilinks in all the namespaces

# All of the methods above work not only for entire page, but for any
# node on it, like:
page.tables.first.images
```

Shorcuts for examining node style:
```ruby
node = page.wikilinks.first
node.bold? # is this link INSIDE bold tag?
node.italic?
node.heading?
node.heading?(3) # is it inside heading level 3?

# (Slightly) useful example:
Infoboxer.wp.get('Einstein (disambiguation)').
  wikilinks.select(&:bold?)
# => only bold disambiguation links,
#    which typically mark the most common use(s) of this word
```

_Any more ideas? Drop me a line! (Or pull request ;)_

## Document Sections

"Flat" document model (heading, then paragraph, then another heading) is
responds to Wikipedia structure (and to typical HTML), but it's not semantic enough!

So, here are sections:

```ruby
page.intro # paragraphs before first heading
page.sections # top-level document sections, made of heading and nodes
              # before next heading of same level

sec = page.sections.first
sec.heading # => <Heading(level=2)....>
sec.children # => all nodes in section

# Further navigation inside section:
sec.paragraphs.first.images

# Next level sections:
sec.intro
sec.sections

# Concrete sections:
page.sections('Culture')
# or even
page.sections(/Season|Episodes/)

# Sections inside sections:
page.sections('Culture').sections('Visual arts')
# or just:
page.sections('Culture', 'Visual arts')
# or sugar for second-level sections:
page.sections('Culture' => 'Visual arts')
# => 

# multiple sections:
page.sections('Culture' => /.*/)
# =>
```

**Gotcha**: sections are "virtual" nodes, they are NOT in a tree. So, you may
be surprised with:

```ruby
page.lookup(Section)
# => []

section = page.sections.first
# => <Section...>

section.paragraphs.first.lookup_parents(Section)
# => []
section.paragraphs.first.parent
# => <Page....>

# but there IS Node#in_sections for each node:
section.paragraphs.first.in_sections
# => <Section...>
# or
section.paragraphs.first.in_sections(level: 3)
# => section of level 3, if paragraph is inside it
```

**Next topics:**
* [[On Templates]] -- the real strenght (and sometimes the real pain of
  Wikipedia content is in templates'
* [[Tips and tricks]] -- Here the full process of information extraction
  is described, alongside with some useful tips and gotchas
