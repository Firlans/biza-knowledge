# Troubleshooting List

## Tombol Action bertumpuk atau terpotong

Use this reference when a Biz-A list has many row action buttons and the user reports that the buttons overlap, collide, clip, or "tumpang tindih".

**Gejala**

- A list column titled `Action` contains several buttons with long captions.
- The user asks to fix button layout, not to change the action grouping or authorization model.
- The list uses `lib_authorization.setActionByCustomPrivilege`, `setAction`, or `setActionUsingKey`.
- Code expects `this.columns.find(col => col.title === 'Action').button` to contain all action buttons.

**Penyebab**

Dense action buttons can exceed the default cell width. A tempting fix is to split buttons into multiple action columns such as `Action`, `Print`, and `Approval Print`, but that changes the list contract.

Biz-A authorization helpers commonly locate only the `Action` or `Otorisasi` column. Splitting buttons into new columns can silently bypass or break privilege filtering, and it changes the UI shape when the user only asked for layout wrapping.

**Perbaikan**

Keep all existing action buttons in the original action column unless the user explicitly asks for separate columns.

For layout-only overlap fixes:

- Add local wrapping style on the existing `Action` column.
- Add button-level style for wrapping and small spacing if the renderer supports per-button style.
- Preserve button `id`, `caption`, `icon`, `color`, and `onClick`.
- Preserve the existing authorization path; do not add custom privilege filtering helpers just because of a visual issue.

Example:

```javascript
{
    title: 'Action',
    data: 'workshop_sales.id',
    style: {
        'white-space': 'normal',
        'min-width': '360px',
    },
    button: [
        {
            id: 'print picklist',
            caption: 'Print Picklist',
            icon: 'print',
            color: 'accent',
            onClick: 'printPicklistClicked',
            style: {
                'white-space': 'normal',
                margin: '2px',
            },
        },
    ],
}
```

**Pemeriksaan**

- Confirm whether the user wants a visual wrap fix or a structural regrouping of actions.
- Search for existing code that reads the `Action` column directly.
- Keep the action buttons in one `Action` column for wrap-only requests.
- Add style locally to the column and buttons; avoid broad CSS or global renderer changes.
- Do not alter navigation handlers, print handlers, approval handlers, or payload logic.
- Do not add custom privilege filtering if the standard helper already filters the single `Action` column.

**Rujukan**

