<div align="center">
<img src="./avance-banner.svg" alt="AVANCE — AI-assisted job search and application workspace" width="100%">
<br>
<b>Discover opportunities. Evaluate evidence. Prepare applications. Stay in control.</b>
</div>

## Overview

AVANCE is a personal desktop software project built to simplify the UK job-search workflow. It brings multi-source job discovery, evidence-based AI matching, document preparation and application tracking into a single interface.

My focus is to reduce repetitive work while making the reasoning behind a match inspectable and keeping decisions about applications with the user.

**Status:** In development — portfolio showcase of the v86 development snapshot.

## Core capabilities

| Module | Functionality |
| --- | --- |
| Job discovery | Collect opportunities from configured sources, including UK job boards and employer career sites; normalise listings and store them locally |
| Description enrichment | Retrieve fuller job descriptions, where available, before matching; defer insufficient descriptions |
| AI matching | Structured requirements and CV evidence, validation and weighted candidate-fit scores |
| Resume Builder | Shared CV library, editable DOCX working copy, document preview and PDF export workflow |
| Application preparation | Job-specific CV review copies, cover-letter drafts, evidence checklist and manual review |
| Autopilot | Background workflow for discovery, enrichment, matching and preparation; prioritisation and run reports |
| Smart Apply | Experimental feature — currently unavailable in the installed desktop version |
| Application workspace | Track preparation status, reviewed packs and manually recorded submissions |
| Training advert filter | Rule-based exclusion and archival of confirmed commercial course advertisements, while retaining ambiguous and application-linked records |

## Application showcase

Screenshots have been edited using fictional sample
data to protect personal information.

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Job discovery
![Find Jobs](screenshots/find-jobs.png)

### AI Matching
![AI Matching](screenshots/ai-matching.png)

### Application tracking
![Applications](screenshots/applications.png)

### Resume Builder
![Resume Builder](screenshots/resume-builder.png)

### Job source configuration
![Settings](screenshots/settings.png)

## How the system works

```mermaid
flowchart TD
    A[Configured job sources] --> B[Discovery and enrichment]
    B --> C{Training offer?}
    C -->|Confirmed| X[Exclude or archive]
    C -->|No or ambiguous| D[Local jobs database]
    D --> E{Sufficient description?}
    E -->|Not yet| B
    E -->|Yes| F[Extract requirement catalog]
    F --> G[Match against CV evidence]
    CV[Shared CV] --> G
    G --> H[Validate evidence and calculate score]
    H --> I[Prioritise or review manually]
    I --> J[Prepare CV copy and letter draft]
    J --> K[User reviews application pack]
    K --> L[Optional Smart Apply assistance]
    L --> M[User submits and records outcome]
```

Smart Apply is designed to operate on explicitly approved fields and reviewed files. In this desktop workflow the user navigates, answers screening questions and submits the application themselves. Automated submission is not presented as a verified capability of AVANCE.

## Evidence-based matching

The current matcher uses a two-stage approach:

1. Extract a job-specific requirement catalog independently of the candidate's CV.
2. Evaluate the frozen requirements against CV evidence and calculate a score using deterministic Python weighting.

| Evidence category | Weight |
| --- | ---: |
| Essential requirements | 40% |
| Core duties and technical skills | 30% |
| Experience | 20% |
| Transferable skills | 10% |

A match score is an estimate of fit, not a hiring probability. Evidence checks, catalog caching and review gates help manage inconsistent assessments, but cannot guarantee semantic accuracy or exhaustive requirement coverage. Provider errors can occur and some job descriptions cannot be retrieved.

## Technical architecture

| Component | Technology / approach |
| --- | --- |
| Desktop interface | Python, CustomTkinter, Tkinter, Pillow |
| Pipeline and CLI | Python, Typer, background execution |
| Data layer | SQLite, structured local records and job status tracking |
| AI integration | Configured LLM provider, Gemini workflow, structured response validation |
| Job discovery and enrichment | HTTP clients, JobSpy, source-specific connectors and HTML parsing |
| Document processing | python-docx, PyMuPDF, pypdf, optional Word/Office integration |
| Browser assistance | Playwright, isolated Chromium session and explicit action approval |
| Verification | Automated offline regression tests, SQLite integration tests, synthetic form tests |

## Engineering highlights

- Evolved a desktop workflow around an existing open-source pipeline rather than treating its raw outputs as sufficient.
- Separates source CV data, generated working documents, application review packs and submission records.
- Uses a frozen requirement catalog to reduce scoring variation and supports preservation of previous valid scores when a re-score fails.
- Implements conservative commercial training filtering across discovery storage and detail-enrichment paths; archived records retain a JSON snapshot and a reason.
- Keeps the application-preparation pipeline separate from the experimental browser assistant, with user confirmation and manual submission.

## Validation and current limitations

The v86 snapshot contains an extensive automated regression-test suite. During preparation of this showcase, the two v86 training-filter unit/integration tests passed locally, and Python compilation checks completed successfully.

A full Windows GUI run, live Gemini verification, real ATS compatibility and end-to-end submission were not tested as part of this showcase. Browser assistance depends on supported page layouts and is not a universal ATS integration. Third-party access and description availability vary by source. The training archive has no restore interface in this snapshot.

## Project origin and contributions

AVANCE is a customised desktop project based on the open-source [ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot) project by Pickle-Pixel. The reviewed codebase identifies its licence as GNU AGPL-3.0-only.

My project work focuses on the desktop experience, UK-oriented discovery workflows, evidence-led matching refinements, Word document preparation, review-first automation and ongoing testing and iteration, using AI-assisted development.

This repository is a portfolio showcase, not a distribution of the application source code. No CVs, API keys, personal job records, account details or audit logs are included.

---

Created as a personal portfolio project by Roland Csubak.
