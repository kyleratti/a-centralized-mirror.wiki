Posting, updating, and removing links are all very simple transactions. Posting and updating are combined into one action (**a-mirror-bot** will decide which to do automatically).

# Posting/Updating
The data object should include both `redditPostId` and `url` properties. Optionally, you can include a `linkType` property to indicate if the link is for a mirror (e.g., watching in-browser) or download (no watch option, download-only).

## Link Type

|Name|API Value|Purpose|
|---|---|---|
|Mirror|`0`|Indicates the link you are submitting is a mirror, intended to be streamed by the user on the page.|
|Download|`1`|Indicates the link you are submitting is for download-only, and that the user won't be able to stream it in their browser.|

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
        "url": "https://mymirrorsite.com/90sb7z.html",
        "linkType": 0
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