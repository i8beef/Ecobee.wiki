# Ecobee

This library provides basic wrapping functionality for communicating with the Ecobee API. That includes:

1. Strongly typed protocol library for all supported requests.
2. A client that handles authentication token handshakes and simple messaging.

Note that due to the nature of Ecobee's authentication protocol, any calling code of this library is responsible for caching access tokens / refresh tokens. These tokens have expirations of 1 hour, and 1 year respectfully (subject to change at Ecobee's will). As such, and app using their API has to facilitate long term token storage.

In the event that a refresh token is not utilized within a year, reauthorization of the application will be necessary in Ecobee's interface.

For more information about auth, and the structure of the API calls that this library facilitates, please see [Ecobee's API documentation](https://www.ecobee.com/home/developer/api/documentation/v1/auth/auth-intro.shtml).
