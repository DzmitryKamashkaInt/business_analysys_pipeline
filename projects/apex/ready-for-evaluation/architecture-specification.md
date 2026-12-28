# System Architecture Specification — APEX and WebShop (HECHT)

Internal code CU-0976. Jira project CAH. Source snapshot: 2026-11-30.

**How to read this document**

- This is an as-is description plus the changes needed for open work. It is not a redesign.
- **Current** means built (Jira Done). **Planned** means open in Jira or listed in the Vision & Scope roadmap. **Proposed** marks an architect recommendation that HECHT has not confirmed.
- No source code was available. Internals come from Jira and the project context pack. "Unknown — to be confirmed" marks what no source establishes, and "inferred" marks a reading of indirect evidence.
- Licensing and permissions are out of scope. Dormant logic exists in APEX.

## Overview

The solution is two applications. **APEX** is a Windows desktop client with a local embedded store, an in-house calculation library (Proposal.dll) in a separate x86 process, and calls to HECHT services for recalculation, FLUO and order submission. **WebShop** is HECHT's web ordering application, which shares catalog, banner and accounts with APEX; its internal architecture is unknown. Open work fits into the existing structure: a second order target (Look4 through a WebShop proxy), a defined update strategy and one more measurement source (Pentacam).

## Context Diagram

```mermaid
graph TD
    User["Optician / service centre"]
    WebUser["HECHT customer"]
    Staff["HECHT staff"]
    APEX["APEX desktop"]
    Shop["WebShop"]
    Meas["Oculus / Bon"]
    Penta["Pentacam - planned"]
    Calc["HECHT calculation server"]
    Fluo["FLUO service"]
    Order["HECHT order microservice"]
    Look4["Look4 - planned"]
    Tech["Techlens catalog"]
    CustTool["HECHT customer tool"]
    CCC["CCC programme - backlog"]

    User --> APEX
    WebUser --> Shop
    Staff --> CustTool
    Meas --> APEX
    Penta -.-> APEX
    APEX --> Calc
    APEX --> Fluo
    APEX --> Order
    APEX -.-> Shop
    Shop -.-> Look4
    Tech --> APEX
    Shop --- APEX
    CustTool --- Shop
    CustTool --- APEX
    Shop -.-> CCC
```

Solid lines are current. Dotted lines are planned. Undirected lines are sharing or provisioning links whose mechanism is unknown. Proposal.dll is shipped with APEX and appears in the component view.

## Components

### APEX desktop

| Component | Responsibility | Technology | Why (basis and tradeoff) |
|---|---|---|---|
| UI shell | Home, Order Lens form, Warnings panel, orders table, Settings, EN/DE, dark mode | Inferred: Electron with an Angular-style front end (`preload.js` CAH-283, `.component.html` CAH-158, TypeScript CAH-274). Versions to be confirmed | Existing; keep |
| Application services | Sign-in, routing guard, form rules, validation, order handling | TypeScript (CAH-274, CAH-276). Process layout to be confirmed | Existing; keep |
| Local store | Accounts, catalog (articles, features, enumerations, materials, colours, back sides, delivery groups), saved order values, orders | Embedded database, no installation (CAH-14). Product unknown — to be confirmed | Works without a database server; data must be updated on each installation |
| Catalog loader | Populate the local store from the Techlens catalog | Parser (CAH-20). Runs at first launch (CAH-17); delivery of later updates unknown | Existing; load time grows with record count |
| Proposal host | Load Proposal.dll, pass current, previous and next values, return proposals, functions and errors | Separate x86 process, Koffi FFI (CAH-37) | Reuses HECHT calculation logic and isolates the x86 library; costs inter-process calls |
| Measurement import | Read cornea and eye-image data, launch arguments, extrapolation (15 points), write PatientExport.xml | Files, command line, TypeScript (CAH-196, CAH-261, CAH-276, CAH-291) | File-based exchange with no hardware control |
| BCS reader addon | Read `.bcs` content, including magnification | Command-line tool and addon (CAH-144, CAH-203) | Existing; keep |
| Visualization and fitting | Schematic and FLUO views, Fit lens window, position, scaling, presets | Includes a TearFilm addon (CAH-267). Rendering technology unknown — to be confirmed | Existing; keep |
| Order sender | Convert the order to XML and submit it | XML (CAH-58, CAH-59). Transport and authentication unknown — to be confirmed | Direct submission avoids a dependency on WebShop until cutover |
| Logger | Log file with run-time log level | CAH-204, CAH-171 | Local file only; support depends on the user sending it |
| Installer and updater | Single-file Windows installer, Terms and Conditions, cache cleanup, update logic | NSIS (CAH-191). Update behaviour unknown (CAH-280) | Existing; keep |

