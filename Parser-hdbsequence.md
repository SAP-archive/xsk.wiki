# Parser for hdbsequence

The information on how to develop the design-time data-persistence model for an XSK application using the HDBSequence syntax

# Reference
* SAP Help
> https://help.sap.com/viewer/cc2b23beaa3344aebffa2f6e717df049/2.0.03/en-US/a1e95af655ee4e00bd9183518d1fa5c5.html

* Sample Hana version 1 syntax
```
schema= "TEST_DUMMY";
start_with= 10;
maxvalue= 30;
nomaxvalue=false;
minvalue= 1;
nominvalue=true;
cycles= false;
reset_by= "SELECT T1.\"Column2\" FROM \"MYSCHEMA\".\"com.acme.test.tables::MY_TABLE1\" AS T1 LEFT JOIN \"MYSCHEMA\".\"com.acme.test.tables::MY_TABLE2\" AS T2 ON T1.\"Column1\" = T2.\"Column1\"";
depends_on=["com.acme.test.tables::MY_TABLE1", "com.acme.test.tables::MY_TABLE2"];
```
* Sample Hana version 2 syntax
```
SEQUENCE "com.sap.hana.example::CUSTOMER_ID" 
RESET BY 
SELECT IFNULL(MAX(ID), 0) + 1 FROM "com.sap.hana.example::CUSTOMERS"
```
* Issues
> https://github.com/SAP/xsk/issues/100
> https://github.com/SAP/xsk/issues/25

* Parser behaviour
Parser will follow the order of properties as mentioned in documentation(for HANA 1). TO DO: make it order independent.

* Modules
> https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbsequence
> https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/main/java/com/sap/xsk/hdb/ds/parser/hdbsequence (TO DO: check link after merge with main)

* Tests
>https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/test/java/com/sap/xsk/hdb/ds/test/parser/XSKHDBSequenceParserTest.java(TO DO: check link after merge with main)
>https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/test/java/com/sap/xsk/hdb/ds/test/processors/HDBSequenceProcessorsTest.java(TO DO: check link after merge with main)

