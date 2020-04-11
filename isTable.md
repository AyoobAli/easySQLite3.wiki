# isTable

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Check if table exits in a database.

## Description

```php
isTable( string $table_name ) : boolean
```

This function is used to check if a Table name exists in a database.

## Parameters

Parameter | Description 
-|-
`table_name` | The table name you want to search for.

## Return Values

The function returns a boolean value.

It will return `true` if the database is connected and the specified table name exists.

And it will return `false` if the database is not connected, or a table name is not specified, or the table doesn't exist.

## Examples

**Example #1** : Check Table name.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

if ( $db->isTable( "TableName" ) ) {
    echo "Table already exist.";
}else{
    echo "Can't find the table.";
}
```

## Notes

### Related Functions

- [setTable](setTable.md) - Set the default Table name to work with.
- [showTables](showTables.md) - List table names in a database.

[Back to Functions list](Home.md)
