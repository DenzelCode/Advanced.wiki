## User / Authentication

We created a system in which is easier for you to get users registered/authenticated into your application.
Every user is identified as an object [advanced\user\User](https://github.com/DenzelCode/Advanced/blob/master/micro-advanced/user/User.php) (or the user Implementation selected).

[advanced\user\IUser](https://github.com/DenzelCode/Advanced/blob/master/micro-advanced/user/IUser.php)
 |
 |
[advanced\user\AbstractUser](https://github.com/DenzelCode/Advanced/blob/master/micro-advanced/user/AbstractUser.php)
 |
 |
[advanced\user\User](https://github.com/DenzelCode/Advanced/blob/master/micro-advanced/user/User.php)

### Get user by username
```php
use advanced\Bootstrap;

$user = Bootstrap::getUsersFactory()->getUser("DenzelCode");

if ($user) {
    echo "User does not exist";
} else {
    echo "{$user->getName()} found on the database";
}
```