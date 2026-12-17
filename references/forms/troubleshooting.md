# Troubleshooting Form

## Nilai terbaru hilang atau model form tidak sinkron

Use this reference when a Biz-A form loses recent user input after a dialog,
step change, lookup selection, repeat update, or detail-grid refresh. It also
covers a form that loses saved values while opening an existing record.

**Gejala**

- A user finishes editing a field or detail-grid, then another action makes the
  value disappear or revert.
- `this.form.value` contains the latest value while `this.model` is stale.
- A handler spreads or clones `this.model` and unintentionally restores old
  values over controls that the user already edited.
- View or Edit opens with blank fields or detail rows even though the initial
  query returned the saved record.

**Penyebab**

In an active Biz-A form, Formly controls can hold newer values than
`this.model`. Treating `this.model` alone as the current form state discards
those control values when the model is replaced or cloned.

The spread order is significant. Current form values must override stale model
values, while model-only and disabled-field values must still be preserved.

**Perbaikan**

Before validating, mapping, cloning, or replacing active form state, build one
synchronized snapshot in this order:

```javascript
const currentModel = {
    ...this.model,
    ...this.form.value,
};
```

Apply the intended change to that snapshot:

```javascript
this.model = structuredClone({
    ...currentModel,
    tnc_points: nextTncPoints,
});
```

Do not reverse the spread order:

```javascript
// Wrong: stale model values overwrite current form values.
const currentModel = {
    ...this.form.value,
    ...this.model,
};
```

`this.form.value` may omit disabled controls, so always spread `this.model`
first. This retains model-only values and lets active form controls override
only the keys they currently own.

### Initial load of an existing record

While controls still hold their initial values, build the model from the query
result and include derived rows such as the attachment list in the same
assignment. A refresh helper that snapshots `this.form.value` at this point can
copy `null` or `[]` over saved header fields and detail rows. Apply the loaded
lookup values and use `assignData` on the detail-grid before installing listeners
that react to these fields. Use the active-form snapshot once the controls hold
the current edits.

In the Missi Idea PO Client regression tests, both View and Edit start with
empty control values while the mocked query returns saved data. The tests check
the loaded header, selected lookup IDs, grid rows, and attachment list.
[PO Client form](<../../../Missi Idea/poClientForm.js>)
[Regression tests](<../../../Missi Idea/tests/poClientAttachments.test.js>)

### Prefill a lookup when opening a form from a list

When a list action supplies a selected record ID, use that ID as the initial
lookup value in the destination model. Apply it after merging the initial
form values, since the control may still contain `null`. Verify the reference
and populate the dependent fields during initial preparation. Keep the direct
menu route available for manual selection when it supplies no ID.

For a lookup with a separate display column, keep the ID in the control.
The verified voucher number can supply `lookupOptions.defaultDisplay` while
the native lookup resolves its label. Clear that fallback when the selection
changes. The Spiritia regression starts with a null control and a delayed
reference response, then checks the initial ID and the loaded reference fields.
The visible label still requires a tenant UI check.
[Settlement form](../../../Spiritia/v2/journalVoucherForm.js)
[Regression tests](../../../Spiritia/v2/tests/cashAdvance.test.js)

### Refresh derived fields after an async response

If a loading message stays visible after a read has populated the model, check
when Formly evaluates the expressions for the affected fields. The Biz-A build
observed in Spiritia uses `checkExpressionOn: "modelChange"`. Changes emitted by
form controls trigger evaluation. Direct model mutations from a separate API
callback can leave `hide` and `props.url` expressions showing their old values.

Update the existing model properties, then call `field.options.detectChanges(field)`
on the populated Formly field or group that owns those expressions. Handle both
the success and failure displays. This preserves the active controls and their
unsaved values. A response that arrives before Formly builds the fields supplies
their initial model state.

Test a delayed response after the loading state has rendered. Verify the image
or error appears before any click, keystroke, or control change. A fixture that
automatically renders every model assignment can hide this regression.
[Profile photo refresh](../../../Spiritia/v2/lib_employeeDialogs.js)

### Reload a dependent lookup after its filters change

When a classic `lookup` stays empty until another action such as Collect,
replace the entire `field.props.lookupOptions` object with a copy containing
the new `filter`. This triggers the documented native reload. Run the owning
field's `detectChanges` after assigning the options. Use the current driver
values, including any readonly value already resolved from the raw form or
model. Cancel or discard a previous request when the driver values change.

In BERCA BO Maintain, the regression test changes Branch and Agency and
checks the new options for BO Number, Doc No, and Part Number before Collect.
It also checks a delayed result from the previous Agency.
[Form](../../../BERCA/boMaintainForm.js) [Tests](../../../BERCA/test/boMaintainForm.test.js)

