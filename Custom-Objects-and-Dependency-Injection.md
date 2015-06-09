## Overview
Tweetinvi is using Dependency Injection, Inversion of Control and massively uses aggregation instead of inheritance. We use these tools to try to respect the [SOLID](http://en.wikipedia.org/wiki/SOLID_%28object-oriented_design%29) principles.

But beyond this it means that any developer can easily access any tool available in the library by a simple call to `TweetinviContainer.Resolve<T>()`.

The dependency injection also allows developers to configure which type of concrete object they want to see returned from Tweetinvi methods.

Let's see more with code examples.

## Make Tweetinvi use your objects

First of all I would like to warn all developers that in order to return custom classes of objects, you should be familiar with Tweetinvi and how the library works. Having read the source code is greatly advised. This is specially true if you decide to change DTO (Data Transfer Objects) classes as they are annotated with attributes to simplify the deserialization.

Second advice is that instead of using your own classes, you should inherit from an existing class in Tweetinvi and ask Tweetinvi to use this one.

``` c#
// Create a class that implement the interface that you want to override
public class MyTweet : Tweetinvi.Logic.Tweet : ITweet
{
    public MyTweet(ITweetDTO tweetDTO, ITweetController tweetController, ITweetFactory tweetFactory, IUserFactory userFactory, ITaskFactory taskFactory, IFactory<IMedia> mediaFactory) 
: base(tweetDTO, tweetController, tweetFactory, userFactory, taskFactory, mediaFactory)
    {
    }
}

// Override Tweetinvi default class
// This code should be invoked before any other code of Tweetinvi
TweetinviContainer.BeforeRegistrationComplete += (sender, args) =>
{
    var container = args.TweetinviContainer;

    // Every method that return ITweet will now return a MyTweet
    container.RegisterType<ITweet, MyTweet>();
};
```

**IMPORTANT NOTE :** The `TweetinviContainer.BeforeRegistrationComplete` should be defined before invoking any code from the Tweetinvi library.
