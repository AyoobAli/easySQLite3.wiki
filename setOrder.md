# setOrder

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set the order for querying/updating/deleting records of the database.

## setOrder

```php
setOrder( string $column_name [, boolean $is_desc = false ] ) : string
```

This function is used to set the order of records when querying/updating/deleting records of the database.

The order will be saved in the class to be used automatically when querying/updating/deleting records of the database, or the return value of this function can be passed to the `showRecords()`, `updateRecords()`, or `deleteRecords()` functions to querying/updating/deleting records of the database.

## Parameters

Parameter | Description 
-|-
`column_name` | Name of column you want to set the order for.
`is_desc` | Setting this to `true` will make the order descending order, otherwise it will be ascending order.

## Return Values

The function returns a string containing the order.

If `column_name` is not specified, the function will return `false`.

## Examples

**Example #1** : Set Order

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

$db->setOrder("timestamp", true);

var_dump( $db->showRecords() );
```

The above code will show data sorted by the column `timestamp` in a descending order.

## Notes

### Related Functions

- [getOrder](getOrder.md) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
- [clearOrder](clearOrder.md) - Clear the records order that was set using `setOrder()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
