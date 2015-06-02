## Overview
From a user account perspective another user can either be a *follower*, a person you follow or *following* and finally if both ends follow each other they are called *friends*.

## Get Followers

**Rate Limit Considerations**
It is important to understand that due to Twitter REST API limits, you will have to consider using the RateLimit class to get all the followers of a famous person.

### Get SOME of the followers
``` c#
// Get the first 250 followers of the user
var followers = User.GetFollowers(<user_identifier>);

// Get the first 5000 followers' ids of the user
var followerIds = User.GetFollowerIds(<user_identifier>);
```

### Get ALL the followers

Please note that retrieving all the followers of a user might take a LOT of time. Please consider using Threads or Async Tasks.

#### Track And Await : "Gonna catch them all..."
The first and easiest way to get all the followers of a specific member is to use the `TrackAndAwait` option of the RateLimit awaiter.

``` c#
// Tweetinvi will now wait for tokens to be available before performing a request.
RateLimit.RateLimitTrackerOption = RateLimitTrackerOptions.TrackAndAwait;

// Get ALL the followers' ids of a specific user
var followerIds = User.GetFollowerIds(<user_identifier>, Int32.MaxValue);
```

#### Twitter Accessor : "Divide to conquer!"

This solution is more complex as it has not yet been implemented in Tweetinvi. We will need to use the appropriate tools to execute a cursor [[Custom Queries]].

[[Get All Followers Code]]