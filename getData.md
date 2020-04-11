# getData

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get the temporary data that was created using `setData()` function.

## Description

```php
getData( void ) : array
```

This function is used to get temporary data that was created using `setData()` to insert/update database records.

## Parameters

None

## Return Values

The function returns an array containing the temporary data.

This array can be used to insert/update database records using the function `insertRecord()` and `updateRecords()`

## Examples

**Example #1** : Get data

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->clearData();

$db->setData("id", null);                        // Will set null value for the column 'id' as it's auto-incremented.
$db->setData("mail", "mail@example.com");        // Will set 'mail@example.com' for the column 'mail'.
$db->setData("url", "https://example.com");      // Will set 'https://example.com' for the column 'url'.
$db->setData("timestamp", date("Y-m-d H:i:s"));  // Will set the current date for the column 'timestamp' in the format of 'YYYY-MM-DD HH:MM:SS'.
$db->setData("status", 0);                       // Will set '0' for the column 'status'.

$temp_data = $db->getData();

$db->clearData();

if ( $db->insertRecord( "TableName", $temp_data ) ) {
    echo "Data has been added.";
}
```

As you can see in the above example, calling the function `clearData()` will not effect inserting the data as we already passed the temporary data to the variable `$temp_data`.

## Notes

### Related Functions

- [setData](setData.md) - Set data to insert into a table, or update a record in a table.
- [clearData](clearData.md) - Clears temporary data that was created using `setData()` function.
- [insertRecord](insertRecord.md) - Insert data to a database using prepared statement.
- [isTable](isTable.md) - Check if table exits in a database.
- [setTable](setTable.md) - Set the default Table name to work with.

[Back to Functions list](Home.md)
