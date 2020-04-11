# createTable

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Creating a new table in a database.

## Description

```php
createTable( [ string $table_name [, array $columns_array ]] ) : boolean
```

This function is used to create a new table in a database.

## Parameters

Parameter | Description 
-|-
`table_name` | The table name to create.
`columns_array` | Array containing the columns structure. Can be taken from the function `setColumns()` and `getColumns()`.

## Return Values

Returns `true` if the table got created, and `false` on failure.

## Examples

**Example #1** : Create a table.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setTable( "NewTable" );

$db->clearColumns();

$db->setColumns("id", "int", true, false, true); // Column name is 'id',        type is 'INTEGER', will be primary column, and will be is_autoincremented.
$db->setColumns("mail", "text", false, true);    // Column name is 'mail',      type is 'TEXT',    will be unique column.
$db->setColumns("url", "char");                  // Column name is 'url',       type is 'TEXT'.
$db->setColumns("datestamp", "date");            // Column name is 'datestamp', type is 'NUMERIC'.
$db->setColumns("stt", "bool");                  // Column name is 'stt',       type is 'NUMERIC'.

if ( $db->createTable() ) {
    echo "Table was created successfully.";
}else{
    echo "Can't create the Table.";
}
```

**Example #2** : Create a table.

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

if ( $db->createTable( "New_Table", $columns_structure ) ) {
    echo "Table was created successfully.";
}else{
    echo "Can't create the Table.";
}
```

## Notes

### Related Functions

- [setTable](setTable.md) - Set the default Table name to work with.
- [setColumns](setColumns.md) - Set columns structure to create a table.
- [getColumns](getColumns.md) - Get columns structure that was created using `setColumns()` function.
- [clearColumns](clearColumns.md) - Clears the temporary columns structure that was created using `setColumns()` function.
- [createTable](createTable.md) - Creating a new table in a database.
- [showTables](showTables.md) - List table names in a database.
- [isTable](isTable.md) - Check if table exits in the database.

[Back to Functions list](Home.md)