### Repeated lookup values during Collect

If a Collect query returns rows but the dependent lookup or grid is empty,
check whether a filter listener cleared the selection while the query was
running. In Confirm IBTR to IS, the listener cleared IBTR No when Order Branch
or Agency emitted its current ID again. The response then failed the Collect
selection check and never reached Detail Entry.

Compare each emitted ID with the last selection handled by the listener. The
bound model may already contain the newly emitted ID when the listener runs.
Normalize equivalent string and number IDs before comparing them. Keep the
stored selection in sync when a programmatic patch changes a watched field
without emitting an event. Clear the dependent lookup and invalidate the pending
Collect when the selection changes.

In a local regression test, delay the Collect response and emit the current IDs
again. Verify that the selected record and grid rows survive. Then change an ID
during a pending request and verify that the dependent options reload and the
old rows stay cleared. The fixture simulates the control events.
[Confirm IBTR to IS form](../../../BERCA/confirmIbtrToIsForm.js)
[Regression tests](../../../BERCA/test/confirmIbtrToIsForm.test.js)

**Pemeriksaan**

- Before any active-form model replacement, merge
  `{ ...this.model, ...this.form.value }`.
- Use the merged snapshot for validation, payload mapping, `structuredClone`,
  dialog results, step changes, and repeat/detail updates.
