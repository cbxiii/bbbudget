# Expense entry and this month's total

Status: approved sprint specification, materialized for S1-001 on 2026-12-22.
Approval evidence: `docs/decisions.md`; planning brief: `docs/tasks/S1-001-planning.md`.
The human approved the revised plan with “Implement the plan.” Vite's dev server counts
as deployment. This document does not claim implementation, verification or human merge.

## Goal and approved data

One person can add a categorized expense, see this month's total and entries, and delete
a mistake. USD only; no account or sync. Use synthetic data for development and verification.

- Store and sum exact integer cents. Parse decimal text without floating-point multiplication;
  format dollars only for display. Each expense is 1–99,999,999 cents ($0.01–$999,999.99).
  All amounts and totals must be safe integers. Reject additions that would make the
  affected month's total exceed `Number.MAX_SAFE_INTEGER`; do not partially save.
- Categories, in order: Food, Transport, Housing, Utilities, Health, Entertainment, Shopping,
  Other. Every expense requires one category; there is no initial default.
- Dates are calendar dates from 1900-01-01 through today in the browser's local timezone.
  Persist dates without UTC conversion. The server validates the submitted timezone and date.
- The browser's local timezone defines today and this month. Past-month expenses persist
  but are excluded from the current total/list. There is no month navigation this sprint.
- Persist in the isolated local PostgreSQL 18 named volume. Normal app/database stops,
  restarts and redeployments retain it. It is the only stored copy; no backups are provided.

## Screen, steps and layout

One page titled **Expenses** contains:

1. **Add expense** form: **Amount (USD)**, **Category**, **Date**, **Add expense** button.
2. **This month · {month and year}**, **Total spent**, and the USD total with two decimals.
3. **This month's expenses** list with date, category, amount and Delete action for each entry.

Supporting text: **Saved on this computer. No sync or backups.**

The user enters an amount, selects a category, optionally changes the default date and submits.
The list orders dates descending, then creation time descending, with UUID as a deterministic
tie-breaker. Dates display as unambiguous month-name dates; they never shift because of UTC
conversion. Amounts use USD formatting with two decimals and grouping at display boundaries.

At small widths use one column, form before total/list. At wider widths place the form beside
the total/list, preserving the same DOM reading order. At 320 CSS pixels, labels, totals,
entries and actions must fit or wrap without horizontal scrolling or clipped text. No table
layout may force horizontal scrolling.

## Form and validation wording

**Amount (USD)** is initially blank, with placeholder `0.00` and a decimal input keyboard.
Trim surrounding whitespace. Accept a whole-number part with zero, one or two decimal digits,
such as `12`, `12.3`, `12.34`; leading zeros are harmless. Reject a trailing decimal point,
missing whole-number part, currency symbols, commas, exponent notation, negatives and more
than two decimals. Input restrictions must not prevent users from entering and correcting text.

| Condition | Message |
| --- | --- |
| Amount blank | **Enter an amount.** |
| Invalid amount syntax | **Enter an amount in dollars with up to 2 decimal places, such as 12.34.** |
| Zero, negative or above the expense limit | **Enter an amount from $0.01 to $999,999.99.** |
| Safe monthly total exceeded | **This expense would exceed the supported total. Nothing was saved.** |
| Category unselected | **Choose a category.** |
| Date blank | **Choose a date.** |
| Date invalid, before 1900-01-01 or after local today | **Choose a valid date from January 1, 1900 through today.** |

For parseable negative decimal amounts, use the range message; malformed negative text uses
the syntax message. Huge valid decimal text uses the range message without unsafe conversion.

**Category** is a labeled native select, initially **Choose a category**, with the eight
approved options. **Date** is a labeled native date input, initially local today, with the
approved minimum/maximum. Do not overwrite a user's selected date during refresh or rollover;
revalidate against the current local today at submission.

Validate on submission, preserve all entered values, show inline errors associated with their
fields and focus the first invalid field in form order. Server validation repeats the checks;
field errors map back to the same fields. Invalid submissions change no stored data.

## Saving, success, failure and duplicates

During submission, label the button **Saving…**, disable repeated submission and prevent
edits to the in-flight values. Preserve input. Repeated click/Enter events do not create
additional requests. Retries reuse the original UUID and payload; a completed intentional new
submission gets a new UUID even when amount/category/date match a prior expense.

Only confirmed persistence counts as a successful save. After confirmation, refresh the
server-confirmed current-month list and total. Never optimistically add to the total. Clear
Amount, retain Category and Date, and focus Amount for another entry.

- Current-month success: **Expense added.**
- Past-month success: **Expense added for {formatted date}. It isn't included in this month's total.**
- Definite failed save: **Couldn't save the expense. Your entries are unchanged. Try again.**
  Preserve fields and provide **Try again**.
