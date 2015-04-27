# Before you start
Please verify that the time of your machine is correctly setup (both the time and the region).
Having an incorrect Time can result in receiving the 401 exception.

# Hello World
Tweetinvi has been designed to be simple to use. Once you have setup your credentials, you can use all the methods available in the library.

``` c#
// Setup your credentials
TwitterCredentials.SetCredentials("Access_Token", "Access_Token_Secret", "Consumer_Key", "Consumer_Secret");

// Publish the Tweet "Hello World" on your Timeline
var tweet = Tweet.PublishTweet("Hello World!");
```