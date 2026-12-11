# Biz-A DATE Conversion and Empty Detail Date Problem

## Problem signal

- A blank `type: 'date'` cell in a Biz-A detail-grid displays `Invalid Date`.
- Saving a form fails with `Database 2 muncul error: conversion error from string "2026-09-23 00:00:00:000"`.
- The corresponding database column is Firebird `DATE`, but the form or query supplied a date-time string or JavaScript `Date`.

## Root cause

The detail-grid date renderer may format an empty value into the literal `Invalid Date`. That text is a display artifact and must never be treated as a valid date. Biz-A `sendModel` does not guarantee conversion of all date-control and query values to a Firebird-compatible `DATE` value. A string with the time suffix `00:00:00:000` can reach the database unchanged.

## Corrected approach

1. Initialize empty detail date fields as `null` and validate only rows that will be saved.
2. Before `sendModel`, normalize every value targeting a `DATE` column to `YYYY-MM-DD`. Handle both header dates loaded by `queryData` and detail dates entered in the grid.
3. Reject missing or invalid dates before saving. Do not convert `Invalid Date` into a payload value.
4. If the grid still renders the literal `Invalid Date` for an empty cell, clear only that cell's displayed text or input value. Scope DOM handling to the module's grid and date column; disconnect observers/listeners on destroy. Do not remove the date picker or alter other columns.

## Verification

- Test a blank detail date: the cell appears empty, and a row with receipt qty cannot be saved without a valid date.
- Test payloads containing `2026-09-23 00:00:00:000`, a date control value, and `Invalid Date`: valid values become `2026-09-23`; invalid values are rejected.
- Inspect both header and detail payloads at the `sendModel` boundary. A fix limited to the detail date can leave the header date failing first.

## FINA rejects INVOICEDATE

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

## Related files

- `BERCA/poMaintainForm.js` (`normalizeDateForDb`, `patchEmptyInvoiceDates`, `buildPayload`)
- `BERCA/boMaintainForm.js` (existing date-grid display guard)
- [Endo Medika Trunk SIForm](<../../Endo Medika/Trunk/SIForm.js>) and [save regression tests](<../../Endo Medika/Trunk/test/SIFormExport.test.js>)
- `.agents/references/cli-script-ftp-data-sync-problem.md` (date-time serialization in CLI scripts)
