| Key name                      | Value structure           | Type      |
| ----------------------------- | ------------------------- | --------- |
| postCounters                  | {\<bn\>    |   -> <pn>}      | HASH      |
| threads:<bn>                  | {<tn>       -> JSON(...)} | HASH-M    |
| archivedThreads:<bn>          | {<tn>       -> JSON(...)} | HASH-M    |
| threadUpdateTimes:<bn>        | {<tn>       -> <time>}    | HASH-M    |
| threadPostNumbers:<bn>:<tn>   | [<pn>]                    | SET-M     |
| threadsPlannedForDeletion     | [<bn>:<tn>]               | SET       |
| posts                         | {<bn>:<pn>  -> JSON(...)} | HASH      |
| referencedPosts:<bn>:<pn>     | {<bn>:<pn>  -> JSON(...)} | HASH-M    |
| referringPosts:<bn>:<pn>      | {<bn>:<pn>  -> JSON(...)} | HASH-M    |
| postFileInfoNames:<bn>:<pn>   | [<fn>]                    | SET-M     |
| postExtraData                 | {<bn>:<pn>  -> JSON}      | HASH      |
| fileInfos                     | {<fn>       -> JSON(...)} | HASH      |
| fileHashes                    | {<hash>     -> JSON(...)} | HASH      |
| fileHashesExtra               | {<hash>     -> JSON(...)} | HASH      |
| postSearchIndex:<token>       | [JSON(...)]               | SET-M     |
| voteUsers:<pn>                | [<ip>]                    | SET-M     |
| voteVariantUsers:<pn>:<id>    | [<ip>]                    | SET-M     |
| postsPlannedForDeletion       | [<bn>:<pn>]               | SET       |
| captchaQuotas                 | {<bn>:<ip>  -> <quota>}   | HASH      |
| registeredUsers               | {<hashpass> -> JSON(...)} | HASH      |
| registeredUserHashes          | {<ip>       -> <hash>}    | HASH      |
| userPostNumbers:<ip>:<bn>     | [<pn>]                    | SET-M     |
| userBans:<ip>:<bn>            | JSON(...)                 | KEY-M     |
| chats:<hash>                  | [<bn>:<pn>]               | HASH-M    |
| chat:<bn>:<pn>                | [JSON(...)]               | ZSET-M    |

____________________________
ZSET    - ordered set
SET-M   - multi-set (using multiple keys)
HASH-M  - multi-hash (using multiple keys)
ZSET-M  - ordered multi-set (using multiple keys)