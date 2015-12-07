**You should specify hashpass cookie (hex representation of a SHA-1 hash) for the server to be able to identify you as a registered user/moder/admin.** Example: ```hashpass=fddebfd492adb4d664b6631ca8c61070c8aaf720```.

Mode (normal or ascetic) is specified using the ```mode``` cookie. Example: ```mode=ascetic```.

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
 + [[Get last posts in a specific thread|Server API#get last posts in a specific thread]] **deprecated**
 + [[Get last posts in multiple threads|Server API#get last posts in multiple threads]] **deprecated**
 + [[Get last post number on a specific board|Server API#get last post number on a specific board]]
 + [[Get last post numbers on multiple boards|Server API#get last post numbers on multiple boards]]
 + [[Get last post number in a specific thread|Server API#get last post number in a specific thread]]
 + [[Get last post numbers in multiple threads|Server API#get last post numbers in multiple threads]]
 + [[Get captcha quota|Server API#get captcha quota]]
 + [[Get ban information for a specific user|Server API#get ban information for a specific user]]
 + [[Get private chat messages|Server API#get private chat mesages]]
 + [[Get headers for URL|Server API#get headers for url]]
* [[Pages and threads|Server API#pages and threads]]
 + [[Get JSON representation of a page|Server API#get json representation of a page]]
 + [[Get JSON representation of a thread|Server API#get json representation of a thread]]
 + [[Get JSON representation of a board catalog|Server API#get json representation of a board catalog]]
* [[POST requests|Server API#post requests]]
 + [[Create thread|Server API#create thread]]
 + [[Create post|Server API#create post]]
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
 + [[Send private chat message|Server API#send private chat message]]
 + [[Delete private chat messages|Server API#delete private chat messages]]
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
        "youtubeApiKey": "key"
    },
    "user": {
        "ip": "your ip",
        "level": "ADMIN",
        "loggedIn": true
    },
    "modes": [
        {
            "name": "normal",
            "title": "Нормальный"
        },
        {
            "name": "ascetic",
            "title": "Аскетичный"
        }
    ],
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
                "publicKey": "key"
            },
            ...
        ],
        "bumpLimit": 500,
        "postLimit": 1000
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
        "draft": false,
        "rawHtml": false,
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
    "ownIp": false,
    "ownHashpass": false,
    "opIp": true
}
```

**Note:** see [[Get specific file information|Server API#get specific file information]] for ```{fileInfo}``` object example.

### Error

On any error (invalid board name or post number), null is returned. On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get list of posts

### Request

```
/api/posts.json?posts=<bn1>:<pn1>[&posts=<bn2>:<pn2>[...]]
```

### Result

Array of objects representing the posts.

### Result example

```
[
    {post},
    ...
]
```

**Note:** see [[Get specific post|Server API#get specific post]] for ```{post}``` object example.

### Error

If a post does not exist, it is represented as ```null``` in the array. On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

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
/api/fileInfos.json?fileName=<fn>
```

or

```
/api/fileInfos.json?fileHash=<hash>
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

## Get multiple files information

Get information about a list of files specified by file names or file hashes.

### Request

```
/api/fileInfos.json?fileNames=<fn1>[&fileNames=<fn2>[...]]
```

or

```
/api/fileInfos.json?fileHashes=<hash1>[&fileHashes=<hash2>[...]]
```

or

```
/api/fileInfos.json?fileNames=<fn1>[&fileHashes=<hash1>[...]]
```

### Result

Array of objects containing information about each of the specified files.

### Result example

```
[
    {fileInfo},
    {...}
]
```

**Note:** see [[Get specific file information|Server API#get specific file information]] for ```{fileInfo}``` object example.

### Error

If a file does not exist, it is represented as ```null``` in the array. On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last posts in a specific thread

### Request

```
/api/lastPosts.json?boardName=<bn>&threadNumber=<tn>[&lastPostNumber=<pn>]
```

### Result

Last posts in the thread, begginning from the post next to the post with number ```<pn>```. If ```<pn>``` is not specified, returns all posts in the thread.

### Result example

```
[
    {post},
    ...
]
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last posts in multiple threads

```
/api/lastPosts.json?threads=<bn1>:<tn1>[:<pn1>][&threads=<bn2>:<tn2>[:<pn2>][...]]
```

### Result

Array of last posts in each of the specified threads, begginning from the post next to the post with number ```<pn>```. If ```<pn>``` is not specified, returns all posts in the thread.

### Result example

```
[
    [
        {post},
        ...
    ],
    ...
]
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post number on a specific board

### Request

```
/api/lastPostNumbers.json?boardName=<bn>
```

### Result

Last post number on the specified board.

### Result example

```
1573
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get last post numbers on multiple boards

### Request

```
/api/lastPostNumber.json?boardNames=<bn1>[&boardNames=<bn2>[...]]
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

## Get captcha quota

### Request

```
/api/captchaQuota.json?boardName=<bn>
```

### Result

Captcha quota (number of posts a user may submit without solving a captcha) for the current user.

## Result example

```
3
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

## Get ban information for multiple users

### Request

```
/api/bannedUsers.json?users=<ip1>[&users=<ip2>[...]]
```

### Result

Information about each of the banned users with the specified IPs.

### Result example

```
[
    {ban},
    ...
]
```

**Note:** see [[Get ban information for a specific user|Server API#get ban information for a specific user]] for ```{ban}``` object example.

### Error

If no banned user with the specified IP is found, it is represented as ```null``` in the array.

On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get Coub video metadata

### Request

```
/api/coubVideoInfo.json?videoId=<id>
```

### Result

Video meta-information.

### Result example

```
{
    "type": "video",
    "version": "1.0",
    "width": "640",
    "height": "265",
    "title": "title",
    "url": "https://coub.com/view/view",
    "thumbnail_url": "url",
    "thumbnail_width": "640",
    "thumbnail_height": "265",
    "author_name": "name",
    "channel_url":"url",
    "provider_name": "Coub",
    "provider_url": "https://coub.com/",
    "html": "html"}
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
    "lastPostNumber": 60,
    "title": "/int/ernational",
    "includeBoardScripts": true,
    "board": {board},
    "extraScripts": [],
    "postformRules": [
        "Some rule.",
        "another rule",
        ...
    ],
    "user": {
        "captchaQuota": 3
    },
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
    "lastPostNumber": 60,
    "title": "/int/ernational",
    "includeBoardScripts": true,
    "includeThreadScripts": true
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
    "board": {board},
    "sortMode": "date"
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

#### raw

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true```, the post text will be treated as raw HTML. Ignored for users with access level lower than ```ADMIN```.

#### signAsOp

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true```, the ```[OP]``` sign will be added to the first thread post.

#### tripcode

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true``` and the ```hashpass``` cookie is not empty, the tripcode will be added to the post.

#### draft

Value: ```true```|```false```. Optional. Defaults to ```false```. If ```true``` and hashpass is not empty, the thread will be marked as a draft. Drafts may be edited until the ```draft``` mark is removed. Drafts ar only vidible to it's author and users with access level ```MODER`` or higher.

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

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields) in normal mode, or redirects to the thread page in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Create post

### Request

```
/action/createPost
```

See [[Create thread|Server API#create thread]] for details. The only difference is that a ```threadNumber``` field must be present, specifying the thread to add post to, and it is not required to attach a file. ```signAsOp``` mark will only be added to the post if the client IP is equal to the IP of the user who created the thread (OP).

### Effect

Creates a new post in the specified thread on the specified board.

### Result

Returns an object with short post description (```boardName``` and ```postNumber``` fields) in normal mode, or redirects to the thread page with a page hash set to the created post number in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Edit post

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

Returns an object with short post description (```boardName``` and ```postNumber``` fields) in normal mode, or redirects to the thread page with a page hash set to the created post number in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields) in normal mode, or redirects to the thread page with a page hash set to the post number in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields) in normal mode, or redirects to the thread page with a page hash set to the post number in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields) in normal mode, or redirects to the thread page in ascetic mode (if entire thread is deleted, redirects to the board).

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields) in normal mode, or redirects to the thread page with a page hash set to corresponding post number in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields) in normal mode, or redirects to the thread page in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Time (in ```DD.MM.YYYY:HH``` format) when the ban expires. Optional

#### banReason_\<bn\>

Ban reason. Any string. Optional.

#### banPostNumber_\<bn\>

Number of a post on the corresponding board, for which the user is to be banned. Optional.

### Effect

Sets the specified user's ban levels for each of the available boards. If ban level for a board is not specified, the user is considered not banned on that board.

### Result

Returns an empty object in normal mode, or redirects to the ```manage.html``` page or ```banUser.html``` page with corresponding query in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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

Returns an empty object in normal mode, or redirects to the board page (or home page) in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Set thread fixed

**Note:** a user must have access level ```MODER``` or higher to move a thread.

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

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields) in normal mode, or redirects to the thread page in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Set thread closed

**Note:** a user must have access level ```MODER``` or higher to move a thread.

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

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields) in normal mode, or redirects to the thread page in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Change settings

### Request

```
/action/changeSettings
```

### Fields

#### mode

Value: ```normal```|```ascetic```.

#### style

Value: ```photon```|```neutron```|```futaba```|```burichan```.

#### shrinkPosts

Value: ```true```|```false```.

#### codeStyle

See [css/3rdparty/highlight.js](https://github.com/ololoepepe/ololord.js/tree/master/public/css/3rdparty/highlight.js) for details (file name without suffix corresponds to the field's value).

#### stickyToolbar

Value: ```true```|```false```.

#### time

Value: ```server```|```local```.

#### timeZoneOffset

Value: from ```-720``` to ```840```.

#### captchaEngine

Value: any captcha engine ID. See [[Captcha engines|Server API#captcha engines]] for a list of supported captcha engine IDs.

#### maxAllowedRating

Value: ```SFW```|```R-15```|```R-18```|```R-18G```

#### draftsByDefault

Value: ```true```|```false```.

#### hidePostformRules

Value: ```true```|```false```.

#### minimalisticPostform

Value: ```true```|```false```.

#### board_\<bn\>

Value: ```true```|```false```. If ```true```, the corresponding board will be excluded from the board link list.

### Effect

Sets cookies according to the fields' values.

### Result

Returns an empty object in normal mode, or redirects to the settings page (```/settings.html```) in ascetic mode.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

## Log in

### Request

```
/action/login
```

### Fields

#### hashpass

Password or hash. Optional. Defaults to an empty string.

### Effect

Sets ```hashpass``` cookie.

### Result

Redirects to the source page.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

##Log out

### Request

```
/action/logout
```

### Effect

Deletes ```hashpass``` cookie.

### Result

Redirects to the source page.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

##Redirect

### Request

```
/action/redirect
```

### Fields

#### url

The URL to redirect to. Optional. Defaults to the site home page.

### Result

Redirects to the page specified.

### Error

On any error returns an error object or an error page (ascetic mode). See [[Error object|Server API#error object]] for details.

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