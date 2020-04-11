# clearData

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Clears temporary data that was created using `setData()` function.

## Description

```php
clearData( void ) : boolean
```

This function is used to clear the temporary data that was created using `setData()`.

## Parameters

None.

## Return Values

The function returns true after clearing the temporary data.

### Examples

**Example #1** : Clear temporary data

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setData("id", null);
$db->setData("mail", "mail@example.com");

echo "Before clearing the data:-\n";

var_dump( $db->getData() );

$db->clearData();

echo "\nAfter clearing the data:-\n";

var_dump( $db->getData() );
```

This will output:

```
Before clearing the data:-
array(2) {
  ["id"]=>
  NULL
  ["mail"]=>
  string(16) "mail@example.com"
}

After clearing the data:-
string(0) ""
```

## Notes

### Related Functions

- [setData](setData.md) - Set data to insert into a table, or update a record in a table.
- [getData](getData.md) - Get the temporary data that was created using `setData()` function.
- [insertRecord](insertRecord.md) - Insert data to a database using prepared statement.
- [isTable](isTable.md) - Check if table exits in a database.
- [setTable](setTable.md) - Set the default Table name to work with.

[Back to Functions list](Home.md)
