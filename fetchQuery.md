# fetchQuery

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Execute custom SQL query with or without prepared statement.

## Description

```php
fetchQuery( string $query [, array $bind_value ] ) : object
```

This function is used to execute a custom SQL query on a database with or without prepared statement.

The prepared statement will be applied automatically if `bind_value` was provided.

## Parameters

Parameter | Description
-|-
`query` | Full SQL Query to execute. If prepared statement is needed add `?` in the place of user input.
`bind_value` | Array containing the condition of the records. Can be taken from the functions `setConditions()` and `getConditions()`.

## Return Values

Returns an array of found records on success, `false` on failure

## Examples

**Example #1** : Execute custom SQL query without prepared statement.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$results = $db->fetchQuery( "SELECT * FROM MyTable WHERE id > 1" );

if ( $results ) {
    var_dump( $results );
}
```

**Example #2** : Execute custom SQL query with prepared statement.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$results = $db->fetchQuery( "SELECT * FROM MyTable WHERE id > ? and id < ? and mail != ?" , [ $_GET['id'] , 50 , "mail@example.com" ] );

if ( $results ) {
    var_dump( $results );
}
```

## Notes

### Related Functions

- [showTables](showTables.md) - List table names in a database.
- [isTable](isTable.md) - Check if table exits in a database.
- [isConnected](isConnected.md) - Check if a Database is connected.

[Back to Functions list](Home.md)