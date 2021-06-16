## $.import API

Imports a server-side JavaScript library artifact. The library is a design-time artifact located in the repository. JavaScript library design-time artifacts have the suffix '.xsjslib'.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.html#import

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/import

* Sample usage:
```javascript
var mathlib = $.import("sap.myapp.lib","math");
var response = require('http/v4/response');

var square = mathlib.square(6);
var multiply = mathlib.multiply(4,9);
var division = mathlib.division(9,3);

response.print("number is "+ square);
response.print("devision = "+division);
response.print("multiply = "+multiply);
```

* Issues

> https://github.com/SAP/xsk/issues/18







