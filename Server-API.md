**You should specify hashpass cookie (hex representation of a SHA-1 hash) for the server to be able to identify you as a registered user/moder/admin.** Example: ```hashpass=fddebfd492adb4d664b6631ca8c61070c8aaf720```.

# Request list

* [[Static data|Server API#static data]]
 + [[Get base site description|Server API#get base site description]]
 + [[Get specific board description|Server API#get specific board description]]
 + [[Get all boards description|Server API#get all boards description]]
 + [[Get UI translations|Server API#get ui translations]]
 + [[Get list of template partials|Server API#get list of template partials]]
* [[Dynamic data|Server API#dynamic data]]
 + [[Get specific post|Server API#get specific post]]
 + [[Get thread information|Server API#get thread information]]
 + [[Get specific file information|Server API#get specific file information]]
 + [[Check file existence|Server API#check file existence]]
 + [[Get last post number on a specific board|Server API#get last post number on a specific board]]
 + [[Get last post numbers on multiple boards|Server API#get last post numbers on multiple boards]]
 + [[Get last post number in a specific thread|Server API#get last post number in a specific thread]]
 + [[Get last post numbers in multiple threads|Server API#get last post numbers in multiple threads]]
 + [[Get captcha quota|Server API#get captcha quota]]
 + [[Get ban information for a specific user|Server API#get ban information for a specific user]]
 + [[Get private chat messages|Server API#get private chat messages]]
 + [[Get synchronization data|Server API#get synchronization data]]
 + [[Get headers for URL|Server API#get headers for url]]
 + [[Get user IP address|Server API#get user ip address]]
* [[Pages and threads|Server API#pages and threads]]
 + [[Get JSON representation of a page|Server API#get json representation of a page]]
 + [[Get JSON representation of a thread|Server API#get json representation of a thread]]
 + [[Get JSON representation of a board catalog|Server API#get json representation of a board catalog]]
* [[POST requests|Server API#post requests]]
 + [[Create thread|Server API#create thread]]
 + [[Create post|Server API#create post]]
 + [[Markup text|Server API#markup text]]
 + [[Edit post|Server API#edit post]]
 + [[Add files|Server API#add files]]
 + [[Edit audio tags|Server API#edit audio tags]]
 + [[Delete post|Server API#delete post]]
 + [[Delete file|Server API#delete file]]
 + [[Move thread|Server API#move thread]]
 + [[Ban user|Server API#ban user]]
 + [[Delall|Server API#delall]]
 + [[Set thread fixed|Server API#set thread fixed]]
 + [[Set thread closed|Server API#set thread closed]]
 + [[Set thread unbumpable|Server API#set thread unbumpable]]
 + [[Send private chat message|Server API#send private chat message]]
 + [[Delete private chat messages|Server API#delete private chat messages]]
 + [[Set synchronization data|Server API#set synchronization data]]
 + [[Search for posts|Server API#search for posts]]
* [[Captcha engines|Server API#captcha engines]]
 + [[Google reCAPTCHA|Server API#google recaptcha]]
 + [[Google reCAPTCHA v1 (old)|Server API#google recaptcha v1 old]]
 + [[Yandex captcha|Server API#yandex captcha]]
 + [[Codecha|Server API#codecha]]

# Shortcuts

* ```<bn>``` — board name
* ```<pn>``` — post number
* ```<tn>``` — thread number
* ```<fn>``` — file name

# Error object

## Example

```
{
    "title": "Ошибка",
    "errorMessage": "Ошибка",
    "errorDescription": "Invalid board instance"
}
```

# Static data

## Get base site description

### Request

```
/misc/base.json
```

### Result

Base site information: date format, supported captcha engines, etc.

### Result example

```
{
    "site": {
        "protocol": "https",
        "domain": "test.allchan.su",
        "pathPrefix": "",
        "locale": "ru",
        "dateFormat": "DD/MM/YYYY ddd HH:mm:ss",
        "timeOffset": 180,
        "youtubeApiKey": "key",
        "vkontakte": {
            "integrationEnabled": true,
            "appId": "YOUR_APP_ID"
        },
        "twitter": {
            "integrationEnabled": true
        }
    },
    "user": {
        "ip": "YOUR_IP",
        "hashpass": "YOUR_HASHPASS",
        "level": "ADMIN",
        "loggedIn": true
    },
    "styles": [
        {
            "name": "burichan",
            "title": "Burichan"
        },
        ...
    ],
    "codeStyles": [
        {
            "name": "androidstudio",
            "title": "Android Studio"
        },
        ...
    ],
    "deviceType": "desktop",
    "availableCodeLangs": [
        {
            "id": "javascript",
            "name": "JavaScript"
        },
        ...
    ],
    "maxSearchQueryLength": 100,
    "markupModes": [
        {
            "name": "NONE",
            "title": "No markup"
        },
        {
            "name": "EXTENDED_WAKABA_MARK",
            "title": "Extended WakabaMark only"
        },
        {
            "name": "BB_CODE",
            "title": "bbCode only"
        },
        {
            "name": "EXTENDED_WAKABA_MARK,BB_CODE",
            "title": "Extended WakabaMark and bbCode"
        }
    ],
    "supportedCaptchaEngines": [
        {engine},
        ...
    ]
}
```

**Note:** see [[Get specific board description|Server API#get specific board description]] for ```{engine}``` object example.

## Get specific board description

### Request

```
/misc/board/<bn>.json
```

### Result

Description of a specific board.

### Result example

```
{
    "board": {
        "name": "b",
        "title": "/b/ратство",
        "defaultUserName": "Аноним",
        "showWhois": false,
        "hidden": false,
        "postingEnabled": true,
        "draftsEnabled": true,
        "captchaEnabled": true,
        "maxEmailLength": 150,
        "maxNameLength": 50,
        "maxSubjectLength": 150,
        "maxTextLength": 15000,
        "maxPasswordLength": 50,
        "maxFileCount": 1,
        "maxFileSize": 20000000,
        "maxLastPosts": 3,
        "markupElements": [
            "BOLD", "ITALICS", "STRIKED_OUT",
            "UNDERLINED", "SPOILER", "QUOTATION",
            "SUBSCRIPT", "SUPERSCRIPT", "URL"
        ],
        "supportedFileTypes": [
            "application/pdf", "audio/mpeg", "audio/ogg",
            "audio/wav", "image/gif", "image/jpeg", "image/png",
            "video/mp4", "video/ogg", "video/webm"
        ],
        "supportedCaptchaEngines": [
            {
                "id": "google-recaptcha",
                "title": "Google reCAPTCHA",
                "publicKey": "key",
                "scriptSource": "https://www.google.com/recaptcha/api.js",
                "widgetTemplate": "googleRecaptchaWidget"
            },
            ...
        ],
        "bumpLimit": 500,
        "postLimit": 1000,
        "bannerFileNames": [
            "1.gif",
            "2.gif"
        ]
    }
}
```

## Get all boards description

### Request

```
/misc/boards.json
```

### Result

Array of objects describing all available boards.

### Result example

```
{
    "boards": [
        {board},
        ...
    ]
}
```

**Note:** see [[Get specific board description|Server API#get specific board description]] for ```{board}``` object example.

## Get UI translations

### Request

```
/misc/tr.json
```

### Result

An object-map of UI translations.

### Result example

```
{
    "tr": {
        "toPlaylistPageText": "Плей-лист",
        "toMarkupPageText": "Разметка",
        "toHomePageText": "На главную",
        "framedVersionText": "Версия с фреймом",
        ...
    }
}
```

## Get list of template partials

### Request

```
/misc/partisls.json
```

### Result

Array of all available template partials.

### Result example

```
[
    "addFilesForm",
    "deleteFileForm",
    "deletePostForm",
    "editAudioTagsForm",
    "editPostForm",
    "favoritesElement",
    "fileInputs",
    "post",
    "postFile",
    "postFileThumb",
    "postName",
    "postReference",
    "postReferringPosts",
    "postSubject",
    "setVotingOpenedForm",
    "settingsTable",
    "userBan"
]
```

# Dynamic data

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

## Get thread information

### Request

```
/api/threadInfo.json?boardName=<bn>&threadNumber=<tn>
```

### Result

Information about a thread *without* posts.

### Result example

```
{
    "number": 1,
    "bumpLimit": 500,
    "postLimit": 1000,
    "bumpLimitReached": true,
    "postLimitReached": false,
    "closed": false,
    "fixed": false,
    "postCount": 547,
    "postingEnabled": true
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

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

## Get ban information for a specific user

### Request

```
/api/bannedUser.json?ip=<ip>
```

### Result

Information about a banned user.

### Result example

```
{
    "ip": "127.0.0.1",
    "bans": {
        "3dpd": {
            "boardName": "3dpd",
            "expiresAt": null,
            "level": "READ_ONLY",
            "reason": "",
            "postNumber": null,
            "createdAt": "2015-11-19T09:24:00.728Z"
        },
        ...
    }
}
```

### Error

If no banned user with the specified IP is found, ```null``` is returned.

On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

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

## Get user IP address

**For moderators and administrators only.**

### Request

```
/api/userIp.json?boardName=<bn>&postNumber=<pn>
```

### Result

An object containing the user's IP address in IPv6 form and possibly the user's IP address in IPv4 form (if convertable).

### Result example

```
{
    "ip": "::c0a8:2",
    "ipv4": "192.168.0.2"
}
```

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

# Pages and threads

## Get JSON representation of a page

### Request

```
/<bn>/<page>.json
```

**Note:** page numbers begin from 0.

### Result

JSON representation of a page.

### Result example

```
{
    "threads": [
        {thread},
        ...
    ],
    "pageCount": 1,
    "currentPage": 0,
    "lastPostNumber": 60,
    "postingSpeed": "2.6 post(s) per hour."
}
```

**Note:** see [[Get JSON representation of a thread|Server API#get json representation of a thread]] for ```{thread}``` object example, and [[Get specific board description|Server API#get specific board description]] for ```{board}``` object example.

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get JSON representation of a thread

### Request

```
/<bn>/res/<tn>.json
```

### Result

JSON representation of a thread.

### Result example

```
{
    "thread": {
        "number": 4,
        "bumpLimit": 500,
        "postLimit": 1000,
        "bumpLimitReached": false,
        "postLimitReached": false,
        "closed": false,
        "fixed": false,
        "postCount": 5,
        "postingEnabled": true,
        "opPost": {post},
        "posts": [
            {post},
            ...
        ]
    },
    "lastPostNumber": 60
}
```

**Note:** see [[Get specific post|Server API#get specific post]] for ```{post}``` object example, and [[Get specific board description|Server API#get specific board description]] for ```{board}``` object example.

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get JSON representation of a board catalog

### Request

```
/<bn>/catalog.json
```

### Result

JSON representation of a board catalog.

### Result example

```
{
    "threads": [
        {thread},
        ...
    ],
    "lastPostNumber": 65,
    "postingSpeed": "2.6 post(s) per hour."
}
```

**Note:** see [[Get JSON representation of a thread|Server API#get json representation of a thread]] for ```{thread}``` object example, and [[Get specific board description|Server API#get specific board description]] for ```{board}``` object example.

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

# POST requests

Body of all requests must be ```multipart/form-data```-encoded.

## Create thread

### Request

```
/action/createThread
```

### Fields

#### boardName

Name of the board to create thread on.

#### captchaEngine

Identifier of captcha engine used to solve/check captcha. Optional if user captcha quota is greater than 0 for the board.

#### \<captcha\>

Actual field(s) name(s) depends on the captcha engine used. See [[Captcha engines|Server API#captcha engines]] for details. Optional if user captcha quota is greater than 0 for the board.

#### fileHashes

List of comma-separated file hashes. Optional. If corresponding files exist on the server, they will be copied and used just as normal attached files.

#### email

Poster e-mail. Optional.

#### name

Poster name. Optional.

#### subject

Thread subject. Optional.

#### text

Post text. Optional if one or more files are attached (including file hashes and file URLs).

#### signAsOp

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true```, the ```[OP]``` sign will be added to the first thread post.

#### tripcode

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true``` and the ```hashpass``` cookie is not empty, the tripcode will be added to the post.

#### password

Password, which may be used to delete the thread later. Optional.

#### markupMode

Value: ```NONE```|```EXTENDED_WAKABA_MARK```|```BB_CODE```|```EXTENDED_WAKABA_MARK,BB_CODE```. Optional. Defaults to ```NONE```. The post text will be rendered using the specified markup mode.

#### file_\<id\>

File. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files with no data (zero size) are ignored.

#### file_url_\<id\>

File URL. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files specified by URLs will be downloaded on the server side. Files with no data (zero size) are ignored.

#### file_\<id\>_rating

Value: ```SFW```|```R-15```|```R-18```|```R-18G```. Optional. Defaults to ```SFW```. ```<id>``` must correspond to the ```file_<id>``` or ```file_url_<id>``` field.

### Effect

Creates a new thread on the specified board.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Create post

### Request

```
/action/createPost
```

See [[Create thread|Server API#create thread]] for details. The only difference is that a ```threadNumber``` field must be present, specifying the thread to add post to, and it is not required to attach a file. ```signAsOp``` mark will only be added to the post if the client IP is equal to the IP of the user who created the thread (OP).

### Effect

Creates a new post in the specified thread on the specified board.

### Result

Returns an object with short post description (```boardName``` and ```postNumber``` fields).

### Error

On any error returns an error object See [[Error object|Server API#error object]] for details.

## Markup text

### Request

```
/action/markupText
```

### Fields

#### boardName

Name of the board to create post on.

#### email

Poster e-mail. Optional.

#### name

Poster name. Optional.

#### subject

Thread subject. Optional.

#### text

Post text.

#### signAsOp

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true```, the ```[OP]``` sign will be added to the first thread post.

#### tripcode

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true``` and the ```hashpass``` cookie is not empty, the tripcode will be added to the post.

#### markupMode

Value: ```NONE```|```EXTENDED_WAKABA_MARK```|```BB_CODE```|```EXTENDED_WAKABA_MARK,BB_CODE```. Optional. Defaults to ```NONE```. The post text will be rendered using the specified markup mode.

### Effect

Applies markup to the text and name/e-mail/etc. Returns parsed post draft for further usage.

### Result

Returns an object representing the parsed post draft.

### Error

On any error returns an error object See [[Error object|Server API#error object]] for details.

## Edit post

**For moderators and administrators only.**

```
/action/editPost
```

See [[Create post|Server API#create post]] for details.

### Additional fields compared to [[Create post|Server API#create post]]

#### postNumber

The number of a post to edit.

### Removed fields compared to [[Create post|Server API#create post]]

* ```file_<id>```
* ```file_url_<id>```
* ```file_<id>_rating```
* ```fileHashes```
* ```file```
* ```captchaEngine```
* ```signAsOp```
* ```tripcode```

#### password

This field is used to edit a post if ```hashpass``` is not specified (either for the request or for the post).

**Note:** users with access level ```MODER``` and higher may edit posts of the users with access level lower then their own.

### Result

Returns an object with short post description (```boardName``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Add files

### Request

```
/action/addFiles
```

### Fields

#### boardName

Name of the board of the target post.

#### postNumber

Number of the target post.

#### file_\<id\>

File. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files with no data (zero size) are ignored.

#### file_url_\<id\>

File URL. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files specified by URLs will be downloaded on the server side. Files with no data (zero size) are ignored.

#### file_\<id\>_rating

Value: ```SFW```|```R-15```|```R-18```|```R-18G```. Optional. Defaults to ```SFW```. ```<id>``` must correspond to the ```file_<id>``` or ```file_url_<id>``` field.

#### password

This field is used to add files to a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Adds specified files to the target post if total post count does not exceed the maximum file count for the board.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Edit audio tags

**Note:** This request will only succeed if the target file is an audio file (mime type is ```audio/*```).

### Request

```
/action/editAudioTags
```

### Fields

#### fileName

Name of the file.

#### album

Track album.

#### artist

Track artist.

#### title

Track title.

#### year

Track release year.

#### password

This field is used to edit audio tags of a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Changes the specified audio file's tags.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete post

### Request

```
/action/deletePost
```

### Fields

#### boardName

Name of the board of the target post.

#### postNumber

Numbr of the target post.

#### password

This field is used to delete a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Deletes the specified post. If a post is the first post in a thread, deletes entire thread.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete file

### Request

```
/action/deleteFile
```

### Fields

#### fileName

Name of the file to delete.

#### password

This field is used to delete a file if ```hashpass``` is not specified (either for the request or for the corresponding post).

### Effect

Deletes the specified file. If the corresponding post text is null and there are no other files attached to the post, the operation will fail.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Move thread

**Note:** a user must have access level ```MODER``` or higher to move a thread.

### Request

```
/action/moveThread
```

### Fields

#### boardName

Name of the board of the target thread.

#### threadNumber

Numbr of the target thread.

#### targetBoardName

Name of the board to move the thread to.

#### password

This field is used to move a thread if ```hashpass``` is not specified (either for the request or for the corresponding post).

### Effect

Moves the specified thread to another board. Post numbers are changed, post links are changed, and attached files are moved. Post search index and other stuff are changed accordingly.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Ban user

**Note:** a user must have access level ```MODER``` or higher to ban another user. Another user's access level must be lower.

```
/action/banUser
```

### Fields

#### userIp

IP of a user to ban.

#### boardName

Name of a board of the post for which the user is to be banned. Optional.

#### postNumber

Number of a post for which the user is to be banned. Optional.

#### banBoard_\<bn\>

Name of a board to ban a user on.

#### banLevel_\<bn\>

Ban level on the corresponding board. Value: ```NONE```|```READ_ONLY```|```NO_ACCESS```. Optional.

#### banExpires_\<bn\>

Time (in ```YYYY/MM/DD HH:mm``` format) when the ban expires. Optional

#### banReason_\<bn\>

Ban reason. Any string. Optional.

#### banPostNumber_\<bn\>

Number of a post on the corresponding board, for which the user is to be banned. Optional.

### Effect

Sets the specified user's ban levels for each of the available boards. If ban level for a board is not specified, the user is considered not banned on that board.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delall

**Note:** a user must have access level ```MODER``` or higher to move a thread.

```
/action/delall
```

### Fields

#### userIp

IP of a user whose posts are subject to deletion.

#### boardName

Name of a board on which the specified user's post must be deleted. Use ```*``` to delete the user's posts on all boards.

### Effect

Deletes all user's posts on a specified board (or on all boards). Threads are deleted as threads (surprise!).

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Set thread fixed

**Note:** a user must have access level ```MODER``` or higher to make a thread fixed/not fixed.

```
/action/setThreadFixed
```

### Fields

#### boardName

Name of the board of the target thread.

#### threadNumber

Numbr of the target thread.

#### fixed

Determines if a thread should be marked as fixed or not. Values: ```true```|```false``` (strings, not booleans, because HTTP POST does not support booleans).

### Effect

Marks thr target thread as fixed or not fixed.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields)e.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Set thread closed

**Note:** a user must have access level ```MODER``` or higher to make a thread closed/opened.

```
/action/setThreadClosed
```

### Fields

#### boardName

Name of the board of the target thread.

#### threadNumber

Numbr of the target thread.

#### closed

Determines if a thread should be marked as closed or not. Values: ```true```|```false``` (strings, not booleans, because HTTP POST does not support booleans).

### Effect

Marks the target thread as closed or not opened.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Set thread unbumpable

**Note:** a user must have access level ```MODER``` or higher to make a thread unbumpable.

```
/action/setThreadUnbumpable
```

### Fields

#### boardName

Name of the board of the target thread.

#### threadNumber

Numbr of the target thread.

#### unbumpable

Determines if a thread should be marked as unbumpable. Values: ```true```|```false``` (strings, not booleans, because HTTP POST does not support booleans).

### Effect

Marks the target thread as unbumpable or bumpable. Unbumpable threads are not bumped on new posts.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Send private chat message

```
/action/sendChatMessage
```

### Fields

#### boardName

Name of the board of the target user's post.

#### postNumber

Number of the target user's post.

#### text

Text of the message.

### Effect

Adds the message to the chat identified by ```boardName``` and ```postNumber```.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete private chat messages

```
/action/deleteChatMessages
```

### Fields

#### boardName

Name of the board of the target user's post.

#### postNumber

Number of the target user's post.

### Effect

Detaches the the chat identified by ```boardName``` and ```postNumber``` from the user. Messages are **NOT** deleted and will be accessible by the interlocutor. This action does **NOT** prevent the user from receiving messages with the specified chat identifier if the interlocutor sends one again.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Set synchronization data

```
/action/synchronize
```

### Fields

#### key

A key used to retrieve the data.

#### data

The data itself. Must be a stringified JSON.

### Effect

Stores user synchronization data (browser localStorage and cookies content) on the server to synchronize with other devices.

**Note:** By default, the data is deleted within 5 minutes after being stored.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Search for posts

```
/action/search
```

### Fields

#### query

Search query.

* ```+word``` — post must contain the word
* ```-word``` — post must NOT contain the word
* ```word``` — post may contain the word
* ```"two words"``` — phrase treated as an integral word

#### boardName

Name of the board where to search for posts. Use ```*``` to search on all boards.

### Effect

Searches for posts with the text/subject satisfying the search query.

### Result

Returns an object containing found posts. Queried words are highlighted.

### Result exmaple

```
{
    "searchQuery": "word",
    "searchBoard": "b",
    "searchResults": [
        {
            "boardName": "b",
            "postNumber": 31194,
            "threadNumber": 7770,
            "subject": "root",
            "text": "ome text <b><font color=\"red\">word</font></b> more text"
        }
    ]
}
```

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

# Captcha engines

## Yandex captcha

### ID

```yandex-captcha-elatm``` (Latin)

or

```yandex-captcha-estd``` (Digits)

or

```yandex-captcha-rus``` (Cyrillic)

### Fields

#### yandexCaptchaChallenge

The challenge.

#### yandexCaptchaResponse

The user response.

### Retrieving the challenge

#### Request

```
api/yandexCaptchaImage.json?type=<type>
```

Types: ```elatm```, ```estd```, ```rus```.

#### Result

Object with challenge and challenge URL fields.

#### Result example

```
{
    "challenge": "232E098Sq6UqARfoJde1SX3hzWWIhQSw",
    "url": "i.captcha.yandex.net/image?key=232E098Sq6UqARfoJde1SX3hzWWIhQSw"
}
```

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Google reCAPTCHA

See [Developer's Guide](https://developers.google.com/recaptcha/intro) for more details.

### ID

```
google-recaptcha
```

### Fields

#### g-recaptcha-response

## Google reCAPTCHA v1 (old)

See [Developer's Guide](https://developers.google.com/recaptcha/old/intro) for more details.

### ID

```
google-recaptcha-v1
```

### Fields

#### recaptcha_challenge_field

The challenge.

#### recaptcha_response_field

The user response.

## Codecha

See [codechaWidget.jst](https://github.com/ololoepepe/ololord.js/blob/master/views/codechaWidget.jst) and [codecha-script.js](https://github.com/ololoepepe/ololord.js/blob/master/public/js/codecha-script.js) for more details.

### ID

```
codecha
```

### Fields

#### codecha_challenge_field

The challenge.

#### codecha_response_field

The user response.

### Retrieving the challenge

#### Request

```
api/codechaChallenge.json
```

#### Result

The challenge string.

#### Result example

```
4fe088447eea40b4a5a6d9af98a4d657
```

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.