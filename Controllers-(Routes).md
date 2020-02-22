### Create primary routes

**What are the primary routes?** Are routes that have no suffix before the method, for example, if you create a method testing() in the class, the method will be accessible with no suffix before the method for example 

`public function testing(string $method = Router::GET) = "/testing"`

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

    public function index(string $method = Request::GENERAL) : string {
        return "First route";
    }

    public function test(string $method = Request::GET) : string {
        return "Second route route";
    }

    public function error404(string $method = Request::GENERAL) : string {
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

**What are the secondary routes?**  There are routes that are always with a suffix

To create secondary routes you will need to create a file named **secondaryController.php** on **/project/controllers/mainController.php** and create a class named **mainController** within the file extending the class **advanced\controllers\Controller**

```php
<?php 

namespace project\controllers;

use advanced\controllers\Controller;
use advanced\http\router\Request;

/**
* mainController class
*/
class mainController extends Controller {

    public function index(string $method = Request::GENERAL) : string {
        return "First route";
    }

    public function test(string $method = Request::GENERAL) : string {
        return "Second route route";
    }

    public function error404(string $method = Request::GENERAL) : string {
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