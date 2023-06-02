This is an example of JSON request and response message content for a mocked SMTP `Send Email` action.

## Request

The exact fields will depend on how the `Send Email` action is configured in the workflow definition.

```json
{
    "from": "do.not.reply@logicappunit.net",
    "to": "support@logicappunit.net",
    "subject": "This is the subject line",
    "body": "<html><body>This is the body of the email</body></html>",
    "importance": "Normal",
    "isHTML": true
}
```

## Successful Response

This response indicates that the email was sent successfully:

```json
{
    "statusCode": "OK",
    "body": null
}
```
