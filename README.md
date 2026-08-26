# Sweden Population Data Project

A data-driven analysis of Swedish municipalities, focused on population structure and demographic trends. Built as a Data Analyst portfolio project combining **API data extraction**, **Python**, **Pandas**, **SQL**, and **Power BI**.

> **Status:**  In progress — first technical milestone completed (see [Project Status](#-project-status))

---

## Table of Contents

- [Project Overview](#project-overview)
- [Data Source](#data-source)
- [Data Selection](#data-selection)
- [API Query Design](#api-query-design)
- [Building the Dataset](#building-the-dataset)
- [Data Quality Checks](#data-quality-checks)
- [Data Cleaning](#data-cleaning)
- [Final Dataset Structure](#final-dataset-structure)
- [Why This Dataset Is Useful](#why-this-dataset-is-useful)
- [Project Status](#-project-status)
- [Planned Data Pipeline](#planned-data-pipeline)
- [Key Technical Lesson](#key-technical-lesson)

---

## Project Overview

The goal of this project is to build a data-driven analysis of Swedish municipalities, with a particular focus on **population structure** and **demographic trends**.

The initial dataset covers population broken down by:

- Municipality
- Age
- Sex
- Year

**Long-term goal:** combine demographic data with other indicators — income, employment, businesses, housing — to compare Swedish municipalities and surface patterns relevant to business and economic development.

---

## Data Source

| | |
|---|---|
| **Source** | [Statistics Sweden (SCB)](https://www.scb.se/) |
| **Dataset** | Population by region, age, sex, observations and year |
| **Data update** | 2025-02-21 |
| **API endpoint** | `https://api.scb.se/OV0104/v1/doris/en/ssd/START/BE/BE0101/BE0101A/BefolkningNy` |

The SCB API uses a `POST` request with a JSON query body.

---

## Data Selection

### Region
**Classification:** Municipalities — all **290** Swedish municipalities selected.

Keeping all municipalities (rather than aggregating to counties or national level) enables future analysis of:

- Population growth / decline
- Differences between large and small municipalities
- Demographic ageing
- Working-age population share
- Stockholm vs. the rest of Sweden

### Age
**Classification:** 1-year age classes → **101 categories** (ages 0–99, plus 100+).

One-year resolution was chosen deliberately over pre-defined 5- or 10-year bands, so custom age groups can be built later *without re-downloading data*, e.g.:

| Group | Range |
|---|---|
| Children | 0–17 |
| Young adults | 18–24 |
| Working-age | 25–64 |
| Older population | 65+ |

### Sex
Two categories, as provided directly by the SCB API:

| Code | Label |
|---|---|
| 1 | Men |
| 2 | Women |

### Marital Status — *excluded*
Marital status (single / married / widowed / divorced) was initially included, but combined with all municipalities, ages, years, and sexes it exceeded the SCB interface's cell limit:

> **5,858,000** selected cells requested — **150,000** cells allowed.

This is an **intentional simplification**, not a data gap. Marital status can be retrieved separately later if needed for the analysis.

### Years
Full historical data goes back to 1968. The planned analytical range is **2000–2024**, but a smaller **2023–2024** test query was run first to validate the pipeline end-to-end before scaling up:

```
Test → Validate → Scale
```

The test confirmed:
- the API connection works
- the JSON query is valid
- the response converts cleanly into a Pandas DataFrame
- dataset dimensions match expectations
- there are no missing values

---

## API Query Design

The query uses five dimensions:

| Dimension | Meaning |
|---|---|
| `Region` | Swedish municipalities (all 290) |
| `Alder` | Age (0–99, plus `100+`) |
| `Kon` | Sex |
| `ContentsCode` | Population measure (`BE0101N1`) |
| `Tid` | Year — left empty here, filled in per batch (see below) |

The response format was set to **`json-stat2`** (rather than `px`) since it's easier to parse programmatically in Python.

```python
import requests
import pandas as pd

URL = "https://api.scb.se/OV0104/v1/doris/en/ssd/START/BE/BE0101/BE0101A/BefolkningNy"

query = {
    "query": [
        {
            "code": "Region",
            "selection": {
                "filter": "vs:RegionKommun07",
                "values": ["0114", "0115", "0117", "..."]  # all 290 municipality codes
            }
        },
        {
            "code": "Alder",
            "selection": {
                "filter": "vs:Ålder1årA",
                "values": ["0", "1", "2", "...", "99", "100+"]  # 101 age categories
            }
        },
        {
            "code": "Kon",
            "selection": {"filter": "item", "values": ["1", "2"]}
        },
        {
            "code": "ContentsCode",
            "selection": {"filter": "item", "values": ["BE0101N1"]}
        },
        {
            "code": "Tid",
            "selection": {"filter": "item", "values": []}  # filled in per batch
        }
    ],
    "response": {"format": "json-stat2"}
}
```

### Batching by year

A single request for 2000–2024 across all municipalities, ages, and sexes would exceed SCB's 150,000-cell limit (see [Key Technical Lesson](#key-technical-lesson)). Instead, the pipeline requests **one year at a time** and appends each result to a list of DataFrames:

```python
year_batches = [[str(y)] for y in range(2000, 2025)]
# → [["2000"], ["2001"], ..., ["2024"]]

all_dfs = []

for years in year_batches:

    print(f"Downloading: {years[0]}-{years[-1]}")

    # Update the Tid (year) filter for this batch
    for q in query["query"]:
        if q["code"] == "Tid":
            q["selection"]["values"] = years

    response = requests.post(URL, json=query)
    print("Status:", response.status_code)

    if response.status_code != 200:
        print("Błąd:", response.text)
        continue

    data = response.json()
    # ... build and clean this year's DataFrame (see below) ...
    all_dfs.append(df)

final_df = pd.concat(all_dfs, ignore_index=True)
final_df.to_csv("sweden_population_2000_2024.csv", index=False)
```

>  **Debugging note:** in an earlier version of this script, the data-processing block (`data = response.json()` onward) was accidentally left **outside** the `for years in year_batches:` loop. Since it wasn't indented inside the loop, it only ran once — after the loop finished — using whatever `response` happened to be left over from the *last* iteration (2024). The result was a CSV that silently contained only one year of data instead of 25. The fix was simply to indent that whole block one level in, so it executes **once per batch**, and `all_dfs.append(df)` runs 25 times instead of once.

### Parsing each batch's response

Key elements of the `json-stat2` response:

| Key | Contains |
|---|---|
| `dimension` | Metadata about the selected dimensions |
| `size` | Number of categories per dimension |
| `value` | The actual population observations |

For a single-year batch, the dimensions returned are:

| Dimension | Categories |
|---|---|
| Municipalities | 290 |
| Age | 101 |
| Sex | 2 |
| Population measure | 1 |
| Years | 1 |

**290 × 101 × 2 × 1 × 1 = 58,580 rows per year** — comfortably under the 150,000-cell limit, and **117,160 rows** for a two-year test batch (e.g. 2023–2024).

---

## Building the Dataset

For each batch, categories are extracted from the `json-stat2` dimensions and combined into a flat DataFrame:

```python
regions    = list(data["dimension"]["Region"]["category"]["index"].keys())
ages       = list(data["dimension"]["Alder"]["category"]["index"].keys())
sexes      = list(data["dimension"]["Kon"]["category"]["index"].keys())
years_list = list(data["dimension"]["Tid"]["category"]["index"].keys())

rows = []
for region in regions:
    for age in ages:
        for sex in sexes:
            for year in years_list:
                rows.append([region, age, sex, year])

df = pd.DataFrame(rows, columns=["Region", "Age", "Sex", "Year"])
df["Population"] = data["value"]
```

This produces the structure `Region | Age | Sex | Year | Population`:

| Region | Age | Sex | Year | Population |
|---|---|---|---|---|
| 0114 | 0 | 1 | 2023 | 262 |
| 0114 | 0 | 1 | 2024 | 256 |
| 0114 | 0 | 2 | 2023 | 263 |
| 0114 | 0 | 2 | 2024 | 267 |

Each year's DataFrame is cleaned individually (see [Data Cleaning](#data-cleaning)) and appended to `all_dfs`, then concatenated into one final DataFrame at the end of the loop.

---

## Data Quality Checks

```python
df["Region"].nunique()   # → 290   (all municipalities present)
df["Age"].unique()       # → 0–100+ (101 categories)
df["Year"].unique()      # → 2023, 2024
df.isna().sum()
```

```
Region        0
Age           0
Sex           0
Year          0
Population    0
```

No missing values in the test dataset.

---

## Data Cleaning

The API initially returns most fields as strings. The following type conversions were applied:

**Year → integer**
```python
df["Year"] = df["Year"].astype(int)
```

**Age → integer** (the `100+` category is converted to `100`, enabling numeric filters like `df[df["Age"] >= 65]`)
```python
df["Age"] = (
    df["Age"]
    .str.replace("+", "", regex=False)
    .astype(int)
)
```

**Region → kept as string** — municipality codes have leading zeros (e.g. `0114`) that would be lost if cast to integer (`0114` → `114` is wrong).

**Municipality names** are mapped from the region codes:
```python
region_labels = data["dimension"]["Region"]["category"]["label"]
df["Municipality"] = df["Region"].map(region_labels)
```

**Sex labels** are mapped from numeric codes to readable strings:
```python
sex_labels = data["dimension"]["Kon"]["category"]["label"]
df["Sex"] = df["Sex"].map(sex_labels)
```

---

## Final Dataset Structure

| Column | Description | Data Type |
|---|---|---|
| `Region` | Municipality code | string |
| `Municipality` | Municipality name | string |
| `Age` | Age in years | integer |
| `Sex` | Men / women | string |
| `Year` | Observation year | integer |
| `Population` | Number of people | integer |

**Example:**

| Region | Municipality | Age | Sex | Year | Population |
|---|---|---|---|---|---|
| 0114 | ... | 0 | men | 2023 | 262 |
| 0114 | ... | 0 | men | 2024 | 256 |
| 0114 | ... | 0 | women | 2023 | 263 |

---

## Why This Dataset Is Useful

This detailed population structure supports several analytical questions:

- **Population growth** — which municipalities grew the most?
- **Population decline** — which municipalities lost the most residents?
- **Age structure** — which municipalities have the youngest / oldest populations?
- **Working-age population** — where is the 25–64 share largest?
- **Demographic ageing** — where has the 65+ population grown fastest?
- **Gender structure** — how does the male/female balance vary by municipality?
- **Stockholm comparison** — how does Stockholm compare to other large municipalities?

These questions form the basis for the business-oriented part of the project.

---

##  Project Status

### Completed
- Selected Statistics Sweden (SCB) as the data source
- Identified the SCB API endpoint
- Selected all 290 municipalities, 1-year age classes, both sexes
- Identified the population measure and built the JSON API query
- Connected Python to the SCB API (HTTP 200)
- Parsed `json-stat2` data into a Pandas DataFrame
- Verified dimensions (290 municipalities × 101 ages × 2 sexes × 2023–2024)
- Checked for missing values
- Converted `Age` and `Year` to numeric types
- Mapped municipality and sex labels

### Next Steps
- [ ] Complete and validate the municipality-name mapping
- [ ] Build a reusable Python function for API extraction
- [ ] Download the full 2000–2024 period in batches
- [ ] Combine batches into a single dataset
- [ ] Run additional data-quality checks
- [ ] Save the cleaned dataset as CSV / Parquet
- [ ] Begin exploratory data analysis (EDA)
- [ ] Create derived demographic indicators
- [ ] Connect the dataset to Power BI
- [ ] Combine with income, employment, business, and housing data

---

## Planned Data Pipeline

```
Statistics Sweden (SCB)
        ↓
       API
        ↓
     Python
        ↓
     Pandas
        ↓
 Data Cleaning
        ↓
   CSV / Parquet
        ↓
Exploratory Analysis
        ↓
       SQL
        ↓
    Power BI
        ↓
 Business Insights
```

---

## Key Technical Lesson

The SCB web interface caps selections at **150,000 cells**. A naive query with all dimensions (including marital status) requested **5,858,000 cells** — well over the limit.

Rather than shrinking the analytical scope (fewer municipalities, coarser age bands), the API approach allows the full-resolution data to be pulled **programmatically, in batches**, preserving analytical detail while respecting the source system's constraints.

**First milestone:** a working Python pipeline that retrieves Swedish population data for all 290 municipalities, 101 age categories, both sexes, and multiple years directly from the SCB API, and transforms it into a structured Pandas DataFrame — the foundation for the full demographic analysis.
