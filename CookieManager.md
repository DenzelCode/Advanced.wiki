## CookieManager

Manage cookies of the application.

### Get cookie by name.
```php
use advanced\session\CookieManager;

CookieManager::get("data");
```

### Get first session/cookie that appears.
```php
use advanced\session\CookieManager;

CookieManager::getFromSessionOrCookie("data");
```

### Set cookie by name.
```php
use advanced\session\CookieManager;

CookieManager::set("data", "value");
```

### Set cookie by array.
```php
use advanced\session\CookieManager;

CookieManager::setByArray([
    "name" => "value",
    "name2" => "value2"
]);
```

### Delete cookie by name.
```php
use advanced\session\CookieManager;

CookieManager::delete("data");
```

### Delete cookies by array.
```php
use advanced\session\CookieManager;

CookieManager::deleteByArray(["data", "data1"]);
```