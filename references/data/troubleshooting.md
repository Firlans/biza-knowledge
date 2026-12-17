# Troubleshooting Query dan Data

## Query relation path atau filter bertingkat gagal

Use this reference when a Biz-A `queryData` call fails with `token unknown`, especially when a form/list collects rows through a long relation path such as BO Maintain collecting BO Sourcing rows by `doc_no` or customer.

**Gejala**

- Error contains `token unknown` while running a `queryData` collect/search.
- `columns[].data` or `filter[].column` contains a deep path across more than 3 related tables.
- A query path tries to walk through BO Sourcing -> BO Sourcing Detail -> Workshop Sales Detail -> Workshop Sales -> SPR -> JOA Sub Job -> JOA.
- A fix introduces a query against a table that is planned but not actually created yet.

**Penyebab**

Biz-A query path strings only support short joins reliably. Deep relation paths can break the SQL builder and surface as `token unknown`.

Another common mistake is replacing the deep join with a query to a table that does not exist yet. This may pass code review visually, but it fails at runtime because the schema is not deployed.

**Perbaikan**

- Keep every `columns[].data` and `filter[].column` path short, preferably at most 3 table hops.
- Split a complex collect into multiple short queries.
- Merge/hydrate the rows in JavaScript after each query returns.
- When a filter uses a related table, select at least one column through that same relation in `columns[].data`. Biz-A builds relation joins from selected columns; adding only a relation path to `filter[].column` can leave the filtered table absent from the generated SQL and cause `Token unknown ... .`. For example, filtering `SYS$UGMEMBER.SYS$USERGROUP_ID.ID.SYS$USERGROUP.GROUP_NAME` requires selecting that path as a column such as `groupName`, alongside `SYS$UGMEMBER.USER_ID`.
- For far-table filters, filter the near foreign key with a subquery instead of putting the entire relation chain in `filter[].column`.
- Only query tables that already exist in the deployed schema.
- When a list starts with a plain table field before a computed SQL subquery, retain that first field in `columns` on every reload. Removing it can make the SQL builder treat `(select ...)` as the base table and produce `Token unknown ... select`. Hide the query-only field by excluding its key from `displayedColumns`; keep `columns` and button indexes intact. Build display keys as `column.data + column.title` rather than deleting the first displayed key blindly.
- If a denormalized field exists on a nearer table, use it. Example: if `workshop_sales.job_number` exists, load `job_number` from `workshop_sales`, not through `spr` or `joa_sub_job`.

### Nested filters in `queryData`

When a Biz-A request returns `Unexpected end of command` and a filter value
contains a multiline subquery with nested conditions, inspect the serialized
request. During Delivery Order edit, the Sales Order picker hit this error on
a nested `IN` subquery even though the subquery ran in a standalone Firebird
fixture. Treat standalone SQL, serialized filters, and the target API as
separate checks.

Reuse a working filter for each independent source. The picker uses its original
outstanding query and loads linked Sales Orders in a second query with a
numeric ID list. Apply the customer filter to both queries and merge by
Sales Order ID. Test the generated request filters, duplicate IDs, closed
linked orders, and orders outside the customer scope. Verify the target API
when it is available. [Delivery Order query](<../../../Endo Medika/lib_qry.js>)

### BO Maintain Pattern

For BO Maintain collect rows:

1. Query `bo_sourcing` and `bo_sourcing_detail` only for base fields.
2. Hydrate `workshop_sales_detail` by `source_ws_detail_id`.
3. Load `doc_no`, `doc_date`, `warehouse_id`, and `job_number` through `workshop_sales_detail.workshop_sales_id.id.workshop_sales`.
4. Hydrate SPR/JOA data only for fields that still require it, such as customer, serial number, and model.
5. Merge rows by stable ids such as `source_ws_detail_id` and `spr_id`.

Short example:

```javascript
const sourceWsDetailIds = baseRows.map((row) => row.source_ws_detail_id);
return this.f().getBoMaintainWorkshopRowsByDetailIds(sourceWsDetailIds).pipe(
    this.switchMap((workshopRows) => {
        const sprIds = workshopRows.map((row) => row.spr_id);
        return this.f().getBoMaintainSprRowsByIds(sprIds).pipe(
            this.map((sprRows) => this.f().mergeBoMaintainCollectRows(baseRows, workshopRows, sprRows))
        );
    })
);
```

