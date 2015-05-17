## Overview
`Lists` in Twitter could have been called feeds. A `List` is an aggregation of multiple users timelines.
Lists can be either public or private. When a list is public, other users can subscribe and see the tweets from your list.


## Let's code

#### Create a List
To begin working with lists, let's create our first list.
``` C#
var list = TweetList.CreateList("<name>", PrivacyMode.Public, "<description>");
```

#### List identifiers
Contrary to other objects in Twitter, lists can be identified in 2 different ways. Each of the solution will be available for the all the different methods related with Twitter `Lists`.

* Lists can be retrieved from their unique Identifier (`Id`)
* Lists can also be retrieved by specifying the name (`Slug`) and the owner (`User`) of the list.

#### Get a List
``` C#
// From the List Identifier (*long*)
var list = TweetList.GetExistingList(<list_id>);

// From the Slug and Owner
var list = TweetList.GetExistingList("<list_name>", <owner,id,screenName>);
```

#### Add a user timeline to the List
``` C#
// You can add users to a list by specifying their id, screen name or by giving an `User` object.
var success = list.AddMember(<user,id,screenName>);

// Here is the static way to add a member to a list
var success = TweetList.AddMemberToList(<list,id,slug+owner>, <user,id,screenName>);
```