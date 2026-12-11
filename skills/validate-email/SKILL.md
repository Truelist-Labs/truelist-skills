---
name: validate-email
description: Validate email addresses using the Truelist API. Check deliverability, detect disposable/role addresses, get typo suggestions, and verify emails in bulk.
---

# Validate Email

Validate email addresses for deliverability using the Truelist API.

## Prerequisites

Set the `TRUELIST_API_KEY` environment variable:

```bash
export TRUELIST_API_KEY=your-api-key
```

No key yet? Use agent sign-up instead of sending the user to a settings page: the `truelist` skill's [device flow](../truelist/references/auth.md) gives the user a link and a code to approve (creating a free account if needed) and hands you a new key. Never print the full key, and ask before writing it to a file.

Fallback: sign up at [app.truelist.io/signup](https://app.truelist.io/signup) and create a key at [app.truelist.io/settings/api-keys](https://app.truelist.io/settings/api-keys).

## Validate a Single Email

```bash
curl -s -X POST "https://api.truelist.io/api/v1/verify_inline?email=user@example.com" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" | jq
```

**Response:**

```json
{
  "emails": [
    {
      "address": "user@example.com",
      "domain": "example.com",
      "canonical": "user@example.com",
      "mx_record": "mx.example.com",
      "first_name": null,
      "last_name": null,
      "email_state": "ok",
      "email_sub_state": "email_ok",
      "verified_at": "2026-02-21T10:39:12.570Z",
      "did_you_mean": null
    }
  ]
}
```

## Interpreting Results

### States

| State | Meaning | Action |
|-------|---------|--------|
| `ok` | Deliverable | Safe to send |
| `email_invalid` | Not deliverable | Do not send |
| `risky` | May be deliverable but carries risk | Send with caution |
| `accept_all` | Mail server accepts all addresses | Deliverability uncertain |
| `unknown` | Could not determine | Retry later or skip |

### Sub-states

| Sub-state | Meaning |
|-----------|---------|
| `email_ok` | Passed all checks |
| `is_disposable` | Temporary/disposable email provider |
| `is_role` | Role-based address (info@, admin@, support@) |
| `failed_smtp_check` | SMTP verification failed |
| `failed_mx_check` | Domain has no mail server |
| `failed_spam_trap` | Known spam trap address |
| `failed_no_mailbox` | Mailbox does not exist |
| `failed_greylisted` | Server temporarily rejected |
| `failed_syntax_check` | Invalid email syntax |
| `unknown_error` | Could not determine sub-state |

## Typo Suggestions

When the API detects a likely typo, `did_you_mean` contains a suggestion:

```bash
curl -s -X POST "https://api.truelist.io/api/v1/verify_inline?email=user@gmial.com" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" | jq '.emails[0].did_you_mean'
# "user@gmail.com"
```

Always check `did_you_mean` and prompt the user if non-null.

## Batch Validation

`verify_inline` accepts up to 3 space-separated addresses per call. For more, upload a batch (a CSV file, or JSON rows):

```bash
curl -s -X POST "https://api.truelist.io/api/v1/batches" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" \
  -F "file=@contacts.csv" | jq '{id, batch_state, email_count}'
```

Batches process in the background. Poll `GET /api/v1/batches/<id>` until `batch_state` is `completed`, then download `annotated_csv_url`. For the full CSV-in, clean-CSV-out workflow, use the `truelist` skill.

## Check Account and Credits

```bash
curl -s "https://api.truelist.io/me" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" | jq
```

**Response:**

```json
{
  "email": "team@company.com",
  "name": "Team Lead",
  "uuid": "a3828d19-1234-5678-9abc-def012345678",
  "time_zone": "America/New_York",
  "is_admin_role": true,
  "account": {
    "name": "Company Inc",
    "payment_plan": "pro"
  }
}
```

## Rate Limits

All endpoints are limited to **10 requests per second**. The API returns `429 Too Many Requests` when exceeded. Wait and retry with backoff.

## Testing your integration

To test code that calls Truelist (unit tests, CI, staging), validate test addresses instead of real people's addresses. Any address at one of the domains below returns a fixed result. Any local part works (`jane@ok.truelist.io`, `ci-run-42@ok.truelist.io`); only the domain decides the result. It's an exact match, so subdomains aren't test addresses: `jane@foo.ok.truelist.io` is validated like any other address.

- No DNS lookup, SMTP connection or email ever happens.
- They work in `verify_inline`, `verify_single_email`, batches (CSV or JSON rows) and the Truelist MCP tools.
- They're free: 0 credits, even on an account with no credits left.
- They use the same rate limits as real validations, and lists must fit your plan's file-size limit.
- Results show in validation history and exports like any other result.

The enhanced columns are what you get with `validation_strategy=enhanced`. Only the `enhanced-*` domains change with it.

| Domain | `email_state` | `email_sub_state` | `confidence` | Enhanced `email_state` | Enhanced `email_sub_state` | Enhanced `confidence` |
|---|---|---|---|---|---|---|
| `ok.truelist.io` | `ok` | `email_ok` | 100 | `ok` | `email_ok` | 100 |
| `role.truelist.io` | `ok` | `is_role` | 100 | `ok` | `is_role` | 100 |
| `accept-all.truelist.io` | `risky` | `accept_all` | `null` | `risky` | `accept_all` | `null` |
| `disposable.truelist.io` | `risky` | `is_disposable` | 100 | `risky` | `is_disposable` | 100 |
| `invalid.truelist.io` | `email_invalid` | `failed_no_mailbox` | 100 | `email_invalid` | `failed_no_mailbox` | 100 |
| `invalid-smtp.truelist.io` | `email_invalid` | `failed_smtp_check` | 100 | `email_invalid` | `failed_smtp_check` | 100 |
| `invalid-mx.truelist.io` | `email_invalid` | `failed_mx_check` | 100 | `email_invalid` | `failed_mx_check` | 100 |
| `unknown.truelist.io` | `unknown` | `unknown_error` | `null` | `unknown` | `unknown_error` | `null` |
| `greylisted.truelist.io` | `unknown` | `failed_greylisted` | `null` | `unknown` | `failed_greylisted` | `null` |
| `timeout.truelist.io` | `unknown` | `timed_out` | `null` | `unknown` | `timed_out` | `null` |
| `enhanced-ok.truelist.io` | `risky` | `accept_all` | `null` | `ok` | `email_ok` | 100 |
| `enhanced-invalid.truelist.io` | `risky` | `accept_all` | `null` | `email_invalid` | `failed_no_mailbox` | 100 |
| `enhanced-unresolved.truelist.io` | `risky` | `accept_all` | `null` | `risky` | `accept_all` | 25 |

```bash
curl -s -X POST "https://api.truelist.io/api/v1/verify_inline?email=jane@ok.truelist.io" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" | jq -r '.emails[0].email_state'
# ok
```

Not covered: syntax errors and spam traps. For a syntax error, send a malformed address (`verify_inline` returns 422). There is no test domain for `failed_spam_trap`.

## Decision Flowchart

When validating an email, follow this logic:

1. In tests or CI → use [test addresses](#testing-your-integration), not real people's addresses
2. Call `/api/v1/verify_inline` with the email
3. Check `email_state`:
   - `ok` → Accept the email
   - `email_invalid` → Reject the email, show error
   - `risky` → Check `email_sub_state`:
     - `is_disposable` → Reject or warn (disposable address)
     - `is_role` → Accept with caution (role-based address)
   - `accept_all` → Accept with caution (server accepts everything)
   - `unknown` → Accept with caution or retry later
4. Check `did_you_mean`:
   - If non-null → Suggest the correction to the user

## Common Patterns

### Quick check in a script

```bash
STATE=$(curl -s -X POST "https://api.truelist.io/api/v1/verify_inline?email=$EMAIL" \
  -H "Authorization: Bearer $TRUELIST_API_KEY" | jq -r '.emails[0].email_state')

if [ "$STATE" = "ok" ]; then
  echo "Valid"
else
  echo "Invalid or risky: $STATE"
fi
```

### Validate a list from a file

```bash
while IFS= read -r email; do
  result=$(curl -s -X POST "https://api.truelist.io/api/v1/verify_inline?email=$email" \
    -H "Authorization: Bearer $TRUELIST_API_KEY")
  state=$(echo "$result" | jq -r '.emails[0].email_state')
  echo "$email: $state"
  sleep 0.1  # respect rate limits
done < emails.txt
```
