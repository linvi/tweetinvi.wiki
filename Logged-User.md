## Overview
A `LoggedUser` is a `User` who is associated with a set of credentials. This `User` therefore has additional methods that will use these credentials.

## Let's code!
#### Create a Logged User
A `LoggedUser` can be created using the current thread set of credentials, or you can use a set of credentials and create it from the `User.GetLoggedUser` method.
```C#
// Get the LoggedUser from the current thread credentials
var loggedUser = User.GetLoggedUser();

// Get a LoggedUser from a specific set of credentials
var userCredentials = TwitterCredentials.CreateCredentials("access_t", "access_ts", "consumer_t", "consumer_ts");
var loggedUser = User.GetLoggedUser(userCredentials);
```

#### Work with the Logged User
A `LoggedUser` contains a new set of methods in addition to the one available from the `User` class.
When invoking any of these new methods from the LoggedUser, the operation will use the credentials associated with this user (`loggedUser.Credentials`).

For example you can get his Home Timeline, his account settings, private messages...

``` c#
// Timeline
var homeTimeline = loggedUser.GetHomeTimeline();

// Settings
var accountSettings = loggedUser.GetAccountSettings();

// Messages
var latestMessagesReceived = loggedUser.GetLatestMessagesReceived();
var latestMessagesSent = loggedUser.GetLatestMessagesSent();

// Relationships
var relationshipDetails = loggedUser.GetRelationshipWith("tweetinviapi");
var success = loggedUser.FollowUser("tweetinviapi");

var incomingFriendshipRequests = loggedUser.GetUsersRequestingFriendship();
var outgoingFriendshipRequests = loggedUser.GetUsersYouRequestedToFollow();

// Saved Searches
var savedSearches = loggedUser.GetSavedSearches();

// Lists
var success = loggedUser.SubsribeToList(<list_identifier>);

// Block and Report
var success = loggedUser.ReportUserForSpam("mean_person");
var success = loggedUser.BlockUser("person_speaking_too_much!");

// ... Intellisense is your friend now!
```