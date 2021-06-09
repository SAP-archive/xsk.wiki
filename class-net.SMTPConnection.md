## $.net.SMTPConnection Class

Class for sending $.net.Mail objects via SMTP connection.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.SMTPConnection.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/net

* Sample usage:

```javascript
var subscribers = ["mike@sap.com", "daniel@sap.com", "john@sap.com"];

var smtpConnection = new $.net.SMTPConnection();

var mail = new $.net.Mail({ sender: "manager@sap.com",
    subject: "Promotion Notice",
    subjectEncoding: "UTF-8",
    parts: [new $.net.Mail.Part({
        type: $.net.Mail.Part.TYPE_TEXT,
        contentType: "text/html",
        encoding: "UTF-8"
    })]
});

for (var i = 0; i < subscribers.length; ++i) {
    mail.to = subscribers[i];
    mail.parts[0].text = "Dear " + subscribers[i].split("@")[0] + ", you have been promoted to expert developer. Congratulations!";
    smtpConnection.send(mail);
}

smtpConnection.close();
```

* Coverage


| Methods    | Return Type | Description                                                     | Status |
|------------|-------------|-----------------------------------------------------------------|:--------:|
| close() | void | Closes the SMTP connection. | ❌ |
| isClosed() | boolean | Checks if the connection is already closed. | ❌ |
| send(Mail) | object | Accepts the net.Mail class. The returned object contains two properties: 'messageId' and 'finalReply'. The property 'messageId' contains the generated messageId and the property 'finalReply' contains the last reply from the mail server. Throws an error if the parameter is not valid or the sending fails.| ❌ |
| close() | void | Closes the SMTP connection. | ❌ |


* Issues

> https://github.com/SAP/xsk/issues/19

* Unit Tests ❌


* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.