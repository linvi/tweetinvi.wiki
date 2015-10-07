## Overview
Twitter offers to share the trending topics on its platform. 

## Retrieve trends
Twitter lets you get trending subjects at specific location ([Yahoo GEO ID](http://developer.yahoo.com/geo/geoplanet/)).

Here is how to get the trending topics with the library.

``` c#
var trendingTopics = Trends.GetTrendsAt(42); // where 42 is a WOEID
```

## Get a sample of trending tweets
In order to get some tweets from a trend you just have to [search](https://github.com/linvi/tweetinvi/wiki/Searches) for the trending keyword.

``` c#
var trends = Trends.GetTrendsAt(1);

var trendTermToSearch = trends.Trends.ToList()[0].Name;
var tweets = Search.SearchTweets(trendTermToSearch);
```

## Missing methods
Tweetinvi 0.9.10.0 and below does not yet have an implementation for 2 endpoints related with trends. Below you can find how to access these endpoints via the [custom queries tool](https://github.com/linvi/tweetinvi/wiki/Custom-Queries).

* [Available trends locations](https://dev.twitter.com/rest/reference/get/trends/available)

This endpoint give you a list of location that can be used to get retrieve Trends.

``` c#
var trendLocations = TwitterAccessor.ExecuteGETQuery<IEnumerable<ITrendLocation>>("https://api.twitter.com/1.1/trends/available.json");
```

* [Trends close to where you are](https://dev.twitter.com/rest/reference/get/trends/closest)

This endpoint give you a list of the closest locations that have trending topics.

``` c#
var trendLocations = TwitterAccessor.ExecuteGETQuery<IEnumerable<ITrendLocation>>("https://api.twitter.com/1.1/trends/closest.json?lat=37.781157&long=-122.400612831116");
```