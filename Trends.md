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

## Available Trends Locations 

This endpoint give you a list of location that can be used to get retrieve Trends.

``` c#
var trendLocations = Trends.GetAvailableTrendLocations();
```

## Closest Trends Locations

This endpoint give you a list of the closest locations that have trending topics.

``` c#
var closestTrendLocations = Trends.GetClosestTrendLocations(new Coordinates(37.8, -122.4));
```