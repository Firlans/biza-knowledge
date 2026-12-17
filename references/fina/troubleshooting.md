# Troubleshooting FINA

## ID JV, nomor voucher, dan pencairan yang terposting

Use this reference when a JV-backed Biz-A module loads, opens, approves, edits,
or posts a FINA journal voucher and the issue involves its ID, type, or number.

**Gejala**

- A FINA-backed form/list fails with an error like `Column unknown JV.ID`.
- An approved Other Payment, Other Receipt, or Journal Voucher flow opens a row from FINA but queries it with `JV.ID`.
- A list action column passes the wrong identifier into an approved form.
- The same module reads both the local Biz-A JV table and the FINA JV table.
- A previous migration changed the local Biz-A JV primary key to `ID`, but the FINA database still uses `JVID`.

**Penyebab**

Biz-A and FINA can expose similar JV entities with different primary keys:

- Local Biz-A JV table: use `JV.ID` when querying the Biz-A database.
- FINA JV table: use `JV.JVID` when querying `config.api.finaDbIndex`.
- Mapping from local Biz-A JV to FINA JV: use a dedicated mapping field such as `JV.jvid_fina`.

The bug usually appears when a local Biz-A rename from `JVID` to `ID` is applied too broadly and accidentally changes FINA paths. In FINA, `JV.ID` may not exist, so `queryData` fails before the form can load.

**Perbaikan**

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

**Pemeriksaan**

1. Identify whether each query targets Biz-A or FINA by checking `dbIndex`, `finaDbIndex`, `beforeLoadData`, and the `queryData` call.
2. In FINA lists, use row action data from `jv.jvid`, not `jv.id`.
3. In approved FINA forms, filter FINA JV by `JV.jvid`.
4. In FINA JV header-to-detail paths, use `JV.jvid.jvid.JVDET.<field>`.
5. In local Biz-A cross-reference queries, use `JV.jvid_fina` to find the local row and use `JV.id` only for Biz-A columns.
6. Avoid broad replace operations for `JV.ID` or `jv.id`; change only the path whose database boundary is known.

### Returning from JV Edit to Account History

Keep the report's applied filters and selected result identity in user-scoped
session storage before leaving the report. In Spiritia, the result key combines
the source database with the posting row ID. Several postings can share the
same displayed `JVNUMBER`. On Save or Cancel, reload with the saved filters
and use the posting identity to find the original row. If it is no longer in
the results, fall back to the displayed reference or previous position.

Test the return route with two result rows that share the displayed number
and have different posting IDs. See the [Spiritia report](../../../Spiritia/v2/reportHistory.js)
and [regression test](../../../Spiritia/v2/tests/reportHistoryDrillDown.test.js).

### Duplicate voucher number during FINA posting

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
local API. [FINA query](../../../Spiritia/v2/lib_qry.js) ·
[Posting flow](../../../Spiritia/v2/lib_cashAdvance.js) ·
[Regression tests](../../../Spiritia/v2/tests/cashAdvance.test.js).

### Editing and deleting a posted advance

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
[Upgrade script](<../../../Spiritia/v2/sql/01-101226- cash-advance-drop-edit-data.sql>)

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
on the tenant still require verification. [Edit flow](../../../Spiritia/v2/lib_cashAdvance.js),
[delete flow](../../../Spiritia/v2/newJournalVoucherList.js), and
[regression](../../../Spiritia/v2/tests/cashAdvance.test.js).

**Batas penerapan**

- Do not use `JV.ID` in a `queryData` call whose `dbIndex` is `config.api.finaDbIndex`.
- Do not change local Biz-A `JV.ID` paths to `JV.JVID` just because the target flow is FINA-backed.
- Do not pass a local Biz-A `id` from a FINA approved list into a form that loads by FINA `JVID`.
- Do not rely on casing differences (`JV.ID` vs `JV.id`) to decide the database; check the actual `dbIndex`.

**Rujukan**

