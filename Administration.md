# Custom content

See ```.example``` files in project subdirectories for configuration and custom content examples.

## Git

You are free to place your custom files anywhere it makes sense. For example, into the ```boards``` or ```public``` directories. The ```.gitignore``` rules are configured to ignore all custom files, so you will always be able to ```git pull``` the updates easily.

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

Place them into the ```public/css``` directory. Descriptive name of a stylesheet is extracted from the first comment at the top of the file. For example, for Photon style: ```/*Photon*/```. Place the corresponding jQuery UI stylesheets into the ```public/css/3rdparty/jquery-ui``` directory.

To modifiy existing styles without modifying the stylesheets, just insert your custom stylesheet into the page. For example, in ```custom-header.jst``` (see below):

```
<div style="display: none">
    <script type="text/javascript">
        lord.createStylesheetLink("custom/my-style-{{=it.settings.style}}.css", true);
        //true indicates to prepend the path with common prefix (site.pathPrefix)
    </script>
</div>
```

## Home page content

Create ```public/templates/custom-home.jst```. It will be rendered as any other doT.js templates. See ```public/templates/custom-home.jst.example``` for example.

**Note:** all templates must have only one root element. Just wrap everything in a ```div```/```span```.

## Custom header/footer

Create ```public/templates/custom-header.jst``` or ```public/templates/custom-footer.jst```. They will be rendered as any other doT.js templates. See ```public/templates/custom-header.jst.example``` and ```public/templates/custom-footer.jst.example``` for examples.

## F.A.Q. page content

Create ```public/templates/custom-faq.jst```. It will be rendered as any other doT.js templates. See ```public/templates/custom-faq.jst.example``` for example.

## Custom post form rules

Create ```misc/rules/rules.txt``` and/or ```misc/rules/rules.<boardName>.txt```. They will be rendered as HTML. See ```misc/rules/rules.txt.example``` and ```misc/rules/rules.b.txt.example``` for examples.

**Note:** use ```#include all``` to include all rules from ```misc/rules/rules.txt``` into ```misc/rules/rules.<boardName>.txt``` and ```#include N``` (where N is a rule sequence number) to include a specific rule.

## Custom pages

Just put your custom controllers into the ```controllers``` subdirectory. Controller example (say it is ```my-controller.js```):

```
var express = require("express");

var router = express.Router();

router.get("/myCustomPage.html", function(req, res) {
    res.send("<html><head><title>My Custom Page</title></head><body>This is the page in the name of ME!</body></html>");
});

module.exports = router;
```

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

## Permanent bans

Create ```misc/bans.json```. See ```misc/bans.json.example``` for example.

# Commands

## ```quit``` or ```q```

Quit the application. ```process.exit(0);```

## ```set <path> [value]```

Set an option (```config.json```). If ```value``` is not specified, you will be prompted to enter it.

Example: ```set system.workerCount 2```

## ```get <path>```

Print an option (```config.json```).

Example: ```get system.workerCount``` Output: ```2```.

## ```remove <path>```

Remove option (```config.json```).

## ```uptime```

Shows for how long the server has been running. The format is:

```
<days> <hours>:<minutes>:<seconds>
```

## ```add-superuser```

Register a superuser. You will be prompted to enter a password or a password SHA-1 hash (recognized automatically), and optionally a list of IP addresses (they are used to prevent performing ```delall``` on the uperuser).

## ```remove-superuser```

Removes a superuser from the databas. You will be prompted to enter a password or a password SHA-1 hash (recognized automatically).

## ```reload-templates```

Closes all workers (existing connections are closed) and reloads the templates (including the template partials). After that, opens workers for connections again. Useful when you update some partials or add new one(s).

## ```rerender-posts [board]```

Closes all workers (existing connections are closed) and rerenders all posts. After that, regenerates the cache. Then opens workers for connections again. Useful when there have been changes in the parser and you want to update existing posts. If ```board``` is specified, only posts on this board will be rerendered.

## ```stop```

Closes all workers, preventing incoming connections. Existing connections are closed.

## ```start```

Opens workers for connections if closed.

## ```regenerate```

Closes all workers (existing connections are closed) and rerenders all posts. After that, regenerates the cache. Then opens workers for connections again. Useful when cache bugs are detected. It's easier to just restart the application, though.

## ```rebuild-search-index```

Rebuilds post search index. Useful if the index was corrupted due to editing DB manually, or some bug.

# Backups

## Server

### Cron config

```
30 4 * * 1 root cp /var/lib/redis/dump.rdb /path/to/ololord.js/backup
```

### rsync config

```
uid = username
gid = username
read only = yes
list = yes
dont compress   = *.mp3 *.mpeg *.webm *.mp4 *.jpeg *.jpg *.png *.gif
use chroot = yes

[ololord.js]
        path = /path/to/ololord.js
```

## Backup host

### Cron config

```
0 5 * * 1 /path/to/backup-script.sh
```

### backup-script.sh

```
#!/bin/bash
CURRENT_DATE=$( date +%Y-%m-%d-%H-%M ) # You may define your own format (use ``man date``)
REMOTE_USER=username # Your server user name
REMOTE_PASSWORD=password # Your server password
REMOTE_HOST=IP-address # Your server address
REMOTE_PATH=/path/to/ololord.js # The same as in the rsync config
LOCAL_PATH=/path/to/backups # Some local path
mkdir -p $LOCAL_PATH/logs && sshpass -p $REMOTE_PASSWORD rsync -av --exclude ".git" --delete $REMOTE_USER@$REMOTE_HOST:$REMOTE_PATH/ $LOCAL_PATH/latest >>$LOCAL_PATH/logs/$CURRENT_DATE.log 2>&1 && cp -r $LOCAL_PATH/latest $LOCAL_PATH/$CURRENT_DATE
```

## Effect

Every monday at 04:30 AM the redis dump will be copied to the ```/path/to/ololord.js/backup``` server directory.

Then, at 05:00 AM the synchronization will be started.

Only new/modified files will be copied from the server to the backup host. Files deleted on the server will also be deleted on the backup host.

After synchronization is completed, the ```latest``` subdirectory on the backup host (where synchronization is done) will be copied to a directory with a specific time-based name.

Logs will be written to the ```logs``` subdirectory.

## Note

Don't forget to set ```read``` permissions to files:

```
chmod +r file-name
```

and driectories:

```
chmod +rx dir-name
```