### WebShop

| Component | Responsibility | Technology | Why |
|---|---|---|---|
| WebShop application | Customer login, lens and care product ordering, reorder | Unknown — to be confirmed | Existing system; not redesigned |
| Shared content and publishing | Catalog, banner, account data shared with APEX; APEX version files with installer links (CAH-310) | Unknown — to be confirmed | Existing channel |
| Look4 proxy (**Planned**) | Accept APEX order XML over a trusted channel and forward it to Look4 (CAH-311, CAH-316) | Unknown — to be confirmed | Keeps the Look4 connection on the server side; APEX orders will depend on WebShop availability |

## Component Diagram

```mermaid
graph TD
    subgraph APEX["APEX desktop"]
        UI["UI shell"]
        App["Application services"]
        Store[("Local store")]
        Loader["Catalog loader"]
        Prop["Proposal host x86"]
        DLL["Proposal.dll"]
        Import["Measurement import"]
        BCS["BCS reader addon"]
        Vis["Visualization"]
        Sender["Order sender"]
        Log["Logger"]
        Upd["Installer / updater"]
    end
    subgraph Shop["WebShop"]
        Web["WebShop application"]
        Shared["Shared content"]
        Proxy["Look4 proxy - planned"]
    end
    Calc["HECHT calculation server"]
    Fluo["FLUO service"]
    Order["Order microservice"]
    Look4["Look4"]

    UI --> App
    App --> Store
    Loader --> Store
    App --> Prop
    Prop --> DLL
    App --> Import
    Import --> BCS
    App --> Vis
    Vis --> Calc
    Vis --> Fluo
    App --> Sender
    App --> Log
    Sender --> Order
    Sender -.-> Proxy
    Proxy -.-> Look4
    Web --> Shared
    Shared --- Loader
    Shared --- Upd
```

## Data Flow

Primary use case: fit and order a lens in APEX.

1. A measurement system produces data files; APEX is launched with the data path or reads the default path.
2. The user signs in; APEX checks the account and opens the Home page. Catalog data is read from the local store.
3. Each form change sends input values to Proposal.dll, which returns "Desired" values, options and functions.
4. Lens and eye point clouds are obtained from the HECHT calculation server and shown as a FLUO image; the schematic view is updated from form values.
5. Validation runs on the completed form. Errors disable Order.
6. The order is converted to XML, sent to the HECHT order microservice and listed in the orders table.

**Data held on the workstation:** account records, catalog, orders, measurement files, PatientExport.xml and logs. Which of these contain patient or personal data is to be confirmed (NFR-6).

**FLUO path, unresolved.** The Vision & Scope lists a FLUO service that turns a point cloud into an image. Jira shows point clouds coming from a HECHT server endpoint (CAH-43) and colour and scale work done in APEX (CAH-181, CAH-197, CAH-267), which suggests rendering may be local. The diagrams keep the two services as the Vision & Scope states them; confirm against the code.

## Key Flow Sequence Diagrams

### UC-1: Register as a HECHT customer

