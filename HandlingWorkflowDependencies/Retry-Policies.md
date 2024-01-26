Workflow actions that communicate with external dependencies can be configured for [automatic retry in the case of failure](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-exception-handling#retry-policies). Although automatic reties are desirable in a production workflow, they are less useful in a unit test which is focussing on testing the workflow functionality and needs to complete relatively quickly. For example, a workflow with a HTTP action configured to retry 4 times with an exponential back-off is going to take a while to run when testing a scenario where the called service returns a HTTP 500 response.

The testing framework will automatically modify a workflow to remove retry policies for the following action types and replace with a retry policy of type `none`. This feature ensures that failure scenarios can be tested without automatic retries and long test durations. For each type of action, the replacement is enabled or disabled by a configuration option in the `testConfiguration.json` file:

| Action Type | Configuration Option |
|:------------|:---------------------|
| HTTP | workflow.removeHttpRetryConfiguration |
| Managed API connection | workflow.removeManagedApiConnectionRetryConfiguration |

For each configuration option the default value is `true`, i.e. the retry policy is replaced.

As an example, this HTTP action includes an exponential retry policy that retries 4 times:

```json
"Get_Record": {
    "type": "Http",
    "inputs": {
        "method": "GET",
        "uri": "http://something.com/api/v1",
        "retryPolicy": {
            "type": "exponential",
            "count": 4,
            "interval": "PT7S",
            "minimumInterval": "PT5S",
            "maximumInterval": "PT30S"
        }
    }
}
```

The testing framework will replace the existing retry policy with a new policy of type `none`:

```json
"Get_Record": {
    "type": "Http",
    "inputs": {
        "method": "GET",
        "uri": "http://something.com/api/v1",
        "retryPolicy": {
            "type": "none"
        }
    }
}
```

The test execution log will include logging to show which actions have been updated:

```txt
Updating workflow HTTP actions to remove any existing Retry policies and replace with a 'none' policy:
    Get_Record
```

A similar message is logged when updating actions using managed API connections:

```
Updating workflow actions that use a managed API connection to remove any existing Retry policies and replace with a 'none' policy:
    Create_Account_In_Salesforce
    Update_Account_In_Salesforce
```
> Built-in connections are replaced with HTTP actions (with a `none` retry policy) and therefore there is no need to replace the retry policy for a built-in connection.