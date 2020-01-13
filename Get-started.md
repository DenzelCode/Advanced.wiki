## Get started

To get started it's easy, you just have to have an apache server started, or a server that runs PHP, for example, **XAMPP** or **IIS**, then just download and extract the source code from Advanced into the root directory of your server and that's it!

## Welcome to the Advanced family
Now you have Advanced Micro Framework set up into your server, now we have to set up your project, firs, create a file named **Project.php** on **/project/Project.php**

```php
<?php 
/**
 * Advanced microFramework
 * -
 * @copyright Copyright (c) 2019 Advanced microFramework
 * @author    Advanced microFramework Team (Denzel Code, Soull Darknezz)
 */

namespace project;

use advanced\Bootstrap;
use advanced\project\Project as BaseProject;
use advanced\body\template\TemplateProvider;

class Project extends BaseProject {

    public function init() : void {
        // Setup config
        self::setConfig(Bootstrap::getConfig());

        // Set all elements on the web section of the config into all templates parameters
        // Example: {@name}, {@cdn}, etc.
        TemplateProvider::setParameters(self::getConfig()->get('web'));

        // Init router
        self::initRouter();
    }
}
```