# connect

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Connect to an existing database, or create new database.

## Description

```php
connect( string $database ) : boolean
```

This function is used to Connect to an existing database, or create new database if it doesn't exist.

## Parameters

Parameter | Description 
-|-
`database` | Path to the SQLite3 database file.

## Return Values

The function returns a boolean value. It will return `true` if the database got connected, and `false` if another database is already connected, Database path/name is not specified, or it can't connect to the database.

If you are connected to a database you have to disconnect using `disconnect()` function before connecting to another database.

## Examples

**Example #1** : Connect to a databse.

```php
include "easySQLite3.class.php";

$db = new easySQLite3();

if ( $db->connect( "database.sqlite" ) ) {
    echo "Connected successfully.";
}else{
    echo "Error connecting to the database.";
}
```

## Notes

### Related Functions

- [easySQLite3](easySQLite3.md) - Opens an SQLite3 database, or create new database.
- [isConnected](isConnected.md) - Check if a Database is connected.
- [disconnect](disconnect.md) - Disconnect from a database and reset the class variables to the default.

[Back to Functions list](Home.md)
