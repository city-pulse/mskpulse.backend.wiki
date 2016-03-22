# Twitter #1

Tweets, collected using [statuses/filter](https://dev.twitter.com/streaming/reference/post/statuses/filter) API endpoint. Unfortunately, a very small share of all tweets has actual geo data [Quora, 2012](https://www.quora.com/What-percentage-of-tweets-are-geotagged-What-percentage-of-geotagged-tweets-are-ascribed-to-a-venue).

# Instagram #2

Currently, the largest datasource of geocoded messages. Data is being collected through [media/search](https://www.instagram.com/developer/endpoints/media/) API endpoint. Hexagonal grid with coordinates is used to scan the whole space.

# VKontakte #3

Estimate: approx. 10k publications per day. Good howto on [habrahabr](http://habrahabr.ru/company/meanwhile/blog/206206/).

# Others (plans)

## Periscope

[Periscope](https://medium.com/@matteocontrini/how-to-use-the-public-periscope-stream-api-8dfedc7fe872#.oeota1m9a) has online public streams, that are popular during emergencies and events. Could be used to illustrate smth.

## Facebook

[Facebook](https://developers.facebook.com/docs/graph-api/using-graph-api) - search available, but not for posts. Only places/events (without geo).

## 4square

There are several opportunities:

- [venues/events](https://developer.foursquare.com/docs/venues/events) - currently supports only music events and movies. But who knows...
- [venues/trending](https://developer.foursquare.com/docs/venues/trending) - detecting places, where happens something unusual.
- [events/events](https://developer.foursquare.com/docs/events/events) - for the future.

## What else?

Waze, Я.Разговорчики.