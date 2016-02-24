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