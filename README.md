![ftl-logo](assets/logos/Future_Tech_Leaders3-01.png)

# GIS Ebook

The current repository is an implementation of the `Future Tech Leaders` for Brazil's cohort, 2026. The cohort is called `Space Tech Bootcamp`. The goal is to provide a guide for open-source implementation and teaching of Geographic Information Systems (GIS), covering modules of: GIS, Remote Sensing, Image Analysis and Processing, Machine Learning for geospatial data and Deep Learning for geospatial data. 

The ebook contain lessons and materials implemented during the cohort, making it fully free, available and accessible for anyone willing to engage and learn more about the geospatial ecosystem. 

All the notebooks within the course can be launched through Google Colab, Kaggle Notebooks or run locally. We recommend to clone this repository and learn how to set up your environment through the [Set Up page](course-info/setup.en.md), to auxiliate software development skills. In order to learn environment managing and grasp an understanding of how the repository is organized. 

## Space Tech Bootcamp 

This repository host the ebook of the programme, with content and materials following the Remote Sensing and 
Geographic Information Systems curriculum proposed by United Nations Office for Outer Space Affair (UNOOSA) and adapted for the Brazil's reality.

The programme and bootcamp is executed by **SDG AI lab**, **ICPSD** and **UNDP** in partnership with **Brazilian Space Agency (AEB)**.

This ebook is fully open-sourced and contains crowd contribution from students as well. Dedicated to all our students, contributors and enthusiasts of the geospatial sector. 

## What is Future Tech Leaders?

FTL is a joint United Nations initiative by the UNDP Istanbul International Center for Private Sector in Development (ICPSD) and the UN Technology Bank to train young people in emerging technologies and close the digital divide in vulnerable regions. Primarily targets youth and university students, encouraging active participation and tech careers.

## Structure

Our ebook is based on [Quarto](https://quarto.org), where the materials are split into 3 big modules: Fundamentals of GIS and Remote Sensing, Fundamentals of Machine Learning and Deep Learning. Each module lives in its own top-level folder, with weekly content nested inside of it. 

```text
ebook/
├── _quarto.yml                site config (sidebar navigation, theme, execute options)
├── index.qmd                  landing page
├── custom.scss                site theme overrides
├── pyproject.toml / uv.lock   Python dependencies (managed with uv)
│
├── assets/
│   └── logos/                 institutional / partner logos shown on the landing page
│
├── course-info/
│   ├── general-info.md
│   ├── reading.md
│   ├── setup.md
│   ├── cli-utils.md
│   ├── how-to-contribute.md
│   ├── provedores.qmd         diagrama de bolhas: temas x provedores de dados
│   └── data/                  provedores.json + o widget da bubble chart (html/css/js)
│
├── fundamentals_gis_rs/        Módulo 1 — Fundamentos em GIS e Sensoriamento Remoto
│   ├── week0/
│   │   ├── index.qmd
│   │   ├── space_tech_ecossystem.ipynb
│   │   └── data/                     xlsx/json/csv usados pelos notebooks da semana
│   ├── week1/
│   │   ├── index.qmd
│   │   ├── week1_introductionGIS.ipynb
│   │   └── images/
│   └── week2/ … week4/         index.md (conteúdo a ser adicionado)
│
├── ml-dl/                      Módulo 2 — Fundamentos em ML e Deep Learning (em construção)
├── state-of-art/               Módulo 3 — Estado da Arte (em construção)
├── guest-sessions/             Sessões de convidados (em construção)
├── awesome-geospatial/         lista de ferramentas do ecossistema, curada pelos alunos
│
└── .github/workflows/publish.yml   render + deploy automático pro GitHub Pages
```

## Getting Started

Please read our [course-info/setup.md](course-info/setup.md) page for a more detailed explanation in how to set up the environment in your own computer

### Local development

```bash
uv sync                # install the exact Python env (geopandas, cartopy, plotly, ...)
uv run quarto preview  # live-reload preview of the full site
```

If Quarto can't find Jupyter (it sometimes picks up a system Python instead of `.venv`), see the troubleshooting note in [course-info/setup.md](course-info/setup.md).

## Translation (PT / EN)

The site is in Portuguese at the root (`/ebook/`) and in English under `/ebook/en/`, with a PT/EN switcher in the navbar. Quarto has no multilingual mode, so we follow the [babelquarto](https://docs.ropensci.org/babelquarto/) approach, implemented by [Joel Nitta](https://joelnitta.com/), reimplemented in Python and stored in [scripts/babel.py](scripts/babel.py) for generating the multi-language documentation:

- Each translation sits **next to its original**, with `.en` before the extension: `setup.md` - `setup.en.md`, `dem.ipynb` - `dem.en.ipynb`, `projects.yml` - `projects.en.yml`.
- To build English, the script copies the project to `.babel/en/` (gitignored), where every `x.en.ext` replaces `x.ext`, then renders it to `_site/en/`. A page without an `.en` file shows in Portuguese.
- English labels for the navbar, sidebar and footer are in the `babelquarto:` block at the end of `_quarto.yml`.
- `.en.ipynb` notebooks are saved **without outputs**. At build time, each code cell gets the outputs of the cell with the same id in the Portuguese notebook.
- This means that you need to write the document in two languages for a proper rendering

Use the uv scripts for running and generating the website. 

```bash
uv run quarto preview                       # Portuguese site
uv run python scripts/babel.py preview en   # English site, live reload
uv run python scripts/babel.py render       # build both: _site/ and _site/en/
uv run python scripts/babel.py status       # missing / out-of-date translations
```

### Translating a new page or section

Say you added `fundamentals_gis_rs/week5/index.md` and listed it in the sidebar under `section: "Week 5 — Radar"`:

1. Create `fundamentals_gis_rs/week5/index.en.md` with the English text. Keep the same file names in links (`../week4/xarray.ipynb`, not `xarray.en.ipynb`).
   For a notebook, copy `lesson.ipynb` to `lesson.en.ipynb`, translate the markdown and comments, and clear the outputs.
2. Add the English label in `_quarto.yml` under `babelquarto: translations: en:`

   ```yaml
   "Week 5 — Radar": "Week 5 — Radar Imaging"
   ```

3. Check it with `uv run python scripts/babel.py preview en`.


### Translating to new languages

To translate for any other language, you need to add the same extention for your target language. Since the implementation of the cohort was Portuguese-speaking based, the original files are in portuguese and the english translation holds the `en` extension. Suppose you are translating the current repo to Turkish, you need to recreate, all the notebooks and files in Turkish and add the extension `tk` to it. Once you translate it, run the scrips under `scripts/babel.py`, which are taking care of the translation of the pages.  


## Contributions

We have a page dedicated to whom is willing of contributing into our repo. 
You can always point to the first repository implementation at: [FTL Brazil - 2026 - Github](https://github.com/ftl-brazil-2026/ebook)


Please read [contributions](course-info/how-to-contribute.md) for understand how to contribute.


Developed by: Emanuel Goulart

![logos](assets/logos/union_logo.png)

## License

© 2026 FTL Brazil 2026 contributors. This repository, including the course text, figures and code, is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercially, as long as you give appropriate credit, link to the license, and indicate if changes were made. See [LICENSE](LICENSE) for the full text.

