First of all welcome to Tweetinvi. This documentation will give you a quick tour of the features in Tweetinvi.

* [A Twitter .NET C# library](#a-twitter-net-c-library)
* [Hello World](#hello-world)
* [The Tweetinvi Principles](#the-tweetinvi-principles)
* [Compatibility](#compatibility)
* [Supported Twitter APIs](#supported-twitter-apis)
* [Dependencies](#dependencies)

## A Twitter .NET C# library
Tweetinvi is a .NET C# library that allow developers to easily and reliably interact with Twitter. It gives you the opportunity to focus on the business logic of your application.

The Tweetinvi project is open source and can be found on https://tweetinvi.codeplex.com.

**Tweetinvi is also available on [nuget](https://www.nuget.org/packages/TweetinviAPI/)**:

    Install-Package TweetinviAPI

## Hello World
Tweetinvi has been designed to be simple to use. Once you have setup your credentials, you can use all the methods available in the library.

Here is the code to publish 'Hello World' on your Timeline.
``` c#
// Set up your credentials (https://apps.twitter.com)
TwitterCredentials.SetCredentials("Access_Token", "Access_Token_Secret", "Consumer_Key", "Consumer_Secret");

// Publish the Tweet "Hello World" on your Timeline
Tweet.PublishTweet("Hello World!");
```

## The Tweetinvi Principles
The goal of Tweetinvi is to be "**super easy**" to use. We want developers to be able to implement complex features in a single line! 

Here are some principles that we consider for everything we do.

* "_**Simplicity**_". We strive for making the library easy to use. To do so we provide various tools to help you and we extract meaningful information from Twitter.
* "_**Easy to Read**_". Tweetinvi allows its users to write fluent code. We regularly ask for non developers to read the code and verify that they can understand what it does without comments.
* "_**Short to write**_". Developers using Tweetinvi have to be able to perform complex operation with a very small amount of code.

## Compatibility

Tweetinvi is a C# library that can target the **.NET Framework 4.0**.

Tweetinvi is a 100% (no conditional code!) **Portable Class Library** (PCL). It means that the entire library is compatible with every version of Mono above 4.5.

Here are some systems that you can target : 
* **Linux** with Mono
* **iOS** with Xamarin 
* **Android** with Xamarin 
* **Windows** : Windows 10; Windows 8; Windows 7; Windows Vista
* **Windows Phone** 8 and 8.1
* **Windows RT**.

## Supported Twitter APIs

At the current time the library allows developers to interact with :
* [Twitter REST API](https://dev.twitter.com/rest/public) 
* [Streaming APIs](https://dev.twitter.com/streaming/overview)

We are in the process of verifying the compatibility of the library with the [Twitter Ads API](https://dev.twitter.com/ads/overview).

We will also consider implementing [Gnip](www.gnip.com) in some future release.

## Dependencies
Tweetinvi uses few third party portable class libraries.
* Dependency Injection : [Autofac](https://www.nuget.org/packages/Autofac/)
* JSON deserialization : [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/)
* Asynchronism (required for async keyword) : [Microsoft.Bcl.Async](https://www.nuget.org/packages/Microsoft.Bcl.Async/)
* WebRequets (for improved performances) : [Microsoft.Net.Http](https://www.nuget.org/packages/Microsoft.Net.Http/)



**[[NEXT : Learn the basics >> |Basics]]**