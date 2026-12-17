# Troubleshooting Migrasi Database

## Migrasi lookup dari kode ke ID

Use this reference when a master lookup table changes from using a business code as `ID` to using an internal integer `ID`, with the old code moved to a separate column such as `CODE`.

**Gejala**

- A migration changes a lookup/master table from `ID VARCHAR` to `ID INTEGER`, and adds `CODE VARCHAR`.
- Existing child tables keep columns such as `BRANCH_ID`, but those columns now store integer IDs instead of old codes like `BA`, `BE`, or `JKT`.
- Forms still display, generate numbers, or print using `branch_id`, causing document numbers to contain `10` instead of `BA`.
- `queryData` paths still use `branch_id.id.branch.id` as the branch code.
- Lookup config still searches by `id` even though users know the business code.
- Firebird validation errors appear during migration after `RDB$RELATION_FIELDS` was updated too broadly, for example an optional column suddenly behaves as `NOT NULL`.

**Penyebab**

The old schema used one field for two meanings:

- `ID` was the database key and also the business code shown to users.
- Child FK columns such as `BRANCH_ID` stored that same business code.

After the migration, those meanings are split:

- `ID` is an internal integer primary key and FK target.
- `CODE` is the old business code for display, search, print, and document numbering.
- Optional compatibility/display fields such as `BRC` may still exist, but should not replace `CODE` as the primary business-code source.

If code is only adjusted at the database layer, Biz-A forms keep mixing FK values with business codes.

**Perbaikan**

Treat the change as two separate contracts.

Database contract:

```sql
BRANCH.ID   INTEGER NOT NULL PRIMARY KEY
BRANCH.CODE VARCHAR(20) NOT NULL UNIQUE
CHILD.BRANCH_ID INTEGER REFERENCES BRANCH(ID)
```

Program contract:

```javascript
// Stored FK / navigation / delete / relation paths
branch_id: row.branch_id       // integer

// User-facing code / document number / print display
branch_brc: row.branch_code || row.branch_brc
```

Lookup config should keep `key: 'id'`, but display/search by business code:

```javascript
lookupOptions: {
    table: 'branch',
    key: 'id',
    display: `(code || ' - ' || name)`,
    searchDisplay: `(code || ' - ' || name)`,
    searchKey: ['code', 'brc', 'name'],
}
```

`queryData` paths should distinguish FK and code:

```javascript
{ data: 'spr.branch_id', key: 'branch_id' }
{ data: 'spr.branch_id.id.branch.code', key: 'branch_brc' }
{ data: 'spr.branch_id.id.branch.name', key: 'branch_name' }
```

### Migration Checklist

- Drop FK constraints and triggers that depend on the old business-code `ID`.
- Create a mapping table from old code to new integer ID before dropping the old `ID`.
- Add `CODE`, copy old `ID` into it, then replace `ID` with the integer column.
- Convert every child `BRANCH_ID` from old code to new integer through the mapping table.
- Recreate FK constraints against `BRANCH(ID)`.
- Add `UNIQUE (CODE)` and make only truly required fields `NOT NULL`.
- If using `RDB$RELATION_FIELDS` to force `NOT NULL`, always include both `RDB$RELATION_NAME` and `RDB$FIELD_NAME` in the same statement.

Do not run this without `WHERE`:

```sql
UPDATE RDB$RELATION_FIELDS
SET RDB$NULL_FLAG = 1;
```

Use a scoped update:

```sql
UPDATE RDB$RELATION_FIELDS
SET RDB$NULL_FLAG = 1
WHERE RDB$RELATION_NAME = 'BRANCH'
  AND RDB$FIELD_NAME = 'CODE';
```

If an unscoped metadata update already ran, repair optional fields before updating table rows:

```sql
UPDATE RDB$RELATION_FIELDS
SET RDB$NULL_FLAG = NULL
WHERE RDB$RELATION_NAME = 'BRANCH'
  AND RDB$FIELD_NAME NOT IN ('ID', 'CODE');
```

### Biz-A Implementation Checklist

- Add `code` to master form model, load query, and save payload.
- Do not render internal PK `id` as an editable form field.
- Keep list action columns on `table.id`, but display code columns from `table.code`.
- Change lookup `searchDisplay` and `searchKey` from `id/name` to `code/brc/name`.
- Change relation paths used as display codes from `...branch.id` or `...branch.brc` to `...branch.code`.
- Keep `branch_id` numeric in payloads and filters when the input is numeric; avoid quoting numeric FK values.
- For document numbers, print headers, and display labels, use `branch_brc` loaded from `branch.code`, not `branch_id`.
- Update any code paths that assumed `branch_id` was a string code.

### Verify a partially applied migration before adding new foreign keys

Inspect `BRANCH.ID` in `RDB$RELATION_FIELDS` and `RDB$FIELDS`, then verify the
primary key and its columns in `RDB$RELATION_CONSTRAINTS` and
`RDB$INDEX_SEGMENTS`. Check populated IDs, coverage of legacy `CODE` values in
the saved mapping, and unmapped child references. In the BERCA case the
integer column already existed, while the ID backfill and primary key were
still missing. The saved mapping covered the original branch codes and child
references, so the diagnostic continuation reused the assigned IDs.

