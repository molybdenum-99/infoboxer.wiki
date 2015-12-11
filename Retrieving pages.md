# Retrieving Wikipedia pages with infoboxer

## From Wikipedia

```ruby
# One page
Infoboxer.wikipedia.get('Argentina')
# also aliased is Infoboxer.wp

# Several pages (in one API request)
Infoboxer.wikipedia.get('Argentina', 'Bolivia', 'Chile')

# From non-English Wikipedia
Infoboxer.wikipedia('fr').get('Argentine')
# or, if it looks cleaner for you
Infoboxer.wikipedia(:fr).get('Argentine')
```

## From sister projects

> **Wikimedia sister projects** are all the publicly available wikis
  operated by the Wikimedia Foundation, including Wikipedia. [→](https://en.wikipedia.org/wiki/Wikipedia:Wikimedia_sister_projects)

```ruby
Infoboxer.wiktionary.get('test')
Infoboxer.wikiquote.get('Vonnegut')
Infoboxer.commons.get('Category:Kittens')
Infoboxer.wikivoyage.get('Chiang Mai')
```

## From Wikia wikis

[Wikia](http://www.wikia.com/) hosts a lot of of interesting Wikis, all
published under copyleft and very interesting to study (the largest and
most complete of them created by books, TV shows and games fans). So,
Infoboxer provides shortcut for this, too:

```ruby
# Default language
Infoboxer.wikia('tardis').get('Eleventh Doctor')

# Other language:
Infoboxer.wikia('tardis', :fr).get('Onzième Docteur')
```

## From any MediaWiki installation

As simple as that:
```ruby
Infoboxer.wiki('http://mydomain.com').get('My Product')
```

**Note**: this assumes you have `api.php` installed as usual at `/w/api.php`.
If it is not so, use slightly more verbose version with full api URL:

```ruby
Infoboxer.wiki('http://mydomain.com/myapipath/api.php').get('My Product')
```

## (New in 0.2.0!) Page lists

There are many "page list generators" in [MediaWiki API](https://www.mediawiki.org/w/api.php?action=help&modules=query),
but Infoboxer currently supports only some of them. Though, quite useful:

```ruby
Infoboxer.wp.category('Countries in South America')
# => list of pages from category

Infoboxer.wp.search('intitle:"List of tramway systems"')
# => list of pages corresponding to search request

Infoboxer.wp.prefixsearch('List of tramway systems')
# => list of pages with titles starting from request
```

## Setting User-Agent header

(You **should** do it before any significant amount of data extraction,
per [[Wikipedia terms|Wikipedia terms and conditions]]):

```ruby
UA = 'MyCoolTool/1.1 (http://example.com/MyCoolTool/; MyCoolTool@example.com)'

# All requests to all wikis will be with your User-Agent:
Infoboxer.user_agent = UA

# or, alternatively, just for one target site:
client = Infoboxer.wikipedia(user_agent: UA)
```

**Next: [[Extracting data]]**
