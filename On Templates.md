Templates are the place where the most of Wikipedia machine-processable
data is. Though, templates are tricky.

TL;DR: you can skip to [Templates in Infoboxer](#templates-in-infoboxer)
section, though, it's not recommended!

## Templates in Wikipedia

There are many kinds of templates in Wikipedia.

Look, for example, at a [page](https://en.wikipedia.org/w/index.php?title=Spirit_%28rover%29&action=edit)
about Spirit rover (poor little Spirit!). You can see several different
kinds of templates. To name the few:

**Infobox**: large and separate chunk of contents

```
{{Infobox spaceflight
| name                  = ''Spirit''
| image                 = NASA Mars Rover.jpg
...
```

**Text with semantic information**:
```
From sols {{age in sols|2004|01|04|2008|11|14}} to
{{age in sols|2004|01|04|2008|11|20}}, November 14, 2008 to November 20,
2008 Spirit averaged {{Convert|169|Wh}} per day.
```

This renders to "From sols 1728 to 1734, November 14, 2008 to November 20,
2008 Spirit averaged 169 watt-hours (610 kJ) per day.".

**Content wrappers**:

```
{{Columns-list|2| 
* [[Aeolis quadrangle]] 
* [[Autonomous robot]]
* [[Composition of Mars]]
```

It just says "list inside me should be two-columns".

**Special links**:
```
==Design and construction==
{{main|Mars Exploration Rover}}
```

It says "main link for this section content is on the page
'Mars Exploration Rover'".

There also can be found (though, not on this page):
* **Simple formatting or text substitutions**, like `{{,}}`
  (means "bold middle dot" -- " · ").
* **Formatting creators**, like `{{Bulleted_list` (which allows to do more complex
  formatting than default `* list item` syntax)
* ...and so on.

## Templates for data extraction

**FIXME: OUTDATED, WILL BE FIXED ON 10-15.08.2015**

From data extraction point of view, there's basically only two kinds:

First kind is **standalone templates**, which are used on their own:

```ruby
page = Infoboxer.wp.get('Spirit (rover)')

# uses template "Infobox spaceflite" to extract some data
page.infobox.fetch('spacecraft_type') 

# uses template "main" to fetch more details about rovers' design and
# construction
page.sections('Design and construction').main.follow 
```

Those templates are out of the normal document flow, so, `page#lookup` are
not looking inside them, and `page#to_text` are render nothing on their place.

Second kind is **in the flow** templates. For example:

```ruby
para = Infoboxer::Parser.paragraph %Q{...Spirit averaged {{Convert|169|Wh}} per day.}

# See, there's no blanks on their place, but rather computed value instead!
puts para.text
# => "...Spirit averaged 169 Wh per day."

# But you can still use rough data of the template!
para.templates('Convert').variables
# => 
```

Now, the tricky thing with templates is that they are all interpreted by
names. And there are many, many of them. And they are different in all
the wikis, look at francaise:

```ruby
Infoboxer.wp(:fr).get('Spirit (rover)').templates.map(&:name).map(&:downcase).uniq.sort
# => [",", "...", "1er", "article", "article principal", "clr", "coord", "formatnum:124500", "infobox engin spatial", "lien", "lien brisé", "lien web", "multiple image", "ouvrage", "palette sondes spatiales martiennes", "portail", "références", "s-", "unité", "voir homonymes"]
```

## Templates in Infoboxer

Infoboxer provides a small DSL for defining how to treat templates by
their name. Most commonly used templates of **English Wikipedia** are
already defined in `media_wiki/traits/en.wikipedia.org.rb`. The help
would be gratefully appreciated to expand defined templates list and
define them for other languages and Wikis.

Basically, the things are working this way:
* Any template is **standalone** by default (and instances of class Template);
* You can define that <templatename> is **inline template** -- templates
  with this name become traversable by page lookup; their unnamed variables
  become children, and named variables are node params now; text of such
  templates is rendered by joining children texts (those templates are
  instances of InFlowTemplate).
* You can redefine `#text` and `#children` to achieve desired effects (for
  example, default behavior for `{{Convert|100|km|mi}}` would produce
  "100kmmi", but in was redefined to make more reasonable output "100 km");
* Basically, you can define some additional functionality for any
  template.

All template-related definitions are done either in "site traits":

```ruby
MediaWiki.traits_for('fr.wikipedia.org') do
  inline_template 'coord'

  inline_template ',' do
    def text
      ' · '
    end
  end

  template /^Infobox/ do
    def duration
      fetch('durée')
    end
  end
end
```

...or it can be done in block while fetching the page:

```ruby
page =
  Infoboxer.wp.get('Spirit (rover)'){
    inline_template('Age in sols'){
      def value
        d1 = fetch_date('year1', 'month1', 'day1')
        d2 = fetch_date('year2', 'month2', 'day2')

        (0.97324429671 * (d2-d1).floor + 0.5).floor
      end

      def text
        value.to_s
      end
    }
  }

page.sections('Mission timeline', '2008', 'Winter dust storm').paragraphs.last.text
# => "From sols 1728 to 1734,..."
```

All of this just looks like a rough sketches for now and is subject of
further improvements.

**Next**: [[Tips and tricks]]
