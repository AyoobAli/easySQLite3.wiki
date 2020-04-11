# setConditions

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set conditions for querying/updating/deleting records of the database.

## Description

```php
setConditions( string $column_name [, mixed $column_value [, string $operation = "=" [, string $prefix = "AND" [, string $suffix ]]]] ) : array
```

This function is used to set conditions that will be applied automatically when querying/updating/deleting records of the database.

An array of conditions will be saved in the class to be used automatically when querying/updating/deleting records of the database, or the return value of this function can be passed to the `showRecords()`, `updateRecords()`, or `deleteRecords()` functions to querying/updating/deleting records of the database.

Note: it's highly recommended to call the function `clearConditions()` before starting to create the new conditions.

## Parameters

Parameter | Description 
-|-
`column_name` | Name of column you want to set the condition for..
`column_value` | Value you want to search.
`operation` | Can be any SQLite operation (Ex.: `=`, `>`, `!=`, `LIKE`, etc...) (Default is `=`).
`prefix` | A string to prefix this condition (Ex. `AND`, `OR`, `( And`, etc...) (Default is `AND`).
`suffix` | A string to suffix this condition (Ex. ` )` , ` ))`, etc...).

## Return Values

The function returns an array containing the conditions.

If `column_name` is not specified, or the query is incorrect the function will return `false`.

## Examples

**Example #1** : Set conditions

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

$db->clearConditions();

$db->setConditions("id", "1", ">");
$db->setConditions("id", "3", "<");
$db->setConditions("status", "1");

var_dump( $db->showRecords() );
```

The above code will show data with `id` greater than `1` AND less than `3` AND `status` is `1`.

## Notes

### Related Functions

- [getConditions](getConditions.md) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
- [clearConditions](clearConditions.md) - Clears the temporary conditions that was created using `setConditions()` function.
- [showRecords](showRecords.md) - Show records of a database using prepared statement.
- [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
- [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

[Back to Functions list](Home.md)
