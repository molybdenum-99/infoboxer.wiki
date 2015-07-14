**Infoboxer** is library targeting use of Wikipedia (or any other
MediaWiki-based wiki) as a rich powerful data source.

It gets for you wiki pages, parses them and exposes data in easy navigable
and queriable way. Like this:

```ruby
Infoboxer.wikipedia.
  get('Breaking Bad (season 1)').
  sections('Episodes').templates(name: /^Episode list/).
  fetch_hashes('EpisodeNumber', 'EpisodeNumber2', 'Title', 'ShortSummary')
# => 
```

See more of simple examples at [[Showcase]], and proceed to [[Retrieving pages]]
and [[Extracting data]].

There's also [API docs](link/to/docs) and
[README](https://github.com/molybdenum-99/infoboxer) on GitHub.
