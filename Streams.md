## Overview
Streams are very powerful tools that most Twitter developers should use. They give access to live information as they occur on Twitter. Streams are at the core of Tweetinvi. In fact Tweetinvi was initially created for streaming purposes only.

First of all I will give you a quick demonstration on how to use streams.

* [How to use the streams?](#how-to-use-the-streams)

Twitter exposes 3 types of streams in the Public API.

* [Sample Stream](#sample-stream) : Returns random public tweets.
* [User Stream](#user-stream) : Live information of any event that happens for a specific user.
* [Filtered Stream](#filtered-stream) : Returns all public tweets matching a specific set of criteria.

**IMPORTANT NOTE : ** Each of these streams are limited to return up to 1% of the total tweets posted on Twitter. This is specifically relevant for Filtered Streams. With Filtered Streams, this rule means that if your filters criteria are too wide and would return more than 1% of the total tweets posted on Twitter, the Stream API will not returns all the tweets.

## How to use the streams?
Streams uses

## Sample Stream
The sample stream is the easiest type of stream to interact with. It simply returns 1% of all the public tweets published on Twitter at any time. Twitter randomly select 1 tweet for every 100 tweets and publish this Tweet in the stream. 

This stream is quite interesting for researchers. Even though only 1% of the tweets are received you can often receive between 3 to 5 millions of tweets in a day. With such sample it is quite easy to perform some statistics.

Getting all these tweets with the library has been simplified to a simple event which is raised each time a tweet is received.

``` c#
var stream = Stream.CreateSampleStream();
stream.TweetReceived += (sender, args) =>
{
    // Do what you want with the Tweet.
    Console.WriteLine(args.Tweet);
};
stream.StartStream();
```

## User Streams
This type of stream is very useful. It allows you to get a wide variety of events related with a `User`. For example you can get informed when the user publishes a message, a friend or simply when anyone you follow does. You can get informed for incoming messages, new followers, new lists, and I could continue... (but I won't!)

Below you can find a quick example demonstrating how to get notified when a new user is following the `LoggedUser`.

``` c#
var stream = Stream.CreateUserStream();
stream.FollowedByUser += (sender, args) =>
{
    Console.WriteLine("You have been followed by " + args.User);
};
stream.StartStream();
```

[[More information on User Streams|User Streams]]

## Filtered Streams
Like the sample stream, the filtered streams is a stream only returning tweets. The difference between both of these streams is that you can filter the type of tweets returned by a filtered stream based on 3 criteria. 

1. Filter by keywords and type of tweets using the `AddTrack` method.
2. Filter by location using the `AddLocation` method.
3. Filter by user using the `AddFollow` method.

When at least 1 filter has been set up, you can start the stream. You can set up each of the criteria at the same time and each of them can contain multiple values.

``` c#
var stream = Stream.CreateFilteredStream();
stream.AddTrack("tweetinvi");
stream.MatchingTweetReceived += (sender, args) =>
{
    Console.WriteLine("A tweet containing 'tweetinvi' has been found; the tweet is '" + args.Tweet + "'");
};
stream.StartStreamMatchingAllConditions();
```

[[More information on Filtered Streams|Filtered Streams]]