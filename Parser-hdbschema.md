## Parser for Schemas (.hdbschema)

The information on how to develop the design-time data-persistence model for an XSK application using the HDBSchema syntax

### Reference

* SAP Help

> https://help.sap.com/viewer/cc2b23beaa3344aebffa2f6e717df049/2.0.02/en-US/8a825cbbe16a45a08987d9940d9f9f0f.html

* Example Artifact Code

```
schema_name="MYSCHEMA";
```

* Issues

> https://github.com/SAP/xsk/issues/39

* Sample
> ..

* Modules

> * https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbschema
> * https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/main/java/com/sap/xsk/hdb/ds/parser/hdbschema

* Unit Tests
> * https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/parser/XSKSchemaParserTest.java
> * https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/processors/XSKSchemaProcessorTest.java

* Integration Tests
> * https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/itest/java/com/sap/xsk/hdb/ds/itest/hdbschema/XSKHDBSchemaParserHanaITTest.java
