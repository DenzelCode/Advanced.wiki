## Initialize

Advanced uses **PDO** as a MySQL connection provider.

To get started with Advanced MySQL, you gotta have a **MySQL Server** running, then we have to open the **/project/Project.php** file and add the following code into **init()**.

```php
use advanced\data\sql\MySQL;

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

$sql->create()->table("names")->create([
    'id' => 'int(11) PRIMARY KEY AUTO_INCREMENT',
    "name" => "varchar(255)"
])->execute();
```

### Add columns
Add columns into a table
```php
use project\Project;

$sql = Project::getSQL();

$add = $sql->addColumns()->table("names")->columns([
    'middle' => 'varchar(255)',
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

$drop = $sql->dropColumns->table("names")->columns(["middle", "last"]);

if ($drop) {
    echo "Columns dropped";
} else {
    echo "Columns coudn't be dropped";
}
```

### Drop a table
Delete the table
```php
$database = Project::getDatabase();

$database->setTable("names")->drop();
```

### Truncate a table
Delete all data from the table
```php
$database = Project::getDatabase();

$database->setTable("names")->truncate();
```

### Select a table
Regular selection:
```php
$database = Project::getDatabase();

$select = $database->setTable("names")->select(['id', 'name']);

$names = $select->fetchAll();

foreach ($names as $name) {
    echo "{$name}<br>";
}
```

Select with where:
```php
$database = Project::getDatabase();

$filteredId = 5;
$filteredName = "Denzel"

$select = $database->setTable("names")->select(['*'], "WHERE id = ? AND name = ?", [$filteredId, $filteredName]);

$data = $select->fetch();

echo $data['name'];
```

### Insert data
Insert data into a table
```php
$database = Project::getDatabase();

$insert = $database->setTable("names")->insert([
    "name" => "Denzel"
]);

if ($insert) {
    echo "Name inserted";
} else {
    echo "Name coudn't be inserted";
}
```

### Update data
Modify data from a table
```php
$database = Project::getDatabase();

$update = $database->setTable("names")->update([
    "name" => "Code"
], "WHERE name = ?, ["Denzel"]);

if ($update) {
    echo "Name updated";
} else {
    echo "Name coudn't be updated";
}
```

### Delete data
Delete data from a table
```php
$database = Project::getDatabase();

$delete = $database->setTable("names")->delete("WHERE name = ?, ["Denzel"]);

if ($delete) {
    echo "Name deleted";
} else {
    echo "Name coudn't be deleted";
}
```

### Import table
This method creates all the tables listed if they not exist
```php
$database = Project::getDatabase();

try {
    $import = $database->import([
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

### Update import table
This method add columns into the tables if they are not in the table
```php
$database = Project::getDatabase();

try {
    $import = $database->updateImport([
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

### Update import table
This method add columns into the tables if they are not in the table
```php
try {
    $database->setup(new Config(Database::getConfigPath()));
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```