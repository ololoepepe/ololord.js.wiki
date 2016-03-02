#### Contents

* [[lord.isAudioType(mimeType)|V.5. Functions#lordisAudioTypemimeType]]
* [[lord.isImageType(mimeType)|V.5. Functions#lordisImageTypemimeType]]
* [[lord.isVideoType(mimeType)|V.5. Functions#lordisVideoTypemimeType]]
* [[lord.getCookie(name[, defValue])|V.5. Functions#lordgetCookiename-defValue]]
* [[lord.setCookie(name, value, options)|V.5. Functions#lordsetCookiename-valueoptions]]
* [[lord.deleteCookie(name)|V.5. Functions#lorddeleteCookiename]]
* [[lord.getLocalObject(key[, defValue])|V.5. Functions#lordgetLocalObjectkey-defValue]]
* [[lord.setLocalObject(key, value)|V.5. Functions#lordsetLocalObjectkey-value]]
* [[lord.removeLocalObject(key)|V.5. Functions#lordremoveLocalObjectkey]]
* [[lord.getSessionObject(key[, defValue])|V.5. Functions#lordgetSessionObjectkey-defValue]]
* [[lord.setSessionObject(key, value)|V.5. Functions#lordsetSessionObjectkey-value]]
* [[lord.removeSessionObject(key)|V.5. Functions#lordremoveSessionObjectkey]]
* [[lord.in(arr, val[, strict])|V.5. Functions#lordinarr-valstrict]]
* [[lord.arr(obj)|V.5. Functions#lordarrobj]]
* [[lord.hasOwnProperties(obj)|V.5. Functions#lordhasOwnPropertiesobj]]
* [[lord.forIn(obj, f)|V.5. Functions#lordforInobj-f]]
* [[lord.mapIn(obj, f)|V.5. Functions#lordmapInobj-f]]
* [[lord.filterIn(obj, f)|V.5. Functions#lordfilterInobj-f]]
* [[lord.toArray(obj)|V.5. Functions#lordtoArrayobj]]
* [[lord.removeChildren(el)|V.5. Functions#lordremoveChildrenel]]
* [[lord.removeSelf(el)|V.5. Functions#lordremoveSelfel]]
* [[lord.wrap(el, wrapper)|V.5. Functions#lordwrapel-wrapper]]
* [[lord.last(arr)|V.5. Functions#lordlastarr]]
* [[lord.gently(obj, f, options)|V.5. Functions#lordgentlyobj-foptions]]
* [[lord.regexp(s)|V.5. Functions#lordregexps]]
* [[lord.id(id)|V.5. Functions#lordidid]]
* [[lord.query(query[, parent])|V.5. Functions#lordqueryquery-parent]]
* [[lord.queryOne(query[, parent])|V.5. Functions#lordqueryOnequery-parent]]
* [[lord.name(name[, parent])|V.5. Functions#lordnamename-parent]]
* [[lord.nameOne(name[, parent])|V.5. Functions#lordnameOnename-parent]]
* [[lord.addClass(element, classNames)|V.5. Functions#lordaddClasselement-classNames]]
* [[lord.hasClass(element, className)|V.5. Functions#lordhasClasselement-className]]
* [[lord.removeClass(element, classNames)|V.5. Functions#lordremoveClasselement-classNames]]
* [[lord.node(type[, text])|V.5. Functions#lordnodetype-text]]
* [[lord.toCenter(element[, sizeHintX[, sizeHintY[, border]]])|V.5. Functions#lordtoCenterelement-sizeHintXsizeHintYborder]]
* [[lord.reloadPage()|V.5. Functions#lordreloadPage]]
* [[lord.showPopup(text[, options])|V.5. Functions#lordshowPopuptext-options]]
* [[lord.showNotification(title[, body[, icon]])|V.5. Functions#lordshowNotificationtitle-bodyicon]]
* [[lord.text(id)|V.5. Functions#lordtextid]]
* [[lord.deviceType([expected])|V.5. Functions#lorddeviceTypeexpected]]
* [[lord.showDialog(body[, options])|V.5. Functions#lordshowDialogbody-options]]
* [[lord.generateImageHash(imageData, sizeX, sizeY)|V.5. Functions#lordgenerateImageHashimageData-sizeXsizeY]]
* [[lord.getPlainText(node)|V.5. Functions#lordgetPlainTextnode]]
* [[lord.activateTab(a)|V.5. Functions#lordactivateTaba]]
* [[lord.notificationsEnabled()|V.5. Functions#lordnotificationsEnabled]]
* [[lord.soundEnabled()|V.5. Functions#lordsoundEnabled]]
* [[lord.playSound()|V.5. Functions#lordplaySound]]
* [[lord.hash([hash])|V.5. Functions#lordhashhash]]
* [[lord.data(key[, el, bubble])|V.5. Functions#lorddatakey-elbubble]]
* [[lord.scriptWorkaround([parent])|V.5. Functions#lordscriptWorkaroundparent]]
* [[lord.addTemplate(name, html)|V.5. Functions#lordaddTemplatename-html]]
* [[lord.template(templateName[, model[, noparse]])|V.5. Functions#lordtemplatetemplateName-modelnoparse]]
* [[lord.createDocumentFragment(html)|V.5. Functions#lordcreateDocumentFragmenthtml]]
* [[lord.createStylesheetLink(href[, prefix])|V.5. Functions#lordcreateStylesheetLinkhref-prefix]]
* [[lord.createScript(src, prefix)|V.5. Functions#lordcreateScriptsrc-prefix]]
* [[lord.compareRegisteredUserLevelsfunction(l1, l2)|V.5. Functions#lordcompareRegisteredUserLevelsfunctionl-l]]
* [[lord.compareRatings(r1, r2)|V.5. Functions#lordcompareRatingsr-r]]
* [[lord.model(modelName)|V.5. Functions#lordmodelmodelName]]
* [[lord.get(what[, enableCache])|V.5. Functions#lordgetwhat-enableCache]]
* [[lord.api(entity[, parameters[, prefix]])|V.5. Functions#lordapientity-parametersprefix]]
* [[lord.post(action, formData[, progressBarContext[, progressBarOptions]])|V.5. Functions#lordpostaction-formDataprogressBarContextprogressBarOptions]]
* [[lord.now()|V.5. Functions#lordnow]]
* [[lord.settings()|V.5. Functions#lordsettings]]
* [[lord.setSettings(model)|V.5. Functions#lordsetSettingsmodel]]
* [[lord.checkError(result)|V.5. Functions#lordcheckErrorresult]]
* [[lord.handleError(error)|V.5. Functions#lordhandleErrorerror]]
* [[lord.toMap(arr, keyGenerator)|V.5. Functions#lordtoMaparr-keyGenerator]]
* [[lord.readAs(blob[, method])|V.5. Functions#lordreadAsblob-method]]
* [[lord.series(arr, f)|V.5. Functions#lordseriesarr-f]]

**Note:** Functions that are used internally are not described here.

#### Functions

##### `lord.isAudioType(mimeType)`

Returns true if `mimeType` is one of MIME-types for an audio (starts with `audio/`). Otherwise returns false.

##### `lord.isImageType(mimeType)`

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

##### `lord.addClass(element, classNames)`

Adds CSS class(es) `classNames` to the element `element`. `classNames` must be a `string`. Multiple classes are passes like so: `"class1 class2"`.

Example:

```
var el = lord.id("theElement");
lord.addClass(el, "coolElement"); //Adds .coolElement class
lord.addClass(el, "even cooler element"); //Adds .even, .cool, and .element classes
```

##### `lord.hasClass(element, className)`

Returns `true` if the element `element` has CSS class `className`. Otherwise returns `false`.

##### `lord.removeClass(element, classNames)`

Removes CSS class(es) `classNames` from the element `element`. `classNames` must be a `string`. Multiple classes are passes like so: `"class1 class2"`.

Example:

```
var el = lord.id("theElement");
lord.removeClass(el, "coolElement"); //Removss .coolElement class
lord.removeClass(el, "even cooler element"); //Removes .even, .cool, and .element classes
```

##### `lord.node(type[, text])`

A shortcut for `document.createElement(type)`. If the value of `type` is `"text"`, a shortcut for `document.createTextNode(text || "")`.

##### `lord.toCenter(element[, sizeHintX[, sizeHintY[, border]]])`

Places the element `element` at the center of the window. If `sizeHintX` or `sizeHintY` are not valid numbers, `element.offsetWidth` and `element.offsetHeight` values are used. If `border` is a valid number, it's doubled value is added to element's width and height when calculating the position.

##### `lord.reloadPage()`

A shortcut for `document.location.reload(true)`.

##### `lord.showPopup(text[, options])`

Creates an instance of `lord.PopupMessage` with the values `text` and `options` being passed to it's constructor. Then, calls the created object's `.show()` method and returns the object.

##### `lord.showNotification(title[, body[, icon]])`

Requests permission to show desktop notifications, then shows a notification with `title`, `body` and `icon` values being passed to it's constructor.

##### `lord.text(id)`

A wrapper for `lord.model("tr").tr[id]`. Returns a translation with identifier `id`, if exists. Otherwise, returns the identifier itself.

##### `lord.deviceType([expected])`

If `expected` is a `string`, retunrs `true` if current device type matchs that string (either `"desktop"` or `"mobile"`). If `expected` casts to `boolean` `false`, returns the device type as a sting.

Example:

```
lord.deviceType("mobile") //true on mobile devices, false on desktop devices
lord.deviceType() //"mobile" on mobile devices, "desktop" on desktop devices
```

##### `lord.showDialog(body[, options])`

Shows a modal dialog using jQuery UI. Returns a promise that resolves with a `boolean` value, indicating whether the dialog action was accepted (`true`) or rejected (`false`). `body` must be a DOM node (it does not have to be in the DOM tree of the page).

`options` is an object-map of options. Possible values:

* `title` The title that will be shown in the dialog header. May be a translation identifier.
* `buttons` An array containing special button names (`"ok"`, `"cancel"`, `"close"`), or objects describing the buttons with the following fields:
 + `text` The text of a button. May be a translation identifier.
 + `action` A function that is executed when the button is clicked. If a function returns a `boolean` value, the dialog is accepted/rejected, depending on the value.
* `afterShow` A function that will be called immediately after the dialog is shown. May be used, for example, to adjust some sizes, which is not possible until the dialog is appended to the DOM tree.

##### `lord.generateImageHash(imageData, sizeX, sizeY)`

Generates a special hash for the `ArrayBuffer` `imageData`. `sizeX` and `sizeY` must be valid numbers (image dimensions). The algorithm is taken form the [Dollchan Extension Tools](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools) script.

##### `lord.getPlainText(node)`

Returns the plain text contents of the element `node` without the HTML markup. End of lines are treated as expected, unlike the native `.textContent`. This method is *much slower* than `.textContent`, though.

**Note:** The code for this function was found [somwhere on the Internet](http://clubajax.org/plain-text-vs-innertext-vs-textcontent/), I did not write it myself.

##### `lord.activateTab(a)`

An alternative to jQuery UI Tabs.

Example:

```
<!--HTML-->
<ul>
    <li data-index="0" class="activated"><a onclick="lord.activateTab(this); return false;">Tab 1</a></li>
    <li data-index="1"><a onclick="lord.activateTab(this); return false;">Tab 2</a></li>
    <li data-index="2"><a onclick="lord.activateTab(this); return false;">Tab 3</a></li>
</ul>
<div>
    <div data-index="0">
        Content 1
    </div>
    <div data-index="1" style="display: none;">
        Content 2
    </div>
    <div data-index="2" style="display: none;">
        Content 3
    </div>
</div>
```

##### `lord.notificationsEnabled()`

A shortcut for `lord.getLocalObject("showAutoUpdateDesktopNotifications", true)`.

##### `lord.soundEnabled()`

A shortcut for `lord.getLocalObject("playAutoUpdateSound", false)`.

##### `lord.playSound()`

Creates an `audio` element and plays a special notification sound (`public/audio/signal.ogg`). The element is cached, so this functon is used to do the caching.

##### `lord.hash([hash])`

If `hash` is `undefined`, returns current page hash without the `#` symbol. Otherwise, sets the page hash to `hash`. If the current hash is the same as `hash`, the hash is first set to en ampty string, and then back to `hash` (this hack makes the page scroll anyway).

##### `lord.data(key[, el, bubble])`

Kind of shortcut for `(el || document.body).dataset[key]`. If `bubble` casts to `boolean` `true`, and the current element does not have `key` in it's dataset, the search is performed in the element's parent node until `document.body` is reached.

##### `lord.scriptWorkaround([parent])`

A workaround for `scripts` elements with an `async` attribute, appended to the page. Queries all the elements inside `parent` (or `document`, if not specified) and replaces them with a non-async version.

**Note:** Normally, you should not use this method explicitly.

##### `lord.addTemplate(name, html)`

Adds a doT.js template `html` with name `name` to the template map.

**Note:** Normally, you should not use this method explicitly.

##### `lord.template(templateName[, model[, noparse]])`

If `model` is not specified, returns a doT.js with the name `templateName`. Otherwise, applies the template to `model`, generating HTML. If `noparse` casts to `boolean` `true`, the HTML is returned as is, otherwise a DOM node is created and returned.

##### `lord.createDocumentFragment(html)`

Creates a [document fragment](http://www.w3schools.com/jsref/met_document_createdocumentfragment.asp) and inserts nodes created from `html` into it. Using this method does not block the UI as badly as inserting the html into the page directly (but it may still be slow on large amount of nodes).

##### `lord.createStylesheetLink(href[, prefix])`

Creates a stylesheet `link` element with source `href`, and inserts it into the `document.head`. If `prefix` casts to `boolean` `true`, the `href` is prefixed with standard site prefix.

Example:

```
/*Assuming a CSS file is in the public/css dir:*/
lord.createStylesheetLink("my-style.css", true);

/*Assuming a CSS file is an external file:*/
lord.createStylesheetLink("//site.com/files/external-style.css");
```

##### `lord.createScript(src, prefix)`

Creates a `script` element with source `src`, and inserts it into the `document.head`. If `prefix` casts to `boolean` `true`, the `href` is prefixed with standard site prefix.

Example:

```
/*Assuming a JS file is in the public/js dir:*/
lord.createScript("my-script", true);

/*Assuming a JS file is an external file:*/
lord.createScript("//site.com/files/external-script.js");
```

##### `lord.compareRegisteredUserLevelsfunction(l1, l2)`

Returns `-1` if the registered level `l1` is less than `l2`, `1` if `l1` is greated than `l2`, and `0` if the levels are equal. The levels are: `"USER"`, `"MODER"`, `"ADMIN"`, `"SUPERUSER"`.

##### `lord.compareRatings(r1, r2)`

Returns `-1` if the file rating `r1` is less than `r2`, `1` if `r1` is greated than `r2`, and `0` if the ratings are equal. The ratings are: `"SFW"`, `"R-15"`, `"R-18"`, `"R-18G"`.

##### `lord.model(modelName)`

If `modelName` is a `string`, returns the model. If it is an `Array`, returns the models listed in that array merged into one model. Some additional data is added to the model. See the implementation in `public/js/api.js` for details.

##### `lord.get(what[, enableCache])`

Synchronous `GET` request. `what` is the URL. If `enableCache` does not cast to `boolean` `true`, a special `"_random_=" + Math.random()` query part is appended to prevent caching. The result is returned as a `string`.

##### `lord.api(entity[, parameters[, prefix]])`

Asynchronous ololord.js `GET` Web API call. jQuery `.ajax()` method is used. `entity` is the requested resource name. If `parameters` object is specified, it's key-value pairs are converted to the request query. `Array` values are allowed. If `prefix` is specified, it is used as a request path prefix, otherwise, `"api"` is used as a prefix. **Note:** The ".json" suffix is appended to the path automatically. Do not include it.

Example:

```
/*Get user IP address*/
lord.api("userIp", { boardName: "b", postNumber: 9000 }).then(function(result) {
   //...
});

/*Get last post numbers on the /b/ and /d/ boards*/
lord.api("lastPostNumbers", { boardNames: ["b", "d"] }).then(function(result) {
   //...
});

/*Get the thread with number 9000 on the /b/ board*/
lord.api(9000, {}, "b/res").then(function(result) {
   //...
});
```
##### `lord.post(action, formData[, progressBarContext[, progressBarOptions]])`

Asynchronous ololord.js `POST` Web API call. jQuery `.post()` method is used. `action` is the action requestd. `formData` is a `FormData` instance.

**Warning:** `progressBarContext` and `progressBarOptions` arguments are to be changed in the next release, so they are not described here. Do not use them.

Example:

```
/*Sending a private chat message*/
var formData = new FormData();
formData.append("boardName", "b");
formData.append("postNumber", 9000);
formData.append("text", "Hello!");
lord.post("/" + lord.data("sitePathPrefix") + "action/sendChatMessage", formData).then(function(result) {
    //...
});
```

##### `lord.now()`

A shortcut for `new Date()`. More clear.

##### `lord.settings()`

Returns an object-map of user settings stored in `localStorage` and in cookies.

##### `lord.setSettings(model)`

Stores user settings, that `model` object contains, in `localStorage` and in cookies.

##### `lord.checkError(result)`

If `result` is an error, returns `true`. Otherwise returns `false`. The algorithm is not described here, because this function is used internally. You *may* use it at your own risk.

##### `lord.handleError(error)`

Logs the `error` and shows the corresponding popup message. The algorithm is a bit tricky, so it is not explained here.

Example:

```
lord.api(/*Some Web API call*/).then(function() {
    //...
}).catch(lord.handleError); //Yep, you do not have to bind the context

try {
    //...
} catch(err) {
    lord.handleError(err);
}
```

##### `lord.toMap(arr, keyGenerator)`

Transforms the `Array` `arr` into an object by applying the function `keyGenerator` to each element. Returns the created object.

##### `lord.readAs(blob[, method])`

A promisified version of `FileReader.prototype.readAs` methods. `blob` must be an instance of `Blob` or `File`. `method` may take the following values:

* `ArrayBuffer` The default.
* `BinaryString`
* `DataURL`
* `Text`

The function creates an instance `FileReader`, calls `FileReader.prototype["readAs" + method]()` on that instance, and returns a promise that resolves to the result.

##### `lord.series(arr, f)`

Succesively applies the function `f` to each elenent of `arr`, assuming that `f` returns a promise. Waits for each promise, then applies `f` to the next element. `arr` may be either `Array`, or a map-like `object`. Returns  the last promise.