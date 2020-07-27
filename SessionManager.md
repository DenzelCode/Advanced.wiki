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

### Get cookie by name.
```php
use advanced\session\SessionManager;

SessionManager::get("data", true);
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

### Set cookie by name.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::set("data", "value", true);
```

### Set session by array.
```php
use advanced\session\SessionManager;

SessionManager::setByArray([
    "name" => "value",
    "name2" => "value2"
], "value");
```

### Set cookie by array.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::setByArray([
    "name" => "value",
    "name2" => "value2"
], "value", true);
```

### Delete session by name.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::delete("data");
```

### Delete cookie by name.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::delete("data", true);
```

### Delete session by array.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::deleteByArray(["data", "data1"]);
```

### Delete cookie by array.
```php
use advanced\session\SessionManager;

// The third parameter is a boolean that defines if is a cookie or not. Default: false
SessionManager::deleteByArray(["data", "data1"], true);
```

### Destroy sessions.
```php
use advanced\session\SessionManager;

SessionManager::destroy();
```
