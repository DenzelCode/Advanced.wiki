## Initialize

Advanced uses **PDO** as a MySQL connection provider.

To get started with Advanced MySQL, you gotta have a **MySQL Server** running, then we have to open the **/project/Project.php** file and add the following code into **init()**.

```php
use advanced\data\sql\MySQL;
use advanced\exceptions\DatabaseException;

try {
    // Initialize database
    $sql = new MySQL($host, $port, $username, $password, $database);

    self::setSQL($sql);
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```

Then it'll make Bootstrap::getSQL() and Project::getSQL() return the MySQL connection that you instanced so you can access it by both of the methods.

Now we are able to use our MySQL all around the project.

### Creating a table
Create a table with the columns in the array
```php
use project\Project;

$sql = Project::getSQL();

$sql->table("names")->create()->columns([
    "id" => "int(11) PRIMARY KEY AUTO_INCREMENT",
    "name" => "varchar(255)"
])->execute();
```

### Add columns
Add columns into a table
```php
use project\Project;

$sql = Project::getSQL();

$add = $sql->table("names")->addColumns()->columns([
    "middle" => "varchar(255)",
    "last" => "varchar(255)"
])->execute();

if ($add) {
    echo "Columns added";
} else {
    echo "Columns coudn't be added";
}
```

### Drop columns
Delete columns from a table
```php
use project\Project;

$sql = Project::getSQL();

$drop = $sql->table("names")->dropColumns()->columns(["middle", "last"])->execute();

if ($drop) {
    echo "Columns dropped";
} else {
    echo "Columns coudn't be dropped";
}
```

### Drop a table
Delete the table
```php
use project\Project;

$sql = Project::getSQL();

$drop = $sql->table("names")->drop()->execute();

if ($drop) {
    echo "Table dropped";
} else {
    echo "Table coudn't be dropped";
}
```

### Truncate a table
Delete all data from the table
```php
use project\Project;

$sql = Project::getSQL();

$truncate = $sql->table("names")->truncate()->execute();

if ($truncate) {
    echo "Table emptied";
} else {
    echo "Table coudn't be emptied";
}
```

### Select a table
Select with '*' as columns:
```php
use project\Project;

$sql = Project::getSQL();

$names = $sql->table("names")->select()->fetchAll();

foreach ($names as $name) {
    var_dump($name);
}
```

Select especific columns:
```php
use project\Project;

$sql = Project::getSQL();

$names = $sql->table("names")->select()->columns(["id", "name"])->fetchAll();

foreach ($names as $name) {
    var_dump($name);
}
```

Select with where:
```php
use project\Project;

$sql = Project::getSQL();

$filteredId = 5;
$filteredName = "Denzel"

$data = $sql->table("names")->select()->where("id = ? and name = ?", [$filteredId, $filteredName])->fetch();

echo $data["name"];
```

Select with join:
```php
use project\Project;

$sql = Project::getSQL();

$values = $sql->table("left_table")->select()->join("right_table")->on("left_table.id = right_table.left_id")->fetchAll();

foreach ($values as $value) {
    var_dump($value);
}
```

Select with inner join:
```php
use project\Project;

$sql = Project::getSQL();

$values = $sql->table("left_table")->select()->innerJoin("right_table")->on("left_table.id = right_table.left_id")->fetchAll();

foreach ($values as $value) {
    var_dump($value);
}
```

Select with left join:
```php
use project\Project;

$sql = Project::getSQL();

$values = $sql->table("left_table")->select()->leftJoin("right_table")->on("left_table.id = right_table.left_id")->fetchAll();

foreach ($values as $value) {
    var_dump($value);
}
```

Select with right join:
```php
use project\Project;

$sql = Project::getSQL();

$values = $sql->table("left_table")->select()->rightJoin("right_table")->on("left_table.id = right_table.left_id")->fetchAll();

foreach ($values as $value) {
    var_dump($value);
}
```

Select with full join:
```php
use project\Project;

$sql = Project::getSQL();

$values = $sql->table("left_table")->select()->fullJoin("right_table")->on("left_table.id = right_table.left_id")->fetchAll();

foreach ($values as $value) {
    var_dump($value);
}
```

### Insert data
Insert data into a table
```php
use project\Project;

$sql = Project::getSQL();

$insert = $sql->table("names")->insert()->fields([
    "name" => "Denzel",
    "middle" => "Code",
    "last" => "Advanced"
])->execute();

if ($insert) {
    echo "Name inserted";
} else {
    echo "Name coudn't be inserted";
}
```

### Update data
Modify data from a table
```php
use project\Project;
 
$sql = Project::getSQL();

$update = $sql->table("names")->update()->fields([
    "middle" => "Test",
    "last" => "Advanced"
])->where("name = ?", ["Denzel"])->execute();

if ($update) {
    echo "Name updated";
} else {
    echo "Name coudn't be updated";
}
```

### Delete data
Delete data from a table
```php
use project\Project;

$sql = Project::getSQL();

$delete = $sql->table("names")->delete()->where("name = ?", ["Denzel"]);

if ($delete) {
    echo "Name deleted";
} else {
    echo "Name coudn't be deleted";
}
```

### Import table
This method creates all the tables listed if they not exist
```php
use project\Project;

$sql = Project::getSQL();

try {
    $import = $sql->table("names")->import([
        "test" => [
            "id" => "int(11) PRIMARY KEY AUTO_INCREMENT",
            "name" => "text",
            "description" => "text",
            "timestamp" => "double(50, 0) DEFAULT 0"
        ],

        "test2" => [
            "id" => "int(11) PRIMARY KEY AUTO_INCREMENT",
            "name" => "text",
            "description" => "text",
            "timestamp" => "double(50, 0) DEFAULT 0"
        ]
    ]);
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```

### Modify table
This method adds columns into the tables if they are not in the table and modify columns if they already exists.
```php
use project\Project;

$sql = Project::getSQL();

try {
    $modify = $sql->table("names")->modify([
        "test" => [
            "new_column" => "varchar(255)"
        ],

        "test2" => [
            "new_column" => "varchar(255)"
        ]
    ]);
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```

### Setup database
This method add columns into the tables if they are not in and modify table if the column doesn't match.
```php
use project\Project;

$sql = Project::getSQL();

try {
    $sql->table("names")->setup(new Config(Database::getConfigPath()));
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```

Format for file **"project/resources/config/database.json"**:
```json
{
    "import": {
        "table": {
            "id": "int(11) PRIMARY KEY AUTO_INCREMENT",
            "name": "varchar(125)"
        }
    },
    "modify": {
        "table": {
            "column": "varchar(555)"
        }
    }
}
```