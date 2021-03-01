## Parser for hdbtable

The information on how to develop the design-time data-persistence model for an XSK application using the HDBTable syntax

### Reference

* SAP Help

> https://help.sap.com/viewer/cc2b23beaa3344aebffa2f6e717df049/2.0.03/en-US/89cbf999e6004be3a5324b8f9ef0c53f.html

* Sample syntax

```
table.schemaName = "MYSCHEMA";
table.tableType = COLUMNSTORE;
table.columns = [
	{name = "Col1"; sqlType = VARCHAR; nullable = false; length = 20; comment = "dummy comment";},
	{name = "Col2"; sqlType = INTEGER; nullable = false;},
	{name = "Col3"; sqlType = NVARCHAR; nullable = true; length = 20; defaultValue = "Defaultvalue";},
	{name = "Col4"; sqlType = DECIMAL; nullable = false; precision = 2; scale = 3;}];
table.indexes =  [
	{name = "MYINDEX1"; unique = true; indexColumns = ["Col2"];},
	{name = "MYINDEX2"; unique = true; indexColumns = ["Col1", "Col4"];}];
table.primaryKey.pkcolumns = ["Col1", "Col2"];
```

* Issues

> https://github.com/SAP/xsk/issues/27

> https://github.com/SAP/xsk/issues/46

> https://github.com/SAP/xsk/issues/65

* Sample

> https://github.com/SAP/xsk/tree/main/samples/hdb-simple

* Modules

> https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbtable

> https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/main/java/com/sap/xsk/hdb/ds/parser/hdbtable

