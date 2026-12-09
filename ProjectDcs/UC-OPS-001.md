# UC-OPS-001 — Generate and Export Operations Reports

@BABOK Related: BR-OPS-001
Status: Draft (derived from BR/FR)
Module: ksf_FA_Rep_Operations

## Primary Actor

Warehouse Manager / Purchasing / Finance / Tax Accountant

## Goal

Select an operations report, apply its parameters and produce a PDF/Excel output.

## Preconditions

- Inventory, bank and tax data exist for the period.
- User has reporting permission.

## Main Flow

1. Choose the report type (inventory history, pick list, price changes, bank daily sweep, tax details).
2. Enter parameters (dates, location/category/customer/bank/tax filters).
3. Generate the report.
4. Review and export to PDF/Excel.

## Alternate / Exception Flows

- A1 No data for the period: show an empty report.
- A2 Invalid date range: reject and prompt.
- A3 Optional filters blank: include all matching records.

## Requirements Covered

- FR-OPS-001-001
- FR-OPS-001-002
- FR-OPS-001-003
- FR-OPS-001-004
- FR-OPS-001-005

## Relationships

**Parent:** `ksf_FA_Rep_Operations/ProjectDcs/BR-OPS-001.md`
**Children:** `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-001.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-002.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-003.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-004.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-005.md`
**Related:** _none_
**Tests:** `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-001.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-002.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-003.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-004.md`, `ksf_FA_Rep_Operations/ProjectDcs/UAT-OPS-005.md`

## Source & traceability

- **Derived from:** BR-OPS-001, FR-OPS-001-001, FR-OPS-001-002, FR-OPS-001-003, FR-OPS-001-004, FR-OPS-001-005
- **Doc:** `UC-OPS-001.md`
