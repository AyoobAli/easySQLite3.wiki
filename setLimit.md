# setLimit

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set the records limit for querying/updating/deleting records of the database.

## Description

```php
setLimit( integer $limit_count [, integer $limit_offset ] ) : string
```

This function is used to set the records limit when querying/updating/deleting records of the database.

The records limit will be saved in the class to be used automatically when querying/updating/deleting records of the database, or the return value of this function can be passed to the `showRecords()`, `updateRecords()`, or `deleteRecords()` functions to querying/updating/deleting records of the database.

## Parameters

Parameter | Description 
-|-
`limit_count` | Is the number of rows to return.
`limit_offset` | The offset that count will start from (Default `0`).

## Return Values

The function returns a string containing the records limit.

If `limit_count` is not specified, the function will return `false`.

## Examples

**Example #1** : Set records limit to show the first `5` rows.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

$db->setLimit( 5 );

var_dump( $db->showRecords() );
```

**Example #2** : Set records limit to show `3` rows starting from row number `11`

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

$db->setLimit( 3, 10 );

var_dump( $db->showRecords() );
```

## Notes

### Related Functions

- [getLimit](getLimit.md) - Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.
- [clearLimit](clearLimit.md) - Clear the records limit that was set using `setLimit()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
