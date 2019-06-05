This wiki is only intended for developers wishing to use **a-mirror-bot** with their bot. If you're not a developer, you probably won't find much useful in here.

# Requests and responses
All api requests and responses are done in json. HTTP status codes are used appropriately in responses to help developers handle errors.

## Request
All requests should have a similar payload:

```json
{
    "auth": {
        "apiToken": "a-unique-token",
        "botToken": "a-unique-bot-token"
    },
    "data": {
    }
}
```

The `auth` key is consistent across all requests, but the `data` key will obviously change depending on the endpoint you're trying to hit.

## Response
Like requests, all responses will have a very similar payload with exceptions listed on that request's wiki page.

```json
{
    "status": {
        "status": 200,
        "message": "OK",
        "data": {}
    }
}
```

# Endpoint location
All api requests should be directed at `https://central.amirror.link`. Individual URL's and HTTP methods required to use them are listed in their appropriate sections in the wiki.