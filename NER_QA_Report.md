# NER Annotation — QA and Export Review

## Export integrity checks
| Check | Result |
|---|---:|
| Source records in original task CSV | 30 |
| Records in Labelbox export | 30 |
| Entity annotations extracted | 107 |
| Records with an export entry | 30 |

The export was parsed and the entity text, category, and character offsets were extracted into an entity-level CSV. The original NDJSON export is included for traceability.

## Exported entity-type distribution

| Type as exported | Count |
|---|---:|
| Art | 9 |
| Building | 6 |
| Event | 5 |
| Location | 25 |
| Organization | 20 |
| Other | 8 |
| Person | 33 |
| Produce | 1 |


## Items to be aware of
- The export contains one category value `Produce`, while the configured project label set uses `Product`. This value has been retained exactly as exported; it has not been silently renamed.
- The annotations were not revised after the final export. Some spans or categories may include borderline cases or errors, including ordinary time expressions, roles, and generic terms that may not qualify as named entities under stricter NER guidelines.
- This package is an export and documentation of the completed practice work, not a claim that every annotation is correct.

## Scope and limitations
This review confirms the exported record and annotation counts and checks that the export can be parsed into usable CSV files. It is not an independent gold-standard evaluation: no separate adjudicated reference file was used to calculate precision, recall, F1, or accuracy. Therefore, no model-performance or annotation-accuracy score is reported.
