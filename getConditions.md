# getConditions

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.

## getConditions

```php
getConditions( void ) : array
```

This function is used to get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.

## Parameters

None.

## Return Values

The function returns an array containing the conditions.

This array can be used to querying/updating/deleting records of the database using the functions `showRecords()`, `updateRecords()`, or `deleteRecords()`.

## Examples

**Example #1** : Get conditions

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setConditions("id", "1", ">");
$db->setConditions("id", "3", "<");
$db->setConditions("status", "1");

$temp_conditions = $db->getConditions();

$db->clearConditions();

var_dump( $db->showRecords( "TableName", $temp_conditions) );
```

As you can see in the above example, calling the function `clearConditions()` will not effect showing the data as we already passed the temporary columns structure to the variable `$temp_conditions`.

## Notes

### Related Functions

- [setConditions](setConditions.md) - Set conditions for querying/updating/deleting records of the database.
- [clearConditions](clearConditions.md) - Clears the temporary conditions that was created using `setConditions()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
