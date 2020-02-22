## Config

We created a system in which is easier for you to get data dynamically or statically provided by JSON or other types of files.

### Initialize config

You must import this namespace `use advanced\config\Config;`;

```php
use advanced\config\Config;

$config = new Config(Project::getConfigPath());
```

### Set data and save
```php
use advanced\config\Config;

$config = new Config(Project::getConfigPath());

$config->set("testing.project", "Save")->save();
```

### Get data (The second argument is a default value if it is null)
```php
use advanced\config\Config;

$config = new Config(Project::getConfigPath());

echo $config->get("testing.project", "Is null");
```

### Delete data and save
```php
use advanced\config\Config;

$config = new Config(Project::getConfigPath());

$config->delete("testing.project")->save();
```

### Set data and save if modified
```php
use advanced\config\Config;

$config = new Config(Project::getConfigPath());

$config->set("testing.project", "Test")->saveIfModified();
```