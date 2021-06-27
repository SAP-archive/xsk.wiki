## $.net.SMTPConnection Class

Class for sending $.net.Mail objects via SMTP connection.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.SMTPConnection.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/net

* Sample usage:

```javascript
var net = $.net
var response = require('http/v4/response');

//create email from JS Object and send
var mail = new net.Mail({
   sender: {address: "sender@sap.com"},
   to: [{ name: "John Doe", address: "john.doe@sap.com", nameEncoding: "US-ASCII"}, {name: "Jane Doe", address: "jane.doe@sap.com"}],
   cc: ["cc1@sap.com", {address: "cc2@sap.com"}],
   bcc: [{ name: "Jonnie Doe", address: "jonnie.doe@sap.com"}],
   subject: "subject",
   subjectEncoding: "UTF-8",
   parts: [ new net.Mail.Part({
       type: net.Mail.Part.TYPE_TEXT,
       text: "The body of the mail.",
       contentType: "text/plain",
       encoding: "UTF-8",
   })]
});

var smtp = new net.SMTPConnection();
smtp.send(mail);
```

* Coverage


| Methods    | Return Type | Description                                                     | Status |
|------------|-------------|-----------------------------------------------------------------|:--------:|
| close() | void | Mocked. The SMTP Connection is now automatically closed after calling the send method. | ✅ |
| isClosed() | boolean | Mocked. The SMTP Connection is always closed. | ✅ |
| send(Mail) | void | Accepts and sends the net.Mail class.| ✅ |


* Issues

> https://github.com/SAP/xsk/issues/19

* Unit Tests

> https://github.com/SAP/xsk/tree/main/modules/engines/engine-xsjs/src/test/resources/test/xsk/net/net.xsjs

* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.