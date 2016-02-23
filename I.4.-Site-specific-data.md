# Configuration file

For the application to operate properly, you should add soma basic configuration. First of all, create a configuration file: `config.json`. Then, insert the following content:

```
{
    "server": {
        "port": 80,
        "youtubeApiKey": "Your YouTube API key here"
    },
    "site": {
        "protocol": "http",
        "domain": "localhost:8080"
    },
    "board": {
        "captchaEnabled": true,
        "launchDate": "2015-02-12T21:00:00",
        "int": {
            "showWhois": true
        }
    },
    "captcha": {
        "google-recaptcha": {
            "privateKey": "Your Google reCAPTCHA private key here",
            "publicKey": "Your Google reCAPTCHA public key here"
        },
        "google-recaptcha-v1": {
            "privateKey": "Your Google reCAPTCHA v1 private key here",
            "publicKey": "Your Google reCAPTCHA v1 public key here"
        },
        "codecha": {
            "privateKey": "Your Codecha private key here",
            "publicKey": "Your Codecha public key here"
        }
    }
}
```

**Note:** This is only a small piece of configuration options, required for the application to work properly. Other configuration options are described here: [[II.1. Configuration|II.1. Configuration]].

## server.port

The port on which the server will listen for connections. Normally `80`, but the value may differ if the traffic goes through some HTTP server, such as nginx.

## server.youtubeApiKey

YouTube API key used to retrieve YouTube videos information in the posts and to markup the corresponding links properly (adding a tooltip with video title and thumbnail, and creating an expandable embedded YouTube player). Google `get youtube api key` for the instruction on how to get a YouTube API key.

## site.protocol

The preferred protocol (either `http` or `https`). Used for links in the generated RSS feed, and for providing file links to external image search engines (such as TinEye).

## site.domain

Used for the same purpose as the `site.protocol`.

## board.captchaEnabled

Enables or disables the captcha.

## board.launchDate

Your imageboard launch date. Used to calculate posting speed. Must be specified in the ISO format: `YYYY-MM-DDThh:mm:ss`. Example: `2015-02-12T21:00:00`.

## board.int.showWhois

Show the country (with the corresponding contry flag) and the city of a user on the /int/ (International) board. You may enable this option on any board (but normally you shoudl not).

**Note:** Geolocation information is stored for each post, no matter if the `showWhois` option is enabled, but it is does not appear on the pages unless the option is enabled.

## Captcha private and public keys

You have to specify captcha private and public keys for each captcha service. Private keys are used on the server only, and public keys appear on the site pages.

Links:

* [Google reCAPTCHA](https://developers.google.com/recaptcha/intro)
* [Google reCAPTCHA v1](https://developers.google.com/recaptcha/old/intro)
* [Codecha](http://codecha.org/howto)

**Note:** By default, Codecha is the only available captcha for the /pr/ (Programming) board. You should provide the Codecha service keys, or enable other captcha engines for that board (see [[II.1. Configuration|II.1. Configuration]]).

# Custom home/F.A.Q. page content and custom header/footer

ololord.js uses four files located in the `public/templates` directory for custom content:

* `custom-home.jst`
* `custom-faq.jst`
* `custom-header.jst`
* `custom-footer.jst`

You do NOT have to create any of this files if you do not want to, but it is recommended (at least `custom-header.jst` and `custom-footer.jst`), because otherwise browsers will show 404 errors in the console, which is not fine.

Just create the files and leave them empty. Or you may add some content. See [[II.6.b. Homepage, F.A.Q. page, header, footer|II.6.b. Homepage, F.A.Q. page, header, footer]] for detailed description of these custom content files.