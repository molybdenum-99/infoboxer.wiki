Here are some pretty one-liners (ok, one-statements!) to show you the
idea of what Infoboxer can do.

## Some info on Argentina

```ruby
puts Infoboxer.wp.get('Argentina').infobox.fetch('ethnic_groups')
# => ...
```

Shows:
* simple page and infobox data extraction;
* text output from complex nodes.

## Porshe 911 engines

```ruby
table = Infoboxer.wp.get('Porsche 991').
  sections('Engines' => 'Performance').
  tables.first

table.body_rows.
  map{|tr| table.heading_row.cells.zip(tr.cells).to_h}
# => ...
```

Shows:
* navigating by sections;
* tables;
* information extraction from tables.

## List of works by Kilgore Trout

```ruby
Infoboxer.wp.get('Kilgore Trout').
  sections('"Works" by Kilgore Trout' => /.*/).
  lookup(ListItem).map{|li|
    {
      title: li.lookup(Italic).first.text,
      mention: li.lookup(Italic)[1].text,
      type: li.in_sections.heading.text_
    }
  }
# => ...
```

Shows:
* navigating by sections;
* nodes tree lookup;
* nodes text extraction.

## Wikitravel: extract list of venues by city and type

```ruby
Infoboxer.wikivoyage.get('Chiang Mai').
  sections('See' => 'Elephants').templates(name: 'see').
  fetch_hashes('name', 'address', 'price')
# => ...
```

Shows:
* usage of other-than-Wikipedia sources,
* navigation by sections,
* usage of templates inside document body,
* complex fetching from templates.

## Birthdays of some presidents!

```ruby
Infoboxer.wp.
  get('Argentina', 'Bolivia', 'Chile').
  infobox.fetch('leader_name1').
    lookup(Wikilink).follow.
    infobox.fetch('name', 'office', 'birth_date')
# => ...
```

Shows:
* extracting several pages at once (in one request to Wikipedia API!);
* working with list of pages, which is as simple as with list of nodes;
* following wikilinks and parsing page by link.

**Next topics**:
* [[Retrieving pages]]
* [[Extracting data]]
