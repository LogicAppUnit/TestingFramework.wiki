This is an example of JSON request message content for a mocked _Service Bus Send Message_ action.

## Request

The name of the topic or queue is located in the `entityName` field. The content of the Service Bus message is located in the `message.contentData` field.

```json
{
  "entityName": "customer-topic",
  "message": {
    "contentData": {
      "id": 12345,
      "title": "Mr",
      "firstName": "Peter",
      "lastName": "Smith",
      "dateOfBirth": "1970-04-25",
      "language": {
        "code": "en-GB",
        "name": "English (United Kingdom)"
      }
    },
    "contentType": "application/json",
    "sessionId": "12345",
    "userProperties": {
      "entityId": 12345,
      "entityType": "customer"
    },
    "messageId": "ff421d65-5be6-4084-b748-af490100c9a5",
    "label": "customer-12345"
  }
}
```

## Successful Response

The test case should respond with a HTTP 200 (OK) status code. The action does not generate any response content.

