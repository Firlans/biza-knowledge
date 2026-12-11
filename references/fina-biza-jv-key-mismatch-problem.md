# FINA Biz-A JV Key Mismatch Problem

Use this reference when a JV-backed Biz-A module loads, opens, approves, edits,
or posts a FINA journal voucher and the issue involves its ID, type, or number.

## Problem Signal

- A FINA-backed form/list fails with an error like `Column unknown JV.ID`.
- An approved Other Payment, Other Receipt, or Journal Voucher flow opens a row from FINA but queries it with `JV.ID`.
- A list action column passes the wrong identifier into an approved form.
- The same module reads both the local Biz-A JV table and the FINA JV table.
- A previous migration changed the local Biz-A JV primary key to `ID`, but the FINA database still uses `JVID`.

## Root Cause

Biz-A and FINA can expose similar JV entities with different primary keys:

- Local Biz-A JV table: use `JV.ID` when querying the Biz-A database.
- FINA JV table: use `JV.JVID` when querying `config.api.finaDbIndex`.
- Mapping from local Biz-A JV to FINA JV: use a dedicated mapping field such as `JV.jvid_fina`.

The bug usually appears when a local Biz-A rename from `JVID` to `ID` is applied too broadly and accidentally changes FINA paths. In FINA, `JV.ID` may not exist, so `queryData` fails before the form can load.

## Corrected Approach

Trace the database boundary before changing any JV path.

For FINA-backed list rows:

```javascript
{
    title: '',
    data: 'jv.jvid',
    button: [{ onClick: 'editOnClick' }],
}
```

For FINA `queryData` calls:

```javascript
const param = {
    filter: [
        { junction: '', column: 'JV.jvid', operator: '=', value1: jvid },
    ],
    columns: [
        { data: 'JV.jvid', key: 'jvid' },
        { data: 'JV.jvid.jvid.JVDET.seq', key: 'seq' },
    ],
    dbIndex: this.config.api.finaDbIndex,
};
```

For local Biz-A lookup by FINA JV id:

```javascript
const param = {
    filter: [
        { junction: '', column: 'JV.jvid_fina', operator: '=', value1: jvid },
    ],
    columns: [
        { data: 'JV.id', key: 'jvid' },
        { data: 'JV.pembayaran_ke', key: 'pembayaran_ke' },
    ],
};
```

## Implementation Checklist

1. Identify whether each query targets Biz-A or FINA by checking `dbIndex`, `finaDbIndex`, `beforeLoadData`, and the `queryData` call.
2. In FINA lists, use row action data from `jv.jvid`, not `jv.id`.
3. In approved FINA forms, filter FINA JV by `JV.jvid`.
4. In FINA JV header-to-detail paths, use `JV.jvid.jvid.JVDET.<field>`.
5. In local Biz-A cross-reference queries, use `JV.jvid_fina` to find the local row and use `JV.id` only for Biz-A columns.
6. Avoid broad replace operations for `JV.ID` or `jv.id`; change only the path whose database boundary is known.

## Returning from JV Edit to Account History

Keep the report's applied filters and selected result identity in user-scoped
session storage before leaving the report. In Spiritia, the result key combines
the source database with the posting row ID. Several postings can share the
same displayed `JVNUMBER`. On Save or Cancel, reload with the saved filters
and use the posting identity to find the original row. If it is no longer in
the results, fall back to the displayed reference or previous position.

Test the return route with two result rows that share the displayed number
and have different posting IDs. See the [Spiritia report](../../Spiritia/v2/reportHistory.js)
and [regression test](../../Spiritia/v2/tests/reportHistoryDrillDown.test.js).

## Duplicate voucher number during FINA posting

When FINA returns `Voucher No. '...' already exist` after an empty duplicate
lookup, read the stored FINA header by exact voucher number. In Spiritia,
`TdmJV` posts with payload `transType: 'GLJV'` and FINA stores the journal
as `SOURCE = 'GL'` and `TRANSTYPE = 'JV'`. The duplicate lookup filters by
`JV.JVNUMBER` and the stored type `JV`.

