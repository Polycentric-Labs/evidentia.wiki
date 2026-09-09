# 5. Compliance

Use this section to check what catalogs Evidentia bundles, what its own
conformance evidence supports, and how crosswalks and catalog imports work.

## Pages in this section

- **[Catalog inventory](Catalog-Inventory)**: framework families, redistribution tiers and the text actually bundled.
- **[Catalog currency](Catalog-Currency)**: dated source checks, historical catalogs, ID changes and applicability limits.
- **[Framework conformance](Framework-Conformance)**: Evidentia's own standards claims and supporting evidence.
- **[Crosswalk index](Crosswalk-Index)**: bundled mappings and their source and target families.
- **[OSPS Baseline mapping](OSPS-Baseline-Mapping)**: the upstream assessment requirements, bundled mappings and GitHub collector checks.
- **[OCSF mapping](OCSF-Mapping)**: the normative `SecurityFinding` field map, ingestion and detection behavior.
- **[Gemara mapping](Gemara-Mapping)**: Evidentia's alignment with the OpenSSF Gemara taxonomy.
- **[Financial-sector overlay](Financial-Sector-Overlay)**: catalog composition for banks, broker-dealers, insurers and credit unions.
- **[Contributing a catalog](Contributing-A-Catalog)**: the catalog schema, redistribution rules and required validation.

## Keeping these pages current

The catalog inventory, framework conformance and crosswalk index are maintained
against the repository's data and evidence. The catalog inventory includes a
generated count table. OCSF, Gemara, financial-sector overlay, catalog currency
and catalog contribution pages are generated mirrors of their canonical
`docs/` sources. `scripts/wiki/sync_mirrors.py` refreshes those mirrors, and the
wiki synchronization workflow publishes them after the required checks pass.
