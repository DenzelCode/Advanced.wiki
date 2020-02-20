## Database (MySQL)

To get started with the Database, you got to have a **MySQL Server** running, then we have to open the **/project/Project.php** file and add the following code into the **init** method.

```php
        try {
            // Initialize database
            $database = new Database($host, $port, $username, $password, "database");

            self::setDatabase($database);
        } catch (DatabaseException $e) {
            die($e->getMessage());
        }
```

