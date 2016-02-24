## Add files

### Request

```
/action/addFiles
```

### Fields

#### boardName

Name of the board of the target post.

#### postNumber

Number of the target post.

#### file_\<id\>

File. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files with no data (zero size) are ignored.

#### file_url_\<id\>

File URL. Optional on some boards. ```<id>``` should be unique and correspond to the ```file_<id>_rating``` field. Files specified by URLs will be downloaded on the server side. Files with no data (zero size) are ignored.

#### file_\<id\>_rating

Value: ```SFW```|```R-15```|```R-18```|```R-18G```. Optional. Defaults to ```SFW```. ```<id>``` must correspond to the ```file_<id>``` or ```file_url_<id>``` field.

#### password

This field is used to add files to a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Adds specified files to the target post if total post count does not exceed the maximum file count for the board.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Edit audio tags

**Note:** This request will only succeed if the target file is an audio file (mime type is ```audio/*```).

### Request

```
/action/editAudioTags
```

### Fields

#### fileName

Name of the file.

#### album

Track album.

#### artist

Track artist.

#### title

Track title.

#### year

Track release year.

#### password

This field is used to edit audio tags of a post if ```hashpass``` is not specified (either for the request or for the post).

### Effect

Changes the specified audio file's tags.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete file

### Request

```
/action/deleteFile
```

### Fields

#### fileName

Name of the file to delete.

#### password

This field is used to delete a file if ```hashpass``` is not specified (either for the request or for the corresponding post).

### Effect

Deletes the specified file. If the corresponding post text is null and there are no other files attached to the post, the operation will fail.

### Result

Returns an object with short post description (```boardName```, ```threadNumber``` and ```postNumber``` fields).

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.