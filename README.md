# Malaria Case-Based Surveillance: DHIS2 Package

DHIS2 metadata package for malaria case-based surveillance and foci investigation, adapted from the reference design described in the [Malaria Surveillance, Monitoring and Evaluation reference manual](https://docs.dhis2.org/en/implement/health/malaria/malaria-surveillance/design.html).

The package supports countries in the elimination phase: rapid case notification, household and focus investigation, classification, and response — modelled on the 1-3-7 approach (notify in 1 day, investigate the case in 3 days, investigate the focus in 7 days).

Source DHIS2 version: **2.41.0**.

## Package contents
The package includes:

- **2 tracker programs** — MAL-CS (Case Notification, Investigation and Response) and MAL-FOCI (Foci Investigation)
- **2 tracked entity types** — Malaria Case, Focus Area
- **8 program stages**, **107 data elements**, **22 tracked entity attributes**
- **406 program indicators**, **25 indicators**, **48 visualizations**, **10 maps**, **1 dashboard**
- **76 program rules**
- **33 option sets**
- **7 user groups** scoped per program (Access / Data capture / Admin)

## Prerequisites

- **DHIS2 2.41 or later**
- An admin account in the target instance

## Installation

> Read these instructions through end-to-end before importing. The metadata is large and a partial import is harder to roll back than to redo cleanly.

### 1. Adapt the default data dimension UIDs

In early versions of DHIS2 the UIDs of the default data dimensions were auto-generated, so every instance has its own. Every DHIS2 instance ships with a default Category, CategoryOption, CategoryCombo and CategoryOptionCombo (all named `default`), but the UIDs may differ from the ones this package ships with.

This package was authored against the following UIDs:

| Object | Bundle UID | API endpoint to discover the target UID |
|---|---|---|
| Category | `spVC9KY5dlh` | `../api/categories.json?filter=name:eq:default` |
| Category option | `d9T4GElIVYg` | `../api/categoryOptions.json?filter=name:eq:default` |
| Category combination | `OzshuDqmXQI` | `../api/categoryCombos.json?filter=name:eq:default` |
| Category option combination | `NhSoXUMPK2K` | `../api/categoryOptionCombos.json?filter=name:eq:default` |

Before importing, **search-and-replace the bundle UIDs above with your instance's UIDs in the `.json` file** in this package. Use a plain text editor (not Microsoft Word, Google Docs, or any tool that may rewrite quotes).

Check against your target instance and if they don't return these UIDs, do the four replacements with whatever the API returns before proceeding.

### 2. Dry-run the import

In **Import/Export → Metadata import**:

1. Upload `mal-cs-metadata.json`.
2. Set **Import mode** to `COMMIT`, **Identifier** to `UID`, **Import strategy** to `CREATE_AND_UPDATE`.
3. Tick **Dry run** and run.
4. Review the summary. The expected outcome is **0 errors**. If you see conflicts, see [Troubleshooting](#troubleshooting) below.

### 3. Run the actual import

Untick **Dry run** and import again. Wait for the summary. Do not navigate away mid-import.

## Post-install configuration

The package ships with **no organisation unit assignments** — DHIS2 instances differ in their OU hierarchy, so you must wire this up locally.

### Assign programs to organisation units

For each program (MAL-CS and MAL-FOCI), open **Maintenance → Programs → \[program\] → Access → Organisation units** and tick the org units (typically health facilities) where the program will be used. Without this, users can't capture data.

### Assign tracked entity types to organisation units

The same applies to `MAL-CS- Malaria Case` and `MAL-FOCI- Focus area` tracked entity types - make sure they are accessible at the relevant OU levels.

### Configure dashboard map analytics

The 10 maps in the dashboard use `userOrganisationUnitGrandChildren` by default — they will render relative to whichever org unit each logged-in user has assigned. No further config is required for most setups, but you can override the dimension on each map view if you want a fixed root.

### Add users to user groups

**No user accounts ship with this package.** Every user group ships with an empty member list. After import you must add users to the groups manually.

The package creates 7 user groups:

| Group | Intended members |
|---|---|
| `MAL CS - Access` | Read-only viewers of MAL-CS data and dashboards |
| `MAL CS - Data capture` | Field staff entering case data |
| `MAL CS - Admin` | Program owners managing MAL-CS metadata |
| `MAL FOCI - Access` | Read-only viewers of foci data |
| `MAL FOCI - Data Capture` | Field staff investigating foci |
| `MAL FOCI - Admin` | Program owners managing foci metadata |
| `MAL-FOCI - Entomology` | Entomology team members capturing vector data |

Add users via **Users → \[user\] → User groups**. The package does not ship with users — create them locally.

### (Optional) Add relationship types

The DHIS2 package design uses two relationship types that are not in this bundle. Create them manually under **Maintenance → Other → Relationship types**:

- **MAL — Case-to-case** (bidirectional): from `Malaria Case` → to `Malaria Case`
- **MAL — Case-to-focus** (bidirectional): from `Malaria Case` → to `Focus Area`

### Verify

1. Open the **Tracker Capture** app and confirm both programs appear for an OU you assigned.
2. Register a test case under MAL-CS and step through all 6 stages.
3. Open the **Dashboard** app — `MAL-CS- Malaria Case-Based Dashboard` should load.
4. Spot-check a map and a chart; they should render even with no captured data.

## Design overview

### Programs

**MAL-CS — Case Notification, Investigation and Response.** Longitudinal tracker following each malaria case from diagnosis through investigation, classification, and response. Tracked entity is the `Malaria Case`; the same person can be re-enrolled if reinfected. Six program stages cover enrolment, diagnosis & treatment, case investigation & classification, neighbouring household investigation (repeatable), case outcome, and routine focus investigation.

**MAL-FOCI — Foci Investigation and Response.** Registry of malaria transmission zones. Tracked entity is the `Focus Area` (with polygon geometry). Two program stages: focus status investigation & classification (repeatable), and foci response (repeatable). Foci are classified Active / Residual Non-Active / Cleared.

### Key data captured

- **Case demographics** — name, age, sex, occupation, contact, household, nationality, travel history
- **Diagnosis** — detection setting (passive / reactive / proactive), method (RDT / microscopy), Plasmodium species, severity, treatment regimen
- **Investigation** — household member screening, net ownership/usage, IRS history, vector control
- **Focus** — geography, population types, vector behaviour, insecticide resistance, response measures

### Dashboard

`MAL-CS- Malaria Case-Based Dashboard` aggregates surveillance views across the operational sub-areas described in the upstream design (trends, epidemiology, treatment & diagnostic, notification & investigation timeliness, classification, geolocation). It uses 48 visualizations and 10 maps backed by 25 indicators and 406 program indicators.

### Android compatibility

Both programs are designed to work in the DHIS2 Android Capture app for offline field collection.

## Customization

You can adapt the package locally — but be aware that program rules and program indicators reference data elements and attributes by UID, so renaming or deleting elements can silently break automation. Safer changes:

- Translations
- Adding optional data elements to existing program stages
- Adding new program indicators
- Adjusting sharing settings on dashboards / visualizations

Riskier changes that need a full regression pass:

- Removing data elements / attributes
- Changing option codes or sort orders
- Editing existing program rule expressions

## Troubleshooting

### "Invalid reference \[OU UID\] (OrganisationUnit)"

The package ships with empty org-unit lists on programs and map views. If you still see this error, the offending object was probably from a previous import attempt — check the existing program in your instance and remove the stale OU references manually.

### "Property `code`/`name` with value `default` ... already exists"

You skipped step 1 of the install. The bundle ships its own default Category / CategoryOption / CategoryCombo / CategoryOptionCombo objects with `code/name="default"` and the bundle UIDs listed above. Your target instance already has its own "default" objects, so the codes/names collide. Re-do the search-and-replace from [step 1](#1-adapt-the-default-data-dimension-uids), confirming the four UIDs match your instance, then re-import.

### "Invalid reference \[UID\] (UserGroup)"

The user groups (`MAL CS - Access`, etc.) are bundled inside each metadata file, so this should not occur. If it does, the import probably partially succeeded on a previous attempt — re-run with **Import strategy** set to `CREATE_AND_UPDATE`.

## References

- [DHIS2 Malaria Surveillance — Installation](https://docs.dhis2.org/en/implement/health/malaria/malaria-surveillance/installation.html)
- [DHIS2 Malaria Surveillance — Design](https://docs.dhis2.org/en/implement/health/malaria/malaria-surveillance/design.html)
