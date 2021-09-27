## $.db API

Namespace for HANA database access

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.db.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/META-INF/dirigible/xsk/db

* Sample usage:

```javascript
var db = $.db;
var response = require('http/v4/response');

var tableName = "USERS";

try {
    var connection = db.getConnection();

    // Make sure to create the table only once
    connection.prepareStatement("CREATE TABLE " + tableName + " (NAME varchar(255), AGE int)").execute();

    var insertStatement = connection.prepareStatement("INSERT INTO " + tableName +  
                                                      " (NAME, AGE) VALUES ('Bob', 20), ('Alice', 21);");
    var rows = insertStatement.executeUpdate();
    response.println("Query OK, " + rows + " rows affected\n");
    insertStatement.close();

    var selectStatement = connection.prepareStatement("SELECT * FROM " + tableName);
    selectStatement.execute();
       var resultSet = selectStatement.getResultSet();

       while (resultSet.next()) {
        response.println("\nName: " + resultSet.getString(1) +
                         "\n Age: " + resultSet.getInteger(2).toString() + "\n");
    }

    selectStatement.close();
    resultSet.close();
} catch(e) {
    connection.rollback();
    response.println("Transaction was rolled back: " + e.message);
} finally {
       connection.close();
}

response.flush();
response.close();

```

* Issues

> https://github.com/SAP/xsk/issues/15

* Unit Tests ❌

> 

* Integration Tests ❌

> 

### Coverage

#### $.db

| Method      | Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| getConnection()         | Returns a connection to the database        |   :warning:   |

#### $.db.CallableStatement

| Method      | Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| close()         | Closes the statement        |    :warning:   |
| execute()         | Executes a specified statement        |    :warning:   |
| getBigInt(index)         | Returns an Int64 value of a BIGINT parameter        |    :warning:   |
| getBlob(index)         | Returns the ArrayBuffer value of a BLOB specified parameter        |    :warning:   |
| getBString(index)         | Returns an ArrayBuffer object of the specified column. getBString is used for BINARY and VARBINARY column types.        |    :warning:   |
| getClob(index)         | Returns the string value of a CLOB parameter        |    :warning:   |
| getDate(index)         |Used to retrieve the value of a DATE parameter        |    :warning:   |
| getDecimal(index)         | Returns a number value of a DECIMAL parameter        |    :warning:   |
| getDouble(index)         | Returns a number value of a DOUBLE, FLOAT or REAL parameter        |    :warning:   |
| getFloat(columnIndex)         | Returns a number value of the specified column. getFloat is used for FLOAT column types.        |    :warning:   |
| getInteger(index)         | Returns an integer value of a TINYINT, SMALLINT, INT or BIGINT parameter types        |    :warning:   |
| getMoreResults()         | Checks if more result sets are available and prepares the next result set for retrieval        |    :warning:   |
| getNClob(index)         | Returns the string value of an NCLOB or TEXT parameter        |    :warning:   |
| getNString(index)         | Returns the string value of an NCHAR, an NVARCHAR, or a SHORTTEXT parameter        |    :warning:   |
| getParameterMetaData()         | Returns the metadata for this statement        |    :warning:   |
| getReal(columnIndex)         | Returns a number value of the specified column. getReal is used for REAL column types.        |    :warning:   |
| getResultSet()         | Returns a result set representing a table output parameter        |    :warning:   |
| getSeconddate(index)         |Used to retrieve the value of a SECONDDATE parameter        |    ❌    |
| getSQLWarning()         | Returns the warning of the most recently executed statement.        |    ❌    |
| getString(index)         |Returns a string value of a CHAR or VARCHAR parameter; ASCII only, not suitable for strings containing Unicode characters.       |    :warning:   |
| getText(index)         | Returns the string value of a TEXT parameter        |    :warning:   |
| getTime(index)         | Used to retrieve the value of a TIME parameter        |    :warning:   |
| getTimestamp(index)         | Used to retrieve the value of a TIMESTAMP parameter.        |    :warning:   |
| isClosed()         | Checks if the statement is closed.        |    :warning:   |
| setBigInt(index, value)         | Sets an integer parameter used for BIGINT parameter types       |    :warning:   |
| setBlob(index, value)         | setBlob is used to specify the values for CHAR, VARCHAR, NCHAR, NVARCHAR, BINARY, VARBINARY parameter types.        |    :warning:   |
| setBString(index, value)         |Sets a string parameter used for BINARY, VARBINARY parameter types.       |    :warning:   |
| setClob(index, value)         | setClob is used to specify the values for CLOB parameter types.        |    :warning:   |
| setDate(index, value, format)         | Sets a Date parameter for DATE parameters, but works with TIME and TIMESTAMP.        |    :warning:   |
| setDecimal(index, value)         | setDecimal sets a decimal parameter used for DECIMAL parameter types        |    :warning:   |
| setDouble(index, value)         | setDouble sets a double parameter used for FLOAT and DOUBLE parameter types        |    :warning:   |
| setFloat(index, value)         | setFloat sets a float parameter used for FLOAT parameter types        |    :warning:   |
| setInteger(index, value)         | Sets an integer parameter used for TINYINT, SMALLINT, INT parameter types        |    :warning:   |
| setNClob(index, value)         | setNClob is used to specify the values for NCLOB parameter types.        |    :warning:   |
| setNString(columnIndex, value)         | Sets a string parameter used for NCHAR, NVARCHAR parameter types, which should be used for strings containing Unicode characters.        |    :warning:   |
| setNull(index)         | Sets a null parameter used for all parameter types        |    :warning:   |
| setReal(index, value)         | setReal sets a real parameter used for REAL parameter types        |    :warning:   |
| setSmallInt(index, value)         | Sets an integer parameter used for SMALLINT parameter types        |    :warning:   |
| setString(columnIndex, value)         | Sets a string parameter used for CHAR, VARCHAR column types; ASCII only, not suitable for strings containing Unicode characters        |    :warning:   |
| setText(columnIndex, value)         | setText is used to specify the values for TEXT column types.        |    :warning:   |
| setTime(index, value, format)         | Sets a Time parameter used for TIME parameter types (hour, min, sec) - milliseconds(mls) cannot be set        |    :warning:   |
| setTimestamp(index, value, format)         | Sets a Timestamp parameter used for TIMESTAMP parameter types        |    :warning:   |
| setTinyInt(index, value)         | Sets an integer parameter used for TINYINT parameter types        |    :warning:   |

