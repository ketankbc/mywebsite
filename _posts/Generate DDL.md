---
title: "Generate DDL for XXZEN Objects Using DBMS_METADATA"
description: "Generate and store DDL for XXZEN tables, indexes, packages, and package bodies in a temporary table."
---

## Overview

This script extracts the DDL of all objects prefixed with `XXZEN_` from the current schema using `DBMS_METADATA.GET_DDL`. The generated DDL is combined into a single CLOB and stored in a temporary table for easy retrieval or export.

### Supported Object Types

- TABLE
- INDEX
- PACKAGE
- PACKAGE BODY

---

## Create Temporary Table

```sql
CREATE GLOBAL TEMPORARY TABLE xxzen_temp_ddl
(
    generated_ddl CLOB
)
ON COMMIT PRESERVE ROWS;
```

---

## Generate and Store DDL

```sql
DECLARE
    l_ddl      CLOB;
    l_all_ddl  CLOB;
BEGIN
    DELETE FROM xxzen_temp_ddl;

    DBMS_LOB.CREATETEMPORARY(l_all_ddl, TRUE);

    DBMS_METADATA.SET_TRANSFORM_PARAM(
        DBMS_METADATA.SESSION_TRANSFORM,
        'SQLTERMINATOR',
        TRUE
    );

    DBMS_METADATA.SET_TRANSFORM_PARAM(
        DBMS_METADATA.SESSION_TRANSFORM,
        'PRETTY',
        TRUE
    );

    DBMS_METADATA.SET_TRANSFORM_PARAM(
        DBMS_METADATA.SESSION_TRANSFORM,
        'SEGMENT_ATTRIBUTES',
        FALSE
    );

    FOR rec IN (
        SELECT owner,
               object_name,
               object_type,
               CASE object_type
                   WHEN 'PACKAGE'      THEN 'PACKAGE_SPEC'
                   WHEN 'PACKAGE BODY' THEN 'PACKAGE_BODY'
                   ELSE object_type
               END metadata_type
        FROM all_objects
        WHERE object_name LIKE 'XXZEN\_%' ESCAPE '\'
          AND owner = USER
          AND object_name <> 'XXZEN_TEMP_DDL'
          AND object_type IN (
                'TABLE',
                'INDEX',
                'PACKAGE',
                'PACKAGE BODY'
              )
        ORDER BY CASE object_type
                     WHEN 'TABLE'        THEN 1
                     WHEN 'INDEX'        THEN 2
                     WHEN 'PACKAGE'      THEN 3
                     WHEN 'PACKAGE BODY' THEN 4
                 END,
                 object_name
    )
    LOOP
        l_ddl := DBMS_METADATA.GET_DDL(
                     rec.metadata_type,
                     rec.object_name,
                     rec.owner
                 );

        DBMS_LOB.APPEND(
            l_all_ddl,
            TO_CLOB(
                CHR(10) || CHR(10) ||
                '-- ' || rec.object_type || ': ' ||
                rec.object_name || CHR(10)
            )
        );

        DBMS_LOB.APPEND(l_all_ddl, l_ddl);

        DBMS_LOB.FREETEMPORARY(l_ddl);
    END LOOP;

    INSERT INTO xxzen_temp_ddl (generated_ddl)
    VALUES (l_all_ddl);

    COMMIT;

    DBMS_LOB.FREETEMPORARY(l_all_ddl);
END;
/
```

---

## View Generated DDL

```sql
SELECT generated_ddl
FROM xxzen_temp_ddl;
```

---

## Notes

- Only objects with names starting with `XXZEN_` are included.
- The temporary table `XXZEN_TEMP_DDL` is excluded from the export.
- DDL is formatted using the `PRETTY` transform option.
- SQL terminators (`;`) are included in the generated output.
- Segment storage attributes are excluded to make the generated DDL more portable across environments.
- The aggregated DDL is stored as a single CLOB in the temporary table and remains available for the current session because of `ON COMMIT PRESERVE ROWS`.
