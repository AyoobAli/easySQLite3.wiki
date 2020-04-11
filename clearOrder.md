# clearOrder

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Clear the records order that was set using `setOrder()` function.

## Description

```php
clearOrder( void ) : boolean
```

This function is used to clear the order for querying/updating/deleting records of the database that was set using `setOrder()` function.

## Parameters

None.

## Return Values

The function returns a boolean value. It returns `true` after clearing the records order.

## Examples

**Example #1** : Clear Order

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setOrder("timestamp", true);

echo "Before clearing the order:-\n";

var_dump( $db->getOrder() );

$db->clearOrder();

echo "\nAfter clearing the order:-\n";

var_dump( $db->getOrder() );
```

This will output:

```
Before clearing the order:-
string(14) "timestamp DESC"

After clearing the order:-
string(0) ""
```

## Notes

### Related Functions

- [setOrder](setOrder.md) - Set the order for querying/updating/deleting records of the database.
- [getOrder](getOrder.md) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
