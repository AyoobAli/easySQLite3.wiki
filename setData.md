# setData

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set data to insert into a table, or update a record in a table.

## Description

```php
setData( string $column_name [, mixed $column_value ] ) : array
```

This function is used to set data to insert into a table, or update a record in a table.

An array of data will be saved in the class to be used automatically when inserting or updating a record.

Note: it's highly recommended to call the function `clearData()` before starting to create the new structure.

## Parameters

Parameter | Description 
-|-
`column_name` | Column name.
`column_value` | Value of the column.

## Return Values

The function returns an array containing the data.

If `column_name` is not specified, the function will return `false`

## Examples

**Example #1** : Set data

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "MyTable" );

$db->clearData();

$db->setData("id", null);                        // Will set null value for the column 'id' as it's auto-incremented.
$db->setData("mail", "mail@example.com");        // Will set 'mail@example.com' for the column 'mail'.
$db->setData("url", "https://example.com");      // Will set 'https://example.com' for the column 'url'.
$db->setData("timestamp", date("Y-m-d H:i:s"));  // Will set the current date for the column 'timestamp' in the format of 'YYYY-MM-DD HH:MM:SS'.
$db->setData("status", 0);                       // Will set '0' for the column 'status'.

if ( $db->insertRecord() ) {
    echo "Data has been added.";
}
```

## Notes

### Related Functions

- [getData](getData.md) - Get the temporary data that was created using `setData()` function.
- [clearData](clearData.md) - Clears temporary data that was created using `setData()` function.
- [insertRecord](insertRecord.md) - Insert data to a database using prepared statement.
- [isTable](isTable.md) - Check if table exits in a database.
- [setTable](setTable.md) - Set the default Table name to work with.

[Back to Functions list](Home.md)
