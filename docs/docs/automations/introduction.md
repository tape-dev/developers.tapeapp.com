# Automations

> Write your own JavaScript in automations to filter, calculate and call the Tape API or other services.

Write your own JavaScript in automations to filter, calculate and call the Tape API or other services.

![The automation editor with the trigger When a record is updated, a filter on the Automation field and the action Update the current record](https://developers.tapeapp.com/assets/images/automation-editor-bc913d1aafd5d43eb31bf0fd6a31df55.png)

An automation belongs to one app: it starts on a trigger, checks optional filters, and runs a list of actions. You build it in the automation editor in Tape. These pages cover the JavaScript you write inside it.

> Want to create or run automations from your own code?
> 
> Use the [Automation API](https://developers.tapeapp.com/docs/api/resource/automation/overview). It creates, changes and runs automations over HTTP. An AI assistant does the same through the [Tape MCP server](https://developers.tapeapp.com/docs/mcp/overview).

> Coming from Podio?
> 
> Automations take the place of Podio flows and Globiflow. Rebuild each flow in the automation editor, or [move it with the Automation API](https://developers.tapeapp.com/docs/guide/api/coming-from-podio#move-your-flows).

## Execution environment

All scripts in automations are JavaScript, as in the [calculation field](https://help.tapeapp.com/en/articles/18449157-calculation-syntax-examples). Where you write the script decides what it can do:

| Where | Code | Typical use |
| --- | --- | --- |
| Script filter | Synchronous only | Decide if the automation continues |
| **Perform a calculation** action | Synchronous only | Store a value in a variable |
| **Execute a script** action | Synchronous and asynchronous | Call the Tape API or other services |

### Synchronous code

Use synchronous code in script filters and in the **Perform a calculation** action. The last expression is the result.

Each field of the record is a variable, named after the record name of the app, `field` and the field name, for example `task_field_amount`. In the examples, `some_number_field_value` stands for such a variable. The [code editor](https://help.tapeapp.com/en/articles/18448952-execute-script-action) lists the exact names.

In a script filter, the result must be `true` or `false`:

```js
some_number_field_value >= 1000
```

```js
(some_number_field_value % 2 === 0) && (some_number_field_value < 50)
```

In **Perform a calculation**, Tape stores the result in a variable:

```js
some_number_field_value * 1000
```

```js
some_number_field_value < 100 ? some_number_field_value : 100;
```

Promises and `async`/`await` don't work here. Need them? Use an **Execute a script** action instead.

> Need functions or more than one statement?
> 
> Wrap your code in an immediately invoked function expression (IIFE) and return the result.

```js
(function yourFunctionName() {
  let variable1 = 1337;

  function yourSubFunctionName1() {
    return false;
  }

  function yourSubFunctionName2() {
    return true;
  }

  // ... more code

  return yourSubFunctionName1() || yourSubFunctionName2();
})();
```

### Asynchronous code

Use the **Execute a script** action to run asynchronous code. Add it in the automation editor with **Add action**. We recommend [async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) over plain promises.

**Execute a script** gives you more APIs, modules and functions. The code editor shows autocompletion and types for all of them.

#### Tape API client

Use the `tape` client to call the [Tape API](https://developers.tapeapp.com/docs/api/introduction). It covers everything the action blocks don't, and gives you more control.

```js
const { data, headers } = await tape.Record.get(1234);

console.log(JSON.stringify(data, null, 2));
```

`data` is the record itself, with `record_id`, `title` and `fields`. You don't need to handle authentication. Each run gets its own [automation API key](https://developers.tapeapp.com/docs/api/authentication#automation-api-key), valid for that run. It has no user behind it, so some calls fail with it, for example creating an app or a webhook. Those need your own key.

> Setting your own key with `tape.setApiKey()`?
> 
> Your user API key or personal access token then applies to all following actions too, including action blocks, because they use the same client.

The ID of the record that started the run is in `current_record_id`. Load the record to get the ID of its app and the ID and slug (`external_id`) of its fields:

```js
const { data } = await tape.Record.get(current_record_id);

console.log('App ID: ' + data.app_id);

for (const field of data.fields) {
  console.log(field.label + ': ' + field.field_id + ', ' + field.external_id);
}
```

-   A field without a value isn't in `fields`. To see all fields of an app, use [Retrieve a single app](https://developers.tapeapp.com/docs/api/resource/app#retrieve-a-single-app).
-   Runs that start with **Webhook received** or **On schedule** have no current record. With **Record deleted**, loading the record fails with the error `record_deleted`.
-   To change the current record, use a [custom variable](#custom-variables) and the action **Update the current record**. To change another record from the script, use `tape.Record.update()` with the record ID and the new `fields`. It needs no token of your own.

#### HTTP client

Use the `http` client to call other services, like the **Send a HTTP request** action does.

```js
const { data, headers } = await http.get('https://jsonplaceholder.typicode.com/posts');

console.log(JSON.stringify(data, null, 2));
console.log(JSON.stringify(headers, null, 2));
```

`http` also has `post`, `put`, `patch` and `delete`. Pass request headers in the `headers` option and a body in `data`. Use `upload` to send a file from a URL and `postFormData` to send form data. A response with the content type `application/json` arrives parsed in `data`, any other response as text.

An error status doesn't make the call fail. Check `statusCode` and [throw an error](https://developers.tapeapp.com/docs/automations/troubleshooting/automations-troubleshooting-errors#throwing-custom-errors) to stop the run:

```js
const { data, statusCode } = await http.get('https://api.acme.com/v1/rates?base=EUR', {
  headers: { Authorization: 'Bearer YOUR_RATES_SERVICE_KEY' },
});

if (statusCode !== 200) {
  throw new Error(`Rate service returned ${statusCode}`);
}

var_usd_rate = data.rates.USD;
```

-   **The request fails with a certificate error?** The certificate of the other server is expired, incomplete, self-signed or made for another address. Ask the owner of the server to fix it.
-   **A web page gets a CORS error?** Browsers block requests from a page to another site that doesn't allow them. Scripts in automations run on Tape's servers, so CORS doesn't apply to them. Make the request in an automation or on your own server instead.

Does the other service only accept known IP addresses? Allow the [IP addresses of automations](https://help.tapeapp.com/en/articles/18448976-automation-ip-addresses) in its firewall.

### Custom variables

These actions create variables you can use in all following actions:

-   **Perform a calculation**
-   **Execute a script**
-   **Send a HTTP request**
-   **Send an API request**
-   **Create a PDF**
-   **Create a web link for the current record**
-   **Rollup collected values**

A variable exists only after the action that creates it. It has no block scope. A `const` or `let` inside a script exists only in that script. A later action with the same variable name overwrites the value.

In **Execute a script**, assign the value to the variable of the action. Its name is `var_` plus its label in lower case, with other characters as `_`: the label `USD rate` becomes `var_usd_rate`. To save the value in a field, use the variable in a later **Update the current record** action.

## Silent actions

Turn on **Silent** for an action that changes data, and Tape sends no notifications for that change. Use it for large data migrations, so people's inboxes don't fill up.

## Triggering other automations and webhooks

Every action that changes data has two options:

-   **Trigger automations**: the change can start other automations.
-   **Trigger webhooks**: the change sends webhook events.

Set both for each action. Example: an action updates a record and **Trigger automations** is off. Automations with the trigger **Record updated** don't run for that change.

In **Execute a script**, the `tape` client has the same options, but the defaults differ. In a new action, both options are off. In a script, creating, updating or deleting a record triggers automations and webhooks unless you pass `noWorkflow: true` and `noWebhook: true`. The code editor shows the options in the types.

## Execution variables

Tape sets these variables for every run:

| Variable | Description |
| --- | --- |
| `current_workflow_is_simulation` | `true` in a simulated run. Use it to skip changes to Tape or other systems. |
| `current_workflow_id` | ID of the automation. Send it to other systems for debugging. |
| `current_workflow_name` | Name of the automation. Send it to other systems for debugging. |
| `current_workflow_timezone` | Timezone of the automation. Set it in the automation editor. |
| `current_record_id` | ID of the record that started the run. Not set for the triggers **Webhook received** and **On schedule**. |
| `current_date_local`, `current_date_utc` | Date of the run, in the timezone of the automation or in UTC. `current_date_formatted` holds it as display text. |
| `current_datetime_local`, `current_datetime_utc` | Date and time of the run. `current_datetime_formatted` holds it as display text. |
| `current_time_local`, `current_time_utc` | Time of the run. `current_time_formatted` holds it as display text. |
| `webhook_payload_parsed`, `webhook_payload_raw` | With the trigger **Webhook received**: the request body as an object, or as raw text. |

There are more. Some depend on the [execution type](https://developers.tapeapp.com/docs/automations/execution-types) of the run.

## Logging and debugging

Use `console.log` to log any variable. The output appears in the logs of the run, under **Runs** in the automation editor.

```js
console.log('initial field value was: ' + task_field_estimation_days_decimal_value)
console.log('result of calculation was: ' + var_calculation_result)
```

See `[object Object]` in the log? The value is an object, for example an API response. Turn it into text first:

```js
console.log(JSON.stringify(data, null, 2));
```

## Next steps

- [Code editor](https://developers.tapeapp.comhttps://help.tapeapp.com/en/articles/18448952-execute-script-action): autocompletion and types for your scripts.[

Libraries

date-fns, Lodash and more, ready to use in every script.

](https://developers.tapeapp.com/docs/automations/libraries)[

Date, time & timezones

set dates in the right timezone.

](https://developers.tapeapp.com/docs/automations/date-timezone)[

Execution types

how runs start, including simulated runs.

](https://developers.tapeapp.com/docs/automations/execution-types)[

Tape API

everything the `tape` client can do.

](https://developers.tapeapp.com/docs/api/introduction)[

Automation API

create, change and run automations with code.

](https://developers.tapeapp.com/docs/api/resource/automation/overview)
- [Connect Google Forms to Tape](https://developers.tapeapp.comhttps://help.tapeapp.com/en/articles/18449044-save-form-responses-with-a-webhook): start an automation from a form webhook.[

Convert a PDF file to text

build a complete automation with a script.

](https://developers.tapeapp.com/docs/guide/automations/convert-pdf-to-text)
