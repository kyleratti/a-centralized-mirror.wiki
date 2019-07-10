This wiki is only intended for developers wishing to use **a-mirror-bot** with their bot. If you're not a developer, you probably won't find much useful in here.

# Requests and responses
All API requests and responses are done in JSON. HTTP status codes are used appropriately in responses to help developers handle errors.

## Request
All requests require authentication via the following headers:

* `X-ACM-API-TOKEN`: string
* `X-ACM-BOT-TOKEN`: string

If you're submitting a `POST` request, you will need to provide a JSON payload in the body using the following structure:

```json
{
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
All API requests should use `https://central.amirror.link/` as their base. Individual URL's and HTTP methods required to use them are listed in their appropriate sections in the wiki.