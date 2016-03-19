##### Add a file or directory

```
/action/superuserAddFile
```

Adds a file or directory to the application's root directory or subdirectory. Returns an empty object.

**Note:** Your access level must be `SUPERUSER`.

The required fields are:

* `dir` The directory to add a new entity to.
* `fileName` The name of the file or directory.

The optional fields are:

* `isDir` If specified and the value is `"true"` (a `string`), a directory is created. Otherwise, a file is created.

File content may be specified. You need to attach a file to do this. File form field name is not sufficient (typically it is `file`).

Example:

```
/action/superuserAddFile { dir=./boards&fileName=test.js }

{}
```

On any error, an error object is returned.

```
/action/superuserAddFile { dir=./config.json&fileName=test.js }

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "Not a directory"
}
```

##### Edit file content

```
/action/superuserEditFile
```

Edits file content. Returns an empty object.

**Note:** Your access level must be `SUPERUSER`.

The required fields are:

* `fileName` The name of the file to edit.
* `content` The new file content (a `string`).

Example:

```
/action/superuserEditFile { fileName=./boards/test.js&content={} }

{}
```

On any error, an error object is returned.

```
/action/superuserEditFile { fileName=./boards&content={} }

{
    "title": "Error",
    "errorMessage": "Error",
    "errorDescription": "Not a file"
}
```

##### Rename a file or directory

```
/action/superuserRenameFile
```

Renames a file or a directory. Returns an empty object.

**Note:** Your access level must be `SUPERUSER`.

The required fields are:

* `oldFileName` The name of the file or directory.
* `fileName` The new name of the file or directory.

Example:

```
/action/superuserRenameFile { oldFileName=./boards/test.js&fileName=production.js }

{}
```

On any error, an error object is returned.

##### Delete a file or directory

```
/action/superuserDeleteFile
```

Deletes a file or a directory. Returns an empty object.

**Note:** Your access level must be `SUPERUSER`.

The required fields are:

* `fileName` The name of the file or directory to delete.

Example:

```
/action/superuserDeleteFile { fileName=./boards/test.js }

{}
```

On any error, an error object is returned.