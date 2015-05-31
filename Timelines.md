## Overview
Timelines is at the core of Twitter. They are a collection of tweets that are based on a user. At the current time you can access 4 types of Timelines.

* Home Timeline : Tweets displayed in the authenticated user timeline.
* User Timeline : Tweets displayed in a user timeline.
* Mention Timeline : Returns the most recent mentions (tweets containing a users’s @screen_name) for the authenticated user.
* Retweets of Tweet Timeline : Returns the most recent tweets authored by the authenticating user that have been retweeted by others.

## Home Timeline

``` c#
// Get the latest 40 tweets publish on your timeline
var tweets = Timeline.GetHomeTimeline();

// Get more control over the request with a HomeTimelineParameters
var homeTimelineParameter = new HomeTimelineParameters
{
    MaximumNumberOfTweetsToRetrieve = 100
};

var tweets = Timeline.GetHomeTimeline(homeTimelineParameter);
```

## User Timeline

``` c#
```

## Mention Timeline

``` c#
```

## Retweets of Me Timeline

``` c#
```