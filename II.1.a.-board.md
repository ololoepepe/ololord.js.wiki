#### Contents

* [[board.archiveLimit|II.1.a. board#boardarchivelimit]]
* [[board.bumpLimit|II.1.a. board#boardbumplimit]]
* [[board.captchaEnabled|II.1.a. board#boardcaptchaenabled]]
* [[board.captchaQuota|II.1.a. board#boardcaptchaquota]]
* [[board.enabled|II.1.a. board#boardenabled]]
* [[board.hidden|II.1.a. board#boardhidden]]
* [[board.launchDate|II.1.a. board#boardlaunchdate]]
* [[board.markupElements|II.1.a. board#boardmarkupelements]]
* [[board.maxEmailLength|II.1.a. board#boardmaxemaillength]]
* [[board.maxFileCount|II.1.a. board#boardmaxfilecount]]
* [[board.maxFileSize|II.1.a. board#boardmaxfilesize]]
* [[board.maxLastPosts|II.1.a. board#boardmaxlastposts]]
* [[board.maxNameLength|II.1.a. board#boardmaxnamelength]]
* [[board.maxPasswordLength|II.1.a. board#boardmaxpasswordlength]]
* [[board.maxSubjectLength|II.1.a. board#boardmaxsubjectlength]]
* [[board.postingEnabled|II.1.a. board#boardpostingenabled]]
* [[board.postLimit|II.1.a. board#boardpostlimit]]
* [[board.showWhois|II.1.a. board#boardshowwhois]]
* [[board.supportedCaptchaEngines|II.1.a. board#boardsupportedcaptchaengines]]
* [[board.supportedFileTypes|II.1.a. board#boardsupportedfiletypes]]
* [[board.threadLimit|II.1.a. board#boardthreadlimit]]
* [[board.threadsPerPage|II.1.a. board#boardthreadsperpage]]

#### Options

##### `board.archiveLimit`

Maximum threads to keep in a thread archive. One can not create new posts in archived threads, nor can one edit the posts in them.

Default: `0`.

##### `board.bumpLimit`

Maximum number of posts, after reaching which a thread no longer gets bumped (lifted up in the thread list) on a new post. Not to be confused with post limit.

Default: `500`.

##### `board.captchaEnabled`

Determines if captcha is enabled on the board.

Defaults to `true`.

**Note:** Unlike other options, this one does not overwrite global board settings. If the captcha is disabled globally, it will be disabled on any board, even if it is explicitly enabled for a specific board.

##### `board.captchaQuota`

Determines how many additional posts a user may leave having solved one captcha.

Defaults to `0` (each post requires solving a captcha).

##### `board.enabled`

Determines if a board is enabled. If a board is disabled, it will not be accessible neither from a browser, nor with server commands.

Boards are enabled by default.

##### `board.hidden`

Determines if a board is hidden. Hidden boards are accessible from the browser and with server commands, but they are not shown in the navigation bar.

Boards are not hidden by default.

##### `board.launchDate`

Board launch date. Used to calculate posting speed. Must be specified in the ISO format: `YYYY-MM-DDThh:mm:ss`. Example: `2015-02-12T21:00:00`.

##### `board.markupElements`

##### `board.maxEmailLength`

##### `board.maxFileCount`

##### `board.maxFileSize`

##### `board.maxLastPosts`

##### `board.maxNameLength`

##### `board.maxPasswordLength`

##### `board.maxSubjectLength`

##### `board.postingEnabled`

##### `board.postLimit`


Maximum number of posts a thread may contain. One can not create new posts in a thread that has reached the post limit. Not to be confused with bump limit.

Default: `1000`.

##### `board.showWhois`

Determines if the geolocation information is shown for the posts on a board.

By default geolocation information is not shown, but it is stored in the database, so you may enable/disable this option at any time.

This is how it looks like:

![Geolocation info](img/geolocation-info.png)

##### `board.supportedCaptchaEngines`

An adday of captcha engine identifiers. The user must solve a captcha corresponding to one of the captcha engines specified in the array to be able to create a post.

Default: identifiers all captcha engines loaded at application startup.

See also: [[II.6.h. Captcha engines|II.6.h. Captcha engines]]

##### `board.supportedFileTypes`

An array of MIME-types. Only the files which MIME-type match one from within the array can be attached to the post.

Default:

```
[
    "application/ogg",
    "application/pdf",
    "audio/mpeg",
    "audio/ogg",
    "audio/wav",
    "image/gif",
    "image/jpeg",
    "image/png",
    "video/mp4",
    "video/ogg",
    "video/webm"
]
```

##### `board.threadLimit`

Maximum number of threads per board. If the limit is reached and a new thread is created, the last thread is deleted or moved to the archive (if it is enabled).

Default: `200`.

##### `board.threadsPerPage`

Amount of threads that are shown on a single board page.

Default: `20`.

#### Overwriting global board settings for a specific board

Besides global board options, you may specify options for each board separately. These options will overwrite global board settings (except for the `board.captchaEnabled` option).

Example:

```
{
    "board": {
        "postLimit": 2000,
        "b": {
            "postLimit": 1500
        }
    }
}
```

In the example above, the post limit is set to `2000` for all boards, except /b/, for which the limit is set to `1500`.