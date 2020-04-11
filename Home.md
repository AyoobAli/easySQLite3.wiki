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

- [easySQLite3](easySQLite3) - Opens an SQLite3 database, or create new database.
  
  - Settings:
  
    - [setVerbose](setVerbose) - Set the verbose level of the class.
    - [getVerbose](getVerbose) - Get the current verbose level of the class.
    - [setHTML](setHTML) - Change the output new line to `<br>` instead of `\n`.
    - [getMessage](getMessage) - Returns the last message that was set by the class.

  - Connections:

    - [connect](connect) - Connect to an existing database, or create new database.
    - [isConnected](isConnected) - Check if a Database is connected.
    - [disconnect](disconnect) - Disconnect from a database and reset the class variables to the default.

  - Tables:

    - [setTable](setTable) - Set the default Table name to work with.
    - [getTable](getTable) - Get the default Table name that was set using `setTable()` function.
    - [setColumns](setColumns) - Set columns structure to create a table.
    - [getColumns](getColumns) - Get columns structure that was created using `setColumns()` function.
    - [clearColumns](clearColumns) - Clears the temporary columns structure that was created using `setColumns()` function.
    - [createTable](createTable) - Creating a new table in a database.
    - [showTables](showTables) - List table names in a database.
    - [isTable](isTable) - Check if table exits in a database.

  - Conditions:

    - [setConditions](setConditions) - Set conditions for querying/updating/deleting records of the database.
    - [getConditions](getConditions) - Get conditions for querying/updating/deleting records of the database that was set using `setConditions()` function.
    - [clearConditions](clearConditions) - Clears the temporary conditions that was created using `setConditions()` function.

  - Orders:

    - [setOrder](setOrder) - Set the order for querying/updating/deleting records of the database.
    - [getOrder](getOrder) - Get the order for querying/updating/deleting records of the database that was set using `setOrder()` function.
    - [clearOrder](clearOrder) - Clear the records order that was set using `setOrder()` function.

  - Limits:

    - [setLimit](setLimit) - Set the records limit for querying/updating/deleting records of the database.
    - [getLimit](getLimit) - Get the records limit for querying/updating/deleting records of the database that was set using `setLimit()` function.
    - [clearLimit](clearLimit) - Clear the records limit that was set using `setLimit()` function.

  - Records:

    - [showRecords](showRecords) - Show records of a database using prepared statement.
    - [fetchQuery](fetchQuery) - Execute custom SQL query with or without prepared statement.

  - Inserts:

    - [setData](setData) - Set data to insert into a table, or update a record in a table.
    - [getData](getData) - Get the temporary data that was created using `setData()` function.
    - [clearData](clearData) - Clears temporary data that was created using `setData()` function.
    - [insertRecord](insertRecord) - Insert data to a database using prepared statement.

  - Updates/Deletes:

    - [updateRecords](updateRecords) - Update records of a database using prepared statement.
    - [deleteRecords](deleteRecords) - Delete records from a database using prepared statement.

## Notes

**ToDo:**

- Add automated data encryption for all communications.
- Add an option to automatically backup the database.
- Option to Encrypt the database before disconnecting, and decrypt when connecting using AES Encryption.