When FINA reports a duplicate after the first lookup, read the exact number
again. Before linking an existing journal, verify its source, type, number,
date, and detail against the pending payload. Resolve the Biz-A row by exact
voucher number and check its ID against the pending record. A read-only check
on Spiritia found two local rows with distinct voucher numbers and the same
`JVID_FINA`, so recovery needs both the FINA journal and the local voucher
identity.

If verification rejects a previously posted journal, inspect the response
and field representations before treating it as a number collision. The
Spiritia verifier accepts a row array or a response with a `data` array.
It trims padded text and compares timezone-bearing timestamps as calendar
dates in Asia/Jakarta. Trim voucher numbers during counter scans as well.
Keep checking the returned FINA `JVID`, the local voucher owner, and the
journal details. Regression fixtures cover both response shapes, a timestamp
at midnight WIB, padded values, and rejection when the details differ.

Test a duplicate response after an empty first lookup, successful recovery
for the matching journal, and rejection when the Biz-A row belongs to
another record. The lookup and ownership checks were verified against the
local API. [FINA query](../../Spiritia/v2/lib_qry.js) ·
[Posting flow](../../Spiritia/v2/lib_cashAdvance.js) ·
[Regression tests](../../Spiritia/v2/tests/cashAdvance.test.js).

## Editing and deleting a posted advance

A posted Spiritia advance can still have settlement status `Open`. Check the
settlement link separately from the posting status. Edit targets the existing
FINA `JVID` and verifies the journal source and type. The FINA edit payload
omits the existing voucher number and transaction date. In Spiritia v2 the
posted snapshot in `JV_DATA` is also the base for a pending edit. Store edit
metadata and changed detail fields in that BLOB, then reconstruct the request
on retry using the same FINA ID. A FINA rejection restores the original
snapshot. After FINA confirms, persist the updated snapshot with its confirmed
revision before finalizing the Biz-A header. If header finalization fails,
retry that step using the confirmed revision.

For a database with the old edit BLOB, check that legacy edits have finished
before replacing the dependent triggers and dropping the column. Run the
upgrade with the script runner set to stop on error. The Firebird fixture
starts with a pending legacy edit, verifies that the upgrade halts with that
edit still readable, then verifies the upgrade after the edit is resolved.
[Upgrade script](<../../Spiritia/v2/sql/01-101226- cash-advance-drop-edit-data.sql>)

For deletion, check the linked FINA header before starting and retain the
Biz-A row while the outcome is pending. Check by both `JVID` and `JVNUMBER` so a
matching number under another ID prevents cleanup. For the original target,
also check source and transaction type. After the delete attempt, verify that
the FINA lookup is empty before marking the deletion confirmed and removing
the local master and approval. A lost response followed by a failed read
leaves the local state pending. A retry can complete local cleanup once the
lookup confirms absence.

Keep the source locked against a new settlement during either pending
operation. Spiritia also records the source revision when selecting an advance
for settlement. The local trigger checks the revision again when the settlement
link is written, including when an edit finished after the form last read it.

Jest covers retry after a lost response, rejection by FINA, failure after FINA
confirms but before local finalization, and a stale source revision. Firebird
2.5 fixtures verify the local guards, transitions, and upgrade. FINA mutations
on the tenant still require verification. [Edit flow](../../Spiritia/v2/lib_cashAdvance.js),
[delete flow](../../Spiritia/v2/newJournalVoucherList.js), and
[regression](../../Spiritia/v2/tests/cashAdvance.test.js).

## What To Avoid

- Do not use `JV.ID` in a `queryData` call whose `dbIndex` is `config.api.finaDbIndex`.
- Do not change local Biz-A `JV.ID` paths to `JV.JVID` just because the target flow is FINA-backed.
- Do not pass a local Biz-A `id` from a FINA approved list into a form that loads by FINA `JVID`.
- Do not rely on casing differences (`JV.ID` vs `JV.id`) to decide the database; check the actual `dbIndex`.

## Related Files And Patterns

- `APL/otherPaymentListApproved.js`
- `APL/otherPaymentFormApproved.js`
- `APL/otherReceiptListApproved.js`
- `APL/otherReceiptFormApproved.js`
- `.agents/references/rename-used-column-rules.md`
- `.agents/references/biz-a-query-join-depth-problem.md`
