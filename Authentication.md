This API requires two authentication tokens be provided in the headers of every request made against it.

# Getting Tokens
Please see [Add Your Bot > Getting Access](https://github.com/kyleratti/a-centralized-mirror/wiki/Add-Your-Bot#getting-access) for details on getting the necessary authentication tokens.

# Authenticating your API requests
Once you have your tokens, it's very simple to authenticate your requests with the API: provide two headers (`X-ACM-API-Token` and `X-ACM-Bot-Token`) with every request.

## Example

`POST https://api.amirror.link/mirroredvideos/update`

### Headers
```
X-ACM-API-Token: uniqueApiToken
X-ACM-Bot-Token: uniqueBotToken
```

### Body
```json
{
    "data": {
        "redditPostId": "90sb7z",
        "url": "https://mymirrorsite.com/90sb7z"
    }
}
```