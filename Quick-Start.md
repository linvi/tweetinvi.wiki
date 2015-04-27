# Before you start
Please verify that the time of your machine is correctly setup (both the time and the region).
Having an incorrect Time can result in receiving the 401 exception.

# A Tweetinvi Philosophy
Tweetinvi has been designed to be simple and easy to use. We have decided that developers should be able to perform any operation from a global context or from the context of an object.

``` c#
// GLOBAL CONTEXT : Using Tweetinvi Static Classes
var currentUser = User.GetLoggedUser();

// OBJECT CONTEXT : The current user requests to follow the user 'tweetinviapi'
currentUser.FollowUser("tweetinviapi");
```