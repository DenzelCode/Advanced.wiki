## Get started

To get started it's easy, you just have to have an apache server started, or a server that runs PHP, for example, **XAMPP** or **IIS**, then install advanced using the command line:

Composer:

```
mkdir new-folder

cd new-folder

composer create-project denzelcode/advanced .

cd project/public

php -S localhost:8000
```

**THIS IS IMPORTANT**
If Advanced file system is not working properly remember to add writing and reading permissions to the directory where you want to install the framework!

Linux/Mac OS (Unix):

```
sudo chmod -R 777 new-folder
```

Windows:

```
CACLS new-folder /e /p Everyone:R
CACLS new-folder /e /p Everyone:W
```

## Welcome to the Advanced family
Now you have Advanced Micro Framework set up into your server, now we have to set up your project, firs, create a file named **Project.php** on **/project/Project.php**, creating a class in it named **Project** extending the class **advanced\project\Project**.

```php
<?php 

namespace project;

use advanced\project\Project as BaseProject;

/**
* Project class
*/
class Project extends BaseProject {

    public function init() : void {
        self::initRouter();
    }

    public function getName(): string {
        return "Project Name";
    }
}
```

Now that we have it set up, we can process into creating our first controller/router, create a file named **mainController.php** on **/project/controllers/mainController.php** and create a class named **mainController** extending the class **advanced\controllers\Controller** (this will allow you to create routes from the root URL.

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
        return "First Advanced project";
    }

    public function testing(string $method = Request::GET, string $argument = "default value") : string {
        return "Testing URL: {$argument}";
    }

    public function error404(string $method = Request::GENERAL) : string {
        return "Error 404";
    }
}

```
Now we can access the main "/" URL and get this:
![Main page](https://i.imgur.com/mkPLAtw.png)
"/nonExistingURL" and get this:
![404](https://i.imgur.com/9FPr1Gh.png)
"/testing" and get this:
![testing](https://i.imgur.com/6M2CumM.png)
"/testing/DenzelCode" and get this:
![testing DenzelCode](https://i.imgur.com/oJ8V269.png)

That's it! that easy was to create a project in Advanced, now continue reading the documentation and learn how to use Advanced professionally!