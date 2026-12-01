# ilostat

**Python tools for accessing and working with ILOSTAT data**

`ilostat` provides direct access to ILOSTAT data as pandas DataFrames, with filtering, multilingual labels, metadata, caching, dictionaries, and SDMX-style access.

---

## Installation

Install the latest release from PyPI:

```bash
python -m pip install ilostat
```

## Quick start

Retrieve an ILOSTAT dataset directly as a pandas DataFrame:

```python
import ilostat

df = ilostat.get_df(
    "UNE_TUNE_SEX_AGE_NB_A",
    filters={
        "ref_area": "FRA",
    },
)

print(df.head())
```

## SDMX access

`ilostat` also provides an SDMX-oriented interface:

```python
df = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    filters={
        "REF_AREA": "FRA",
        "SEX": "SEX_F",
    },
)
```

Dataset structures, codelists, and dataflows can be accessed using SDMX conventions.

Structure, codelist, and dataflow resources can also be serialized as **SDMX-ML 3.1** and **SDMX-JSON 2.1**.

## Main features

<div class="grid cards" markdown>

-   :material-database-search: **Data access**

    Retrieve ILOSTAT datasets directly as pandas DataFrames with `get_df()`.

-   :material-filter: **Filtering**

    Filter by reference area, sex, classification, source, time period, and other dataset dimensions.

-   :material-translate: **Multilingual labels**

    Work with codes and labels in English, French, and Spanish.

-   :material-database-sync: **Local cache**

    Downloaded data and metadata are cached locally and reused automatically.

-   :material-code-json: **SDMX**

    Access data, structures, codelists, and dataflows using SDMX conventions.

-   :material-book-open-variant: **Metadata**

    Retrieve tables of contents, dictionaries, dataset metadata, and dataset-specific dictionaries.

</div>

## Codes and labels

By default, `get_df()` returns ILOSTAT codes.

Use `type="both"` to return codes together with their labels:

```python
df = ilostat.get_df(
    "UNE_TUNE_SEX_AGE_NB_A",
    type="both",
    lang="en",
)
```

Labels are available in English, French, and Spanish:

```python
df = ilostat.get_df(
    "UNE_TUNE_SEX_AGE_NB_A",
    type="both",
    lang="fr",
)
```
## SDMX resources

The `get_sdmx()` function provides access to SDMX data and structural metadata from ILOSTAT.

### Dataset structure

Retrieve the SDMX structure associated with a dataset:

```python
structure = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    resource="structure",
)

print(structure)
```

See the [Structures documentation](sdmx/structure.md) for more details.

### Codelists

Access the classifications and codes associated with SDMX datasets.

See the [Codelists documentation](sdmx/codelist.md).

### Dataflows

Discover the datasets available through the ILOSTAT SDMX interface.

See the [Dataflows documentation](sdmx/dataflow.md).

---

## Further documentation

<div class="grid cards" markdown>

- :material-rocket-launch: **Getting started**

    Installation and first steps.

    [Getting started](getting-started.md)

- :material-database: **Bulk API**

    Retrieve ILOSTAT data, dictionaries and catalogues.

    [Data access](data.md)

- :material-network: **SDMX API**

    Access SDMX data and structural metadata.

    [SDMX overview](sdmx/index.md)

- :material-harddisk: **Cache management**

    Improve performance through local caching.

    [Cache management](cache.md)

- :material-code-braces: **API reference**

    Explore the available Python functions and parameters.

    [API reference](reference/api.md)

</div>

---

## Resources

- [ILOSTAT website](https://ilostat.ilo.org/)
- [Python package on PyPI](https://pypi.org/project/ilostat/)
- [GitHub repository](https://github.com/ilostat/pyilostat)
- [Report an issue](https://github.com/ilostat/pyilostat/issues)
