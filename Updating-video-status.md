Posting, updating, and removing links are all very simple transactions. Posting and updating are combined into one action (**a-mirror-bot** will decide which to do automatically).

# Posting/Updating
The data object should include both `redditPostId` and `url` properties.

## Request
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
        "url": "https://mymirrorsite.com/90sb7z.html"
    }
}
```
## Response
`HTTP 200`
```json
{
    "status": {
        "status": 200,
        "message": "OK"
    }
}
```

# Deleting
The data object should include both `redditPostId` and `url` keys.

## Request
`DELETE https://api.amirror.link/mirroredvideos/delete`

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
        "url": "https://mymirrorsite.com/90sb7z.html"
    }
}
```
## Response
`HTTP 200`
```json
{
    "status": {
        "status": 200,
        "message": "OK"
    }
}
```