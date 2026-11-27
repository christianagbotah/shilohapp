# Shiloh Store — execution backlog

## Deployment and operational hygiene (P0)

Policy: GitHub is the source of truth. Build and test outside production through GitHub Actions; publish checksum-verified runtime packages through GitHub Releases. Production hosts must retain only the active runtime, one verified compatible rollback, and required persistent data, configuration, and backup infrastructure. Never publish secrets, customer data, local databases, or host-specific configuration.

- [x] Confirm repository and preserve existing visibility.
- [x] Verify deployed source reference `46ee68c` and historical checkout reference `b231115` remain reachable through GitHub branches.
- [x] Review checkout status, branches, reflog and stashes; no local-only commits or tracked changes found in the audited checkout.
- [x] Preserve protected local files outside source control, checksum-check them, remove the redundant complete checkout, and verify storefront health afterward.
- [ ] Consolidate superseded runtime releases; verify source provenance, generated artifact recoverability, protected media links and service references before removal.
- [ ] Review runtime-only source differences and media copies against GitHub; preserve reviewed legitimate source changes, keep protected data outside GitHub, and remove verified redundant releases.
- [ ] Verify rollback compatibility in an isolated environment with a restored non-production database and no live payment or SMS side effects.
- [ ] Establish checksum-verified immutable release packaging and release manifests in CI.
- [ ] Implement a shared deployment/retention lock, explicit active/rollback pins, verified artifact recovery gates, service-reference checks, dry-run, structured audit logging, and fail-closed cleanup.
- [ ] Integrate retention only after successful post-deploy checks; test concurrent deployment refusal, active/rollback protection, failed verification, missing artifact, and symlink handling.
- [ ] Validate public storefront, backend health, database, authenticated administration, inventory, scheduled jobs, payment reconciliation, and backup restore; record private operational evidence without publishing secrets or customer data.

## Execution checkpoint

2026-11-27: GitHub reachability and checkout preservation verified; redundant checkout removed and public/local storefront returned HTTP 200 after removal. Continue release consolidation and retention integration. Detailed host-specific logs and protected artifacts remain outside the public repository.
