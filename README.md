# Data-visualization
- *Author: Elena Pedrazzoli*
- *Title: 'Livigno: the highest lift capacity and the most winter overnight stays in the Province of Sondrio'*
- *Subtitle: 'Ski lift infrastructure and winter overnight stays in the Province of Sondrio, 2019–2025'*

This repository contains the raw data, cleaning and merging notebooks, documentation, exercises, and AI conversation logs behind the final PDF project work.

---

## Research Questions

- **Q1 (Primary):** Which ski municipalities in the Province of Sondrio record the highest number of winter tourist overnight stays?
- **Q2 (Secondary):** Do ski municipalities in the Province of Sondrio with higher lift transport capacity also record more winter tourist overnight stays?
- **Q3 (Secondary):** How have winter tourist overnight stays in the ski municipalities of the Province of Sondrio changed between 2019 and 2025?

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `data/raw/` | Original, untouched CSV datasets downloaded |
| `data/cleaning/` | Cleaning notebook (`clean_data.ipynb`), intermediate (`v2`) and cleaned (`v3`) CSV files, and the quality assessment & cleaning report (`cleaning-report.md` - **Exercise 4**). |
| `data/merging/` |  Notebook merging the cleaned tourism and ski lift datasets (`merge_data.ipynb`), final merged dataset (`flussi-impianti-merged.csv`) and the merging report (`merge-log.md` - **Exercise 6**). |
| `exercises/` | Others course exercises.|
| `ai-conversations/` | Exported markdown logs of generative AI interactions. |

---

## Sources, Licences, and Terms of Use

| Resource | Publisher / Provider | Link | Licence / Terms of use |
| :--- | :--- | :--- | :--- |
| Tourist flows in Lombardy municipalities | PoliS-Lombardia / ISTAT (Open Data Regione Lombardia) | https://www.dati.lombardia.it/Turismo/Flussi-turistici-mensili-nei-comuni-lombardi/mzxz-sz25 | Italian Open Data Licence v2.0 (IODL 2.0) — https://www.dati.gov.it/content/italian-open-data-license-v20 |
| Ski lifts in Lombardy | Open Data Regione Lombardia | https://www.dati.lombardia.it/Turismo/Impianti-di-risalita/in7n-eamt | Italian Open Data Licence v2.0 (IODL 2.0) — https://www.dati.gov.it/content/italian-open-data-license-v20 |
| Map basemap (*Italy - municipalities*) | Datawrapper | https://www.datawrapper.de/ | Datawrapper Terms of Use — https://www.datawrapper.de/terms |
| Fonts and layout elements | Canva | https://www.canva.com/ | Canva Content License Agreement — https://www.canva.com/policies/content-license-agreement/ |

No written permission is needed for any source listed above.

---


## Licence of This Work

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

CC BY 4.0 is compatible with both data sources released under IODL 2.0 (which allow sharing, reuse, modification, and redistribution with attribution), as well as Datawrapper's built-in basemap and Canva's standard layout elements.
