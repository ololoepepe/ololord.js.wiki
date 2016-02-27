#### Contents

#### Requests

##### Ban a user

```
/action/banUser
```

Sets the specified user's ban levels for each of the specified boards. If the ban level for a board is not specified, the user is considered not banned on that board. Ban levels on a board you do not have access to are not changed if not specified (if specified, an error is raised). Returns an empty object.

**Note:** Your access level must be `MODER` or higher, and higher than the level of the target user.

The required fields are:

* `userIp` IP address of the user to ban. May be specified either in IPv4 or IPv6 form.

The optional fields are:

Ban levels for each board is specified using the set of the following fields:

* `banBoard_BOARD` Name of the board to ban a user on. The `BOARD` part of the field name must match it's value.
* `banLevel_BOARD` Ban level on the corresponding board. **Optional.** The `BOARD` part of the field name must match the `BOARD` part of the field name of the `banBoard_BOARD` field. Possible values:
 + `NONE` Or any other value. The user will not be banned. The default.
 + `READ_ONLY` THe user will only be able to read threads/posts.
 + `NO_ACCESS` The user will not be able to create or read threads/posts.
* `banExpires_BOARD` Time (in the `YYYY/MM/DD HH:mm` format) when the ban expires. **Optional.** The `BOARD` part of the field name must match the `BOARD` part of the field name of the `banBoard_BOARD` field.
* banReason_BOARD` Ban reason. A `string`. **Optional.** The `BOARD` part of the field name must match the `BOARD` part of the field name of the `banBoard_BOARD` field.
* `banPostNumber_BOARD` Number of the post for which the user is to be banned. **Optional.** If specified, the corresponding mark will be added to the post. The `BOARD` part of the field name must match the `BOARD` part of the field name of the `banBoard_BOARD` field.

Example:

```
/action/banUser { userIp=192.168.0.2&banBoard_b=b&banLevel_b=READ_ONLY&banReason_b=faggot }

{}
```

On any error, an error object is returned.

Example:

```
/action/banUser { userIp=192.168.0.2&banBoard_c=c&banLevel_c=READ_ONLY }

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "Invalid board"
}
```

## Delall

**Note:** a user must have access level ```MODER``` or higher to move a thread.

```
/action/delall
```

### Fields

#### userIp

IP of a user whose posts are subject to deletion.

#### boardName

Name of a board on which the specified user's post must be deleted. Use ```*``` to delete the user's posts on all boards.

### Effect

Deletes all user's posts on a specified board (or on all boards). Threads are deleted as threads (surprise!).

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.