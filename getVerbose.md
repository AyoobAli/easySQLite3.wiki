# getVerbose

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Get the current verbose level of the class.

## Description

```php
getVerbose( void ) : integer
```

Getting the current verbose level of the class that defines what kind of messages are printed to stdout.

## Parameters

None.

## Return Values

The function returns an integer representing the current verbose level that was set before.

Level | Description 
-|-
`0` | No output, and it will set `error_reporting` to `0`.
`1` | No output, and will not change `error_reporting` (Default).
`2` | Will output errors related to using the class in a wrong way. (Example: trying to insert data while the database is not connected).
`3` | Show debugging information (Never use on a production system as it might show column names if the class is used in a wrong way).

## Examples

**Example #1** : Get current verbose level

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

echo "Verbose Level is: " . $db->getVerbose();
```

This will output:

```
Verbose Level is: 1
```

## Notes

### Related Functions

- [setVerbose](setVerbose.md) - Set the verbose level of the class.
- [setHTML](setHTML.md) - Change the output new line to `<br>` instead of `\n`.
- [getMessage](getMessage.md) - Returns the last message that was set by the class.

[Back to Functions list](Home.md)
