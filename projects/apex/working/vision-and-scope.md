# Vision and Scope — APEX and WebShop (HECHT)

Internal code CU-0976. Jira project CAH. Source snapshot: 2026-11-30.

**How to read this document**

- Requirements describe what is built (Jira status Done). There are two exceptions: personal-data deletion (FR-48), which is required and **not yet built**, and FR-49, which is current behaviour taken from the open ticket CAH-250.
- Everything else that is open in Jira appears only in the [Roadmap](#roadmap), except CAH-96, noted under Out of Scope.
- "CAH-n" is the Jira key that supports a statement. Statements without a key come from the project context pack or the confirmed Q&A.
- "Unconfirmed" marks a point that no source establishes.
- Jira overrides Confluence, specs and Figma where they disagree.

## Purpose

HECHT Contactlinsen's customers need to fit contact lenses against real corneal measurements and order them from HECHT. APEX is a desktop application in which opticians and service centres fit a lens iteratively, check the fit with schematic and fluorescein-style (FLUO) visualization, and send the order to HECHT. WebShop is HECHT's web ordering shop for its customers; it shares the catalog, banner and accounts with APEX.

## Scope & Boundaries

### In Scope

**APEX (desktop application)**
- Sign-in with customer number and ZIP code.
- Home page, spectacle refraction entry, and hard and soft lens ordering.
- Local catalog and account data.
- Lens proposals through Proposal.dll.
- Schematic and FLUO visualization and lens fitting.
- Order validation, order XML, direct submission to the HECHT microservice, and the orders table.
- Measurement data from Oculus and Bon.
- Settings, English and German user interface, dark mode, logging.
- Windows installer and code signing.
- A GDPR-style personal-data deletion requirement and data-handling rules.

**WebShop (web application)**
- Web ordering for HECHT customers, as far as the sources show it. **The sources are thin:** they contain no WebShop specification. Evidence is a few completed tickets and the CAH-205 customer-feedback backlog.
- Catalog, banner and accounts shared with APEX.

**Both products**
- A phased roadmap of all open Jira items, except CAH-96, noted under Out of Scope.

### Out of Scope

- Licensing and permissions, including CAH-96 (user roles and permissions, backlog): dormant logic exists in APEX, and it is not specified here.
- For APEX: measurement hardware control, manufacturing or lab workflows, ERP or inventory, payments, patient identity or medical records, cloud order lifecycle, medical-device functionality (APEX is positioned as an operational tool).
- Demo mode, which was removed (CAH-88).
- The fitter field and desired geometry, which were removed (CAH-150, CAH-174).
- Manual order download as the hand-off method, which Jira has superseded.
- The cloud web architecture and customer-form features in the 2024 Confluence pages (stale).

## Business Requirements

- BR-1: APEX SHALL let opticians and service centres fit contact lenses against corneal measurement data and order them from HECHT.
- BR-2: The products SHALL restrict ordering to registered HECHT customers identified by a customer number (CAH-18, CAH-21).
- BR-3: APEX SHALL use the HECHT lens catalog and HECHT calculation logic to determine which lens parameters are offered and valid (CAH-20, CAH-37, CAH-113).
- BR-4: APEX SHALL prevent an order that has validation errors from being placed (CAH-186).
- BR-5: APEX orders SHALL reach HECHT electronically as order XML (CAH-58, CAH-59).
- BR-6: WebShop SHALL provide web ordering for HECHT customers, using the catalog, banner and accounts it shares with APEX.
- BR-7: APEX SHALL allow a user to request deletion of their personal data (CAH-95; **not yet built**).

## Functional Requirements

Requirements apply to APEX unless marked **[WebShop]** or **[Both]**.

### Accounts and sign-in
- FR-1: The system SHALL authenticate a user with customer number and ZIP code (CAH-18).
- FR-2: The system SHALL notify the user of wrong credentials in the same way as the WebShop does (CAH-77, CAH-149).
- FR-3: The system SHALL require authentication before navigating to protected pages (CAH-180) and SHALL remember the logged-in account (CAH-101).
- FR-4: The system SHALL allow one user to assign different customer numbers to orders (CAH-60).
- FR-5: **[Both]** A new customer SHALL be registered by HECHT: the customer gives HECHT an email and ZIP code, HECHT generates a unique customer number in its internal tool, and a user record (customer number, ZIP, email) is created (CAH-21). New accounts are validated for WebShop and APEX (CAH-295).

### Home page
- FR-6: After sign-in the system SHALL show a Home page with logo, window controls, Settings, language selector, spectacle refraction inputs, Soft lenses, Hard lenses and Orders buttons, advertising banner and Contact us footer (CAH-8, CAH-9, CAH-10, CAH-12, CAH-31).
- FR-7: The Hard and Soft lens buttons SHALL offer lens categories on hover. Hard lenses: Ortho-K, Multifocal, Monofocal, Keratoconus, Quadro. Soft lenses: a list that includes Monofocal; the full list is not recorded (CAH-30).
- FR-8: **[Both]** The system SHALL show HECHT banner content with a redirect link (CAH-293, CAH-294, CAH-296).

### Catalog and local data
- FR-9: The system SHALL keep accounts and catalog data (articles, features, feature enumerations, materials, colours, back sides, delivery groups) in a local embedded store that needs no separate installation (CAH-14, CAH-16, CAH-24 to CAH-28, CAH-53).
- FR-10: The system SHALL populate the catalog from the Techlens catalog (CAH-20).
- FR-11: **[Both]** Updated HECHT catalogs SHALL be published to APEX and WebShop (CAH-83, CAH-111, CAH-130). The publication process is not documented.

### Order Lens form
- FR-12: The system SHALL provide an Order Lens page, in hard and soft variants, with lens side, back side, lens family, material, colour, additional options, return option, delivery date and commission (CAH-13, CAH-22, CAH-23, CAH-113).
- FR-13: Lens type SHALL come from the Home page selection, lens side values from Proposal.dll, and the back-side list SHALL contain only designs available in the selected lens family (CAH-113).
- FR-14: "Desired" values SHALL be set only from the latest Proposal.dll response and SHALL be cleared when the lens family changes (CAH-74).
- FR-15: The system SHALL open additional options when the Proposal response contains optional values (CAH-163) and SHALL clear all of them when the user unchecks the option (CAH-198).
- FR-16: The system SHALL support "Enum" and "Fixed" catalog feature types (CAH-52) and dynamic slider ranges (CAH-201).
- FR-17: The Aflm field SHALL always be disabled and SHALL start empty, not 0 (CAH-147, CAH-159, CAH-86).
- FR-18: The system SHALL label the former "Vd" field HSA (CAH-81) and SHALL disable Ortho-K when HSA is outside its limits (CAH-179).
- FR-19: The system SHALL provide function buttons on the form that apply Proposal.dll functions such as switching between toric and spherical (CAH-89, CAH-278).
- FR-20: The system SHALL save order values for previews (CAH-102) and SHALL copy the FLUO state when an order is duplicated (CAH-108).

### Calculation and measurement data
- FR-21: The system SHALL obtain lens proposals from Proposal.dll (CAH-37) and SHALL pass previous and next input values to it, including on back-side change (CAH-80, CAH-127).
- FR-22: The system SHALL handle Proposal.dll errors without crashing, including on back-side and lens-family switches (CAH-73, CAH-104).
- FR-23: The system SHALL take corneal measurement data from Oculus and Bon. The sources show Bon support mainly through eye-image width detection (CAH-262, CAH-263); the full Bon data path is unconfirmed.
- FR-24: The system SHALL integrate a BCS reader through a command-line tool and addon (CAH-139, CAH-144, CAH-203).
- FR-25: The system SHALL accept command-line arguments, including the measurement data (TOPO) path (CAH-196); the default data path SHALL be the location of the application executable (CAH-169).
- FR-26: The system SHALL extrapolate cornea data (CAH-273 to CAH-276) and SHALL use 15 cornea points (CAH-291).
- FR-27: The system SHALL show a specific error when patient data is missing (CAH-302) and "Error 000" when no client data is available from the topographer (CAH-288).

### Visualization and fitting
- FR-28: The system SHALL show a schematic visualization of the lens for the selected lens family and SHALL update it when form values change (CAH-29, CAH-63).
- FR-29: APEX SHALL render the FLUO visualization inside the application from lens and eye point clouds returned by the HECHT calculation server, and SHALL update it when form values change (CAH-36, CAH-43, CAH-44, CAH-64).
- FR-30: The system SHALL keep FLUO disabled until all required fields are filled (CAH-90).
- FR-31: The user SHALL be able to switch between FLUO and VISUAL views (CAH-45) and use a combined view that reflects position and rotation changes (CAH-69).
- FR-32: The system SHALL provide a Fit lens window with fitting preview tabs and a screenshot of the actual lens (CAH-46, CAH-47, CAH-72).
- FR-33: The system SHALL redraw the image when the lens is repositioned (x, y in millimetres) or rotated (CAH-67, CAH-68). Rotation is disabled at the Proposal.dll communication layer (CAH-155).
- FR-34: The system SHALL provide a FLUO preset panel and a colour scale (CAH-271, CAH-178).
- FR-35: The system SHALL scale the visualization using the magnification factor from the .bcs file, eye-image width and application scale, and SHALL write PixelsPerMillimeter to PatientExport.xml (CAH-259 to CAH-267, CAH-281).

### Validation
- FR-36: After the required fields are completed, the system SHALL run proposal recalculation and validation to decide whether ordering is allowed (CAH-184).
- FR-37: The system SHALL show validation issues in a right-side Warnings panel that replaces the FLUO area, with a header information bar (CAH-185).
- FR-38: With at least one error the system SHALL disable Order, highlight the error fields and keep the panel open. With warnings only, Order SHALL stay enabled (CAH-186).

### Orders
- FR-39: Placing an order SHALL store it unsent in the orders table. When the user sends it from the orders table, the system SHALL send the order XML (CAH-58) directly to the HECHT order microservice (CAH-59, CAH-287, CAH-316). This is the current baseline; Look4 is on the roadmap.
- FR-40: The system SHALL provide an orders table with a Return column and Delete as its only action icon (CAH-65, CAH-166, CAH-167).
- FR-41: After sending orders, the system SHALL switch to the "ALL" tab, and sent orders SHALL NOT reappear as unsent (CAH-287; the ticket notes that its status may need manual verification).

### Settings, language, logging
- FR-42: The system SHALL provide a Settings page with user settings and application version information (CAH-32, CAH-48, CAH-93, CAH-146).
- FR-43: The user interface SHALL be available in English and German (CAH-42, CAH-82, CAH-270).
- FR-44: The system SHALL provide a dark mode (CAH-49, CAH-50).
- FR-45: The system SHALL write a log file with a log level that can be changed at run time (CAH-98, CAH-171, CAH-204).

### Installation and release
- FR-46: The system SHALL be delivered as a single-file Windows installer with an install screen showing Terms and Conditions in English and German, a custom installation path, and cleanup of %appdata% cache folders on a new installation (CAH-142, CAH-143, CAH-152, CAH-175, CAH-191). The binary name is rad2kon.exe (CAH-145). Application update logic exists (CAH-280); its behaviour is not described.
- FR-47: Each Windows binary SHALL be signed separately, the installer built and signed afterwards, and signatures and timestamps verified (CAH-303). The installer signature and publisher issue is still an open release blocker (CAH-285).

### Personal data
- FR-48: **NOT YET BUILT (CAH-95, Backlog).** The system SHALL let a user request deletion of their personal data and SHALL remove that data. CAH-95 specifies only a Delete button in APEX Settings, with database cleanup delivered in the next version release. Still to be confirmed: which data is deleted (local store, HECHT systems), what happens to order history, and the response period.

### WebShop, as built
- FR-49: **[WebShop]** The system SHALL authenticate a customer with customer number and a second secret credential (current behaviour, taken from open ticket CAH-250, Backlog).
- FR-50: **[WebShop]** On reorder, the system SHALL show the lens parameter fields (CAH-209).
- FR-51: **[WebShop]** The system SHALL let customers filter care products (CAH-211).
- FR-52: **[WebShop]** The system SHALL support ordering Ease soft lenses (CAH-134; the change itself is not described).
- FR-53: **[WebShop]** The system SHALL publish APEX version files with installer links (CAH-310).

**Existing WebShop capabilities inferred from open feedback tickets (unconfirmed, not requirements):** order overview and history with reorder and copy, cart, lens parameter form, trial lens and overrefraction, returns with return labels, care products, and a credit check (CAH-205 children). Their intended behaviour needs its own discovery before they can be specified.

## Non-Functional Requirements

No source contains numeric targets. Response time, availability, capacity and recovery targets are **to be confirmed**.

- NFR-1 (Performance): Fitting recalculation and FLUO refresh SHALL be responsive enough for interactive use; Proposal.dll call sequences are optimized for this (CAH-105). Target: to be confirmed.
- NFR-2 (Performance): First-launch data population time SHALL be kept low; it grows with catalog record count (CAH-17). Target: to be confirmed.
- NFR-3 (Dependencies): Fitting depends on Proposal.dll and the HECHT recalculation service, so their availability matters. APEX behaviour when offline or when a service is unavailable: to be confirmed.
- NFR-4 (Footprint): The local data store SHALL need no installation, be cross-platform and be light on memory (CAH-14). The delivered installer is for Windows.
- NFR-5 (Integrity): Windows binaries and the installer SHALL be code-signed and timestamped (CAH-303).
- NFR-6 (Data handling): APEX SHALL NOT store sensitive patient data, patient identity or medical records. APEX does process patient data from measurement systems (CAH-261, CAH-302), so the exact data held, its retention and its appearance in logs: to be confirmed.
- NFR-7 (Data handling): Personal data held for APEX SHALL be deletable on request (FR-48; not yet built).
- NFR-9 (Positioning): APEX SHALL be positioned as an operational tool, not medical software.

## Modules

**APEX**
- Accounts and sign-in: authenticate and remember the customer.
- Home and navigation: entry point, refraction input, lens category choice, banner.
- Catalog and local storage: embedded store of HECHT catalog and account data.
- Order Lens form: lens parameter entry and options.
- Calculation: Proposal.dll communication and cornea data processing.
- Measurement integration: Oculus and Bon data, BCS reader, launch arguments.
- Visualization and fitting: schematic and FLUO views, fitting, magnification.
- Validation: field and proposal validation, Warnings panel.
- Orders: order XML, submission, orders table.
- Settings and localization: settings, languages, dark mode, logging.
- Installer and release: packaging, signing, updates.

**WebShop** (module boundaries are not documented; this list reflects only the evidence)
- Accounts and sign-in: customer login.
- Ordering: lens and care product ordering, reorder.
- Shared content: catalog, banner, APEX installer links.

## Use Cases

### UC-1: Register as a HECHT customer
**Description:** As a new customer, when I need access to APEX or WebShop, then HECHT creates my customer number, so that I can sign in and order.
**Roles:** New customer, HECHT
**Pre-conditions:** The customer has no customer number.
**Main scenario:**
1. The customer gives HECHT an email address and ZIP code.
2. HECHT generates a unique customer number in its internal tool.
3. A user record with customer number, ZIP and email is created.
**Alternative scenario:**
1. None documented.
**Post-conditions:** The customer can be authenticated.
**Assumptions:** Registration happens outside both applications.

### UC-2: Sign in to APEX
**Description:** As an optician or service centre user, when I start APEX, then I sign in with my customer number and ZIP code, so that I can order under my account.
**Roles:** APEX user
**Pre-conditions:** APEX is installed and the account is known to it.
**Main scenario:**
1. The user enters customer number and ZIP code.
2. The system authenticates the user.
3. The system shows the Home page and remembers the account.
**Alternative scenario:**
1. Wrong credentials: the system notifies the user and does not open protected pages.
2. A remembered account: the user does not have to enter the details again.
**Post-conditions:** The user is signed in.

### UC-3: Open APEX with measurement data
**Description:** As a fitter using a measurement system, when I open APEX with a measured eye, then APEX loads the measurement data, so that I can fit a lens to that cornea.
**Roles:** APEX user, measurement system (Oculus or Bon)
**Pre-conditions:** Measurement data is available at the data path.
**Main scenario:**
1. APEX is started with the data path as a command-line argument, or uses the default path.
2. APEX reads the cornea data and eye image information.
3. The data is available for calculation and visualization.
**Alternative scenario:**
1. No client data is available: the system shows "Error 000".
2. Patient data is missing: the system shows a specific error.
**Post-conditions:** Measurement data is loaded.
**Assumptions:** Intermittent blank screens on launch and second-launch behaviour are open defects and changes (CAH-312, CAH-317).

### UC-4: Start a lens order
**Description:** As an APEX user, when I choose a lens category on the Home page, then the Order Lens page opens for that category, so that I can configure the right kind of lens.
**Roles:** APEX user
**Pre-conditions:** The user is signed in and has completed the required Settings and Home inputs.
**Main scenario:**
1. The user enters spectacle refraction values.
2. The user hovers over Hard lenses or Soft lenses and selects a category.
3. The system opens the hard or soft Order Lens page.
**Alternative scenario:**
1. The user opens the Orders table instead.
**Post-conditions:** The Order Lens page is open with the lens type set.

### UC-5: Configure a lens
**Description:** As an APEX user, when I select a lens family and parameters, then APEX returns a calculated proposal, so that I can order a lens that fits.
**Roles:** APEX user, Proposal.dll
**Pre-conditions:** The Order Lens page is open.
**Main scenario:**
1. The user selects lens side, lens family and back side.
2. The system obtains a proposal from Proposal.dll and fills "Desired" values.
3. The user selects material, colour and additional options.
4. The user sets the return option, delivery date and commission.
**Alternative scenario:**
1. The user changes the lens family: "Desired" values are cleared and recalculated.
2. The user applies a function button to change the proposal.
3. HSA is outside its limits: Ortho-K is disabled.
**Post-conditions:** A complete lens configuration is ready for validation.

### UC-6: Check and adjust the fit
**Description:** As an APEX user, when the required fields are filled, then APEX shows schematic and FLUO views, so that I can judge and adjust the fit before ordering.
**Roles:** APEX user, HECHT calculation server
**Pre-conditions:** Required fields are filled and measurement data is loaded.
**Main scenario:**
1. The system shows the FLUO visualization.
2. The user switches between FLUO and VISUAL views.
3. The user opens the Fit lens window and repositions the lens.
4. The system redraws the image.
**Alternative scenario:**
1. The user changes a form value or lens family: the visualizations update.
2. Required fields are incomplete: FLUO stays disabled.
**Post-conditions:** The chosen configuration reflects the user's adjustments.

### UC-7: Resolve validation issues
**Description:** As an APEX user, when the configuration has errors or warnings, then APEX lists them, so that I do not send an invalid order.
**Roles:** APEX user
**Pre-conditions:** Required fields are completed.
**Main scenario:**
1. The system recalculates and validates the proposal.
2. The system shows the Warnings panel and header information bar, and disables Order.
3. The user corrects the highlighted fields.
4. The system validates again and enables Order when no error remains.
**Alternative scenario:**
1. Warnings only: Order stays enabled and the user may proceed.
**Post-conditions:** No blocking error remains.

### UC-8: Place an order
**Description:** As an APEX user, when I place a valid lens configuration, then the order is stored unsent in the orders table, so that I can send it to HECHT.
**Roles:** APEX user
**Pre-conditions:** The configuration has no errors.
**Main scenario:**
1. The user places the order.
2. The system stores it unsent.
3. The order appears in the orders table.
**Alternative scenario:**
1. None documented.
**Post-conditions:** The order is stored unsent in the orders table.

### UC-9: Manage orders
**Description:** As an APEX user, when I open Orders, then I see my orders, so that I can send, follow and clean up what I have created.
**Roles:** APEX user, HECHT order microservice
**Pre-conditions:** The user is signed in.
**Main scenario:**
1. The user selects Orders on the Home page.
2. The system shows the orders table with a Return column.
3. The user sends orders.
4. The system sends the order XML to the HECHT order microservice.
5. The system switches to the "ALL" tab.
**Alternative scenario:**
1. The user deletes an order with the Delete icon.
2. Failure handling and resend are not documented (see CAH-309, CAH-311).
**Post-conditions:** The table reflects the current orders, and HECHT has received the XML of the sent orders.

### UC-10: Adjust settings
**Description:** As an APEX user, when I open Settings or the language selector, then I can change preferences, so that APEX suits my way of working.
**Roles:** APEX user
**Pre-conditions:** The user is signed in.
**Main scenario:**
1. The user selects English or German.
2. The user changes preferences such as theme.
3. The user views the application version.
**Alternative scenario:**
1. For support purposes, the log level is changed.
**Post-conditions:** The preferences apply.

### UC-11: Install APEX
**Description:** As a customer, when I run the APEX installer, then APEX is installed, so that I can use it on my workstation.
**Roles:** Customer
**Pre-conditions:** The customer has the installer.
**Main scenario:**
1. The customer runs the installer.
2. The installer shows the Terms and Conditions in English or German.
3. The customer accepts the installation path or chooses another.
4. The installer clears old cache folders and installs APEX.
**Alternative scenario:**
1. None documented. The signature and publisher issue (CAH-285) is open.
**Post-conditions:** APEX is installed.

### UC-12: Reorder a lens in WebShop (thinly documented)
**Description:** As a HECHT customer, when I reorder a lens in WebShop, then its parameter fields are shown, so that I can place the order again.
**Roles:** HECHT customer
**Pre-conditions:** The customer is signed in and has an earlier order.
**Main scenario:**
1. The customer selects an earlier order to reorder.
2. WebShop shows the lens parameter fields.
3. The customer submits the order.
**Alternative scenario:**
1. None documented. Known defects are in the roadmap.
**Post-conditions:** A new order is submitted.
**Assumptions:** Steps 1 and 3 are inferred from feedback tickets and are unconfirmed. Only step 2 is supported by a completed ticket (CAH-209).

## User Flows

### APEX lens order (main flow)
1. Start APEX, with measurement data where available.
2. Sign in, or use the remembered account.
3. Enter spectacle refraction on the Home page and choose a hard or soft lens category.
4. Select lens side, lens family, back side, material, colour and options.
5. Review the proposal, schematic view and FLUO view; adjust the fit.
6. Pass validation.
7. Place the order; it is stored unsent in the orders table.
8. Send it from the orders table; APEX sends the XML to the HECHT microservice.

### APEX order with blocking errors (alternative flow)
1. Complete the required fields.
2. Validation finds at least one error; Order is disabled.
3. Correct the highlighted fields.
4. Validation passes; continue at step 7 of the main flow.

### APEX order with warnings only (alternative flow)
1. Validation returns warnings but no errors.
2. Review the warnings.
3. Continue at step 7 of the main flow.

### APEX iterative fitting (alternative flow)
1. Change the lens family or move the lens.
2. APEX recalculates through Proposal.dll and the HECHT calculation server.
3. APEX refreshes the visualizations.
4. Repeat until the fit is acceptable.

### WebShop reorder (main flow, unconfirmed except where noted)
1. Sign in with customer number and the second secret credential (CAH-250).
2. Choose an earlier order.
3. Review the parameter fields (CAH-209).
4. Submit the order.

## Presumed Architecture Direction

There are two applications: the APEX desktop application and the WebShop web application, which share the catalog, banner and accounts. How that sharing works technically is not documented. APEX is a standalone Windows desktop client with a local embedded store. It loads Proposal.dll in a separate x86 process (CAH-37), calls the HECHT calculation server, renders the FLUO image in the app, and sends order XML directly to a HECHT microservice. Planned changes are the Look4 order path through a WebShop proxy, a version and update strategy, and Pentacam support. The architect should document the as-is state from Jira and the project context pack (no source code was available) and then the changes; the 2024 Confluence cloud architecture is stale and should not be used. WebShop internals are not described by any source.

## Required Integrations

| System/API | Why it is needed | Data crossing the boundary | Status |
|---|---|---|---|
| Oculus | Corneal measurement | Cornea points, eye image information | Current |
| Bon | Corneal measurement | Eye image width; other data unconfirmed | Current |
| BCS reader (CLI/addon) | Read measurement files | .bcs content, including magnification | Current |
| Proposal.dll (HECHT) | Lens proposals and functions | Lens and input values, proposal results, errors | Current |
| HECHT calculation server | Recalculated lens surface | Lens and eye point clouds | Current |
| HECHT order microservice | Order submission | Order XML | Current |
| Techlens catalog | Lens catalog source | Articles, features, related catalog data | Current |
| WebShop | Shared content and accounts | Catalog, banner, accounts; mechanism unconfirmed | Current |
| HECHT internal customer tool | Customer registration | Customer number, ZIP, email | Current |
| Look4 via WebShop proxy | Target order path | Order XML; authentication and protection open | Planned (CAH-311, CAH-316) |
| Pentacam | Additional measurement source | Cornea data | In progress (CAH-92) |
| CCC programme | CCC lens handling | Numbers, lenses, contracts, pricing | Backlog (CAH-251) |

## Roadmap

The phases below are a **BA proposal** based on Jira status and ticket type. HECHT has not confirmed them, and no source gives dates or priorities. APEX and WebShop are separate tracks; their phase numbers do not imply an order between the products. "IP" means In Progress; all other items are Backlog or, where stated, have no ticket.

### APEX

**Phase A1 — Release blocker and work in progress**
- CAH-285 (IP, release blocker): installer signature and publisher.
- CAH-182, CAH-183, CAH-187 (IP): validate each field on leaving it, with inline errors and Order disabled; close and reopen the Warnings panel when there are only warnings.
- CAH-151 (IP): further Sph/HSA conditions that disable Ortho-K; conditions pending from HECHT.
- CAH-92 (IP): Pentacam cornea support.
- CAH-189 (IP): logging between visualization and back end.
- CAH-286 (IP): version control and update strategy for accounts, lenses, banner and files.
- CAH-297 (IP): lens form layout alignment.
- CAH-279 (IP): bug fixes and minor improvements.
- CAH-140 (IP, titled "postponed"): block calculation when cornea max "y" exceeds lens max "r".

**Phase A2 — Order path, defects and data protection**
- CAH-316: Look4 path in a parallel beta branch; regular builds keep the direct path until cutover (decision not final).
- CAH-311: security of the APEX to WebShop order channel; feeds a resend mechanism.
- CAH-309: investigate an order that stayed in draft status and was not sent.
- CAH-312: blank screen when launched from measurement software.
- CAH-317: on second launch, reopen with the new data, warning first only on data-entry pages.
- CAH-313: stale radius across proposal windows.
- CAH-314: patient-data bug; recorded as fixed, awaiting HECHT verification.
- CAH-95: personal-data deletion (FR-48).
- CAH-304: sign the old APEX installer and binaries.

**Phase A3 — Improvements**
- CAH-315: apply updated translations in five languages; Italian, Polish and Spanish are future languages with placeholder text awaiting correction.
- CAH-277: command-line parameter for measurement system.
- CAH-282: catalog process update (scope unclear).
- CAH-289: verify new Proposal.dll functions; needs an updated DLL.
- CAH-308: changelog with each build.
- CAH-292: on-hover behaviour (ticket text says done, status is Backlog).
- CAH-129 (postponed): connect the new Settings fields; partly superseded by CAH-150, CAH-154 and CAH-164.

**Phase A4 — Planned features**
- Compare Screen: comparison of lens families (no Jira ticket).
- Saved Drafts: save work in progress and reopen it (no Jira ticket).

**Undecided ideas (not committed)**
- CAH-190: manage right and left lenses at the same time.
- CAH-94: feedback/compliance report.
- CAH-97: white-label version for a HECHT daughter company, APEX first, then WebShop.

### WebShop (CAH-205)

**Phase W1 — Order correctness and duplicates**
- Catalogue and duplicate submissions: CAH-206 (duplicate entries after catalogue update), CAH-231 and CAH-254 (one submission produces exactly one XML).
- Cart: CAH-224, CAH-235, CAH-249 (duplicate items, Firefox warning, stale data).
- Data carried into reorders and XML: CAH-219 (NWZ), CAH-234 (ROZ), CAH-246 (ovalisation axis), CAH-222 (missing R/L designation).
- Parameter form: CAH-220 (default colour, TBD), CAH-229 (colour blocks geometry), CAH-230 (field order independent of XML), CAH-233 (Stutzkante mandatory for BICON), CAH-236 (MSK KA4 bevel radius check), CAH-245 (tab order between eyes), CAH-248 (SeeFree negative vertex power).
- Calculation and overrefraction: CAH-223 (BICON BTX type), CAH-240 (notify BTX to BT change), CAH-241 (radius outside catalogue range; also affects Service Book), CAH-242 (block SeeFree with overrefraction), CAH-256 (KA4 individual values), CAH-257 (VPT prism), CAH-258 (MLF with toric overrefraction).
- Other defects: CAH-221 (breakage replacement order not visible), CAH-225 (credit check).

**Phase W2 — Ordering and account improvements**
- Form: CAH-215 (requested delivery date for all customers), CAH-216 (reorder non-catalogue options), CAH-217 (reorder outside valid range with warning), CAH-226 (BTC entry), CAH-227 and CAH-228 (pre-filled standard and base values), CAH-232 (backward keyboard navigation), CAH-237 (lens price), CAH-238 (dropdown hotkeys), CAH-239 (quantity).
- Orders and returns: CAH-214 and CAH-255 (duplicates; cancel before shipping), CAH-244 (keep position after printing a return label), CAH-247 (wildcard commission search), CAH-252 (persistent cart with lenses and care products).
- Accounts and administration: CAH-207 (notification email addresses, TBD), CAH-208 (new customer number for a blocked account), CAH-213 (order privacy within client groups, TBD), CAH-218 (credit return period), CAH-243 (import history for unregistered customers, TBD), CAH-250 (simpler login).

**Phase W3 — New capabilities**
- CAH-251: CCC integration.
- CAH-253: customer document archive.

### Jira items with no product scope of their own
CAH-1, CAH-3, CAH-4, CAH-5, CAH-55, CAH-56, CAH-199, CAH-298 (effort and documentation buckets); CAH-99, CAH-100, CAH-205 (epics; all CAH-100 children are Done).

## Open Points and Unconfirmed Items

1. Numeric non-functional targets and offline behaviour are not specified.
2. WebShop has no specification; its as-built behaviour needs discovery.
3. The data covered by deletion (FR-48) and the patient data APEX holds are not defined.
4. The Bon data path beyond eye-image width detection is unconfirmed.
5. CAH-309 refers to an order in "draft status", while saved Drafts is treated as a planned feature. An unsent stored order does exist (confirmed in review); whether it is the "draft status" in CAH-309 is unconfirmed.
6. Order submission failure handling and resend are not documented.
7. PDF order reports and a mandatory terms page inside the application appear in Figma only and are not included.
8. The roadmap phasing needs HECHT confirmation.
9. Whether WebShop must support personal-data deletion is not established.
