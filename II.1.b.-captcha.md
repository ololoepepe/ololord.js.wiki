#### Contents

* [[codecha.privateKey|II.1.b. captcha#codechapublickey]]
* [[codecha.publicKey|II.1.b. captcha#codechapublickey]]
* [[google-recaptcha.privateKey|II.1.b. captcha#google-recaptchaprivatekey]]
* [[google-recaptcha.publicKey|II.1.b. captcha#google-recaptchapublickey]]
* [[google-recaptcha-v1.privateKey|II.1.b. captcha#google-recaptcha-v1privatekey]]
* [[google-recaptcha-v1.publicKey|II.1.b. captcha#google-recaptcha-v1publickey]]
* [[yandex-captcha-elatm.privateKey|II.1.b. captcha#yandex-captcha-elatmprivatekey]]
* [[yandex-captcha-estd.privateKey|II.1.b. captcha#yandex-captcha-estdprivatekey]]
* [[yandex-captcha-rus.privateKey|II.1.b. captcha#yandex-captcha-rusprivatekey]]

#### Options

##### `codecha.privateKey`
##### `codecha.publicKey`
##### `google-recaptcha.privateKey`
##### `google-recaptcha.publicKey`
##### `google-recaptcha-v1.privateKey`
##### `google-recaptcha-v1.publicKey`
##### `yandex-captcha-elatm.privateKey`
##### `yandex-captcha-estd.privateKey`
##### `yandex-captcha-rus.privateKey`

#### Captcha private and public keys

You have to specify captcha private and public keys for each captcha service. Private keys are used on the server only, and public keys appear on the site pages.

Links:

* [Google reCAPTCHA](https://developers.google.com/recaptcha/intro)
* [Google reCAPTCHA v1](https://developers.google.com/recaptcha/old/intro)
* [Codecha](http://codecha.org/howto)

**Note:** By default, Codecha is the only available captcha for the /pr/ (Programming) board. You should provide the Codecha service keys, or enable other captcha engines for that board (see [[II.1. Configuration|II.1. Configuration]]).