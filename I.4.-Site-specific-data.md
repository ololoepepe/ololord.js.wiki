# Configuration file

For the application to operate properly, you should add soma basic configuration. First of all, create a configuration file: `config.json`. Then, insert the following content:

```
{
    "server": {
        "port": 8080,
        "youtubeApiKey": "AIzaSyAfG8WLfgPWoCrJL_Y3JR5wNmDjoNBPv2A"
    },
    "site": {
        "protocol": "http",
        "domain": "localhost:8080"
    },
    "board": {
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