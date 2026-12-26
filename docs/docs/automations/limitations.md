# Limits and throttling

> Keep each automation run within the limits for time, actions and computing power. Tape also throttles organizations with very heavy use.

Keep each automation run within the limits for time, actions and computing power. Tape also throttles organizations with very heavy use.

## Limits for each run

| Limit | Value | What happens |
| --- | --- | --- |
| Run time | 3 minutes | The run fails with an error message |
| Actions in one run | 1000 | The run fails with an error message |
| Memory and CPU | Limited | The run fails with an error message |
| Parallel async operations | Limited | Run HTTP calls one after another instead of in parallel |
| Records in one collection action | 1000 | The collection stops at 1000 records, without an error |
| Emails | Shared quota of your organization | Further emails are refused. The email action fails, and the run fails too unless **Continue on error** is on |

### Record collections stop at 1000 records

Actions that collect records, like `collect_app_records` and `collect_app_view_records`, return at most 1000 records.

Tape saves a higher `limit`, a `limit` of 0 or `limit_enabled: false` unchanged. The cap applies only when the run executes. Neither saving nor validating the automation warns you.

This cap is separate from the limit of 1000 actions per run.

### Emails use a shared quota

The actions `send_email` and `collected_records_send_email` use the shared email quota of your organization. Once the quota is used up, Tape refuses further emails. Try again later, or use your own SMTP server to send more. See [Sender address](https://developers.tapeapp.com/docs/api/resource/email#sender-address).

### Stay within the limits

-   Split large jobs into several automations.
-   Avoid heavy computations, for example on large numbers of records.
-   Run HTTP calls one after another.

## Throttling

Tape can throttle an organization with very heavy use. Throttling affects the whole organization and delays runs for a while.

Throttling ends on its own. Until then, waiting runs show the orange status **Throttled** under **Runs** in the automation editor and under **Automations** → **Runs**.

## Next steps

-   [Execution types](https://developers.tapeapp.com/docs/automations/execution-types): simulate a run before it changes data.
-   [Errors](https://developers.tapeapp.com/docs/automations/troubleshooting/automations-troubleshooting-errors): read failed runs and their error messages.
-   [Request limits](https://developers.tapeapp.com/docs/api/request-limits): limits for the Tape API.
-   [Automations](https://developers.tapeapp.com/docs/automations/introduction): where scripts run and what they can do.
-   In the Help Center: [Automation limits and throttling](https://help.tapeapp.com/en/articles/18449020-automation-limits-and-throttling)
