#### Contents

* [[site.dateFormat|II.1.e. site#sitedateformat]]
* [[site.domain|II.1.e. site#sitedomain]]
* [[site.extraScripts|II.1.e. site#siteextrascripts]]
* [[site.locale|II.1.e. site#sitelocale]]
* [[site.maxSearchQueryLength|II.1.e. site#sitemaxsearchquerylength]]
* [[site.protocol|II.1.e. site#siteprotocol]]
* [[site.timeOffset|II.1.e. site#sitetimeoffset]]
* [[site.tripcodeSalt|II.1.e. site#sitetripcodesalt]]
* [[site.twitter.integrationEnabled|II.1.e. site#sitetwitterintegrationenabled]]
* [[site.vkontakte.integrationEnabled|II.1.e. site#sitevkontakteintegrationenabled]]
* [[site.vkontakte.appId|II.1.e. site#site.vkontakteappid]]
* [[site.vkontakte.accessToken|II.1.e. site#sitevkontakteaccesstoken]]

#### Options

##### `site.dateFormat`

The date and time format used by the site (posting date, etc.).

Default: `MM/DD/YYYY hh:mm:ss`.

##### `site.domain`

Used for the same purpose as the `site.protocol`.

Default: `localhost:8080`.

##### `site.extraScripts`

An object-map of extra scripts (JavaScript), that will be inserted into the page. The keys of the map correspond to the page (template name), and values are arrays, specified using one of the following format:

* `{ source: theSource }` The `src` attribute of a `script` tag will be set to `theSource` exactly.
* `{ fileName: theFileName }` The `src` attribute of a `script` tag will be set to `theFileName` prefixed by the site path prefix (see [[I.4. Basic configuration|I.4. Basic configuration]]) and the "js/" suffix.
* `{ value: theValue }` The `value` will be used as a raw `script` tag content.

Example:

```
{
    "site": {
        "extraScripts": {
            "boardPage": [
                { "fileName": "custom/myScript.js" },
                { "source": "http://ajax.aspnetcdn.com/ajax/jquery.validate/1.14.0/jquery.validate.min.js" }
            ]
        }
    }
}
```

##### `site.locale`

The locale used for loading corresponding translation files to translate the user interface.

Default: `en`.

See also: [[II.6.c. Translations|II.6.c. Translations]].

##### `site.maxSearchQueryLength`

Maximum post search field length (in symbols).

Default: `50`.

##### `site.protocol`

The preferred protocol (either `http` or `https`). Used for links in the generated RSS feed, and for providing file links to external image search engines (such as TinEye).

Default: `http`.

##### `site.timeOffset`
##### `site.tripcodeSalt`
##### `site.twitter.integrationEnabled`
##### `site.vkontakte.integrationEnabled`
##### `site.vkontakte.appId`
##### `site.vkontakte.accessToken`


#### Acquiring Vkontakte access token

To acquire Vkontakte access token, use this link:

```
https://oauth.vk.com/authorize?client_id=YOUR_VK_APP_ID&scope=audio,offline&redirect_uri=https://oauth.vk.com/blank.html&display=mobile&response_type=token
```

and then copy the token from the address line:

```
https://oauth.vk.com/blank.html#access_token=ACCESS_TOKEN&expires_in=0&user_id=YOUR_VK_USER_ID
```