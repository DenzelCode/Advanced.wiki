## Initialize

The MySQL instance used by Advanced is **PDO**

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
```php
$database = Project::getDatabase();

$database->setTable("names")->create([
    'id' => 'int(11) PRIMARY KEY AUTO_INCREMENT',
    "name" => "varchar(255)"
]);
```

### Add columns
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
```php
$database = Project::getDatabase();

$database->setTable("names")->drop();
```

### Truncate a table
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
```php
$database = Project::getDatabase();

$delete = $database->setTable("names")->delete("WHERE name = ?, ["Denzel"]);

if ($delete) {
    echo "Name deleted";
} else {
    echo "Name coudn't be deleted";
}
```