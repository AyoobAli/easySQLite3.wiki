# deleteRecords

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Delete records from a database using prepared statement.

## Description

```php
deleteRecords( [ string $table_name [, array $sttCondition [, string $order_by [, string $limit ]]]] ) : object
```

This function is used to delete records from a database using prepared statement.

The prepared statement will be applied automatically.

## Parameters

Parameter | Description 
-|-
`table_name` | The table name to delete the records from.
`sttCondition` | Array containing the condition of the delete. Can be taken from the functions `setConditions()` and `getConditions()`.
`order_by` | String to select the column name to sort the records by. Can be taken from the functions `setOrder()` and `getOrder()`.
`limit` | String to limit the number of records to be deleted. Can be taken from the functions `setLimit()` and `getLimit()`.

## Return Values

Returns an SQLite3Result object on successful deletion of records, `false` on failure

## Examples

**Example #1** : Delete data.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "TableName" );

$db->clearConditions();
$db->setConditions("id", "1");

$db->setLimit( 1 );

if ( $db->deleteRecords() ) {
    echo "Data has been deleted.";
}
```

**Example #2** : Delete data 2.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->clearConditions();
$db->setConditions("id", "1");

$db->setLimit( 1 );

$temp_conditions =  $db->getConditions();
$temp_limit =  $db->getLimit();

$db->clearConditions();
$db->clearLimit();

if ( $db->deleteRecords( "TableName", $temp_conditions, "", $temp_limit ) ) {
    echo "Data has been added.";
}
```

## Notes

### Related Functions

- [setTable](setTable.md) - Set the default Table name to work with.
- [setConditions](setConditions.md) - Set conditions for querying/updating/deleting records of the database.
- [getConditions](getConditions.md) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
- [setOrder](setOrder.md) - Set the order for querying/updating/deleting records of the database.
- [getOrder](getOrder.md) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
- [setLimit](setLimit.md) - Set the records limit for querying/updating/deleting records of the database.
- [getLimit](getLimit.md) - Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.

[Back to Functions list](Home.md)