- Uncertain result after a connection interruption: **We couldn't confirm whether this
  expense was saved. Retry to check safely.** Keep that submission pending, preserve its
  UUID/payload and offer **Try again**. Do not let a new submission replace the unresolved
  one or announce success before confirmation. A retry must not duplicate a persisted entry.

Announce save success politely without moving focus away from Amount. If persistence succeeds
but the subsequent list refresh fails, retain the success message and the refresh-failure
state below; a read failure must not offer to create the already confirmed expense again.

## Loading, empty, refresh and unavailable states

| State | Presentation and action |
| --- | --- |
| Initial load | **Loading this month's expenses…**; no misleading zero total; submission unavailable until initial data is loaded. |
| Empty month | Total **$0.00**; **No expenses this month. Add your first expense above.** |
| Initial load failure | **Couldn't load expenses. Check that the local app and database are running, then try again.**; **Try again** reloads. Saving and deletion remain unavailable until a successful load. |
| Refresh in progress | Retain confirmed data, mark **Refreshing…**, and prevent duplicate refresh actions. |
| Refresh failure | Retain confirmed data and visibly state **Couldn't refresh. Showing previously loaded expenses.**; provide **Try again**. Disable saving and deletion until a successful refresh, including while retrying. |

Refresh on local month rollover, window focus and visibility restoration, deriving the month
again from the browser's current local date/timezone. Use one coherent server result for list
and total; stale requests must not overwrite newer results. Previously loaded data from another
month must keep its original month label while refresh is pending or failed, so it is never
presented as the new month's total. Refresh must not discard partially entered form values.

Offline/network and database failures use these same load/save/delete states, without technical
diagnostics, credentials or payloads. There is no cloud-sync or authentication state because
neither is in scope. There is no separate database-loading screen; service availability is
represented by the loading/unavailable states above.

## Permanent deletion

Each entry has a visible **Delete** action with an accessible name identifying its amount,
category and date. Open a modal titled **Delete expense?** containing:

**Permanently delete {amount} · {category} · {date}? This cannot be undone.**

Buttons: **Cancel** and **Delete expense**. Focus Cancel initially. Trap focus within the
dialog; Escape cancels before submission. Cancellation changes nothing and returns focus
to the initiating Delete action.

While deleting, show **Deleting…**, prevent duplicate requests and retain the entry and total
until server confirmation. Prevent dismissal while the outcome is pending. A retry targets
the same UUID; an already absent entry counts as successful deletion.

On success, close the dialog, refresh confirmed list/total and announce **Expense deleted.**
Focus the next entry's Delete action, the previous entry if necessary, or the list heading if
the month is empty. If the list refresh fails after confirmed deletion, show the refresh error
and preserve the delete-success outcome; do not report that the deletion itself failed.

On a definite or uncertain deletion failure, keep the dialog open and state **Couldn't delete
the expense. Try again.** Preserve confirmed data and offer **Try again** for the same entry.
Only confirmed success changes the displayed total. No undo, trash or recovery interface.

## Keyboard, focus and accessibility

Use semantic headings, visible persistent labels, native form controls and a visible focus
indicator. Associate errors using `aria-describedby` and invalid state; do not rely on color
alone. Tab follows DOM order; Enter submits when appropriate; select/date controls keep their
native keyboard behavior. Announce progress/success politely and errors accessibly. Avoid
repeated announcements on background focus refreshes. Controls have comfortable touch targets,
and foreground/background colors provide readable contrast. No animation is necessary.

## Deployment and exclusions

The approved local deployment is Docker Compose running Vite, the Node API and PostgreSQL.
Only Vite is published at `http://127.0.0.1:3000`; API/database ports remain internal. Vite
proxies API requests. Start/stop is manual; automatic reboot startup is not included.
Production build remains a required check even though Vite counts as deployment.

Normal stop/redeploy must preserve the database volume and locally generated credentials;
deleting the volume loses entries. Never inspect secret files or put personal data in logs,
screenshots, fixtures or tracking records.

Out of scope: editing, notes, custom categories, month navigation, budgets, reports, accounts,
cloud sync, remote hosting, Supabase, bank integrations, payments, telemetry and backups.

## Verification handoff

Tester-authored repeatable manual scenarios live in `docs/tasks/S1-00N-verification.md`
beside the sprint briefs. Cover valid current/past-month saves, exact cents, all validation
boundaries, safe totals, intentional duplicates versus retries, load/save/delete failures,
confirmed/cancelled deletion, keyboard/focus, 320px layout, rollover/timezone changes and
persistence through restart/redeployment. Use synthetic data only. No automated test runner
has been approved; lint, TypeScript and build success do not constitute behavioral coverage.
