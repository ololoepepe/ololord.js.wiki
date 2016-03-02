#### Schema

##### `postCounters`

Post counters for each board.

Type: hash.

Key: board name.

Value: last post number on the board.

##### `threads:<boardName>`

Thread information for each thread on each board.

Type: multiple hashes. `<boardName>` is the additional part of the key.

Key: thread number.

Value: Stringified JSON. Fields:

* `archived` Determines if the thread is archived. Must be `false`.
* `boardName` The thread's board name.
* `closed` Determines if the thread is closed. Possible values: `true`/`false`.
* `createdAt` Thread creation date and time in ISO format.
* `fixed` Determines if the thread is fixed. Possible values: `true`/`false`.
* `number` The number of the thread.
* `user` Thread author information. An `object`.
 + `hashpass` User hashpass (hex representation of a SHA-1 hash). May be `null`.
 + `ip` IP-address of the user in normalized IPv6 form.
 + `level` User access level. `"SUPERUSER"`, `"ADMIN"`, `"MODER"`, `"USER"`, or `null`.
 + `password` Hashed (SHA-1) user password. May be `null`.
* `unbumpable Determines if the thread is unbumpable. Possible values: `true`/`false`.

##### `archivedThreads:<boardName>`

Archived thread information for each archived thread on each board.

Type: multiple hashes. `<boardName>` is the additional part of the key.

Key: thread number.

Value: Stringified JSON. Fields:

* `archived` Determines if the thread is archived. Must be `true`.
* `boardName` The thread's board name.
* `closed` Determines if the thread is closed. Possible values: `true`/`false`.
* `createdAt` Thread creation date and time in ISO format.
* `fixed` Determines if the thread is fixed. Possible values: `true`/`false`.
* `number` The number of the thread.
* `user` Thread author information. An `object`.
 + `hashpass` User hashpass (hex representation of a SHA-1 hash). May be `null`.
 + `ip` IP-address of the user in normalized IPv6 form.
 + `level` User access level. `"SUPERUSER"`, `"ADMIN"`, `"MODER"`, `"USER"`, or `null`.
 + `password` Hashed (SHA-1) user password. May be `null`.
* `unbumpable Determines if the thread is unbumpable. Possible values: `true`/`false`.

##### `threadUpdateTimes:<boardName>`

Last thread update time for each thread (both archived and not archived) on each board. **Hint:** A thread is updated on new post if it has not reached the bump limit.

Type: multiple hashes. `<boardName>` is the additional part of the key.

Key: thread number.

Value: Thread last update date and time in ISO format.

##### `threadPostNumbers:<boardName>:<threadNumber>`

A list of post numbers for each thread (both archived and not archived) on each board.

Type: multiple unordered sets. `<boardName>` and `<threadNumber>` are the additional parts of the key.

Values: Numbers of the posts in the thread.

##### `threadsPlannedForDeletion`

A list of threads planned for deletion on each board. **Note:** Used for debug and error recovery if thread deletion fails.

Type: Unordered set.

Values: A combination of thread board name and number separated by a semicolon (`<boardName>:<threadNumber>`).

##### `posts`

Post map for each thread (both archived and not archived) on each board.

Type: Hash.

Key: A combination of post board name and number separated by a semicolon (`<boardName>:<postNumber>`).

Value: Stringified JSON. Fields:

* ``

##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``
##### ``

#### Value types

* ```ZSET``` — ordered set
* ```SET-M``` — multi-set (using multiple keys)
* ```HASH-M``` — multi-hash (using multiple keys)
* ```ZSET-M``` — ordered multi-set (using multiple keys)

**Note:** Refer to http://redis.io/topics/data-types