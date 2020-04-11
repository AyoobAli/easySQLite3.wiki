# clearColumns

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Clears the temporary columns structure that was created using `setColumns()` function.

## Description

```php
clearColumns( void ) : boolean
```

This function is used to clear the temporary columns structure that was created using `setColumns()`.


## Parameters

None.

## Return Values

The function returns `true` after clearing the temporary columns structure.

### Examples

**Example #1** : Clear columns structure

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setVerbose(3);

$db->setColumns("id", "int", true, false, true);
$db->setColumns("mail", "text", false, true);

echo "Before clearing the data:-\n";

var_dump( $db->getColumns() );

$db->clearColumns();

echo "\nAfter clearing the data:-\n";

var_dump( $db->getColumns() );
```

This will output:

```
Before clearing the data:-
array(2) {
  ["id"]=>
  string(33) "INTEGER PRIMARY KEY AUTOINCREMENT"
  ["mail"]=>
  string(11) "TEXT UNIQUE"
}

After clearing the data:-
string(0) ""
```

## Notes

### Related Functions

- [setColumns](setColumns.md) - Set columns structure to create a table.
- [getColumns](getColumns.md) - Get columns structure that was created using `setColumns()` function.

[Back to Functions list](Home.md)
