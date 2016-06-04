A special `/redirect` path is available, which redirects to the path specified by the `source` query parameter. The response code is set to 307.

This path is used to set session cookies (IP address and access levels) properly.

**Note:** The path is always considered relative to the site domain and path prefix.