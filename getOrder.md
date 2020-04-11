# getOrder

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.

## Description

```php
getOrder( void ) : string
```

This function is used to get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.

## Parameters

None.

## Return Values

The function returns a string containing the order.

## Examples

**Example #1** : Get Order

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setOrder("timestamp", true);

$temp_order = $db->getOrder();

$db->clearOrder();

var_dump( $db->showRecords( "TableName", "", $temp_order) );
```

As you can see in the above example, calling the function `clearOrder()` will not effect sorting the data as we already passed the order to the variable `$temp_order`.

## Notes

### Related Functions

- [setOrder](setOrder.md) - Set the order for querying/updating/deleting records of the database.
- [clearOrder](clearOrder.md) - Clear the records order that was set using `setOrder()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
