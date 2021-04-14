## Parser for xsodata

The information on how to develop the design-time data-persistence model for an XSK application using the XSODATA syntax

### Reference

* SAP Help

> https://help.sap.com/viewer/b3d0daf2a98e49ada00bf31b7ca7a42e/2.0.03/en-US/502dbde2cbeb4f27b0e9b9887b0097b7.html
> https://help.sap.com/viewer/4505d0bdaf4948449b7f7379d24d0f0d/2.0.03/en-US/02e91608eb174dcea6d544aad6ea2e12.html

* Which syntax is supported from the parser

| hdbview syntax (Hana v1) | hdbview syntax (XSKViewParser) | Comments    |
|-------------------------|--------------------------------|--------------|
| schema                  | schema                         |              |
| query                   | query                          |              |
| public                  | public                         | default=true |
| depends_on              | depends_on                     |              |
| depends_on_table        | depends_on_table               |              |
| depends_on_view         | depends_on_view                |              |

* Link to grammer definition:

* Issues

> https://github.com/SAP/xsk/issues/28

> https://github.com/SAP/xsk/issues/62

> https://github.com/SAP/xsk/issues/47

> https://github.com/SAP/xsk/issues/108

* Sample

> https://github.com/SAP/xsk/tree/main/samples/hdb-view

* Modules

> https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbview

> https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/main/java/com/sap/xsk/hdb/ds/parser/hdbview

* Tests
> https://github.com/SAP/xsk/tree/main/modules/parsers/parser-hdbview/com.sap.xsk.parser.hdbview/src/test/java
> https://github.com/SAP/xsk/tree/main/modules/engines/engine-core/src/test/java/com/sap/xsk/hdb/ds/test/XSKViewParserTest.java

