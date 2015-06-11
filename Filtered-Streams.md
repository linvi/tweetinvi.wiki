## Overview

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