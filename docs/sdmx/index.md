# SDMX overview

`ilostat` provides an SDMX-oriented interface to ILOSTAT through `get_sdmx()`.

## Resources and workflow

Use the `resource` argument to select the information you need.

| Resource | Purpose | Dataset identifier |
| --- | --- | --- |
| `dataflow` | Discover available datasets | Optional |
| `structure` | Inspect dataset components | Required |
| `codelist` | Retrieve codes and labels for a component | Required |
| `data` | Retrieve statistical observations | Required |

A typical workflow is to discover a dataset, inspect its structure, retrieve the relevant codelists, and then retrieve filtered observations.

!!! tip "Bulk data or SDMX?"

    Use [Bulk data access](../data.md) for native ILOSTAT dimension names and the SDMX interface when working with SDMX component identifiers or structural metadata.

## Data access

Retrieve data using SDMX component identifiers:

```python
import ilostat

df = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    filters={
        "REF_AREA": "FRA",
        "SEX": "SEX_F",
        "TIME_PERIOD": "2020:2025",
    },
)
```

### Component identifiers

Typical components include:

| Component | Description |
| --- | --- |
| `REF_AREA` | Reference area |
| `SOURCE` | Source |
| `FREQ` | Frequency |
| `MEASURE` | Measure |
| `SEX` | Sex |
| `AGE` | Age classification, where applicable |
| `TIME_PERIOD` | Time period |
| `OBS_VALUE` | Observation value |
| `OBS_STATUS` | Observation status |
| `UNIT_MEASURE` | Unit of measure |
| `UNIT_MULT` | Unit multiplier |

Classification dimensions are derived from dataset metadata. For example, an ILOSTAT `classif1` dimension representing age is exposed as `AGE`.

## Structural metadata

### Structure

```python
structure = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    resource="structure",
)
```

See [Structures](structure.md).

### Codelist

```python
age = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    resource="codelist",
    component="AGE",
)
```

See [Codelists](codelist.md).

### Dataflow

```python
dataflows = ilostat.get_sdmx(
    resource="dataflow",
)
```

See [Dataflows](dataflow.md).

## Supported formats

| Resource | `dataframe` | `sdmx-ml` | `sdmx-json` |
| --- | --- | --- | --- |
| Data | Yes | Not documented | Not documented |
| Structure | Yes | Yes | Yes |
| Codelist | Yes | Yes | Yes |
| Dataflow | Yes | Yes | Yes |

The formal serialization formats described here apply to structural metadata, not observation data.


The default format is a pandas DataFrame:

```python
structure = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    resource="structure",
    format="dataframe",
)
```

Structure, codelist, and dataflow resources can also be serialized as:

```text
sdmx-ml
sdmx-json
```

The package targets:

- **SDMX-ML 3.1**
- **SDMX-JSON 2.1**

These outputs are validated during package testing against the official SDMX schemas.

## Languages

SDMX labels and names are available in English, French, and Spanish:

```python
structure = ilostat.get_sdmx(
    "UNE_TUNE_SEX_AGE_NB_A",
    resource="structure",
    type="both",
    lang="fr",
)
```

| Language | Code |
| --- | --- |
| English | `en` |
| French | `fr` |
| Spanish | `es` |

## Next steps

<div class="grid cards" markdown>

- :material-network: **Structures**

    Inspect dataset components and their representations.

    [Structures](structure.md)

- :material-book-open: **Codelists**

    Explore component codes and labels.

    [Codelists](codelist.md)

- :material-database: **Dataflows**

    Discover datasets and update information.

    [Dataflows](dataflow.md)

- :material-code-braces: **API reference**

    Consult the public function signatures.

    [API reference](../reference/api.md)

</div>
