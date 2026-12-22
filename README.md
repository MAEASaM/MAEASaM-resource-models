# MAEASaM Resource Models

This repository contains the resources required to set up and populate the MAEASaM (Mapping Africa's Endangered Archaeological Sites and Monuments) Arches instance. It includes:

- **Templates** - CSV schemas for data entry
- **Guidelines** - written documentation and PDF guidance on how to complete the schemas
- **Thesaurus** - JSON files containing thesauri and collections
- **Resource Models** - ready-to-ingest JSON structures for each resource model
- **Datasets** - default and initial setup datasets for each resource model

These resources define the core data structures used to represent archaeological sites, actors, chronology, information, maps, grids, remote sensing data, and administrative boundaries within the MAEASaM Arches instance.

## How to Set Up

The datasets and resource models must be ingested into Arches in a specific order. It is important to follow the setup sequence because some resource models and datasets are interdependent and rely on resources created during earlier steps.

Follow the setup instructions in the order provided to ensure that all dependencies are correctly established before ingesting the related datasets.

**Before ingesting the datasets, apply the Arches patches in [ARCHES_PATCHES.md](ARCHES_PATCHES.md).** Without them the Administrative dataset does not load or index on a stock Arches 8.1.x install. The file also covers the ontology/thesaurus load order and Celery.

### Importing Resource Models into Arches

1. **Download the Models:**
   - Clone this repository or download the individual JSON files you need.

2. **Access Arches Management Console:**
   - Log in to your Arches instance with admin privileges.

3. **Import Models in Order:**
   - Navigate to the *Resource Models* section.
   - Use the "Import" function to upload each JSON file, **in this order**, since later models reference earlier ones (e.g. via Resource-Instance-List fields like Recorder/Uploader linking to Actor):
     1. `01_Actor.json`
     2. `02_Info.json`
     3. `03_Admin.json`
     4. `04_Grid.json`
     5. `05_Media.json`
     6. `06_Map.json`
     7. `07_Chronology.json`
     8. `08_Site.json`
     9. `09_RS.json`
   - Follow the prompts to complete the import process for each model.

4. **Verify Models:**
   - After importing, check that each model appears in the list and is correctly configured.


## File Names and Load Order

The number at the start of a file name is the load order. It is the same for a model's resource model, metadata template and dataset, so files with the same number belong together. Load a dataset only after the datasets with lower numbers, because its records link to them.

| Order | Resource model | Metadata template | Dataset | Content |
|---|---|---|---|---|
| 1 | `01_Actor.json` | `01_Actor_MetadataTemplate.csv` | `01_Actor_MasterFile.csv` | Actors and organisations |
| 2 | `02_Info.json` | `02_Info_MetadataTemplate.csv` | `02_Info_MasterFile.csv` | Information resources and documentation |
| 3 | `03_Admin.json` | `03_Admin_MetadataTemplate.csv` | `03_Admin_MasterFile.csv` | Administrative boundaries and regions |
| 4 | `04_Grid.json` | `04_Grid_MetadataTemplate.csv` | `04_Grid_MasterFile.csv` | Grid reference system for spatial data |
| 5 | `05_Media.json` | `05_Media_MetadataTemplate.csv` | - | Media files (images, videos, documents, datasets) and their metadata |
| 6 | `06_Map.json` | `06_Map_MetadataTemplate.csv` | `06_Map_MasterFile_Test.csv` | Maps and their digitisation metadata |
| 7 | `07_Chronology.json` | `07_Chronology_MetadataTemplate.csv` | `07_Chronology_MasterFile.csv` | Chronological periods and events |
| 8 | `08_Site.json` | `08_Site_MetadataTemplate.csv` | - | Archaeological site records |
| 9 | `09_RS.json` | `09_RS_MetadataTemplate.csv` | - | Remote sensing data and metadata |

`06_Map_MasterFile_Test.csv` holds sample records only. `Info`, `Admin` and `RS` are short for Information, Administrative and Remote Sensing; the names inside the models are unchanged.

## Contributing

Contributions and suggestions are welcome. Please open an issue or submit a pull request for improvements or new models.

## License

See the repository for license information.
