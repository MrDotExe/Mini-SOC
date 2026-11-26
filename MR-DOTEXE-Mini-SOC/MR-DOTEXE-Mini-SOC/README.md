# MR.DOTEXE — Security Operations Showcase

A multilingual, responsive Security Operations Center interface built with vanilla HTML, CSS, and JavaScript.

**Project owner:** [MR.DOTEXE](https://github.com/MrDotExe)  
**GitHub:** https://github.com/MrDotExe  
**Brand emblem:** https://i.postimg.cc/bwtc5xcX/Mr-EXE-transparent.webp

## Languages
- English
- Русский (Russian)
- Deutsch (German)
- فارسی (Persian, RTL layout)

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Internet access is required for the externally hosted MR.DOTEXE emblem.

No package installation, build system, or third-party JavaScript library is required.

## Interface modules
- Threat overview and KPI cards
- Canvas-based 24-hour telemetry visualization
- Threat classification summary
- Searchable and severity-filterable event log
- Environment health indicators
- Analyst activity feed
- Responsive desktop/mobile navigation
- Language selector with persisted preference
- Persian right-to-left layout
- Direct links to the MR.DOTEXE GitHub profile

## Stack
HTML5 · CSS3 · Vanilla JavaScript · Canvas API

## Showcase data notice
This repository is a **front-end portfolio showcase**. The displayed event records, counters, chart values, endpoint status, and health metrics are illustrative synthetic data. The interface does not inspect the host computer, capture network traffic, detect malware, or connect to a production SIEM. The console status indicates that the showcase UI is loaded; it is not a claim that a real monitoring backend is connected.

For a real deployment, connect a separately secured backend to authorized log sources. Keep credentials and API tokens server-side; never embed secrets in browser JavaScript.

## Roadmap
- [ ] Python backend for ingesting authorized lab logs
- [ ] Event normalization and enrichment pipeline
- [ ] Event detail and investigation views
- [ ] Exportable incident summaries
- [ ] Authentication and role-based access before real data integration

---
Maintained as a cybersecurity learning and portfolio project by **MR.DOTEXE**.

Copyright (c) 2026 MR.DOTEXE

All rights reserved.

No permission is granted to use, copy, modify,
distribute, or reproduce this software without
prior written permission from the copyright holder.