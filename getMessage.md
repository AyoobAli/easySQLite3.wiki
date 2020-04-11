# getMessage

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Returns the last message that was set by the class.

## Description

```php
getMessage( void ) : string
```

The verbose level doesn't effect this function, this will return the last message the class saved even with verbose level 0.

## Parameters

None.

## Return Values

A string value of the last message saved by the class.

## Examples

**Example #1** : Get the last message after connecting to the database.

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

echo $db->getMessage();
```

This will output:

```
[Connect]: Database connected.
```

## Notes

**ToDo:**

- Adding a separate function to get last error messages.

### Related Functions

- [setVerbose](setVerbose.md) - Set the verbose level of the class.
- [getVerbose](getVerbose.md) - Get the current verbose level of the class.
- [setHTML](setHTML.md) - Change the output new line to `<br>` instead of `\n`.

[Back to Functions list](Home.md)
