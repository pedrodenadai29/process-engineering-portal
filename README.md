# Process Engineering Portal

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Python](https://img.shields.io/badge/Python-096B66?style=flat-square) ![MapLibre](https://img.shields.io/badge/MapLibre-365B89?style=flat-square) ![XLSX](https://img.shields.io/badge/XLSX-635084?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/process-engineering-portal/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Portfolio portal combining a public project catalog, generic engineering structure and responsibilities, conceptual process flows, a synthetic MES demonstration and a local reference assistant.

## Worked example

The portal serves both newcomers learning engineering responsibilities and analysts exploring a manufacturing flow with sample data.

| Scenario | How to read it |
| --- | --- |
| Understand a responsibility | Review the organization and trace the conceptual process flow. |
| Investigate inventory by site | Select a fictional MES site and compare the map with the filtered export. |

## How can I explore process engineering?

1. Use the directory to identify each project’s purpose and review team responsibilities. Follow the conceptual SAP flow to understand the sequence of activities.
2. In the demo MES, select a site, explore inventory and compare the filtered map with the exported workbook.
3. The local assistant supports reference queries. Synthetic sites and inventory let visitors explore the portal without corporate access.

## Workflow

```mermaid
flowchart TD
    A["Portal"] --> B["Projects"]
    A --> C["Processes"]
    A --> D["Demo MES"]
    D --> E["Map"]
    D --> F["Export"]
```

**Explore the code** · [index.html](index.html)

## Features

- Public project directory and generic organization/process concepts.
- High-level SAP flow without internal transaction or business rules.
- Synthetic MES for three cities and three units, inventory visualization, maps, filters and XLSX export.
- Local reference assistant; no internal corporate training media distributed.

## Visual demonstration

![Process engineering portal — local landing page](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/portal-engenharia.jpg)

Reviewed local landing page after the opening animation.

## Technology stack

HTML, CSS, JavaScript, Python local HTTP server, MapLibre GL, Leaflet and XLSX export.

## Installation and usage

Requires Python 3. Run:

```bash
python portal_server.py --bind 127.0.0.1 --port 8000 --open-browser
```

Or use `iniciar-portal-local.bat` on Windows. The server uses `portal.config.json` if present; otherwise it reads `portal.config.example.json`. Keep local configuration outside Git.

## Data, security and limitations

Public MES records and organizational examples are synthetic. Operational data, employee information, internal media, network addresses, backups and credentials are excluded. The local server's file filters are supplementary safeguards, not authentication or complete data isolation. Do not expose the development server to the network.

## Project documentation

[Project context](PROJECT_CONTEXT.md) · [Baseline manifest](BASELINE_MANIFEST.md) · [Data and assets](docs/DATA_AND_ASSETS.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)
