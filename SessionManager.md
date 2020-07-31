## SessionManager

Manage the sessions created on the application.

### Init session 
```php
use advanced\session\SessionManager;

SessionManager::init();
```

### Get session by name.
```php
use advanced\session\SessionManager;

SessionManager::get("data");
```

### Get first session/cookie that appears.
```php
use advanced\session\SessionManager;

SessionManager::getFromSessionOrCookie("data");
```

### Set session by name.
```php
use advanced\session\SessionManager;

SessionManager::set("data", "value");
```

### Set session by array.
```php
use advanced\session\SessionManager;

SessionManager::setByArray([
    "name" => "value",
    "name2" => "value2"
], "value");
```

### Delete session by name.
```php
use advanced\session\SessionManager;

SessionManager::delete("data");
```

### Delete session by array.
```php
use advanced\session\SessionManager;

SessionManager::deleteByArray(["data", "data1"]);
```

### Destroy sessions.
```php
use advanced\session\SessionManager;

SessionManager::destroy();
```
