# Operational Notes

## Conservative Design

The TUI is intentionally conservative around state-changing operations.

In practice that means:

- destructive actions usually open a preview or confirmation screen first
- destroy logic checks config paths, jail paths, ZFS matches, and shared-root safety before removal
- template snapshot destroy is blocked when current jails or clone dependents still reference the snapshot
- writable template datasets are treated as warnings because readonly is the expected steady state

## Linux Bootstrap Retry

Linux bootstrap can be skipped or fail due to networking, archive access, or host tooling issues. The detail view exposes `b` so you can retry later after fixing the underlying problem.

The retry behavior depends on the bootstrap method:

- debootstrap-based flows expect the jail to be running
- archive-based flows expect the jail to be stopped

## Networking Preflight

The create wizard performs preflight checks before creation, especially for VNET and Linux-oriented paths.

Current checks include:

- bridge and uplink state
- bridge policy
- running-jail IP conflicts
- subnet overlap warnings
- host setup expectations

Review warnings on the confirmation screen instead of treating the wizard as a blind form submit.

## Resource Limits

The wizard and detail views surface `racct` and `rctl` state. If host `racct` support or persistent `rctl.conf` state is not ready, the UI shows that in prerequisites and detail views rather than silently assuming the limits are active.

## Saved Templates and Metadata

The application keeps some TUI-specific state outside the jail payload:

- saved wizard templates in the user config directory
- short jail notes in managed jail configuration metadata

If you rename or destroy template datasets, check the preview carefully. The tool attempts to surface saved wizard template references so you know when reusable presets are affected.

## Recovery Mindset

For destructive or maintenance-heavy workflows:

- review the preview screen before pressing `enter`
- prefer snapshot-based workflows before risky changes
- refresh the dashboard or detail view after out-of-band changes
- verify whether a jail is ZFS-backed before assuming snapshot or clone workflows apply

This project targets FreeBSD jail workflows, not Linux container semantics. Assume FreeBSD paths, FreeBSD service behavior, and FreeBSD ZFS conventions throughout.
