# Enzyme Dynamics Software Atlas

Companion resource to the review **“AI and Machine Learning Tools for Investigating Enzyme
Dynamics: Software Workflows for Binding, Allostery, and Cryptic Pocket Discovery.”**

It catalogues, in one searchable place, every method and package discussed in the review: what each
one gives you, when it appeared, and where to get it.

**Browse it:** open `docs/index.html` in a browser. Once this repository is made public and GitHub
Pages is enabled (Settings → Pages → Deploy from branch → `main` / `/docs`), it will be served at
https://anuexplores.github.io/ai-enzyme-dynamics-review/

## What is here

| Path | Contents |
|---|---|
| `docs/index.html` | The atlas itself — a single self-contained page, no build step, no dependencies |
| `data/ml-methods.json` · `.csv` | 60 machine-learning methods, 2015–2026, with year, topic and the capability each provides |
| `data/software.json` · `.csv` | 70 simulation and analysis packages grouped by function, with year and project link |

Both datasets are plain JSON and CSV so they can be reused without scraping the page.

## The two views

**Learned methods** — the machine-learning algorithms developed for enzyme conformational dynamics,
filterable by topic and by year. Each entry states the capability it adds rather than describing the
architecture. The seven topics are those used in the review: metastable states and kinetics;
conformational ensembles; dynamics predicted from sequence; cryptic pockets and binding sites;
allosteric sites; binding with conformational change; specificity and kinetic parameters.

**Simulation software** — the physics-based infrastructure those models are trained, validated and
deployed on, grouped by function (MD engines, force fields, enhanced sampling, path sampling and
kinetics, pocket detection, and so on). This is Table S1 of the Supporting Information.

## Dates and links

Dates are the **first publication recorded by the publisher**, taken from the DOI metadata; where a
method appeared online before its journal issue, the online date is used, so a few entries sit
earlier here than the year printed in a citation. Conference papers are dated to the meeting, and
preprints to the posting date.

Project links were checked in **December 2026**. Four entries have no maintained resource and are
marked with a dash rather than a broken link. Links rot — please open an issue if you find one that
has moved.

## Contributing

Corrections and additions are welcome, particularly new methods and moved project pages. Open an
issue or a pull request against the relevant file in `data/`; the page is generated from those two
files.

## Citing

If this atlas is useful in your work, please cite the review itself. A `CITATION.cff` will be added
once the article has a DOI.

## Licence

Code and page markup: MIT (see `LICENSE`).
Catalogue data in `data/`: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — reuse freely
with attribution.
