---
name: ctm-graphql
description: Use when working with the CallTrackingMetrics (CTM) API — writing GraphQL queries or mutations against the CTM GraphQL API, making direct HTTP requests to it, running ctm CLI commands, accessing call, text, form, report, tracking source, user, or phone number data, or automating CTM account management from scripts and agents.
---

# CTM GraphQL API & CLI

## Overview

The CTM GraphQL API supports two ways of working, and both are covered
here:

- **Direct GraphQL over HTTP (preferred)**: download the published
  `schema.graphql`, derive your operations from it, and `POST` them to the
  API with a short-lived bearer token from the applicable CLI login flow
  below. This gives you the full schema with any GraphQL tooling without
  handling a long-lived credential directly.
- **The `ctm` CLI** (<https://github.com/calltracking/ctm-cli>): typed
  commands generated from the schema, plus `ctm exec` to run a GraphQL
  document without handling tokens at all. Best for shell scripts,
  one-liners, and tabular/CSV output.

Either way, let the CLI hold the credential. Never use the account or agency
Basic Authentication Token from Account Settings → API Integration with the
GraphQL API; it belongs to the v1 REST API. People sign in with
`ctm auth login`; scripts, CI, scheduled jobs, and long-running agents use a
machine identity.

The GraphQL conventions below (operations, ids, pagination, timeframes,
money) apply identically to both paths.

### Machine identities for unattended work

When work must run without a person signing in, or when the user requests a
machine identity, use `ctm --machine` for every authenticated invocation. Do
not suggest the Basic Authentication Token as an alternative. Machine mode
never uses a cached human login or `CTM_API_TOKEN`. Supply an
administrator-issued machine API key (`ctm_machine_...`) through
`CTM_MACHINE_TOKEN`, or connect with `ctm --machine auth login` (add
`--remote` when the approving person's browser is on another computer).
Add `--machine-id ID` to open approval for a specific machine without selecting
its owner. Use the GraphQL ID from Machine Identities or a numeric machine ID;
the CLI verifies that the returned session belongs to that identity.
An administrator of the owning account or agency approves the previously created machine; approval issues a one-hour
machine session, stored separately from human credentials. Expired sessions
require approval again. Continuous unattended execution uses a machine API
key: an administrator creates the identity on the Machine Identities page
(Settings → Users → Machine Identities) or with the `createMachineIdentity`
mutation, then issues the key there or with `issueMachineCredential`. Keys
are read-only unless the administrator turns that off, can carry an
expiration, and are shown once; keep the key in the runtime's secret store.
Creating or editing identities can be delegated, but issuing API keys and approving CLI connections require owner administration. Administrator authority is checked again when the CLI redeems the approval.

Check identity with `ctm --machine auth check`. Use Manage access on the identity to assign an account role and optional additional profiles. Ownership alone grants no account access. A new machine can query
`principal`, but has no implicit account-content access. A permission denial
requires an explicit account role and any additional Access Profiles assigned on the Machine Identities page; never resolve it by falling
back to a human credential. Machine credentials cannot administer machines
or invoke CTM's internal troubleshooting workflow. API keys are sent directly
as GraphQL bearer credentials, with no token exchange. Security lockdown blocks machine reads and writes
with `MACHINE_NOT_ALLOWED` for the affected account or agency. An agency lockdown includes its accounts. Run GraphQL documents
with `ctm --machine exec`; `ctm --machine auth token` prints only a
short-lived machine session token and never an API key. Typed commands select
every field of a type, and CTM answers a machine with `MACHINE_NOT_ALLOWED` for
a field whose description says "Not available to machine identities." So a
machine reads a user (`id legacyId name`) or tracking numbers (`id legacyId name
number smsEnabled smsSupported`) with its own document through `ctm --machine
exec`, not with a typed `view` or `list` command.

The human-login instructions below apply when machine mode was not requested.

During security lockdown, Smart Dialer list, dashboard, start, and stop operations require recent browser MFA. If the CLI returns `MFA_REQUIRED`, complete verification and perform the action in the CTM web app.

Two authenticated-schema operations are reserved for internally provisioned
service identities: `createZendeskTroubleshoot` and
`zendeskTroubleshootRequest`. Machine identities and `ctm auth login` users
cannot invoke them. Do not try to obtain or substitute a human credential for
these operations. Their service credential is provisioned by CTM, and the
start operation accepts only a Zendesk ticket number; CTM fetches that ticket
and derives exactly one target account from its authoritative call references.

Customer phone calls, text messages, form submissions, chats, video meetings,
and faxes are exposed as account-scoped `Activity` values. Activity lists and
typed reads come from Elasticsearch activity history; outbound texts use the
existing CTM delivery workflow.

## Before Doing Anything

First determine whether `ctm` is already installed locally:

```bash
command -v ctm
```

### Existing local installation

1. Record the installed version and resolve the latest release before using
   the CLI:

   ```bash
   installed_version=$(ctm version | sed -n '1s/^ctm //p')
   latest_url=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
     https://github.com/calltracking/ctm-cli/releases/latest)
   latest_version=${latest_url##*/}
   latest_version=${latest_version#v}
   printf 'installed=%s latest=%s\n' "$installed_version" "$latest_version"
   ```

   If the versions differ, tell the user which version is installed and
   suggest upgrading to the latest release before continuing. Do not replace
   an existing install automatically. It must be upgraded through the method
   that installed it, for example `brew upgrade ctm` for Homebrew; standalone
   builds and instructions are on the
   [releases page](https://github.com/calltracking/ctm-cli/releases). If the
   user continues on an older version, use the schema assets from its matching
   `v<installed_version>` release and do not assume newer commands exist.

2. For authenticated work, use the standard local login flow: run
   `ctm auth check`, and if it reports no usable credential, have the user run
   plain `ctm auth login`. Do not substitute `--agent`, `--remote`,
   `--show-token`, `--no-config`, or `--readonly` for an existing local
   installation. The authorization page leaves the token read-only unless the
   user checks **Write access required**; tell them to check it only when the
   requested mutation requires write access. After login, use `ctm auth token`
   through a pipe as shown below rather than printing or capturing it.

Skip authentication when the task only needs the unauthenticated public API:
`ctm public ...`, `ctm exec --public`, or a direct `POST` to
`/public_graphql`.

### No local installation

Install the latest CLI into a unique temporary directory for the **entire
Codex session**, not merely the current request or answer. Never install it
into `~/.local/bin`, Homebrew, or another persistent location, and never alter
the user's `PATH`. Download the installer before running it so a failed
download cannot be hidden by a shell pipeline. Register a detached watcher
against the long-lived Codex ancestor so the exact directory is removed after
Codex exits:

```bash
ctm_session_dir=$(mktemp -d "${TMPDIR:-/tmp}/ctm-session.XXXXXX")
curl -fsSL -o "$ctm_session_dir/install.sh" https://cli.ctm.com/install.sh
CTM_INSTALL_DIR="$ctm_session_dir/bin" sh "$ctm_session_dir/install.sh"
printf 'Temporary ctm directory: %s\n' "$ctm_session_dir"

# Find the long-lived Codex process, not the short-lived command shell.
ctm_codex_pid=$PPID
ctm_codex_command=
while test "$ctm_codex_pid" -gt 1; do
  ctm_codex_command=$(ps -p "$ctm_codex_pid" -o comm= 2>/dev/null || true)
  case "$ctm_codex_command" in
    *[Cc]odex*) break ;;
    *) ctm_codex_pid=$(ps -p "$ctm_codex_pid" -o ppid= 2>/dev/null | tr -d ' ') ;;
  esac
  test -n "$ctm_codex_pid" || break
done

if test -n "$ctm_codex_command" && test "$ctm_codex_pid" -gt 1; then
  nohup sh -c '
    while kill -0 "$1" 2>/dev/null \
      && test "$(ps -p "$1" -o comm= 2>/dev/null)" = "$2"; do
      sleep 30
    done
    test ! -d "$3" || find "$3" -depth -delete
  ' ctm-cleanup "$ctm_codex_pid" "$ctm_codex_command" "$ctm_session_dir" \
    >/dev/null 2>&1 &
fi
```

Remember the printed absolute directory. Agent tool calls often start fresh
shells, so use the absolute binary path (for example
`/tmp/ctm-session.x1QZk3/bin/ctm`) on every later invocation instead of relying on
`ctm_session_dir` or an exported `PATH`. Keep and reuse this directory for
follow-up requests in the same Codex session. If its bearer token expires,
repeat only the appropriate login command below and overwrite the header file;
do not reinstall the CLI or redownload files already present.

Do not use `ctm auth check`, a stored config, `CTM_API_TOKEN`, or the standard
browser login with this temporary install. Authenticate ephemerally and pipe
the token directly into a private header file inside the same temporary
directory:

- For queries and any mutation whose schema explicitly permits a read-only
  token, use `ctm auth login --agent`. It is shorthand for
  `--remote --readonly --show-token --no-config`.
- Only for a mutation that the schema does not permit with a read-only token,
  use `ctm auth login --remote --show-token --no-config` and tell the approver
  to check **Write access required**.

Use the same literal endpoint for login and every request. `--show-token`
owns stdout while the approval URL and short code remain visible on stderr;
pipe stdout immediately and never print, echo, command-substitute, or otherwise
capture the live token in the transcript. As soon as the command prints the
approval URL and code, send the user a standalone, non-conditional instruction:
**"Action required: open `<URL>` in your browser, enter code `<CODE>`, and
approve the request. I will continue automatically after approval."** Relay the
actual URL and code verbatim. Do not merely say to approve "if prompted," and
do not wait silently while the user action is required.

```bash
# Read-only query or read-only-permitted mutation:
set -o pipefail; /tmp/ctm-session.x1QZk3/bin/ctm auth login --agent \
  --endpoint https://app.ctm.com/graphql \
  | sed 's/^/Authorization: Bearer /' \
  > /tmp/ctm-session.x1QZk3/authorization-header

# Write mutation instead (replace the command above, do not run both):
set -o pipefail; /tmp/ctm-session.x1QZk3/bin/ctm auth login --remote \
  --show-token --no-config --endpoint https://app.ctm.com/graphql \
  | sed 's/^/Authorization: Bearer /' \
  > /tmp/ctm-session.x1QZk3/authorization-header

curl -s --fail-with-body https://app.ctm.com/graphql \
  -H @/tmp/ctm-session.x1QZk3/authorization-header \
  -H "Content-Type: application/json" -d @request.json
```

The code expires after 10 minutes. Completing one request, returning an answer,
or waiting for a possible follow-up does **not** end the session: do not remove
the temporary directory then. The exit watcher owns normal cleanup after Codex
closes. If no Codex ancestor was found and no watcher was registered, retain
the directory for follow-ups and remove the exact path only when the user
explicitly ends the session; never broaden the deletion target.

For an existing local install, a `--token` flag outranks the stored
`ctm auth login` token. Machine mode reads only machine credentials: `--token`,
then `CTM_MACHINE_TOKEN`, then the machine credential stored in `~/.ctm.yml`.

## Direct HTTP Requests (Preferred)

Authenticated requests are a `POST` to the GraphQL endpoint with a JSON
body of `{"query": ..., "variables": ...}`. A token minted for one host
must never be posted to another. With an existing local installation, send
requests to the endpoint reported by `ctm auth check` (default
`https://app.ctm.com/graphql`, but `--endpoint`, `CTM_API_ENDPOINT`, or the
config file may select a different host) and get a bearer token from the CLI
so the long-lived credential never enters your commands. With a temporary
installation, skip this example and use the endpoint and private header file
created in the no-installation flow above.

```bash
# One shared endpoint resolution. CTM_API_ENDPOINT and the config file
# are picked up automatically; if you use the per-command --endpoint
# override instead, it must be passed HERE too (`ctm auth check
# --endpoint <host>`) — a flag given to one command never reaches
# another. Then pass $ENDPOINT to every later command explicitly so the
# token is minted for the same host the request goes to.
ENDPOINT=$(ctm auth check | sed -n 's/^Endpoint: //p')

# Pipe the Authorization header to curl's stdin (-H @-, curl >= 7.55)
# instead of expanding the token into the argument list, where `ps` on a
# shared host or a traced script (`set -x`) could expose it. pipefail
# surfaces a failed `ctm auth token` instead of curl's status, and
# --fail-with-body (curl >= 7.76) makes an HTTP 401/5xx exit non-zero
# while keeping the response body. pipefail requires Bash (or zsh/ksh) —
# POSIX sh (e.g. dash as /bin/sh) rejects it, so give scripts a
# #!/usr/bin/env bash shebang.
set -o pipefail
ctm auth token --endpoint "$ENDPOINT" \
  | sed 's/^/Authorization: Bearer /' \
  | curl -s --fail-with-body "$ENDPOINT" -H @- \
      -H "Content-Type: application/json" \
      -d @request.json
```

- `ctm auth token` never prompts or opens a browser: with no usable
  credential it exits non-zero with an error naming the fix. Verify it
  works before wiring it into a pipeline — a silent failure there becomes
  an empty header and a bare 401 — but check the exit status without
  exposing the credential in your transcript or logs:
  `ctm auth token >/dev/null` (or run `ctm auth check`). Never print the
  token itself, and never expand it into a command's argument list.
- The printed token is the unexpired `ctm auth login` credential, which
  lasts about an hour. Treat every emitted token as a secret regardless.
- Re-run `ctm auth token` when a request comes back unauthorized — that is
  what expiry looks like. For a batch of requests, write the header to a
  private temp file once and reuse it, so the token is never expanded in
  any command text — not even in a shell builtin, which `set -x` tracing
  would print:

  ```bash
  set -euo pipefail   # abort on the first failed command or pipeline —
                      # a failed token write must not fall through to curl,
                      # and a failed request must not end the script with
                      # cleanup's exit status. Bash-only: use a
                      # #!/usr/bin/env bash shebang, not #!/bin/sh
  umask 077
  header_file=$(mktemp)
  trap 'rm -f "$header_file"' EXIT   # remove the token file even when the
                                     # script aborts or is interrupted
  ctm auth token --endpoint "$ENDPOINT" \
    | sed 's/^/Authorization: Bearer /' > "$header_file"
  curl -s --fail-with-body "$ENDPOINT" -H @"$header_file" ...   # reuse per request
  ```
- The unauthenticated public API is `/public_graphql` on the same host
  (`https://app.ctm.com/public_graphql` by default) and needs no
  `Authorization` header.
- Derive operations from the published schema files (see "Schema Files"
  below) — do not guess field names or rely on introspection being
  identical across versions.

## Finding Commands and Accounts

- `ctm --help` lists every command; `--help` on any subcommand shows its
  flags. Generated commands mirror the GraphQL schema, so if a field exists
  in the schema there is usually a typed command for it.
- Most commands take an account id as their first argument, because one
  token can reach more than one account.
- `ctm viewer` describes the signed-in user; `ctm --machine auth check`
  names the machine identity in use.
- `ctm accounts list --output table --fields id,legacyId,name` finds
  account ids.

## Finding the Right Operation

Users name CTM features with the words of CTM's screens and help center
("custom field", "reporting tag", "voice menu") or their own ("disposition",
"IVR"), not with GraphQL names. Translate the words before you search the
schema:

1. Look the words up in the [concept index](references/concepts.md). It
   gives the CTM name, a help article, and the GraphQL fields to use.
2. If the words are not there, or you need to know what a feature does,
   search CTM's public help center. It needs no sign-in:

   ```sh
   ctm public help-documents --search="custom field on a call" --limit=5
   ```

   Each result has `name`, `url`, `type`, `updatedAt`, and an `excerpt` of
   at most 300 characters, not the whole article. If your `ctm` has no
   `help-documents` command (versions before v0.19.0), or CTM answers
   "Field 'helpDocuments' doesn't exist on type 'PublicQuery'", search the
   help center API instead:

   ```sh
   curl -s 'https://calltrackingmetrics.zendesk.com/api/v2/help_center/articles/search.json?per_page=5&query=custom%20field%20on%20a%20call'
   ```

   Its results have `title`, the article text as HTML in `body`, and
   `html_url`. Read the whole article through the API, one article by
   number:
   `https://calltrackingmetrics.zendesk.com/api/v2/help_center/en-us/articles/<number>.json`
   (`article.body`). The number is the digits after `/articles/` in `url`
   or `html_url`. That web page refuses clients that are not browsers
   (HTTP 403), so give it to the user instead of fetching it. Articles
   describe CTM's screens, not the API. The search matches CTM's own words
   only: "disposition" does not find "reporting tag".
3. Search the descriptions in `schema.graphql` (see "Schema Files") with
   the CTM name. Descriptions state each field's business meaning and
   usually its permissions, but some omit a check that CTM still enforces:
   an "Access denied" refusal is final even when the description names no
   permission.
   This prints the type, field, argument, or enum value that each matching
   description belongs to:

   ```sh
   awk -v q="custom field" '
     BEGIN { q = tolower(q) }
     /^ *"""$/ { indesc = !indesc; next }
     indesc { if (index(tolower($0), q)) { if ($0 ~ /^    /) print type "." field " (argument)"; else if ($0 ~ /^  /) hit = 1; else typehit = 1 }; next }
     /^(type|input|interface|enum|union|scalar) / { type = $2; hit = 0; if (typehit) { print type; typehit = 0 } }
     /^}/ { hit = 0 }
     /^  [A-Za-z_]/ { field = $1; sub(/[(:].*/, "", field); if (hit) { print type "." field; hit = 0 } }
   ' schema.graphql | sort -u
   ```

   Start with the results under `Account` (reads) and `Mutation` (writes),
   then read only those fields and the types they use. Find the typed
   command with `ctm --help`, or run the operation with `ctm exec`.
4. If nothing fits, tell the user which CTM feature has no GraphQL
   operation yet. Consider the v1 REST API only as "Customer Activities"
   below describes.

## Output for Scripting

- `--output raw` — compact JSON, ideal for piping to `jq`.
- `--output csv` / `--output table` with `--fields id,name,createdAt` —
  tabular output with chosen columns.
- `--field path.to.value` — print a single value by dot path, relative to
  the command's result. Typed commands unwrap their root field, so it is
  `ctm viewer --field email`; only `ctm exec` keeps the full response
  `data` root, where the same value is `--field viewer.email`.
- Default is `--output pretty` (colorized JSON); color is skipped
  automatically when output is not a terminal.

## Customer Activities

`Activity` is a GraphQL interface implemented by `PhoneCall`, `TextMessage`,
`FormSubmission`, `ActivityChat`, `ActivityVideo`, and `ActivityFax`. Its `id`
and `legacyId` identify the underlying Call activity record. A text's separate
Message identity is in `messageId`; a form's configured reactor identity is in
`formId`. `CHAT` includes both web chats and internal team chats.

When a request names a call or call ID, read it directly with
`ctm account phone-call view ACCOUNT_ID ACTIVITY_ID`. When the request names
an activity whose kind is unknown, use `ctm account activity view` first,
then read the corresponding typed record. Do not fall back to the v1 REST
API merely because the underlying record is called a Call; consider v1 only
after confirming the requested data is absent from the current schema that
matches the installed CLI.

The generated CLI can list the common activity fields and read each concrete
kind (including call transcript and summary):

```bash
ctm account activities list ACCOUNT_ID \
  --all --kinds PHONE_CALL,TEXT_MESSAGE \
  --start-at 2026-08-01T00:00:00Z \
  --end-at 2026-09-01T00:00:00Z \
  --order OCCURRED_AT --sort-mode DESC

ctm account activity view ACCOUNT_ID ACTIVITY_ID
ctm account phone-call view ACCOUNT_ID ACTIVITY_ID
ctm account text-message view ACCOUNT_ID ACTIVITY_ID
ctm account form-submission view ACCOUNT_ID ACTIVITY_ID
ctm account chat-activity view ACCOUNT_ID ACTIVITY_ID
ctm account video-activity view ACCOUNT_ID ACTIVITY_ID
ctm account fax-activity view ACCOUNT_ID ACTIVITY_ID
```

List output contains fields common to every activity. Use `ctm exec` with
inline fragments when one result set needs concrete fields, including form
custom fields:

```graphql
query CustomerActivity(
  $accountId: ID!
  $first: Int!
  $after: String
  $where: ActivitySearchFilterInput
  $kinds: [ActivityKind!]
  $startAt: Instant
  $endAt: Instant
) {
  account(id: $accountId) {
    activitySearch(
      first: $first
      after: $after
      where: $where
      kinds: $kinds
      startAt: $startAt
      endAt: $endAt
      order: OCCURRED_AT
      sortMode: DESC
    ) {
      nodes {
        __typename
        id
        legacyId
        occurredAt
        direction
        contactName
        contactNumber
        ... on PhoneCall {
          fromNumber
          toNumber
          status
          durationSeconds
          talkTimeSeconds
          transcription
          summary
        }
        ... on TextMessage {
          messageId
          fromNumber
          toNumber
          body
          status
        }
        ... on FormSubmission {
          formId
          formName
          submitterName
          submitterEmail
          callbackNumber
          fields { id label labels value }
        }
      }
      pageInfo { hasNextPage endCursor }
    }
  }
}
```

Pass `where` to narrow the result. Conditions within a group must all match.
With `anyOf`, at least one group must match as well. For example, the following
filter selects inbound phone calls that were answered or received no answer.
Include the account ID and page size when running the query.

```json
{
  "kinds": ["PHONE_CALL"],
  "where": {
    "directions": ["INBOUND"],
    "statuses": { "values": ["ANSWERED", "NO_ANSWER"] }
  }
}
```

The activity connection is forward-only search-after pagination. Use
`first`/`after` or the generated command's `--all`; `last` and `before` are
not supported. `startAt` and `endAt` are inclusive exact instants. Results
and fields honor account membership, call-log visibility, text access, and
audio access; a null transcript, summary, body, or phone field can therefore
mean either absent data or restricted visibility.

To queue a text, use the named mutation through `ctm exec` (or direct
GraphQL). This requires a login authorized for write access, an SMS-enabled
account and agency, and call-log access to texts:

```graphql
mutation SendCustomerText($input: SendTextMessageInput!) {
  sendTextMessage(input: $input) {
    messageId
    activityId
    status
    errors
    resultReused
    clientMutationId
  }
}
```

Pass `accountId`, `toNumber`, `body`, and optionally
`fromTrackingNumberId`, `statusCallbackUrl`, `channel`, `idempotencyKey`, or
`clientMutationId`. `channel` is `SMS` (the default, from the tracking number)
or `WHATSAPP`, which sends from the account's connected WhatsApp sender and
ignores `fromTrackingNumberId`; free text over WhatsApp is accepted only while
the contact's 24-hour window is open and the account's WhatsApp outbound flow
is on, otherwise `errors` says so. Generate an `idempotencyKey`
once for each user-approved send and keep it with that logical action until
the result is definitive. Reuse the same key and unchanged input after an
ambiguous transport failure; never generate a fresh key merely because the
first response was lost. The key is retained for 24 hours, must contain 1-255
printable ASCII bytes, and must not contain customer data, credentials, or
other secrets. Matching input returns the first completed result with
`resultReused: true`; changed send input returns `IDEMPOTENCY_KEY_CONFLICT`.
Completed validation and rate-limit errors are retained too, so use a new key
after correcting an input or starting another send attempt. `clientMutationId`
remains per-attempt Relay correlation: it is echoed but excluded from the
idempotency fingerprint. Always inspect the payload's `errors` even when the
HTTP request itself succeeds. `activityId` is null when no Message was persisted.

## Agent Activity configuration and reminders

Use a human GraphQL session. Use the account commands to inspect the report
configuration available to the signed-in viewer.

```bash
ctm account agent-reporting views list ACCOUNT_ID --first 10
ctm account agent-reporting columns list ACCOUNT_ID --first 10
ctm account agent-reporting occupancy-setting view ACCOUNT_ID
ctm account outreach reminders list ACCOUNT_ID --first 10
```

Continue a reminder list with `--after`. Reminder listing requires Reminders
Manage All and reports the stored scheduled time for active reminders.

Creating a saved view or custom column requires `idempotencyKey`. Updates to
saved views and custom columns keep omitted properties. Pass an
empty JSON object or null to clear a layout or definition. Saved view filters
accept GraphQL IDs for agents, teams, queues, and user groups. The saved
filters return numeric strings for use in the report's selectors. Occupancy changes
replace both status lists. Read the keys under `availableStatuses` before
configuring the formula. The account owner can reset it to the defaults.

## Contacts and contact lists

With a human login that can manage contacts in the account, supply the country
code, phone number, and an `idempotencyKey` when creating a contact. Replace
the example account ID, phone number, and key with the intended values.

```bash
echo '{"accountId":"1","phoneNumber":"+12025550101","name":"Avery Example","idempotencyKey":"create-contact-1"}' | ctm contact create
```

To add a contact to your personal list, call the `addContactListMember`
GraphQL mutation with the list ID from `account.my.personalContactList`, an
`idempotencyKey`, and one reference in `source`. `source.contactId` takes a
contact ID from `account.contact` or `account.contacts` and requires
account-wide contact access. `source.activityId` takes the ID of a call you can
see, with permission to see the caller's phone number and profile.

```graphql
mutation AddPersonalContact($input: AddContactListMemberInput!) {
  addContactListMember(input: $input) {
    memberId
    member { id currentContact { id phoneNumber } }
    resultReused
    errors { code message path }
  }
}
```

To import by phone number, batch remove 1–100 phone numbers, or clear all
members, use `updateContactListMembers`. For an import, supply a `contact`
object with the international number in `number`. Contact Lists must be
available on the account. You need Access All Lists and Manage Members
permissions, including for your personal list.

```bash
echo '{"accountId":"1","contactListId":"2","operation":"ADD","contact":{"number":"+12025550101"}}' | ctm contact list-members update
```

Check the returned `status` and `errors`. An import with status `UNCONFIRMED`
may have saved changes to the contact. Check the saved contact and the list
before trying again. To check with `containsPhoneNumber`, Contact Lists must be
available and you need the Access All Lists permission. It reads from a replica,
so allow time for the result to reflect the import. When CTM records an outcome,
the same `idempotencyKey` and input replay it for 24 hours.

## Object IDs

- `id` values in API responses are **opaque global ids**, unique across
  every object type. Hold them and pass them back; never parse them, build
  them by hand, or compare them numerically.
- Model-specific id arguments are polyglot: they also accept the numeric
  id shown in the CTM app and the opaque id from CTM web app URLs. The
  generic `node`/`nodes` lookups are the exception — they take only the
  opaque global id, and return null for a bare number.
- Type checking applies to the opaque forms: passing a tracking source's
  global id where a user id is expected returns "not found" rather than
  loading the wrong record. A bare number carries no type — the argument
  supplies the expected model, so a number copied from the wrong object
  can silently resolve an unrelated record that happens to share that
  database id. Prefer global ids in scripts; the plain number is the only
  unchecked form.
- When you need the plain numeric id (for the v1 REST API, spreadsheets, or
  exports), select `legacyId` alongside `id` — where the type defines it.
  Most entity types do, but not all (`AccountBillingAddress`, for example,
  has only the opaque `id`), and selecting it where it does not exist fails
  validation, so check the schema. It is a string of digits, not a JSON
  number, because ids can exceed exact JSON number range — in JavaScript
  parse it with `BigInt()`, not `Number()`.
- Do not use deprecated `numericId` fields in new work.

## Writing GraphQL Operations

These rules apply to every GraphQL document, whether you send it with
direct HTTP or through `ctm exec`, which runs a document from a file or
stdin without you touching tokens:

```sh
echo 'query Viewer { viewer { id email } }' | ctm exec
ctm exec --input ./query.graphql --variables '{"accountId": "12345", "first": 25}'
ctm exec --input ./query.graphql --variables-file ./vars.json
```

Rules for the documents themselves:

- Always name operations, and always pass dynamic values (ids, filters,
  cursors, limits) as variables.
- Keep field selections specific to the use case. Include `id` on the
  entity types you select — but only where the type defines it; value
  objects such as `Money` and `PageInfo` have no `id`, and selecting one
  there fails validation. Check the schema when unsure.
- In **queries**, account-scoped data nests under `account(id:)`.
  **Mutations** do not nest: they live at the `Mutation` root and carry
  account scope inside their input (e.g. `createVoiceBot(input:)` takes
  `accountId` in the input object) — read each mutation's input type from
  the schema rather than looking for a `Mutation.account` field:

  ```graphql
  query AccountTrackingSources($accountId: ID!, $first: Int, $after: String) {
    account(id: $accountId) {
      trackingSources(first: $first, after: $after, order: NAME, sortMode: ASC) {
        totalCount
        nodes {
          id
          legacyId
          name
        }
        pageInfo {
          hasNextPage
          endCursor
        }
      }
    }
  }
  ```

- Most collection fields are Relay-style connections (their type name ends
  in `Connection`). Paginate those with `first` and `after`, looping while
  `pageInfo.hasNextPage` using `pageInfo.endCursor`, and never try to fetch
  an unbounded connection in one request. Some fields return a plain list
  instead — they take no `first`/`after` and have no `pageInfo`, so select
  them directly. Check the field's type in the schema file rather than
  assuming.
- `order` picks the column; `sortMode` picks the direction. Pass both
  whenever you pass either — each collection declares its own defaults and
  the default direction is not uniform across collections. Read the
  declared defaults from the schema file rather than assuming.
- Some collections (`accounts`, `activities`, `users`, `virtualPhoneNumbers`) default to
  `order: RELEVANCE`, which ranks by search score against `filter`;
  `sortMode` never affects the ranking itself. What happens on tied scores
  differs: `accounts`, `activities`, and `virtualPhoneNumbers` fall back to
  a fixed newest-first tie breaker, while `users` falls back to a user-ID
  tie breaker that does follow `sortMode` — so on an unfiltered `users`
  list the direction still changes the order. Relevance is only meaningful
  when `filter` is set; when listing without search text, name the column
  you actually want.
- Enum values are UPPER_SNAKE (`NAME`, `UPDATED_AT`, `ASC`); field and
  argument names are camelCase.

### Retrying mutations safely

Use an idempotency key only when the mutation's input type declares
`idempotencyKey`. It identifies one logical action rather than one HTTP
attempt. Generate a UUID v4 or v7 before the first request and retain it with
the pending action. Reuse that exact key with identical behavior-affecting
input after a timeout, connection loss, ambiguous 5xx response, or an
`IDEMPOTENCY_REQUEST_IN_PROGRESS` error. If that error includes
`retryAfterMs`, wait at least that long before retrying.

If `IDEMPOTENCY_REQUEST_IN_PROGRESS` persists, do not infer that the effect
failed and do not silently switch to a new key: execution may have completed
before its replay result was stored. Reconcile the domain state or ask the user
before another attempt. The claim expires after 24 hours, but retrying after
expiry can repeat an effect whose outcome was lost.

Generate a new key when the user requests a new action or any semantic input
changes. Never recycle a key across mutations, and never retry changed input
under the old key: the API returns `IDEMPOTENCY_KEY_CONFLICT`. A successfully
stored response payload completes the attempt. A top-level GraphQL error may
occur before the key is claimed or leave a claimed attempt incomplete, so do
not assume that error created a replayable result and do not blindly rekey it.
`clientMutationId` remains a Relay client-correlation value and does not
deduplicate server effects.

Prefer supplying the key for mutations that create records, send messages,
charge money, enqueue work, or otherwise cause an effect that would be harmful
to repeat. If the input type has no `idempotencyKey`, the API makes no generic
deduplication promise; inspect the schema and mutation-specific documentation
before retrying.

## Timeframe Arguments

- Instant bounds are named `startAt` / `endAt` and typed `Instant`: a full
  ISO8601 timestamp **with an explicit offset**, e.g.
  `"2026-08-01T00:00:00Z"`. A bare date on an `Instant` bound is a
  deliberate coercion error, not a value silently expanded to midnight.
- Calendar-date bounds are named `startOn` / `endOn` and take a bare
  `YYYY-MM-DD`. A timestamp on a date bound is rejected the same way.
- Each bound's schema description states inclusivity and the timezone it
  resolves in; date bounds generally resolve in the account's timezone.
- The v1 REST API's `start_date` / `end_date` parameter names never appear
  in GraphQL — do not carry them over.

## Money Values

Money is a structured object, never a bare number:

```graphql
{ amount currency minorUnits scale }
```

- `amount` is the value in the currency's major unit as a decimal string
  (e.g. `"59.0025"`), exact and unrounded. Pass it through as-is for
  display, CSV, or export. Never accumulate it as a binary float — totals
  drift.
- For exact arithmetic use `minorUnits` with `scale` (`minorUnits`
  `"590025"` at scale 4 is 59.0025). Like `amount`, `minorUnits` arrives as
  a **signed integer string**, not a JSON number — `"-500"` is a legitimate
  value (a credit or negative balance), so do not validate it as
  digits-only. Parse it with an arbitrary-precision integer type
  (`BigInt()` in JavaScript). `scale` varies between values, so normalize
  to a common scale before comparing or summing `minorUnits`.
- `currency` is a currency code enum (currently `USD`).

## Public API

The unauthenticated public API (`public_schema.graphql`) is served at
`https://app.ctm.com/public_graphql` and needs no token. Through the CLI:

```sh
ctm public rack-rate-plans list
ctm exec --public --input ./public-query.graphql
```

## Schema Files

Every CLI release attaches the exact GraphQL schemas the binaries were
generated from — the API contract for that version:

```sh
curl -sLO https://github.com/calltracking/ctm-cli/releases/latest/download/schema.graphql
curl -sLO https://github.com/calltracking/ctm-cli/releases/latest/download/public_schema.graphql
```

If the installed binary is not the latest release, download from the
release tagged `v<ctm version>` instead of `latest`, so the schema you
derive operations from matches the binary's generated commands.

Use them as the source of truth for field names, argument types, enum
values, and declared defaults; for code generation (`graphql-codegen`,
Apollo) and query linting; and diff between releases (e.g.
`graphql-inspector diff`) to see how the API changed.

## Safety

- Mutations change live account configuration. Show the user the mutation
  and variables and get confirmation before executing one; prefer read-only
  queries when exploring. A `ctm auth login` token only permits mutations
  when the user checked "Write access required" while authorizing — a
  mutation rejected as read-only means the user has to sign in again with
  write access, not that the operation is wrong.
- GraphQL responses can carry both partial `data` and an `errors` array —
  check both before treating a request as successful. When `errors` is not
  empty, `ctm exec` exits with status 1, prints a summary with each error's
  code and other scalar extensions to stderr, and, with the default or
  `--output raw` and no `--field`, prints the whole response (`data` and
  `errors` with every extension, such as `retryAfterMs`) to stdout.
- Exports the user asked for (CSV/JSON of reports, numbers, users)
  legitimately contain real customer data — write them to the destination
  the user chose. Everywhere else — example queries, documentation, logs,
  bug reports, anything shared beyond that destination — use placeholders,
  never real phone numbers, tokens, or customer data.
