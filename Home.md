# easySQLite3

<sub>[easySQLite3 v0.1.0 (Beta)]</sub>

<style>
img {
  display: block;
  margin: 0 auto;
}
</style>

easySQLite3 is a PHP class that makes talking to SQLite3 Database easier, and it takes care of prepared statements to securely communicate with the database and prevent SQL-Injections.

`NOTE:` This Class is still under development and this is a Beta release. Please don't use this release in a production system.

![easySQLite3](.img/easySQLite3.png)

## Functions

- [easySQLite3](easySQLite3.md) - Opens an SQLite3 database, or create new database.
  
  - Settings:
  
    - [setVerbose](setVerbose.md) - Set the verbose level of the class.
    - [getVerbose](getVerbose.md) - Get the current verbose level of the class.
    - [setHTML](setHTML.md) - Change the output new line to `<br>` instead of `\n`.
    - [getMessage](getMessage.md) - Returns the last message that was set by the class.

  - Connections:

    - [connect](connect.md) - Connect to an existing database, or create new database.
    - [isConnected](isConnected.md) - Check if a Database is connected.
    - [disconnect](disconnect.md) - Disconnect from a database and reset the class variables to the default.

  - Tables:

    - [setTable](setTable.md) - Set the default Table name to work with.
    - [getTable](getTable.md) - Get the default Table name that was set using `setTable()` function.
    - [setColumns](setColumns.md) - Set columns structure to create a table.
    - [getColumns](getColumns.md) - Get columns structure that was created using `setColumns()` function.
    - [clearColumns](clearColumns.md) - Clears the temporary columns structure that was created using `setColumns()` function.
    - [createTable](createTable.md) - Creating a new table in a database.
    - [showTables](showTables.md) - List table names in a database.
    - [isTable](isTable.md) - Check if table exits in a database.

  - Conditions:

    - [setConditions](setConditions.md) - Set conditions for querying/updating/deleting records of the database.
    - [getConditions](getConditions.md) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
    - [clearConditions](clearConditions.md) - Clears the temporary conditions that was created using `setConditions()` function.

  - Orders:

    - [setOrder](setOrder.md) - Set the order for querying/updating/deleting records of the database.
    - [getOrder](getOrder.md) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
    - [clearOrder](clearOrder.md) - Clear the records order that was set using `setOrder()` function.

  - Limits:

    - [setLimit](setLimit.md) - Set the records limit for querying/updating/deleting records of the database.
    - [getLimit](getLimit.md) - Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.
    - [clearLimit](clearLimit.md) - Clear the records limit that was set using `setLimit()` function.

  - Records:

    - [showRecords](showRecords.md) - Show records of a database using prepared statement.
    - [fetchQuery](fetchQuery.md) - Execute custom SQL query with or without prepared statement.

  - Inserts:

    - [setData](setData.md) - Set data to insert into a table, or update a record in a table.
    - [getData](getData.md) - Get the temporary data that was created using `setData()` function.
    - [clearData](clearData.md) - Clears temporary data that was created using `setData()` function.
    - [insertRecord](insertRecord.md) - Insert data to a database using prepared statement.

  - Updates/Deletes:

    - [updateRecords](updateRecords.md) - Update records of a database using prepared statement.
    - [deleteRecords](deleteRecords.md) - Delete records from a database using prepared statement.

## Notes

**ToDo:**

- Add automated data encryption for all communications.
- Add an option to automatically backup the database.
- Option to Encrypt the database before disconnecting, and decrypt when connecting using AES Encryption.
