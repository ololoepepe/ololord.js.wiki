#### Contents

* [[General information|V. Client script API#general-information]]
* [[3rdparty libraries|V. Client script API#3rdparty-libraries]]
* [[Constants|V. Client script API#constants]]
* [[Variables|V. Client script API#variables]]
 + [[Variables available on every page|V. Client script API#variables-available-on-every-page]]
 + [[Variables available on the board/thread/catalog/archive pages only|V. Client script API#variables-available-on-the-boardthreadcatalogarchive-pages-only]]
* [[Classes|V. Client script API#classes]]
 + [[lord.PopupMessage|V. Client script API#lordpopupmessage]]
 + [[lord.OverlayProgressBar|V. Client script API#lordoverlayprogressbar]]
 + [[lord.MovablePlayer|V. Client script API#lordmovableplayer]]
* [[Functions|V. Client script API#functions]]

#### General information

All constants, variables, classes and functions of the ololord.js client script API is incapsulated inside the global `lord` object (declared as `var lord = lord || {};`). There are 3 files: `api.js`, `base.js`, and `board.js`. The latter is only available on the board/thread/catalog/archive pages, while the former two are available on every page. The `api.js` file contains variables, classes and constants, while the `base.js` contains some "real" code, which executes on the page load.

**Note:** Constants, variables, classes and functions, that are used internally, are not described here.

#### 3rdparty libraries

ololord.js uses the following 3rdparty JavaScript libraries:

* `promise-polyfill` Lightweight ES6 Promise polyfill for the browser and node. A+ Compliant. [Link](https://github.com/taylorhakes/promise-polyfill).
* `doT.js` The fastest + concise javascript template engine for Node.js and browsers. [Link](http://olado.github.io/doT/index.html).
* `megre` Used to merge multiple objects into one object. [Link](https://github.com/yeikos/js.merge).
* `uuid` RFC-compliant UUID lib. [Link](https://github.com/broofa/node-uuid).
* `Moment.js` A lib to parse, validate, manipulate, and display dates. [Link](http://momentjs.com/).
* `JSZip` A library for creating, reading and editing .zip files, with a lovely and simple API. [Link](https://stuk.github.io/jszip/). Plus the `jszip-utils` addon. [Link](https://github.com/Stuk/jszip-utils).
* `FileSaver` HTML5 saveAs() FileSaver implementation. [Link](https://github.com/eligrey/FileSaver.js/).
* `crypto-js` Collection of standard and secure cryptographic algorithms. The SHA-1 part only is used. [Link](https://github.com/Caligatio/jsSHA). **Note:** Only available on the board/thread/catalog/archive pages.
* `CodeMirror` Versatile text editor. The JavaScript and CSS markup is used only. [Link](https://codemirror.net/). **Note:** Only available if user JS/CSS highlighting is enabled (by default it is disabled).
* `React` Library for building user interfaces. Used for `Literally Canvas`. The version with addons is used. [Link](https://facebook.github.io/react/). **Note:** Only available if drawing is enabled (the default).
* `Literally Canvas` Extensible, open source, HTML5 drawing widget. [Link](http://literallycanvas.com/). **Note:** Only available if drawing is enabled (the default).
* `jQuery` v1.11.3. Plus the following plugins:
 + `isInViewport` An ultra-light jQuery plugin that tells you if an element is in the viewport but with a twist. [Link](https://github.com/zeusdeux/isInViewport).
 + `jQuery UI` A curated set of user interface interactions, effects, widgets, and themes built on top of the jQuery. [Link](https://jqueryui.com/).
 + `jQuery knob` Nice, downward compatible, touchable, jQuery dial. [Link](https://github.com/aterrien/jQuery-Knob). **Note:** Only available on the board/thread/catalog/archive pages.
 + `jQuery DateTimePicker` jQuery plugin select date and time. [Link](http://xdsoft.net/jqplugins/datetimepicker/). **Note:** Only available if a user is logged in as a moderator.
 + `jQuiteLight` jQuery smart search query highlight plugin. [Link](https://github.com/iamwebdesigner/jQuiteLight). **Note:** Only available on the `/search.html` page.

[Twitter](https://dev.twitter.com/web/embedded-tweets) and [Vkontakte](https://vk.com/dev/openapi) embedding API and scripts are also available on the board/thread/catalog/archive pages.

**Note:** jQuery uses a non-ES6 compliant version of promises. The `$.ajax()` method is wrapped in a promise, so it must be used with standard `.then()` and `.catch()` methods. You may use `$._ajax` if you want the default jQuery promises.

#### Constants

* `lord.Second` 1000 milliseconds. Value: `1000`.
* `lord.Minute` 60000 milliseconds. Value: `60 * lord.Second`.
* `lord.Hour` 3600000 milliseconds. Value: `60 * lord.Minute`.
* `lord.Day` 86400000 milliseconds. Value: `24 * lord.Hour`.
* `lord.Year` 31536000000 milliseconds. Value: `365 * lord.Day`.
* `lord.Billion` It is actually 2 billion. Used for setting "never" expiring cookies. Value: `2 * 1000 * 1000 * 1000`.
* `lord.keyboardMap` An array of keyboard key names. Indexes correspond to `KeyboardEvent`'s key codes.
* `lord.WindowID` Unique identifier of a browser window. A value generated with `uuid.v4()` call.
* `lord.DefaultSpells` Default [spells](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools) (post hiding/modification script) code. Value: `"#wipe(samelines,samewords,longwords,symbols,capslock,numbers,whitespace)"`.
* `lord.DefaultHotkeys` An object containing direct (`dir`) and reverse (`rev`) object-maps of hotkeys. Maps are populated with the `lord._defineHotkey` function.
* `lord.MovablePlayerBorderWidth` The width of a movable player. Value: `5`. **Note:** Only available on board/thread/catalog/archive pages.
* `lord.BaseScaleFactor` The default scale factor. Value: `10 * 1000 * 1000 * 1000`. This base factor is used to overcome floating point calculation precision. **Note:** Only available on board/thread/catalog/archive pages.

#### Variables

##### Variables available on every page

* `lord.popups` An array of `lord.PopupMessage` objects. Default: `[]` (an empty array).
* `lord.models` An object-map of models used by doT.js. Populated at the page load. Default: `{}` (an empty object).
* `lord.partials` An object-map of partials used by doT.js. Populated at the page load. Default: `{}` (an empty object).
* `lord.templates` An object-map of templates used by doT.js. Populated at the page load. Default: `{}` (an empty object).
* `lord.chatDialog` Holds a link to the private chat dialog if it is opened, otherwise is `null`. Default: `null`.
* `lord.lastChatCheckDate` An ISO Date object representation of last private chat check date. Default: `lord.getLocalObject("lastChatCheckDate", null)`.
* `lord.notificationQueue` An array of notifications to be shown. Default: `[]` (an empty array).
* `lord.pageProcessors` An array of functions called after the page is loaded. Default: `[lord.processFomattedDate]`. May be populated from the user script to add custom page processing.
* `lord.postProcessors` An array of functions called after the page is loaded. Default: `[lord.processFomattedDate, function() { /*an anonymous function*/ }]`. May be populated from the user script to add custom posts processing.
* `lord.currentTracks` An object-map of audio tracks added to the built-in player. Default: `{}` (an empty object). Populated on the page load.
* `lord.lastWindowSize` An object-map containing the last window width and height. Default: `{ width: $(window).width(), height: $(window).height() }`. Updated every time the window is resized.

##### Variables available on the board/thread/catalog/archive pages only

* `lord.postPreviews` An object-map of cached post previews. Default: `{}` (an empty object).
* `lord.lastPostPreview` The last opened post preview, or `null` if no preview is currently visible. Default: `null`.
* `lord.lastPostPreviewTimer` A timer used to hide the last post preview if the mouse leaves it. Default: `null`.
* `lord.postPreviewMask` An overlay mask added to the page when showing post previews on mobile devices. Default: `null`.
* `lord.movablePlayers` An object-map of cached movable players. Default: `{}` (an empty object).
* `lord.currentMovablePlayer` Currently visible movable player. Default: `null`.
* `lord.lastPostFormPosition` The last post form position. Default: `""` (an empty `string`). Possible values:
 + `"Top"` The post form was at the top of the page.
 + `"Bottom"` The post form was at the bottom of the page.
 + `""` The post form was hidden or shown near a post (quick reply mode).
* `lord.files` An array of file infos to navigate through. Default: `null`. Populated at the page load, and every time a post is added/edited/deleted.
* `lord.filesMap` The same as `lord.files`, but an object-map (file href's are keys). Default: `null`.
* `lord.spells` A list of parsed [spells](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools) (post hiding/modification script). Default: `null`.
* `lord.worker` A Web worker, created every time a page is loaded using the code: `new Worker("/js/worker.js")`.
* `lord.customPostFormField` An array-map of custom post form field generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/echo.js` for an example.
* `lord.customPostFormOption` An array-map of custom post form option generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/echo.js` for an example (none of the ololord.js boards uses this variable, but is it almost the same as `lord.customPostFormField`).
* `lord.customEditPostDialogPart` An array-map of custom edit dialog field generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/rpg.js` for an example.
* `lord.customPostHeaderPart` An array-map of custom post header part generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/soc.js` for an example.
* `lord.customPostBodyPart` An array-map of custom post body part generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/rpg.js` for an example.
* `lord.customPostMenuAction` An array-map of custom post menu action generation functions. May be populated manually. Default: `{}` (an empty object). See `public/js/rpg.js` for an example (none of the ololord.js boards uses this variable, but is it almost the same as `lord.customPostBodyPart`).

#### Classes

##### `lord.PopupMessage`

Represents a popup message.

![Popup message](img/popup-message-no-new-posts.png)

* `lord.PopupMessage(text[, options])` Constructor. `text` is either some text, raw HTML, or a DOM node, depending on the `options.type` value (by default it is treated as text). Possible options:
 + `timeout` Timeout (in milliseconds) after which the popup will be hidden. Default: `5000` (5 seconds).
 + `type` Type of the `text` parameter. Possible values: `html`, `node`, `critical`, `warning`, or any other string. If the type is `critical` or `warning`, the `text` parameter is treated as text, but additional CSS class names are added to the popup.
 + `classNames` A `string` containing additional CSS class names to be set for the popup. Does not override the default class names.
* `show()` Shows the popup in the top right corner (CSS `position` is `static`). The hide timer is started.
* `hide()` Hides the popup even if the hide timer has not fired yet.
* `resetTimeout(timeout)` Resets the timeout (the hide timer is restarted).
* `resetText(text[, options])` Resets the popup content. The hide timer is not affected.

It is recommended to use the `lord.showPopup(text[, options])` function to show popups. This method creates the popup, calls it's `show()` method and returns the object.

Example:

```
var popup = lord.showPopup("<font color='red'>ALARMA!!!</font>", { type: "html", timeout: 10 * lord.Second });
setTimeout(function() {
    popup.resetText("<font color='green'>False alert.</font>", { type: "html" });
}, 5 * lord.Second);
```

##### `lord.OverlayProgressBar`

**Warning:** The API of this class has to be changed, because it is very "dirty". Planned for ololord.js v1.1.0.

##### `lord.MovablePlayer`

Represents a movable overlay player. The player may show both static images (.jpg, .png, etc.) and audio/video content (using HTML `audio` and `video` elements).

![Movable player: image](img/movable-player-image.png)
![Movable player: audio](img/movable-player-audio.png)

* `lord.MovablePlayer(fileInfo[, options])` Constructor. `fileInfo` must be an object, containing the following fields:
    + `href` The URL of the content to be shown.
    + `mimeTpe` MIME-type of the content (`image/*`, `audio/*` and `video/*` are supported).
    + `width` Width of the content. A `number`.
    + `height` Height of the content. A `number`.

    Possible options:
    + `imageZoomSensitivity` Zoom sensitivity (in percents). The value must be between `1` and `100`. The default is `25`.
    + `minimumContentWidth` Minimum allowed content width (to prevent downscaling too much).
    + `minimumContentHeight` Minimum allowed content height (to prevent downscaling too much).
    + `loop` If casts to `boolean` `true`, and the content is either audio or video, it will be played in a loop.
    + `play` If casts to a `number` greater than `0`, and the content is either audio or video, it will be played immediately after the `play` milliseconds have passed.
* `on(eventType, handler)` Installs an event handler `handler` for vents of type `eventType`. A `handler` is passed an object containing the following fields:
    + `type` The event type. Matches the `eventType` the handler was installed for.
    + `action` The function that will be called if the event is not cancelled.
    + `cancel` The function that may be used inside the `handler` to cancel the event.

    The available event types are:
    + `requestClose` The event that is triggered if a user clicks on the player content (not on it's controls). The event's `action` is `this.hide()`.
* `show` Appends the player to the page's DOM, making it visbile.
* `hide` Removes the player from the page's DOM. If the content is either an audio or a video, it is paused.
* `reset` Resets the size of the player and, if the content is either an audio or a video, it's `currentTime`. Implicitly called once the object is constructed.
* `showScalePopup` Shows the popup, containing the player's size and scale (in percents) in the top right corner of the page for 1 second.

#### Functions

* `lord.isAudioType(mimeType)` Returns true if `mimeType` is one of MIME-types for an audio (starts with `audio/`). Otherwise returns false.
* `lord.isAudioType(mimeType)` Returns true if `mimeType` is one of MIME-types for an image (starts with `image/`). Otherwise returns false.
* `lord.isVideoType(mimeType)` Returns true if `mimeType` is one of MIME-types for a video (starts with `video/`). Otherwise returns false.
* `lord.getCookie(name[, defValue])` Returns a cookie with the name `name`. If the cookie with this name does not exists, returns `defValue` (if specified), or `undefined`. The cookie is returned as a `string` (as it is stored by the browser).
* `lord.setCookie(name, value, options)` Stored a cookie with name `name` and value `value` as a `string`. If `options` contains the `expires` property, the property is converted from a `Date` object to a string. See [this article](http://www.w3schools.com/js/js_cookies.asp) for details.
* `lord.deleteCookie(name)` Deletes a cookie with the name `name`.
* `lord.getLocalObject(key[, defValue])` Returns the value stored in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under the key `key`. If there is no such value, `defValue` is returned, if specified, otherwise `undefined` is returned. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.parse()` is applied to the value before it is returned.
* `lord.setLocalObject(key, value)` Stores `value` in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.stringify()` is applied to the value before it is stored.
* `lord.removeLocalObject(key)` Removes the value stored in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually.
* `lord.getSessionObject(key[, defValue])` Returns the value stored in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under the key `key`. If there is no such value, `defValue` is returned, if specified, otherwise `undefined` is returned. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.parse()` is applied to the value before it is returned.
* `lord.setSessionObject(key, value)` Stores `value` in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.stringify()` is applied to the value before it is stored.
* `lord.removeSessionObject(key)` Removes the value stored in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually.
* `lord.in(arr, val[, strict])` Returns `true` if the array `arr` contains the value `val`. Otherwise returns false. If `strict` casts to `boolean` `true`, the comparison is strict (`===`), otherwise it is not strict (`==`).
* `lord.arr(obj)` Creates an array from the array-like object `obj`. Returns the array. `obj` properties must be numeric, and it must have the `length` property.
* `lord.hasOwnProperties(obj)` Returns `true` if the object `obj` has at least one own property (`Object.prototype.hasOwnProperties()` method is used to perform the chech). Otherwise returns `false`.
* `lord.forIn(obj, f)` Applies the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one.
* `lord.mapIn(obj, f)` Creates an array from the object `obj` by applying the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one. The array is populated by the results of the function applications. Returns the array.
* `lord.filterIn(obj, f)` Creates a new object from the object `obj` by applying the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one. The new object is populated by those key-value pairs only, for which the function `f` returns a value which casts to `boolean` `true`. Returns the new object. **Warning:** Pay attention to that this function creates **an object**, unlike other functions from this group.
* `lord.toArray(obj)`  Creates an array from the valuye of the object `obj`. Returns the array.
* ``
* ``
* ``