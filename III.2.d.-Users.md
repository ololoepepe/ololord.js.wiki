## Get ban information for a specific user

### Request

```
/api/bannedUser.json?ip=<ip>
```

### Result

Information about a banned user.

### Result example

```
{
    "ip": "127.0.0.1",
    "bans": {
        "3dpd": {
            "boardName": "3dpd",
            "expiresAt": null,
            "level": "READ_ONLY",
            "reason": "",
            "postNumber": null,
            "createdAt": "2015-11-19T09:24:00.728Z"
        },
        ...
    }
}
```

### Error

If no banned user with the specified IP is found, ```null``` is returned.

On an internal error, an error object is returned. See [[Error object|Server API#error object]] for details.

## Get user IP address

**For moderators and administrators only.**

### Request

```
/api/userIp.json?boardName=<bn>&postNumber=<pn>
```

### Result

An object containing the user's IP address in IPv6 form and possibly the user's IP address in IPv4 form (if convertable).

### Result example

```
{
    "ip": "::c0a8:2",
    "ipv4": "192.168.0.2"
}
```

### Error

On any error, an error object is returned. See [[Error object|Server API#error object]] for details.