This API requires both an `API token` and a `bot token` to authenticate any requests against it. Auth tokens need to be provided with every request.

# Getting tokens
Please [contact the developer](https://reddit.com/message/compose/?to=a-mirror-bot&subject=API%20Access) if you would like tokens for your bot. Make sure to include the following information with your request:

```
bot username:
developer:
active subreddits:
are you a mod of any/all of the above subreddits?
```

# Authenticating your API requests
Once you have your tokens, it's very simple to authenticate your requests with the API; simply provide two headers (`X-ACM-API-TOKEN` and `X-ACM-BOT-TOKEN`) with every request, setting their values accordingly. Here's an example:

`POST https://central.amirror.link/video/update`

## Headers
```
X-ACM-API-TOKEN: uniqueApiToken
X-ACM-BOT-TOKEN: uniqueBotToken
```

## Body
```json
{
    "data": {
        "redditPostId": "90sb7z",
        "mirrorUrl": "https://mymirrorsite.com/90sb7z"
    }
}
```