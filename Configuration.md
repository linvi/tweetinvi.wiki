## Overview
`TweetinviConfig` gives you access to multiple properties that you can configure to change how the library works.
It includes the configuration of proxy, timeout and rate limits.

## Proxy
If you want to use a proxy Tweetinvi allow you to configure it directly in the `TweetinviConfig`.

``` c#
// Simple proxy
TweetinviConfig.CurrentThreadSettings.ProxyURL = "http://228.23.13.21:4287";

// Proxy with password
TweetinviConfig.CurrentThreadSettings.ProxyURL = "http://username:password@228.23.13.21:4287";
```

I have been reported that sometimes the proxy is not correctly applied. With not further information I have not fixed this problem but if you happen to encounter the same issue please try the following in your `web.config` or `app.config`.

``` xml
<defaultProxy useDefaultCredentials="false">
    <proxy usesystemdefault="true" proxyaddress="<proxy address>" bypassonlocal="true" />
</defaultProxy>
```