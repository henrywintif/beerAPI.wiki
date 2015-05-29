Certain api actions require an api token to make. An example of such an action would be [adding a beer to the database](https://github.com/henrywinn/beerAPI/wiki/Add-Beer).

All authentication is made using auth tokens, except for retrieving an auth token for a user.

Only [registered users](https://github.com/henrywinn/beerAPI/wiki/Creating-User) can get auth tokens. You can [retrieve an auth token from a registered user](https://github.com/henrywinn/beerAPI/wiki/Get-API-Token) using the username and password over Basic Auth. 

Once you have an auth token, use that token as the username on Basic Auth for any calls that need to be authenticated. Calls to the api that don't require authentication will still work if an api key is given.

SSL is not supported at this time, but this is a priority!!

At this point in time, there is only one type of auth token, and all of them expire after 7 days.

Definitely interested in using OAuth2.0 for authentication.
