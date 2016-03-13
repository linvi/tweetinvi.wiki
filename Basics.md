## Before you start - [PLEASE READ]
Please verify that the time of your machine is correctly set up (both the time and the region).

Twitter verifies the DateTime issued when performing a request. If the DateTime is not the same as their servers, all WebRequests to the API will result in a 401 status code (UnAuthorized). When a 401 exception is received, Tweetinvi will either throw the Exception or return _null_ to all your operations.

## Overview
 * [Let's get it started](#lets-get-it-started)
 * [Configure your credentials](#configure-your-credentials)
 * [Let's code with statics](#lets-code-with-statics)
 * [Let's code with objects](#lets-code-with-objects)
 * [Static References](#static-references)

## Let's get it started!
### Configure your credentials
Now that we have properly configured our environment we can start using Twitter. Because Twitter requires credentials information for each query executed, the first thing we need to do is to set the credentials. 

The credentials contains two keys for the User also called Access Token, and two keys for the Application also called Consumer Token.

``` c#
// Set up your credentials
TwitterCredentials.SetCredentials("Access_Token", "Access_Secret", "Consumer_Key", "Consumer_Secret");
```

When the credentials have been set, all operations performed with Tweetinvi will use these credentials. 

[[Click Learn more about credentials|Credentials]]

### Let's code with statics!
Now that our credentials have been configured we are ready to use all the Twitter features!

The Tweetinvi namespace (`using Tweetinvi;`) contains a bunch of static classes that will let the developers perform all the operations they can dream of.

Here are few examples:

``` C#
// Publish a tweet
Tweet.PublishTweet("@TweetinviApi rocks!");

// Get the details of the Authenticated User
var authenticatedUser = User.GetAuthenticatedUser();

// Get my Home Timeline
var tweets = Timeline.GetHomeTimeline();
```
### Let's code with objects!
Static classes allow developers to get objects and information back from Twitter. Each type of object contains a set of methods that you will be able to use in order to update them or get additional information.

The best example is the `AuthenticatedUser` class, which gives access to a whole set of operations that can be performed on the account.

``` C#
// Get a AuthenticatedUser object from the static class User
var authenticatedUser = User.GetAuthenticatedUser();

// Get and AccountSettings object from the authenticatedUser object
var settings = authenticatedUser.GetAccountSettings();
```

### Static References
**In this documentation you will be able to learn more about the different static classes that exist.**

*Here is a list of the static classes you are most likely to use:*
* Tweet
* User
* Timeline
* Message
* Search
* Stream
* [[TwitterCredentials|Credentials]]
* CredentialsCreator
* ExceptionHandler
* TweetinviConfig
* Sync

*Here are other static classes that you might like:*
* Account
* Friendship
* Trends
* TweetList
* SavedSearch
* Geo
* Help

*Here are static classes for advanced users:*
* RateLimit
* TwitterAccessor
* TweetinviEvents
* TweetinviContainer

**[<< PREVIOUS: Introduction](https://github.com/linvi/tweetinvi/wiki/Introduction)**     ---      **[[NEXT: Set up your credentials >> |Credentials]]**