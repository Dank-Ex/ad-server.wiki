Welcome to the Dank Ex Server side rewarding API, v1.

This API allows you to reward ad placements.

## API Endpoint
All calls are made on the standard data ingestion endpoint:

    https://api-prod.dankex.net

## Request
Calls to the API are made with a POST to the API endpoint.

    GET /webhook/1/ad_action/<org>

**\<org\>** - _string_ - Should be replaced with the organization name.

The request should contain the following elements in the query string.

**\<secret_key\>** - _string_ - The secret key for this campaign action.  The secret key should be considered extremely confidential and never transmitted to the client or saved in a public source repo.  A user can arbitrarily reward themselves if the secret_key is exposed.

**\<player_id\>** - _string_ - The player ID passed to the campaign action identifying the user.

**\<idempotent_key\>** - _string_ - A unique identifier to identify this request.  Multiple requests with the same idempotent_key will result in the user only being rewarded once.  A UUID v4 is appropriate for this field.

## Response
The API responds with the following depending on the result.

### Success
Action has been successfully credited.

     HTTP/1.1 200 OK
     Content-Type: text/plain
     Content-Length: 2
     Date: Sun, 10 Nov 2013 04:24:17 GMT

     OK

### Bad Request
Bad request.  Check with documentation and verify that you are sending all required fields and valid data types in those fields.

     HTTP/1.1 400 Bad Request

### Not Found
If the secret key is invalid or the player is not found.

     HTTP/1.1 404 Not Found

### All other error codes.
Internal server error. Clients should treat these as soft errors and resend the request.  Note: You should resend the request with an identical idempotent_key to guarantee the user will not be double-credited.

     HTTP/1.1 500 Internal Server Error

### Timeout
Resend the request with an identical idempotent_key to ensure the user is rewarded.

## Example Requests

```
curl 'https://api-prod.dankex.net/webhook/1/ad_action/testorg?secret_key=xxx&player_id=1&idempotent_key=852fa73d-5d04-4ea5-a334-f93e8753ee9f' -D -
```

```
HTTP/2 200 
date: Fri, 31 Jan 2020 17:32:45 GMT
content-type: text/plain; charset=utf-8
content-length: 2
server: nginx/1.14.0 (Ubuntu)
access-control-allow-origin: *
access-control-allow-methods: GET,PUT,POST,DELETE,OPTIONS
access-control-allow-headers: content-type,accept,x-player-session-key
access-control-max-age: 3600
cache-control: no-cache, no-store, must-revalidate
etag: W/"2-nOO9QiTIwXgNtWtBJezz8kv3SLc"

OK
```
