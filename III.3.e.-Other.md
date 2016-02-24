## Send private chat message

```
/action/sendChatMessage
```

### Fields

#### boardName

Name of the board of the target user's post.

#### postNumber

Number of the target user's post.

#### text

Text of the message.

### Effect

Adds the message to the chat identified by ```boardName``` and ```postNumber```.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Delete private chat messages

```
/action/deleteChatMessages
```

### Fields

#### boardName

Name of the board of the target user's post.

#### postNumber

Number of the target user's post.

### Effect

Detaches the the chat identified by ```boardName``` and ```postNumber``` from the user. Messages are **NOT** deleted and will be accessible by the interlocutor. This action does **NOT** prevent the user from receiving messages with the specified chat identifier if the interlocutor sends one again.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Set synchronization data

```
/action/synchronize
```

### Fields

#### key

A key used to retrieve the data.

#### data

The data itself. Must be a stringified JSON.

### Effect

Stores user synchronization data (browser localStorage and cookies content) on the server to synchronize with other devices.

**Note:** By default, the data is deleted within 5 minutes after being stored.

### Result

Returns an empty object.

### Error

On any error returns an error object. See [[Error object|Server API#error object]] for details.

## Search for posts

```
/action/search
```

### Fields

#### query

Search query.

* ```+word``` — post must contain the word
* ```-word``` — post must NOT contain the word
* ```word``` — post may contain the word
* ```"two words"``` — phrase treated as an integral word

#### boardName

Name of the board where to search for posts. Use ```*``` to search on all boards.

### Effect

Searches for posts with the text/subject satisfying the search query.

### Result

Returns an object containing found posts. Queried words are highlighted.

### Result exmaple

```
{
    "searchQuery": "word",
    "searchBoard": "b",
    "searchResults": [
        {
            "boardName": "b",
            "postNumber": 31194,
            "threadNumber": 7770,
            "subject": "root",
            "text": "ome text <b><font color=\"red\">word</font></b> more text"
        }
    ]
}
```