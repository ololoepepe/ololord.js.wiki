ololord.js uses the following 3rdparty JavaScript libraries:

* `promise-polyfill` Lightweight ES6 Promise polyfill for the browser and node. A+ Compliant. [Link](https://github.com/taylorhakes/promise-polyfill).
* `doT.js` The fastest + concise javascript template engine for Node.js and browsers. [Link](http://olado.github.io/doT/index.html).
* `merge` Used to merge multiple objects into one object. [Link](https://github.com/yeikos/js.merge).
* `uuid` RFC-compliant UUID lib. [Link](https://github.com/broofa/node-uuid).
* `Moment.js` A lib to parse, validate, manipulate, and display dates. [Link](http://momentjs.com/).
* `JSZip` A library for creating, reading and editing .zip files, with a lovely and simple API. [Link](https://stuk.github.io/jszip/). Plus the `jszip-utils` addon. [Link](https://github.com/Stuk/jszip-utils).
* `FileSaver` HTML5 saveAs() FileSaver implementation. [Link](https://github.com/eligrey/FileSaver.js/).
* `crypto-js` Collection of standard and secure cryptographic algorithms. The SHA-1 part only is used. [Link](https://github.com/Caligatio/jsSHA). **Note:** Only available on the board/thread/catalog/archive pages.
* `CodeMirror` Versatile text editor. The JavaScript and CSS markup is used only. [Link](https://codemirror.net/). **Note:** Only available if user JS/CSS highlighting is enabled (by default it is disabled).
* `React` Library for building user interfaces. Used for `Literally Canvas`. The version with addons is used. [Link](https://facebook.github.io/react/). **Note:** Only available if drawing is enabled (the default).
* `Literally Canvas` Extensible, open source, HTML5 drawing widget. [Link](http://literallycanvas.com/). **Note:** Only available if drawing is enabled (the default).
* `Underscore.js` A utility-belt library for JavaScript that provides support for the usual functional suspects without extending any core JavaScript objects. [Link](http://underscorejs.org/).
* `mobile-detect.js` Device detection. A loose port of Mobile-Detect to JavaScript. [Link](https://github.com/hgoebl/mobile-detect.js).
* `SockJS` A browser JavaScript library that provides a WebSocket-like object. [Link](https://github.com/sockjs/sockjs-client).
* `jQuery` v1.11.3. Plus the following plugins:
 + `isInViewport` An ultra-light jQuery plugin that tells you if an element is in the viewport but with a twist. [Link](https://github.com/zeusdeux/isInViewport).
 + `jQuery UI` A curated set of user interface interactions, effects, widgets, and themes built on top of the jQuery. [Link](https://jqueryui.com/).
 + `jQuery knob` Nice, downward compatible, touchable, jQuery dial. [Link](https://github.com/aterrien/jQuery-Knob). **Note:** Only available on the board/thread/catalog/archive pages.
 + `jQuery DateTimePicker` jQuery plugin select date and time. [Link](http://xdsoft.net/jqplugins/datetimepicker/). **Note:** Only available if a user is logged in as a moderator.
 + `jQuiteLight` jQuery smart search query highlight plugin. [Link](https://github.com/iamwebdesigner/jQuiteLight). **Note:** Only available on the `/search.html` page.
 + `jQueryFileTree` Configurable, AJAX file browser plugin for jQuery. [Link](https://github.com/jqueryfiletree/jqueryfiletree).

[Twitter](https://dev.twitter.com/web/embedded-tweets) and [Vkontakte](https://vk.com/dev/openapi) embedding API and scripts are also available on the board/thread/catalog/archive pages.

**Note:** jQuery uses a non-ES6 compliant version of promises. The `$.ajax()` method is wrapped in a promise, so it must be used with standard `.then()` and `.catch()` methods. You may use `$._ajax` if you want the default jQuery promises.