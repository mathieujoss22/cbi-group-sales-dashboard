# Group Sales Performance Dashboard (proof of concept)

Applied Project (capstone), M.S. in Management and Analytics, NYU School of Professional Studies, Fall 2026.
Mathieu Josserand, for Création Beauté International (CBI), Paris.

## What it is

A single-file HTML dashboard that consolidates the sales of several Sage 100 company databases into one group view. It reads the Excel exports of Sage BI Reporting, applies the group's consolidation rules (sales between group companies excluded, design fees and licence royalties shown apart, POSM and discounts on a separate line), harmonizes brands, countries, zones and client categories, and displays eight views:

- Overview
- Objectives (revenue against the annual objectives by activity)
- Brands and categories
- Territories and channels
- Clients (80/20 analysis)
- Commercial analysis (seasonality, landing estimate, growth drivers, ABC products)
- China (sales by brand against the 2027 targets)
- Data quality (coverage by company, rules applied, items to classify)

The interface is in French, for the CBI sales team.

## What is in this repository

- `index.html`: the dashboard code, **without any data**. CBI's sales data is confidential and is not published.
- The configuration section at the top of the file (`const CFG`) holds all business rules: companies, brands, categories, zones, channels, ABC thresholds. In this public copy, the client correspondence table, the group client codes and the objectives are left empty; CBI's own copy holds the real values.

## How to use it

1. Open `index.html` in a browser (Chrome, Edge or Safari). An internet connection is needed to load Chart.js and SheetJS from a CDN.
2. Click **Importer des exports Sage** and select one or more Sage BI exports (one file per year). The expected columns are: Code Client, Intitulé Client, Référence Article, Désignation Article, CA HT Net, Année, Mois, Marque, Région, Pays, Société, Catégorie Tarifaire Client, Libellé Famille.
3. Use the filters and the tabs. **Télécharger le dashboard à jour** saves a copy of the file with the imported data, to share within the company.

The data never leaves the user's computer: there is no server and no database.

## Technology

HTML, CSS and JavaScript in a single file, with [Chart.js](https://www.chartjs.org/) for the charts and [SheetJS](https://sheetjs.com/) to read the Excel files. The code was written with the help of an AI assistant (Claude, by Anthropic), as approved by the course instructor; the requirements, business rules and testing are the author's.