- `APL/otherPaymentListApproved.js`
- `APL/otherPaymentFormApproved.js`
- `APL/otherReceiptListApproved.js`
- `APL/otherReceiptFormApproved.js`
- [Ganti nama kolom dengan dependensi](../database/rules.md#ganti-nama-kolom-dengan-dependensi)
- [Query relation path atau filter bertingkat gagal](../data/troubleshooting.md#query-relation-path-atau-filter-bertingkat-gagal)

## Simpan perubahan JVDET secara incremental

Use this reference when a Biz-A JV-backed form edits local `JVDET` rows and the requirement is to update existing detail rows instead of deleting all rows and recreating them. This commonly applies to Other Payment, Other Receipt, and Journal Voucher forms that save the local Biz-A `JV` / `JVDET` tables.

**Gejala**

- Saving an edited JV-backed form calls `deleteModelNonId('JVDET', 'JV_ID', jvid, ...)` before inserting all current rows again.
- Edited detail rows lose their original `JVDET.ID`.
- New detail rows are not clearly marked as new in the payload.
- A detail-grid load maps `id` from `seq`, so the save flow cannot distinguish existing rows from new rows.
- The first local `JVDET` row (`SEQ = 0`) is used as the bank/cash header row and is not rendered in the detail grid, so the save payload sends `id: null` for `seq: 0` during edit.
- A user asks to delete only rows removed during editing.

**Penyebab**

`JVDET` has its own primary key (`ID`) and a parent foreign key (`JV_ID`). When the form rebuilds details by deleting every `JVDET` row for a parent `JV_ID`, it destroys stable detail IDs and makes edit tracking impossible.

Another common mistake is loading the grid row `id` from `JVDET.SEQ`. `SEQ` is only the line number. It is not the primary key and must not be used as the update identifier.

In Other Payment and Other Receipt, the row with `JVDET.SEQ = 0` represents the header bank/cash account. That row is sliced out before assigning detail-grid rows (`dt.slice(1)`), so its `JVDET.ID` will not survive through the grid row `id`. If the load flow does not copy `dt[0].id` into model state, `masterDataBiza()` sends the header row back with `id: null`, and Firebird may insert a duplicate `(JV_ID, SEQ = 0)` row instead of updating the existing row.

**Perbaikan**

Load the local Biz-A `JVDET.ID` into the detail-grid row and send that same `id` back in the `jvdet` payload. For new rows, send `id: null` explicitly.

```javascript
columns: [
    { data: 'JV.id.jv_id.JVDET.id', key: 'id' },
    { data: 'JV.id.jv_id.JVDET.seq', key: 'seq' },
]
```

```javascript
const rows = model.other_paymentdet.map((row, index) => ({
    id: row.id ?? null,
    seq: index + 1,
    glaccount: row.glaccount,
    jv_id: jvid,
}));
```

For Other Payment and Other Receipt header rows, preserve the `SEQ = 0` row ID separately during edit load:

```javascript
this.model.header_jvdet_id = dt[0].id;
```

Then send it when building the unshifted header `jvdet` row:

```javascript
json.jvdet.unshift({
    id: model.header_jvdet_id ?? null,
    seq: 0,
    glaccount: model.glaccount,
});
```

Before saving details, query existing local `JVDET` rows by `JV_ID`, compare existing IDs with current payload IDs, and delete only IDs that are no longer present. Then call `sendModel` for every current row so rows with an `id` update and rows with `id: null` insert.

**Pemeriksaan**

1. Identify the database boundary. This rule is for local Biz-A `JVDET`, not FINA `JVDET`.
2. Add `JVDET.ID` to the local load query and map grid row `id` from that field.
3. Preserve `seq` separately from `id`; never use `seq` as the primary key.
4. If the form slices the header row out of the grid, preserve `dt[0].id` in model state before `grid.assignData({ data })`.
5. Build every `jvdet` payload row with an explicit `id`:
   - existing row: loaded `JVDET.ID`
   - Other Payment/Receipt header row (`seq: 0`): `model.header_jvdet_id`
   - new row: `null`
6. Query existing rows with `JVDET.JV_ID = jvid` and columns `JVDET.ID`, `JVDET.SEQ`.
7. Delete only existing IDs missing from the current payload.
8. Save current rows sequentially with `sendModel(row, this.config.api, 'JVDET')`.
9. Keep the save flow as one RxJS chain with one final subscription.

**Batas penerapan**

- Do not delete every `JVDET` row for a `JV_ID` during normal edit save.
- Do not use `id: true`, empty strings, or other sentinels for new rows; use `id: null`.
- Do not map grid `id` from `JVDET.SEQ`.
- Do not compare deleted rows by `seq`; compare by `JVDET.ID`.
- Do not assume the header `SEQ = 0` row is covered by detail-grid row mapping; preserve its ID separately when the grid only receives rows from `dt.slice(1)`.
- Do not apply this rule blindly to FINA database paths. For FINA key boundaries, load [ID JV, nomor voucher, dan pencairan yang terposting](#id-jv-nomor-voucher-dan-pencairan-yang-terposting).

**Rujukan**

- `APL/otherPaymentForm.js`
- `APL/otherReceiptForm.js`
- `APL/journalVoucherForm.js`
- [ID JV, nomor voucher, dan pencairan yang terposting](#id-jv-nomor-voucher-dan-pencairan-yang-terposting)
- [Baris lama masih terlihat setelah dihapus](../detail-grid/troubleshooting.md#baris-lama-masih-terlihat-setelah-dihapus)
- [Ganti nama kolom dengan dependensi](../database/rules.md#ganti-nama-kolom-dengan-dependensi)

## Baris detail dari grup FINA berlebih atau hilang

Use this reference when a FINA-backed form loads document detail rows and the query returns duplicated rows because item group metadata such as `groupno` or `group_quantity` is joined into the detail result.

**Gejala**

- A saved DO, SI, SO, or other FINA document opens with an empty `detail-grid` even though FINA has detail rows.
- Filtering by `groupno` removes every row when all returned rows have a `groupno`.
- The query result contains repeated rows with the same real detail identity, for example the same `detail_extended_guid`, `ARINVDET` row, `seq`, and `itemno`, but different group labels.
- The expected UI should show one saved document detail per real FINA detail row, not every group metadata row.

**Penyebab**

FINA detail queries can multiply one document detail row when the query joins item group or package metadata. A filter like this is unsafe:

```javascript
const groupno = rows.filter(row => !row.groupno).map(row => row.itemno)
const detail = rows.filter(row => groupno.includes(row.groupno) || !row.groupno)
```

That pattern assumes every group child has a non-group parent row in the same result. When the source result only has group rows, `groupno` becomes empty and all detail rows are eliminated.

**Perbaikan**

Normalize the loaded FINA rows before mapping them to grid details:

1. Identify the stable detail key. Prefer `detail_extended_guid`; otherwise use the FINA detail id; only fall back to a composite such as `seq-itemno` if there is no better key.
2. Keep one row per stable detail key.
3. If both a grouped and non-grouped version exist, prefer the non-grouped row.
4. Remove query-only group metadata from saved FINA detail rows before assigning the edit/view grid, unless the business flow truly needs to edit group children.
5. Sort after normalization by numeric `seq`.
6. Map normalized rows through the existing `build...DetailFrom...Row` helper.

Short pattern:

```javascript
normalizeDocumentDetailRows: function (rows) {
    const sourceRows = Array.isArray(rows) ? rows : []
    const rowsByDetailKey = sourceRows.reduce((acc, row) => {
        const detailKey = row.detail_extended_guid || row.id_detail || `${row.seq}-${row.itemno}`
        const existingRow = acc.get(detailKey)

        if (!existingRow || (existingRow.groupno && !row.groupno)) {
            const normalizedRow = { ...row }
            delete normalizedRow.groupno
            delete normalizedRow.group_quantity
            acc.set(detailKey, normalizedRow)
        }

        return acc
    }, new Map())

    return Array.from(rowsByDetailKey.values())
        .sort((a, b) => Number(a.seq) - Number(b.seq))
}
```

**Pemeriksaan**

- [ ] Inspect the actual FINA query result before changing filters.
- [ ] Check whether duplicates share `detail_extended_guid`, detail id, or another stable detail key.
- [ ] Add a named normalization helper, such as `normalizeDODetailRows` or `normalizeDocumentDetailRows`.
- [ ] Call the helper in the edit/view load path before `build...DetailFrom...Row`.
- [ ] Do not use `filter(index => Boolean(index))` for detail row indexes, because index `0` is valid and would be dropped.
- [ ] Do not preserve `groupno` on saved FINA detail rows unless the loaded grid intentionally supports group child editing.
- [ ] Keep SO/new-document group expansion separate from saved DO/SI edit load normalization.

### Sales Invoice edit with group children

If saving an existing invoice returns `Child item of grouping can not be edited.`, check whether the payload includes group children even when the user changed only a header field such as the print template. Endo Medika derives the child marker from the `--` prefix in the original FINA `ITEMOVDESC` before mapping the visible item description. The same SKU can occur as both a child and a standalone row, so use the detail `SEQ` to recover the marker from the original rows if the grid omits it.

Keep children visible and read-only. Send the editable parent and standalone rows with their original `SEQ`. The FINA Sales Invoice specification follows the Inventory Adjustment edit contract, where omitted rows stay in the document and deletion requires an explicit flag. [Sales Invoice group item contract](../../../finacloud/docs/spesifikasi-si-fina-bizA.md#10-group-item-kit), [detail edit contract](../../../finacloud/docs/spesifikasi-ia-fina-bizA.md#133-format-json-ke-fina-api).

The Endo Medika fixture loads a parent, a child, and a standalone row with the same SKU as the child. It checks that the editor closes on the child and that the save sends the selected template and the standalone batch change while omitting the child. A test-company invoice is needed to verify the FINA save. [Sales Invoice regression](<../../../Endo Medika/test/SIFormExport.test.js>).

**Rujukan**

- `Endo Medika/DOForm.js`: `normalizeDODetailRows`, `existItem`, `buildDeliveryOrderDetailFromDORow`.
- [Extended field kosong atau salah skala](../detail-grid/troubleshooting.md#extended-field-kosong-atau-salah-skala): use this separately when the issue is a missing or scaled FINA extended field, not duplicated group metadata.
- [Baris lama masih terlihat setelah dihapus](../detail-grid/troubleshooting.md#baris-lama-masih-terlihat-setelah-dihapus): use this separately when the grid UI still shows stale rows after data assignment.

## Akun potongan Customer Receipt per invoice

**Gejala**

A Customer Receipt shows a discount total but the dialog cannot recover the
account for the selected invoice. In the original Proton multi-invoice flow,
the dialog collected the amount and sent `ARINVPMT.DISCTAKENAMOUNT`. The
amount field carries the invoice aggregate. The account belongs to a child
row in `ARINVPMT_DISC` linked by `INVPMTID`.
[Existing POS Sales FML and lookup](<../../../MITRA SAPUTRA/posSalesList.js>)

### Discount account choices in Proton

The single-invoice and multi-invoice dialogs both call
`buildDiscountDialogFields`. Apply account selection rules there so both
forms use the same FINA lookup. For Proton, the editable **Informasi Diskon**
account lookup filters `GLACCNT.ACCOUNTTYPE` with `in` and `(10,17,19)`.
These codes mean Other Current Asset, Revenue, and Expense in the
[FINA COA mappings](../../../Spiritia/Trunk/coaForm.js).

Keep the account lookup disabled with an empty filter in read-only dialogs
so historical account codes remain eligible for name lookup. Verify the
filter by opening the dialog through each form in regression tests, and
check account search and historical display in the target tenant.
[Shared dialog fields](../../../Proton/lib_pelunasan.js)

### Payload and readback

- On the existing FML create path, give the invoice payment its own ID.
  Nest `ARINVPMT_DISC` under that invoice payment, use the parent ID in both
  `MASTERID` and `INVPMTID`, and include the child in the audit transaction
  count. Map the selected account to `DISCACCOUNT`.
- The Proton `TdmARPayment` edit path keeps the allocation ID and uses a
  nested `detail` with the existing discount `seq` for an update or removal.
  Read the stored sequence and amount before editing so an unchanged account
  can stay in place and a new value cannot overwrite a different invoice.
- For readback, join `ARINVPMT_DISC` to `ARINVPMT` by `INVPMTID` and filter
  by `PAYMENTID`. Keep the invoice ID and sequence in the result.
  [Payload](../../../Proton/lib_pelunasan.js) and
  [query](../../../Proton/lib_queryRaw.js)

### Biz-A metadata and legacy rows

In Proton, Kode Alat is an ITEM lookup. Persist the item code in Biz-A against
the payment and invoice. When an existing table also allows several legacy
rows identified by payment alone, use a nullable invoice ID and a unique
expression index that returns NULL for legacy rows. The expression produces
a key only for the payment and invoice pair. Keep legacy rows available for
readback. In Proton, a legacy discount can be associated with an invoice when
the payment has exactly one allocated invoice and the discount amounts agree.
[Migration](<../../../Proton/migrate/27 NOVEMBER 2026 task 6631 potongan per invoice.sql>)

### Verification

The Proton regression fixtures check parent-child FML IDs, the discount
account on edit and removal, and readback by invoice. A local Firebird test
ran the generated SELECT and confirmed that the migration accepts multiple
legacy rows for one payment while rejecting a duplicate payment and invoice
pair. Confirm posting and reloading the actual discount account in the target
FINA tenant when deploying. Proton's write payloads were verified with fixtures.
[Regression tests](../../../Proton/tests/pelunasanMulti.test.js)

**Rujukan**

- [Biz-A write APIs and read-only executeBlock](../data/rules.md#pemilihan-api-baca-dan-tulis)
- [Biz-A database standards](../database/rules.md#standar-skema-biz-a)
- [Detail-grid action button and row selection](../detail-grid/troubleshooting.md#tombol-add-atau-delete-tetap-terlihat)

## Nomor dokumen Biz-A dan FINA tidak sinkron

Use this reference when a Biz-A form must keep its document number aligned with a FINA control-number procedure, especially for Sales Order numbers such as `GETSONUMBER.sonumber` and `SAVECTLNUMBER`.

**Gejala**

- New Biz-A SO shows only `_____` or a stale preview after `preparingData`.
- SO saves with the masked number instead of the real FINA number.
- FINA and Biz-A SO numbers drift because the FINA control number is not advanced after a successful Biz-A save.
- A new route passes `soid` as `"null"` or `"undefined"`, causing the form to treat the record as existing and skip number generation.
- The user asks to display a masked running segment such as `SO-0121/____` while saving the actual number such as `SO-0121/10024`.

**Penyebab**

FINA control-number procedures are authoritative for the next SO number. Do not infer the final SO number from local Biz-A SO history when the business rule says to use FINA.

Two mistakes commonly cause desync:

- Treating preview generation and final number reservation as the same step.
- Checking `model.soid` with a truthy check, where `"null"` is truthy and blocks new-record number lookup.

**Perbaikan**

For a new SO form:

1. In `preparingData`, call a helper such as `getCurrentSONumber`.
2. Query FINA with `queryData`, not raw SQL, when the source is simple:

```javascript
const param = {
    columns: [
        { data: 'GETSONUMBER.sonumber', key: 'sono' }
    ],
    dbIndex: this.config.api.finaDbIndex
}

return this.dataService.queryData(param, this.config.api, true, true)
```

3. Display a masked preview by replacing the final running-number digit group with `____`.

```javascript
buildSONumberPreview: function (soNumber) {
    const sourceNumber = String(soNumber || '')
    return sourceNumber.replace(/(\d+)(?!.*\d)/, '____')
}
```

4. Before saving a new SO, resolve the real number again from `GETSONUMBER`.
5. Save Biz-A master/detail with the real `sono`.
6. Only after save succeeds, advance FINA control number:

```sql
EXECUTE PROCEDURE SAVECTLNUMBER('<real-so-number>', 3)
```

**Pemeriksaan**

- [ ] Use a helper like `hasInternalValue` that treats `null`, `undefined`, empty string, `"null"`, and `"undefined"` as empty.
- [ ] Only call `getCurrentSONumber` for new records without a real Biz-A `soid`.
- [ ] Parse both direct `queryData` arrays and wrapped responses such as `{ data: [...] }`.
- [ ] Accept common key casing: `sono`, `SONO`, `sonumber`, `SONUMBER`.
- [ ] Do not use local SO history (`SO.SONO` order by desc) for final FINA-backed SO numbers.
- [ ] Keep the masked preview out of saved payloads; resolve the real number before `sendModel`.
- [ ] Run `SAVECTLNUMBER` after all relevant Biz-A save operations succeed, not before.
- [ ] Escape single quotes before interpolating document numbers in raw procedure SQL.

**Rujukan**

- `Endo Medika/SOForm.js` for `getCurrentSONumber`, `buildSONumberPreview`, `resolveSONumberBeforeSave`, and `saveSOControlNumber`.
- [Lifecycle, model, dan tampilan form](../forms/rules.md#lifecycle-model-dan-tampilan-form) for lifecycle placement: initial/reference data belongs in `preparingData`, save orchestration belongs in the save handler.

## Sinkronisasi Item melalui fml2fina

Use this reference when a Biz-A form saves or updates FINA Item data through `TFinaMethod/fml2fina`, especially when detail-grid rows are editable after being loaded from FINA.

**Gejala**

- `fml2fina` receives an FML XML string, but the generated edit XML only contains audit fields such as `USERGUID` and `FML_GUID`.
- A changed FINA field, for example `PreveredVendor`, `Weight`, `UnitPrice`, or `ItemDescription`, is not emitted in the edit FML.
- The edit payload uses item number as `ITEM ID` instead of the FINA item GUID.
- Insert and edit payloads are shaped the same even though FML expects different attribute names.
- A detail row was pulled from FINA, edited in the grid, then save cannot compare old value versus new value.
- `Tambah Item FINA` fills item fields but consumable `supplier` is empty because `ITEM.PREFEREDVENDOR` was not selected.
- A FINA row has `categoryid: null`, but save does not update item category because the old snapshot fell back to the current form category.
- Category-specific required fields behave incorrectly: `agency_id` should be required only for `PART`, while `supplier` should be required only for `CONSUMABLE`.

**Penyebab**

FINA edit FML is diff-based. The form must keep the original FINA values from the first load or the first `Tambah Item FINA` pull. If the old snapshot is rebuilt from the already-edited detail row, old and new values become equal and the changed XML node is skipped.

For Item edit, `ITEM ID` must come from `ITEM.GUID`, not from `ITEM.ITEMNO`. The item number belongs in the `ItemNo` field only when the number changes or when inserting a new item.

Single-item lookup and batch item lookup must select the same FINA fields that save needs to diff later. Missing `ITEM.PREFEREDVENDOR`, `ITEM.ITEMTYPE`, or `ITEM.categoryid` means the grid row cannot preserve a complete old snapshot.

Do not use `row.categoryid ?? formCategoryId` when capturing FINA old values. A FINA value of `null` is meaningful: it must become the old value (`0` after numeric normalization) so saving can emit a category update to the selected form category.

**Perbaikan**

- Query FINA item data with `ITEM.GUID` and map it to a stable row key such as `item_guid`.
- For item lookup queries, select `ITEM.PREFEREDVENDOR`, `ITEM.ITEMTYPE`, and `ITEM.categoryid` in addition to item number, description, unit, price, weight, suspended, and GUID.
- Store the first FINA snapshot in the detail row itself, using a key such as `old_data`.
- When creating an edit payload, read old values from `row.old_data` first. Do not rebuild old values from current grid fields.
- When a FINA row explicitly has `categoryid: null`, preserve that old value as `0`; only fall back to the form category if the FINA row does not contain a `categoryid` property at all.
- Build old snapshots from old row fields (`old_categoryid`, `old_preferedvendor`, etc.), not from current row fields.
- Keep compatibility aliases like `old_master` only as fallback if older code already used them.
- Generate the actual FML XML string before posting to `fml2fina`; do not pass the old `json2fina` object shape.
- Include `USERGUID` and `FML_GUID` inside each `ITEM` transaction.
- In the grid/form validation, keep category-specific requirements explicit: agency for `PART`/`PARTS`, supplier for `CONSUMABLE`.

### FML Format

Insert fields use `Value`.

```xml
<ITEM ID="{NEW-GUID}" TransactionType="ACITM" Status="Insert">
  <ItemNo Value="PART-001" />
  <ItemDescription Value="Sample" />
  <UnitPrice Value="1000" />
  <USERGUID Value="{USER-GUID}" />
  <FML_GUID Value="{FML-GUID}" />
</ITEM>
```

Edit fields use `OldValue` and `NewValue`.

```xml
<ITEM ID="{ITEM-GUID}" TransactionType="ACITM" Status="Edit">
  <PreferedVendor OldValue="10" NewValue="20" />
  <CategorId OldValue="0" NewValue="7" />
  <USERGUID Value="{USER-GUID}" />
  <FML_GUID Value="{FML-GUID}" />
</ITEM>
```

### Item fields stored in EXTENDED

Load the extended row GUID and its custom field values through
`ITEM.EXTENDEDID` in both the single-item and batch queries. Keep the
loaded values in the row snapshot for the edit diff. In BERCA Master Item,
Binloc is text mapped to `EXTENDED.CUSTOMFIELD11`, which preserves rack
codes with leading zeroes.

Build a separate `EXTENDED` transaction of type `EXMAS` when an extended
field changes, including edits where only the extended field changes.
Use the existing extended GUID for an edit. When creating the extended row,
link its new GUID from the `ITEM` transaction and count both transactions
in `AUDITXML`. For text fields, emit an explicit empty `NewValue` when
the user clears a saved value. Check that an unchanged value and an omitted
input each leave that field out of the edit XML.

**Pemeriksaan**

- In `lib_qry`, select `ITEM.GUID` as `item_guid` for both single-item lookup and batch item lookup.
- In single-item and batch FINA item queries, include `ITEM.PREFEREDVENDOR`, `ITEM.ITEMTYPE`, and `ITEM.categoryid`; otherwise supplier/category diffs cannot be preserved.
- In the detail-grid columns, include hidden metadata keys needed for save, for example `item_guid`, `from_fina`, `before_edit`, and `old_data`.
- When appending a row from FINA lookup, assign both current display fields and `old_data`.
- When merging loaded Biz-A detail rows with FINA data, assign `old_data` from the FINA values at that moment.
- Use property-existence checks for `categoryid` before fallback, so an explicit FINA `null` is preserved as old value `0`.
- After each successful FINA row response, mark that row as FINA-backed and
  refresh its GUIDs and `old_data` before sending the next row. In a
  sequential batch, a later failure can prevent the final result from
  emitting. Test a manual retry after the first row succeeds and the
  second fails. The first row should use Edit with its saved GUID and omit
  the field diff if the value has stayed the same.
- Build insert FML from current values with `Value`.
- Build edit FML by comparing `old_data` to current values and only emit changed fields with `OldValue` and `NewValue`.
- For category sync in `BERCA/itemForm.js`, the expected field name is `CategorId`.
- Throw a clear error if `from_fina=true` but `item_guid` is missing.
- Throw a clear error if `USERGUID` cannot be loaded.
- Validate `fml2fina` response errors from `res.result?.[0]?.error`, `res.error`, or `res.message` before saving Biz-A records.

### Item No already exists in FINA

The Biz-A item list shows local item mappings. A manually entered Sub Part
Number can be absent from that list while the same `ITEM.ITEMNO` already
exists in the configured FINA database. Check the exact number against both
sources before diagnosing a duplicate response from FINA.

For an existing item the user intends to link, use the form's **Tambah Item
FINA** lookup. That path loads the existing `ITEM.GUID` and old values for the
edit payload and saves the Biz-A mapping. Verify the saved mapping separately
from the FINA item. [BERCA item form](../../../BERCA/itemForm.js)

**Rujukan**

- Example module: `BERCA/itemForm.js`.
- Query helper pattern: `BERCA/lib_qry.js`.
- [BERCA item FML payload and partial failure tests](../../../BERCA/test/itemForm.test.js).
- General form save flow: [Lifecycle, model, dan tampilan form](../forms/rules.md#lifecycle-model-dan-tampilan-form).

## BO Workshop Sales berubah setelah Confirm

Use this reference when a Workshop Sales form, PSO confirmation flow, or allocation-driven detail load shows saved `bo_qty` changing after edit/load, especially when the database value is correct but the form displays a lower BO value.

**Gejala**

- After Confirm to PSO, edit/load shows different quantity values than the database.
- Typical confirmed row:
  - `order_qty`: 100
  - `supply_qty`: 30
  - saved `bo_qty`: 70
  - `do_qty`: 30
- The form displays `bo_qty` as 40 because load normalization recalculates BO from `order_qty - (supply_qty + do_qty)`.
- The issue may appear after applying allocation rows with status `done`, because `do_qty` is intentionally set from done allocation or copied from supply during confirm.

**Penyebab**

Generic detail calculation helpers such as `calculateDetailRow()` are useful while editing draft/open rows, but they are unsafe as the last normalization step for confirmed Workshop Sales rows. Once a row is confirmed, `do_qty` represents delivery quantity and `bo_qty` is already persisted as the remaining back order. Recalculating BO from both supply and DO double-counts the delivered quantity.

Avoid this pattern during confirmed load:

```javascript
const normalizedDetails = details.map((detail, index) => this.f().calculateDetailRow({
    ...detail,
    seq: detail.seq || index + 1,
}));
```

**Perbaikan**

Use a load-specific normalizer that preserves saved `bo_qty` when the master status is confirmed:

```javascript
normalizeLoadedDetailRow: function (detail, index, status) {
    const calculated = this.f().calculateDetailRow({
        ...(detail || {}),
        seq: detail?.seq || index + 1,
    });

    if (this.f().isConfirmedWorkshopSalesStatus(status)
        && detail?.bo_qty !== null
        && detail?.bo_qty !== undefined) {
        return {
            ...calculated,
            bo_qty: this.f().num(detail.bo_qty),
        };
    }

    return calculated;
},
```

Then pass the master status from `loadData`:

```javascript
const normalizedDetails = (details || []).map((detail, index) => {
    return this.f().normalizeLoadedDetailRow(detail, index, master.status);
});
```

Keep draft/open behavior unchanged. Non-confirmed rows can still use calculated BO so stock, supply, and allocation changes remain reactive.

**Pemeriksaan**

- Trace the load flow after raw database rows are mapped, not only allocation helpers.
- Check for every later `calculateDetailRow()` call that can overwrite saved `bo_qty`.
- Preserve database `bo_qty` only for confirmed Workshop Sales rows, not for all statuses.
- Keep allocation status handling separate:
  - `onprogress` allocation may drive `supply_qty`
  - `done` allocation may drive `do_qty`
  - confirmed saved `bo_qty` must remain authoritative when present
- Remove `debugger` statements before finishing.
- Move direct `queryData` helpers from forms into `lib_qry`.
- Move generic non-database helpers such as numeric or HTML escaping helpers into `lib_utils`.
- Delete dead functions only after caller count confirms they are not lifecycle/config callbacks or public helper surface.

**Rujukan**

- `BERCA/workshopSalesForm.js`
- `BERCA/lib_qry.js` for query helpers
- `BERCA/lib_utils.js` for reusable non-query helpers
- `.agents/references/biz-a-normalize-pattern-rules.md`
- [onCalc berulang atau total tertinggal](../detail-grid/troubleshooting.md#oncalc-berulang-atau-total-tertinggal)
