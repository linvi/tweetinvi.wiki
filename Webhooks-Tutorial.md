### Webhooks Tutorial

#### Ngrok



#### The project

First of all, we need to create a `HttpServer`. To do so lets create a AspNetCore server.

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