# Shiloh Store — execution backlog

## Deployment and operational hygiene (P0)

Policy: GitHub is the source of truth. Build and test outside production through GitHub Actions; publish checksum-verified runtime packages through GitHub Releases. Production hosts must retain only the active runtime, one verified compatible rollback, and required persistent data, configuration, and backup infrastructure. Never publish secrets, customer data, local databases, or host-specific configuration.

- [x] Confirm repository and preserve existing visibility.
- [x] Verify deployed source reference `46ee68c` and historical checkout reference `b231115` remain reachable through GitHub branches.
- [x] Review checkout status, branches, reflog and stashes; no local-only commits or tracked changes found in the audited checkout.
- [x] Preserve protected local files outside source control, checksum-check them, remove the redundant complete checkout, and verify storefront health afterward.
- [x] Consolidate superseded runtime releases: 12 historical directories removed after reviewing source provenance, generated launch files, media copies and service references. Two runtime directories retained.
- [x] Review runtime-only source differences against GitHub; normalized source content matches `dbda279` and `ea4e8c8`. Duplicate media copies match retained assets. Host-specific notes and exact local variants preserved privately with checksums.
- [x] Verify public storefront, local backend and back-office page response after consolidation; database read-only quick check and previous backup/restore drill results successful.
- [ ] Validate and securely relocate any obsolete temporary QA media where possible; preserve all databases, backups, and uploads.
- [ ] Verify rollback compatibility in an isolated environment with a restored non-production database and no live payment or SMS side effects. Current rollback candidate retained, not certified.
- [ ] Establish checksum-verified immutable release packaging and release manifests in CI; historical source provenance is verified, not byte-identical GitHub release artifact recovery.
- [ ] Integrate a shared deployment/retention lock, explicit active/rollback pins, verified artifact recovery gates, service-reference checks, dry-run, structured audit logging, and fail-closed cleanup. The one-time cleanup used an exclusive lock and structured records; permanent deployment integration remains open.
- [ ] Integrate retention only after successful post-deploy checks; test concurrent deployment refusal, active/rollback protection, failed verification, missing artifact, and symlink handling.
- [ ] Complete authenticated administration, API health endpoint, background job, inventory and payment integration regression checks in a non-destructive test environment; record private operational evidence without publishing secrets or customer data.

## Execution checkpoint

2026-11-27: Removed one complete redundant source checkout and 12 superseded runtime directories, after GitHub ancestry/content and protected-file preservation checks. The audited runtime/checkout roots decreased from about 1.96 GiB to 390 MiB (about 1.58 GiB of allocated directory storage removed, before small preservation overhead). Storefront, local backend and back-office page returned HTTP 200; database quick check passed. Exactly two releases remain. Detailed host-specific records and preserved artifacts remain outside this public repository. Next: isolated rollback verification and checksum-verified release packaging, then integrate retention with the deployment transaction. Do not claim production-ready automated retention until those gates pass.
