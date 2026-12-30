# Named Entity Recognition (NER) Annotation

## Project overview
An independent text-annotation exercise using 30 records from the Few-NERD dataset. The records were annotated in Labelbox by selecting entity spans and assigning entity types.

## Scope
- 30 text records
- 107 exported entity annotations
- Label set configured in Labelbox: Person, Organization, Location, Building, Art, Event, Product, and Other
- Annotation tool: Labelbox

## Skills demonstrated
- Text entity-span identification
- Named Entity Recognition (NER)
- Entity-type classification
- Working with annotation schemas and Labelbox
- Exporting and organising annotation data in CSV and JSON/NDJSON formats
- Basic review of annotation consistency and label quality

## Files
- `NER_Annotated_Results.csv` — one row per source record, with its entities stored as JSON in a CSV field.
- `NER_Entity_Level_Annotations.csv` — one row per extracted entity, including entity text, type, and offsets.
- `Labelbox_Export_Original.ndjson` — original Labelbox export used to prepare the CSV files.
- `annotation-guidelines.md` — summary of the annotation approach and label set.
- `qa/NER_QA_Report.md` — export checks and limitations.

## Important note
This is an independent portfolio practice exercise, not paid client work or a formal certification. The annotations are presented as completed; known potential labeling issues are documented rather than silently corrected. The exported category `Produce` appears once and is retained as exported, although the configured label set contains `Product`. See the QA report before interpreting the results.
