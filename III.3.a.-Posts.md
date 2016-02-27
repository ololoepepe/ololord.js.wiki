## Create post

### Request

```
/action/createPost
```

See [[Create thread|Server API#create thread]] for details. The only difference is that a ```threadNumber``` field must be present, specifying the thread to add post to, and it is not required to attach a file. ```signAsOp``` mark will only be added to the post if the client IP is equal to the IP of the user who created the thread (OP).

### Effect

Creates a new post in the specified thread on the specified board.

### Result

Returns an object with short post description (```boardName``` and ```postNumber``` fields).

### Error

On any error returns an error object See [[Error object|Server API#error object]] for details.



## Edit post

**For moderators and administrators only.**

```
/action/editPost
```

See [[Create post|Server API#create post]] for details.

### Additional fields compared to [[Create post|Server API#create post]]

#### postNumber

The number of a post to edit.

### Removed fields compared to [[Create post|Server API#create post]]

* ```file_<id>```
* ```file_url_<id>```
* ```file_<id>_rating```
* ```fileHashes```
* ```file```
* ```captchaEngine```
* ```signAsOp```
* ```tripcode```

#### password

This field is used to edit a post if ```hashpass``` is not specified (either for the request or for the post).

**Note:** users with access level ```MODER``` and higher may edit posts of the users with access level lower then their own.

### Result

Returns an object with short post description (```boardName``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete post

### Request

```
/action/deletePost
```

### Fields

#### boardName

Name of the board of the target post.

#### postNumber

Numbr of the target post.

#### password

This field is used to delete a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Deletes the specified post. If a post is the first post in a thread, deletes entire thread.

### Result

Returns an object with short thread description (```boardName``` and ```threadNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.