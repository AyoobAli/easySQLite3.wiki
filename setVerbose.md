# setVerbose

<sub>[easySQLite3 >= v0.1.0 (Beta)]</sub>

Set the verbose level of the class.

## Description

```php
setVerbose( Integer $level ) : integer
```

Setting the verbose level of the class to define what kind of messages will be printed to stdout.

## Parameters

Parameter | Description
-|-
`level` | The verbose level from 0 to 3.

## Values

Level | Description
-|-
`0` | No output, and it will set `error_reporting` to `0`.
`1` | No output, and will not change `error_reporting` (Default).
`2` | Will output errors related to using the class in a wrong way. (Example: trying to insert data while the database is not connected).
`3` | Show debugging information (Never use on a production system as it might show column names if the class is used in a wrong way).

## Return Values

The function should return an integer representing the verbose level you set. It should be the same value as `$level` unless it couldn't update the verbose level.

## Examples

**Example #1** : Set verbose level to 2

```php
include "easySQLite3.class.php";

$db = new easySQLite3("database.sqlite");

$db->setVerbose(2);
```

## Notes

### Related Functions

- [getVerbose](getVerbose.md) - Get the current verbose level of the class.
- [setHTML](setHTML.md) - Change the output new line to `<br>` instead of `\n`.
- [getMessage](getMessage.md) - Returns the last message that was set by the class.

[Back to Functions list](Home.md)
