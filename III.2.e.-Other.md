## Get captcha quota

### Request

```
/api/captchaQuota.json?boardName=<bn>
```

### Result

Captcha quota (number of posts a user may submit without solving a captcha) for the current user.

## Result example

```
{ quota: 3 }
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get headers for URL

### Request

```
/api/fileHeaders?url=<url>
```

### Result

An object map of header names and values retrieved with a HEAD request to the specified URL.

### Result example

```
{
    "server": "nginx/1.2.1",
    "date": "Thu, 19 Nov 2015 08:26:03 GMT",
    "content-type": "image/jpeg",
    "content-length": "1310989",
    "last-modified": "Mon, 16 Nov 2015 05:58:56 GMT",
    "expires": "Thu, 31 Dec 2037 23:55:55 GMT",
    "cache-control": "max-age=315360000",
    "accept-ranges": "bytes",
    "x-cache": "MISS from localhost",
    "x-cache-lookup": "MISS from localhost:3128",
    "via": "1.0 localhost (squid/3.1.19)",
    "connection": "close"
}
```

**Note:** normally, the server should use a proxy to hide it's IP, so some headers may be proxy-related.

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get private chat messages

### Request

```
/api/chatMessages.json[?lastRequestDate=<date>]
```

### Result

An object containing chats and last request date in ISO format. A ```lastRequestDate``` parameter may be specified in ISO date format. If so, only the messages added later than that date will be included in the reply.

**Note:** A combination of board name and post number is used to identify a chat, so no user data is revealed.

**Note 2:** By default, a chat is deleted if there are no new messages within 7 days.

### Result example

```
{
    "lastRequestDate": "2015-12-07T11:42:48.928Z",
    "chats": {
        "b:17179": [
            {
                "text": "Hi!",
                "date": "2015-12-03T17:14:17.781Z",
                "type": "out"
            },
            {
                "text": "Hello!",
                "date": "2015-12-03T17:33:19.850Z",
                "type": "in"
            },
            ...
        ]
    }
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get synchronization data

### Request

```
/api/synchronization.json?key=<key>
```

### Result

An object containing user synchronization data (browser localStorage and cookies content).

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.