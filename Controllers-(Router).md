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
The method type is the method that is the URL going to be accessible with.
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

### Method arguments
Method arguments are the arguments that are passed to the method through the URL, for example, **/testing/firstArgument/secondArgument/thirdArgument** and infinitely amount of arguments you wanna add.

The argument takes place of the variable of the position that it was declared on the URL **(It will never use the $method var)**.

Examples:
**All the arguments MUST be declared after the $method var**
```php
public function testing(string $method = Request::GET, string $argumentName) : string {
    return "Argument passed: {$argumentName}";
}
```

You can also add a default value to the arguments.
```php
public function testing(string $method = Request::GET, string $argumentName = "Default value") : string {
    return "Argument passed: {$argumentName}";
}
```

You can add an infinite amount of arguments into a method, it is valid, you can either declare it's type or leaves it without a type.
```php
public function testing(string $method = Request::GET, $argument, string $secondArgument = "Default value", string $thirdArgument = "Default value") : string {
    return "{$argument}, {$secondArgument}, {$thirdArgument}";
}
```

### Extra
You can also declare a method without a returning type
```php
public function testing(string $method = Request::GET, string $argumentName = "Testing") {
    echo "Test";

    return "Argument passed: {$argumentName}";
}
```