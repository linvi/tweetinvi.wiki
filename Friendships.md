## Overview
From a user account perspective another user can either be a *follower*, a person you follow or *following* and finally if both ends follow each other they are called *friends*.

When you are authenticated with a user, you will be able to manage to follow other users, block them, mute them... In the meantime you will be able to get existing relationship of other users.

The library gives you access to all the available tools to manage friendships. It is time to see how to use these tools.

## Let's code
### Get relationships between 2 users
``` c#
var relationhipDetails = Friendship.GetRelationshipDetailsBetween(<user_1_identifier>, <user_2_identifier>);
```