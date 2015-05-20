## Overview
Users can follow other user's [[Twitter Lists]] if their privacy mode is set to Public. 

## Let's code!
#### Get User Subscriptions

``` C#
// User instance
var lists = user.GetListsSubscriptions(<maximumNumberOfListsToRetrieve>);

// Static TweetList
var lists = TweetList.GetUserListSubscriptions(<user,id,screenName>, <maximumNumberOfListsToRetrieve>);
```

#### Check List Subscriptions
You can check if a user has subscribed to a List
``` c#
var isSubscribed = list.CheckUserSubscription(<user_identifier>);
var isSubscribed = TwitterList.CheckIfUserIsAListMember(<list_identifier>, <user_identifier>);
```
#### Subscribe Logged User to List
To subscribe to a List, a user needs to be logged in. As a result, only `LoggedUsers` can subscribe to a List.

``` C#
// LoggedUser instance
var success = loggedUser.SubsribeToList(list);

// Twitter List instance : Using the currently logged in user
var success = list.SubscribeLoggedUserToList();

// Twitter List instance : Using the LoggedUser parameter
var success = list.SubscribeLoggedUserToList(<loggedUser>);

// Static TweetList : Using the currently logged in user
var success = TweetList.SubsribeToList(list);

// Static TweetList : Using the LoggedUser parameter
var success = TweetList.SubsribeToList(list, <loggedUser>);
```
#### UnSubscribe Logged User from List
This is the exact same concept as the subscribe operations.
``` c#
// LoggedUser instance
var success = lu.UnSubscribeFromList(list);

// Twitter List instance : Using the currently logged in user
var success = list.UnSubscribeLoggedUserFromList();

// Twitter List instance : Using the LoggedUser parameter
var success = list.UnSubscribeLoggedUserFromList(<loggedUser>);

// Static TweetList : Using the currently logged in user
var success = TweetList.UnSubscribeLoggedUserFromList(list);

// Static TweetList : Using the LoggedUser parameter
var success = TweetList.UnSubscribeLoggedUserFromList(list, <loggedUser>);
```