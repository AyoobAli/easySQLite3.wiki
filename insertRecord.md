# insertRecord

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Insert data to a database using prepared statement.

## Description

```php
insertRecord( [ string $table_name [, array $data_array ]] ) : object
```

This function is used to insert data to a database using prepared statement.

The prepared statement will be applied automatically.

## Parameters

Parameter | Description 
-|-
`table_name` | The table name to insert data to.
`data_array` | Array containing the data to insert. Can be taken from the functions `setData()` and `getData()`.

## Return Values

Returns an SQLite3Result object on successful inserting of data, `false` on failure

## Examples

**Example #1** : Insert data.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "TableName" );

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

- [setData](setData.md) - Set data to insert into a table, or update a record in a table.
- [getData](getData.md) - Get the temporary data that was created using `setData()` function.
- [clearData](clearData.md) - Clears temporary data that was created using `setData()` function.
- [isTable](isTable.md) - Check if table exits in a database.
- [setTable](setTable.md) - Set the default Table name to work with.

[Back to Functions list](Home.md)
