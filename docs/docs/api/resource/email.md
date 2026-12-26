# Email

> Use this endpoint to send emails from Tape to people outside Tape.

Use this endpoint to send emails from Tape to people outside Tape.

## Send an email

Use this endpoint to send an email to one or more recipients.

`POST https://api.tapeapp.com/v1/email/send`

**cURL**

*Request*

```shell
curl -X POST https://api.tapeapp.com/v1/email/send \
  -H "Authorization: Bearer $TAPE_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "to": "riley@acme.com",
    "subject": "Your viewing on Friday",
    "html": "<p>Your viewing of 12 Harbor Street is confirmed for Friday at 10 am.</p>",
    "reply_to": "juliet@acme.com"
}'
```

**JSON**

*Request*

```json
{
  "to": "riley@acme.com",
  "subject": "Your viewing on Friday",
  "html": "<p>Your viewing of 12 Harbor Street is confirmed for Friday at 10 am.</p>",
  "reply_to": "juliet@acme.com"
}
```

*Response*

```json
{
  "status": "SUCCESSFULLY_SCHEDULED"
}
```

Send the recipients in `to`, the subject in `subject` and the formatted body in `html`.

The example sends an email to `riley@acme.com`. When Riley replies, the reply goes to `juliet@acme.com`.

> Did the email reach the recipient?
> 
> Tape hands the email to the mail server during the request. `SUCCESSFULLY_SCHEDULED` means the mail server accepted it, not that it reached the recipient. The API can't check delivery.

**General behavior**

-   Content access doesn't limit this endpoint. A token limited to one workspace can still send email.
-   If the mail server rejects every recipient, the request fails at once. If it rejects only some recipients, Tape may try those again within the same request.
-   Your organization has an email quota. To send more, use your own SMTP server. See [Sender address](#sender-address).

**Requirements:** `email:send`. Works with a personal access token, an OAuth access token, a user API key or an automation API key.

**Errors**

-   A request without a valid recipient in `to`, `cc` or `bcc` returns `400` with `email_send_failure`. The message reads `[EmailSendFailureException] Sending Email failed with reason: Error: No recipients defined`.
-   A mail server that can't be reached, or rejects the email, returns `400` with `email_send_failure`. With several recipients, the mail server may already have accepted the email for some of them, even if the message says that all recipients were rejected. If you repeat the request, they can get the email twice.
-   An email over the email quota of your organization returns `400` with `email_send_failure`.
-   Attachments over the maximum total size return `400` with `validation`. See [Limits](#limits).
-   A file in `attachment_ids` you don't have access to returns `403`. Tape ignores a value that doesn't have the format of a file ID, such as a file name, and sends the email without that file.

**Optional body parameters**

-   `cc`, `bcc` and `reply_to`: one email address or a list of them.
-   `from_name`: the sender name your recipients see.
-   `attachment_ids`: a list of file IDs to attach. See [Attachments](#attachments).
-   `from_address` and `smtp_settings_id`: send from your own address. See [Sender address](#sender-address).

### Attachments

`attachment_ids` accepts these file IDs:

-   files in attachment or image fields of records. See [Attachment field value](https://developers.tapeapp.com/docs/api/resource/field-value/attachment).
-   files you uploaded with the [File resource](https://developers.tapeapp.com/docs/api/resource/file).
-   files attached to record comments or replies.

You need access to every file you attach.

### Sender address

Without your own email server, Tape sends from `noreply@automations.tapeapp.com`. If you set `reply_to`, Tape sends from `reply@automations.tapeapp.com`. Set `from_name` to show your own sender name.

To send from your own address, add an SMTP account in the **Send an email** action of an automation:

1.  Open an automation and add the action **Send an email**.
2.  Select **Show more**, open the **Account** menu and select **Add account**.
3.  On the **SMTP** tab, enter the user name, password, server address and port, choose the encryption of your server (**No encryption**, **SSL/TLS** or **STARTTLS**), then select **Save account**.
4.  To make the account the default of your organization, open the **Account** menu, select the three dots next to the account and select **Set as default**.

Tape then sends through your organization's default SMTP account. To pick another one, set `smtp_settings_id`.

The API has no endpoint that lists SMTP accounts, and the **Account** menu doesn't show the ID. To find it in the automation editor:

1.  In a **Send an email** action, select the account in the **Account** menu.
2.  In the action menu, select **Duplicate**.
3.  In the action menu of the copy, select **Turn into** → **Execute script**. The script shows the ID in `smtp_settings_id`.
4.  Remove the copy.

The [automation API](https://developers.tapeapp.com/docs/api/resource/automation/manage#retrieve-an-automation) returns the same ID as `smtp_account_id` of the action.

Set the sender address in `from_address`. Without it, Tape uses the user name of the SMTP server.

Your SMTP server must be allowed to send emails for this address. Otherwise, delivery fails.

The example sends an email from `juliet@acme.com` to two recipients, with two people in copy. It attaches the file with ID `42`, a file in an attachment field of a record.

**cURL**

*Request*

```shell
curl -X POST https://api.tapeapp.com/v1/email/send \
  -H "Authorization: Bearer $TAPE_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "from_address": "juliet@acme.com",
    "from_name": "Juliet from Acme",
    "to": ["riley@acme.com", "sam@acme.com"],
    "subject": "Offer for 12 Harbor Street",
    "html": "<p>The signed offer is attached.</p>",
    "cc": ["will@acme.com", "nora@acme.com"],
    "attachment_ids": [42]
}'
```

**JSON**

*Request*

```json
{
  "from_address": "juliet@acme.com",
  "from_name": "Juliet from Acme",
  "to": ["riley@acme.com", "sam@acme.com"],
  "subject": "Offer for 12 Harbor Street",
  "html": "<p>The signed offer is attached.</p>",
  "cc": ["will@acme.com", "nora@acme.com"],
  "attachment_ids": [42]
}
```

*Response*

```json
{
  "status": "SUCCESSFULLY_SCHEDULED"
}
```

## Limits

Tape enforces these limits for each email:

| Variable | Limit |
| --- | --- |
| Maximum total attachment size | 20 MB |

## Rate limit credits

Sending an email costs the [base request cost](https://developers.tapeapp.com/docs/api/request-limits) of 10 credits, whatever the number of recipients in `to`, `cc` and `bcc`.

One email to several recipients uses fewer credits than separate emails to each of them. Recipients in `to` and `cc` see each other. Put recipients in `bcc` if they shouldn't, and check that your choice fits your privacy policy.

## Next steps

[

File

upload files to attach them.

](https://developers.tapeapp.com/docs/api/resource/file)[

Attachment field value

find the file IDs of a record.

](https://developers.tapeapp.com/docs/api/resource/field-value/attachment)[

Request limits

how credits work.

](https://developers.tapeapp.com/docs/api/request-limits)[

Capabilities

what `email:send` allows.

](https://developers.tapeapp.com/docs/api/capabilities)
