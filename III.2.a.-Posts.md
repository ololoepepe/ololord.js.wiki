#### Contents

* [[Get specific post|III.2.a. Posts#get-specific-post]]
* [[Get last post number on a specific board|III.2.a. Posts#get-last-post-number-on-a-specific-board]]
* [[Get last post numbers on multiple boards|III.2.a. Posts#get-last-post-numbers-on-multiple-boards]]
* [[Get last post number in a specific thread|III.2.a. Posts#get-last-post-number-in-a-specific-thread]]
* [[Get last post numbers in multiple threads|III.2.a. Posts#get-last-post-numbers-in-multiple-threads]]

#### Requests

##### Get specific post

```
/api/post.json?boardName=<boardName>&postNumber=<postNumber>
```

Get one post by it's board name and number.

Returns an object representing the post.

Example:

```
/api/post.json?boardName=b&postNumber=29552

{
    "bannedFor": false,
    "boardName": "b",
    "createdAt": "2016-02-25T07:23:16.636Z",
    "email": null,
    "markup": [
        "EXTENDED_WAKABA_MARK",
        "BB_CODE"
    ],
    "name": null,
    "number": 29552,
    "options": {
        "showTripcode": false,
        "signAsOp": false
    },
    "rawText": ">>29551\r\nTest.",
    "subject": null,
    "text": "<a href=\"/b/res/29360.html#29551\" data-board-name=\"b\" data-post-number=\"29551\" data-thread-number=\"29360\">&gt;&gt;29551</a><br />Test.",
    "threadNumber": 29360,
    "updatedAt": null,
    "user": {
        "level": null
    },
    "sequenceNumber": 143,
    "referencedPosts": [
        {
            "boardName": "b",
            "postNumber": "29551",
            "threadNumber": 29360
        }
    ],
    "referringPosts": [
        {
            "boardName": "b",
            "postNumber": 29554,
            "threadNumber": 29360
        }
    ],
    "fileInfos": [
        {
            "dimensions": {
                "width": 640,
                "height": 480
            },
            "extraData": null,
            "hash": "91a64854f92199c5175d8bc9bb399382e04937b2",
            "mimeType": "image/jpeg",
            "name": "1456384996455.jpg",
            "rating": "SFW",
            "size": 61366,
            "thumb": {
                "dimensions": {
                    "width": 200,
                    "height": 150
                },
                "name": "1456384996455s.jpg"
            },
            "boardName": "b",
            "postNumber": 29552,
            "sizeKB": 59.927734375,
            "sizeText": "59.93KB, 640x480"
        }
    ],
    "rawSubject": null,
    "isOp": false
}
```

On any error (invalid board name or post number, or an internal error), an error object is returned.

Example:

```
/api/post.json?boardName=b&postNumber=100500

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "No such post"
}
```

##### Get last post number on a specific board

```
/api/lastPostNumber.json?boardName=<boardName>
```

Returns last post number on the specified board.

Example:

```
/api/lastPostNumber.json?boardName=b

{
    lastPostNumber: 1573
}
```

On any error, an error object is returned.

Example:

```
/api/lastPostNumber.json?boardName=c

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "Invalid board"
}
```

##### Get last post numbers on multiple boards

```
/api/lastPostNumbers.json?boardNames=<boardName1>[&boardNames=<boardName2>[...]]
```

Object map of last post numbers on each of the specified boards. If `<boardNames>` is not specified, returns a map of last post numbers on each of the available boards.

Example:

```
/api/lastPostNumbers.json?boardNames=b&boardNames=d

{
    "b": 29556,
    "d":487
}
```

On any error, an error object is returned.

Example:

```
/api/lastPostNumbers.json?boardNames=b&boardNames=c

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "Invalid board"
}
```

##### Get last post number in a specific thread

```
/api/threadLastPostNumber.json?boardName=<boardName>&threadNumber=<threadNumber>
```

Returns last post number in the specified thread.

Example:

```
/api/threadLastPostNumber.json?boardName=b&threadNumber=1

{
    lastPostNumber: 1573
}
```

On an internal error, an error object is returned. If the board or the thread specified does not exist, the post number is set to `0`.

Example:

```
/api/threadLastPostNumbers.json?boardName=b&threadNumber=100500

{
    lastPostNumber: 0
}
```

##### Get last post numbers in multiple threads

```
/api/threadLastPostNumbers.json?threads=<boardName1>:<threadNumber1>[&threads=<boardName2>:<threadNumber2>[...]]
```

Returns an array of last post numbers in ecah of the specified threads. If `<threads>` is not specified, returns an empty array.

Example:

```
/api/threadLastPostNumbers.json?threads=b:1&threads=d:2

[
    20431,
    486
]
```

On an internal error, an error object is returned. If a board or a thread specified does not exist, the corresponding post number is set to `0`.

Example:

```
/api/threadLastPostNumbers.json?threads=b:1&threads=d:3

[
    20431,
    0
]
```