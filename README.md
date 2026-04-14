# Dog Breeds Database

Public release of a manually curated dog-breed dataset assembled from official breed standards, registry pages, and breed-club sources.

## Contents

- `data/curated-breeds.csv`: canonical authoring dataset
- `data/dogs.db`: SQLite export of the dataset
- `schema.sql`: SQLite schema for the public database

Current snapshot:

- `reviewed`: 601
- `needs-review`: 42
- `seeded`: 12
- `total`: 655

Source workspace provenance:

- Origin project: `git@gitlab.com:wesolvers/jesusiniesta.es.git`
- Source workspace HEAD base: `c66b61005c14a9cda6b49c5e238157bb500487c1`
- Exported from a locally curated workspace that included additional uncommitted dataset updates at release time
- Snapshot date: `2026-04-14`

## Attribution And Citation

This dataset is released under `CC BY-NC 4.0`, which allows reuse with attribution for non-commercial purposes only.

For any public reuse, redistribution, or derivative dataset, the attribution must include:

- dataset title: `Dog Breeds Database`
- repository URL: `https://github.com/gsusI/dog-breeds-database`
- release date or commit hash used
- access date

Recommended citation:

`Iniesta, Jesus. Dog Breeds Database. GitHub. https://github.com/gsusI/dog-breeds-database . Version 2026-04-14. Accessed YYYY-MM-DD.`

If you publish derived tables, applications, or analysis, preserve breed-level source provenance where available, especially the `source_registry` and `source_url` fields.

## License

The data in this repository is licensed under the Creative Commons Attribution-NonCommercial 4.0 International license. Commercial use is not permitted without separate permission from the licensor.
