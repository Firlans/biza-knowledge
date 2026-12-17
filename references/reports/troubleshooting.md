# Troubleshooting Laporan, Cetak, dan Excel

## Penomoran submenu laporan hilang setelah navigasi

Pada Spiritia, nomor statis di `menu.json` menghasilkan celah saat
izin menyembunyikan submenu. Nomori hanya item Report yang dirender dan
hapus prefix lama sebelum memberi nomor baru. Pantau `aria-expanded`,
`aria-controls`, dan perubahan child list menu.

Tempatkan helper di `lib_utility.js` tanpa hook `onInit`. Panggil
`installReportMenuNumbering()` dari `onInit` setiap halaman, termasuk Home.
Impor `main` sebagai library pernah menimpa `onInit` halaman. Guard per
halaman membatasi instalasi berulang. Simpan satu observer pada
`document.body.spiritiaReportMenuObserver` untuk navigasi antarhalaman.

Uji daftar yang difilter berdasarkan izin, buka ulang Report, berpindah
halaman, dan cek bahwa setiap hook halaman dipertahankan. Verifikasi
render overlay di Biz-A target saat mengerjakan perubahan fitur.
[Helper Spiritia](../../../Spiritia/Trunk/lib_utility.js) ·
[Menu](../../../Spiritia/Trunk/menu.json) · [Regresi](../../../Spiritia/Trunk/tests/reportMenuNumbering.test.js)

## Pilihan template dan hasil cetak FINA

Use this reference when a Biz-A form or list prints through FINA report templates with `previewTemplateFina`, especially when the user asks to select and remember a template, restrict template names, control paper size and orientation, skip the Biz-A print preview, or diagnose pixelation.

**Gejala**

- The print button uses generated HTML even though the user asks for `previewTemplateFina`.
- Print always uses the first template from `getTemplates(templatetype)` and the user later asks that the template can be selected.
- A FINA-backed form opens in `view` or `print` mode and needs a `templateid` lookup filtered by `TEMPLATETYPE`.
- Existing checks only assert custom HTML output and miss the selected-template payload sent to `previewTemplateFina`.
- A selected template saves successfully but reopening the print form shows the first/default template.
- A lookup intended for two named templates still shows other FINA templates.
- `printService.print()` creates a Biz-A Print/Close preview before the browser print dialog.
- CSS `@page` does not reliably lock Letter, Half Letter, orientation, or image scaling across browsers/printers.

**Penyebab**

FINA template print has several separate concerns:

- Selecting the template (`TEMPLATE.TEMPLATEID`, filtered by `TEMPLATE.TEMPLATETYPE`).
- Persisting the selection to the correct Biz-A and FINA records.
- Loading the saved `TEMPLATEID` and applying it to the Formly lookup after the default-template query.
- Rendering the selected FINA report through `dataService.previewTemplateFina`.
- Sending the rendered pages to the desired print path.

If the implementation jumps directly to `getTemplates(type)[0]`, the print works but users cannot choose among multiple templates of the same type.

Common secondary causes are:

- The FINA document query does not include `SO.TEMPLATEID` (or the equivalent document field).
- `preparingData` assigns `templates[0]`, but the loaded model never reassigns the lookup control afterward.
- A compound lookup filter is supplied in a string shape that the lookup runtime does not apply consistently.
- Calling `printService.print(html)` intentionally creates the Biz-A preview; it is not a direct browser-print API.

**Perbaikan**

1. Add a `templateid` lookup field on the form when selection is required.
2. Filter the lookup with the exact requested template type, for example `TEMPLATETYPE = 0`.
3. Show the lookup only in the mode where printing happens, usually `model.mode === "view"` or `model.mode === "print"`.
4. Restrict both the lookup and the default-template query when only specific names are valid. Prefer structured filters (`TEMPLATETYPE`, then `NAME in (...)`).
5. Persist the selected template before rendering. If Biz-A and FINA both store the field, save Biz-A, then update FINA through the document's established `json2fina` mapper.
6. Validate `sendModel` with `response.error` / success state and `json2fina` with `response.result?.[0]?.error`. A failed save must stop printing.
7. Include the document `TEMPLATEID` in edit/load queries. After data load, validate the saved ID against the allowed template rows and explicitly set the lookup control. This must happen after any `templates[0]` default assignment.
8. Pass the selected ID as `templateid` to `previewTemplateFina`. The word `preview` here describes FINA report generation; it does not require showing a Biz-A UI preview.
9. For the standard Biz-A preview, convert the binary response to image HTML and call `printService.print`.
10. To skip the Biz-A Print/Close preview and require exact paper geometry, build a jsPDF document from the generated JPEG pages, load its Blob URL in a hidden iframe, and call the iframe's `print()`. Do not also call `doc.autoPrint()` or two print dialogs may be triggered.
11. Keep the flow linear: save Biz-A -> save FINA -> generate report -> build/print PDF, with one final `subscribe()`.

