## Overview
Streams are very powerful tools that most Twitter developers should use. They give access to live information as they occur on Twitter. Streams are at the core of Tweetinvi. In fact Tweetinvi was initially created for streaming purposes only.

Twitter exposes 3 types of streams in the Public API.

* [User Stream](#user-stream) : Live information of any event that happens for a specific user.
* [Filtered Stream](#filtered-stream) : Returns all public tweets matching a specific set of criteria.
* [Sample Stream](#sample-stream) : Returns random public tweets.

**IMPORTANT NOTE : ** Each of these streams are limited to return up to 1% of the total tweets posted on Twitter. This is specifically relevant for Filtered Streams. With Filtered Streams, this rule means that if your filters criteria are too wide and would return more than 1% of the total tweets posted on Twitter, the Stream API will not returns all the tweets.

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