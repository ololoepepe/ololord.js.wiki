# Request list

* [[Static data|Server API#static data]]
 + [[Get base site description|Server API#get base site description]]
 + [[Get all boards description|Server API#get all boards description]]
 + [[Get specific board description|Server API#get specific board description]]
 + [[Get UI translations|Server API#get ui translations]]
 + [[Get list of template partials|Server API#get list of template partials]]
* [[Pages and threads|Server API#pages and threads]]
 + [[Get JSON representation of a page|Server API#get json representation of a page]]
 + [[Get JSON representation of a thread|Server API#get json representation of a thread]]
 + [[Get JSON representation of a board catalog|Server API#get json representation of a board catalog]]

# Shortcuts

* ```<bn>``` — board name
* ```<pn>``` — post number
* ```<tn>``` — thread number
* ```<fn>``` — file name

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
                "title": "Google reCAPTCHA"
            },
            ...
        ],
        "bumpLimit": 500,
        "postLimit": 1000
    }
}
```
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

**Note:** see [[POST|POST]] for ```{post}``` object example, and [[Get specific board description|Server API#get specific board description]] for ```{board}``` object example.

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