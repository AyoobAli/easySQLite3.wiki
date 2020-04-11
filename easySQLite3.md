# easySQLite3

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Opens an SQLite3 database, or create new database.

## Description

```php
easySQLite3( [ String $database ] ) : object
```

Create the class object, and connect to the database file. If the file doesn't exist it will create the file.

## Parameters

Parameter | Description
-|-
`database` | Path to the SQLite3 database.

## Return Values

easySQLite3 Class object.

## Examples

**Example #1** : Create the class object and pass the Database path to connect.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");
```

**Example #2** : Create the class object without connecting to any database.

```php
include "easySQLite3.class.php";

$db = new easySQLite3();

$db->connect("database.sqlite");
```

## Notes

### Related Functions

- [connect](connect.md) - Connect to an existing database, or create new database.
- [isConnected](isConnected.md) - Check if a Database is connected.
- [disconnect](disconnect.md) - Disconnect from a database and reset the class variables to the default.

[Back to Functions list](Home.md)
