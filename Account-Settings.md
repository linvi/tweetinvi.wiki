## Overview
Twitter gives you the possibility to *get* and *set* some of an authenticated user settings.

## Let's code
``` C#
// Get the twitter settings for the authenticated user
var userSettings = loggedUser.GetAccountSettings();
```