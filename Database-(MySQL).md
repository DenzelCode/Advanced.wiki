## Database (MySQL)

To get started with the Database, you got to have a **MySQL Server** running, then we have to open the **/project/Project.php** file and add the following code into the **init** method.

`
        try {
            // Initialize database
            $database = new Database(self::$config->get('database.host'), self::$config->get('database.port'), self::$config->get('database.username'), self::$config->get('database.password'), self::$config->get('database.database'));

            self::setDatabase($database);
        } catch (DatabaseException $e) {
            die($e->getMessage());
        }
`

