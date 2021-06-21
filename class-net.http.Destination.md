## $.net.http.Destination Class

HTTP(s) destination that holds metadata, for example: host, port, useSSL. The destination can be retrieved from the database with $.net.http.readDestination.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.Destination.html
> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.http.Destination.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/http

* Sample usage:

```javascript
//create $.net.http.Destination by passing the package and file name of the config file
var destination = new $.net.http.Destination("xsk", "config");
```

* Issues

> https://github.com/SAP/xsk/issues/20

* Unit Tests ❌


* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.