## Overview
Error handling is an important topic for Twitter developers. The reason is that an operation can be invalid, unauthorized, rate limited... and this will result in the REST API to throw an exception (the `WebRequest` returns a status code that indicates that an error occurred).

It is therefore essential that each time you execute an operation on Twitter you make sure that nothing goes wrong.
Tweetinvi provides the `ExceptionHandler` which goal is to make the life of developers easier when it comes to exception handling.

**Important note** : by default the exception handler is swallowing exceptions and any request that would have thrown an exception will instead return null or false.

## Let's code

### How should I handle exceptions?

Tweetinvi gives developers 2 ways to handle exceptions.
* **Global Application Handling Mechanism (DEFAULT BEHAVIOR)** : You will be able to tell if the operation has failed because the result will either be null or false. But you will not be able to easily check which error caused the exception.
* **Per request exception handling** : Every failing request will throw a `TwitterException`. This exception is a great way to identify what went wrong during the query. But it means that you will need to have a try/catch around each of your query.

Please read the following parts so that you can compare the code and to understand when to use each of the solution.

### Global Application Handling Mechanism

*Quick Example*
``` c#
var authenticatedUser = User.GetAuthenticatedUser();

if (authenticatedUser == null) // Something went wrong but we don't know what
{
    // We can get the latest exception received by Tweetinvi
    var latestException = ExceptionHandler.GetLastException();
    Console.WriteLine("The following error occured : '{0}'", latestException.TwitterDescription);
}
```

### Per request exception handling
This solution will give you more control over the exception handling. But it will require that you add a try/catch around every method from the Tweetinvi library that actually execute a `WebRequest`.

*Quick Example*
``` c#
// Disable the exception swallowing to allow exception to be thrown by Tweetinvi
ExceptionHandler.SwallowWebExceptions = false;

// Execute an operation
try
{
    var authenticatedUser = User.GetAuthenticatedUser();
}
catch (TwitterException ex)
{
	// Perform your custom exception handling for this specific problem
    Console.WriteLine("Something went wrong when we tried to access your account information : '{0}'", ex.TwitterDescription);
}
```

### Parameters Exceptions
At the current time, Tweetinvi is almost always returning null or false if a parameter is invalid. This behavior should be changed in the coming releases of Tweetinvi. The objective of the `ExceptionHandler` isn't to manage all the exceptions for you but instead manage Twitter REST API issues.

Therefore in release 0.9.9.x or 0.9.10.x, passing invalid parameters will throw exceptions.