```mermaid
sequenceDiagram
    actor C as New customer
    actor H as HECHT staff
    participant T as HECHT customer tool
    participant R as User records
    C->>H: Email and ZIP code
    H->>T: Create customer
    T->>T: Generate customer number
    T->>R: Store number, ZIP, email
    H-->>C: Customer number
```

How the record reaches the APEX local store and WebShop is unknown (CAH-295).

### UC-2: Sign in to APEX

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local store
    U->>A: Customer number and ZIP code
    A->>S: Look up account
    S-->>A: Result
    alt Valid
        A->>S: Remember account
        A-->>U: Home page
    else Wrong credentials
        A-->>U: Notification, pages stay protected
    end
```

Local lookup is inferred from the accounts storage for base authentication (CAH-14, CAH-16).

### UC-3: Open APEX with measurement data

```mermaid
sequenceDiagram
    participant M as Oculus or Bon
    participant A as APEX
    participant I as Measurement import
    participant B as BCS reader
    M->>A: Write data files and launch with data path
    A->>I: Load from argument or default path
    I->>B: Read .bcs file
    B-->>I: Cornea data and magnification
    I-->>A: Cornea points and eye image width
    alt No client data
        A-->>A: Show Error 000
    else Patient data missing
        A-->>A: Show specific error
    end
```

### UC-4: Start a lens order

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local store
    U->>A: Enter spectacle refraction
    U->>A: Choose hard or soft category
    A->>S: Read catalog for lens type
    S-->>A: Lens families and options
    A-->>U: Order Lens page
```

### UC-5: Configure a lens

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local store
    participant P as Proposal host
    U->>A: Select side, family, back side
    A->>S: Read features and options
    A->>P: Current, previous and next values
    P-->>A: Desired values, options, functions
    A-->>U: Updated form
    U->>A: Material, colour, return, delivery date, commission
    A->>S: Save order values
```

### UC-6: Check and adjust the fit

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant P as Proposal host
    participant C as HECHT calculation server
    participant F as FLUO service
    U->>A: Change value or move lens
    A->>P: Recalculate
    P-->>A: Lens data
    A->>C: Request point clouds
    C-->>A: Lens and eye point clouds
    A->>F: Point cloud
    F-->>A: FLUO image
    A-->>U: Schematic and FLUO views
```

### UC-7: Resolve validation issues

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant P as Proposal host
    A->>P: Recalculate and validate
    P-->>A: Errors and warnings
    alt Errors
        A-->>U: Warnings panel, Order disabled
        U->>A: Correct highlighted fields
        A->>P: Validate again
        P-->>A: No errors
    else Warnings only
        A-->>U: Warnings panel, Order enabled
    end
```

### UC-8: Place an order (current path)

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local store
    participant O as Order microservice
    U->>A: Place order
    A->>A: Convert order to XML
    A->>O: Send order XML
    O-->>A: Response
    A->>S: Record order
    A-->>U: Orders table
```

Response contract, failure handling, resend and the point at which the order is recorded are unknown (CAH-309).

### UC-9: Manage orders

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local store
    participant O as Order microservice
    U->>A: Open Orders
    A->>S: Read orders
    S-->>A: Orders
    U->>A: Send orders
    A->>O: Order XML
    A->>S: Mark as sent
    A-->>U: ALL tab
    opt Delete
        U->>A: Delete icon
        A->>S: Remove order
    end
```

### UC-10: Adjust settings

```mermaid
sequenceDiagram
    actor U as APEX user
    participant A as APEX
    participant S as Local settings
    participant L as Logger
    U->>A: Language or theme
    A->>S: Save preference
    A-->>U: Updated UI and version info
    opt Support
        U->>A: Change log level
        A->>L: Apply at run time
    end
