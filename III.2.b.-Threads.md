## Get thread information

### Request

```
/api/threadInfo.json?boardName=<bn>&threadNumber=<tn>
```

### Result

Information about a thread *without* posts.

### Result example

```
{
    "number": 1,
    "bumpLimit": 500,
    "postLimit": 1000,
    "bumpLimitReached": true,
    "postLimitReached": false,
    "closed": false,
    "fixed": false,
    "postCount": 547,
    "postingEnabled": true
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.