This API requires both an `API token` and a `bot token` to authenticate any requests against it. Auth tokens need to be provided with every request.

# Getting tokens
Please [contact the developer](https://reddit.com/message/compose/?to=a-mirror-bot&subject=API%20Access) if you would like tokens for your bot. Make sure to include the following information with your request:

```
- bot username: 
- developer username: 
- contact e-mail: 
- active subreddits: 
- are you a mod of any/all of the above subreddits? 
```

# Authenticating your API requests
Once you have your tokens, it's very simple to authenticate your requests with the API; simply provide two headers (`X-ACM-API-Token` and `X-ACM-Bot-Token`) with every request, setting their values accordingly.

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