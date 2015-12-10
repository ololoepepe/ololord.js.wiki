# Custom content

## Git

You are free to place your custom files anywhere it makes sense. For example, into the ```boards``` or ```public``` directories. The ```.gitignore``` rules are configured to ignore all custom files, so you will always be able to ```git pull``` the updates easily. The only exceptions are ```config.json``` and ```misc/bans.json``` files (and some other files, such as ```misc/rules/home/rules.txt```, but you may create ```misc/rules/home/rules.en.txt``` file to overcome this).

## Favicon

Place files named ```favicon.ico``` and ```favicon_newmessage.ico``` into the ```public``` directory. ```favicon_newmessage.ico``` is used for blinking on new messages (the script changes ```favicon.ico``` and ```favicon_newmessage.ico``` twice a second).

## Board banners

Just place images in the corresponding subdirectories of ```public/img/banners```.

Examples: ```public/img/banners/b/1.jpg```, ```public/img/banners/b/2.gif```.

## 404 page images

Just place images in the ```public/img/404``` directory.

Examples: ```public/img/404/1.jpg```, ```public/img/404/2.gif```.

## Custom country flags

Just replace images in the ```public/img/flags``` directory.

Examples: ```public/img/404/RU.png```, ```public/img/GB.png```, ```public/img/default.png```.

## Custom stylesheets

Place them into the ```public/css``` directory. Descriptive name of a stylesheet is extracted from the first comment at the top of the file. For example, for Photon style: ```/*Photon*/```.

## Custom templates and template partials

Place them into the ```public/templates``` and ```public/templates/partials``` directories if you want them to be available on the client side, or into the ```views``` and ```views/partials``` directories if you only want to use them on the server side.

Templates and template partials must have the ```.jst``` file name extension.

## Custom boards and captcha engines

Place the files into the ```boards``` and ```captchas``` directories. Take a look at the ```boards/board.js``` and ```captchas/captcha.js``` files for information about boards and captcha engines interfaces.

## Custom translations

Put them into ```translations/custom```.

For example: ```translations/custom/ru.json```

Overwriting site title example:

```
{
    "ololord.js": {
        "pageTitle": {
            "value": "AllChan — по-настоящему свободное общение. Почти"
        }
    }
}
```

# Commands

# ```quit``` or ```q```