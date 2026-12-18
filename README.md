# Post-Infection Analysis of RAM Artifacts and System Logs for Detection Engineering

[![View PDF](https://img.shields.io/badge/View-PDF-blue?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://alehshehda.github.io/DF-DetEng/DF-DetEng.pdf)
[![Download PDF](https://img.shields.io/badge/Download-PDF-success?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alehshehda/DF-DetEng/releases/download/latest/DF-DetEng.pdf)

Project documentation for the **Digital Forensics** course (*Informatyka śledcza*) at Wrocław University of Science and Technology, Faculty of Information and Communication Technology (Cybersecurity).

## Overview

- **Methodology & Lab Setup:** Controlled post-infection acquisition and correlation of volatile memory dumps and Windows system logs.
- **Artifact Investigation:** Process tree reconstruction, network/persistence indicators, and event log correlation across two malware case studies.
- **Detection Engineering:** Translating observed forensic artifacts and execution behaviors into actionable detection logic.

## Repository Structure

```text
main.tex                              main LaTeX document file
.github/
  workflows/
    compile.yml                       automated PDF build, Pages, and release workflow
config/
  metadata.tex                        document metadata and optional section toggles
  theme-pwr.tex                       WUST visual theme and colors
preamble/                             packages, page styles, macros, and table settings
frontmatter/
  titlepage.tex                       title page layout
chapters/
  1_wprowadzenie.tex                  Introduction, research problem, objectives, and scope
  2_architektura.tex                  Lab environment and research methodology
  3_studium_przypadku_1.tex           Sample I analysis and detection engineering
  4_studium_przypadku_2.tex           Sample II analysis and detection engineering
  5_podsumowanie.tex                  Summary, comparison of results, and conclusions
bib/
  references.bib                      BibTeX bibliography database
  plabbrv-fixed.bst                   Polish bibliography style
images/                               figures and diagrams
logos/                                university logos
```

## Authors

- Aleh Shehda
- Aliaksei Lapachuk

**Supervisor:** dr inż. Robert Czechowski

## Build

The PDF is compiled automatically to `DF-DetEng.pdf` via [`.github/workflows/compile.yml`](.github/workflows/compile.yml) (using [`alehshehda/latex-workflows`](https://github.com/alehshehda/latex-workflows)) when LaTeX sources change, updating the `latest` release and GitHub Pages.
