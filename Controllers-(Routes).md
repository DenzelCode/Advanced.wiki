### Create primary routes

**What are the primary routes?** Are routes that have no suffix before the method, for example, if you create a method testing() in the class, the method will be accessible with no suffix before the method for example 

`public function testing(string $method = Router::GET) stands for "/testing"`

To create primary routes you will need to create a file named **mainController.php** on **/project/controllers/mainController.php** and create a class named **mainController** within the file extending the class **advanced\controllers\Controller**

```php
<?php 

namespace project\controllers;

use advanced\controllers\Controller;
use advanced\http\router\Request;

/**
* mainController class
*/
class mainController extends Controller {

    public function index(string $method = Request::ALL) : string {
        return "First route";
    }

    public function test(string $method = Request::GET) : string {
        return "Second route route";
    }

    public function error404(string $method = Request::ALL) : string {
        return "Error 404";
    }
}

```

Now test the routes by accessing these URLs:
```
"/" or "/index" (stands for /index)
"/test" 
"/whateverUrlThatDoesntExist" (Every URL that doesn't exists will stand for error 404)
```

### Create secondary routes

**What are the secondary routes?**  There are routes that are always with a suffix before the method, for example if the Class of the Controller is named **secondaryController**, /secondary will be the suffix of   all the routes within the class.

To create secondary routes you will need to create a file named **secondaryController.php** on **/project/controllers/secondaryController.php** and create a class named **secondaryController** within the file extending the class **advanced\controllers\Controller**

```php
<?php 

namespace project\controllers;

use advanced\controllers\Controller;
use advanced\http\router\Request;

/**
* secondaryController class
*/
class secondaryController extends Controller {

    public function index(string $method = Request::ALL) : string {
        return "Testing";
    }

    public function testing(string $method = Request::GET) : string {
        return "Testing URL";
    }

    public function say(string $method = Request::GET, string $words = "Hello world") : string {
        return $words;
    }
}

```

Now test the routes by accessing these URLs:
```
"/secondary" or "/secondary/index"
"/secondary/say" or "/secondary/say/WhateverTextYouWannaPut" 
"/secondary/testing"
```

### Method type
Method type is changeable, if you wanna change it you can change `Request::GET` into the method that you wanna use, either a string or a Request constant.

Examples:
This one only will work if method is GET.
```php
public function testing(string $method = Request::GET) : string {
    return "Testing URL";
}
```

This one only will work if method is POST.
```php
public function testing(string $method = Request::POST) : string {
    return "Testing URL";
}
```

This one will work on all method cases.
```php
public function testing(string $method = Request::ALL) : string {
    return "Testing URL";
}
```

This one will only work if the method is either GET or POST.
```php
public function testing(string $method = "get|post") : string {
    return "Testing URL";
}
```