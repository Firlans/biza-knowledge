# Form And Model Value Sync Problem

Use this reference when a Biz-A form loses recent user input after a dialog,
step change, lookup selection, repeat update, or detail-grid refresh. It also
covers a form that loses saved values while opening an existing record.

## Problem Signal

- A user finishes editing a field or detail-grid, then another action makes the
  value disappear or revert.
- `this.form.value` contains the latest value while `this.model` is stale.
- A handler spreads or clones `this.model` and unintentionally restores old
  values over controls that the user already edited.
- View or Edit opens with blank fields or detail rows even though the initial
  query returned the saved record.

## Root Cause

In an active Biz-A form, Formly controls can hold newer values than
`this.model`. Treating `this.model` alone as the current form state discards
those control values when the model is replaced or cloned.

The spread order is significant. Current form values must override stale model
values, while model-only and disabled-field values must still be preserved.

## Correct Pattern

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

## Initial load of an existing record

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
[PO Client form](<../../Missi Idea/poClientForm.js>)
[Regression tests](<../../Missi Idea/tests/poClientAttachments.test.js>)

## Prefill a lookup when opening a form from a list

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
[Settlement form](../../Spiritia/v2/journalVoucherForm.js)
[Regression tests](../../Spiritia/v2/tests/cashAdvance.test.js)

## Refresh derived fields after an async response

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
[Profile photo refresh](../../Spiritia/v2/lib_employeeDialogs.js)

## Reload a dependent lookup after its filters change

When a classic `lookup` stays empty until another action such as Collect,
replace the entire `field.props.lookupOptions` object with a copy containing
the new `filter`. This triggers the documented native reload. Run the owning
field's `detectChanges` after assigning the options. Use the current driver
values, including any readonly value already resolved from the raw form or
model. Cancel or discard a previous request when the driver values change.

In BERCA BO Maintain, the regression test changes Branch and Agency and
checks the new options for BO Number, Doc No, and Part Number before Collect.
It also checks a delayed result from the previous Agency.
[Form](../../BERCA/boMaintainForm.js) [Tests](../../BERCA/test/boMaintainForm.test.js)

## Repeated lookup values during Collect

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
[Confirm IBTR to IS form](../../BERCA/confirmIbtrToIsForm.js)
[Regression tests](../../BERCA/test/confirmIbtrToIsForm.test.js)

## Implementation Checklist

- Before any active-form model replacement, merge
  `{ ...this.model, ...this.form.value }`.
- Use the merged snapshot for validation, payload mapping, `structuredClone`,
  dialog results, step changes, and repeat/detail updates.
- Keep the spread order: model first, form value second.
- After changing detail rows, also refresh the active grid with `assignData`
  when required by `detail-grid-state-sync-problem.md`.
- Do not use `form.setValue` on repeat fields merely to force synchronization.
- Add a regression test where the form value is newer than the model, trigger
  the secondary action, and verify the latest value survives.

## Related Files And Patterns

- `.agents/references/form-rules.md`
- `.agents/references/detail-grid-state-sync-problem.md`
- `.agents/references/debug-reference.md`
- Example signal: manual Payment Method rows disappearing after selecting TNC
  in `Proton/quotationForm.js`.
