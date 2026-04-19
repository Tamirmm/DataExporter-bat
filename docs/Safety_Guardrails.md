# Safety & Guardrails: Change Policy

This document outlines the strict guidelines for maintaining the `DataExporter` codebase.

## 1. Zero-Change Policy
> **NO MODIFICATIONS** are to be made to the core logic, architecture, or configuration of the production codebase unless explicitly requested and "enforced" by the User.
>
> This includes:
> - Changing hardcoded SQL connection strings.
> - Altering the shared memory ring buffer size.
> - Modifying PDU filtering logic.
> - Updating UI layouts.

## 2. Sandbox Isolation
Any development, learning, or testing activities must be performed in a **Sandbox Environment**.
- **Mocking**: Use mock data senders instead of connecting to the simulation network.
- **Local DB**: Use SQLite or a local SQL Express instance only.
- **Paths**: Only modify paths in `DataExporterConfig.json` within a local, non-production directory.

## 3. Enforcement Protocol
If a change is absolutely necessary for support or updates:
1. Propose the change in an `implementation_plan.md`.
2. Wait for explicit "Enforcement" (Approval) from the User.
3. Verify the change in isolation before applying it to the main repository.
