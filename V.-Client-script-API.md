#### Contents

* [[3rdparty libraries|V.1. 3rdparty libraries]]
* [[Constants|V.2. Constants]]
* [[Variables|V.3. Variables]]
* [[Classes|V.4. Classes]]
* [[Functions|V.5. Functions]]

#### General information

All constants, variables, classes and functions of the ololord.js client script API is incapsulated inside the global `lord` object which is an Underscore.js object with additional properties (declared as `var lord = lord || _.noConflict();`). There are 3 main files: `api.js`, `base.js`, and `board.js`. The latter is only available on the board/thread/catalog/archive pages, while the former two are available on every page. The `api.js` file contains variables, classes and constants, while the `base.js` contains some "real" code, which executes on the page load.

**Note:** Constants, variables, classes and functions, that are used internally, are not described here.