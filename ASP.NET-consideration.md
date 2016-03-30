This page is a simple wiki containing a list of tips and advices for ASP.NET.

### ServicePointManager

Please consider using the following code :

``` c#
ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls
        | SecurityProtocolType.Tls11
        | SecurityProtocolType.Tls12
        | SecurityProtocolType.Ssl3;
```

Not doing this can result in the authentication to fail.