For a downstream feature that requires integer branch keys, validate the
integer type, primary key, and feature prerequisites before issuing table DDL.
If a minimal `CREATE TABLE` also fails or Firebird reports a required NULL
value in a system metadata field, diagnose the database separately on a copy.
A restore with validity checks disabled can support diagnosis. Require a
normal restore and integrity validation before treating a recovered file as
ready for deployment. [Interbranch Sales migration](<../../../BERCA/sql/07 DECEMBER 2026 tasks 5514 6970 interbranch sales.sql>)

**Batas penerapan**

- Do not use `branch_id` as a fallback for document code after the migration; it is now an integer.
- Do not change lookup `key` from `id` to `code` unless the stored FK column also changes to code.
- Do not leave `branch_id.id.branch.id` paths for display code.
- Do not blindly replace every `brc` with `code`; local fields may still be named `branch_brc`, but their source should be `branch.code`.
- Do not quote numeric FK filters as string literals.

**Rujukan**

- [Ganti nama kolom dengan dependensi](rules.md#ganti-nama-kolom-dengan-dependensi)
- [Standar skema Biz-A](rules.md#standar-skema-biz-a)
- [Penanganan primary key dan diagnosis](../forms/rules.md#penanganan-primary-key-dan-diagnosis)
- `BERCA/sql/18 JUNI 2026 migrate branch id to integer code.sql`
- `BERCA/branchForm.js`
- `BERCA/branchList.js`
- `BERCA/lib_qry.js`

## Ganti nama generator Firebird yang direferensikan

Use this reference when changing Biz-A generator/sequence names, especially from non-standard names like `GEN_<TABLE>_ID` or `<TABLE>_ID_GEN` to `<TABLE>_GEN`.

**Gejala**

- Firebird returns:

```text
SQL Message : -607
This operation is not defined for system tables.
unsuccessful metadata update
cannot delete
GENERATOR <OLD_GENERATOR>
there are 1 dependencies
```

- A rename script creates the new generator and updates a trigger, but `DROP GENERATOR <OLD_GENERATOR>` still fails.
- The table still inserts with the old generator or both old and new triggers exist.

**Penyebab**

Firebird does not rename generators directly. Migration usually creates a new generator, copies the current value, updates dependent triggers, then drops the old generator.

The drop fails when an existing database object still references the old generator. The most common mistake is using a guessed trigger name in `CREATE OR ALTER TRIGGER`. If the real trigger has a different name, Firebird creates or alters the wrong trigger and keeps the original trigger dependency on the old generator.

**Perbaikan**

Always inspect dependencies before dropping the old generator.

```sql
SELECT
    TRIM(RDB$DEPENDENT_NAME) AS DEPENDENT_NAME,
    RDB$DEPENDENT_TYPE
FROM RDB$DEPENDENCIES
WHERE TRIM(RDB$DEPENDED_ON_NAME) = '<OLD_GENERATOR>';
```

Use the returned `DEPENDENT_NAME` as the trigger name in the migration script. Do not assume names like `TRG_<TABLE>_BI` or `<TABLE>_BI`.

### Migration Template

```sql
SET TERM ^ ;

CREATE GENERATOR <TABLE>_GEN ^

EXECUTE BLOCK AS
DECLARE OLD_VAL BIGINT;
BEGIN
    OLD_VAL = GEN_ID(<OLD_GENERATOR>, 0);
    OLD_VAL = GEN_ID(<TABLE>_GEN, :OLD_VAL);
END ^

CREATE OR ALTER TRIGGER <DEPENDENT_TRIGGER_NAME> FOR <TABLE>
ACTIVE BEFORE INSERT POSITION 0
AS
BEGIN
    IF (NEW.ID IS NULL) THEN
        NEW.ID = GEN_ID(<TABLE>_GEN, 1);
END ^

DROP GENERATOR <OLD_GENERATOR> ^

SET TERM ; ^
```

If the existing trigger has other defaults or business logic, copy the full trigger body and only replace the generator expression. Do not reduce the trigger to ID assignment only.

**Pemeriksaan**

- Query `RDB$DEPENDENCIES` for the old generator before writing the final `DROP GENERATOR`.
- Use the exact dependent trigger name from the database.
- Preserve the old generator value with `GEN_ID(<OLD>, 0)` before changing inserts.
- Preserve all existing trigger behavior, including timestamps, status defaults, quantity defaults, and update-side logic.
- Run the dependency query again after altering the trigger; it should return no rows for the old generator.
- Only then run `DROP GENERATOR <OLD_GENERATOR>`.
- Update Biz-A JavaScript `dataService.genId(...)` calls to the new `<TABLE>_GEN` name if the app prefetches IDs.

**Rujukan**

- [Ganti nama kolom dengan dependensi](rules.md#ganti-nama-kolom-dengan-dependensi)
- `.agents/references/error-reference.md`
