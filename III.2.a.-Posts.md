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