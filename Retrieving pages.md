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

```ruby
Infoboxer.wiktionary.get('test')

Infoboxer.wikiquote.get('Vonnegut')
```

## From Wikia wikis

[Wikia](http://www.wikia.com/) hosts a lot of of interesting Wikis, all
published under copyleft and very interesting to stud. So, Infoboxer provides
shortcut for this, too:

```ruby
# Default language
Infoboxer.wikia('tardis').get('Eleventh Doctor')

# Other language:
Infoboxer.wikia('tardis', :fr).get('Onzième Docteur')
```

## From any MediaWiki installation

As simple as that:
```ruby
Infoboxer.wiki('mydomain.com').get('My Product')
```

Note: this assumes you have `api.php` installed as usual at `/w/api.php`.
If it is not so, use slightly more verbose version with full api URL:

```ruby
Infoboxer.wiki('http://mydomain.com/myapipath/api.php').get('My Product')
```
