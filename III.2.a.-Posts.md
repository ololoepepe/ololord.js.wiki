## Get specific post

Get one post by it's board name and number.

### Request

```
/api/post.json?boardName=<bn>&postNumber=<pn>
```

### Result

An object representing the post.

### Result example

```
{
    "boardName": "int",
    "createdAt": "2015-02-18T18:42:55.326Z",
    "email": null,
    "geolocation": {
        "cityName": "Yekaterinburg",
        "countryCode": "RU",
        "countryName": "Russian Federation",
        "flagName": "RU.png"
    },
    "markup": [
        "EXTENDED_WAKABA_MARK",
        "BB_CODE"
    ],
    "name": null,
    "number": 4,
    "options": {
        "showTripcode": false,
        "signAsOp": false
    },
    "rawText": "курлык",
    "subject": null,
    "text": "курлык",
    "threadNumber": 4,
    "updatedAt": null,
    "user": {
        "level": null
    },
    "bannedFor": false,
    "sequenceNumber": 1,
    "referencedPosts": [],
    "referringPosts": [
        {
            "boardName": "int",
            "postNumber": 59,
            "threadNumber": 4
        }
    ],
    "fileInfos": [
        {fileInfo},
        ...
    ],
    "rawSubject": null,
    "isOp": true,
    "opIp": true
}
```

**Note:** see [[Get specific file information|Server API#get specific file information]] for ```{fileInfo}``` object example.

### Error

On any error (invalid board name or post number, or an internal error), an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post number on a specific board

### Request

```
/api/lastPostNumber.json?boardName=<bn>
```

### Result

Last post number on the specified board.

### Result example

```
{ lastPostNumber: 1573 }
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post numbers on multiple boards

### Request

```
/api/lastPostNumbers.json?boardNames=<bn1>[&boardNames=<bn2>[...]]
```

Object map of last post numbers on ecah of the specified boards. If ```<boardNames>``` is not specified, returns a map of last post numbers on each of the available boards.

### Result example

```
{
    "b": 1573,
    ...
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post number in a specific thread

### Request

```
/api/threadLastPostNumber.json?boardName=<bn>&threadNumber=<tn>
```

### Result

Last post number in the specified thread.

### Result example

```
{ lastPostNumber: 1573 }
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post numbers in multiple threads

### Request

```
/api/threadLastPostNumbers.json?threads=<bn1>:<tn1>[&threads=<bn2>:<tn2>[...]]
```

Array of last post numbers in ecah of the specified threads. If ```<threads>``` is not specified, returns an empty array.

### Result example

```
[
    1573,
    ...
]
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.