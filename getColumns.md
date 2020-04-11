# getColumns

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get columns structure that was created using `setColumns()` function.

## Description

```php
getColumns( void ) : array
```

This function is used to get columns structure that was created using `setColumns()` to create a new table.

## Parameters

None.

## Return Values

The function returns an array containing the columns structure.

This array can be used to create a new table using the function `createTable()`

## Examples

**Example #1** : Get columns structure

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->clearColumns();

$db->setColumns("id", "int", true, false, true); // Column name is 'id',        type is 'INTEGER', will be primary column, and will be is_autoincremented.
$db->setColumns("mail", "text", false, true);    // Column name is 'mail',      type is 'TEXT',    will be unique column.
$db->setColumns("url", "char");                  // Column name is 'url',       type is 'TEXT'.
$db->setColumns("datestamp", "date");            // Column name is 'datestamp', type is 'NUMERIC'.
$db->setColumns("stt", "bool");                  // Column name is 'stt',       type is 'NUMERIC'.

$columns_structure = $db->getColumns();

$db->clearColumns();

if ( $db->createTable( "TableName", $columns_structure ) ) {
    echo "Table was created successfully.";
}
```

As you can see in the above example, calling the function `clearColumns()` will not effect creating the table as we already passed the temporary columns structure to the variable `$columns_structure`.

## Notes

### Related Functions

- [setColumns](setColumns.md) - Set columns structure to create a table.
- [clearColumns](clearColumns.md) - Clears the temporary columns structure that was created using `setColumns()` function.
- [createTable](createTable.md) - Creating a new table in a database.

[Back to Functions list](Home.md)