```

Where settings are persisted is to be confirmed.

### UC-11: Install APEX

```mermaid
sequenceDiagram
    actor C as Customer
    participant W as WebShop
    participant I as APEX installer
    participant PC as Workstation
    C->>W: Get installer link
    W-->>C: Signed installer
    C->>I: Run
    I-->>C: Terms and Conditions EN or DE
    C->>I: Accept and choose path
    I->>PC: Clear old cache folders
    I->>PC: Install APEX
```

WebShop publishes version files with installer links (CAH-310). That customers download from there is inferred.

### UC-12: Reorder a lens in WebShop (thinly documented)

```mermaid
sequenceDiagram
    actor C as HECHT customer
    participant W as WebShop
    participant H as HECHT order processing
    C->>W: Sign in
    C->>W: Select earlier order
    W-->>C: Lens parameter fields
    C->>W: Submit
    W->>H: Order XML
```

Only the display of parameter fields is confirmed (CAH-209). The receiving system is unknown.

## Changes for Open Work

### 1. Order path: direct now, Look4 next (CAH-316, CAH-311)

| Area | Change |
|---|---|
| Order sender | Add the Look4 path in the parallel beta branch. Regular builds keep the direct path until cutover |
| WebShop | Add an endpoint that accepts APEX order XML and forwards it to Look4 |
| Security | Define authentication and transport protection for APEX to WebShop (CAH-311). No secrets in documentation; storage of any credential on the workstation to be decided |
| Reliability | Keep the order as unsent until submission is confirmed, so it can be resent (CAH-311, CAH-309). Retry rules to be confirmed |
| Cutover | **Proposed:** merge the branch, switch the target and retire the direct path once HECHT approves; keep the order XML unchanged if Look4 accepts it |

```mermaid
sequenceDiagram
    participant A as APEX beta build
    participant W as WebShop proxy
    participant L as Look4
    A->>W: Order XML over trusted channel
    W->>L: Forward order
    alt Accepted
        L-->>W: Confirmation
        W-->>A: Sent
    else Failed or unreachable
        W-->>A: Error
        A->>A: Keep order for resend
    end
```

The response behaviour shown is proposed. The Look4 contract and the handling of duplicate submissions are to be confirmed. A resend must not create a second order.

### 2. Updates and version control (CAH-286)

The ticket covers accounts, lenses, banner and files. CAH-295 (account validation) and CAH-296 (banner data) are done; update logic exists (CAH-280) but is not described. Figma has a system updating flow whose content was not extracted.

**Proposed**, to be confirmed against the existing logic:

- Reuse the WebShop version-file publication (CAH-310) as the single place APEX checks for new versions. No separate update server.
- Version data items (accounts, catalog, banner) independently of the application, so that a catalog change does not require a new installer. If HECHT releases rarely, shipping data inside the installer is the cheaper option and needs no runtime download.
- Preserve orders, settings and saved work across updates. The current installer clears cache folders in `%appdata%` (CAH-143); confirm what those folders contain.
- Sign every delivered binary and installer (CAH-303).

```mermaid
sequenceDiagram
    participant A as APEX
    participant W as WebShop version files
    A->>W: Read current versions
    W-->>A: Versions and links
    opt Newer item available
        A->>W: Download
        W-->>A: Package or data
        A->>A: Apply, keep user data
    end
```

Trigger, user consent, offline behaviour and rollback are to be confirmed.

### 3. Pentacam as an additional measurement source (CAH-92, CAH-277)

- Add Pentacam reading inside Measurement import and map it to the same internal cornea structure used for Oculus and Bon. Extrapolation, Proposal.dll calls and visualization stay unchanged if the mapping is complete.
- Select the measurement system with the planned command-line System parameter (CAH-277).
- To be confirmed: file format, point density, coordinate system, eye-image and magnification data.

```mermaid
sequenceDiagram
    participant M as Pentacam
    participant A as APEX
    participant I as Measurement import
    M->>A: Launch with data path and system
    A->>I: Load Pentacam data
    I->>I: Map to common cornea structure
    I-->>A: Cornea data
