## Overview
Twitter gives you the possibility to *get* and *set* some of an authenticated user settings.

* [Get Account Settings](#get-account-settings)
* [Update Account Settings](#update-account-settings)

## Let's code
### Get Account Settings
``` C#
// Get the twitter settings for the authenticated user
var userSettings = authenticatedUser.GetAccountSettings();
```

### Update Account Settings
``` c#
var parameter = new AccountSettingsRequestParameters()
{
    Languages = new List<Language> {Language.English, Language.French},
    // ... 
};

var newAccountSettings = Account.UpdateAccountSettings(parameter);
```