### Template selection on the Sales Invoice save form

When the template lookup is available while creating or editing an invoice, include the current control value as `data.master.templateid` in the normal `TdmARInvoice` save payload. This persists the selection as soon as the user clicks Simpan. Omit the key when the form has no selection to preserve the FINA value.

When opening Print, resolve the stored `ARINV.TEMPLATEID` against the allowed catalog before applying the business default. An invoice with a stored Bill Panjang should open with that choice. An invoice without an available stored choice can default to the exact Bill name even if Bill Pendek appears first in the catalog. Verify that the ID selected after opening is the same ID sent to save and render. [Sales Invoice regression](<../../../Endo Medika/test/SIFormExport.test.js>).

### Pixelated text and lines

- Compare the JPEG page returned by FINA with the final PDF at the same printed size. Record the source pixel dimensions and the width occupied by the image on paper. Effective horizontal DPI is the source pixel width divided by the printed image width in inches. Use the source dimensions even when the app resamples the page.
- JPEG quality, stroke weight, and source resolution are separate controls. Increasing `imageQuality` can reduce compression artifacts. Thickening or interpolating decoded pixels can change the appearance of edges. Fine detail depends on the original render. A PDF containing the JPEG or a derived PNG still contains a raster page.
- Validate any adjustment on an actual FINA template at its intended paper size. A synthetic fixture can verify page decoding, dimensions, and PDF generation. It leaves real print legibility unverified.
- For sharp text and lines at larger print scales, ask the platform team whether the renderer can supply vector PDF or a page rendered at a higher DPI. The [published page-print contract](../../../_agent-guide/reference/LAYER2-FORM-RUNTIME.md#6-printserviceprintpages--pages-a-server-rendered) documents JPEG page input. Confirm the renderer capability and its published interface before changing the app request.

**Pemeriksaan**

- [ ] `useLibrary` includes the library that provides `getTemplates`, usually `lib_qry`.
- [ ] `templateid` lookup uses `table: 'TEMPLATE'`, `key: 'TEMPLATEID'`, `display: 'NAME'`, and `searchKey: ['NAME']`.
- [ ] Lookup filter uses the requested `TEMPLATETYPE`, not a copied value from another document type.
- [ ] When names are restricted, the lookup filter and `getTemplates` query use the same allowed names.
- [ ] The FINA/Biz-A load query selects `TEMPLATEID`, and the load mapper returns `templateid`.
- [ ] A loaded allowed template overrides the first-template default; an invalid legacy ID falls back to the first allowed template.
- [ ] Template persistence runs before `previewTemplateFina` and updates every required data store.
- [ ] Print param includes `dbIndex`, `id`, `table`, `keyfield`, `imageQuality`, `templateid`, and the required `dictionary`.
- [ ] `apiConfig` passed to `previewTemplateFina` uses the FINA db index, for example `{ ...this.config.api, dbIndex: this.config.api.finaDbIndex }`.
- [ ] Error handling stops loading and shows `notificationService.showError(err.message)`.
- [ ] Any after-print update, such as marking a FINA invoice as printed, remains in the `printService.print` callback.
- [ ] If jsPDF is used, load it before printing and set the page format/orientation explicitly.
- [ ] Half Letter landscape uses 139.7 x 215.9 mm with `orientation: 'landscape'`; Letter portrait uses 215.9 x 279.4 mm with `orientation: 'portrait'`.
- [ ] Fit report images with `min(pageWidth/imageWidth, pageHeight/imageHeight)`, preserve aspect ratio, and center them.
- [ ] A hidden PDF iframe revokes its Blob URL and removes itself after printing; no `window.open` tab is created.

### Example

```javascript
{
    className: 'col-3 lu-fina',
    key: 'templateid',
    type: 'lookup',
    props: {
        label: 'Template',
        placeholder: 'Pilih Template',
        lookupOptions: {
            table: 'TEMPLATE',
            key: 'TEMPLATEID',
            display: 'NAME',
            dbIndex: '',
            searchKey: ['NAME'],
            filter: 'TEMPLATETYPE = 0',
        },
    },
    expressions: {
        hide: 'model.mode !== "view"',
    },
}
```

```javascript
const selectedTemplateId = this.form.get('templateid').value
const templateId$ = selectedTemplateId
    ? this.of(selectedTemplateId)
    : this.f().getTemplates(0).pipe(this.map(templates => templates[0]?.id))
```

For direct PDF printing without a Biz-A preview, keep sizing and placement explicit:

```javascript
const scale = Math.min(pageWidth / imageWidth, pageHeight / imageHeight)
const width = imageWidth * scale
const height = imageHeight * scale
const x = (pageWidth - width) / 2
const y = (pageHeight - height) / 2

doc.addImage(imageSource, 'JPEG', x, y, width, height)
```

**Rujukan**

- [Lifecycle, model, dan tampilan form](../forms/rules.md#lifecycle-model-dan-tampilan-form)
- `Endo Medika/DOForm.js` for a selectable FINA template lookup pattern.
- `Endo Medika/SIForm.js` for a Sales Invoice `templatetype = 0` print flow.
- `Endo Medika/SOForm.js` for persisted template selection, exact jsPDF paper sizing, fit-to-paper images, and hidden-iframe browser printing.
- `CAR/reportRekapMuatBarang.js` for the local jsPDF loading and Blob generation pattern.

## Excel meminta recovery saat membuka hasil ekspor

Use this reference for Biz-A `.xlsx` downloads that trigger Microsoft Excel
recovery, especially after adding header colors with SheetJS and ExcelJS.

**Gejala**

- Excel reports `We found a problem with some content` or asks to recover a report.
- The download completes, the ZIP is readable, and automated tests still pass.
- A workbook is built with `this.XLSX`, loaded into ExcelJS for styling, and saved
  again with `workbook.xlsx.writeBuffer()`.
- Worksheet XML contains `<sheetFormatPr customHeight="1"/>` without
  `defaultRowHeight`.

Inspect the actual downloaded file first. Recovery has multiple possible causes;
do not apply this diagnosis to every damaged workbook without checking its XML
or Excel repair log.

**Penyebab**

In the observed SheetJS-to-ExcelJS path, SheetJS omits `sheetFormatPr`. ExcelJS
4.4.0 imports the sheet with empty worksheet properties, losing its constructor
default of 15 for `defaultRowHeight`. Its writer then emits `sheetFormatPr` without
the required `defaultRowHeight` attribute. A readable ZIP and well-formed XML do
not establish a valid Excel workbook.

The earlier tests wrote the file and reopened it with ExcelJS. That reader also
accepts this incomplete metadata, so successful round trips through the same
library did not detect Microsoft Excel rejecting the output.

Standard SheetJS `cell.s` assignments also do not by themselves establish that
custom fills survived export. Check the saved file, rather than just the
in-memory worksheet or an HTML preview.

**Perbaikan**

Normalize missing or invalid default row height after ExcelJS loads the source
and before writing the final file. Apply it to each sheet in the shared report
helper, rather than separately in each report form.

For the CAR text reports, the implemented fallback is 15:

```javascript
workbook.eachSheet(sheet => {
    const defaultRowHeight = sheet.properties.defaultRowHeight
    if (!Number.isFinite(defaultRowHeight) || defaultRowHeight <= 0) {
        sheet.properties.defaultRowHeight = 15
    }
    // Apply the existing report header styles here.
})
```

Preserve existing positive default heights and explicit per-row heights. For a
different template with intentional zero-height behavior, inspect that design
before adopting the CAR fallback. Keep values, cell types, number formats,
column widths, merges, sheet names, and header colors intact.

Keep identifiers such as NPWP/KTP and customer codes as strings throughout the
query-to-export mapping. Numeric conversion can lose leading zeros or precision
in a 16-digit identifier. Null identifiers should stay blank, and print HTML
must escape their contents.

**Pemeriksaan**

1. Read the relevant report form, its shared export helper, and an actual failing
   download. Inspect ZIP integrity, worksheet XML, and repair logs when available.
2. Confirm the malformed metadata before changing the writer. Record the failure
   in a regression check that fails before the fix.
3. Patch the shared helper after import and before final serialization. Do not
   overwrite valid source formatting or hide a failed export as success.
4. Inspect the final ZIP's `xl/worksheets/sheet*.xml`. Whenever `sheetFormatPr`
   exists, verify `defaultRowHeight` is present and appropriate for the report.
   XML parsing alone is insufficient to check required attributes.
5. Compare original and new cell values and types. Include leading-zero codes,
   punctuated NPWP, 16-digit KTP, null/missing identifiers, and formula-like text.
   Verify the new header fill, column widths, and any affected merges/formats.
6. For a reported Microsoft Excel recovery issue, verify normal opening in Excel
   when available. Use a separate instance, disable macros and link updates,
   open read only, close without saving, and quit only the created instance.
   Opening with repair enabled is not proof that the export is fixed. If native
   validation is unavailable, state that limitation explicitly.
7. Keep fixture databases, local test workbooks, native Excel results, and deployed
   Biz-A runtime results distinct. Passing repository checks does not mean the
   helper was uploaded to the application.
8. Upload the corrected helper, reload the report, and download again. Previously
   downloaded files retain their original incomplete metadata.

### Regression Check Example

Check the serialized file in addition to reopening it with ExcelJS:

```javascript
const bytes = await workbook.xlsx.writeBuffer()
const archive = await require('jszip').loadAsync(bytes)
const xml = await archive.file('xl/worksheets/sheet1.xml').async('string')
expect(xml).toMatch(/<sheetFormatPr\b[^>]*\bdefaultRowHeight="15"/)
```

This assertion targets the CAR default. Test explicit custom heights against
their own expected values, and inspect every affected sheet in multi-sheet
workbooks. Do not replace all workbook validation with this single assertion.

### Verified Local Example

In CAR #6309, the old download failed normal read-only opening in Microsoft
Excel. A workbook produced with the corrected helper opened normally, and all
report cell values matched the original. The regression run passed 23 suites /
364 tests. This was local verification, not a deployment or production-runtime
check.

**Rujukan**

- `CAR/lib_report.js`: shared import, header styling, and download helper; start
  here for this export path.
- `CAR/reportCustomerForm.js`: NPWP/KTP string mapping and Excel columns.
- `CAR/test/reportCustomerForm.test.js`: saved XML and workbook-value regression
  checks.
- `CAR/task-6309.md`: implementation and installation record.
- `CAR/lib_html.js`: report header color and escaped print template.
- `pattern-index.md`: Print Pattern and Loading & Error Handling Pattern.
- [ExcelJS worksheet properties](https://github.com/exceljs/exceljs#worksheet-properties).

## Dropdown pada template impor Excel

Use this reference when a Biz-A Excel import template needs dropdowns backed
by allowed values or a master-data lookup.

### Implementation

- In the form handler, load the current master values before generating the
  template. Reuse the same allowed labels as the import parser so a dropdown
  choice remains valid when the file is uploaded.
- With the existing ExcelJS loader, create the input worksheet and a hidden
  options worksheet. Put each option in a separate cell and give each source
  range a workbook-level name. Set an Excel list validation on the matching
  input range below the header, referring to that name. Cell-backed options
  can contain commas.
- Build input columns for codes with text formatting where leading zeros are
  significant. Keep the input worksheet first for import paths that fall back
  to the first worksheet.
- Keep validation in the importer so files edited by other tools and older
  templates are checked on upload.

### Verification

Inspect the serialized workbook. Check the validation type, formula names,
range limits, and hidden options worksheet in the XLSX XML. Open the workbook
normally in Microsoft Excel and verify the dropdown at the beginning and end
of each configured range. Fill and save a copy, then run it through the actual
import parser and verify that a code such as `001` survives.

The Spiritia COA template was verified locally using that sequence. Its form
loads currency names from FINA at download time. The workbook uses the same
account-type labels as the parser and keeps the generated source values on a
hidden sheet.
[Template generator](../../../Spiritia/Trunk/lib_utility.js)
[Import form](../../../Spiritia/Trunk/importMasterForm.js)
[Import parser](../../../Spiritia/Trunk/lib_dataProcessing.js)

If Microsoft Excel asks to repair the downloaded file, inspect the workbook
metadata using the [OOXML recovery reference](troubleshooting.md#excel-meminta-recovery-saat-membuka-hasil-ekspor).
