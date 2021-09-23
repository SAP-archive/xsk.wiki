## Parser for hdbti

The information on how to develop the design-time data-persistence model for an XSK application using the HDBTI syntax

### Reference

* SAP Help

> https://help.sap.com/viewer/b3d0daf2a98e49ada00bf31b7ca7a42e/1.0.12/en-US/5450fefd5a7549888883def4836cd41c.html

* Sample Hana XS Classic and XS Advanced syntax:

```
 import = [
            {
                table = "myTable";
                schema = "mySchema";
                file = "sap.ti2.demo:myData.csv";
                header = false;
                delimField = ";";
                keys = [ "GROUP_TYPE" : "BW_CUBE"];
            },

            {
                table = "sap.ti2.demo::myTable";
                file = "sap.ti2.demo:myData2.csv";
                header = false;
                delimField = ";";
                keys = [ "GROUP_TYPE" : "BW_CUBE"];
            }
         ];
```

* Parser specific details

**Parser do not allow duplicate properties.**

The order of the table's properties, as well as column's and index's properties is not taken into account when table definition is parsed. 
Exception will be thrown if a property is defined more than once in the *.hdbtable file. Also, additional exception will be thrown in case a mandatory field is missing.

* Issues

> https://github.com/SAP/xsk/issues/27

> https://github.com/SAP/xsk/issues/46

> https://github.com/SAP/xsk/issues/65

> https://github.com/SAP/xsk/issues/171

> https://github.com/SAP/xsk/issues/176

* Sample

> https://github.com/SAP/xsk/tree/main/samples/hdb-simple

* Modules

> https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbtable

> https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/main/java/com/sap/xsk/hdb/ds/parser/hdbtable

* Unit Tests

> https://github.com/SAP/xsk/blob/5d4a0179e43825a99a623dd1c34a17c42d822813/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/XSKTableParserTest.java

* Integration Tests
> https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/itest/hdbtable

MySQL database escapes string values differently : 

https://github.com/SAP/xsk/blob/3803c76470327a68e0e795997fc1bbdd722abbd8/modules/engines/engine-hdb/src/main/java/com/sap/xsk/utils/XSKHDBUtils.java#L132

PostgreSQL database uses escape symbol to distinguish table name only. Columns, indices, foreign keys, primary keys and unique constraints are not escaped.

https://github.com/SAP/xsk/blob/3803c76470327a68e0e795997fc1bbdd722abbd8/modules/engines/engine-hdb/src/main/java/com/sap/xsk/hdb/ds/processors/table/XSKTableCreateProcessor.java#L55






