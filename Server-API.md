# Shortcuts

* ```<bn>``` — board name
* ```<pn>``` — post number
* ```<tn>``` — thread number
* ```<fn>``` — file name

# Pages and threads

## Get JSON representation of a page

### Request

```
/<bn>/<page>.json
```

**Note:** page numbers begin from 0.

### Result

JSON representation of a page.

### Example result

```
{
    "threads": [
        {
            "opPost": {post},
            "lastPosts": [
                {post},
                ...
            ],
            "postCount": 5,
            "bumpLimit": 500,
            "postLimit": 1000,
            "bumpLimitReached": false,
            "postLimitReached": false,
            "closed": false,
            "fixed": false,
            "postingEnabled": true,
            "omittedPosts": 1
        },
        {...}
    ],
    "pageCount": 1,
    "lastPostNumber": 60,
    "title": "/int/ernational",
    "includeBoardScripts": true,
    "board": {board},
    "extraScripts": [],
    "postformRules": [
        "Для создания треда необходимо прикрепить файл. Текст не обязателен, но желателен.",
        "Для ответа в тред достаточно либо прикрепить файл, либо ввести текст.",
        "Соблюдайте общие правила и правила доски. Разметка описана здесь.",
    ],
    "user": {
        "captchaQuota": 0
    },
}
```

**Note:** see [[POST|POST]] for ```{post}``` object example, and [[board|board]] for ```{board}``` object example.