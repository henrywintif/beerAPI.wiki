Certain api actions require an api token to make. An example of such an action would be [adding a beer to the database](https://github.com/henrywinn/beerAPI/wiki/Add-Beer).

Only [registered users](https://github.com/henrywinn/beerAPI/wiki/Creating-User) can get auth tokens. You can [retrieve an auth token from a registered user](https://github.com/henrywinn/beerAPI/wiki/Get-API-Token) using the username and password over Basic Auth. 

SSL is not supported at this time, but this is a priority!!

At this point in time, there is only one type of auth token, and all of them expire after 7 days.

Definitely interested in using OAuth2.0 for authentication.
