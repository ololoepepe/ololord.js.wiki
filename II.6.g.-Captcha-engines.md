Place your custom captcha engine files into the `captchas` directory. One file may export one or several captcha engines. Like so:

```
module.exports = engine;
```

or:

```
module.exports = [
    engine1,
    engine2,
    //...
];
```

Both files will be automatically loaded by ololord.js.

**Note:** You may also add `Captcha` settings with the `Captcha.defineSetting(name, defaultValue)` method.

# Captcha API

#### `Captcha.apiRoutes()`

Must return a list of objects representing Express routes. Each object must have the following fields:

* `method` HTTP method (`GET`, `POST`, etc.). Normally `GET`.
* `path` Route path relative to `/api` path.
* `handler` Handler function (the `req` and `res` arguments will be passed to it).

#### `Captcha.actionRoutes()`

Must return a list of objects representing Express routes. Each object must have the following fields:

* `method` HTTP method (`GET`, `POST`, etc.). Normally `POST`.
* `path` Route path relative to `/action` path.
* `handler` Handler function (the `req` and `res` arguments will be passed to it).