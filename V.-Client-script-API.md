#### Contents

* [[General information|V. Client script API#general-information]]
* [[3rdparty libraries|V. Client script API#3rdparty-libraries]]
* [[Constants|V. Client script API#constants]]
* [[Variables|V. Client script API#variables]]
* [[Classes|V. Client script API#classes]]
* [[Functions|V. Client script API#functions]]

#### General information

All constants, variables, classes and functions of the ololord.js client script API is incapsulated inside the global `lord` object (declared as `var lord = lord || {};`). There are 3 files: `api.js`, `base.js`, and `board.js`. The latter is only available on the board/thread/catalog/archive pages, while the former two are available on every page. The `api.js` file contains variables, classes and constants, while the `base.js` contains some "real" code, which executes on the page load.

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
* `lord.SettingsStoredInCookies` An array of setting names that are stored in cookies. Used internally. Value: `["deviceType"]`.
* `lord.keyboardMap` An array of keyboard key names. Indexes correspond to `KeyboardEvent`'s key codes.
* `lord.WindowID` Unique identifier of a browser window. A value generated with `uuid.v4()` call.
* `lord.DefaultSpells` Default [spells](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools) (post hiding/modification script) code. Value: `"#wipe(samelines,samewords,longwords,symbols,capslock,numbers,whitespace)"`.
* `lord.DefaultHotkeys` An object containing direct (`dir`) and reverse (`rev`) object-maps of hotkeys. Maps are populated with the `lord._defineHotkey` function.
* `lord.MovablePlayerBorderWidth` The width of a movable player. Value: `5`. **Note:** Only available on board/thread/catalog/archive pages.
* `lord.BaseScaleFactor` The default scale factor. Value: `10 * 1000 * 1000 * 1000`. This base factor is used to overcome floating point calculation precision. **Note:** Only available on board/thread/catalog/archive pages.

#### Variables

#### Classes

#### Functions