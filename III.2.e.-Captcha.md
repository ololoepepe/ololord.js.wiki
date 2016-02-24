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