- [Struktur, filter, aksi, dan paginasi](rules.md#struktur-filter-aksi-dan-paginasi)
- `BERCA/workshopSalesList.js` shows the corrected pattern for dense Workshop Sales row actions.

## Visibilitas aksi berbeda per baris

Use this reference when a Biz-A list row action must be enabled, disabled, hidden, or rewritten differently per row, but the list renderer does not support the desired per-row button property.

**Gejala**

- A list `Action` column has one button whose state differs by row status, approval state, branch mapping, or another row value.
- Adding a button config property such as `disabled`, expression strings, or custom metadata has no visible effect in the rendered list.
- The user points to the rendered Angular/Material table DOM, `tbody`, `tr:nth-child(...)`, or an action-cell `span`.
- The existing action button must remain in the `Action` column because authorization helpers still filter by button `id`.

**Penyebab**

Biz-A list button config is not a full per-row renderer API in every runtime. Some button properties may be ignored after `setAction`, privilege filtering, or table rendering. When a per-row state is not supported declaratively, the visible DOM can diverge from the `columns[].button` config.

The rendered table row order normally matches `this.dataSource.dataSubject._value`. That makes a narrow DOM fallback possible: read rendered rows from the table body, use each row index to read the corresponding source row, then update only the target action button in that rendered row.

**Perbaikan**

Keep the action button declaration simple and privilege-compatible. Do not rely on unsupported per-row button properties.

Add small helpers for:

- the table body selector,
- the action-cell selector,
- source rows from `this.dataSource.dataSubject._value`,
- rendered rows from `document.querySelector(...).children`,
- target button lookup inside the action cell,
- applying the DOM state,
- scheduling after `loadData()` renders.

Keep the click handler guard even when the button is disabled in the DOM. DOM state is a UX layer; the handler is the behavior boundary.

Example:

```javascript
getListTableBodySelector: function () {
    return 'body > app-root > app-list > div > table > tbody'
},
getActionCellSelector: function () {
    return 'td.mat-mdc-cell.mdc-data-table__cell.cdk-cell.cdk-column-SO-IDAction.mat-column-SO-IDAction.ng-star-inserted > span'
},
getRenderedRows: function () {
    if (typeof document === 'undefined') {
        return []
    }

    const tbody = document.querySelector(this.f().getListTableBodySelector())
    return Array.from(tbody?.children || [])
},
applyForwardButtonStateByRow: function () {
    const sourceRows = this.dataSource?.dataSubject?._value || []
    const renderedRows = this.f().getRenderedRows()
    const actionCellSelector = this.f().getActionCellSelector()

    renderedRows.forEach((renderedRow, index) => {
        const sourceRow = sourceRows[index]
        const actionContainer = renderedRow.querySelector(actionCellSelector)
        const forwardButton = Array.from(actionContainer?.querySelectorAll('button') || [])
            .find(button => String(button.textContent || '').toLowerCase().includes('forward'))
        const disabled = String(sourceRow?.status || '').toLowerCase() === 'dibuat'

        if (forwardButton) {
            forwardButton.disabled = disabled
            forwardButton.setAttribute('aria-disabled', String(disabled))
        }
    })
}
```

Schedule the DOM update after each data reload path that can render rows:

```javascript
return this.loadData().pipe(
    this.map(data => {
        this.f().scheduleApplyForwardButtonStateByRow()
        return data
    })
)
```

### Stable grid host and row identity

If all actions remain visible despite correct guards, inspect the class on the
rendered grid host. In the Spiritia fixture, adding the mode-specific class to
`field.className` after the host was rendered left the observer without a
matching target. Use a class declared on the original field to locate the host.
Apply visibility after rows render and disconnect the observer when leaving.

Use the row's stable ID to resolve status when rendered positions can differ
from the loaded array. Spiritia's detail-grid exposes the row ID through
`rowStyleFn`. The DOM pass finds the matching record, assigns `hidden` and
`disabled` to the relevant buttons, and uses scoped CSS to honor `hidden`.
An index fallback is appropriate when the grid renders the loaded rows in the
same sequence. Check both the row markup and the callback's authorization.

The local DOM fixture covers the original host class, different rendered row
order, and controls for draft, posted Open, pending, and settled rows. Confirm
the actual markup and styles on the target tenant before claiming runtime
verification. [List](../../../Spiritia/v2/newJournalVoucherList.js) and
[regression](../../../Spiritia/v2/tests/journalVoucherList.test.js).

**Pemeriksaan**

- Keep `columns[].button[]` declarative: `id`, `caption`, `icon`, `color`, and `onClick`.
- Do not add unsupported per-row config properties when the runtime has already shown they are ignored.
- Put selectors in named helpers, not inline inside the action logic.
- Use `typeof document === 'undefined'` guard so non-browser flows do not crash.
- Match rendered row to data row by index only after confirming the list is not grouped, virtualized, or sorted differently from `dataSource.dataSubject._value`.
- Apply DOM state after every `loadData()` path, including first load and post-action reload.
- Keep the action handler guard for the same business rule.
- Avoid broad selectors that affect other lists or other action buttons.

**Rujukan**

- [Struktur, filter, aksi, dan paginasi](rules.md#struktur-filter-aksi-dan-paginasi)
- [Tombol Action bertumpuk atau terpotong](#tombol-action-bertumpuk-atau-terpotong) for layout-only action button issues.
- `Endo Medika/SOList.js` shows row-index DOM state for the `Forward` button when status is `Dibuat`.

## Field inline di samping tabel list

Use this reference when a Biz-A list needs an input or other helper field beside the rendered list table, especially when the user mentions a Formly list, `fields`, `body > app-root > app-list > div > table`, or keeping other siblings in their original position.

**Gejala**

- A user asks to add a field beside a Biz-A list table.
- A field inserted with DOM APIs appears below the table instead of beside it.
- Setting `display: flex` on `body > app-root > app-list > div` moves unrelated siblings.
- The requested container is the rendered table, such as `body > app-root > app-list > div > table`.
- The user asks whether a built-in component from `fields` can be used in the list.

**Penyebab**

Biz-A list table markup is rendered by Angular. A manual DOM node can be placed beside the table, but a Formly field config in `fields` is rendered only by the Biz-A/Formly renderer. A Formly component cannot be created by `document.createElement()` and manually inserted beside a table.

The list body wrapper often contains more than the table. If `display: flex` is applied to the outer body wrapper, every sibling in that wrapper is affected. To keep unrelated siblings stable, create a narrow wrapper around only the table and the adjacent helper input.

**Perbaikan**

Keep the responsibilities separate:

- For exact beside-table placement, use a narrow DOM fallback around the rendered table.
- For a built-in Formly component, add `model` and `fields` at the list root and let the Biz-A list renderer place it.
- Do not assume the Formly `fields` component can be mounted inside the manual table wrapper.

Use a selector helper for the table, not a broad body wrapper:

```javascript
getListTableSelector: function () {
    return 'body > app-root > app-list > div > table'
}
```

Wrap only the table before applying flex:

```javascript
ensureListTableWrapper: function (table) {
    const parentElement = table.parentElement

    if (!parentElement) {
        return null
    }

    if (parentElement.dataset.listTableWrapper === '1') {
        return parentElement
    }

    const wrapper = document.createElement('div')
    wrapper.dataset.listTableWrapper = '1'
    table.insertAdjacentElement('beforebegin', wrapper)
    wrapper.appendChild(table)

    return wrapper
}
```

Then insert the adjacent native input into that wrapper:

```javascript
const wrapper = this.f().ensureListTableWrapper(table)
const input = this.f().createListHelperInput()
table.insertAdjacentElement('beforebegin', input)
wrapper.style.display = 'flex'
wrapper.style.alignItems = 'flex-start'
wrapper.style.gap = '8px'
```

For the built-in Formly component, add root config separately:

```javascript
model: {
    test_component: null,
},
fields: [
    {
        key: 'test_component',
        type: 'input',
        props: {
            label: 'Sample',
            placeholder: 'Sample',
        },
    },
],
```

**Pemeriksaan**

- Read the list file completely before changing DOM behavior.
- Put selectors in named helpers.
- Use `typeof document === 'undefined'` guard for non-browser flows.
- Select the rendered table with `body > app-root > app-list > div > table` when the user targets the table.
- Create an idempotent wrapper around only the table before applying flex.
- Mark the wrapper with a dataset flag so repeated scheduling does not nest wrappers.
- Move an existing helper input into the wrapper if it already exists.
- Do not set `display: flex` on `body > app-root > app-list > div` unless the user explicitly wants all siblings affected.
- If the user asks for a built-in component, add `model` and `fields` at the list root, but keep exact beside-table placement as a separate DOM concern.
- Do not use `structuredClone` on `fields` or other Biz-A config objects.

### Dropdown when list fields do not render

Check the rendered page when the toolbar shows the filter button and the
dropdown is missing. On Endo Medika Item Transfer Request List, the `select`
under the root `fields` did not appear in the reported UI. A test that only
inspects the template configuration cannot verify that the control is visible.

For a list that already uses a filter panel like SI List, reuse
`lib_utility.scheduleCustomForm` and `addCustomForm` with a native `select`
inside a label. Schedule the panel from `beforeLoadData` so it can render
before the table, and reuse the scheduled panel during `onPipe`. Keep the
selected value in list state. On change, reset pagination and apply the
query filter before loading rows. Use the existing panel cleanup on route
leave or list destruction.

The local DOM regression checks that the dropdown appears while the list is
empty, keeps its selection when the table appears, applies the query filter
when changed, and is removed on cleanup. Verify placement in Biz-A when the
target screen is available. [Item Transfer Request List](<../../../Endo Medika/itemTransferRequestList.js>)
and [DOM regression](<../../../Endo Medika/test/itemTransferRequestList.test.js>).

**Rujukan**

- [Struktur, filter, aksi, dan paginasi](rules.md#struktur-filter-aksi-dan-paginasi)
- [Visibilitas aksi berbeda per baris](#visibilitas-aksi-berbeda-per-baris) for rendered list table selector patterns.
- `Endo Medika/DOList.js` shows an inline helper input beside a rendered list table plus a root `fields` input config.
