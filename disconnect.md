# disconnect

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Disconnect from a database and reset the class variables to the default.

## Description

```php
disconnect( void ) : boolean
```

This function is used to Disconnect from a database and reset the class variables to the default.

This function need to be called if you already connected to a database and you want to connect to another database using the same object.

## Parameters

None.

## Return Values

The function returns a boolean value. It will return `true` after disconnecting from the database, and resetting the class variables.

## Examples

**Example #1** : Disconnect from a database.

```php
include "easySQLite3.class.php";

$db = new easySQLite3( "database.sqlite" );

$db->setTable( "MyTable" );

$db->disconnect();

if ( $db->isConnected() === false ) {
    echo "Disconnected successfully.";
}else{
    echo "Error connecting to the database.";
}
```

## Notes

### Related Functions

- [easySQLite3](easySQLite3.md) - Opens an SQLite3 database, or create new database.
- [connect](connect.md) - Connect to an existing database, or create new database.
- [isConnected](isConnected.md) - Check if a Database is connected.

[Back to Functions list](Home.md)
