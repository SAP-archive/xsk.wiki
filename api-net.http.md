## $.net.http API

Represents the http namespace with its fields.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.http.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/http

* Sample usage:

```javascript
let http = $.net.http;
```

* Coverage

| Classes      | Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| [Destination](class-net.http.Destination) | Contains metadata, for example, host name, port number and custom values. |    :warning:   |
| [Client](class-net.http.Client) | HTTP(s) Client for outbound connectivity. This client supports HTTP and HTTPs connections over HTTP or SOCKS proxy.     |    :warning:   |
| [Request](class-net.http.Request) | Request class to be used with HTTP client.                      |    :warning:   |

| Methods    | Description                                                     | Status |
|------------|-----------------------------------------------------------------|:--------:|
| readDestination(package, objectName)| Returns the HTTP destination with the given name as a Destination object. |    :warning:   |


* Issues

> https://github.com/SAP/xsk/issues/20

* Unit Tests ❌


* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.