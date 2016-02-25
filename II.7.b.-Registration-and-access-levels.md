#### How to register a user

To register a user, you have to be logged in, and your access level must be `SUPERUSER`.

You have to go to `/manage.html` page, select `Users` tab, and click `New user...`. Then, you should enter a password or a password SHA-1 hash (recognized automatically), select access levels on each board, and optionally specify a list of IP addresses. These addresses are used to prevent the deletion of user posts by another user (accidentally or intentionally). Adter specifying all information, you have to click "Confirm". To set the same access levels for all boards, select access level at the very last row of the table and click "All" button in the first column of the row. You may also remove an existing user with the corresponding button. See the example below:

![Registering a user](img/management-page-users.png)

#### Access levels

Users of different access levels have the following privileges:

##### `USER`

* May 