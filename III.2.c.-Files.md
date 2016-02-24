## Get specific file information

Get information about a file specified by file name or file hash.

### Request

```
/api/fileInfo.json?fileName=<fn>
```

or

```
/api/fileInfo.json?fileHash=<hash>
```

### Result

Information about the file.

### Result example

```
{
    "boardName": "b",
    "dimensions": null,
    "extraData": {
        "album": "Instinctus Bestialis",
        "artist": "Gorgoroth",
        "bitrate": "331",
        "duration": "00:05:44",
        "title": "Ad Omnipotens Aeterne Diabolus",
        "year": "2015"
    },
    "hash": "f21344991568a4bc629d82205c7cd9e5e852c9f8",
    "mimeType": "audio/mpeg",
    "name": "1445875397118.mp3",
    "postNumber": 14391,
    "rating": "SFW",
    "size": 14261667,
    "thumb": {
        "dimensions": {
            "height": 200,
            "width": 200
        },
    "name": "1445875397118s.png"
    }
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Check file existence

Get information about existence of a file specified by file name or file hash.

### Request

```
/api/fileExistence.json?fileName=<fn>
```

or

```
/api/fileExistence.json?fileHash=<hash>
```

### Result

A boolean value. If the file exists, ```true``` is returned. Otherwise, ```false``` is returned.

### Result example

```
true
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.