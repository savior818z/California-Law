<div align="center">

# JUSTISEC CA

`C A L I F O R N I A  /  L E G I S L A T I V E  I N T E L L I G E N C E`

### California Legislative Intelligence & Archival Engine

**Discover · Capture · Preserve · Index · Analyze**

![Status](https://img.shields.io/badge/capture-homepage%20audited-green) ![Storage](https://img.shields.io/badge/storage-SQLite%20%7C%20IndexedDB-blue) ![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Desktop-blue) ![Scope](https://img.shields.io/badge/scope-30%20code%20groups-green)

[Architecture](#architecture) · [Crawler](#crawler) · [Database](#database) · [Repository](#repository) · [Applications](#applications) · [Results](#results) · [Visual trees](#visual-trees) · [Cross-reference intelligence](#cross-reference-intelligence) · [Traceability matrix](#traceability-matrix)

</div>

---

## Overview

JUSTISEC CA is a local-first extraction and archival platform dedicated to [California Legislative Information](https://leginfo.legislature.ca.gov/). Its purpose is to preserve public statutory and legislative information in a structured, searchable, versioned repository, independently of the live website's presentation layer.

The architecture separates browser capture from offline data engineering: Tampermonkey for public-page capture and Python/SQLite for validation, normalization and indexing. Original source relationships remain traceable throughout the pipeline.

> **Evidence boundary:** Homepage extraction results are measured below. Architecture and application descriptions define system workflows; they do not establish that every module has been executed.

## Architecture

![Architecture](docs/images/architecture.svg)

[Open SVG](docs/images/architecture.svg) · [Editable Graphviz source](docs/images/architecture.dot)

```mermaid
flowchart TD
    A[California Legislative Information] --> B[Browser capture adapter]
    B --> C[Persistent crawl queue]
    C --> D[Rendered DOM and resources]
    D --> E[(IndexedDB staging)]
    E --> F[Export package and manifest]
    F --> G[Python ETL / Termux]
    G --> H[Validation and normalization]
    H --> I[(SQLite master database)]
    H --> J[Content-addressed blobs]
    I --> K[Code-specific exports]
    I --> L[FTS5 search]
    I --> M[Legislative relationship graphs]
    I --> N[Offline HTML viewer]
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class A,B,C,D crawl;
    class E,I,J,K storage;
    class F,G,H meta;
    class L,M,N hierarchy;
```

| Layer | Responsibility | Technology |
|---|---|---|
| Capture | Browser navigation and rendered page extraction | Tampermonkey / JavaScript |
| Staging | Persistent capture records and binary assets | IndexedDB |
| Coordination | Queue, configuration and recovery | GM storage |
| ETL | Parsing, normalization, validation | Python standard library where practical |
| Persistence | Relational content and provenance | SQLite |
| Retrieval | Keyword and hierarchical search | FTS5 / SQL |
| Presentation | Offline exploration and reports | HTML / CSS / JavaScript |

## Site intelligence

The supplied homepage fixtures expose XHTML pages, JSF ViewState field names, POST forms, Mojarra-style command handlers and desktop/mobile navigation. The homepage alone does not establish the complete route inventory, exact framework version, application server or backend database.

| Evidence | Design consequence |
|---|---|
| JSF forms | Preserve form and command metadata separately from GET URLs |
| ViewState | Record field names; redact values |
| Repeated resource references | Deduplicate content, retain observations |
| Desktop/mobile markup | Separate structural content from presentation noise |
| Parameterized routes | Preserve content-identifying query parameters |

## Crawler

### Extraction topology

```mermaid
flowchart LR
    R[Code directory] --> T[Code TOC]
    T --> E[Expanded tree]
    E --> B[Branch]
    B --> G[Section group]
    G --> S[Individual section]
    S --> U[Subdivision tree]
    G --> X[Bill cross-reference]
    X --> L[Bill record]
    L --> H[History]
    L --> A[Analysis]
    L --> V[Versions]
    L --> P[PDF]
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class R,T,E,B,G,S,U hierarchy;
    class X xref;
    class L,H,A,V,P bill;
```

### Route registry

Base: `https://leginfo.legislature.ca.gov/faces/`

These are candidate route families from the project design; validate each against captured pages before scheduling. Stage numbers are internal workflow labels, not asserted site depths.

| Stage | Route | Purpose | Candidate parameters |
|---|---|---|---|
| L0 | `home.xhtml` | Homepage | — |
| L1 | `codes.xhtml` | Code inventory | — |
| L2 | `codesTOCSelected.xhtml` | TOC | `tocCode`, `tocTitle` |
| L3 | `codedisplayexpand.xhtml` | Expanded code | `tocCode` |
| L4 | `codes_displayexpandedbranch.xhtml` | Branch | `nodeTreePath` |
| L5 | `codes_displayText.xhtml` | Section group | Discover from source |
| L6 | `codes_displaySection.xhtml` | Individual section | `lawCode`, `sectionNum` |
| L7 | `codeBillCrossRef.xhtml` | Bill references | Discover from source |
| L8 | `displayCodeAndBill.xhtml` | Code/bill relation | Discover from source |
| L8 | `asAmendsTheBill.xhtml` | Amendment relation | Discover from source |
| L9 | `billTextClient.xhtml` | Bill text | `bill_id` candidate |
| L10 | `billHistoryClient.xhtml` | History | Discover from source |
| L11 | `billAnalysisClient.xhtml` | Analysis | Discover from source |
| L12 | `billStatusClient.xhtml` | Status | Discover from source |
| L13 | `billPdf.xhtml` | PDF | Discover from source |

### Code coverage target

| Code | Name | Code | Name |
|---|---|---|---|
| CONS | Constitution | BPC | Business and Professions |
| CIV | Civil | CCP | Code of Civil Procedure |
| COM | Commercial | CORP | Corporations |
| EDC | Education | ELEC | Elections |
| EVID | Evidence | FAM | Family |
| FIN | Financial | FGC | Fish and Game |
| FAC | Food and Agricultural | GOV | Government |
| HNC | Harbors and Navigation | HSC | Health and Safety |
| INS | Insurance | LAB | Labor |
| MVC | Military and Veterans | PEN | Penal |
| PROB | Probate | PCC | Public Contract |
| PRC | Public Resources | PUC | Public Utilities |
| RTC | Revenue and Taxation | SHC | Streets and Highways |
| UIC | Unemployment Insurance | VEH | Vehicle |
| WAT | Water | WIC | Welfare and Institutions |

Discover the authoritative inventory from the code directory, not solely the homepage selector. Handle CONS with its own hierarchy adapter.

### Queue state machine

![Crawler](docs/images/crawler.svg)

[Open SVG](docs/images/crawler.svg) · [Editable Graphviz source](docs/images/crawler.dot)

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Navigating
    Navigating --> Capturing
    Capturing --> Validating
    Validating --> Committing
    Committing --> Completed
    Navigating --> Failed
    Capturing --> Failed
    Validating --> Failed
    Committing --> Failed
    Failed --> Pending: eligible retry
    Failed --> Deferred: limit or access restriction
    Completed --> Pending: scheduled refresh only
```

| Setting | Default |
|---|---|
| Active page navigation | 1 |
| Minimum scheduling delay | 350 ms |
| Transient failure attempts | 3 per cycle |
| Automatic queue reset | Disabled |
| Storage budget | 3 GB configurable |
| Scope | Explicit public route allowlist |

Wait for document readiness, extraction and committed storage before advancing. Respect robots directives where applicable, server rate limits and access restrictions. Defer access-denied responses; do not attempt to evade them. Pause on rate limiting and honor Retry-After when available. Never automatically submit discovered forms.

## Database

### Relational model

![Database Schema](docs/images/database-schema.svg)

[Open SVG](docs/images/database-schema.svg) · [Editable Graphviz source](docs/images/database-schema.dot)

```mermaid
erDiagram
    CODE ||--o{ HIERARCHY_NODE : contains
    HIERARCHY_NODE o|--o{ HIERARCHY_NODE : parents
    CODE ||--o{ STATUTE : identifies
    HIERARCHY_NODE ||--o{ STATUTE : locates
    STATUTE ||--o{ STATUTE_VERSION : preserves
    STATUTE_VERSION ||--o{ SUBDIVISION : contains
    STATUTE_VERSION ||--o{ CROSS_REFERENCE : cites
    STATUTE_VERSION ||--o{ BILL_SECTION_LINK : relates
    BILL ||--o{ BILL_VERSION : contains
    BILL_VERSION ||--o{ BILL_SECTION_LINK : affects
    PAGE ||--o{ CAPTURE : observed_as
    CAPTURE ||--o{ STATUTE_VERSION : supports
    CAPTURE ||--o{ ASSET_REFERENCE : uses
    BLOB ||--o{ ASSET_REFERENCE : stores
```

### Logical table catalog

| Table | Key / purpose |
|---|---|
| `codes` | `code_id`, unique code abbreviation |
| `hierarchy_nodes` | `node_id`, parent, source path, heading, type, ordinal |
| `statutes` | Unique code + section identifier |
| `statute_versions` | Statute ID, text hash, capture ID, temporal metadata |
| `subdivisions` | Version ID, parent subdivision, label, ordinal, text |
| `cross_references` | Source version, citation text, target ID if resolved |
| `bills` | Session + bill identifier |
| `bill_versions` | Bill ID, version label, date, content hash |
| `bill_section_links` | Bill version, statute version, relationship type |
| `bill_events` | Bill ID, event date, source order, event text |
| `bill_documents` | Analysis, status, PDF and other document references |
| `pages` | Canonical route identity |
| `captures` | Page ID, timestamp, content hash, parser version |
| `endpoints` | Unique method + normalized URL identity |
| `endpoint_observations` | Capture, DOM node, original URL, discovery source |
| `forms`, `form_fields`, `commands` | Observed application structures |
| `blobs` | SHA-256, size, compression, storage location |
| `asset_references` | Capture, original URL/path, blob hash |
| `crawl_queue`, `crawl_attempts` | Scheduling and recovery |
| `validation_errors` | Severity, source, rule, resolution state |
| `statutes_fts` | Derived full-text search index |

### Core schema example

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE codes (
  code_id INTEGER PRIMARY KEY,
  abbreviation TEXT NOT NULL UNIQUE,
  name TEXT NOT NULL
);
CREATE TABLE hierarchy_nodes (
  node_id INTEGER PRIMARY KEY,
  code_id INTEGER NOT NULL REFERENCES codes(code_id),
  parent_id INTEGER REFERENCES hierarchy_nodes(node_id),
  source_path TEXT NOT NULL,
  node_type TEXT NOT NULL,
  heading TEXT NOT NULL,
  ordinal INTEGER NOT NULL,
  UNIQUE(code_id, source_path)
);
CREATE TABLE statutes (
  statute_id INTEGER PRIMARY KEY,
  code_id INTEGER NOT NULL REFERENCES codes(code_id),
  section_num TEXT NOT NULL,
  node_id INTEGER REFERENCES hierarchy_nodes(node_id),
  UNIQUE(code_id, section_num)
);
CREATE TABLE statute_versions (
  version_id INTEGER PRIMARY KEY,
  statute_id INTEGER NOT NULL REFERENCES statutes(statute_id),
  text_content TEXT NOT NULL,
  sha256 TEXT NOT NULL,
  source_url TEXT NOT NULL,
  captured_at TEXT NOT NULL,
  effective_date TEXT,
  UNIQUE(statute_id, sha256)
);
CREATE INDEX idx_hierarchy_parent ON hierarchy_nodes(parent_id, ordinal);
CREATE INDEX idx_versions_statute ON statute_versions(statute_id);
```

This is a minimal illustrative schema, not a complete migration. Production design must add capture provenance for repeated observations, versioned hierarchy, cross-code parent validation and FTS synchronization.

### Statutory identity

```text
CA:CIV:682.1
  ├── (a)
  │   ├── (1)
  │   └── (2)
  └── (b)
```

Illustrative structure only. Preserve actual labels, nesting, order and punctuation from the source. Section identifiers are text, not floating-point numbers. Never assume numbering is continuous. Store observed dates separately from inferred dates; capture time is not an effective date.

## Repository

```text
JUSTISEC-CA/
├── README.md
├── browser/
│   └── justisec-ca.user.js
├── adapters/
│   ├── ca_codes.py
│   ├── ca_constitution.py
│   └── ca_bills.py
├── pipeline/
│   ├── import_capture.py
│   ├── normalize.py
│   ├── validate.py
│   └── export.py
├── schemas/
│   ├── migrations/
│   └── manifest.schema.json
├── registry/
│   ├── codes.json
│   └── endpoints.json
├── data/                       # Local; excluded from Git by default
│   ├── CA_MASTER.sqlite
│   ├── staging/
│   ├── blobs/sha256/
│   ├── original/
│   └── exports/
│       ├── CIV.sqlite
│       ├── CIV_UNIFIED.html
│       └── CIV_ARCHIVE.sql.txt
├── viewer/
├── tests/fixtures/
├── docs/
└── reports/
```

**Storage decision:** Keep one authoritative SQLite database initially to enforce foreign keys and avoid cross-database consistency problems. Produce individual code databases as reproducible distribution exports. Shared bills and assets remain in the master repository.

### Data lifecycle

```mermaid
flowchart LR
    A[Raw capture] --> B[Immutable blob]
    A --> C[Parsed records]
    C --> D[Validated normalized data]
    D --> E[Search index]
    D --> F[Code export]
    D --> G[Audit report]
    B --> H[Provenance manifest]
    D --> H
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class A,C meta;
    class B,D,E,F storage;
    class G error;
    class H xref;
```

Store binary content once by SHA-256; retain original filenames, paths, URLs and references independently. Compress HTML and JSON where supported. Keep raw capture and sanitized offline presentation separate. Redact secrets before persistence; record that redaction occurred. Use atomic exports and bounded batches. Monitor quota and stop safely when limits are reached.

## Visual trees

![Statutory Tree](docs/images/statutory-tree.svg)

[Open SVG](docs/images/statutory-tree.svg) · [Editable Graphviz source](docs/images/statutory-tree.dot)

The following diagrams are design models, not assertions that every branch has been captured. Colors identify the data layer consistently across diagrams.

| Color | Layer | Related documentation |
|---|---|---|
| 🔵 Blue | Discovery and capture | [Crawler](#crawler) |
| 🟣 Purple | Statutory hierarchy | [Statutory identity](#statutory-identity) |
| 🟢 Green | Persistence and indexing | [Database](#database) |
| 🟠 Orange | Bills and legislative history | [Route registry](#route-registry) |
| 🟡 Yellow | Citation relationships | [Cross-reference intelligence](#cross-reference-intelligence) |
| 🔴 Red | Validation and recovery | [Quality gates](#quality-gates) |
| ⚪ Gray | Source and provenance | [Data lifecycle](#data-lifecycle) |

### California code forest

All 30 code groups are shown. The groupings below are visual conveniences only, not official statutory hierarchy.

```mermaid
flowchart TD
    CA[California Law] --> C[Constitution]
    CA --> P[Private and procedural]
    CA --> G[Government and public services]
    CA --> E[Economy and environment]
    C --> CONS[CONS]
    P --> P1[BPC · CIV · CCP · COM · CORP]
    P --> P2[EVID · FAM · PEN · PROB · LAB]
    G --> G1[EDC · ELEC · GOV · HSC · MVC]
    G --> G2[PCC · SHC · UIC · VEH · WIC]
    E --> E1[FIN · FGC · FAC · HNC · INS]
    E --> E2[PRC · PUC · RTC · WAT]
    P1 -. illustrative expansion .-> CIV[CIV]
    CIV --> D[Division / Part / Title]
    D --> CH[Chapter / Article]
    CH --> S[Section]
    S --> SUB[Subdivision / Paragraph]
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class CA crawl;
    class C,P,G,E,CONS,P1,P2,G1,G2,E1,E2,CIV,D,CH,S,SUB hierarchy;
```

### Route tree and storage destinations

```mermaid
flowchart LR
    ROOT[codes.xhtml] --> TOC[codesTOCSelected.xhtml]
    ROOT --> EXP[codedisplayexpand.xhtml]
    TOC --> BR[codes_displayexpandedbranch.xhtml]
    EXP --> BR
    BR --> GR[codes_displayText.xhtml]
    GR --> SEC[codes_displaySection.xhtml]
    GR --> X[codeBillCrossRef.xhtml]
    SEC --> DB[(Statutes and versions)]
    X --> REL[(Bill section links)]
    BR --> H[(Hierarchy nodes)]
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class ROOT,TOC,EXP,BR,GR,SEC crawl;
    class X xref;
    class DB,REL,H storage;
```

## Cross-reference intelligence

![Cross References](docs/images/cross-references.svg)

[Open SVG](docs/images/cross-references.svg) · [Editable Graphviz source](docs/images/cross-references.dot)

The statutory tree describes containment; the cross-reference graph describes relationships that can span codes, versions and legislative sessions. Never force citation edges into the containment tree.

```mermaid
flowchart LR
    A[Source statute version] -->|contains| B[Subdivision]
    B -->|citation text| X{Resolve reference}
    X -->|matched| T[Target statute]
    X -->|ambiguous or missing| U[Unresolved registry]
    A -->|legislative reference| L[Bill version]
    L --> H[History / analysis / status]
    L -->|bill-to-statute relationship| T
    A --> P[Source capture]
    T --> DB[(CA_MASTER.sqlite)]
    L --> DB
    U --> Q[Review queue]
    classDef crawl fill:#163d70,stroke:#60a5fa,color:#ffffff;
    classDef hierarchy fill:#542b83,stroke:#c084fc,color:#ffffff;
    classDef storage fill:#14533e,stroke:#4ade80,color:#ffffff;
    classDef bill fill:#783b14,stroke:#fb923c,color:#ffffff;
    classDef error fill:#7f1d1d,stroke:#f87171,color:#ffffff;
    classDef xref fill:#71520b,stroke:#facc15,color:#ffffff;
    classDef meta fill:#374151,stroke:#9ca3af,color:#ffffff;
    class A,B,T hierarchy;
    class X xref;
    class L,H bill;
    class U,Q error;
    class DB storage;
    class P meta;
```

### Cross-reference record contract

| Field | Meaning |
|---|---|
| `source_version_id` | Exact source statutory version |
| `source_subdivision_id` | Optional location within the provision |
| `citation_raw` | Verbatim citation text |
| `target_code`, `target_section` | Parsed candidate identity |
| `target_statute_id` | Resolved identity, nullable |
| `target_version_id` | Resolved historical version, if supported |
| `relation_type` | cites, defines, amends, repeals, adds, or other observed relation |
| `resolution_status` | resolved, ambiguous, unresolved, or not applicable |
| `capture_id`, `source_url` | Provenance |
| `parser_version` | Reproducibility |

Illustrative contract; extend the existing schema through a migration. Retain unresolved citations and never infer enactment solely from a bill reference. Resolve historical citations against dated evidence rather than silently linking to the latest text.

## Traceability matrix

| Discovery stage | Module | Database destination | Output / validation |
|---|---|---|---|
| [Root and TOC](#route-registry) | CA_ROOT / CA_TOC | `codes`, `pages` | Inventory reconciliation |
| Expanded tree and branch | CA_EXPAND / CA_BRANCH | `hierarchy_nodes` | `CODE_TREE.json` |
| Group and section | CA_GROUP / CA_SECTION | `statutes`, `statute_versions` | `CODE_UNIFIED.html` |
| Subdivision | CA_SUBDIVISION | `subdivisions` | Parent and ordinal checks |
| Citation | CA_XREF | `cross_references` | Resolution report |
| Bill and history | CA_BILL / CA_HISTORY | `bills`, `bill_versions`, `bill_events`, `bill_section_links` | Legislative relationship audit |
| Resources | CA_ASSET | `blobs`, `asset_references` | Hash manifest |
| Persistence | CA_SQL / CA_FTS | `statutes_fts`, master database | `CODE.sqlite` |
| Recovery | CA_VERIFY / CA_RESUME | `crawl_queue`, `crawl_attempts`, `validation_errors` | `CODE_ERRORS.json` |

**Navigation:** [Architecture](#architecture) · [Database schema](#core-schema-example) · [Repository](#repository) · [Module registry](#module-registry) · [Quality gates](#quality-gates)

## Module registry

| Module | Responsibility |
|---|---|
| CA_ROOT / CA_TOC | Inventory and TOC discovery |
| CA_EXPAND / CA_BRANCH | Hierarchy extraction |
| CA_GROUP / CA_SECTION | Statute capture |
| CA_SUBDIVISION | Nested provision parsing |
| CA_JSF / CA_URL | Passive command and URL analysis |
| CA_XREF / CA_BILL | Citation and bill relationships |
| CA_HISTORY / CA_PDF | Legislative history and documents |
| CA_ASSET | Resource capture and deduplication |
| CA_SQL / CA_FTS | Database import and indexing |
| CA_DIFF | Version comparison |
| CA_VERIFY / CA_RESUME | Integrity and recovery |
| CA_UNIFY | Inert offline HTML exports |

## Operator interface

```text
┌──────────────────────────────────────────┐
│ JUSTISEC CA             CODE: CIV        │
│ Stage: Branch → Section                  │
│ [Start] [Pause] [Resume] [Stop]           │
│ [Import] [Export] [Verify] [Retry]        │
│ Progress: completed / discovered         │
│ Pending | Failed | Statutes | Storage    │
└──────────────────────────────────────────┘
```

Conceptual layout, not a screenshot. Keep the top-center capture panel and bottom-left diagnostics panel collapsible, persistent and excluded from captured DOM. Show separate discovery, capture and validation counts.

## Search and export

Support exact code/section lookup, FTS5 phrase and Boolean search, hierarchy traversal, cross-reference traversal and historical version lookup. Semantic search is an optional external extension.

| Output | Purpose |
|---|---|
| `CODE_UNIFIED.html` | Offline collapsible hierarchy and search |
| `CODE_ARCHIVE.sql.txt` | Portable SQL text |
| `CODE.sqlite` | Actual SQLite distribution database |
| `CODE_TREE.json` | Structured hierarchy |
| `CODE_URLS.txt` | Discovered route inventory |
| `CODE_ERRORS.json` | Recoverable failures |
| `CODE_MANIFEST.json` | Hashes, provenance and coverage |
| `CODE_AUDIT.json` | Validation and extraction statistics |

Offline HTML must not execute archived scripts or automatically contact external sites. SQL text is not a SQLite binary database. Import SQL only from trusted sources or parse into validated records rather than executing arbitrary imported statements.

## Quality gates

- Verify all discovered code groups against the root inventory.
- Check parent-child integrity, cycles, orphans and ordering.
- Compare section inventory with observed source lists; do not infer gaps from numbering alone.
- Validate hashes, asset references, source URLs and manifest counts.
- Test duplicate captures, interrupted writes, queue recovery and quota exhaustion.
- Distinguish unresolved references from confirmed missing records.
- Test parser fixtures for CONS and differently structured code groups.
- Distinguish enacted changes from bill amendments not yet enacted.
- Verify SQLite `integrity_check` and `foreign_key_check` before distribution.

## Applications

| Application | Input | Output / use |
|---|---|---|
| Legislative crawler | Code directory and verified routes | Resumable code, branch and section inventory |
| Statutory explorer | Hierarchy and statute records | Searchable code tree and section navigation |
| Citation intelligence | Statutory references | Forward and reverse citation graphs |
| Legislative history | Bill identifiers and versions | Bill history, amendment and statute relationships |
| Offline archive | Captured HTML and normalized records | Local HTML and SQLite distribution |
| Change intelligence | Timestamped captures | Text changes, structural differences and version history |
| Data engineering | Raw capture exports | Validated relational records and search indexes |
| Developer intelligence | DOM, forms, endpoints and scripts | Site-specific adapters and extraction tests |

## Results

### Measured homepage capture

Six JSON exports were inspected. The following counts are actual records, not full-site coverage estimates.

| Metric | Result | Source |
|---|---:|---|
| Enhanced DOM nodes | 279 | RESULT(2) |
| Forms | 9 | RESULT(1), RESULT(2) |
| POST forms | 9 | RESULT(2) |
| Parameter records | 54 | RESULT(2) |
| JavaScript analysis records | 4 | RESULT(2) |
| CSS analysis records | 1 | RESULT(2) |
| Endpoint observations | 122 | RESULT(4) |
| Distinct resolved URLs | 51 | RESULT(4) |
| Repeated URL observations beyond first occurrence | 71 | RESULT(4) |
| Unknown DOM classifications | 173 / 279 (62.0%) | RESULT(2) |
| Endpoint observations classified Resource | 122 / 122 | RESULT(4) |
| JUSTISEC IDs in enhanced DOM | 0 | RESULT(2) |

```mermaid
flowchart LR
 A[122 endpoint observations] --> B[51 distinct resolved URLs]
 A --> C[71 repeated observations]
 D[279 DOM nodes] --> E[106 classified]
 D --> F[173 unknown]
 classDef good fill:#14533e,stroke:#4ade80,color:#ffffff;
 classDef warn fill:#783b14,stroke:#fb923c,color:#ffffff;
 classDef base fill:#163d70,stroke:#60a5fa,color:#ffffff;
 class A,D base;
 class B,E good;
 class C,F warn;
```

### Result-to-application cross-reference

| Observed result | Application | Engineering action |
|---|---|---|
| 51 distinct resolved URLs | [Endpoint registry](#route-registry) | Separate URL identity from discovery observations |
| 279 DOM nodes | [Site intelligence](#site-intelligence) | Preserve hierarchy and improve semantic classification |
| 9 POST forms | [Module registry](#module-registry) | Map JSF commands without replaying hidden state |
| 54 parameter records | [Crawler](#crawler) | Preserve content-identifying parameters |
| Repeated observations | [Database](#database) | Normalize records and preserve provenance |

### Output acceptance criteria

Full-code coverage requires reconciliation with the source inventory. Statute and bill counts, database size, cross-reference resolution rates, crawl throughput and offline search performance must be measured from their respective completed runs. The homepage fixtures do not establish these results.

## Deployment targets

Browser capture: Tampermonkey-compatible desktop or Android browser. Offline processing: Python 3 with SQLite support, including Termux where available. Check FTS5 availability at runtime. Installation and runtime validation depend on the executable modules.

## Governance and limitations

JUSTISEC CA is an independent project, not an official California government service. Archived material may be incomplete or outdated; verify legal text against the official source. Preserve public-source attribution and review applicable reuse terms for third-party assets. Do not capture credentials, session tokens or private user data. No hidden infrastructure probing or access-control bypass. The backend database used by the source website is unknown; SQLite is JUSTISEC's own storage architecture.

License: not yet selected. Do not infer a license for project code or archived third-party material.

---

<div align="center">

**JUSTISEC CA** · Local-first legislative intelligence

Applications · Architecture · Results · V4.0

</div>
