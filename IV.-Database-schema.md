#### Schema

| Key name                                  | Value key | Value value   | Type      |
| ----------------------------------------- | ----------|-------------- | --------- |
| postCounters                              | bn        | pn            | HASH      |
| threads:boardName                         | tn        | JSON(...)     | HASH-M    |
| archivedThreads:boardName                 | tn        | JSON(...)     | HASH-M    |
| threadUpdateTimes:boardName               | tn        | time          | HASH-M    |
| threadPostNumbers:boardName:threadName    |           | pn            | SET-M     |
| threadsPlannedForDeletion                 |           | bn:tn         | SET       |
| posts                                     | bn:pn     | JSON(...)     | HASH      |
| referencedPosts:boardName:postNumber      | bn:pn     | JSON(...)     | HASH-M    |
| referringPosts:boardName:postNumber       | bn:pn     | JSON(...)     | HASH-M    |
| postFileInfoNames:boardName:postNumber    |           | fn            | SET-M     |
| postExtraData                             | bn:pn     | JSON          | HASH      |
| fileInfos                                 | fn        | JSON(...)     | HASH      |
| fileHashes:hash                           |           | JSON(...)     | SET-M     |
| postSearchIndex:token                     |           | JSON(...)     | SET-M     |
| voteUsers:postNumber                      |           | IP            | SET-M     |
| voteVariantUsers:postNumber:ID            |           | IP            | SET-M     |
| postsPlannedForDeletion                   |           | bn:pn         | SET       |
| captchaQuotas                             | bn:IP     | quota         | HASH      |
| registeredUsers                           | hashpass  | JSON(...)     | HASH      |
| registeredUserHashes                      | IP        | hash          | HASH      |
| userPostNumbers:IP:boardName              |           | pn            | SET-M     |
| userBans:IP:boardName                     |           | JSON(...)     | KEY-M     |
| chats:hash                                |           | bn:pn         | HASH-M    |
| chat:boardName:postNumber                 |           | JSON(...)     | ZSET-M    |
| synchronizationData:key                   |           | JSON(...)     | SET-M     |
| deletedThreads                            |           | bn:tn         | SET       |

#### Value types

* ```ZSET``` — ordered set
* ```SET-M``` — multi-set (using multiple keys)
* ```HASH-M``` — multi-hash (using multiple keys)
* ```ZSET-M``` — ordered multi-set (using multiple keys)

**Note:** Refer to http://redis.io/topics/data-types