```

### 4. Other open items with architectural effect

| Item | Effect |
|---|---|
| Field validation (CAH-182, CAH-183, CAH-187) | UI and application services only |
| Installer signature and publisher (CAH-285, CAH-304) | Release pipeline only; CAH-285 blocks release |
| Second launch and blank screen (CAH-312, CAH-317) | Detect the running instance, close it and reopen with new data, warning on data-entry pages. The first instance locks the local store |
| Visualization and back-end logging (CAH-189) | Built as an addon to the logger |
| Personal-data deletion (CAH-95, FR-48) | Settings button and local cleanup. Coverage of WebShop and HECHT systems is to be confirmed. CAH-95 delivers database cleanup with the next release |
| Saved Drafts (no ticket) | **Proposed:** store drafts in the existing local store |
| Compare Screen (no ticket) | **Proposed:** reuse the calculation and visualization components per lens family; no new service |
| Five languages (CAH-315) | Translation resources only |
| WebShop duplicate submissions (CAH-231, CAH-254) | Idempotent submit endpoint, as the ticket states |
| CCC integration and document archive (CAH-251, CAH-253) | New WebShop integrations; source systems and interfaces unknown, not designed here |

## Integrations

| System | Protocol/Method | Data Exchanged | Notes |
|---|---|---|---|
| Oculus | Files and launch arguments | Cornea points, eye image information | Current |
| Bon | Files (inferred) | Eye image width; other data unconfirmed | Current |
| BCS reader | Command-line tool and addon | `.bcs` content, magnification | Current |
| Proposal.dll | Native library call through Koffi in an x86 process | Lens and input values, results, functions, errors | Current. New functions need an updated DLL (CAH-289) |
| HECHT calculation server | HTTP GET endpoint (CAH-43); authentication unknown | Lens and eye point clouds | Current |
| FLUO service | Unknown — to be confirmed | Point cloud, FLUO image | Current per Vision & Scope; see Data Flow |
| HECHT order microservice | Unknown — to be confirmed | Order XML | Current baseline |
| Techlens catalog | Catalog parsed into local store; delivery method unknown | Articles, features, related data | Current |
| WebShop | Unknown — to be confirmed | Catalog, banner, accounts, version files | Current |
| HECHT customer tool | Unknown — to be confirmed | Customer number, ZIP, email | Current; used by HECHT staff |
| Look4 through WebShop proxy | Unknown — authentication and protection open | Order XML | **Planned** |
| Pentacam | Unknown — to be confirmed | Cornea data | **Planned**, in progress |
| CCC programme | Unknown — to be confirmed | Numbers, lenses, contracts, pricing | **Backlog**, WebShop |

## Non-Functional Requirements Mapping

No numeric targets exist. All targets are **to be confirmed**, and no capacity or high-availability design is assumed.

| NFR | How the architecture addresses it | Gap |
|---|---|---|
| NFR-1 Fitting responsiveness | Local Proposal.dll and local catalog; optimized call sequence (CAH-105) | Remote calculation and FLUO calls add network latency; target to be confirmed |
| NFR-2 First-launch time | One-time population of the local store | Grows with catalog size; target to be confirmed |
| NFR-3 Dependencies | Sign-in and catalog are local | Behaviour when the calculation, FLUO or order service is unreachable is unknown. **Proposed minimum:** clear message, form state kept, order kept for resend |
| NFR-4 Footprint | Embedded store without installation | Installer is Windows only |
| NFR-5 Integrity | Each binary signed, installer signed, signatures and timestamps verified (CAH-303) | Publisher issue open (CAH-285) |
| NFR-6 No sensitive patient data | No server-side patient store is introduced | APEX processes measurement files, writes PatientExport.xml and logs; contents and retention to be confirmed |
| NFR-7 Deletion on request | CAH-95 change | Not built; data inventory needed first |
| NFR-8 No credentials in documentation | None recorded here | — |
| NFR-9 Operational tool | No medical records or patient identity features | — |

**Scale assumption:** order and user volumes are not stated. The current design is assumed sufficient, and no sizing changes are proposed.

## Deployment View

```mermaid
graph TD
    subgraph Customer["Customer workstation - Windows"]
        APEX["APEX main app"]
        X86["Proposal.dll x86 process"]
        DB[("Local store")]
        Files["Measurement files and logs"]
        MeasSW["Measurement software"]
    end
    subgraph Hecht["HECHT environment - hosting unknown"]
        Calc["Calculation server"]
        Fluo["FLUO service"]
        Order["Order microservice"]
        Shop["WebShop"]
        Look4["Look4"]
    end
    subgraph Release["Release process"]
        Build["Development build ZIP"]
        Sign["HECHT signing script"]
        Inst["Signed installer"]
    end

    MeasSW --> Files
    Files --> APEX
    APEX --> X86
    APEX --> DB
    APEX --> Calc
    APEX --> Fluo
    APEX --> Order
    APEX -.-> Shop
    Shop -.-> Look4
    Build --> Sign
    Sign --> Inst
    Inst --> Shop
    Inst --> APEX