- Keep the spread order: model first, form value second.
- After changing detail rows, also refresh the active grid with `assignData`
  when required by [Baris lama masih terlihat setelah dihapus](../detail-grid/troubleshooting.md#baris-lama-masih-terlihat-setelah-dihapus).
- Do not use `form.setValue` on repeat fields merely to force synchronization.
- Add a regression test where the form value is newer than the model, trigger
  the secondary action, and verify the latest value survives.

**Rujukan**

- [Lifecycle, model, dan tampilan form](rules.md#lifecycle-model-dan-tampilan-form)
- [Baris lama masih terlihat setelah dihapus](../detail-grid/troubleshooting.md#baris-lama-masih-terlihat-setelah-dihapus)
- `.agents/references/debug-reference.md`
- Example signal: manual Payment Method rows disappearing after selecting TNC
  in `Proton/quotationForm.js`.

## Dialog daftar riwayat dan pemilihan baris

Use this reference when a Biz-A form needs to show previously created records, selectable rows, or historical data from the same workflow.

**Gejala**

- User asks for a table/list in a form, then clarifies it should be opened from a button or dialog.
- A list grid is added directly to the main `fields`, making the form crowded or loading data too early.
- User has already adjusted the grid columns, lookup type, or labels; future changes must start from the current file state and preserve those edits.

**Penyebab**

Record history and selection lists are navigation aids, not primary form detail data. Putting them as permanent form `detail-grid` fields can:

- mix selection UI with editable/detail payload UI,
- trigger unnecessary data loading during `onInit`,
- complicate `setDbIndex` because dialog-only lookup configs are not always present in `this.fields`,
- make it harder to close the selector before loading a selected record.

**Perbaikan**

Use a button on the form toolbar and open a dialog containing the list grid.

Recommended flow:

1. Add a form button such as `View BO Sourcing List`.
2. Build dialog fields in a named helper such as `buildBoSourcingListDialogFields`.
3. Load rows lazily in the button handler, not during `onInit`.
4. Open the dialog with `this.f().openDialog(title, model, fields, afterOpenedOperator)`.
5. Store a dialog ref from the opened config when a row action needs to close the dialog.
6. In the row `View` button, close the dialog and call the existing load function for the selected id.

**Pemeriksaan**

- Keep the actual form detail grid in `fields`; move the history/list grid into a dialog field builder.
- Keep dialog list state in `model` only if row action handlers need access to selected rows.
- Set lookup `dbIndex` for dialog-only columns inside the dialog field builder, using `this.config?.api?.finaDbIndex || ''`.
- Do not scan `this.fields` for dialog-only columns in `setDbIndex`; those fields do not live in the main form field tree.
- Do not use `structuredClone` for dialog fields or grid column configs because button handlers and callbacks are functions.
- Avoid nested calls when practical: assign `model` and `fields` to variables before calling `openDialog`.
- Preserve user edits to grid columns, such as `lookup_combo`, captions, and lookup display rules.

**Rujukan**

- [Lifecycle, model, dan tampilan form](rules.md#lifecycle-model-dan-tampilan-form)

### Dialog remains narrow after a layout helper was added

For a wide table dialog, set `width` and `maxWidth` on the actual config passed
to `dialog.open`, before opening it. See `BERCA/poMaintainForm.js`,
`itemHistoryClicked`, for the Item History fix: a local `MatDialogConfig`
with both properties set to `95vw` replaces the half-viewport helper.

Check library loading at each form/list entry point. A helper declared only in
another library's `useLibrary` is not proof that it is available in the target
entry point. In APL task 6347, `listPR` and `PPPform` did not directly declare
`lib_ui`, while the first fix relied on `applyPurchaseDialogLayout` to set both
dialog size and grid styles. The corrected entry points declare `lib_ui`, the
builders set the dialog dimensions directly, and the grid helper is called via
`this.f()`.

Regression coverage must load libraries from the entry point's own declaration
and inspect the config received by `dialog.open`. A fixture that manually
injects the layout helper cannot detect a missing runtime dependency. Keep
fixture/browser geometry results separate from target runtime verification.

## Lookup baris detail dan akses reopen approval

Use this reference when a Biz-A form changes a single-value field into one-to-many child rows, displays related child records as a selectable field, or adds an approval/reopen workflow controlled by custom privileges.

**Gejala**

- A field currently stores one value, but the expected behavior allows multiple values.
- A header-level field such as `mob_demob_id` or amount is requested to repeat according to existing detail rows such as `QUOTATIONDET`.
- A label such as `spr_number` shows one related record or a comma-joined string, but the user needs to choose from all related records.
- A button opens a record list dialog only to choose or view one existing child record.
- Reopen, approve, or reject behavior is requested per user capability, and the user says not to use group names.
- Firebird insert fails with validation error on a new child table primary key, often because an id/generator was not assigned before `sendModel`.

**Penyebab**

Single-value form fields often hide a real one-to-many relationship. Keeping the old scalar value as the source of truth creates several problems:

- multi-select data cannot be saved without a child table payload,
- repeating values may already belong to an existing detail table, so creating a new child table can split the source of truth incorrectly,
- related records cannot be selected reliably when only one display label is available,
- comma-joined display text cannot identify which child record id should be opened,
- approval logic tied to group names breaks when authorization changes to custom privileges,
- child table inserts fail when ids are not generated before sending rows to Firebird.

**Perbaikan**

Use the child rows as the source of truth and keep scalar fields only as the currently selected UI value.

Before creating a new child table, identify the row that owns the repeated value:

- if the repeated value is independent of existing detail rows, create or use a dedicated child table,
- if the repeated value is tied to each existing detail row, add columns to that detail table instead,
- keep the old header scalar columns only as compatibility/summary fields when legacy forms, lists, prints, or reports still read them.

For multi-value categories:

- create or use a child table with one row per selected value,
- load child rows with a dedicated query helper,
- map child rows into an array field for the form control,
- build child payload rows during save,
- assign missing child row ids with the correct `<TABLE>_GEN` generator before `sendModel`,
- delete or replace loaded child rows in a controlled save step before inserting the new payload.

For values tied to existing detail rows, such as quotation mob/demob per equipment type:

- add the lookup and amount fields to the existing repeat/detail row,
- alter the existing detail table, for example add `MOB_DEMOB_ID` and amount columns to `QUOTATIONDET`,
- map load queries from the existing detail table path, not from a new child table,
- include the new fields in the existing detail payload builder such as `jsonQuotationDet`,
- compute any legacy header total from the detail rows before saving,
- backfill detail rows from the legacy header column in the migration when old data exists.

For selectable related records such as SPR:

- keep all related rows in a list field such as `spr_list`,
- make the visible value field such as `spr_number` a `select`,
- build options from `spr_list` using `{ label, value }`,
- store the selected reference number in `spr_number`,
- when opening the related form, resolve the selected reference number back to the row id from `spr_list`,
- if the list is not loaded yet, load it lazily from the button handler, set the first valid option as default, then open that row.

For reopen approval:

- load custom privileges once during form initialization and cache them on the form object,
- use `skip approval reopen` to decide whether reopen is direct or moves to `WAITING APPROVAL REOPEN JOB`,
- use `approve reopen` and `reject reopen` only for approve/reject button visibility and handlers,
- do not branch on user group names,
- treat `WAITING APPROVAL REOPEN JOB` as closed for feature behavior until approved.

**Pemeriksaan**

- Add child-row ids to loaded state, for example `loaded_category_ids`.
- Decide whether the repeated value belongs to a new child table or an existing detail row before writing DDL.
- Keep helper names explicit: `build...Options`, `find...By...`, `apply...RowsTo...`, `build...Payloads`, `assign...Ids`.
- Do not join multiple related values into one display string if the UI needs to open a specific related record.
- Do not create a new table merely because a scalar field becomes repeatable if the repeated value is actually part of an existing detail record.
- Do not render primary keys as editable fields. Keep ids in model/payload data only.
- Do not use nested function calls in action handlers; assign intermediate rows, options, selected row, and payloads to variables.
- Keep save flow linear with RxJS operators and a single final `subscribe()`.
- Validate `sendModel` responses before continuing.
- Keep authorization checks privilege-based when custom privileges are the business rule.

**Rujukan**

- [Lifecycle, model, dan tampilan form](rules.md#lifecycle-model-dan-tampilan-form)
- [Standar skema Biz-A](../database/rules.md#standar-skema-biz-a)
- [Dialog daftar riwayat dan pemilihan baris](#dialog-daftar-riwayat-dan-pemilihan-baris)
- Biz-A Section 13 approval workflow pattern
- Biz-A Section 14 save / CRUD pattern

## Perubahan field dinamis pada repeat Formly

Use this reference when a Biz-A form dynamically adds, removes, hides, or rebuilds fields inside a Formly `repeat`, especially from a `selection-list`, `valueChanges` listener, or custom-column style feature.

**Gejala**

- A `selection-list` controls which fields should appear in each row of a `repeat`.
- Static repeat fields are moved to a dynamic child `fieldGroup`.
- A listener such as `visible_column.valueChanges` keeps firing repeatedly after the field config is changed.
- Optional repeat columns must be saved to a child/custom table instead of fixed query columns.
- A rendered repeat row shows stale fields, duplicated fields, or missing newly selected fields.

**Penyebab**

Formly repeat fields keep both a source field config and rendered per-row field configs. Mutating a row control value, replacing the wrong config object, or rebuilding the dynamic `fieldGroup` on every emitted value can cause Formly to rerender and emit the same watched value again.

The loop usually appears when a listener does this:

```javascript
this.form.get('visible_column').valueChanges.subscribe((value) => {
    this.f().syncUnitCustomColumns(value);
});
```

and `syncUnitCustomColumns` always rebuilds the repeat `fieldGroup`, even when the normalized selected columns are unchanged.

**Perbaikan**

Treat repeat field manipulation as configuration work, not row value work:

- Put a stable placeholder group inside the repeat, for example `unit-custom-column-group`.
- Locate the repeat field and placeholder group from `this.fields`, then update only that group's `fieldGroup`.
- Copy config objects shallowly so callbacks/functions are preserved; do not use `structuredClone` on field configs.
- Normalize the controlling selection into canonical keys before rebuilding dynamic fields.
- Add a re-entrant guard plus a selection snapshot so the same selection does not rebuild fields again.
- After changing the source group, apply equivalent field configs to already rendered repeat rows if the runtime keeps row-level rendered configs.
- Store optional values in model rows and map them explicitly to child/custom-table payloads during save.

Short pattern:

```javascript
syncUnitCustomColumns: function (value) {
    const selectedColumns = this.f().normalizeUnitCustomColumnSelection(value);
    const snapshot = this.f().buildUnitCustomColumnSelectionSnapshot(selectedColumns);

    if (this.unitCustomColumnSyncing || this.unitCustomColumnSelectionSnapshot === snapshot) {
        return selectedColumns;
    }

    this.unitCustomColumnSyncing = true;
    try {
        this.f().applyUnitCustomColumnFields(selectedColumns);
        this.unitCustomColumnSelectionSnapshot = snapshot;
    } finally {
        this.unitCustomColumnSyncing = false;
    }

    return selectedColumns;
}
```

**Pemeriksaan**

- Keep the controlling field outside the repeat when it controls which repeat row fields are visible.
- Define allowed dynamic columns in one helper such as `get...CustomColumnDefinitions()`.
- Normalize selection values from strings, arrays, `{ value }`, or `{ key }` objects before comparison.
- Use an explicit placeholder group inside the repeat and replace that group's `fieldGroup`.
- Do not call `setValue()` on the repeat control to refresh dynamic fields; update `this.model.repeat_key` for data and field config for UI.
- Do not rebuild dynamic field config if the normalized selection snapshot has not changed.
- Remove temporary `debugger` and `console.log` before finishing.
- Save dynamic values through explicit custom/child payload builders and delete-reinsert or update rows according to the owning table's expected behavior.

**Rujukan**

- [Lifecycle, model, dan tampilan form](rules.md#lifecycle-model-dan-tampilan-form)
- `.agents/references/error-reference.md` for repeat data assignment pitfalls
- `.agents/references/patterns.md` Section 15: Listener Pattern
