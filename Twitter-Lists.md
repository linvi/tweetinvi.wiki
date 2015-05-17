## Overview
`Lists` in Twitter could have been called feeds. A `List` is an aggregation of multiple users timelines.
Lists can be either public or private. When a list is public, other users can subscribe and see the tweets from your list.


## Let's code
#### List identifiers
Contrary to other objects in Twitter, lists can be identified in 2 different ways. In Tweetinvi you will be able to use either of the following objects to as `<list_identifier>`.

* Lists can be retrieved from their unique Identifier (`Id`).
* Lists can also be retrieved by specifying the name (`Slug`) and the owner (`User`) of the list.
* A `TweetList` object itself.

#### Create a List
To begin working with lists, let's create our first list.
``` C#
var list = TweetList.CreateList("<name>", PrivacyMode.Public, "<description>");
```

#### Get a List
As mentioned just above we can get a List from its `Id`, `Slug+Owner` or from a `TweetList Identifier`.

``` C#
// From the List Identifier (*long*)
var list = TweetList.GetExistingList(<list_id>);

// From the Slug and Owner
var list = TweetList.GetExistingList("<list_name>", <owner,id,screenName>);

// From an existing object (usually not populated)
var list = TweetList.GetExistingList(<list_object>);
```

#### Add a User Timeline to the List
``` C#
// You can add users to a list by specifying their id, screen name or by giving an `User` object.
var success = list.AddMember(<user,id,screenName>);

// Here is the static way to add a member to a list
var success = TweetList.AddMemberToList(<list_identifier>, <user,id,screenName>);
```

#### Delete a List
You can only delete a that the logged user owns.
``` C#
// Delete from the List object
var success = list.Destroy();

// Delete from TweetList
var success = TweetList.DestroyList(<list_identifier>);
````