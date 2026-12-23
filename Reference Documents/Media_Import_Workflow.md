# Media Import Workflow

How media files (photos, drawings, plans, documents, video) get into Arches as **Media** records and how other records link to them. Written 2026-12-01 after the first tests on the local Arches 8.1.5 instance (Task_List #134). Marked per step: **tested** (done on the local instance), **from code** (read in the Arches 8.1.5 source, not yet tried), **open** (not decided).

## Decisions this workflow rests on (user, 2026-12-01)

- Media are records of their own model (`Resource Models/05_Media.json`, template `Metadata Templates/05_Media_MetadataTemplate.csv`), not file fields inside each model, so every file has its own Title, Description, Licence, Access level and Rights holder, and one file can be linked to many records.
- **One file per Media record.** MAEASaM ID format `MED-[3-letter country code]-5-digit number`, e.g. `MED-SEN-00001`; numbering runs per country, so each country has its own unique series.
- **File name = MAEASaM ID + `_` + short readable title in CamelCase**: `MED-SEN-00001_StoneEnclosureWall.jpg`, `MED-KEN-00002_SitePlanMainEnclosure.pdf` (decided 2026-12-23; replaces ID only, 2026-12-01). CamelCase is required: every word starts with a capital, no spaces. **Title at most 50 characters**, letters without accents and numbers only.
- *Why 50:* Arches stores the path `uploadedfiles/<file name>` in a field of 100 characters (from code), which leaves 86 for the whole file name. The ID, underscore and extension take about 20, and Arches adds 8 characters when a file with the same name already exists. 50 keeps a margin.
- Links go **from the other model to Media** (Remote Sensing 'Related media', Site 'Related media' after the Site rebuild). Media has no back-link fields (see Task_List #133).

## Steps

### 1. Prepare the files

- Put the files of one batch in one folder and **rename each file to its MAEASaM ID and short title** (`MED-SEN-00001_StoneEnclosureWall.jpg`); Arches matches the CSV to the files **by file name only**, the folder path is ignored (from code), so names must be unique - the ID scheme guarantees that. Keep the original file names in a list if they are needed later (e.g. in `Comment`).
- Images (`image/*`) are shown as previews in the Media report; other types (e.g. PDF) show as a file icon (tested).

### 2. Prepare the Media CSV

One row per file. Columns are the Media node names (see `Datasets/testgrup/20261201_MediaDefault_testgrup.csv`; that test set predates the naming standard and still uses `MED-KEN-00000001` / `med-0001.jpg`):

| Column | Content |
|---|---|
| `ResourceID` | A UUID per row, generated **before** import (see step 4). |
| `MAEASaM ID` | `MED-SEN-00001` etc., next free number for the country. |
| `Title` | Mandatory. |
| `File` | The file name, exactly as in the folder, e.g. `MED-SEN-00001_StoneEnclosureWall.jpg`. |
| `Description` | Optional. |
| `Media type` | A DCMI Type Vocabulary term, e.g. `Still Image`, `Moving Image`, `Sound`, `Text`, `Dataset` (decided 2026-12-01). Leave empty until the `Media type` collection exists in Arches (CV-31). |
| `Sources` | Optional link to an Information record (resource-instance JSON, as in other test sets). |
| `Preferred Citation` | Not mandatory since 2026-12-23; may be left empty. |
| `Licence`, `Access level`, `Rights holder` | Mandatory (copyright block). Usually the same for a whole batch. Concept values by label (`CC BY`, `Open access`); Rights holder as resource-instance JSON pointing to an Actor. |
| `Recorder`, `Created at`, ... | As in the other models. Dates in ISO format `YYYY-MM-DD`. |

- Write the CSV as UTF-8 with BOM. **Do not save it from Excel**: on this machine Excel rewrites ISO dates as `01/12/2026` (happened 2026-12-01 in the RS test file) and can break encoding. Edit with a script or ask in chat.

### 3. Zip and import

- Put the CSV and all files at the **root of one zip** (no sub-folders needed).
- Arches > Bulk Data Manager > **Import Single CSV** > graph Media > upload the zip > map the columns to the nodes > run (tested with 3 JPGs).
- Arches unpacks the zip into `uploadedfiles/tmp/<loadid>/`, copies each file named in the `File` column into `uploadedfiles/` and attaches it to the record (from code).
- A **misspelled file name does not stop the import**: Arches only writes "File does not exist" to its log and the record is created without the file (from code - check the records after every import, step 5).
- Branch Excel / Tile Excel imports handle files the same way (xlsx + files in one zip) (from code, not tried).

### 4. Keep the ResourceIDs (needed for linking)

- In the column mapping, map the `ResourceID` column to the **resource id** option. Then Arches uses the UUID from the CSV; if the column is not mapped (or not a valid UUID), Arches gives every row a **new random ID** (from code; the new-ID case happened in the first test, so the RS file had to be corrected by hand with the IDs from the Media report URLs).
- With the IDs kept, the linking records (step 6) can be prepared together with the Media CSV and loaded right after it.

### 5. Check the import

- Count: one Media record per CSV row.
- Every record has its file (open a few reports; filter for empty `File` if possible).
- Titles show in search results (the record name is built from `Title`).

### 6. Link from other records

- Load Media **first**, then the records that link to them (e.g. Remote Sensing).
- In the linking CSV, `Related media` is a resource-instance JSON cell with the Media `ResourceID`(s): `[{"resourceId": "<Media ResourceID>", "ontologyProperty": "...", "resourceXresourceId": "", "inverseOntologyProperty": "..."}]` (tested: `Datasets/testgrup/20261201_RSDefault_testgrup_image.csv`).
- Several media per record: several objects in the same JSON list (from the datatype; not yet tried).

## Open

- **Scale:** only 3 files tested. Test a batch of 50-100 real photos for zip size limits on the server and in the browser, and for import time (no explicit zip size limit found in the code).
- **Folder-to-zip script:** a script that reads a folder of files and writes the Media CSV and zip (next free `MED-<country>-NNNNN` IDs, renaming the files to ID + CamelCase title and checking the 50-character limit, Title from the original file name, batch-level copyright values asked once, ResourceIDs generated and kept for linking). Discussed 2026-12-01, not built. It fits phase 1 of `Data_Ingestion_Workflow.md` (intake file -> script -> load file).
- **Deterministic ResourceIDs** (e.g. derived from the MAEASaM ID) instead of random UUIDs, as proposed in `Data_Ingestion_Workflow.md` principle 3 - would make re-imports idempotent and linking independent of load order.
- **Media type** collection (DCMI Type terms, CV-31) to be entered in Arches; native review of the Media template's Fr/Ar/Pt drafts (Task_List #134).
- Arches has no "drop files into a folder" import: files placed directly in `uploadedfiles/` are not registered in the database or linked to any record.
