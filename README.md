# Daniel Neustadter

Software developer in the U.S. Air Force focused on security engineering. Lately: open-source tooling for DoD PKI, digital signatures, and compliance workflows.

Most of what I build sits somewhere between software development, cybersecurity, and automation. Practical first, flashy second.

## Current Focus

- **[fossroot](https://github.com/danielneustadter/fossroot)**: an open-source, auditable replacement for DISA InstallRoot (Rust, single binary)
- **[CACSign](https://github.com/danielneustadter/cacsign)**: an Adobe-free PDF viewer, annotator, and CAC/smart-card signer for Windows
- **[e2096](https://github.com/danielneustadter/e2096)**: automating DAF Form 2096 personnel actions end-to-end (SBIR concept prototype)

## Featured Projects

### Fossroot: DoD PKI Trust Store Manager

Open-source, single-binary, cross-platform manager for DoD PKI CA certificate trust stores. A modern, auditable replacement for DISA InstallRoot. Pins the DoD root CAs, fetches the live DISA certificate bundle, and installs to system trust stores from either an egui GUI or a scriptable CLI, in one executable.

| GUI | CLI |
|:---:|:---:|
| [![Fossroot GUI](https://raw.githubusercontent.com/danielneustadter/fossroot/main/docs/screenshot-main.png)](https://github.com/danielneustadter/fossroot) | [![Fossroot CLI](https://raw.githubusercontent.com/danielneustadter/fossroot/main/docs/screenshot-cli.png)](https://github.com/danielneustadter/fossroot) |

`Rust` `egui` `PKI` `X.509` `Windows / macOS / Linux`

---

### CACSign: PDF Viewer & CAC Signer

Free local PDF viewer, annotator, and CAC/smart-card signer for Windows. An Adobe-free way to view, fill, and digitally sign PDFs. Renders and fills forms, adds ink and text annotations, and produces standards-based digital signatures from a smart card, with signature details you can actually inspect.

| Viewer | Signing | Signature Details |
|:------:|:-------:|:-----------------:|
| [![CACSign viewer](https://raw.githubusercontent.com/danielneustadter/cacsign/main/docs/screenshots/viewer.png)](https://github.com/danielneustadter/cacsign) | [![Placing a signature](https://raw.githubusercontent.com/danielneustadter/cacsign/main/docs/screenshots/sign-here.png)](https://github.com/danielneustadter/cacsign) | [![Signature details](https://raw.githubusercontent.com/danielneustadter/cacsign/main/docs/screenshots/sig-details.png)](https://github.com/danielneustadter/cacsign) |

`C#` `.NET` `WPF` `iText` `PKCS#11` `PAdES / digital signatures`

---

### e2096: DAF Form 2096 Automation Platform

An airman describes a personnel action in plain English; an LLM grounded on an AFECD/AFOCD retrieval corpus derives the correct classification action, fills the **actual DAF Form 2096 PDF**, routes it through human approvals with real **PAdES digital signatures**, and archives every version in a hash-chained, write-once signature vault. Built as an SBIR demonstration prototype: all data is fictional and every generated PDF is watermarked.

| Platform Dashboard | Signed DAF Form 2096 | Demonstration Report |
|:------------------:|:--------------------:|:--------------------:|
| [![e2096 dashboard](https://raw.githubusercontent.com/danielneustadter/e2096/main/docs/dashboard.png)](https://github.com/danielneustadter/e2096) | [![Fully signed DAF Form 2096](https://raw.githubusercontent.com/danielneustadter/e2096/main/docs/form_signed.png)](https://github.com/danielneustadter/e2096) | [![SBIR demonstration report](https://raw.githubusercontent.com/danielneustadter/e2096/main/docs/report.png)](https://github.com/danielneustadter/e2096) |

`Python` `FastAPI` `pyHanko` `pypdf` `RAG` `PAdES / digital signatures` `SQLite`

---

### STIG Forge: DISA STIG Checklist Workbench

Modern web-based DISA STIG viewer and checklist workbench. Import XCCDF benchmarks, work findings with status and comments, and export STIG Viewer-compatible `.ckl` files. Local-first ASP.NET Core 8 / Blazor, no cloud dependency.

| Dashboard | Checklist | Benchmark |
|:---------:|:---------:|:---------:|
| [![STIG Forge dashboard](https://raw.githubusercontent.com/danielneustadter/stig-forge/main/docs/dashboard.png)](https://github.com/danielneustadter/stig-forge) | [![Working a checklist](https://raw.githubusercontent.com/danielneustadter/stig-forge/main/docs/checklist.png)](https://github.com/danielneustadter/stig-forge) | [![Benchmark view](https://raw.githubusercontent.com/danielneustadter/stig-forge/main/docs/benchmark.png)](https://github.com/danielneustadter/stig-forge) |

`C#` `.NET 8` `ASP.NET Core` `Blazor` `XCCDF` `SQLite`

---

### VetClaims Local

Self-hosted VA disability claim preparation that never sends your records to anyone's cloud. Upload service and medical records, let a local LLM (via Ollama) analyze them with cited condition suggestions, and walk away with a filled, ready-to-file claim packet: 21-526EZ, personal statements, Intent to File, and an indexed evidence PDF. Local inference, local OCR, zero telemetry. Not affiliated with the VA.

| Record Analysis | Draft Documents | Filled 21-526EZ |
|:---------------:|:---------------:|:---------------:|
| [![Record analysis](https://raw.githubusercontent.com/danielneustadter/vetclaims-local/main/docs/screenshots/analysis.png)](https://github.com/danielneustadter/vetclaims-local) | [![Draft documents](https://raw.githubusercontent.com/danielneustadter/vetclaims-local/main/docs/screenshots/drafts.png)](https://github.com/danielneustadter/vetclaims-local) | [![Filled 21-526EZ](https://raw.githubusercontent.com/danielneustadter/vetclaims-local/main/docs/screenshots/filled-526ez-section-v.png)](https://github.com/danielneustadter/vetclaims-local) |

`Python` `FastAPI` `React` `TypeScript` `Vite` `Ollama` `SQLite`

---

### Skyhook: DevSecOps Pipeline Demo

A satellite mission-tasking API where the pipeline is the product: SAST, secret scanning, SBOM generation with Sigstore signing, Trivy container scanning, CodeQL, and a simulated Kubernetes deploy, with six GitHub Actions workflows gating every change.

[![CI](https://github.com/danielneustadter/skyhook/actions/workflows/ci.yml/badge.svg)](https://github.com/danielneustadter/skyhook/actions/workflows/ci.yml)
[![Supply Chain](https://github.com/danielneustadter/skyhook/actions/workflows/supply-chain.yml/badge.svg)](https://github.com/danielneustadter/skyhook/actions/workflows/supply-chain.yml)
[![CodeQL](https://github.com/danielneustadter/skyhook/actions/workflows/codeql.yml/badge.svg)](https://github.com/danielneustadter/skyhook/actions/workflows/codeql.yml)
[![Secrets Scan](https://github.com/danielneustadter/skyhook/actions/workflows/secrets-scan.yml/badge.svg)](https://github.com/danielneustadter/skyhook/actions/workflows/secrets-scan.yml)

`Python` `FastAPI` `GitHub Actions` `Sigstore` `Trivy` `CodeQL` `Kubernetes`

## More Projects

### Security & Compliance

| Project | What it is |
|---------|------------|
| [**cert-compass**](https://github.com/danielneustadter/cert-compass) | Interactive security-certification atlas for 2026: curated chart, honest verdicts, real pricing, 12 role-based career paths. |
| [**cmmc-atlas**](https://github.com/danielneustadter/cmmc-atlas) | All 110 NIST SP 800-171 controls mapped to Microsoft 365/Azure implementations, with a live DoD SPRS score calculator. |
| [**rampart**](https://github.com/danielneustadter/rampart) | Policy-as-code security gate for Kubernetes: Kyverno, OPA/Rego, and a from-scratch policy engine wired into CI. |
| [**xyzbrowsersync**](https://github.com/danielneustadter/xyzbrowsersync) | Secure, anonymous, open-source browser syncing; a modern continuation of xBrowserSync (GPL-3.0). |
| [**hooklens**](https://github.com/danielneustadter/hooklens) | Zero-dependency webhook & HTTP request inspector: one Python file, live dashboard, copy-as-curl replay. |

### Cloud & DevOps

| Project | What it is |
|---------|------------|
| [**cloudquest**](https://github.com/danielneustadter/cloudquest) | Gamified web app that teaches AWS services: quizzes, matching battles, architecture scenarios, XP and badges. |
| [**1000-aws-projects**](https://github.com/danielneustadter/1000-aws-projects) | 1,000 hands-on AWS project ideas mapped to all 12 AWS certifications. Filterable, searchable, progress-tracked. |
| [**k8s-launchpad**](https://github.com/danielneustadter/k8s-launchpad) | Deploy-ready Kubernetes reference stack: Kustomize overlays, hardened manifests, one command to launch on kind. |
| [**n8n-social-automation**](https://github.com/danielneustadter/n8n-social-automation) | Self-hosted social media automation with n8n and Docker Compose, plus six ready-to-import workflows. |
| [**palantir-foundry-prep**](https://github.com/danielneustadter/palantir-foundry-prep) | Palantir Foundry / AIP certification prep: study notes, exam checklists, and a local emulator of Foundry's transforms API. |

### Intelligence Tradecraft

| Project | What it is |
|---------|------------|
| [**ach-workbench**](https://github.com/danielneustadter/ach-workbench) | Analysis of Competing Hypotheses workbench: refutation-based ranking, diagnosticity analysis, ICD 203 estimative language. |
| [**ttpmap**](https://github.com/danielneustadter/ttpmap) | Maps threat-report prose to MITRE ATT&CK techniques with span-level citations and calibrated confidence. Zero dependencies, offline. |
| [**seerstone**](https://github.com/danielneustadter/seerstone) | Palantir-inspired local intelligence workbench: entity link graphs graphs, case timelines, search over SQLite. Fully offline. |

### Military & Community Resources

| Project | What it is |
|---------|------------|
| [**militarysmartcards.com**](https://github.com/danielneustadter/militarysmartcards.com) | Open-source, up-to-date guide for servicemembers configuring their CAC to DISA standard. |
| [**usaf-mobile-index**](https://github.com/danielneustadter/usaf-mobile-index) | Open-source index documenting Air Force and military mobile apps, because no such project existed. |
| [**OCHO**](https://github.com/danielneustadter/OCHO-Disaster-Response-App) | Offline-first military disaster response PWA built for Operation Agile Saber 2026: field reports, UXO sightings, EOC dashboard. |
| [**USAF Contracting AI Tool**](https://github.com/danielneustadter/USAF-Contracting-AI-Automation-Tool) | Converts stakeholder input into SMART requirements, RFIs, and complete RFP packages. |

### Apps & Tools

| Project | What it is |
|---------|------------|
| [**nestward360**](https://github.com/danielneustadter/nestward360) | Life360-style family safety app: private circles, live location, place alerts, SOS. Expo React Native + NestJS, safety-by-design. |
| [**switchboard**](https://github.com/danielneustadter/switchboard) | Local Amazon Connect emulator. Learn cloud contact centers (flows, routing, CCP, metrics) without an AWS bill. |
| [**sitrep**](https://github.com/danielneustadter/sitrep) | Situation reports for your money: offline financial reports from Amex, Chase, and USAA CSV exports. Zero dependencies. |
| [**cadence-crm**](https://github.com/danielneustadter/cadence-crm) | Local-first personal CRM: follow-up cadences, interaction timelines, drag-and-drop deal pipeline. No backend. |
| [**claude-cert-prep**](https://github.com/danielneustadter/claude-cert-prep) | Unofficial offline study app for the Anthropic Claude certification exams: 171 original practice questions, timed mocks. |

## Tech I Use

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-20232A?style=flat&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/-React%20Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![.NET](https://img.shields.io/badge/-.NET%208-512BD4?style=flat&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)

## Find Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/daniel-neustadter/)
[![Website](https://img.shields.io/badge/Website-black?style=flat&logo=googlechrome)](https://danielneustadter.com/)

If one of my projects is useful, feel free to open an issue, submit a PR, or just steal an idea and build something better. That's half the point of open source.
