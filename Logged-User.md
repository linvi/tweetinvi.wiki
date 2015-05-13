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
The `LoggedUser` class contains a new set of methods in addition to the one available from the `User` class.

For example you can get this specific user account settings, his private messages, his relationships...
* User Settings
``` C#
// Get the twitter settings for the current user
var userSettings = loggedUser.GetAccountSettings();
```