```

Environments, server hosting, network boundaries and CI tooling are unknown — to be confirmed. The hosting location of Look4 is also unknown. The release process follows CAH-303: binaries delivered as a ZIP, HECHT runs the signing script, the installer is built and signed afterwards.

## Key Architectural Decisions & Tradeoffs

Existing decisions are reconstructed from Jira; no decision records exist.

- **Desktop client with local store (existing):** keeps catalog and sign-in local and integrates with measurement software. Gives up central data control: catalog, account and software updates must reach every installation, and deletion requests are harder to honour.
- **Proposal.dll in a separate x86 process (existing):** reuses HECHT calculation logic without rewriting it. Ties APEX to Windows and to HECHT's DLL release cycle.
- **Server-side recalculation and FLUO (existing):** keeps that logic with HECHT. Fitting depends on network and service availability.
- **Direct order submission now (existing):** fewer hops. APEX depends on the microservice interface.
- **Look4 through a WebShop proxy (planned, not final):** one server-side connection to Look4 and a trusted channel. Adds WebShop as a failure point for APEX orders.
- **Parallel beta branch for Look4 (CAH-316):** protects regular builds. Requires merging fixes into two branches; keep the branch short-lived.
- **Updates through the existing WebShop publication (proposed):** no new infrastructure. WebShop availability then affects update checks.
- **Pentacam as one more reader in the existing import (proposed):** smallest change. A generic plug-in framework is not justified for three sources.

## Cost & Complexity Notes

The changes add one WebShop endpoint, one measurement reader and an update rule on an existing publication channel. Rebuilding APEX as a web system, as the stale 2024 Confluence pages describe, or adding a separate update or integration server would add hosting and migration cost that no requirement calls for.

## Unknowns and Conflicts to Confirm

1. FLUO image generation: remote FLUO service or rendering inside APEX.
2. How accounts, catalog and banner are shared between WebShop, HECHT tools and APEX. The stale Confluence database page says the local database synchronizes with WebShop; this is not confirmed.
3. Whether each installation holds the full customer account list. The stale Confluence data model records 8,323 accounts. If so, this affects security and deletion (FR-48).
4. Order microservice and Look4 contracts, authentication, confirmation, failure and resend. CAH-316 is not final.
5. Whether a draft order status already exists (CAH-309), since saved Drafts is listed as planned.
6. Existing update behaviour (CAH-280) and the contents of the cleared cache folders.
7. Patient data held in measurement files, PatientExport.xml, the local store and logs, against NFR-6.
8. Technology of the local store, the rendering layer and the whole of WebShop.
9. Offline behaviour and all numeric targets.
