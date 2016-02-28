#### General information

All constants, variables, classes and functions of the ololord.js client script API is incapsulated inside the global `lord` object (declared as `var lord = lord || {};`). There are 3 files: `api.js`, `base.js`, and `board.js`. The latter is only available on the board/thread/catalog/archive pages, while the former two are available on every page. The `api.js` file contains variables, classes and constants, while the `base.js` contains some "real" code, which executes on the page load.

ololord.js uses the following 3rdparty JavaScript libraries:

* `promise-polyfill` Lightweight ES6 Promise polyfill for the browser and node. A+ Compliant. [Link](https://github.com/taylorhakes/promise-polyfill).
* `doT.js` The fastest + concise javascript template engine for Node.js and browsers. [Link](http://olado.github.io/doT/index.html).
* `megre` Used to merge multiple objects into one object. [Link](https://github.com/yeikos/js.merge).
* `uuid` RFC-compliant UUID lib. [Link](https://github.com/broofa/node-uuid).
* `Moment.js` A lib to parse, validate, manipulate, and display dates. [Link](http://momentjs.com/).
* `JSZip` A library for creating, reading and editing .zip files, with a lovely and simple API. [Link](https://stuk.github.io/jszip/). Plus the `jszip-utils` addon. [Link](https://github.com/Stuk/jszip-utils).
* `FileSaver` HTML5 saveAs() FileSaver implementation. [Link](https://github.com/eligrey/FileSaver.js/).
* `jQuery` v1.11.3. Plus the following plugins:
 + `isInViewport` An ultra-light jQuery plugin that tells you if an element is in the viewport but with a twist. [Link](https://github.com/zeusdeux/isInViewport).
 + `jQuery UI` A curated set of user interface interactions, effects, widgets, and themes built on top of the jQuery. [Link](https://jqueryui.com/).

ololord.js uses `jQuery`. It is available through the `$` global object. **Note:** jQuery uses 