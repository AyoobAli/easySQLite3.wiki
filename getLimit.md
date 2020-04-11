# getLimit

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.

## Description

```php
getLimit( void ) : string
```

This function is used to get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.

## Parameters

None.

## Return Values

The function returns a string containing the records limit.

## Examples

**Example #1** : Get records limit

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setLimit( 5, 10 );

$temp_limit = $db->getLimit();

$db->clearLimit();

var_dump( $db->showRecords( "TableName", "", "", $temp_limit ) );
```

As you can see in the above example, calling the function `clearLimit()` will not effect the records limit as we already passed the limit to the variable `$temp_limit`.

## Notes

### Related Functions

- [setLimit](setLimit.md) - Set the records limit for querying/updating/deleting records of the database.
- [clearLimit](clearLimit.md) - Clear the records limit that was set using `setLimit()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
