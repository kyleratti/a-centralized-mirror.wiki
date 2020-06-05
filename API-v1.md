Interacting with the a-centralized-mirror service is done through a RESTful API. All requests to the API must include your tokens.

Posting a new link and updating an existing link are combined into one action (**a-mirror-bot** will decide which to do automatically).

# `GET /mirroredvideos/all`
Retrieves all mirrors managed by your bot.

## Response
```json
{
  "status": {
    "status": 200,
    "message": "Successfully located 1 mirror"
  },
  "data": {
    "count": 1,
    "mirrors": [
      {
        "mirrorUrl": "https://mymirrorbot.com/abc123",
        "redditPostId": "abc123",
        "createdAt": "2020-06-05T20:17:18.000Z",
        "updatedAt": "2020-06-05T20:17:18.000Z"
      }
    ]
  }
}
```