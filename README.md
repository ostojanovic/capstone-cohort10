# US Agriculture & Climate Data Map

Capstone project of **Cohort 10 of the [Climatebase Fellowship](https://climatebase.org/)**.

## Why

Publicly available data is not the same as usable data. Each US agency publishes its own data on its own
website, in its own format, with its own documentation and access method. Links break, logins fail, and
datasets stop being updated. Even when a dataset is technically public, people often don't know it exists
or how to reach it. Before analysis can even start, climate and geospatial sources have to be aligned in
time and space (for example, state vs. county level) and their collection methods understood. Public data
can also be affected by government funding cuts, which exposes the teams that depend on it.

This hits small climate-tech teams, researchers and nonprofits hardest, because they rarely have dedicated
data engineering capacity.

## What we do

We research and showcase how **publicly available US climate and Earth observation datasets** can be found,
accessed, combined and used in practice. Rather than cataloguing everything, we go in depth on three
connected use cases:

- **Agriculture**: where and what is farmed, and how it changes over time
- **Droughts**: where water is scarce and how this affects farmland
- **El Niño**: how this climate pattern shifts precipitation and drought risk across the US

For each use case we document what we learn about the sources along the way: where to get them, how to access them,
their spatial and temporal resolution, how often they are updated, and their current status.

The results are published as an interactive website built with [Quarto](https://quarto.org) and Python.
It has a map for each use case, a blog, and Jupyter notebooks with our analyses.

> **Status:** early stage. The maps show real NASA satellite and precipitation layers. More sources
> (cropland, drought index, El Niño index) are coming.

## Repository structure

```
├── _quarto.yml          # website configuration (navigation, theme, execution)
├── index.qmd            # home page: one interactive map per topic
├── sources.qmd          # data sources page: details of every dataset
├── about.qmd            # about page, disclaimer, licenses and team
├── blog/
│   ├── index.qmd        # blog listing page
│   └── posts/           # one folder per post (index.qmd or index.ipynb)
│       └── _template/   # copy this to add a new post
├── src/capstone/        # Python package used by the pages
│   ├── sources/         # one file per data source: its details and how to draw it on the map
│   │   └── _template.py # copy this to add a new source
│   ├── earthdata.py     # NASA Earthdata helpers (earthaccess login, download, drawing grids)
│   └── topics.py        # the three use cases and which sources each one shows
├── data/
│   ├── raw/             # downloaded data (not committed)
│   └── processed/       # cleaned data (not committed)
├── environment.yml      # conda environment (Python, Jupyter, Quarto, libraries)
├── .env.example         # template for your logins: copy to .env (never committed)
└── pyproject.toml       # makes src/capstone installable
```

## Setup

> **New to the project or to GitHub?** Follow the step-by-step guide in [CONTRIBUTING.md](CONTRIBUTING.md).
> It covers installing the tools, cloning, the conda environment, branches, commits and pull requests.
> The short version is below.

You need [conda](https://docs.conda.io/en/latest/miniconda.html) (Miniconda or Anaconda).
Quarto is installed into the environment, so you don't need a separate install.

```bash
git clone git@github.com:ostojanovic/capstone-cohort10.git
cd capstone-cohort10
conda env create -f environment.yml
conda activate capstone-cohort10
python -m ipykernel install --user --name capstone-cohort10 --display-name "Python (capstone-cohort10)"
```

The last command registers the environment as a Jupyter kernel. Quarto uses it to run the pages, and you
can select it in JupyterLab or VS Code. You only need to run it once.

Some data sources need a free login or key of your own (NASA Earthdata, which we access with `earthaccess`, and
the USDA NASS Quick Stats API for crop yields).
Copy `.env.example` to `.env` and fill in your logins. Git ignores `.env`, so it is never committed.
See [CONTRIBUTING.md, section 2.4](CONTRIBUTING.md#24-add-your-logins-only-for-nasa-data-and-crop-yields).

If `environment.yml` changes later, update your environment with:

```bash
conda env update -f environment.yml --prune
```

## Working on the website

```bash
conda activate capstone-cohort10    # first, so the right Quarto and Python are used
quarto preview    # live preview in the browser, reloads on save
quarto render     # build the full site into _site/
```

- **Data sources**: each dataset is one Python file in `src/capstone/sources/`, describing the dataset
  and how to draw it on the map. To add one, copy `_template.py`. See
  [src/capstone/sources/README.md](src/capstone/sources/README.md).
- **Maps**: `src/capstone/topics.py` lists which sources each use case shows. `index.qmd` only calls `show_topic(...)`.
- **New blog post**: copy the template, `cp -r blog/posts/_template blog/posts/YYYY-MM-DD-short-title`,
  then fill in its header and text. It appears on the Blog page automatically. For a notebook post, use
  `index.ipynb` instead of `index.qmd` (see the template).
- **Pages with Python code** need `jupyter: capstone-cohort10` in their header (see `index.qmd`). Otherwise
  Quarto may pick a Jupyter kernel from a different environment. For `.ipynb` files, select the
  "Python (capstone-cohort10)" kernel instead.
- **Notebooks**: Quarto does not run `.ipynb` files. It shows the outputs saved in the notebook, so run all
  cells and save before committing, or the page is empty online. Quarto ignores files and folders whose
  names start with `_`. Use that for scratch notebooks you don't want published.
- **Freeze**: Quarto stores executed results in `_freeze/` and only re-runs a page when its source changes.
  Commit `_freeze/` along with your changes. After changing code in `src/capstone/`, re-run the pages that use
  it, for example `quarto render index.qmd`.
- **Publishing**: every push to `main` publishes the website on GitHub Pages
  ([.github/workflows/publish.yml](.github/workflows/publish.yml)). The workflow doesn't run any Python. It
  builds from `_freeze/`, so what you committed there is what goes online. Pull requests to `develop` run the
  same build without publishing, so a red ❌ on a pull request means the site would not build. The build also
  fails when a page shows a Python error or a map as text, or a notebook has no outputs
  ([.github/check_site.py](.github/check_site.py)).
- **Landsat updates**: the website is also republished monthly, which moves the Landsat map to the most recent
  16 days of images, without re-running any Python. To change how often, edit the `cron` line in
  [.github/workflows/refresh-landsat.yml](.github/workflows/refresh-landsat.yml). To update right away, open
  **Actions → Publish website → Run workflow** and choose the `main` branch.

## Data sources

All data belongs to its respective owners and is used under their terms. We do not redistribute raw data.
Download it from the original source.

| Dataset | Provider | Used for | Terms |
|---|---|---|---|
| Base map tiles | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | Base map | [ODbL](https://opendatacommons.org/licenses/odbl/), attribution required. [Tile usage policy](https://operations.osmfoundation.org/policies/tiles/) |
| Landsat WELD true-colour annual composite | NASA [GIBS](https://nasa-gibs.github.io/gibs-api-docs/) | Agriculture | NASA open data policy |
| HLS Landsat surface reflectance (HLSL30 v2.0), daily | NASA LP DAAC via [GIBS](https://nasa-gibs.github.io/gibs-api-docs/) | Agriculture | NASA open data policy. Cite Masek et al. |
| County crop yields (canola, oil sunflower, oats) | [USDA NASS Quick Stats](https://quickstats.nass.usda.gov/) | Agriculture | Public domain. Cite USDA NASS Quick Stats |
| County boundaries (cartographic boundary files, 2021, 1:20m) | [US Census Bureau](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html) | Agriculture | Public domain |
| IMERG precipitation rate | NASA GPM via [GIBS](https://nasa-gibs.github.io/gibs-api-docs/) | Droughts, El Niño | NASA open data policy |
| IMERG monthly precipitation (GPM_3IMERGM v07) | [NASA GES DISC](https://disc.gsfc.nasa.gov/datasets/GPM_3IMERGM_07/summary) | Droughts, El Niño | NASA open data policy. Cite Huffman et al. |
| Relative Oceanic Niño Index (RONI) v6 | [NOAA Climate Prediction Center](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/) | El Niño | NOAA open data. Credit NOAA CPC |
| Multivariate ENSO Index v2 (MEI.v2) | [NOAA PSL](https://psl.noaa.gov/enso/mei/) | El Niño | NOAA open data. Cite Wolter & Timlin; Zhang et al. (2019) |
| Climate Indices (about 40 monthly series, e.g. Niño regions, SOI, PDO, NAO) | [NOAA PSL](https://psl.noaa.gov/data/climateindices/list/) | El Niño | NOAA open data. Credit NOAA PSL and the original provider of each index |
| Optimum Interpolation SST (OISST) v2.1, difference from 1971–2000 average | [NOAA NCEI, via NOAA PSL](https://psl.noaa.gov/data/gridded/data.noaa.oisst.v2.highres.html) | El Niño | NOAA open data. Cite Huang et al. (2021) |
| USGS daily streamflow at stream gauges | [USGS Water Data for the Nation](https://waterdata.usgs.gov/) | Not shown yet (for later analysis) | USGS public domain. Cite USGS NWIS |

<!-- Add a row for every dataset you start using, including the provider's preferred citation. -->
The full details of every dataset (access, resolution, update frequency, status) are on the website's
**Data sources** page, generated from `src/capstone/sources/`.

We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS),
part of NASA's Earth Science Data and Information System (ESDIS).

## Disclaimer

- This project is for **educational and research purposes only**. It is not a commercial product.
- It is **not affiliated with or endorsed by** Climatebase, NASA, USDA, NOAA or any other data provider.
  Mentioning a dataset or organisation does not imply its endorsement.
- **All data belongs to its respective owners** and is subject to their licenses and terms of use.
  Anyone reusing the data must follow those terms.
- Maps, analyses and figures are provided **"as is", without any warranty** of accuracy, completeness
  or timeliness. They must **not be used for agricultural, financial, insurance or emergency decisions**.
  Please use official sources for that, such as [drought.gov](https://www.drought.gov) or the
  [NOAA Climate Prediction Center](https://www.cpc.ncep.noaa.gov).
- Views and conclusions are those of the authors. They do not represent Climatebase or any data provider.
- If you are a data owner and have concerns about how your data is used here, please
  [open an issue](https://github.com/ostojanovic/capstone-cohort10/issues) and we will address it promptly.

## License

- **Code** in this repository is released under the [MIT License](LICENSE).
- **Written content and figures** we created (blog posts, page text, our own charts and maps) are licensed under
  [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share
  and adapt them, as long as you credit the project.
- **Third-party data and imagery** are not covered by either license. They remain under their original
  terms (see [Data sources](#data-sources)).

## Team

<!-- TODO: add team members (name, role, GitHub/LinkedIn). Keep this in sync with the Team section in about.qmd -->
Climatebase Fellowship Cohort 10 capstone team.
