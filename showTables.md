# showTables

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

List table names in a database.

## Description

```php
showTables( void ) : array
```

This function is used to list all available table names in a database.

## Parameters

None.

## Return Values

Returns an array containing table names. And it will return empty string if the database doesn't contain any table.

### Examples

**Example #1** : List Table names.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$table_names = $db->showTables();

if ( is_array($table_names) ) {

    echo "List of Tables:-\n";

    foreach ($table_names as $name) {

        echo " - " . $name . "\n";

    }

}
```

## Notes

### Related Functions

- [isTable](isTable.md) - Check if table exits in the database.
- [setTable](setTable.md) - Set the default Table name to work with.

[Back to Functions list](Home.md)
