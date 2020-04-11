# clearConditions

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Clears the temporary conditions that was created using `setConditions()` function.

## Description

```php
clearConditions( void ) : boolean
```

This function is used to clear the temporary conditions that was created using `setConditions()`.

## Parameters

None.

## Return Values

The function returns a boolean value. It returns `true` after clearing the temporary conditions.

## Examples

**Example #1** : Clear conditions

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setConditions( "id", "1" );

echo "Before clearing the data:-\n";

var_dump( $db->getConditions() );

$db->clearConditions();

echo "\nAfter clearing the data:-\n";

var_dump( $db->getConditions() );
```

This will output:

```
Before clearing the data:-
array(1) {
  [0]=>
  array(2) {
    ["con"]=>
    string(9) " id = ?  "
    ["val"]=>
    string(1) "1"
  }
}

After clearing the data:-
string(0) ""
```

## Notes

### Related Functions

- [setConditions](setConditions.md) - Set conditions for querying/updating/deleting records of the database.
- [getConditions](getConditions.md) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
