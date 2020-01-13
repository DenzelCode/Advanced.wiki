## Get started

To get started it's easy, you just have to have an apache server started, or a server that runs PHP, for example, **XAMPP** or **IIS**, then just download and extract the source code from Advanced into the root directory of your server and that's it!

## Welcome to the Advanced family
Now you have Advanced Micro Framework set up into your server, now we have to set up your project, firs, create a file named **Project.php** on **/project/Project.php**, create a class in it 

```php
<?php 

namespace project;

use advanced\project\Project as BaseProject;

class Project extends BaseProject {

    public function init() : void {
        self::initRouter();
    }
}
```

Now that we have it set up, we can process into create our first controller/router, create a file named **mainController.php** on **/project/controllers/mainController.php**

