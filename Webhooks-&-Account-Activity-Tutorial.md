# Introduction

This page will help you set up a Webhook server which on start will be registering to your webhooks and subscriptions.

In addition to that it will analyze any favourite tweet event performed by users registered and will add this information to the application console.

## Important

To use webhooks with Tweetinvi, you will need to use the following nuget package :

[TweetinviAPI.WebhooksPlugin](https://www.nuget.org/packages/TweetinviAPI.WebhooksPlugin/)

# Ngrok

To develop the application you will need to access your machine from a public facing https url.

Different solutions offer this, but I have been using Ngrok and I liked its simplicity.
To use it, you will need to create an account, download the binary and execute the command `./ngrok.exe http 80`.

This operation will give you a list of public url endpoints that you can use to register a webhook on Twitter.
You will need to pick the `https` endpoint.

# The AspNet project

First of all, we need to create a `HttpServer` that will be receive the webhooks calls from Twitter. To do so lets create a AspNetCore server.

In the `Startup` file we want to inform the server that Tweetinvi will handle some of the requests received.

To do so lets modify `Configure(IApplicationBuilder app, IHostingEnvironment env)` :

``` c#
Plugins.Add<WebhooksModule>();

var consumerOnlyCredentials = new ConsumerOnlyCredentials("CONSUMER_TOKEN", "CONSUMER_SECRET")
{
    ApplicationOnlyBearerToken = "BEARER_TOKEN"
};

var configuration = new TweetinviWebhookConfiguration(consumerOnlyCredentials);

// We register the tweetinvi middleware for AspNet
app.UseTweetinviWebhooks(TweetinviWebhookConfiguration);
```

After adding this, your server will respond to Twitter CRC challenge and this will enable you to register webhooks to attach to your server.