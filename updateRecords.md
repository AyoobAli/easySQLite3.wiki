# updateRecords

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Update records of a database using prepared statement.

### Description

```php
updateRecords( [ string $table_name [, array $data_array [, array $sttCondition [, string $order_by [, string $limit ]]]]] ) : object
```

This function is used to update records of a database using prepared statement.

The prepared statement will be applied automatically.

## Parameters

Parameter | Description 
-|-
`table_name` | The table name to update the records on.
`data_array` | Array containing the new records to update. Can be taken from the functions `setData()` and `getData()`.
`sttCondition` | Array containing the condition of the update. Can be taken from the functions `setConditions()` and `getConditions()`.
`order_by` | String to select the column name to sort the records by. Can be taken from the functions `setOrder()` and `getOrder()`.
`limit` | String to limit the number of records to update. Can be taken from the functions `setLimit()` and `getLimit()`.

## Return Values

Returns an SQLite3Result object on successful updating of records, `false` on failure

## Examples

**Example #1** : Update data.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "TableName" );

$db->clearConditions();
$db->setConditions("id", "1");

$db->clearData();
$db->setData("mail", "NewMail@example.com");     // Will set 'NewMail@example.com' for the column 'mail'.
$db->setData("timestamp", date("Y-m-d H:i:s"));  // Will set the current date for the column 'timestamp' in the format of 'YYYY-MM-DD HH:MM:SS'.

$db->setLimit( 1 );

if ( $db->updateRecords() ) {
    echo "Data has been updated.";
}
```

**Example #2** : Update data 2.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->clearConditions();
$db->setConditions("id", "1");

$db->clearData();
$db->setData("mail", "NewMail@example.com");     // Will set 'NewMail@example.com' for the column 'mail'.
$db->setData("timestamp", date("Y-m-d H:i:s"));  // Will set the current date for the column 'timestamp' in the format of 'YYYY-MM-DD HH:MM:SS'.

$db->setLimit( 1 );

$temp_conditions =  $db->getConditions();
$temp_data =  $db->getData();
$temp_limit =  $db->getLimit();

$db->clearConditions();
$db->clearData();
$db->clearLimit();

if ( $db->updateRecords( "TableName", $temp_data, $temp_conditions, "", $temp_limit ) ) {
    echo "Data has been updated.";
}
```

## Notes

### Related Functions

- [setData](setData.md) - Set data to insert into a table, or update a record in a table.
- [getData](getData.md) - Get the temporary data that was created using `setData()` function.
- [setTable](setTable.md) - Set the default Table name to work with.
- [setConditions](setConditions.md) - Set conditions for querying/updating/deleting records of the database.
- [getConditions](getConditions.md) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
- [setOrder](setOrder.md) - Set the order for querying/updating/deleting records of the database.
- [getOrder](getOrder.md) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
- [setLimit](setLimit.md) - Set the records limit for querying/updating/deleting records of the database.
- [getLimit](getLimit.md) - Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.

[Back to Functions list](Home.md)