#### $.db.Connection

| Method| Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| close() | Closes the connection.                              |    :warning:   |
| commit()| Commits the changes. |   :warning:   |
| isClosed()| Checks if the connection is closed.                        |    :warning:   |
| prepareCall(statement)| Prepares a stored procedure for execution                     |    :warning:   |
| prepareStatement(statement)| Prepares a statement for execution                        |      :warning:   |
| rollback()| Rolls back the changes.                        |     :warning:  |
| setAutoCommit(enable)| Changes the auto-commit flag of the connection                        |     :warning:   |

#### $.db.ParameterMetaData


| Method| Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| getParameterCount() |Returns the number of the parameters in the prepared statement                              |    :warning:   |
| getParameterMode(index) | Returns the mode of the specified parameter                              |    :warning:   |
| getParameterName(columnIndex) | Returns the name of the specified parameter                        |    ❌    |
| getParameterType(columnIndex) | Returns the type ($.db.types) of the specified parameter                           |    :warning:   |
| getParameterTypeName(columnIndex) | Returns the type name of the specified parameter                              |    :warning:   |
| getPrecision(columnIndex) | Returns the designated parameter's number of decimal digits                              |    :warning:   |
| getScale(columnIndex) | Returns the designated parameter's scale                              |    :warning:   |
| hasDefault(index) | Checks if the specified parameter has a default value                              |    ❌   |
| isNullable(index) | Checks if the specified parameter is nullable                              |    :warning:   |
| isSigned(index) | Checks if the specified parameter is signed                              |    :warning:   |

#### $.db.PreparedStatement

| Method| Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| addBatch() | Adds last parameter values and iterates to the next batch slot                              |    :warning:   |
| close() | Closes the statement                              |    :warning:   |
| execute() | Executes a common statement                              |    :warning:   |
| executeBatch() | Executes a batch insertion. Use setBatchSize and addBatch to prepare for batch execution.                            |    :warning:   |
| executeQuery() | Executes an SQL statement                              |    :warning:   |
| executeUpdate() | Executes an update statement                              |    :warning:   |
| getMetaData() | Returns the metadata of the ResultSet                              |    :warning:   |
| getMoreResults() | Checks if more result sets are available and prepares the next result set for retrieval                              |    :warning:   |
| getParameterMetaData() | Returns the metadata of the prepared statement                              |    :warning:   |
| getResultSet() | Returns a result set representing a table output parameter                              |    :warning:   |
| getSQLWarning() | Returns the warning of the most recently executed statement.                              |    :warning:   |
| isClosed() | Checks if the statement is closed.                              |    :warning:   |
| setBatchSize(size) | Reserves space for batch insertion                              |    ❌   |
| setBigInt(columnIndex, value) | Sets an integer parameter used for BIGINT column types                              |    :warning:   |
| setBlob(columnIndex, value) | setBlob is used to specify the values for CHAR, VARCHAR, NCHAR, NVARCHAR, BINARY, and VARBINARY column types.                              |    :warning:   |
| setBString(columnIndex, value) | Sets an array buffer parameter used for BINARY, VARBINARY column types.                              |    :warning:   |
| setClob(columnIndex, value) | setClob is used to specify the values for CLOB column types.                              |    :warning:   |
| setDate(columnIndex, value, format) | Sets a Date parameter for DATE columns, but works with TIME and TIMESTAMP. It is not possible to set the time with setDate; you can only set the date.                              |    :warning:   |
| setDecimal(index, value) | Closes the connection.                              |    :warning:   |
| setDouble(columnIndex, value) | setDecimal sets a decimal parameter used for DECIMAL column types.                              |    :warning:   |
| setFloat(columnIndex, value) | setFloat sets a float parameter used for FLOAT column types.                              |    :warning:   |
| setInteger(columnIndex, value) | Sets an integer parameter used for TINYINT, SMALLINT, INT column types                              |    :warning:   |
| setNClob(columnIndex, value) | setNClob is used to specify the values for NCLOB column types.                              |    :warning:   |
| setNString(columnIndex, value) | Sets a string parameter used for NCHAR, NVARCHAR parameter types, which should be used for strings containing Unicode characters.                              |    :warning:   |
| setNull(columnIndex) | setNull is used to set a Null parameter used for all column types.                              |    :warning:   |
| setReal(columnIndex, value) | setReal sets a real parameter used for REAL column types.                              |    :warning:   |
| setSmallInt(columnIndex, value) | Sets an integer parameter used for SMALLINT column types                              |    :warning:   |
| setString(columnIndex, value) | Sets a string parameter used for CHAR, VARCHAR column types; ASCII only, not suitable for strings containing Unicode characters                              |    :warning:   |
| setText(columnIndex, value) | setText is used to specify the values for TEXT column types.                              |    :warning:   |
| setTime(columnIndex, value, format) | Sets a Time parameter used for TIME column types (hour, min, sec). You cannot set milliseconds (mls).                              |    :warning:   |
| setTimestamp(columnIndex, value, format) | Sets a Timestamp parameter used for TIMESTAMP column types                              |    :warning:   |
| setTinyInt(columnIndex, value) | Sets an integer parameter used for TINYINT column types                              |    :warning:   |

