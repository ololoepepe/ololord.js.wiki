## Get captcha quota

### Request

```
/api/captchaQuota.json?boardName=<bn>
```

### Result

Captcha quota (number of posts a user may submit without solving a captcha) for the current user.

## Result example

```
{ quota: 3 }
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.

# Captcha engines

## Yandex captcha

### ID

```yandex-captcha-elatm``` (Latin)

or

```yandex-captcha-estd``` (Digits)

or

```yandex-captcha-rus``` (Cyrillic)

### Fields

#### yandexCaptchaChallenge

The challenge.

#### yandexCaptchaResponse

The user response.

### Retrieving the challenge

#### Request

```
api/yandexCaptchaImage.json?type=<type>
```

Types: ```elatm```, ```estd```, ```rus```.

#### Result

Object with challenge and challenge URL fields.

#### Result example

```
{
    "challenge": "232E098Sq6UqARfoJde1SX3hzWWIhQSw",
    "url": "i.captcha.yandex.net/image?key=232E098Sq6UqARfoJde1SX3hzWWIhQSw"
}
```

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Google reCAPTCHA

See [Developer's Guide](https://developers.google.com/recaptcha/intro) for more details.

### ID

```
google-recaptcha
```

### Fields

#### g-recaptcha-response

## Google reCAPTCHA v1 (old)

See [Developer's Guide](https://developers.google.com/recaptcha/old/intro) for more details.

### ID

```
google-recaptcha-v1
```

### Fields

#### recaptcha_challenge_field

The challenge.

#### recaptcha_response_field

The user response.

## Codecha

See [codechaWidget.jst](https://github.com/ololoepepe/ololord.js/blob/master/views/codechaWidget.jst) and [codecha-script.js](https://github.com/ololoepepe/ololord.js/blob/master/public/js/codecha-script.js) for more details.

### ID

```
codecha
```

### Fields

#### codecha_challenge_field

The challenge.

#### codecha_response_field

The user response.

### Retrieving the challenge

#### Request

```
api/codechaChallenge.json
```

#### Result

The challenge string.

#### Result example

```
4fe088447eea40b4a5a6d9af98a4d657
```

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.