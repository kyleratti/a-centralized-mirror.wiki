This api requires both an `api token` and a `bot token` to authenticate any requests against it. The payload beyond that depends on the request you are making.

# Getting tokens
Please [contact the developer](https://reddit.com/message/compose/?to=Clutch_22&subject=a-mirror-bot%20-%20api%20access) if you would like tokens for your bot. Make sure to include the following information with your request:

```
bot username:
developer:
active subreddits:
are you a mod of any/all of the above subreddits?
```

# Authenticating your api requests
Once you have your tokens, it's very simple to authenticate your requests with the api. Simply pass a key to the body of your request called `auth` with child keys of `apiToken` and `botToken`, setting their values accordingly. Here's an example:

`POST /video/update`

Body:
```json
{
    "auth": {
        "apiToken": "a-unique-token",
        "botToken": "a-unique-bot-token"
    },
    "data": {
        "redditPostId": "90sb7z",
        "mirrorUrl": "https://mymirrorsite.com/90sb7z"
    }
}
```