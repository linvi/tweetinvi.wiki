## Overview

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

## Track Keywords
The first and most used filter is keywords. Twitter parameter is named `Track`. Tweetinvi respected their naming choice and called them tracks too.

As a first note, please be aware that a track cannot contain more than 60 characters.

*OR OPERATOR* : 
You can add multiple tracks to the same filtered stream. When you do, twitter consider them as **OR** conditions. Adding 'tweetinvi' as a first track and 'linvi' in a second track will result in a stream that returns all tweets mentioning 'tweetinvi' **OR** 'linvi'.

*AND OPERATOR* : 
Separating multiple keywords within the same track enable you to use the **AND** operator. For example using the track 'tweetinvi linvi' will make the stream only returns tweets that contains both 'tweetinvi' **AND** 'linvi'.

*Track URL* : 
Please be aware that if you want to track an URL the 'wwww.' must be omitted. Failure to do so will result in the stream to not return any result for this specific track.

**Example:**
``` c#
// Let's get tweets containing 'linvi' 
stream.AddTrack("linvi");

// OR tweets containing both 'tweetinvi' AND 'rocks'.
stream.AddTrack("tweetinvi rocks");
```

## Filter by location
Twitter also allow you to filter tweets based on their geographic coordinates. 

``` c#
// Either provide the 2 coordinates
stream.AddLocation(new Coordinates(-74,40), new Coordinates(-73,41));

// Or a location object
var centerOfNewYork = new Location(new Coordinates(-74,40), new Coordinates(-73,41));
stream.AddLocation(centerOfNewYork);
```