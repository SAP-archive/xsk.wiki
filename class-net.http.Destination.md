## $.net.http.Destination Class

Returns the network destination with the given name. A network destination contains metadata, for example, host name and port number. A network destination can also contain custom properties.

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

* new Destination(package, objectName) - Throws an error if no valid network destination is found with the given name

| Name	| Type | Argument | Description |
|-------|------|----------|-------------|
| package | string | required | The package where the destination is located. |
| objectName | string | required | The name of the destination file. |

* Coverage

| Members      | Type | Description                                            | Status |
|--------------|------|--------------------------------------------------------|:------:|
| host | string | Property used to retrieve the host defined in a network destination | ❌ |
| port | number | Property used to retrieve the port defined in a network destination | ❌ |


* Issues

> https://github.com/SAP/xsk/issues/20

* Unit Tests ❌


* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.