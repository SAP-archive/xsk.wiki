## $.net.Mail Class

Class for constructing and sending multipart emails.

### Reference

* SAP Help

> https://help.sap.com/doc/3de842783af24336b6305a3c0223a369/2.0.03/en-US/$.net.Mail.html

* Module

> https://github.com/SAP/xsk/tree/main/modules/api/api-xsjs/src/main/resources/xsk/net

* Sample usage:

```javascript
//create empty $.net.Mail
var mail = new $.net.Mail();
```

```javascript
let net = $.net;
let response = require('http/v4/response');

//create email from JS Object and send
let mail = new $.net.Mail({
    sender: {address: "sender@sap.com"},
    to: [{ name: "John Doe", address: "john.doe@sap.com", nameEncoding: "US-ASCII"}, {name: "Jane Doe", address: "jane.doe@sap.com"}],
    cc: ["cc1@sap.com", {address: "cc2@sap.com"}],
    bcc: [{ name: "Jonnie Doe", address: "jonnie.doe@sap.com"}],
    subject: "subject",
    subjectEncoding: "UTF-8",
    parts: [ new $.net.Mail.Part({
        type: $.net.Mail.Part.TYPE_TEXT,
        text: "The body of the mail.",
        contentType: "text/plain",
        encoding: "UTF-8",
    })]
});

//return value is mocked as send is now a void method
let returnValue = mail.send();
let response_msg = "MessageId = " + returnValue.messageId + ", final reply = " + returnValue.finalReply;

response.println(response_msg);
```

```javascript
let net = $.net;
var response = require('http/v4/response');

var mail = new net.Mail();
mail.subject = "About what the email is."
mail.subjectEncoding = "UTF-8";
mail.sender = {address: "from@sap.com"};
mail.to.push({name: "John Doe", address: "john.doe@sap.com", nameEncoding: "US-ASCII"});
mail.cc = [{name: "Cc1", address: "cc1@recepient.com"}, {address: "cc2@recepient.com"}];
mail.parts.push(new net.Mail.Part({type: net.Mail.Part.TYPE_TEXT, text: 'Text'}));

var returnValue;
var response = "";

try {
    //the return value is mocked as send is now a void method
    returnValue = mail.send();
} catch(error) {
    response = "Error occurred:" + error.message;
}
response_msg = "MessageId = " + returnValue.messageId + ", final reply = " + returnValue.finalReply;

response.println(response_msg);
```

* new Mail(MailObject)

| Name	| Type | Argument | Description |
|-------|------|----------|-------------|
| MailObject | object | optional | JS object containing different part of the email in JSON format. Supported properties are {'sender', 'to', 'cc', 'bcc', 'subject', 'subjectEncoding', 'parts'}. |

* Coverage

| Classes      | Description                                            | Status |
|--------------|--------------------------------------------------------|:--------:|
| [Part](class-net.Mail.Part) | Class for constructing email parts. |    ✅   |

| Members      | Type | Description                                            | Status |
|--------------|------|--------------------------------------------------------|:--------:|
| bcc | array | Property used for initializing "bcc" property of the mail. It is an array containing objects with three properties. The first one is the name of the person, the second one is the actual mail address, the third one is the name encoding ex. {name: "John Doe", address: "john.doe@sap.com", nameEncoding: "UTF-8"} or {name: "John Doe", address: "john.doe@sap.com"} or {address: "john.doe@sap.com"} or just "john.doe@sap.com". The name and the name encoding of the person can be skipped, but the mail address cannot. If 'address' property is not set, the mail won't be send at all. |    ✅   |
| cc | array | Property used for initializing "cc" property of the mail. It is an array containing objects with three properties. The first one is the name of the person, the second one is the actual mail address, the third one is the name encoding ex. {name: "John Doe", address: "john.doe@sap.com", nameEncoding: "UTF-8"} or {name: "John Doe", address: "john.doe@sap.com"} or {address: "john.doe@sap.com"} or just "john.doe@sap.com". The name and the name encoding of the person can be skipped, but the mail address cannot. If 'address' property is not set, the mail won't be send at all. |    ✅   |
| parts | array | Property used for initializing "parts" property of the mail. It is an array containing $.net.Mail.Part() objects. |    ✅   |
| sender | object | Property used for initializing "sender" property of the mail. The object contains three properties. The first one is the name of the person, the second one is the actual mail address, the third one is the name encoding ex. {name: "John Doe", address: "john.doe@sap.com", nameEncoding: "UTF-8"} or {name: "John Doe", address: "john.doe@sap.com"} or {address: "john.doe@sap.com"} or just "john.doe@sap.com". The name and the name encoding of the person can be skipped, but the mail address cannot. If 'address' property is not set, the mail won't be send at all. The "sender" property is a mandatory field, if it is not set or is not set properly the mail won't be sent. |    ✅   |
| subject | string | Property used for initializing "subject" property of the mail. |    ✅   |
| subjectEncoding | string | Property used for initializing "subjectEncoding" property of the mail. It is the encoding of the subject. If this property is not set, the default value is "UTF-8". |    ✅   |
| to | array | Property used for initializing "to" property of the mail. It is an array containing objects with three properties. The first one is the name of the person, the second one is the actual mail address, the third one is the name encoding ex. {name: "John Doe", address: "john.doe@sap.com", nameEncoding: "UTF-8"} or {name: "John Doe", address: "john.doe@sap.com"} or {address: "john.doe@sap.com"} or just "john.doe@sap.com". The name and the name encoding of the person can be skipped, but the mail address cannot. If 'address' property is not set, the mail won't be send at all. |    ✅   |

| Methods    | Return Type | Description                                                     | Status |
|------------|-------------|-----------------------------------------------------------------|:--------:|
| send() | object | Returns and object that contains two properties: 'messageId' and 'finalReply'. The property 'messageId' contains the generated messageId and the property 'finalReply' contains the last reply from the mail server. It throws an error if anything is missing or there is a problem during sending/setting properties. | ✅ |


* Issues

> https://github.com/SAP/xsk/issues/19

* Unit Tests

> https://github.com/SAP/xsk/tree/main/modules/engines/engine-xsjs/src/test/resources/test/xsk/net/net.xsjs

* Integration Tests ❌

### Wiki icons legend

✅ - Feature implemented and working as supposed. <br />
:warning: - Feature partially implemented and needs to be finished. <br />
❌ - Feature not implemented yet.