**Batas penerapan**

Do not put this kind of full chain in `columns[].data` or `filter[].column`:

```javascript
bo_sourcing.id.bo_sourcing_id.bo_sourcing_detail.source_ws_detail_id.id.workshop_sales_detail.workshop_sales_id.id.workshop_sales.spr_id.id.spr.joa_sub_job_id.id.joa_sub_job.joa_id.id.joa.customer_name
```

Do not query a non-existing planned table to calculate display values:

```javascript
part_purchase_order_detail.source_ws_detail_id
```

If the table does not exist yet, keep the display value defaulted or derive it from existing rows only.

## Konversi tanggal sebelum penyimpanan

**Gejala**

- A blank `type: 'date'` cell in a Biz-A detail-grid displays `Invalid Date`.
- Saving a form fails with `Database 2 muncul error: conversion error from string "2026-09-23 00:00:00:000"`.
- The corresponding database column is Firebird `DATE`, but the form or query supplied a date-time string or JavaScript `Date`.

**Penyebab**

The detail-grid date renderer may format an empty value into the literal `Invalid Date`. That text is a display artifact and must never be treated as a valid date. Biz-A `sendModel` does not guarantee conversion of all date-control and query values to a Firebird-compatible `DATE` value. A string with the time suffix `00:00:00:000` can reach the database unchanged.

**Perbaikan**

1. Initialize empty detail date fields as `null` and validate only rows that will be saved.
2. Before `sendModel`, normalize every value targeting a `DATE` column to `YYYY-MM-DD`. Handle both header dates loaded by `queryData` and detail dates entered in the grid.
3. Reject missing or invalid dates before saving. Do not convert `Invalid Date` into a payload value.
4. If the grid still renders the literal `Invalid Date` for an empty cell, clear only that cell's displayed text or input value. Scope DOM handling to the module's grid and date column; disconnect observers/listeners on destroy. Do not remove the date picker or alter other columns.

### Verification

- Test a blank detail date: the cell appears empty, and a row with receipt qty cannot be saved without a valid date.
- Test payloads containing `2026-09-23 00:00:00:000`, a date control value, and `Invalid Date`: valid values become `2026-09-23`; invalid values are rejected.
- Inspect both header and detail payloads at the `sendModel` boundary. A fix limited to the detail date can leave the header date failing first.

### FINA rejects INVOICEDATE

For a classic form that saves through `json2fina`, inspect the mapped payload
when FINA reports `Invalid value for field 'INVOICEDATE'`. The Endo Medika SI
regression test showed that a value such as `2026-05-27 00:00:00:000` reached
both `INVOICEDATE` and `CHEQUEDATE` unchanged before the fix.

- Normalize calendar dates to `YYYY-MM-DD` in the payload mapper before
  `json2fina`. For a timestamp string representing a calendar date, keep its
  date portion even when it includes a timezone offset. Validate the extracted
  date so an impossible value like `2026-02-30` cannot roll into March.
- Use the same normalized date for every payload field derived from the invoice
  date. In SI, validate Submit Date (`EXCHANGEDATE`) independently and preserve
  its optional behavior.
- Test the exact payload passed to `json2fina` for a Biz-A timestamp and a
  timezone-bearing date. Also check a `Date` object from the picker and verify
  that an empty or invalid required date prevents the request. The SI results
  were verified locally without a transaction on the target FINA database.

**Rujukan**

- `BERCA/poMaintainForm.js` (`normalizeDateForDb`, `patchEmptyInvoiceDates`, `buildPayload`)
- `BERCA/boMaintainForm.js` (existing date-grid display guard)
- [Endo Medika Trunk SIForm](<../../../Endo Medika/Trunk/SIForm.js>) and [save regression tests](<../../../Endo Medika/Trunk/test/SIFormExport.test.js>)
- [Watcher FTP menerima konfigurasi atau data yang salah](../cli/troubleshooting.md#watcher-ftp-menerima-konfigurasi-atau-data-yang-salah) (date-time serialization in CLI scripts)
