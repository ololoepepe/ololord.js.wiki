## Ban user

**Note:** a user must have access level ```MODER``` or higher to ban another user. Another user's access level must be lower.

```
/action/banUser
```

### Fields

#### userIp

IP of a user to ban.

#### boardName

Name of a board of the post for which the user is to be banned. Optional.

#### postNumber

Number of a post for which the user is to be banned. Optional.

#### banBoard_\<bn\>

Name of a board to ban a user on.

#### banLevel_\<bn\>

Ban level on the corresponding board. Value: ```NONE```|```READ_ONLY```|```NO_ACCESS```. Optional.

#### banExpires_\<bn\>

Time (in ```YYYY/MM/DD HH:mm``` format) when the ban expires. Optional

#### banReason_\<bn\>

Ban reason. Any string. Optional.

#### banPostNumber_\<bn\>

Number of a post on the corresponding board, for which the user is to be banned. Optional.

### Effect

Sets the specified user's ban levels for each of the available boards. If ban level for a board is not specified, the user is considered not banned on that board.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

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