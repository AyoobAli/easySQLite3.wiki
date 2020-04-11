# getTable

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get the default Table name that was set using `setTable()` function.

## Description

```php
getTable( void ) : string
```

This function gets the default Table name to work with.

The default table name is used when you query/insert/update/delete data without specifying a table name.

## Parameters

None.

### Return Values

The function returns a string of the default table name.

## Examples

**Example #1** : Get default table name.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

echo $db->getTable();
```

This will output:

```
MyTable
```

## Notes

### Related Functions

- [setTable](setTable.md) - Set the default Table name to work with.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
