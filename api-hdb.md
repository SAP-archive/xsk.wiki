## $.hdb API

This namespace provides means for seamless HANA database access. It is intended to be a replacement for the older $.db namespace. The fundamental goal of the new interface is to ensure simplicity, convenience, completeness, and performance.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.hdb.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/hdb

* Sample usage:
```javascript
var hdb = $.hdb;
var response = require('http/v4/response');
var conn = hdb.getConnection();

conn.executeUpdate('CREATE SCHEMA EXAMPLE');
conn.executeUpdate("CREATE TABLE EXAMPLE.TEST_METADATA( ID INT NOT NULL, WEIGHT FLOAT)");
conn.executeUpdate("INSERT INTO EXAMPLE.TEST_METADATA (ID, WEIGHT) VALUES(14, 45.7)");
conn.commit();
var resultSet = conn.executeQuery('SELECT * FROM EXAMPLE.TEST_METADATA');
var columnsMetadata = resultSet.metadata.columns;
var columnCount = columnsMetadata.length;
var body = "";
for (var i = 0; i < columnCount; i++) {
	body += "Column " + (i + 1) + " metadata:\n";
	body += "  Catalog name: " + columnsMetadata[i].catalogName + "\n";
	body += "  Display size: " + columnsMetadata[i].displaySize + "\n";
	body += "  Label:        " + columnsMetadata[i].label + "\n";
	body += "  Name:         " + columnsMetadata[i].name + "\n";
	body += "  Type:         " + columnsMetadata[i].type + "\n";
	body += "  Type name:    " + columnsMetadata[i].typeName + "\n";
	body += "  Precision:    " + columnsMetadata[i].precision + "\n";
	body += "  Scale:        " + columnsMetadata[i].scale + "\n";
	body += "  Table name:   " + columnsMetadata[i].tableName + "\n";
	body += "  Is nullable:  " + (columnsMetadata[i].isNullable ? "true" : "false") + "\n\n";
}

conn.executeUpdate('DROP TABLE EXAMPLE.TEST_METADATA');
conn.executeUpdate('DROP SCHEMA EXAMPLE');
response.contentType = "text/plain";
response.println(body);

```

> 

### Coverage

#### $.hdb

| Method      | Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| getConnection()         | Returns a connection to the database        |   ✅   |





✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.
