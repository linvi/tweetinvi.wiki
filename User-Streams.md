## Overview

This type of stream is very useful. It allows you to get a wide variety of events related with a `User`. For example you can get informed when the user publishes a message, a friend or simply when anyone you follow does. You can get informed for incoming messages, new followers, new lists, and I could continue... (but I won't!)

Below you can find a quick example demonstrating how to get notified when a new user is following the `LoggedUser`.

``` c#
var stream = Stream.CreateUserStream();
stream.FollowedByUser += (sender, args) =>
{
    Console.WriteLine("You have been followed by " + args.User);
};
stream.StartStream();
```