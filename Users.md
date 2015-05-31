## Overview
Tweetinvi allows developers to interact with Users and [[Logged Users|Logged User]]. LoggedUsers objects differ from User as they contains private credentials that can be used to perform actions on the User account.

## Let's code
### Get a User
``` c#
var user = User.GetUserFromId(<user_id>);
```
