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