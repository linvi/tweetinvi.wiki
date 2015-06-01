## Overview
From a user account perspective another user can either be a *follower*, a person you follow or *following* and finally if both ends follow each other they are called *friends*.

When you are authenticated with a user, you will be able to manage to follow other users, block them, mute them... In the meantime you will be able to get existing relationship of other users.

The library gives you access to all the available tools to manage friendships. It is time to see how to use these tools.

## Let's code
### Get relationships between 2 users
``` c#
var relationhipDetails = Friendship.GetRelationshipDetailsBetween(<user_1_identifier>, <user_2_identifier>);
```

### Get Followers

``` c#
// Get the first 250 followers of the user
var followers = User.GetFollowers(<user_identifier>);

// Get the first 5000 followers' ids of the user
var followerIds = User.GetFollowerIds(<user_identifier>);
```

**Rate Limit Considerations**
It is important to understand that due to Twitter REST API limits, you will have to consider using the RateLimit class to get all the followers of a famous person.

The first and easiest way to get all the followers of a specific member is to use the `TrackAndAwait` option of the RateLimit awaiter.

``` c#
// Tweetinvi will now wait for tokens to be available before performing a request.
RateLimit.RateLimitTrackerOption = RateLimitTrackerOptions.TrackAndAwait;

// Get ALL the followers' ids of a specific user
var followerIds = User.GetFollowerIds(<user_identifier>, Int32.MaxValue);
```

Please note that using this solution might take a LOT of time if the user has millions of followers. Therefore you will need to consider using Threads or Async Tasks.