#### $.db.ResultSet

| Method| Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| close() | Closes the ResultSet                              |    :warning:   |
| getBigInt(columnIndex) | Returns a ctypes.Int64 value of the specified column. getBigInt is used for BIGINT column types.                              |    :warning:   |
| getBlob(columnIndex) | Returns an ArrayBuffer value of the specified column. getBlob is used for BLOB column types.                              |    :warning:   |
| getBString(columnIndex) | Returns an ArrayBuffer object of the specified column. getBString is used for BINARY and VARBINARY column types.                              |    ❌  |
| getClob(columnIndex) | Returns a string value of the specified column. getClob is used for CLOB column types.                              |    :warning:   |
| getDate(columnIndex) | Used to retrieve the value of a DATE column in a ResultSet.                              |    :warning:   |
| getDecimal(columnIndex) | Returns a number value of the specified column. getDecimal is used for DECIMAL column types.                              |    :warning:   |
| getDouble(columnIndex) | Returns a number value of the specified column. getDouble is used for DOUBLE column types.                              |    :warning:   |
| getFloat(columnIndex) | Returns a number value of the specified column. getFloat is used for FLOAT column types.                              |    :warning:   |
| getInteger(columnIndex) | Returns an integer value of the specified column, for TINYINT, SMALLINT, INT, and BIGINT column types.                              |    :warning:   |
| getMetaData() | Returns the metadata of the result set                              |    :warning:   |
| getNClob(columnIndex) | Returns a string value of the specified column. getNClob is used for NCLOB and TEXT column types.                              |    :warning:   |
| getNString(columnIndex) | Returns a string value of the specified column. getNString is used for NCHAR, NVARCHAR, SHORTTEXT column types.                              |    :warning:   |
| getReal(columnIndex) | Returns a number value of the specified column. getReal is used for REAL column types.                              |    :warning:   |
| getSeconddate(columnIndex) | Used to retrieve the value of a SECONDDATE column in a ResultSet.                              |    ❌  |
| getString(columnIndex) | Returns a string value of the specified column. getString is used for CHAR and VARCHAR column types. ASCII only, not suitable for strings containing Unicode characters.                              |    :warning:   |
| getText(columnIndex) | Returns a string value of the specified column. getText is used for TEXT column types.                              |    :warning:   |
| getTime(columnIndex) | Used to retrieve the value of a TIME column in a ResultSet.                              |    :warning:   |
| getTimestamp(columnIndex) | Used to retrieve the value of a TIMESTAMP column in a ResultSet.                              |    :warning:   |
| isClosed() |Checks if the ResultSet is closed.                              |    :warning:   |
| next() | Fetches the next row                              |    :warning:   |

#### $.db.ResultSetMetaData

| Method| Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| getCatalogName(columnIndex) | Returns the catalog name for the specified column                              |    :warning:   |
| getColumnCount() |Returns the number of the columns in the result set                              |    :warning:   |
| getColumnDisplaySize(columnIndex) | Returns the column display size of the specified column                              |    :warning:   |
| getColumnLabel(columnIndex) | Returns the alias or name of the specified column                              |    :warning:   |
| getColumnName(columnIndex) | Returns the name of the specified column                              |    :warning:   |
| getColumnType(columnIndex) | Returns the type of the specified column                              |    :warning:   |
| getColumnTypeName(columnIndex) | Returns the name of the specified column type                              |    :warning:   |
| getPrecisioncolumnIndex() | Returns the precision of the specified column                              |    :warning:   |
| getScale(columnIndex) | Returns the scale of the specified column                              |    :warning:   |
| getTableName(columnIndex) | Returns the table name for the specified column                              |    :warning:   |

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.



