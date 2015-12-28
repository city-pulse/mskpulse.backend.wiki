# Twitter

Tweets, collected using [statuses/filter](https://dev.twitter.com/streaming/reference/post/statuses/filter) API endpoint. Unfortunately, a very small share of all tweets has actual geo data [Quora, 2012](https://www.quora.com/What-percentage-of-tweets-are-geotagged-What-percentage-of-geotagged-tweets-are-ascribed-to-a-venue).

# Instagram

Currently, the largest datasource of geocoded messages. Data is being collected through [media/search](https://www.instagram.com/developer/endpoints/media/) API endpoint. Hexagonal grid with coordinates is used to scan the whole space.

# VKontakte

Estimate: approx. 10k publications per day. Good howto on [habrahabr](http://habrahabr.ru/company/meanwhile/blog/206206/).

# Others (plans)

## Facebook

[Facebook](https://developers.facebook.com/docs/graph-api/using-graph-api) - search available, but not for posts. Only places/events (without geo).

## 4square

There are several opportunities:

    - [venues/events](https://developer.foursquare.com/docs/venues/events) - currently supports only music events and movies. But who knows...
    - [venues/trending](https://developer.foursquare.com/docs/venues/trending) - detecting places, where happens something unusual.
    - [events/events](https://developer.foursquare.com/docs/events/events) - for the future.

## What else?

Waze, Я.Разговорчики.