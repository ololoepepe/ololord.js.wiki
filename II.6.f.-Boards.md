Place your custom board files into the `boards` directory. One file may export one or several boards.

# Simple examples

Example 1 (`mu.js`):

```
var Board = require("./board");

module.exports = new Board("mu", "Music");
```

Example 2 (`mu.js`):


```
var Board = require("./board");
var Tools = require("../helpers/tools");

module.exports = new Board("mov", Tools.translate("Movies"));
```

In the second example the board's title will be translatable. See: [[II.6.c. Postform rules and translations|II.6.c. Postform rules and translations]].

Example 3: (`multiple.js`):

```
var Board = require("./board");

module.exports = [
    new Board("mu", "Music"),
    new Board("mov", "Movies"),
    new Board("tv", "TV series")
];
```

All three files will be automatically loaded by ololord.js.

**Note:** You may also add `Board` settings with the `Board.prototype.defineSetting(name, defaultValue)` method.

# Board API

The following methods may be overwritten to achieve custom behavior:

## `Board.prototype.customBoardInfoFields()`

Must return a list of custom board information fields, which will be sent to clients through the [[III. REST API|III. REST API]].

Example:

```
board.customBoardInfoFields = function() {
    return ["maxLinkLength"];
};
```

## `Board.prototype.isCaptchaEngineSupported(engineName)`

This method is called when checking a captcha. `engineName` is normally a `string` captcha engine identifier.

**Note:** It is better to use configuration file to set captcha engines supported by the boards.

## `Board.prototype.isFileTypeSupported(fileType)`

This method is called when checking if a file with with the MIME-type `fileType` may be attached to a post on the board. 

**Note:** It is better to use configuration file to set file types supported by the boards.

## `Board.prototype.postExtraData(req, fields, files, [oldPost])`

This method is called when a new post is added, or when an existing post is edited. It is used to get extra data from custom fields.

* `req` The Express reuqest object.
* `fields` Post form fields (`Object`).
* `files` Post form files (`Object`). Specified when creating a new post only.
* `oldPost` An object representing a post. Specified when editing an existing post only.

Example:

```
board.postExtraData = function(req, fields) {
    if (fields.thread)
        return Promise.resolve(null);
    var link = fields.link;
    var result = testLink(link);
    if (result)
        return Promise.reject(result);
    if (link.substr(0, 4) != "http")
        link = "http://" + link;
    return Promise.resolve(link);
};
```



Take a look at the ```boards/board.js``` and ```captchas/captcha.js``` files for information about boards and captcha engines interfaces.