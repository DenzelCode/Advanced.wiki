## Initialize

### THIS IS NOT A GOOD PRACTICE ANYMORE AND DISCONTINUED YOU SHOULD USE THE NEW IMPLEMENTATION OF MYSQL CONNECTION [CLICK HERE](MySQL-Database)

Advanced uses **PDO** as a MySQL connection provider.

To get started with the Database, you got to have a **MySQL Server** running, then we have to open the **/project/Project.php** file and add the following code into the **init** method.

```php
try {
    // Initialize database
    $database = new Database($host, $port, $username, $password, $database);

    self::setDatabase($database);
} catch (DatabaseException $e) {
    die($e->getMessage());
}
```

Then it'll update the Bootstrap::getDatabase() method and you will be able to access the database from that method and Project::getDatabase().

Now we are able to use our database all around the project.

### Creating a table
Create a table with the columns in the array
```php
$database = Project::getDatabase();

$database->setTable("names")->create([
    "id" => 'int(11) PRIMARY KEY AUTO_INCREMENT',
    "name" => "varchar(255)"
]);
```

### Add columns
Add columns into a table
```php
$database = Project::getDatabase();

$add = $database->setTable("names")->addColumns([
    'middle' => 'varchar(255)',
    "last" => "varchar(255)"
]);

if ($add) {
    echo "Columns added";
} else {
    echo "Columns coudn't be added";
}
```

### Drop columns
Delete columns from a table
```php
$database = Project::getDatabase();

$drop = $database->setTable("names")->dropColumns(["middle", "last"]);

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
    var_dump($name);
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
], "WHERE name = ?", ["Denzel"]);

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

$delete = $database->setTable("names")->delete("WHERE name = ?", ["Denzel"]);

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

### Modify table
This method add columns into the tables if they are not in the table and modify columns if they already exists.
```php
$database = Project::getDatabase();

try {
    $import = $database->modify([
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
$database = Project::getDatabase();

try {
    $database->setup(new Config(Database::getConfigPath()));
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