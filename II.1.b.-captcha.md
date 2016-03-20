#### Contents

* [[codecha.privateKey|II.1.b. captcha#codechapublickey]]
* [[codecha.publicKey|II.1.b. captcha#codechapublickey]]
* [[google-recaptcha.privateKey|II.1.b. captcha#google-recaptchaprivatekey]]
* [[google-recaptcha.publicKey|II.1.b. captcha#google-recaptchapublickey]]
* [[google-recaptcha-v1.privateKey|II.1.b. captcha#google-recaptcha-v1privatekey]]
* [[google-recaptcha-v1.publicKey|II.1.b. captcha#google-recaptcha-v1publickey]]
* [[node-captcha.background|II.1.b. captcha#node-captchabackground]]
* [[node-captcha.color|II.1.b. captcha#node-captchacolor]]
* [[node-captcha.complexity|II.1.b. captcha#node-captchacomplexity]]
* [[node-captcha.height|II.1.b. captcha#node-captchaheight]]
* [[node-captcha.lineWidth|II.1.b. captcha#node-captchalinewidth]]
* [[node-captcha.noise|II.1.b. captcha#node-captchanoise]]
* [[node-captcha.noiseColor|II.1.b. captcha#node-captchanoisecolor]]
* [[node-captcha.size|II.1.b. captcha#node-captchasize]]
* [[node-captcha.spacing|II.1.b. captcha#node-captchaspacing]]
* [[node-captcha.ttl|II.1.b. captcha#node-captchattl]]
* [[node-captcha.width|II.1.b. captcha#node-captchawidth]]
* [[yandex-captcha-elatm.privateKey|II.1.b. captcha#yandex-captcha-elatmprivatekey]]
* [[yandex-captcha-estd.privateKey|II.1.b. captcha#yandex-captcha-estdprivatekey]]
* [[yandex-captcha-rus.privateKey|II.1.b. captcha#yandex-captcha-rusprivatekey]]

#### Options

##### `codecha.privateKey`

Codecha service private key.

Default: `""` (empty `string`).

##### `codecha.publicKey`

Codecha service public key.

Default: `""` (empty `string`).

##### `google-recaptcha.privateKey`

Google reCAPTCHA service private key.

Default: `""` (empty `string`).

##### `google-recaptcha.publicKey`

Google reCAPTCHA service public key.

Default: `""` (empty `string`).

##### `google-recaptcha-v1.privateKey`

Google reCAPTCHA service private key (old v1 version).

Default: `""` (empty `string`).

##### `google-recaptcha-v1.publicKey`

Google reCAPTCHA service public key (old v1 version).

Default: `""` (empty `string`).

##### `node-captcha.background`

Image background color. A CSS RGB color string.

Default: `"rgb(255,255,255)"`.

##### `node-captcha.color`

Image text color. A CSS RGB color string.

Default: `"rgb(0,0,0)"`.

##### `node-captcha.complexity`

Image complexity. An integer between 0 and 6.

Default: `1`.

##### `node-captcha.height`

Image height.

Default: `60`.

##### `node-captcha.lineWidth`

Image text line width. An integer.

Default: `4`.

##### `node-captcha.noise`

If `true`, the noise is enabled. Otherwise, it is disabled.

Default: `true`.

##### `node-captcha.noiseColor`

Image noise color. A CSS RGB color string.

Default: `node-captcha.color`.

##### `node-captcha.size`

Generated character count. An integer.

Default: `6`.

##### `node-captcha.spacing`

Spacing between characters in the image. An integer.

Default: `4`.

##### `node-captcha.ttl`

A TTL for a generated challenge. An integer (milliseconds).

Default: `300000` (5 minutes).

##### `node-captcha.width`

Image width.

Default: `(node-captcha.height * node-captcha.size) / 1.8` (`200`).

##### `yandex-captcha-elatm.privateKey`

Yandex captcha service private key, `elatm` mode (Latin letters).

Default: `""` (empty `string`).

##### `yandex-captcha-estd.privateKey`

Yandex captcha service private key, `estd` mode (numbers).

Default: `""` (empty `string`).

##### `yandex-captcha-rus.privateKey`

Yandex captcha service private key, `rus` mode (Cyrillic letters).

Default: `""` (empty `string`).

#### Captcha private and public keys

You have to specify captcha private and public keys for each captcha service. Private keys are used on the server only, and public keys appear on the site pages.

Links:

* [Google reCAPTCHA](https://developers.google.com/recaptcha/intro)
* [Google reCAPTCHA v1](https://developers.google.com/recaptcha/old/intro)
* [Codecha](http://codecha.org/howto)

**Note:** By default, Codecha is the only available captcha for the /pr/ (Programming) board. You should provide the Codecha service keys, or enable other captcha engines for that board (see [[II.1. Configuration|II.1. Configuration]]).

**Note 2:** Yandex captcha service is no longer available for registration. There is no official support for Yandex captcha anymore.