# setTable

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set the default Table name to work with.

## Description

```php
setTable( string $table_name ) : string
```

This function sets the default Table name to work with.

The default table name is used when you query/insert/update/delete data without specifying a table name.

## Parameters

Parameter | Description 
-|-
`table_name` | The default table name. And to remove the default table name set this function to an empty string.

## Return Values

The function returns a string of the table name.

## Examples

**Example #1** : Set default table name.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

var_dump( $db->showRecords() );
```

**Example #2** : Get data without default table name.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "" );

var_dump( $db->showRecords( "MyTable" ) );
```

## Notes

### Related Functions

- [getTable](getTable.md) - Get the default Table name that was set using `setTable()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
