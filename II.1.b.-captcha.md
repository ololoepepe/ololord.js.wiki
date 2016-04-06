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