# Welcome
Welcome to the audience SDK documentation!

# About the SDK
Please check out the [README.md](/Consumer-TMXRLAB/audience_sdk_unity_project/blob/main/README.md)

# Documentation
* [Initialization & Uninitialization](/Consumer-TMXRLAB/audience_sdk_unity_project/wiki/Initialization-&-Uninitialization)
* [Live Streaming](/Consumer-TMXRLAB/audience_sdk_unity_project/wiki/Live-Streaming)

# About group & profiles endpoints
These endpoints may use the following URL variations:
 * Group: `/gid/:groupid/*`
    * Also accepts: `/groups/:vanity_url/*`, `/ogg/:appid/*` (if ogg), `/games/:vanity_url/*` (if ogg)
 * Profiles: `/profiles/:steamid/*`
    * Also accepts: `/id/:vanity_url/*` (if custom URL set), `/my/*` (if logged in)

# About global rate limits & domains
 * `store.steampowered.com`: There's a limit to 300 store requests per 5 mins.

# About HTTP methods
Some endpoints support multiple HTTP methods.
The displayed method is determined using the following priority order:
 1. `GET`
 2. `POST`

# About Authentication
An endpoint is authenticated when it behaves differently when the user is logged in. This is typically reflected in the returned data. Additionally, an endpoint may not even work without an authenticated user.