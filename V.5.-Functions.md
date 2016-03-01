**Note:** Functions that are used internally are not described here.

##### `lord.isAudioType(mimeType)`

Returns true if `mimeType` is one of MIME-types for an audio (starts with `audio/`). Otherwise returns false.

##### `lord.isAudioType(mimeType)`

Returns true if `mimeType` is one of MIME-types for an image (starts with `image/`). Otherwise returns false.

##### `lord.isVideoType(mimeType)`

Returns true if `mimeType` is one of MIME-types for a video (starts with `video/`). Otherwise returns false.

##### `lord.getCookie(name[, defValue])`

Returns a cookie with the name `name`. If the cookie with this name does not exists, returns `defValue` (if specified), or `undefined`. The cookie is returned as a `string` (as it is stored by the browser).

##### `lord.setCookie(name, value, options)`

Stored a cookie with name `name` and value `value` as a `string`. If `options` contains the `expires` property, the property is converted from a `Date` object to a string. See [this article](http://www.w3schools.com/js/js_cookies.asp) for details.

##### `lord.deleteCookie(name)`

Deletes a cookie with the name `name`.

##### `lord.getLocalObject(key[, defValue])`

Returns the value stored in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under the key `key`. If there is no such value, `defValue` is returned, if specified, otherwise `undefined` is returned. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.parse()` is applied to the value before it is returned.

##### `lord.setLocalObject(key, value)`

Stores `value` in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.stringify()` is applied to the value before it is stored.

##### `lord.removeLocalObject(key)`

Removes the value stored in [localStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually.

##### `lord.getSessionObject(key[, defValue])`

Returns the value stored in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under the key `key`. If there is no such value, `defValue` is returned, if specified, otherwise `undefined` is returned. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.parse()` is applied to the value before it is returned.

##### `lord.setSessionObject(key, value)`

Stores `value` in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually. **Note:** `JSON.stringify()` is applied to the value before it is stored.

##### `lord.removeSessionObject(key)`

Removes the value stored in [sessionStorage](http://www.w3schools.com/html/html5_webstorage.asp) under key `key`. Returns `true` on success, otherwise returns `false`. All errors thrown are catched, you do not need to catch them manually.

##### `lord.in(arr, val[, strict])`

Returns `true` if the array `arr` contains the value `val`. Otherwise returns false. If `strict` casts to `boolean` `true`, the comparison is strict (`===`), otherwise it is not strict (`==`).

##### `lord.arr(obj)`

Creates an array from the array-like object `obj`. Returns the array. `obj` properties must be numeric, and it must have the `length` property.

##### `lord.hasOwnProperties(obj)`

Returns `true` if the object `obj` has at least one own property (`Object.prototype.hasOwnProperties()` method is used to perform the chech). Otherwise returns `false`.

##### `lord.forIn(obj, f)`

Applies the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one.

##### `lord.mapIn(obj, f)`

Creates an array from the object `obj` by applying the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one. The array is populated by the results of the function applications. Returns the array.

##### `lord.filterIn(obj, f)`

Creates a new object from the object `obj` by applying the function `f` to each key-value pair of the object `obj`, the value being the first argument, and the key being the second one. The new object is populated by those key-value pairs only, for which the function `f` returns a value which casts to `boolean` `true`. Returns the new object. **Warning:** Pay attention to that this function creates **an object**, unlike other functions from this group.

##### `lord.toArray(obj)`

Creates an array from the valuye of the object `obj`. Returns the array.

##### `lord.removeChildren(el)`

Removes all child nodes from the node `el`.

##### `lord.removeSelf(el)`

Removes the node `el` from it's parent node.

##### `lord.wrap(el, wrapper)`

Wraps the node `el` with the node `wrapper`.

Example:

```
<!--HTML before-->

<div class="parent">
    <span id="theSpan">som text</span>
</div>
```

```
/*JS*/

var font = lord.node("font");
font.color = "red";

lord.wrap(lord.id("theSpan"), font);
```

```
<!--HTML after-->

<div class="parent">
    <font color="red">
        <span id="theSpan">som text</span>
    </font>
</div>
```
##### `lord.last(arr)`

A shortcut for `arr.slice(-1)[0]`.

**Note:** Do not use this function. It is very likely to be removed in the future releases (if not yet).

##### `lord.gently(obj, f, options)`

Applies the function `f` to every value of object/array `obj`. If `obj` is an array, the index of an element is passed to `f` as the second argument. Otherwise, the corresponding key is passed.

The application is done by portions with some timeout to prevent UI blocking.

Possible options:

* `delay` The delay between data portions processing. Default: `undefined` (no delay).
* `n` Count of elements to be processed at one time. Default: `1`.
* `promise` If casts to `boolean` `true`, it is assumed that `f` returns a promise, so `.then()` will be called on it's result every time. Default: `false`.

Returns a promise that resolves when all processing is finished.

##### `lord.regexp(s)`

Parses a string representation of a `RegExp`. Returs the resulting `RegExp`.

Example:

```
var rxParsed = lord.regexp("/^(test)\s(text)/gi");
/*Equivalent to:*/
var rxNative = /^(test)\s(text)/gi;
```

##### `lord.id(id)`

A shortcut for `document.getElementById(id)`.

##### `lord.query(query[, parent])`

A shortcut for `(parent || doucment).querySelectorAll(query)`. The only difference is that the result is always an instance of `Array`.

##### `lord.queryOne(query[, parent])`

A shortcut for `(parent || doucment).querySelectorAll(query)`.

##### `lord.name(name[, parent])`

A shortcut for `lord.query("[name='" + name + "']")`.

##### `lord.nameOne(name[, parent])`

A shortcut for `lord.queryOne("[name='" + name + "']")`.

##### `lord.addClass = function(element, classNames)`
##### `lord.hasClass = function(element, className)`
##### `lord.removeClass = function(element, classNames)`
##### `lord.node = function(type, text)`
##### `lord.toCenter = function(element, sizeHintX, sizeHintY, border)`
##### `lord.reloadPage = function()`
##### `lord.showPopup = function(text, options)`
##### `lord.showNotification = function(title, body, icon)`
##### `lord.text = function(id)`
##### `lord.deviceType = function(expected)`
##### `lord.showDialog = function(body, options)`
##### `lord.isHashpass = function(s)`
##### `lord.generateImageHash = function(imageData, sizeX, sizeY)`
##### `lord.getPlainText = function(node)`
##### `lord.activateTab = function(a)`
##### `lord.notificationsEnabled = function()`
##### `lord.soundEnabled = function()`
##### `lord.playSound = function()`
##### `lord.hash = function(hash)`
##### `lord.data = function(key, el, bubble)`
##### `lord.scriptWorkaround = function(parent)`
##### `lord.addTemplate = function(name, html)`
##### `lord.template = function(templateName, model, noparse)`
##### `lord.createDocumentFragment = function(html)`
##### `lord.createStylesheetLink = function(href, prefix)`
##### `lord.createScript = function(src, prefix)`
##### `lord.compareRegisteredUserLevels = function(l1, l2)`
##### `lord.compareRatings = function(r1, r2)`
##### `lord.model = function(modelName)`
##### `lord.get = function(what, enableCache)`
##### `lord.api = function(entity, parameters, prefix)`
##### `lord.post = function(action, formData, progressBarContext, progressBarOptions)`
##### `lord.now = function()`
##### `lord.settings = function()`
##### `lord.setSettings = function(model)`
##### `lord.checkError = function(result)`
##### `lord.handleError = function(error)`
##### `lord.toMap = function(arr, keyGenerator)`
##### `lord.readAs = function(blob, method)`
##### `lord.series = function(arr, f)`