# Parser for hdbsequence

The information on how to develop the design-time data-persistence model for an XSK application using the HDBSequence syntax

# Reference
* SAP Help
> * SAP HANA XS Classic: https://help.sap.com/viewer/cc2b23beaa3344aebffa2f6e717df049/2.0.03/en-US/a1e95af655ee4e00bd9183518d1fa5c5.html
> * SAP HANA XS Advanced: https://help.sap.com/viewer/4fe29514fd584807ac9f2a04f6754767/1.0.12/en-US/20d509277519101489029c064d468c5d.html

* Sample Hana XS Classic syntax:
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
* Sample Hana XS Advanced syntax
```
SEQUENCE "com.sap.hana.example::CUSTOMER_ID" 
RESET BY 
SELECT IFNULL(MAX(ID), 0) + 1 FROM "com.sap.hana.example::CUSTOMERS"
```
* Issues
> * https://github.com/SAP/xsk/issues/100
> * https://github.com/SAP/xsk/issues/25
> * https://github.com/SAP/xsk/issues/138
> * https://github.com/SAP/xsk/issues/137
> * https://github.com/SAP/xsk/issues/117
> * https://github.com/SAP/xsk/issues/116

* Parser behaviour
Parser is independent from properties order. However, exception will be thrown if one property is defined more than once in the *.hdbsequencefile. Also, additional exception will be thrown in case a mandatory field is missing. Parser would not care about depends_on, depends_on_view, depends_on_table properties due to the fact HANA XS Advanced handles sequences as expected with **reset_by** being provided and **depends_on_** fields are not.

* Modules
> * https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbsequence
> * https://github.com/SAP/xsk/tree/main/modules/engines/engine-hdb/src/main/java/com/sap/xsk/hdb/ds/parser/hdbsequence

* Unit Tests
> * https://github.com/SAP/xsk/blob/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/parser/XSKHDBSequenceParserTest.java
> * https://github.com/SAP/xsk/blob/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/processors/HDBSequenceProcessorsTest.java

* Integration Tests
> * https://github.com/SAP/xsk/blob/main/modules/engines/engine-hdb/src/test/java/com/sap/xsk/hdb/ds/test/itest/hdbsequence/XSKHDBSequenceParserPostgreSQLITCase.java

