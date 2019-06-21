Posting, updating, and removing links are all very simple transactions. Posting and updating are combined into one action (**a-mirror-bot** will decide which to do automatically).

# Posting/Updating
The data object should include both `redditPostId` and `mirrorUrl` keys.

## Request
`POST https://central.amirror.link/video/update`
```json
{
    "auth": {
        "apiToken": "a-unique-token",
        "botToken": "a-unique-bot-token"
    },
    "data": {
        "redditPostId": "90sb7z",
        "mirrorUrl": "https://mymirrorsite.com/90sb7z.html"
    }
}
```
## Response
```json
{
    "status": {
        "status": 200,
        "message": "OK"
    }
}
```

# Deleting
The data object should include both `redditPostId` and `mirrorUrl` keys.

## Request
`DELETE https://central.amirror.link/video/delete`
```json
{
    "auth": {
        "apiToken": "a-unique-token",
        "botToken": "a-unique-bot-token"
    },
    "data": {
        "redditPostId": "90sb7z",
        "mirrorUrl": "https://mymirrorsite.com/90sb7z.html"
    }
}
```
## Response
```json
{
    "status": {
        "status": 200,
        "message": "OK"
    }
}
```