# NER Annotation Guidelines (Project Summary)

## Task
Identify named entities in each text record, select the relevant text span, and assign one entity type using the Labelbox classification.

## Configured entity types
- `Person` — names of people.
- `Organization` — companies, institutions, agencies, and other organised groups.
- `Location` — geographic places such as cities, regions, and countries.
- `Building` — named buildings or constructed structures.
- `Art` — named creative works such as books, films, or other artistic works.
- `Event` — named events or occurrences treated as entities.
- `Product` — named products or product-like items.
- `Other` — entities that do not fit the other configured categories.

## Annotation approach
1. Read the full text record.
2. Select the entity text span in Labelbox.
3. Assign the entity type from the classification list.
4. Repeat for other entities in the record.
5. Export the completed labels and retain the source record ID for traceability.

## Review considerations
- Check that the selected span captures the intended entity and avoids unrelated surrounding text.
- Apply entity types consistently with the project label definitions.
- Distinguish proper named entities from ordinary dates, descriptions, roles, and general phrases.
- Where a boundary or category is uncertain, record it for review rather than assuming the decision is definitive.
